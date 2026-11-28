# DRA 原理（阶段二概念集）

动态资源分配（Dynamic Resource Allocation）的原理与分析，基于本集群 DRA 启用后的实测（`basic2.md`）。阶段一 device-plugin 基线的原理见 `concepts1.md`——本文处处与其对照。

组织顺序：**一、是什么**（思想 → 本集群形态 → slice 详解 → 通用框架与生态 → DOKS 落点）；**二、调度**（决策前移与就绪门控）；**三、注入**（CDI 概念 → 链路实测 → 驱动循环 → NRI）；**四、对照**（与 device-plugin 基线逐层对照）。

## 目录

**一、DRA 是什么**
- [1.1 核心思想与对象模型](#11-核心思想与对象模型)
- [1.2 本集群的实测形态](#12-本集群的实测形态)
- [1.3 ResourceSlice：设备的结构化描述](#13-resourceslice设备的结构化描述)
- [1.4 通用设备框架：适用面与边界](#14-通用设备框架适用面与边界)
- [1.5 DOKS 落点：三类拓扑对齐的现状与路径](#15-doks-落点三类拓扑对齐的现状与路径)

**二、调度**
- [2.1 设备决策前移：从 kubelet 到调度器](#21-设备决策前移从-kubelet-到-调度器)（含 readiness 污点门控）

**三、注入**
- [3.1 CDI 是什么：规范而非组件](#31-cdi-是什么规范而非组件)
- [3.2 CDI 注入链路：实测](#32-cdi-注入链路实测)
- [3.3 驱动工作模式：PrepareResourceClaims](#33-驱动工作模式prepareresourceclaims)
- [3.4 NRI：runtime 侧的修改钩子](#34-nriruntime-侧的修改钩子)

**四、对照**
- [4.1 与 device-plugin 逐层对照](#41-与-device-plugin-逐层对照)
- [4.2 基线痛点 → DRA 解法](#42-基线痛点--dra-解法)

## 一、DRA 是什么

### 1.1 核心思想与对象模型

device-plugin 的世界只有两个原语：**整数账本**（Node allocatable）和**不透明注入物**（Allocate 返回的 Mounts/Envs）。DRA 把"设备"变成**一等 API 对象**，四个对象各司其职：

```
DeviceClass           "这类设备怎么用"——厂商定义，集群级一次（gpu.amd.com）
ResourceSlice         "节点上有哪些设备、各自什么属性"——驱动发布，节点级
ResourceClaimTemplate "应用要什么"——用户声明，可带属性/拓扑约束
ResourceClaim         Pod 绑定的具体请求 → 调度器按 claim 从 slice 中选设备
```

与基线（concepts1 1.2）的数据链对照：capacity 整数被 ResourceSlice 替代，**调度器 watch 的从"数字"变成"设备目录"**——这是整个演进的第一性变化，其余差异全部由此派生。

### 1.2 本集群的实测形态

DOKS 1.37 的 DRA（resource.k8s.io/v1）实测要点：

- **API 组**：`resource.k8s.io/v1`（注意不是早期版本的 `dra.resource.k8s.io`；deviceclass / devicetaintrules / resourceclaims / resourceclaimtemplates / resourceslices 五类齐备）
- **内置 API，不是 CRD**（2026-11-28 实测验证）：`kubectl get crd` 查无 resource.k8s.io，`kubectl api-resources --api-group=resource.k8s.io` 直出五类——这是 DRA 能进调度视野的命门：内置对象调度器**原生理解**（结构化参数直接进过滤/打分插件）；若做成 CRD，调度器只能看到不透明 YAML。对照：Multus 的 NAD 就是 CRD，所以调度器对网卡失明（concepts1 3.3 的"资源 vs 配置"缺口）
- **DeviceClass** 带 `extendedResourceName: amd.com/gpu`——DO 的集成形态：DeviceClass 包装扩展资源名，兼容旧统计口径（监控、配额仍可按 amd.com/gpu 读数）；selector 为 CEL 表达式 `device.driver == 'gpu.amd.com'`
- **驱动**：`amd-gpu-dra-driver` v1.0.1（DaemonSet，nodeSelector `dra-enabled=true`）——扫描设备、发布 slice、准备 claim
- **启用代价**：GPU 节点回收重建（打 `dra-enabled` 标签，只能节点创建期注入——规律同 concepts1 1.3：加法要重建，减法原地）

### 1.3 ResourceSlice：设备的结构化描述

本集群 slice `00000-gpu.amd.com-rs-mi325x8-pool-36j1aw-r5k4s` 发布 8 个设备，每个设备是一个**属性字典**（单设备取样）：

```yaml
attributes:
  deviceID: "0x74b9"                  # MI325X
  driverVersion: "6.19.14"           # amdgpu 内核驱动版本
  numaNode: 1                         # NUMA 亲和
  partitionProfile: "spx_nps1"        # GPU 分区档位
  resource.kubernetes.io/pciBusID: "0000:a3:00.0"
  resource.kubernetes.io/pcieRoot: "pci0000:a0"
  type: "amdgpu"
capacity:
  computeUnits: 304
  memory: 261824Mi
```

对比基线（concepts1 2.1）：这些信息在 device-plugin 时代**只存在于 kfd sysfs 里，任何调度组件都看不见**。DRA 把它们提到 API 层，三个直接后果：

1. Pod 可以声明"要 304 CU 的卡"或"NUMA 1 的卡"——**按属性要设备**而非按数量
2. 调度器打分时可见 PCIe root/NUMA——"网卡邻近 GPU"（concepts1 3.3 指出的缺口）有了表达的地方
3. `partitionProfile` 进对象意味着**GPU 分区/虚拟化**（一张卡切 SPX/CPX 档）天然可建模——device-plugin 模式完全表达不了

**谁创建、怎么读**：创建者是节点上的 DRA 驱动（kubelet-plugin DaemonSet），就绪后在节点本地扫硬件、把结果写进 API——slice 名里的 `rs-mi325x8-pool-36j1aw` 就是节点名，**节点重建会换新 slice**（查询以 `kubectl get resourceslice` 实时为准）。账本的存储位置随之迁移：从基线的**节点本地私有**（kubelet 内存 + checkpoint，见 concepts1 1.3）变为 **etcd 里的普通 API 对象**——`kubectl` 全集群可见，这是"查 GPU 分给了谁不用再 SSH 节点"的根据。注意存储视图是**扁平裸键**（kubectl 所见），CEL 所见的是调度运行时合成的嵌套视图（2.1）。

### 1.4 通用设备框架：适用面与边界

DRA 不只针对 GPU。ResourceSlice 的 device 只是 `driver + attributes` 的抽象，处理一切"有属性、需要调度决策"的设备。判断标准一句话：**分配时需要属性参与决策吗？**——需要 → 整数账本表达不了 → DRA 的用武之地；能用"给我 N 个"完整描述 → 留在传统 resources 更简单。

生态实测（官方/产业驱动一览）：

| 驱动 | 设备建模 | 关键属性/进展 |
|---|---|---|
| GPU（本集群在用） | 独占 GPU | PCIe/NUMA/分区/容量 |
| [dra-driver-cpu](https://github.com/kubernetes-sigs/dra-driver-cpu)（实验性） | **独占 CPU**，grouped 模式按 NUMA/socket 聚合 | socket/NUMA/LLC/P核E核；与 CPUManager 静态策略互斥，CDI + **NRI** 设 cpuset |
| [dranet](https://github.com/kubernetes-sigs/dranet)（活跃维护） | 网络设备（RDMA NIC/SR-IOV VF） | DRA 调度 + **NRI** 配网；v1.5.0（2025-10）已落地 GKE GPUDirect RDMA、Azure MI300X/GB300、Oracle OKE；NIC 以 `dra.net` 厂商域发布；Azure MI300X 实测 CEL selector 选同 NUMA NIC 比 跨 NUMA **42.5 vs 6.1 GB/s（7×）**，8 NIC 全用 ~78 GB/s——"网卡邻近 GPU"缺口的量化答案 |
| **CXL 内存**（产业前沿，2025） | 可组合内存 region | **Seagate 论文**：多 vLLM 实例经 CXL 共享 KV-cache，TTFT 降 5.5~36.6×（机制见下段）；**CoHDI**（CNCF Sandbox，IBM/Fujitsu/Red Hat/NEC）：composable-dra-driver 把 GPU/DPU/CXL/NVMe 统一发布进 slice；**OCP 白皮书**（Samsung/Intel/Meta 等）：推参考架构标准化 |

**CXL：为什么是 DRA 的下一个战场**（表中最后一行的展开）。CXL 是 PCIe 上的内存互联协议，把扩展内存（或远端内存池）挂成本机可见内存——**访问时延介于本地 DRAM 与网络之间**。它解锁的形态是**多主机共享同一物理内存区域**——LLM 推理的真实痛点正落在这：KV-cache（注意力的 K/V 缓存，长上下文下常占掉比模型权重还多的显存）锁在单卡 HBM 里，同一 prompt 被多节点重复 prefill。Seagate 论文的机制链（三个角色拼一条线）：

```
驱动：按需组装内存 region（把池里的物理内存拼成定制的内存块）
  → 以 DAX 设备暴露（/dev/dax*：应用可 mmap 直接访问、绕开页缓存的字符设备）
  → CDI 把设备注入容器（vLLM 拿到一块"比网络快得多"的共享内存）
```

这条链恰好复用本集群已实测的全部机制：type-3 设备 = PCIe 地址 + 容量 + 带宽/时延档位（与 GPU slice 的 `capacity.memory` 字段同构）→ slice 描述 region、claim 声明容量、CDI 注入 DAX 设备——**"多主机共享内存"这个现有资源体系完全无法表达的新形态，恰好由 DRA 补位**。

两个补充观察：

- **CPU 为什么默认不进 DRA**：套用开头的判断标准——CPU 是连续可切的同质资源，requests 整数已是恰当抽象（CPU Manager 体系完整），不需要属性参与决策。例外是"独占 CPU 且要与其他设备拓扑对齐"的高性能场景——拓扑对齐正是整数说不清的部分，dra-driver-cpu 就是为此的实验路径
- **本集群 RDMA 的三个层次缺省状态**：①设备插件（`rdma/fabricX` 额度）**默认在跑**——fabric 机型标配，无 doctl 开关，GPU 节点回收重建都不动它（basic2 1.2 实测）；②整卡直通（Multus+NAD）组件半缺省，NAD 要自建；③**DRA 化（dranet）未装**——"能拿"开箱即用，"按 NUMA/拓扑挑选"需要额外部署 v1.5.0 Helm chart 并发布 DeviceClass/slice。若做 dranet 实验，需实测它与 `rdma-shared-dp-ds` 的共存/互斥（两者都注入 uverbs；dranet 的 IPVLAN 模式自带 "RDMA shared netns mode" 对接层）

### 1.5 DOKS 落点：三类拓扑对齐的现状与路径

本集群在生态里的落点（2026-11-28）：NRI 已实测启用（见 3.4），CPU 驱动与 dranet **可以部署**（当前未装）。三类"拓扑对齐"的现状与路径：

| 对齐需求 | 现状 | 路径 |
|---|---|---|
| GPU↔GPU 同域 | ✅ DRA matchAttribute 约束（本集群已实测，basic2 3.1 写法 A/B） | 已走通 |
| CPU↔GPU 同域 | 暂用容器内 numactl `--cpunodebind`（见 basic2 3.4） | 升级路径：部署 dra-driver-cpu（实验性，待验证） |
| GPU↔NIC（GPUDirect RDMA） | ❌ 暂未做 | 升级路径：部署 dranet v1.5.0（未实测） |

## 二、调度

### 2.1 设备决策前移：从 kubelet 到调度器

基线的分工（concepts1 1.4 收束语）：**调度器发额度、kubelet 发设备**——"哪 8 块"在绑定后才由 kubelet 调 Allocate 决定。DRA 把这一步前移：

```
device-plugin：调度器选节点（数量够） → kubelet 调 Allocate 选设备（无属性信息）
DRA：          调度器选"节点+设备"（按 claim 属性从 slice 中筛选+打分）
               → kubelet 按调度结果兑现（PrepareResourceClaims）
```

语义差别在失败模式上最清楚：基线里设备不满足需求要到 kubelet 阶段才失败（Pod 反复重建）；DRA 里属性不匹配在调度阶段就被过滤（Pod Pending，原因明确）。这是 concepts1 1.4"交接内容"改变的具体形态。

**Claim 写法要点（本集群实测，basic2 3.1）**：slice 存储视图是扁平裸键（kubectl 所见），调度运行时提供**厂商/标准命名空间嵌套视图**——CEL 必须用嵌套写法（`device.attributes["gpu.amd.com"].numaNode == 1` ✅；裸名+`.int/.string` 后缀运行时炸、裸名直比编译不过、`device.name` 无此字段）；constraints 的 `matchAttribute` 必须全限定名（`gpu.amd.com/numaNode` ✅）。另一条易误判点：本机 **8 卡 8 个独立 PCIe 根**（每 MI325X 独享根复合体）——"两卡同根"类约束在本机不可满足，`cannot allocate all claims` 是拓扑的正确回答而非 bug；本机有意义的亲和单位是 **NUMA**（2 域 × 4 卡）。

**同一前移的另一个维度——设备就绪的门控**（实测新现象）：DRA 节点重建期间带两条 NoSchedule 污点 `readiness.k8s.io/DOKSAmdGpuReady=pending`、`DOKSCriticalComponentsReady=pending`（API 支撑是内置的 `DeviceTaintRule`），驱动就绪后自动移除。对照基线：device-plugin 时代节点 Ready 即可调度，GPU Pod 可能落在"驱动还没就绪"的节点上靠重试兜底；DRA 时代**"设备可用"成为节点可调度的前置条件**——就绪信号从"事后重试"变成"事前门控"（污点）。与决策前移一脉相承：整条链的确定性都在往调度侧收。

## 三、注入

### 3.1 CDI 是什么：规范而非组件

CDI 是**规范（spec）+ Go 库，不是运行组件**——定义"设备如何描述成文件、runtime 如何按文件展开"，自己不跑进程。三个层次：①YAML 规范（`cdiVersion/kind/devices/containerEdits`）②读写校验的 Go 库 ③使用它的组件（生产者写 spec、消费者读 spec）。`containerEdits` 是灵魂：**设备 = 一组容器编辑项**（设备节点/env/挂载/权限），谁引用设备名，runtime 就把编辑项合并进 OCI spec。

**"I" 是契约不是 socket**：CDI 的 Interface 只约定文件格式、存放位置（`/etc/cdi` 静态 / `/var/run/cdi` 动态）、命名规则（`<vendor>-<class>.yaml`）和引用语法（`vendor.com/class=device` 字符串）——没有 socket、没有 daemon、没有新协议。驱动写文件、runtime 读文件，**双方从不见面**；对照 device-plugin 的接口是真 gRPC socket（kubelet 主动调插件，concepts1 1.2）。这也解释了为什么检验"走没走 CDI"的方法就是查目录和文件——**CDI 的全部本体就是那些文件**。

四条关系边界：

```
生产者（写 spec 到 /etc/cdi、/var/run/cdi）：
  DRA 驱动（本集群实测）· NVIDIA Container Toolkit · CDI 模式的 device plugin
传递者（只传设备名）：kubelet → CRI annotations → runtime（"k8s.gpu.amd.com/gpu=common"）
消费者（读 spec、展开）：containerd(enable_cdi=true) · CRI-O · crun · podman
执行者（完全不知情）：runc——看到的只是普通 OCI devices/env/mounts
```

1. **vs OCI**：不替代 OCI，是 OCI 的"宏展开器"——设备名（高层引用）翻译成 OCI 低层字段
2. **vs CRI**：CDI 设备以注解过境——阶段一 5.6 查"无 cdi.k8s.io 注解"就是查这层
3. **vs DRA**：DRA 不强制 CDI，但在 GA 结构化参数下 **CDI 是事实标准出口**——ResourceClaim 的分配结果引用的就是 CDI 设备名，注入物从每次 gRPC 现场响应变成文件（可缓存、可审计、跨 runtime 复用）
4. **vs device-plugin**：**可选的替代出口**——DP 的注入实际有三种形态：①经典直注（kubelet 塞设备号，本集群 AMD 插件即此，basic1 5.6）；②toolkit hook（`runtimeClassName: nvidia` + nvidia-container-runtime 替身改写 OCI spec，NVIDIA 常见）；③CDI 模式（Allocate 返回 CDI 设备名而非裸 Mounts）——经典插件可经 ③ 渐进迁移，不必先 DRA 化

解决的问题：没有 CDI 的世界（阶段一实测）每个厂商各自发明注入物格式，runtime 逐家适配；标准化后生产消费解耦、声明式可审计（节点 `ls /var/run/cdi` 即知可注入设备——我们正是这样发现 DRA 走 CDI 的）、跨 runtime 可移植。

> 定位：CDI 是设备的"食谱"标准——驱动写食谱（YAML），kubelet 传菜名，runtime 照食谱下厨，runc 不知道食谱存在。与 OCI/runc 的关系同构：协议与执行。

### 3.2 CDI 注入链路：实测

阶段一实测 device-plugin **不走 CDI**（basic1 5.6 四条证据）；DRA 启用后实测 `/var/run/cdi/` **出现驱动生成的 spec**：

```yaml
# /var/run/cdi/k8s.gpu.amd.com-gpu_common.yaml（kind: k8s.gpu.amd.com/gpu）
cdiVersion: 0.3.0
devices:
  - name: common
    containerEdits:
      env: [KUBERNETES_NODE_NAME=…, DRA_RESOURCE_DRIVER_NAME=gpu.amd.com]
```

两条链路的注入分工对照（补齐 concepts1 1.2"边界挪位"的预言）：

| | device-plugin | DRA |
|---|---|---|
| 注入物定义 | 插件 Allocate 返回（每次 Pod 创建时 gRPC 现场） | **CDI spec 文件**（驱动按设备生成，节点常驻） |
| kubelet→runtime | 透传 Mounts/Envs（不透明） | 只传 CDI 设备名（`vendor/class=device`） |
| runtime 侧 | 按 CRI devices 直配 major/minor | containerd 读 spec **按声明展开**（enable_cdi=true 在阶段一就已就绪，等的就是它） |
| 可移植性 | 注入物绑死在 gRPC 响应里 | spec 是标准文件——换 runtime（如 podman）也认 |

"common"设备只注入环境变量——**per-GPU 的设备节点注入在 claim 准备时动态生成**。已实测（basic2 3.1）：驱动为每个 claim 生成专属 CDI spec（`/var/run/cdi/k8s.gpu.amd.com-gpu_<claimUID>.yaml`），内容为分配到的设备节点（card32/renderD160/kfd…，按设备名一一对应）；最终 OCI spec 中 devices 为展开后的显式 major/minor（无 `driver: cdi` 字段残留），即 CDI 展开发生在 runtime spec 生成之前——链路确认：**驱动写 spec → kubelet 传设备名 → containerd 按 spec 展开为 OCI devices**。版本细节（2026-11-28 节点实测）：common spec 为 `cdiVersion: 0.3.0`，per-claim spec 为 **0.5.0**——两种 spec 由驱动不同代码路径生成，版本号不同属正常。

### 3.3 驱动工作模式：PrepareResourceClaims

DRA DaemonSet 日志（每 10s 一条）：

```
PrepareResourceClaims is called: number of claims: 0
```

解读：这是 DRA 驱动的 **node-local 工作循环**——kubelet 周期性把"分到本节点的 claim"交给驱动准备（生成 CDI 规格、分配具体设备）。与基线的 Allocate（一次性、请求驱动）不同，Prepare 是**持续调和**：claim 变化、驱动重启都能重新收敛，方向上更像 controller 的 reconcile（concepts1 1.1 的负反馈循环）。

### 3.4 NRI：runtime 侧的修改钩子

**NRI（Node Resource Interface）**是 containerd/CRI-O **内置**的插件框架：外部插件经 socket 挂进 runtime，在 Pod/容器生命周期的关键节点（`RunPodSandbox`、`CreateContainer`、`UpdateContainer`…）被回调，**可以在容器启动前修改 OCI spec**——cgroups（cpuset）、挂载、设备、环境变量。两个定位：

- 它管的是**设备注入之外的"容器配置改造"**：CDI 展开设备节点（注入），NRI 改容器其余运行参数（绑核、网络配置、资源限额）
- 它是**钩子协议，不是文件契约**：与 CDI 相反——NRI 插件是活进程，runtime 主动回调（对照 concepts1 1.2 的 device-plugin gRPC：也是 socket + 回调，但那是 kubelet 侧；NRI 钩在更下游的 containerd/CRI-O）

**DRA 生态为什么需要它**：DRA（经 CDI）能把设备文件注入容器，但有些"配给"不是设备文件：

| 场景 | 需要 NRI 的原因 |
|---|---|
| dra-driver-cpu | 独占 CPU 的分配结果要**写进容器 cgroup 的 cpuset**——不是设备注入，是 cgroup 修改 |
| dranet | RDMA/SR-IOV VF 分配后要做**网络配置**（netns 接口、路由）——超出 CDI 的"设备节点 + env + 挂载"三类编辑项 |

> **DOKS 现状（2026-11-28 实测，containerd 2.3.6）**：NRI **已启用**——`config.toml` 中 `[nri] disable = false`，`/var/run/nri/nri.sock` 存在且 containerd 正在 LISTEN，插件目录为空（框架就绪、零插件挂载）。因此 dra-driver-cpu 与 dranet 的 NRI 阻塞不存在——插件只需 hostPath 挂 `/var/run/nri/nri.sock` 即可注册，**无需修改 containerd 配置**。两个驱动在 DOKS 上未跑起来的原因是"未部署、未实测"：dranet 要装 Helm v1.5.0 并发布 DeviceClass/slice；dra-driver-cpu 仍是实验性；两者与 containerd 2.3 的 NRI API 兼容性未验证。

**三兄弟分工**（DRA 时代的节点侧三件套）：

```
DRA 驱动   决定"分给谁"（PrepareResourceClaims，发布 slice、写 CDI spec）
CDI        展开"注入什么设备"（文件契约，runtime 按声明展开）
NRI        改造"容器还要怎么配"（钩子协议，runtime 回调插件改 OCI spec）
```

## 四、对照

### 4.1 与 device-plugin 逐层对照

按 concepts1 的四部分框架逐层对比：

| 层 | device-plugin（concepts1） | DRA（本集群实测） |
|---|---|---|
| 发现（2.1） | 插件扫 kfd sysfs → 注册整数 | 驱动扫设备 → 发布 ResourceSlice（属性全量） |
| 上报（1.2） | kubelet 写 Node.allocatable=8 | slice 是独立 API 对象；allocatable 里 amd.com/gpu 键消失 |
| 调度（1.1/1.4） | 数量过滤 → 绑定后 kubelet 选设备 | **调度器按 claim 从 slice 选设备**，属性可进打分 |
| 记账（1.3） | kubelet checkpoint（节点本地） | ResourceClaim 本身是 API 对象（etcd 里、全集群可见） |
| 注入（1.4 + 2.1/2.2） | Allocate 返回 Mounts → OCI 直配 | **CDI spec** → containerd 按声明展开 |
| 就绪门控 | 无（靠 Pod 重试） | readiness 污点（驱动就绪前节点不可调度） |

### 4.2 基线痛点 → DRA 解法

concepts1 各条记录的基线痛点，在 DRA 中的对应解法：

| 基线痛点（出处） | DRA 解法 |
|---|---|
| 调度器只见整数，拓扑/NUMA 不可见（1.2） | ResourceSlice 属性进调度打分（1.3） |
| 多资源协同表达不了："网卡邻近 GPU"（3.3） | 同一 claim 体系下可跨驱动声明约束——dranet 已给出官方实现与量化收益（1.4） |
| kfd 全局共享，多 Pod 分卡隔离弱（2.1） | per-claim CDI spec 按分配收窄——已实测：每 claim 生成专属 spec，容器内只见分到的卡（basic2 3.1） |
| 分配记录只在节点 checkpoint，排障要 SSH（1.3） | ResourceClaim/ResourceSlice 全在 API，kubectl 可查 |
| 驱动版本/分区等设备状态全在节点本地（2.1） | driverVersion/partitionProfile 成为对象字段（1.3） |

**基线的哲学没变**（concepts1 1.2：通用机制 + 厂商知识）——DRA 仍由厂商驱动提供设备知识，变的只是知识的载体：从"gRPC 响应里的不透明结构"升级为"API 对象里的结构化数据"。

## 附录

- DOKS DRA 文档: https://docs.digitalocean.com/products/kubernetes/details/supported-gpus/#dynamic-resource-allocation
- KEP: Dynamic Resource Allocation (kubernetes/enhancements#4381)
- kubernetes-sigs/dra-driver-cpu: https://github.com/kubernetes-sigs/dra-driver-cpu —— DRA 的 CPU 驱动（实验性）
- kubernetes-sigs/dranet: https://github.com/kubernetes-sigs/dranet —— DRA 的网络驱动
- DRANET 文档站: https://dranet.sigs.k8s.io/docs/quick-start/ —— 安装（Helm v1.5.0）与 slice 字段
- DRANET GKE GPUDirect RDMA: https://dranet.sigs.k8s.io/docs/user/gke-rdma/
- DRANET Azure MI300X 示例: https://github.com/kubernetes-sigs/dranet/blob/main/examples/azure_aks_examples/mi300x/README.md —— GPU（gpu.amd.com）+ ConnectX VF（dra.net）双 DRA 驱动协同，NUMA 对齐 7× 带差实测
- CDI 规范: https://github.com/cncf-tags/container-device-interface
- Seagate Composable CXL Memory as K8s-Native Shared Memory（arXiv 2025）: https://arxiv.org/html/2609.10790 —— DRA 驱动建模 CXL 内存：region 组装 → DAX → CDI 注入，vLLM KV-cache 共享实测
- CoHDI（CNCF Sandbox）: https://kanywst.github.io/cncf-atlas/tools/cohdi/history —— 可组合基础设施（GPU/DPU/CXL/NVMe 进 ResourceSlice，联动 KEP-5007）
- OCP CMS Memory Fabric Orchestration 白皮书: https://www.opencompute.org/documents/ocp-cms-memory-fabric-orchestration-architecture-white-paper-12192025-pdf/ —— K8s + CXL 参考架构标准化
- Jackrabbit Labs: Kubernetes on CXL: https://blog.jrlabs.io/posts/2024-10-25-jrl-ocp-presentation/ —— NRI 路线的 CXL 内存接入
