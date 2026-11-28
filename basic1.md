# DRA 实验（阶段一：device-plugin 基线）

实验目标：在 DigitalOcean DOKS 上部署带 AMD MI325X GPU 的集群，验证 Kubernetes 1.37 的动态资源分配（DRA）机制。

> 本文是**阶段一**：以传统 device-plugin 方式建集群、装基础设施、跑通 GPU+RDMA+Fabric 负载，并解剖四类资源进入 Pod 的传递链。

## 目录

- [1 创建集群](#1-创建集群)
- [2 共享存储（DO Spaces + rclone）](#2-共享存储do-spaces--rclone)
- [3 使能 AMD GPU 设备插件](#3-使能-amd-gpu-设备插件)
- [4 部署 device-plugin 测试负载（GPU+RDMA+Fabric）](#4-部署-device-plugin-测试负载gpurdmafabric)
- [5 传递机制分析：GPU、RDMA、Fabric、共享存储如何进入 Pod](#5-传递机制分析gpurdmafabric共享存储如何进入-pod)
- [附录](#附录)

## 1 创建集群

[↑ 返回目录](#目录)

### 1.1 架构说明

集群部署在 SFO2 区域，包含两个节点池：

| 节点池 | 规格 | 数量 | 用途 |
|---|---|---|---|
| `rs-cpu-pool` | `s-4vcpu-16gb-320gb-intel`（4 vCPU / 16GB） | 2 | 通用计算节点：系统组件、普通负载、测试客户端 |
| `rs-mi325x8-pool` | `gpu-mi325x8-2048gb-fabric-contracted` | 1 | AMD Instinct MI325X GPU 节点：8 GPU + 2048GB Fabric 互联，带 8 块 fabric 网卡（fabric0-7），支持 RoCE/RDMA |

Pod 网络架构（GPU 节点上的一个多网卡 Pod）：

- **主网卡（eth0）**：DOKS 默认 CNI（Cilium）为 Pod 分配 veth pair，提供 Pod 网络、Service、DNS 等
- **附加网卡（fabric0-7）**：通过 Multus + NAD（host-device）直接把 GPU 节点的物理 fabric 网卡移入 Pod，供 GPU 间 RoCE 通信绕开内核协议栈

### 1.2 创建步骤

``` bash
# 1. 创建集群（约 10 分钟，GPU 节点较慢）
doctl kubernetes cluster create rs-sfo2-solutions \
  --region sfo2 \
  --version 1.37.2-do.0 \
  --node-pool "name=rs-cpu-pool;size=s-4vcpu-16gb-320gb-intel;count=2" \
  --node-pool "name=rs-mi325x8-pool;size=gpu-mi325x8-2048gb-fabric-contracted;count=1" \
  --tag "rs-test"

# 2. 写入 kubeconfig，并切换当前 context 到新集群
doctl kubernetes cluster kubeconfig save rs-sfo2-solutions

# 3. 安装 Multus（thick 版）：多网卡 CNI meta-plugin。
#    主网卡仍由 Cilium 分配，附加网卡按 Pod annotation 引用的 NAD 配置。
#    thick 版使用 CRD-based（NetworkAttachmentDefinition）委托模式，
#    较 thin 版具备 daemonset 自身健康检查与就绪探针。
kubectl apply -f https://raw.githubusercontent.com/k8snetworkplumbingwg/multus-cni/master/deployments/multus-daemonset-thick.yml

# 4. 创建 NAD（见 network-attachments.yaml）：MI325x8，Rail-Only，共 8 个。
#    每个 NAD 对应 GPU 节点一块 fabric 网卡（fabric0-7），
#    host-device 插件把宿主机物理网卡直接移入 Pod 命名空间。
kubectl apply -f network-attachments.yaml

# 5. 安装 SSH 公钥（DaemonSet，向所有节点 /root/.ssh/authorized_keys
#    幂等写入公钥，便于直接 SSH 到节点排查 GPU/网络问题）
kubectl apply -f ~/work/access/ssh-key-installer.yaml
```

### 1.3 验证（2026-11-23 实测）

集群状态：

- 集群：sfo2，v1.37.2-do.0，running
- 节点 3/3 Ready：

| 节点 | 内网 IP | 公网 IP | 说明 |
|---|---|---|---|
| `rs-cpu-pool-36oji0` | 10.120.0.13 | 165.232.54.60 | CPU 节点 |
| `rs-cpu-pool-36ojid` | 10.120.0.12 | 157.230.146.205 | CPU 节点 |
| `rs-mi325x8-pool-36oji1` | 10.120.0.9 | 159.65.103.166 | MI325X GPU 节点 |

- kubeconfig context：`do-sfo2-rs-sfo2-solutions`

DOKS 自带组件（kube-system，全部正常）：

| 组件 | 类型 | 说明 |
|---|---|---|
| cilium | DaemonSet 3/3 | CNI 网络插件 |
| hubble-relay / hubble-ui | Deployment | Cilium 网络可观测性（含 UI） |
| konnectivity-agent | Deployment 2/2 | 托管控制面通信隧道 |
| coredns | Deployment 2/2 | 集群 DNS |
| csi-do-node | DaemonSet 3/3 | DO 块存储 CSI 驱动 |
| do-node-agent | DaemonSet 2/2 | DO 节点监控代理 |
| doks-telemetry-config-reloader | DaemonSet 3/3 | 遥测配置热更新 |
| do-node-agent-amd-device-metrics-exporter | DaemonSet 1/1 | AMD GPU 指标采集（GPU 节点） |
| rdma-shared-dp-ds | DaemonSet 1/1 | RDMA 设备插件（GPU fabric 节点） |
| do-node-agent-nvidia-dcgm-exporter | DaemonSet 0/0 | NVIDIA GPU 指标（无 NVIDIA 节点，未调度，正常） |

本章安装的组件：

| 组件 | 状态 | 说明 |
|---|---|---|
| kube-multus-ds（thick） | DaemonSet 3/3 Running | Multus 多网卡插件；CRD `network-attachment-definitions.k8s.cni.cncf.io`、RBAC、ConfigMap 一并创建 |
| NAD ×8 | 已创建 | `roce-net-fabric0` ~ `roce-net-fabric7`（host-device → fabric0-7） |
| ssh-pubkey-installer | DaemonSet 3/3 Running | 公钥已写入全部节点 `/root/.ssh/authorized_keys`（幂等） |

### 1.4 使用方式

Pod 通过 annotation 挂载 fabric 网卡：

```yaml
metadata:
  annotations:
    k8s.v1.cni.cncf.io/networks: roce-net-fabric0,roce-net-fabric1
```

挂载后 Pod 内可直接看到对应的物理网卡（如 `fabric0`），可在其上配置 RoCE 通信。

SSH 登录节点（公钥已安装；IP 以 `kubectl get node -o wide` 实时查询为准）：

```bash
ssh root@<GPU节点公网IP>
```

### 1.5 GPU 节点标签与污点分析

GPU 节点 `rs-mi325x8-pool-36oji1` 的标签/污点中的重要信息：

**（1）节点带 `NoSchedule` 污点 —— 部署 GPU 负载必须加 toleration**

```yaml
# taints: [{key: amd.com/gpu, effect: NoSchedule}]
tolerations:
  - key: amd.com/gpu
    operator: Exists
    effect: NoSchedule
```

DOKS 自动给 GPU 节点打上 `amd.com/gpu:NoSchedule` 污点，普通 Pod 一律调度不上去，防止非 GPU 负载抢占昂贵的 GPU 节点。

**（2）`amd.com/gpu=8` 只是标签，不是可分配资源**

节点标签写着 `amd.com/gpu=8`，但这是 DOKS 打的描述性标签，不等于调度器可分配的资源（allocatable 中没有该项）。标签只说明"这台机器有 8 块 GPU"，要分配还必须开启设备插件或 DRA。

**（3）拓扑/选点标签**

| 标签 | 值 | 用途 |
|---|---|---|
| `doks.digitalocean.com/gpu-model` | `mi325x` | 按型号选点（nodeSelector） |
| `doks.digitalocean.com/gpu-brand` | `amd` | AMD 指标采集 DS 的选点依据 |
| `doks.digitalocean.com/is-gpu-fabric-connected` | `true` | RDMA 设备插件的选点依据 |
| `doks.digitalocean.com/gpu-fabric-nic-count` | `8` | fabric 网卡数量，与 8 个 NAD 对应 |
| `doks.digitalocean.com/image-variant` | `gpu-amd` | GPU-AMD 变体节点镜像（预装 ROCm 等）；换镜像变体需重建节点 |
| `topology.kubernetes.io/region` | `sfo2` | 拓扑调度 |

**（4）资源可用性（第 1 章末状态）**

| 资源 | 状态 | 原因 |
|---|---|---|
| GPU（`amd.com/gpu` / DRA） | ❌ 不可分配 | `amd_gpu_device_plugin` / `amd_gpu_dra_driver` 均未启用，无 allocatable 项，无 DeviceClass/ResourceSlice |
| RDMA（`rdma/fabric0-7`） | ✅ 各 100 可分配 | `rdma-shared-dp-ds` 是 fabric 节点默认部署，不依赖 GPU 开关 |

> 部署 GPU 负载的完整条件 = **toleration（污点）+ 资源（DRA 或设备插件）+ 可选 nodeSelector**。本章末只差"资源"一项——第 3 章启用设备插件后补齐（GPU allocatable=8）。

## 2 共享存储（DO Spaces + rclone）

[↑ 返回目录](#目录)

**目标：** 给全部节点一个共享目录（脚本、数据、作业输出）。方案沿用 `~/work/slinky/medium.md` 第 2 章：**DO Spaces（S3 兼容对象存储）+ rclone mount**——DaemonSet 在每个节点把 bucket `rs-hpc` 挂到 `/mnt/ds`，应用 Pod 通过 hostPath 拿到。本集群已于 2026-11-23 部署并验证。

### 2.1 方案

| 项目 | 取值 |
|------|------|
| 对象存储 | DO Spaces bucket `rs-hpc`（sfo2，与节点同城） |
| K8S 侧 | DaemonSet `rclone-ds`（`kube-system`，集群基础设施级，容忍全部污点覆盖 GPU 节点）：特权 Pod 跑 `rclone mount`，hostPath `/mnt/ds` 用 **Bidirectional mountPropagation** |
| 凭据 | Spaces access/secret key 放 Secret `rclone-config`（`kube-system`），由本机 `~/.config/rclone/rclone.conf` 生成 |
| 挂载参数 | `--vfs-cache-mode=writes --vfs-write-back=1s --dir-cache-time=5s --umask=000 --file-perms=0755 --dir-perms=0775 --allow-other --allow-non-empty`（`--file-perms=0755` 保留执行位，`--allow-other` 允许其他 Pod 访问 fuse 挂载） |
| 数据传播 | Pod 写 → 本地 VFS 缓存 → 1s 后上传 S3 → 对端目录缓存 5s 内刷新，合计约 2–6 秒 |
| 应用侧用法 | hostPath `/mnt/ds` + `mountPropagation: HostToContainer`，无需 PV/PVC |

与 NFS 的区别：不是 POSIX 文件系统、没有跨机器文件锁；好处是数据在对象存储里，独立于集群生死。

### 2.2 部署

``` bash
# 0. 前置验证：rclone 配置可用（本机 remote "ds"）
rclone lsd ds:                       # 应列出 rs-hpc

# 1. Secret（kube-system，与 DaemonSet 同命名空间）
kubectl -n kube-system create secret generic rclone-config \
  --from-file=rclone.conf=$HOME/.config/rclone/rclone.conf

# 2. DaemonSet（清单：rclone-ds.yaml，复制自 slinky/medium，无改动）
kubectl apply -f rclone-ds.yaml
kubectl -n kube-system rollout status daemonset/rclone-ds --timeout=180s
```

实测：**3/3 Running**（每节点 1 个：2×CPU + 1×MI325X）。要点（与 medium 集群相同）：

- `mountPropagation: Bidirectional` 必须：fuse 挂载发生在 Pod 的 mount namespace，不配双向传播则宿主机侧只是空目录
- 特权 + hostPID：fuse mount 需要
- VFS 写缓存内存 limit 1Gi，大文件写入高峰时观察

### 2.3 验证（2026-11-23 实测）

两类节点各起一个临时 Pod（CPU + AMD GPU，`default` 命名空间，`rclone-test.yaml`——按本集群节点构成由 medium 版删去 NVIDIA Pod 改成），互相写读：

``` bash
kubectl apply -f rclone-test.yaml
kubectl -n default wait --for=condition=Ready pod/ds-test-cpu pod/ds-test-amd --timeout=180s
kubectl -n default exec ds-test-cpu -- cat /mnt/ds/ds-test-cpu.txt /mnt/ds/ds-test-amd.txt
kubectl -n default exec ds-test-amd -- cat /mnt/ds/ds-test-cpu.txt /mnt/ds/ds-test-amd.txt
```

实测：两个 Pod（`ds-test-cpu` 落 CPU 节点、`ds-test-amd` 落 GPU 节点）写下的文件**互相可见、内容一致**；写后 8 秒内对端可读。

清理：`kubectl delete -f rclone-test.yaml`；测试文件删除是异步的（VFS 所在容器死掉可能丢失删除动作），用 `rclone delete ds:rs-hpc/ds-test-*.txt` 直连确认 bucket 已无残留（本次实测清理干净）。

### 2.4 边界与注意事项

- **没有跨机器文件锁**：多节点并发写同一文件会互相覆盖；约定"一个文件一个节点写"，避免把需要原子读写的可执行程序/环境放共享目录
- **写/删都是异步的**：删除重要数据后等几秒或用 `rclone ls` 确认，不要马上销毁挂载它的 Pod；批量搬数据用 `rclone copy/sync` 直连，不走挂载路径
- **挂载点单点**：`rclone-ds` Pod 死则该节点共享目录不可用（DaemonSet 会重启）
- **属主**：写入文件为 root:root 0755（带执行位）
- **数据独立于集群**：删集群、换集群，bucket 数据都在

### 2.5 清理（需要时）

``` bash
kubectl -n kube-system delete ds rclone-ds
kubectl -n kube-system delete secret rclone-config
# bucket 数据不会删除；节点 /mnt/ds 变为空目录，无害
```

## 3 使能 AMD GPU 设备插件

[↑ 返回目录](#目录)

### 3.1 配置

``` bash
# 启用 AMD GPU 设备插件（传统 device-plugin 分配方式）
doctl kubernetes cluster update rs-sfo2-solutions --enable-amd-gpu-device-plugin
```

对应集群设置：`amd_gpu_device_plugin: false → true`

### 3.2 观测（2026-11-23 实测）

**节点：不重建**。GPU 节点仍是 `rs-mi325x8-pool-36oji1`（age 未重置），标签、污点均无变化。

**新增组件**

| 组件 | 状态 | 说明 |
|---|---|---|
| `amd-gpu-device-plugin` | DaemonSet 1/1，Pod Running | 镜像 `ghcr.io/digitalocean-packages/amd-gpu-device-plugin:1.31.0.10`；nodeSelector `gpu-brand=amd`，仅调度到 GPU 节点 |

**资源注册变化（核心变化）**

| 项 | 启用前 | 启用后 |
|---|---|---|
| `status.capacity.amd.com/gpu` | 无 | `8` |
| `status.allocatable.amd.com/gpu` | 无 | `8` |

节点从"有 `amd.com/gpu=8` 标签但无资源"变为标签与资源一致——调度器现在可以按 `resources.limits: amd.com/gpu: N` 分配 GPU。

**不变项**

- 节点标签、污点（`amd.com/gpu:NoSchedule`）不变
- RDMA（`rdma/fabric0-7`）、其余系统组件不受影响
- kube-system 26 个 Pod 全部 Running，无重启

## 4 部署 device-plugin 测试负载（GPU+RDMA+Fabric）

[↑ 返回目录](#目录)

### 4.1 配置

``` bash
kubectl apply -f test-server-dp-mi325x8.yaml
```

清单要点（StatefulSet `server-mi325x8`，1 副本）：

- **GPU**：`requests/limits amd.com/gpu: 8`（整机 8 卡独占）
- **RDMA**：`rdma/fabric0-7` 各 10（设备插件分配 RDMA 设备句柄）
- **附加网卡**：annotation `k8s.v1.cni.cncf.io/networks` 挂全部 8 块 fabric 网卡（`roce-net-fabric0@fabric0` … `roce-net-fabric7@fabric7`，@后为 Pod 内接口名）
- **调度**：nodeSelector `gpu-brand=amd` + toleration `amd.com/gpu:NoSchedule`
- **镜像**：`rocm/pytorch:rocm7.2.2_ubuntu24.04_py3.12_pytorch_release_2.7.1`（ROCm 7.2 + PyTorch 2.7.1）
- **存储**：`/dev/shm` 用 128Gi memory emptyDir（NCCL 共享内存）；HF 缓存走宿主机 hostPath；**`/shared` 挂节点 `/mnt/ds`（第 2 章共享存储，`HostToContainer` 传播）**
- **能力**：`IPC_LOCK`（锁内存，RDMA 必需）

### 4.2 观测（2026-11-23 实测，验证成功）

Pod 调度到 GPU 节点 `rs-mi325x8-pool-36oji1`（10.152.1.36），1/1 Running。

| 验证项 | 结果 |
|---|---|
| **GPU 注入** | 容器内可见 8 个 `/dev/dri/cardX` + 8 个 `renderDXXX`；`rocm-smi` 识别 8 块 AMD Radeon Graphics（MI325X）；**PyTorch `torch.cuda.device_count()=8`** |
| **RDMA 设备** | `ibv_devices` 识别 mlx5_0 ~ mlx5_7 共 8 个 RDMA 设备；`/dev/infiniband/` 含 uverbs0-7、umad 等 |
| **fabric 网卡** | Pod 内 `ip link` 可见 fabric0-7 共 8 块物理网卡（host-device 移入，MAC 为硬件真实 MAC），另有 eth0（Cilium veth） |
| **共享存储 `/shared`** | `mount` 显示 `ds:rs-hpc on /shared type fuse.rclone`；GPU Pod 写入 → CPU 节点 Pod（hostPath + HostToContainer）约 4 秒读到，bucket 同步一致；测试文件清理干净（2026-11-23 实测） |

存储验证细节与排障教训：

- 验证路径：GPU Pod 写 `/shared/dra-xnode.txt` → 本机 `rclone cat` 确认已上传 bucket → CPU 节点临时 Pod（显式 hostPath + `HostToContainer`）轮询约 4 秒读到 → 删除并 `rclone ls` 确认清理
- 排障教训：曾用 `kubectl run` 起验证 Pod 忘挂 volume，报"目录不存在"形似存储故障；SSH 上节点看到 fuse 挂载正常才定位是清单错误。**排障先区分"Pod 里没挂载"和"节点上没挂载"，直接上节点看最快**
- `/shared` 能看到 medium 集群的既有目录（app-test、hpc 等）——**本集群与 medium 集群共用同一 bucket `rs-hpc`**，并发写同一目录时注意 2.4 节的边界

### 4.3 Pod 内资源全景

```
eth0@if21      ← Cilium veth（Pod 网络/Service/DNS）
fabric0-7      ← 8 块物理网卡（Multus host-device 移入）
mlx5_0-7       ← 8 个 RDMA 设备（rdma/fabric0-7 设备插件分配）
/dev/dri/*    ← 8 块 AMD GPU（amd.com/gpu 设备插件分配）
/dev/shm       ← 128Gi tmpfs（IPC_LOCK + memory emptyDir）
/shared        ← DO Spaces rs-hpc（rclone fuse，节点 /mnt/ds 传播）
```

### 4.4 结论

- device-plugin 路径下，`resources.limits` + toleration 即可拿到整机 GPU，配合 Multus NAD 与 RDMA 插件，GPU 独占 + Fabric 直连 + RDMA 三者同时就绪
- 本章负载可后续用于 RoCE/NCCL 性能、GPU 拓扑等系列分析

## 5 传递机制分析：GPU、RDMA、Fabric、共享存储如何进入 Pod

[↑ 返回目录](#目录)

方法：Pod 内观测 + SSH 登录 GPU 节点（IP 以 `kubectl get node -o wide` 实时查询为准）交叉验证，从 K8s API 一直追到内核设备号。

阅读指引：**先看 [5.7 四条链路总览](#57-四条链路总览)拿结论，再按链展开**。5.2/5.3 的组件链分**上报**（事前自下而上建账本，与 Pod 无关）和**使用**（事时自上而下取设备注入）两条线；5.4/5.5 无上报环节（annotation/挂载自选自得），只有使用线。相邻组件不一定直接调用，kubelet/API Server 的中转位置在图上如实出现。

### 5.0 解剖标本：server-mi325x8-0 全链路档案

先以实际部署的 Pod 为标本，给出每层的关键数字（2026-11-23 实测），后文各节逐链展开。

**Pod 身份与申请**

| 项 | 值 |
|---|---|
| Pod UID | `7f0f2304-2449-4114-8ef1-fc249766e9ab` |
| 节点 | `rs-mi325x8-pool-36oji1` |
| requests | `amd.com/gpu: 8` + `rdma/fabric0-7: 10`×8 |
| annotation | `roce-net-fabric0@fabric0 … fabric7@fabric7` |
| 镜像 | `rocm/pytorch:rocm7.2.2`（用户态驱动随镜像） |

**① 调度器账本**：节点 allocatable 8 − requests 8 = 剩余 0，绑定写 nodeName（经 API Server 落 etcd）。

**② kubelet 分配**（节点 checkpoint，PodUID 精确匹配）：

```
amd.com/gpu → ["0000:83:00.0","0000:8b:00.0","0000:93:00.0","0000:9b:00.0",
               "0000:a3:00.0","0000:ab:00.0","0000:b3:00.0","0000:bb:00.0"]
```

PCIe 地址源头在 kfd sysfs 的 `location_id`。

**③ OCI spec（容器 task `0b5485…` 的 config.json）**——共注入 **34 个设备文件**：

| 组 | 数量 | 内容 |
|---|---|---|
| `/dev/dri` | 16 | 8×cardN（226:x）+ 8×renderDN |
| `/dev` | 1 | `/dev/kfd`（240:0，8 卡共享的计算入口） |
| `/dev/infiniband` | 17 | uverbs0-7 + umad0-7 + rdma_cm |

cgroup 白名单 = **首条全禁 + 34 条逐设备放行**，与 OCI devices 严格一一咬合。

**④ netns 与挂载**：8 块 fabric 物理网卡移入 Pod（节点上消失）；`/shared` ← fuse.rclone（挂载传播）。

**⑤ 驱动两半**：容器内 `libhsakmt.so` 在、`rocminfo` 识别 8 GPU，`lsmod` 无 amdgpu（内核模块在节点）；`torch.cuda.device_count()=8`。

> 一句话：UID 7f0f2304 的 Pod 用 8 条 requests 换来 checkpoint 里 8 个 PCIe 地址，变成容器里 34 个设备文件 + 34 条 cgroup 放行 + 8 块网卡的 netns 迁移 + 1 个 fuse 挂载树，最终由镜像里的 ROCm 用户态经 ioctl 跨越设备文件抵达节点内核的 amdgpu/amdkfd。

原始证据文件：`server-mi325x8-0.config.json`（本 Pod 的完整 OCI spec，从节点 task 目录下载、已格式化存档；Pod 重建后 task 会变，此为解剖时刻快照）。

### 5.1 全景：一个 Pod 的资源从申请到就位

Pod 创建的端到端流程，以及每类资源在哪一步进入：

```
kubectl apply（Pod spec：resources.limits / annotation / volume）
   ↓
API Server → etcd
   ↓
调度器（仅看"数量"）：过滤(污点/nodeSelector) → 打分 → 绑定节点
   ↓                    ← GPU: amd.com/gpu=8 ✅  RDMA: rdma/fabric0-7 ✅
kubelet（按设备插件的 Allocate() 拿到"具体设备"）
   ↓                    ← GPU: 8 个 PCIe 地址  RDMA: uverbs 设备清单
CRI → containerd：组装 OCI spec
   ↓                    ← GPU/RDMA 写入 linux.devices + cgroup 白名单
   ↓                    ← Fabric 网卡：Multus/host-device 此时做 netns 迁移
   ↓                    ← /shared：mountPropagation 挂 fuse 挂载树
容器启动（runc）
```

四条链路的关键分工：

| 链路 | 谁定义"是什么" | 谁决定"给谁" | 谁执行"注入" |
|---|---|---|---|
| GPU | 设备插件（PCIe 地址） | 调度器+kubelet | containerd（OCI devices+cgroup） |
| RDMA | 设备插件（verbs 设备） | 调度器+kubelet | containerd（OCI devices+cgroup） |
| Fabric | NAD（网卡名） | Pod annotation 自选 | host-device（内核 netns 迁移） |
| 共享存储 | rclone（fuse 挂载） | Pod 挂 volume 即得 | 内核 mount propagation |

> 重要观察：调度器眼里只有"数量"，"哪 8 块"由 kubelet 在绑定后才决定。

### 5.2 GPU 的传递链

**组件链**（上报与使用两条线：上报发生在插件启动时、与 Pod 无关；Pod 绑定后走使用线，方向翻转自上而下）：

```
① 上报线（事前，自下而上，常驻 ListAndWatch）：
amd-gpu-device-plugin ──8×PCIe 地址──→ kubelet ──汇入 node status──→ 调度器（账本建成）

② 使用线（事时，每 Pod，自上而下）：
调度器 ──按账本过滤/绑定节点──→ kubelet
kubelet ──Allocate(): 要具体设备──→ 插件 ──Mounts+Envs+ID──→ kubelet
kubelet ──CRI: 设备号──→ containerd ──OCI devices + cgroup──→ runc
```

**交叉验证**（三条证据互相咬合，2026-11-23 实测）：

```
kubelet checkpoint（/var/lib/kubelet/device-plugins/kubelet_internal_checkpoint）:
  server 容器 amd.com/gpu →
  ["0000:83:00.0","0000:8b:00.0","0000:93:00.0","0000:9b:00.0",
   "0000:bb:00.0","0000:a3:00.0","0000:ab:00.0","0000:b3:00.0"]

lspci（节点）: 83/8b/93/9b/a3/ab/b3/bb:00.0 → Instinct MI325X VF ✅ 与 checkpoint 一致

容器 OCI spec: linux.devices 逐个注入 /dev/kfd(240:0) + 8×card(226:x) + 8×renderDN；
              resources.devices 先全禁再逐设备放行（cgroup 白名单）
```

> 结论：GPU 传递 = PCIe 地址（插件分配）→ OCI devices（节点创建）→ cgroup 白名单（内核隔离）三层，从"哪 8 块"到"只能这 8 块"全链路可追。

### 5.3 RDMA 的传递链

**组件链**（与 GPU 链同构，同样分上报/使用两条线；扫描 `/dev/infiniband/` 按 fabricX 分组注册 `rdma/fabric0-7`，各 100 共享额度）：

```
① 上报线（事前，自下而上）：
rdma-shared-dp-ds ──fabric0-7 各 100 额度──→ kubelet ──账本──→ 调度器

② 使用线（事时，每 Pod，自上而下）：
调度器 ──按账本绑定节点──→ kubelet
kubelet ──Allocate(): 要句柄──→ 插件 ──uverbs/umad/rdma_cm 清单──→ kubelet
kubelet ──CRI──→ containerd ──OCI devices + cgroup──→ runc
```

**交叉验证**：

- 节点 `ibv_devices`：mlx5_0~7（网卡硬件归属不变）
- checkpoint：`rdma/fabric0-7` 各分配 10 个 device ID 给 server 容器
- OCI spec 注入 `uverbs0-7`、`umad0-7`、`rdma_cm`（major 231/10），cgroup 同步放行；Pod 内 `ibv_devices` 同样可见 ✅
- 细节：RDMA 是**设备句柄**传递，网卡留在宿主机、可多 Pod 共享；插件日志的 `rdma/fabric8-15 exposing 0` 属 8 卡机型正常枚举

**双路径辨析**：设备插件路径上报调度器（与 GPU 同构的整数账本），Multus host-device 路径不上报——本 Pod 每块网卡两条路都拿了。

### 5.4 Fabric 网卡的传递链

**组件链**（时序，箭头=传递物）：

```
Pod annotation（自选 NAD，不走调度器账本）
kubelet ──CNI ADD 委托──→ multus-daemon（thick shim）
multus-daemon ──读取 NAD、调用──→ host-device 插件
host-device ──网卡移入 Pod netns（内核）──→ 完成
```

**交叉验证**：

```
节点（宿主机 netns）: ip -br link → 只有 eth0，fabric0-7 全部消失 ✅
Pod netns:           ip -br link → eth0(Cilium veth) + fabric0-7（真实硬件 MAC）
```

- Pod 内 fabric0 的 MAC（`52:00:e6:8f:47:44`）与节点 mlx5_0 GUID（`5200e6fffe8f4744`）**同源**——就是那块物理网卡
- multus-daemon 日志逐条记录 `Add: …:default/roce-net-fabric1(roce-net-fabric1):fabric1`（含 netns 路径与 MAC），每条伴随 K8s Event `AddedInterface`；9 个接口约 4 秒完成

**与 RDMA 的对比**：Fabric 整卡独占（网卡离开宿主机），RDMA 能力共享（网卡留下、verbs 按额度分发）。

### 5.5 共享存储的传递链（fuse + mount propagation）

**组件链**（时序，箭头=传递物）：

```
rclone-ds（节点常驻）──fuse 挂载 /mnt/ds（shared:722）──→ 内核
Pod spec: hostPath + mountPropagation:HostToContainer
kubelet ──挂载请求──→ containerd ──bind mount──→ runc（容器内出现 /shared）
```

**交叉验证**：

1. 节点 `/proc/<rclone-pid>/mountinfo`：`/mnt/ds` 标记 `shared:722`（Bidirectional 回传宿主机）
2. Pod 内 `mount`：`ds:rs-hpc on /shared type fuse.rclone`——与节点同一挂载
3. 跨节点读写：GPU Pod 写 → CPU 节点 Pod 约 4 秒读到，bucket 同步一致（4.2 节实测）

**是否用到 CSI：没有**——hostPath 直指目录，无 PVC/PV/StorageClass；`csi-do-node`（DOKS 块存储 CSI）在岗但未参与。原因：对象存储非块设备，选"基础设施先行"旁路模式。

### 5.6 是否使用 CDI 接口？（实测：未使用）

CDI（Container Device Interface）是让"驱动定义设备注入规格、runtime 按规格展开"的标准——注意它**约定的是文件格式与存放位置（`/etc/cdi` 等），不是 socket 调用接口**：驱动写 spec 文件，runtime 读文件展开，双方无交互。本集群实测**设备类注入（GPU/RDMA）都没走 CDI**（Fabric/存储本就无设备注入环节），四条证据：

| 检查项 | 实测结果 | 含义 |
|---|---|---|
| OCI spec `linux.devices` | 全部为显式 major/minor（如 card0 = 226:0），无 `driver: cdi` | 设备由 kubelet 直接注入设备号，经典 Device Plugin 路径 |
| 容器 annotations | 无任何 `cdi.k8s.io/*` 注解 | kubelet 未向 CRI 传递 CDI 设备 ID |
| `/etc/cdi`、`/var/run/cdi` | **目录不存在** | 节点上无 CDI spec 文件，没有组件生成过 CDI 规格 |
| kubelet checkpoint `AllocResp` | 经典 `Mounts + Envs + ID` 三元组 | 插件 Allocate 响应中无 CDIDevice 字段 |

值得注意：containerd 配置 `enable_cdi = true`、`cdi_spec_dirs` 已设——**runtime 侧 CDI 能力是就绪的**，未用的只是插件侧：`amd-gpu-device-plugin:1.31.0.10` 和 RDMA shared plugin（v1.5.4）均为经典模式。

与 DRA 的对照（后续重做 DRA 实验时验证）：DRA 驱动在 K8s 1.37 中通常以 CDI 输出设备规格（驱动生成 CDI spec → kubelet 只传设备名 → containerd 按 spec 展开）。届时可用同样方法（查 `/etc/cdi`、annotations、devices 的 driver 字段）对比两条链路。

### 5.7 四条链路总览

| | GPU | RDMA | Fabric 网卡 | 共享存储 |
|---|---|---|---|---|
| 提供组件 | amd-gpu-device-plugin | rdma-shared-dp-ds | Multus + NAD（host-device） | rclone-ds（fuse） |
| API 接口 | `resources.limits` | `resources.limits` | Pod annotation | volume + mountPropagation |
| 分配粒度 | PCIe 地址级 | verbs 设备共享额度 | 整块物理网卡 | 目录级（bucket 整体） |
| 内核机制 | OCI devices + cgroup | OCI devices + cgroup | netns 迁移 | mount propagation |
| 独占/共享 | 独占 | 共享 | 独占 | 共享（最终一致，异步） |
| 节点侧残留 | 设备仍在（cgroup 隔离） | 网卡+设备都在 | 网卡消失（进了 Pod） | 挂载常驻节点（Pod 只是看） |
| 传递的本质 | 设备节点（字符设备） | 设备节点（字符设备） | 物理接口 | 挂载树 |

> 四条链路归结为三种内核机制：**设备节点注入**（GPU/RDMA，cgroup 隔离）、**网络命名空间迁移**（Fabric，物理搬家）、**挂载传播**（存储，树形引用）。K8s 的"资源"概念在这些机制之上做了统一的调度抽象。

## 附录

[↑ 返回目录](#目录)

- DOKS Changelog: https://docs.digitalocean.com/products/kubernetes/details/changelog/
- DOKS 支持 GPU 与动态资源分配（DRA）: https://docs.digitalocean.com/products/kubernetes/details/supported-gpus/#dynamic-resource-allocation
