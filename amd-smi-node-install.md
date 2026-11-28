# 工具：节点侧安装 amd-smi（GPU 物理观测）

> 适用对象：DOKS `gpu-amd` 变体节点（MI325X）；SSH 公钥已安装（见 `basic1.md` 1.4）。文中版本号为 2026-11-28 实测（节点 `rs-mi325x8-pool-36smla`）。

## 是什么、为什么

amd-smi 是**节点侧** GPU 观测工具，与容器内 `rocm-smi` 互补：一个看物理 8 卡全景，一个看容器内被分配的卡。

**依赖边界：不依赖 ROCm 用户态软件，只依赖内核驱动 + 它自己的库。**

- **不依赖的**：ROCm 用户态计算栈（ROCR runtime、HIP、ROCm 全家桶、PyTorch）——那是计算路径的依赖，管理信息用不到。裸节点装上包即可用，早期版本输出 `ROCm version: N/A` 也照样干活
- **依赖的**（两个，都不是 ROCm 用户态）：
  1. **GPU 内核驱动**（即"ROCm 内核态"，`gpu-amd` 节点镜像预装，无需安装）——具体是两个模块：
     - `amdgpu.ko`：DRM 显示/通用驱动——寄存器、显存映射、功耗/温度读数。amd-smi 的管理信息（ioctl）落在它身上
     - `amdkfd.ko`：KFD 计算驱动——计算队列调度、显存分配，`/dev/kfd` 由它创建。容器内计算链 `PyTorch → ROCR → ioctl(/dev/kfd) → amdkfd → GPU` 落在它身上
  2. **amd-smi 自己的库**（libamd_smi + libdrm_amdgpu）——即本页安装的 deb 包

```
amd-smi（节点）：libamd_smi → libdrm_amdgpu ──ioctl──→ amdgpu.ko   ← 管理信息止步于内核
rocm-smi（容器）：→ ROCm 用户态栈 ─────────ioctl──→ amdgpu.ko    ← 计算才需要用户态
```

术语澄清：这两个模块**是 Linux 内核驱动**，"ROCm 内核态"是本套文档的简称——别反写成"GPU 驱动属于 ROCm 软件"：驱动在内核里，`ROCm version: N/A` 的裸节点照样有完整驱动。**驱动两半版本独立、必须配对**：内核态随**节点镜像**（本机 amdgpu 6.19.14），用户态随**容器镜像**（ROCm 7.2.2）——`amd-smi version` 报的 `amdgpu version` 就是内核这一半，这也再次说明 amd-smi 读的是节点镜像带的驱动，与容器里装什么无关。

据此的分工（观测矩阵）：

- **amd-smi（节点）**：物理全景——8 卡状态、哪个进程占卡。没有 ROCm 用户态也能用，适合节点级监控
- **rocm-smi / 容器内 amd-smi**：分配后视图——容器里经 CDI 注入的卡（HIP-ID 重编号）。跑在 ROCm 用户态环境里，天然只看到"自己的"卡

版本选择：**amd-smi 26.2.2（ROCm 7.2.2 仓）**——与测试容器镜像 `rocm/pytorch:rocm7.2.2` 对应，带 process 归因等新特性（Debian 源只有 6.1.2，太旧）。注：选 ROCm 仓只是为了**版本与容器镜像对齐**、两边输出可互相印证，不是功能依赖。

## 安装（ROCm 官方 apt 仓，推荐路线）

**出网前提**：节点能 `curl https://repo.radeon.com`（实测通）。本环境"git 协议出网被禁"只影响 `pip install git+https://…`，**HTTPS 直接下载仓库 deb 不受影响**——因此不需要从容器搬运。

``` bash
NODE=<GPU节点公网IP>

# 1. 从 ROCm 7.2.2 仓下载两个 deb（amd-smi-lib 依赖 rocm-core）
ssh root@$NODE 'cd /tmp && \
  curl -sO https://repo.radeon.com/rocm/apt/7.2.2/pool/main/r/rocm-core/rocm-core_7.2.2.70202-86~24.04_amd64.deb && \
  curl -sO https://repo.radeon.com/rocm/apt/7.2.2/pool/main/a/amd-smi-lib/amd-smi-lib_26.2.2.70202-86~24.04_amd64.deb'

# 2. 先 rocm-core 再 amd-smi-lib；amd-smi-lib 首次 dpkg -i 会因缺 python3-pip 等报
#    "dependency problems - leaving unconfigured"，一步补齐并完成配置：
#    rocm-core 不是 ROCm 用户态计算栈——它是元数据包：建 /opt/rocm 软链 +
#    版本文件（.info/version），amd-smi 的 "ROCm version" 一行读的就是它；
#    不装它功能照样全（实测早期无 rocm-core 的节点显示 ROCm version: N/A）
ssh root@$NODE 'dpkg -i /tmp/rocm-core_*.deb && dpkg -i /tmp/amd-smi-lib_*.deb; apt --fix-broken install -y'

# 3. 补 libdrm（缺它 BDF 静默坏掉，见"坑"）——Debian 源就有
ssh root@$NODE 'apt-get install -y libdrm-amdgpu1'

# 4. 软链进 PATH（deb 装在 /opt/rocm/bin，非交互 SSH 的 PATH 不含它）
ssh root@$NODE 'ln -sf /opt/rocm/bin/amd-smi /usr/local/bin/amd-smi && rm -f /tmp/*.deb'
```

**验证**：

``` bash
ssh root@$NODE 'amd-smi version'
# → AMDSMI Tool: 26.2.2+671d39a71e | amdgpu version: 6.19.14.31400000

ssh root@$NODE 'amd-smi list | grep BDF'
# → 0000:83:00.0 … 0000:bb:00.0 共 8 卡（83/8b/93/9b/a3/ab/b3/bb）
```

## 坑（本路线实测）

1. **缺 `libdrm_amdgpu.so.1` 时 BDF 静默变 `0000:00:00.0`**——`amd-smi list` 照常出 8 卡（UUID 正确），只有 BDF 全坏；版本行还会带 `Fail to open libdrm_amdgpu.so.1`。修复即装 `libdrm-amdgpu1`（Debian 源）。**BDF 是对照 ResourceSlice `pciBusID` 属性的唯一锚点，装完必查 `amd-smi list | grep BDF`**
2. **amd-smi-lib 首次 `dpkg -i` 必报 unconfigured**——依赖 `python3-pip/setuptools/wheel` 不在最小镜像里；`apt --fix-broken install` 一步补齐并完成 setup，不是失败，别回退
3. 仓库 `dist` 是 `noble`（Ubuntu 24.04 构建），节点是 Debian 13 (trixie)——实测可装可用；若未来版本升级报 libc 不满足，改用旧版 deb（如 26.2.2 仍可用）或等待 Debian 源更新

## 注意事项

- **节点回收重建会丢失**——DRA 切换、镜像变体变更都会重建节点，重建后按上面步骤重装（可做成 DaemonSet 常备）

## 常用命令

| 命令 | 用途 |
|---|---|
| `amd-smi list` | 枚举 GPU：编号 ↔ BDF ↔ UUID（**物理视角的权威映射**） |
| `amd-smi metric` | 利用率/功耗/温度 |
| `amd-smi process` | 哪个进程在用哪块卡（排障"卡分给谁"的节点侧证据） |
| `amd-smi xgmi` | hive 内 P2P 拓扑（对应 ResourceSlice 的 hive_id） |
| `amd-smi static` / `firmware` | 静态信息 / 固件 |
