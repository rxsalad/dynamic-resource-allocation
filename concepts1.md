# DRA 实验概念集（阶段一：device-plugin 基线）

实验中的重要概念与原理，每条 = 概念 + 关键点 + 证据。操作与观测见 `basic1.md`。

组织原则：**机制讲一次，设备只讲差异**。

- **一、K8s 通用机制**——决策与注入中与设备无关的部分（账本、watch、checkpoint、接力、注入流水线）。以 GPU 为例证，换成任何设备插件同样成立。
- **二、设备特有部分**——GPU/RDMA 在通用模板之上的差值（扫描源、驱动形态、共享模型）。
- **三、网络** / **四、存储**——另两条传递链（不走设备插件通道）。

## 目录

**一、K8s 通用机制**
- [1.1 调度器与 controller 的区别](#11-调度器与-controller-的区别)
- [1.2 账本链：设备数量如何到达调度器](#12-账本链设备数量如何到达调度器)
- [1.3 调度器的状态存储与重启重建](#13-调度器的状态存储与重启重建)
- [1.4 接力与通用注入流水线](#14-接力与通用注入流水线)

**二、设备特有部分**
- [2.1 GPU：kfd 扫描与驱动两半](#21-gpukfd-扫描与驱动两半)
- [2.2 RDMA：分组注册、伪 ID 与超卖](#22-rdma分组注册伪-id-与超卖)
- [2.3 GPU vs RDMA 差异总表](#23-gpu-vs-rdma-差异总表)

**三、网络**
- [3.1 kubelet 委托 Multus 配置多网卡](#31-kubelet-委托-multus-配置多网卡)
- [3.2 kubelet/containerd/runc 与容器网络的创建](#32-kubeletcontainerdrunc-与容器网络的创建)
- [3.3 资源与配置：RDMA 的双路径](#33-资源与配置rdma-的双路径)

**四、存储**
- [4.1 mount propagation 三种语义](#41-mount-propagation-三种语义)
- [4.2 旁路存储：为什么不用 CSI](#42-旁路存储为什么不用-csi)

## 一、K8s 通用机制

### 1.1 调度器与 controller 的区别

调度器**不是 controller**，两者是并列的控制面组件。判断标准是**负反馈循环**（watch → compare → act，让 actual 逼近 desired）：

| | controller | 调度器 |
|---|---|---|
| 职责 | 持续收敛实际状态到期望状态 | 一次性决策：给 Pod 选节点 |
| 输出 | 创建/删除其他对象 | 只写 `pod.spec.nodeName` |
| 循环 | 无限 reconcile，偏离就纠正 | 单次决策，不回头修正 |

- 调度器没有"期望节点"概念：Pod 驱逐后不由它纠正，而是新 Pod 重新调度
- 反例：**kubelet 才有真正的 reconcile 循环**（让节点容器与 spec 一致），但它在节点上，不在控制面
- 协作链：ReplicaSet controller 造 Pod（无 nodeName）→ 调度器写 nodeName → kubelet 兑现

**关联 DRA**：device-plugin 模式下调度器只看数量；DRA 把设备属性/拓扑纳入调度打分——核心演进。

### 1.2 账本链：设备数量如何到达调度器

调度器不发现硬件，只读 Node 对象账本；账本是 kubelet 写的。**没有任何组件直接读写 etcd**——etcd 只属于 API Server（校验、准入、乐观并发控制都发生在这一层）。整条链：

```
硬件 ─①插件扫描→ ─②gRPC 注册/长连接上报→ kubelet ─③PATCH 经 API Server 写 etcd：Node.capacity
调度器 ─④WATCH API Server→ 内存缓存 → 绑定后本地扣减"已用量"
```

**②的协议细节（K8s device plugin API，设备无关）**——gRPC，纯本机 unix socket，双向各拨一次：

```
注册（插件→kubelet）：拨 kubelet.sock，Register(资源名, endpoint)
服务（kubelet→插件）：拨插件 socket
  ListAndWatch() ← 服务端流长驻：设备清单 + 健康状态
  Allocate()     ← 传 DeviceIDs，返回注入物（Mounts/Envs/DeviceSpec）
```

- 插件死 → socket 消失 → kubelet 超时置 unhealthy；插件重启重新 Register 即恢复
- 注册（节点内私有协议）与 Node 的 capacity（kubelet 写 API）是两回事——**上报线与账本是两段**

**关键点**：

1. kubelet 是唯一记账人；Node 对象是调度器唯一数据源（手改 capacity 能"骗过"调度器，因为它不接触硬件）
2. `allocatable` 不随分配下降（总量口径）；**"已用几个"是派生事实**——kubelet 不上报（本地只有 checkpoint 与 PodResources API），调度器自己扣减 Pod 的 requests。不设中心化用量计数器的原因：用量可从 etcd 的 Pod 事实精确推导，另立计数器会引入第二事实源，且事件延迟时可能双重分配——只有调度器一个记账人
3. 任何一层中介（插件扫描/kubelet 上报）断掉，调度器就"看不见"设备

**设计原理：kubelet 通用协议 vs 厂商知识**。kubelet 只懂设备插件协议（资源名、ID、Allocate、透传），不知道 `amd.com/gpu` 是什么；注入哪些设备文件、怎么检测健康，全部硬编码在厂商插件里——同一版 kubelet 因此能支持一切设备，插件只是"硬件 → 设备文件"的翻译器（驱动形态见 2.1/2.2）。代价：注入物不透明、调度器只见整数；**DRA 是再平衡**：结构化设备描述进 API，"注入什么"仍归厂商驱动——分工哲学不变，边界挪位。

**证据**：启用插件前后 `allocatable` 从无到 `amd.com/gpu=8`；部署 GPU Pod 后仍为 8。`/var/lib/kubelet/device-plugins/` 下实测见 `amd.com_gpu` socket；checkpoint 的 AllocResp 即 Allocate 返回值的持久化。

**关联 DRA**：调度器只看到整数；DRA 的 ResourceSlice 把设备属性（拓扑/NUMA/链路）放进调度视野，②③两步被 ResourceSlice 一条替代。

### 1.3 调度器的状态存储与重启重建

**调度器没有数据库，状态全在内存**；绑定决策写回 API（etcd 是唯一持久层）。

**重启恢复 = 重读 API 里的 Node 和 Pod 两类对象（经 API Server），别无其他**：

- ①LIST 全量 → 重建缓存与队列：**总量从 Node 读**（持久在 etcd），**已用量从 Pod 现场重算**（Σ 已绑定该节点的 Pod 的 requests，派生事实天然可重算，不会双配）；待调度队列 = 无 nodeName 的 Pod
- ②从该 resourceVersion 续 watch，增量不丢

窗口期新 Pod 排队不丢；调度器 HA 用 leader election 保证账本唯一。反向检验：如果恢复还需要第三样东西，说明有状态泄漏。

三组件恢复策略——**状态放真源，组件可重建**：

| 组件 | 恢复方式 | 真源 |
|---|---|---|
| 调度器 | list 全量重建 | etcd |
| kubelet | 读本地 checkpoint | 节点本地事实（设备分配不在 etcd） |
| 设备插件 | 重扫 sysfs | 硬件本身 |

这也是 DOKS 敢直接回收重建 GPU 节点的机制根据：节点本身可抛弃。查"节点有多少 GPU"用 kubectl（etcd），查"GPU 分给了谁"上节点看 checkpoint。

**checkpoint**：kubelet 设备管理器的本地账本文件（`/var/lib/kubelet/device-plugins/kubelet_internal_checkpoint`，纯 JSON，不在 etcd）。内容 `PodDeviceEntries`（每容器分到的设备 ID 清单）+ `AllocResp` 缓存。**存在的理由**：设备分配只存在于插件和 kubelet 的内存里，etcd 只记数量不记"哪几块"——没有它，kubelet 重启会忘记分配、可能双重分配。三个边界：节点绑定（Pod 迁走即被垃圾回收，"分给了谁"只能在所在节点回答）；只管设备插件（CPU/内存管理器另有各自文件）；排障终点站（追到这里才见到具体设备）。

### 1.4 接力与通用注入流水线

调度器选定节点后：写 `pod.spec.nodeName`、本地扣减缓存，**使命结束不再回头**；后续全部由该节点 kubelet 接棒：

```
调度器：过滤→打分→绑定→写 nodeName      （对未来负责：选哪）
━━━━ 单向 watch 交接，无握手协议 ━━━━
kubelet：watch 到"分给我的 Pod"→ 实施  （对现在负责：兑现）
```

**关键点**：交接是单向的、纯 watch 驱动——kubelet 不需要通知调度器"收到"；kubelet 侧失败（Allocate 报错、拉镜像失败）由 kubelet 重试上报，调度器不插手，只有 Pod 删重建才重新调度。

**DeviceManager**（流水线第一环的执行者）：kubelet 内部模块（`pkg/kubelet/cm/devicemanager`，非独立进程），设备资源池管理员——向插件收设备（监听注册）、向上报家底（capacity→Node 对象）、对内记账（checkpoint）、向运行时发货（Allocate 返回物透传给 CRI）、外加健康标记与 PodResources API 本机查询。**只搬运不解释**：`amd.com/gpu` 对它只是资源名+ID 字符串（注入物插件给什么它传什么），也不参与调度（只管本机池子）。kubelet 内与 CPUManager/MemoryManager 并列。

设备从"分给谁"到"能读写"，五个接口串联（任何设备插件资源同一条）：

```
kubelet DeviceManager（①查 checkpoint 账本 → DeviceIDs）
  ─②gRPC Allocate→ 插件返回注入物
  ─③CRI RunContainer→ containerd
  ─④OCI spec→ runc：容器内 mknod 设备节点
  ─⑤cgroup devices 规则→ 内核最终裁决可否读写
```

**访问设备的四个条件**（通用）：①设备文件注入（OCI devices）②cgroup 白名单放行（先全禁再逐设备放行）③文件权限 ④**驱动版本配对**（形态因设备而异，见 2.1/2.2）。

**与调度器的边界**：本条流水线**不经过调度器**（绑定后纯 kubelet 侧兑现）——额度是调度器账本里的整数资源（数量不够 Pending 在调度阶段），但"分给哪几个"由 kubelet 调 Allocate 才决定，注入更与调度器无关。一句话：**调度器发额度、kubelet 发设备**。

**关联 DRA**：DRA 改的是"交接内容"——设备决策从 kubelet 侧前移到调度阶段，kubelet 只按 ResourceClaim 兑现。

## 二、设备特有部分

### 2.1 GPU：kfd 扫描与驱动两半

**扫描（通用流水线 ①的 GPU 特有实现）**。DOKS 的 `amd-gpu-device-plugin` 是 [ROCm/k8s-device-plugin](https://github.com/ROCm/k8s-device-plugin) 的 fork。不依赖 ROCm 工具，纯读 sysfs：

```
glob /sys/class/kfd/kfd/topology/nodes/*/properties → simd_count > 0 即 GPU（=0 是 CPU 节点）
```

关键字段（本集群实测）：

| 字段 | 值 | 含义 |
|---|---|---|
| `location_id` | 33536（0x8300） | **高 8 位 = PCIe bus → 83:00.0** |
| `drm_render_minor` | 128 | → `/dev/dri/renderD128` |
| `numa_node` / `hive_id` | | NUMA 亲和 / XGMI 同 hive 可 P2P |

复现脚本：

```bash
for p in /sys/class/kfd/kfd/topology/nodes/*/properties; do
  simd=$(awk '/^simd_count/{print $2}' $p); [ "$simd" -gt 0 ] || continue
  loc=$(awk '/^location_id/{print $2}' $p)
  printf "GPU: %02x:%02x.0  renderD%s\n" $((loc>>8)) $(( (loc>>4)&0xf )) $(awk '/^drm_render_minor/{print $2}' $p)
done
```

**驱动两半**（通用四条件之 ④的 GPU 形态）——不在同一处：

```
容器（镜像里）：用户态——ROCR runtime、libdrm、libhsakmt（ROCm 全家桶随镜像）
      │ ioctl(/dev/kfd) / mmap
节点（内核里）：内核态——amdgpu.ko + amdkfd.ko（gpu-amd 节点变体预装）
      │ PCIe
   8 × MI325X
```

- 调用链：`PyTorch → hip → ROCR → ioctl(/dev/kfd) → amdkfd → GPU`；两半版本必须配对（用户态随镜像、内核态随节点）
- AMD GPU 无 per-GPU 专属设备文件（kfd 全局共享）：单 Pod 独占整机无影响，多 Pod 分卡是已知弱点（DRA 驱动级隔离的改进方向）
- 对比 Fabric 网卡：mlx5 内核栈全在节点、容器无需自带用户态——同为"直通"，GPU 深一个数量级

**证据**：8 个 GPU 的 location_id 换算的 PCIe 地址与 kubelet checkpoint 分配记录**一一对应**（逆向方法：`strings k8s-device-plugin | grep -E 'kfd|dri|numa'`）。OCI `linux.devices` 逐个注入 `/dev/kfd`(240:0) + 8×card(226:x)，cgroup 一一对应；容器内 `rocminfo` 可用但 `lsmod` 看不到 amdgpu。存档：`server-mi325x8-0.config.json`。

### 2.2 RDMA：分组注册、伪 ID 与超卖

**上报线（与 GPU 不同构之处）**：rdma-shared-dp 扫 `/dev/infiniband/` 后**按网卡分组注册**——`fabric0`~`fabric7` 八个独立资源名（GPU 是单一 `amd.com/gpu`）。每资源 100 共享额度、DeviceID 为**伪 ID**（实测 `["52","1",…]`×10——只是额度编号，非物理身份）。分组规则与额度数值的来源在插件配置，【待实测：daemon 启动参数/ConfigMap】。

**技术栈**（与 GPU 驱动两半的对照——RDMA 的"用户态"薄得多）：

```
容器：libibverbs/应用 → open("/dev/infiniband/uverbs0") → ioctl
节点内核：mlx5 驱动 + RDMA 协议栈（mlx5_0-7，全在节点，容器无需自带）
硬件：8 × ConnectX（fabric0-7 网卡）
```

**每块网卡一组设备文件**（8 网卡，major 231）：

| 设备 | 作用 |
|---|---|
| `uverbsN` | verbs 接口门把手：队列对/内存注册/数据搬运的 ioctl 入口（8 个） |
| `umadN` | 子网管理报文（MAD），RDMA"管理面"（8 个） |
| `rdma_cm`（10:262，全局唯一） | 建链/销毁——计算走 uverbs、**建链走 rdma_cm**，不在 fabricX 分组却每次注入 |

**容器访问流水线**：与通用流水线（1.4）完全同构——DeviceManager → Allocate(伪ID) → CRI → OCI → cgroup，注入 17 个字符设备（8 uverbs + 8 umad + rdma_cm）。

**"shared"的含义**：额度限制"几个 Pod 用"，不是"几个设备在"——uverbs 是接口门把手而非网卡，两个 Pod 各持同一 `uverbs0` 完全合法，内核 mlx5 按文件上下文区分。与 3.3 互为表里：设备插件给"能力"（额度），Multus 给"网卡"（整卡）。

**与调度器的边界**：与 GPU 完全同构（见 1.4）——额度过调度器账本（占满则 Pending 在调度阶段），流水线纯 kubelet 侧（失败调度器不回头，kubelet 重试）。区别只在发放物：可超卖伪 ID vs 独占 PCIe 地址。

**证据**：节点与 Pod 内 `ibv_devices` 同一套 mlx5_0-7（设备不迁移）；OCI 注入 17 个 `/dev/infiniband`；cgroup 35 条与 GPU 设备共同组成白名单。

### 2.3 GPU vs RDMA 差异总表

通用模板（1.2 账本链 + 1.4 流水线）之上的差值：

| | GPU | RDMA |
|---|---|---|
| 扫描源 | kfd sysfs topology | `/dev/infiniband/` 设备文件 |
| 资源名 | 单一 `amd.com/gpu` | 按网卡分组 `rdma/fabric0-7` |
| DeviceID | 真物理身份：PCIe 地址 | **伪 ID**：只是"额度编号" |
| 共享模型 | 独占 | **超卖**：每 fabricX 100 额度，物理设备一套多 Pod 共用 |
| 注入设备 | card 每卡一对 + 共享 kfd | uverbs/umad 每网卡一套，**同设备可被多容器同时打开** |
| 驱动形态 | 用户态随镜像（ROCm 全家桶） | 用户态极薄（libibverbs），内核态全在节点 |

## 三、网络

### 3.1 kubelet 委托 Multus 配置多网卡

kubelet 对 Multus 一无所知——它只按 CRI 建 sandbox netns；委托链由 containerd 发起，thick 版再分 shim/daemon 两层：

```
kubelet RunPodSandbox（sandbox netns: /run/netns/cni-96ba29e7…）
  ↓ containerd 按 /etc/cni/net.d/ 顺序找 CNI → 00-multus.conf（00 前缀排最前）
     type: "multus-shim"，clusterNetwork: 05-cilium.conflist（eth0 委托给 Cilium）
  ↓ multus-shim 不干活，gRPC 转手 /run/multus/multus.sock
  ↓ multus-daemon（常驻 Pod）接手：
     读 annotation（CNI_ARGS 带 K8S_POD_NAME/UID）→ 查 NAD CRD
     → 逐个调 host-device（fabric0-7 移入 netns，每个约 0.4s）
     → 最后按 clusterNetwork 调 Cilium 配 eth0
```

**关键点**：

1. **thick 版的本质**：传统 CNI 插件是短命进程（每次起 Pod exec 一个二进制）；thick 把干活部分变成常驻 daemon，shim 只留壳——所以有 gRPC socket，9 个接口 4 秒内完成
2. **委托顺序**：先 NAD 附加网卡、后主网卡 eth0——主网卡最后配
3. 与 1.2 相同的"通用机制 + 场景知识"分工：containerd 只认 CNI 委托链，NAD 查询在 daemon
4. 与设备插件对照：设备插件 gRPC **进 kubelet**（第 1.2 条），Multus gRPC **出 kubelet 进 daemon**——方向相反

**证据**：daemon 日志逐条 `Add: …:default/roce-net-fabric1(roce-net-fabric1):fabric1`（含 netns 路径与硬件 MAC），每条伴随 Event `AddedInterface`；Pod UID → netns → MAC 与节点 `/run/netns/`、Pod 内 `ip link`、mlx5 GUID 三方一致。

### 3.2 kubelet/containerd/runc 与容器网络的创建

**runc 完全不参与网络配置**——网络是 kubelet→containerd→CNI 的事，runc 只负责"住进去"：

```
kubelet ──CRI: RunPodSandbox──> containerd
   ├─①创建 Pod netns（/run/netns/cni-96ba29e7…）
   ├─②OCI spec 写好 netns path → runc 启动 pause 容器"占住"它
   └─③调 CNI 插件链配置 netns（multus→host-device/cilium）
kubelet ──CRI: CreateContainer──> containerd
   └─④OCI spec 引用 pause 的 ns → runc 把业务容器 setns() "搬进去"
```

三方分工：

- **kubelet**：只发 CRI 调用，不指定网络细节
- **containerd**：网络的组织者——建 netns、把路径写给 runc、按 CNI 委托链调插件（`K8S_POD_INFRA_CONTAINER_ID` 即此步传入）
- **runc**：零网络配置，只有 setns()——pause 的 spec `network path: /var/run/netns/cni-…`（path 非空 = 加入已有 netns）；业务容器 spec `network path: /proc/13662/ns/net`（13662 = pause 进程）

**pause 的意义**：容器会死会重建，但 Pod 的网络必须稳定——netns 所有权交给永生的 /pause 进程，业务容器都是房客；**"容器重启 IP 不变"的实现原理即此**。Pod 删除时 pause 死、netns 销毁，fabric 网卡归还节点发生在此刻。

**五角色分工**（网络配置现场只有 CNI 一个"干活者"，其余全是接收方）：

| 角色 | 干什么 | 类比 |
|---|---|---|
| CNI 插件进程（宿主机） | 建 veth、配 IP、移入 fabric——所有网络配置，setns 进 netns 做"外部手术" | 装修队（交付前施工，干完就走） |
| pause（容器里） | **什么都不做，靠"存在"工作**——持有 netns 引用即存活锚点 | 持产人（挂证，不装修不住） |
| 业务容器进程 | 拎包入住，使用现成网络 | 住户 |
| runc | setns + exec 入口命令，**中间没有任何"容器内配网脚本"** | 物业办入住手续 |
| kubelet/containerd | 发 CRI、建 netns、调 CNI | 开发商/总包 |

时间线：①netns 建立 → ②CNI 施工（容器外）→ ③pause 入住挂证 → ④业务容器启动——入口命令拿到的就是成品网络（multus 日志 9 条 ADD 全部早于业务容器启动）。容器内后续对网络的操作（如给 fabric 网卡配 IP/启 RoCE）属应用逻辑，不在启动流程——host-device 只做"搬家"，RoCE 编址是工作负载自己的事。

**证据**：pause task（`79f0c75c…`，pid 13662）与 server task（`0b5485…`）两份 OCI spec 的 namespaces 对照；server 容器因此看到 eth0 + fabric0-7 共 9 个接口。

### 3.3 资源与配置：RDMA 的双路径

fabric 网卡有两条获取路径，**只有一条经过调度器**——本质区别是"资源"与"配置"：

| 路径 | 经过调度器？ | 机制 |
|---|---|---|
| `rdma/fabricX` 设备插件路径 | ✅ 上报 allocatable、账本扣减 | 拿 uverbs 设备句柄（网卡留在节点）——"报备领牌照" |
| NAD/Multus host-device 路径 | ❌ 不上报 | annotation 自选、整卡移入 Pod——"直接把车开走" |

- **资源**（device-plugin）：有账本、可超卖控制、调度器仲裁
- **配置**（Multus）：照单全收、无计数——两个 Pod 写同一 NAD，调度器不拦，第二个起不来是 host-device 执行失败
- **间接耦合**：调度器看不见网卡，却决定了网卡在不在（节点选错 → NAD 找不到对应硬件）。兜底两种：nodeSelector 让调度器提前拦（本集群 `gpu-brand: amd`），否则 CNI 执行时才失败（Pod 卡 ContainerCreating）。GPU requests 能把 Pod"顺带正确"拉到 GPU 节点，但那是账本副作用，不是对网卡的显式约束
- DRA 的改进方向：让"网卡 + 邻近 GPU"的**多资源协同**进调度视野——当前独立整数账本表达不出设备间关系

## 四、存储

### 4.1 mount propagation 三种语义

fuse 挂载发生在 mount namespace 里，跨 namespace 可见性由传播属性决定：

| 取值 | 语义 | 谁用 |
|---|---|---|
| `Bidirectional` | 双向：容器新挂载 ↔ 宿主机互通 | **挂载者**（rclone-ds，fuse 要回传节点） |
| `HostToContainer` | 单向接收宿主机挂载 | **消费者**（GPU/测试 Pod 只读现成挂载树） |
| `None`（默认） | 互不可见新挂载 | 表现为空目录 |

**关键点**：传播的是**挂载事件**不是数据；rclone-ds Pod 死则全部消费方同步失去内容（挂载点单点的根源）。

**证据**：节点 `/proc/<rclone-pid>/mountinfo` 中 `/mnt/ds` 为 `shared:722`；Pod 内 `mount` 显示 `ds:rs-hpc on /shared type fuse.rclone`。

### 4.2 旁路存储：为什么不用 CSI

rclone 共享存储完全绕开 CSI——hostPath 直指节点目录，无 PVC/PV/StorageClass。对比：

| | CSI 路径 | rclone 旁路路径 |
|---|---|---|
| API 对象 | PVC → PV → StorageClass → CSIDriver | 无（hostPath 直指目录） |
| 谁干活 | CSI driver（kubelet 经 CSI gRPC 调它） | rclone DaemonSet 自己 fuse mount |
| 数据 | 块存储卷 | Spaces bucket（对象存储） |
| K8s 感知度 | 一等公民（拓扑/attach 状态进调度器） | 零感知（只是个目录） |
| 代价 | attach/detach 慢、卷节点绑定 | 挂载点单点、异步一致性 |

根本原因：**对象存储不是块设备**，CSI 的 attach→mkfs→mount 模型不适用。旁路模式换来"一次挂载全节点共享、Pod 挂 hostPath 即得"；代价是挂载失败无控制面介入，排障靠 SSH 看节点。

## 概念链总览

```
硬件 ──2.1/2.2 扫描──> 插件 ──1.2 gRPC──> kubelet ──1.2 记账──> Node 对象 ──1.2 watch──> 调度器（1.1/1.3/1.4 决策）
                                                                            │ 绑定
kubelet <────── 1.4 接力 ────────────────────────────────────────────────────┘
  ├─1.4 流水线：Allocate → CRI → OCI → cgroup → 容器（GPU/RDMA 注入差异见 2.1/2.2/2.3）
  ├─3.1/3.2 网络：containerd 建 netns → CNI 委托链配置 → runc setns 入住（pause 房东）
  └─4.1 mount propagation：fuse 挂载树 → 消费 Pod（存储就位）
```

**四部分 × 调度器参与度**：

| 部分 | 内容 | 调度器参与方式 |
|---|---|---|
| 一（1.x） | K8s 通用机制 | **就是调度器本身**（账本/决策/接力） |
| 二（2.x） | 设备特有 | **发额度**（GPU/RDMA 进账本），注入在退场后 |
| 三（3.x） | 网络 | **完全不参与**，只有节点选择的间接约束（靠 nodeSelector 兜底）——IP 由 Cilium 分、网卡 Multus 照单全收 |
| 四（4.x） | 存储 | **完全不参与**（hostPath 旁路，连资源都不是） |

> 调度器的账本只认设备插件注册的资源——凡是走了别的东西搭的桥（Multus、rclone），它一概不知道。DRA 的改造雄心正在于此：ResourceClaim 把"网卡邻近性"这类跨资源关系纳入账本，调度器从"只会计数"进化为"看得见拓扑"。

## 附录

- DOKS Changelog: https://docs.digitalocean.com/products/kubernetes/details/changelog/
- DOKS 支持 GPU 与动态资源分配（DRA）: https://docs.digitalocean.com/products/kubernetes/details/supported-gpus/#dynamic-resource-allocation
- ROCm k8s-device-plugin: https://github.com/ROCm/k8s-device-plugin
