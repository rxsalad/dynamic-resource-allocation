# DRA 实验（阶段二：启用 DRA，与 device-plugin 基线对比）

上一阶段（`basic1.md`）用 device-plugin 完成了 GPU 基线：8 卡独占 + RDMA + Fabric + 共享存储全部打通，机制原理见 `concepts1.md`。本阶段切换到 **DRA**，逐步观测差异。节点侧 GPU 观测工具 amd-smi 的安装见 [amd-smi-node-install.md](amd-smi-node-install.md)。

## 目录

- [1 切换：禁用设备插件，启用 DRA](#1-切换禁用设备插件启用-dra)
- [2 IPvlan 虚拟网络：Whereabouts IPAM + 新 NAD](#2-ipvlan-虚拟网络whereabouts-ipam--新-nad)
- [3 部署 DRA 测试负载（ResourceClaim）+ vLLM](#3-部署-dra-测试负载resourceclaim--vllm)
- [附录](#附录)

## 1 切换：禁用设备插件，启用 DRA

[↑ 返回目录](#目录)

### 1.1 步骤

``` bash
# 0. 删除阶段一测试负载
kubectl delete -f test-server-dp-mi325x8.yaml

# 1. 禁用设备插件
doctl kubernetes cluster update rs-sfo2-solutions --enable-amd-gpu-device-plugin=false

# 2. 启用 DRA 驱动
doctl kubernetes cluster update rs-sfo2-solutions --enable-amd-gpu-dra-driver
```

顺序有讲究：

- **第 0 步必须先做**——禁用插件后 `allocatable` 立即归零（见 1.2 ①），存活的 GPU Pod 会变成"超卖"状态，先删干净再动开关
- 两条 `doctl` 都是集群级开关（`amd_gpu_device_plugin` / `amd_gpu_dra_driver`），两者**可以共存**但会让两套账本同时存在——本实验刻意做成"先破后立"
- 两条开关的行为不对称（1.2 实测）：禁用**不重建节点**，启用**回收重建 GPU 节点**（打 `dra-enabled` 标签）——后者耗时约 10 分钟，期间该节点所有 Pod 迁移重排

### 1.2 观测（2026-11-24 实测）

按时间线分三步看这次切换：**① 破**（禁用插件，账本断开）→ **② 立**（节点重建，驱动就绪）→ **③ 产物**（驱动在 API 和节点上留下的三样东西）。

**① 禁用设备插件——账本断开**（与阶段一第 3 章的启用过程互逆）：

| 项 | 结果 | 含义 |
|---|---|---|
| DaemonSet | `amd-gpu-device-plugin` 消失 | 注册者退场 |
| allocatable | 旧节点 `amd.com/gpu` 瞬时为 **0**；节点重建后新节点上**该键完全不存在** | kubelet 只保留资源键为 0；无注册者则键彻底消失——账本与 device-plugin 时代断开 |
| 节点 | **不重建**（减法原地完成，与阶段一结论一致） | 禁用不动节点 |
| RDMA | `rdma/fabric0-7` 各 100 不受影响 | GPU 开关与 RDMA 插件无关 |

**② 启用 DRA——节点重建与驱动就绪**：

| 项 | 结果 |
|---|---|
| GPU 节点 | **回收重建**：`36oji1` → `36j1aw`，打 `dra-enabled=true` 标签（原因同 concepts1 1.3/基线结论：标签只能节点创建期注入——所以 DRA 的"加法"要重建节点，与①的"减法原地"不对称） |
| 新 DaemonSet | `amd-dra-driver-gpu-kubelet-plugin`（镜像 `ghcr.io/digitalocean-packages/amd-gpu-dra-driver:v1.0.1`），1/1 Running |
| **readiness 污点（新现象）** | 重建期间节点带 `readiness.k8s.io/DOKSAmdGpuReady=pending`、`DOKSCriticalComponentsReady=pending`（NoSchedule），驱动就绪后自动解除——设备就绪进污点，比阶段一多了一道"GPU 可用性"门控。API 支撑是内置的 `DeviceTaintRule`（resource.k8s.io），与③的产物同族 |

**③ 驱动就绪的三个产物**——分别在三个层面接替 device-plugin 的旧机制：

| 产物 | 层面 | 接替了什么 | 本集群实测 |
|---|---|---|---|
| **DeviceClass** | 准入模板 | （无直接对应物）声明"哪些设备算这个类、怎么选" | `gpu.amd.com`（resource.k8s.io/v1），带 `extendedResourceName: amd.com/gpu`——DRA 包装扩展资源的兼容桥 |
| **ResourceSlice** | 设备账本 | 插件注册的整数清单 → 结构化设备目录 | `00000-gpu.amd.com-rs-mi325x8-pool-36j1aw-r5k4s`，8 个设备 |
| **CDI spec** | 注入说明书 | 插件 Allocate 响应里的注入物 → 标准文件 | `/var/run/cdi/k8s.gpu.amd.com-gpu_common.yaml` |

> 三者中前两个是 **`resource.k8s.io` 内置 API，不是 CRD**——这是 DRA 能进调度视野的命门（内置对象调度器原生理解；对照 Multus NAD 是 CRD 所以调度器对网卡失明）。原理与验证命令见 [concepts2.md 1.2](concepts2.md#12-本集群的实测形态)。

**ResourceSlice 是什么、谁创建的**（详见 [concepts2.md 1.3](concepts2.md#13-resourceslice设备的结构化描述)）：DRA 的设备账本对象（一个节点一份"设备目录"，存 etcd、集群级可见），**创建者是节点上的 DRA 驱动**（②里那个 DaemonSet，就绪后扫硬件写进 API）——名字里的 `rs-mi325x8-pool-36j1aw` 就是节点名，节点重建会换新 slice（查询以 `kubectl get resourceslice` 实时为准）。

**ResourceSlice 的设备属性（与 device-plugin 整数账本的本质差异，单设备取样）**：

```yaml
attributes:
  deviceID: "0x74b9"                  # MI325X
  driverVersion: "6.19.14"           # amdgpu 内核驱动版本
  numaNode: 1                         # NUMA 亲和进调度视野
  partitionProfile: "spx_nps1"        # GPU 分区档位
  resource.kubernetes.io/pciBusID: "0000:a3:00.0"
  resource.kubernetes.io/pcieRoot: "pci0000:a0"
  type: "amdgpu"
capacity:
  computeUnits: 304
  memory: 261824Mi
```

读取命令（复现上述取样；注意存储视图是**扁平裸键**，与 CEL 所见的合成嵌套视图不同——见 3.1）：

``` bash
# ① 全量 YAML（属性 + capacity 最全）
kubectl get resourceslice -o yaml

# ② 单设备取样（对应上面这份）
kubectl get resourceslice -o json | jq '.items[].spec.devices[0]'

# ③ 全部 8 卡的 NUMA ↔ PCIe 表（一眼看清 2 域 × 4 卡）
kubectl get resourceslice -o json | jq -r \
  '.items[].spec.devices[] | "\(.attributes.numaNode.int)\t\(.attributes["resource.kubernetes.io/pciBusID"].string)\t\(.name)"'
```

③ 的实测输出（NUMA↔BDF 对照，与 3.3 sysfs 回溯一致）：

```
1  0000:b3:00.0  gpu-48-176
1  0000:bb:00.0  gpu-56-184
0  0000:83:00.0  gpu-0-128
0  0000:8b:00.0  gpu-8-136
0  0000:93:00.0  gpu-16-144
0  0000:9b:00.0  gpu-24-152
1  0000:a3:00.0  gpu-32-160
1  0000:ab:00.0  gpu-40-168
```

**CDI 检验（阶段一 5.6 预言的验证）**。阶段一 5.6 用四个检查项实测出"device-plugin 不走 CDI"，并预言 DRA 会改用 CDI。本节用**同样的检查方法**重测，结果反转：

| 检查项 | device-plugin（阶段一） | DRA（本阶段） |
|---|---|---|
| CDI 目录 | 不存在 | **`/var/run/cdi/` 存在** |
| CDI spec 文件 | 无 | `k8s.gpu.amd.com-gpu_common.yaml` |
| "注入哪些设备"的知识在哪 | 硬编码在插件 Allocate 响应里，kubelet 原样透传设备号 | 驱动写成标准 spec 文件，containerd 照文件展开 |

链路确认：驱动运行时持续生成 spec → kubelet 创建 Pod 时只传设备名（`gpu.amd.com/gpu_common`）→ containerd 读 spec 展开为 OCI devices + env。原理（CDI 的"I"是文件契约而非 socket、与 device-plugin gRPC 的对照）见 [concepts2.md 三](concepts2.md#三注入)；claim 级的专属 spec（每 claim 一份 `…-gpu_<claimUID>.yaml`，内容为分配到的卡）见 3.1 实测。

**新节点基础设施自动覆盖**（DaemonSet 自愈，零手工）：multus、rclone-ds（`/mnt/ds` 就绪）、ssh-pubkey、rdma-shared-dp、cilium、csi、AMD 指标采集全部到位；节点 fabric0-7 网卡正常。

### 1.3 阶段对比速查（切换前 → 切换后）

| | device-plugin（阶段一） | DRA（本阶段） |
|---|---|---|
| GPU 账本 | Node allocatable 整数 `amd.com/gpu: 8`（节点本地私有） | ResourceSlice 8 个结构化设备对象（**内置 API，集群级可见**） |
| 调度器视野 | 只有数量 | 数量 + 属性（NUMA/PCIe/容量/分区） |
| 注入机制 | kubelet 直接注入设备号（无 CDI） | **驱动生成 CDI spec，containerd 按 spec 展开** |
| 节点 | 启用插件不重建 | 启用 DRA 重建（打标签）+ readiness 污点门控 |
| RDMA / Fabric / 存储 | 不受 GPU 开关影响（本次实测不变） | 同左 |

## 2 IPvlan 虚拟网络：Whereabouts IPAM + 新 NAD

[↑ 返回目录](#目录)

**动机**：第 3 章要在**单节点跑多个 DRA Pod**（A/B 对照的 vLLM），每个 Pod 都要 fabric 网络和 RDMA——理想状态是**多 Pod 共享同一块物理网卡及其 RDMA 能力，彼此无需协调**（不用"你占这张卡我等"）。第 1 章的 host-device 路径做不到：它是**整卡迁移**——一块网卡同一时刻只属于一个 Pod（concepts1 3.3 的"独占"），且网卡进 Pod 期间宿主机 RDMA 插件枚举不到它、额度掉 0（动态交互发现，沉淀于 3.5 注意事项）——第二个 Pod 会被"网卡被占 + 额度 0"双重挡住。本章引入 **ipvlan 虚拟接口**方案达成目标：网卡留在宿主机，Pod 拿到的是它的 L2 虚拟子接口，**多 Pod 天然共享同一块物理网卡**；RDMA 插件枚举稳定、额度保持 100，各 Pod 按需领 verbs 句柄即可（共享模型本来就是超卖，无需协调）；IP 由 **Whereabouts IPAM** 统一发放，Pod 间也不用手工约定编址。

### 2.1 部署：Whereabouts IPAM CNI

``` bash
# 四个清单一次装齐（源自 k8snetworkplumbingwg/whereabouts 上游）：
#   daemonset-install（每节点跑 whereabouts CNI 二进制）
#   ippools + overlappingrangeipreservations 两个 CRD（IP 池记账对象）
#   reconciler-deployment（回收已退出 Pod 的 IP）
kubectl apply \
  -f https://raw.githubusercontent.com/k8snetworkplumbingwg/whereabouts/master/doc/crds/daemonset-install.yaml \
  -f https://raw.githubusercontent.com/k8snetworkplumbingwg/whereabouts/master/doc/crds/whereabouts.cni.cncf.io_ippools.yaml \
  -f https://raw.githubusercontent.com/k8snetworkplumbingwg/whereabouts/master/doc/crds/whereabouts.cni.cncf.io_overlappingrangeipreservations.yaml \
  -f https://raw.githubusercontent.com/k8snetworkplumbingwg/whereabouts/master/doc/crds/reconciler-deployment.yaml
```

实测（2026-11-24）：`whereabouts` DaemonSet **3/3**（每节点 1 个，含 GPU 节点）、`whereabouts-reconciler` Deployment 1/1、两个 CRD 就绪。

### 2.2 部署：ipvlan NAD（ipvlan-network-attachments.yaml）

``` bash
kubectl apply -f ipvlan-network-attachments.yaml
kubectl get network-attachment-definitions    # ipvlan-fabric0 ~ fabric7 共 8 个
```

每个 NAD 的结构（与第 1 章 host-device NAD 的关键差异）：

```yaml
config: '{
    "type": "ipvlan",
    "master": "fabric0",       # 父接口：物理网卡留在宿主机，Pod 拿到的是它的虚拟子接口
    "mode": "l2",              # L2 模式（ipvlan 还有 l3/l3s 模式）
    "ipam": {
      "type": "whereabouts",   # ← host-device 版没有 IPAM（网卡自带 fabric 编址）；
      "range": "192.168.100.0/24"   #   ipvlan 是虚拟接口，必须有人发 IP
    }
  }'
```

8 个 NAD 各自独立的 /24：fabric0→192.168.**100**.0/24 … fabric7→192.168.**107**.0/24。

### 2.3 与 host-device 方案的对照

| | host-device（第 1 章） | ipvlan + Whereabouts（本章） |
|---|---|---|
| Pod 拿到什么 | 整块物理网卡（netns 迁移） | 网卡的 L2 虚拟子接口 |
| 共享性 | 独占（一卡一 Pod） | **多 Pod 共享一块物理网卡** |
| 网卡位置 | 离开宿主机（宿主机 ip link 消失） | 留在宿主机（RDMA 插件枚举稳定） |
| IP 由谁定 | 无 IPAM（fabric 自带编址，应用自己配） | Whereabouts 从 range 发放（IPPool 对象记账） |
| RDMA 语义 | Pod 直接持有 verbs 设备 + 网卡 | Pod 经共享 netns 用 RDMA（需 rdma 插件 shared 模式配合） |
| 适用场景 | 单 Pod 独占整机 8 卡跑满（vLLM TP） | 多 Pod 共享网卡/网络平面细分 |

两套 NAD 并存：`roce-net-fabricX`（host-device）与 `ipvlan-fabricX`，Pod annotation 用哪套拿哪种网络。

### 2.4 验证

``` bash
kubectl -n kube-system describe configmap whereabouts-config    # IPAM 配置
kubectl -n kube-system describe daemonset whereabouts          # 节点覆盖
kubectl get ippools.whereabouts.cni.cncf.io                    # IP 池（首个 Pod 挂载后出现分配记录）
```

> 已验证（3.2 部署实测）：容器内 8 个带 IP 的虚拟子接口（`ip -br addr` 见 fabric0@if4 …）、宿主机 8 卡仍在（`ip -br link` 未消失）、IPPool 记账在 **kube-system** 命名空间（`kubectl get ippools -n kube-system`；default 里查不到是常见误区）+ `OverlappingRangeIPReservation` 逐 IP 记录；且 RDMA 额度保持 100 不再波动（ipvlan 不迁移网卡，插件枚举稳定——3.2 验证表对照）。

## 3 部署 DRA 测试负载（ResourceClaim）+ vLLM

[↑ 返回目录](#目录)

清单 `test-server-dra-mi325x8.yaml`（**合并版四文档**：一个 YAML 用 `---` 分隔装 4 个对象——2 个 claim 模板 + 2 个 StatefulSet，`kubectl apply -f` 一次部署、`delete -f` 一次回收；A/B 是互为对照的实验单元，合并保证"同时跑"的语义）：每 Pod 一个 vLLM（Qwen3-8B, TP=4），网络全走 ipvlan（第 2 章），显存档位错开便于区分。

### 3.1 claim 写法与关键规则

**GA 结构**（resource.k8s.io/v1，与旧文档差异大——一切以 `kubectl explain resourceclaimtemplate.spec.spec --recursive` 为准）：

```yaml
devices:
  requests:
    - name: <请求名>              # 语义化命名；约束/消费按名引用
      exactly:                    # 请求包在 exactly 里（另有 firstAvailable 优先列表）
        deviceClassName: gpu.amd.com
        allocationMode: ExactCount      # 或 All
        count: N
        selectors:                       # 可选：CEL 按属性过滤
          - cel: { expression: '...' }
  constraints:
    - matchAttribute: <全限定名>          # 跨请求同值关系（无值过滤！）
      requests: [...]
```

**CEL 嵌套写法（本集群实测的正确形式）**——slice 存储是扁平裸键，CEL 看的是调度运行时合成的嵌套视图（原理见 [concepts2.md 2.1](concepts2.md#21-设备决策前移从-kubelet-到-调度器)）：

| 表达式 | 准入 | 调度 |
|---|---|---|
| `device.attributes["gpu.amd.com"].numaNode == 1` | ✅ | ✅ **正确写法** |
| `device.attributes["resource.kubernetes.io"].pcieRoot == "pci0000:a0"` | ✅ | ✅ 标准组同样可用 |
| 裸名+`.int/.string` 后缀 | ✅ | ❌ `no such key` |
| 裸名直比 / `device.name` | ❌ | — |

**constraint 无值过滤**（GA schema 仅 matchAttribute/distinctAttribute/requests）——"强制某域"用**锚定+传导**组合拳：一个请求加 selector 锚定，约束把其余请求拉到同值。

**写法 A（语义强制 NUMA 0）**：

```yaml
- name: gpu-4-numa-0
  exactly: { count: 4, selectors: [{cel: {expression: '...numaNode == 0'}}] }
```

**写法 B（三请求混合粒度 + 纯约束）**：

```yaml
- gpu-2a: count 2        # 一个请求拿 2 块——同一 claim 里粒度可以不同
- gpu-1b / gpu-1c: count 1 each
constraints: [{matchAttribute: gpu.amd.com/numaNode, requests: [gpu-2a, gpu-1b, gpu-1c]}]
```

B 的落点是**推断而非保证**（约束只要求同域；落 NUMA 1 靠 slice 顺序 + A 已占用 NUMA 0，两种调度顺序都收敛）——需语义强制时给 gpu-2a 加 selector。

**写法 C（精确点名，跨 NUMA 任意组合）**——用标准组 pcieRoot 的 `in` 列表（8 卡 8 根，点名根=点名卡；清单 `test-server-dra-2345-mi325x8.yaml`，2026-11-24 实测）：

```yaml
- name: gpu-4-pcie-picked
  exactly:
    count: 4
    selectors:
      - cel:
          expression: 'device.attributes["resource.kubernetes.io"].pcieRoot in ["pci0000:90", "pci0000:98", "pci0000:a0", "pci0000:a8"]'
```

实测点名 GPU 2/3/4/5 → 分配 `gpu-16-144/24-152/32-160/40-168` 精确命中（NUMA 0×2 + NUMA 1×2）。注意跨域组合**不能加同域约束**（对 numaNode 求同值必然失败）。

至此 DRA 选卡谱系在本集群全部实测：**按数量（count）→ 按域（numaNode）→ 按卡点名（pcieRoot in）**——最后一种是 device-plugin 时代完全无法表达的。

**CDI 注入链路**（实测闭环）：驱动为每个 claim 生成专属 spec（`/var/run/cdi/k8s.gpu.amd.com-gpu_<claimUID>.yaml`，内容为分配到的设备节点）→ kubelet 传设备名 → containerd 按 spec 展开为 OCI devices。

### 3.2 部署验证（2026-11-24 实测）

| 验证项 | 写法 A（server-1） | 写法 B（server-2） |
|---|---|---|
| 分配结果 | `gpu-0-128/8-136/16-144/24-152`（**NUMA 0 整域**） | `gpu-32-160/40-168/48-176/56-184`（**NUMA 1 整域**，按请求 2/1/1 精确拆分） |
| 容器 torch | 4 卡 | 4 卡 |
| RDMA | 各 8 个 uverbs；节点 allocatable 保持 **100**（ipvlan 下额度稳定，对照第 2 章动机） | 同左 |
| 网络 | 8 个 ipvlan 子接口，各子网 `.1` | 同卡 `.2`——**双 Pod 共享同一物理网卡** |
| 显存指纹 | `--gpu-memory-utilization 0.6` → **160812/261824 MB（61.4%）**/卡 | 0.8 → **213229/261824 MB（81.5%）**/卡（amd-smi 一眼区分两个 vLLM；略高于标称是池含开销） |

观测要点：

- **容器内 GPU 重编号**：分到的卡显示为 HIP-ID 0..N-1，BDF 列暴露真实身份（`cuda:0` ≠ 物理 0 号卡）——三方对照法：claim status（分配记录）⇄ 节点 amd-smi（物理 BDF）⇄ 容器 torch/amd-smi（重编号视图）
- **claim status 按请求回放**：B 的四条分配各带 `request: gpu-2a/gpu-1b/gpu-1c`——混合粒度在 API 层可追溯
- **Whereabouts 记账在 kube-system**：IPPool 8 个 /24 池 + OverlappingRangeIPReservation 逐 IP；default 里查不到是常见误区

### 3.2.1 对象现状（原始命令输出，2026-11-24）

``` bash
$ kubectl get deviceclass
NAME          AGE
gpu.amd.com   14h
```

``` bash
$ kubectl get deviceclass gpu.amd.com -o yaml
apiVersion: resource.k8s.io/v1
kind: DeviceClass
metadata:
  creationTimestamp: "2026-11-24T09:27:41Z"
  generation: 1
  labels:
    c3.doks.digitalocean.com/component: amd-gpu-dra-driver
    c3.doks.digitalocean.com/plane: data
    doks.digitalocean.com/managed: "true"
  name: gpu.amd.com
  resourceVersion: "262424"
  uid: a5254c4d-ea9a-4b4c-877e-03e41cc291b1
spec:
  extendedResourceName: amd.com/gpu
  selectors:
  - cel:
      expression: device.driver == 'gpu.amd.com'
```

``` bash
$ kubectl get resourceclaimtemplate -o yaml
apiVersion: v1
items:
- apiVersion: resource.k8s.io/v1
  kind: ResourceClaimTemplate
  metadata:
    creationTimestamp: "2026-11-25T00:20:48Z"
    name: gpu-claim-2345-template
    namespace: default
    resourceVersion: "531096"
    uid: baa6cc37-3648-4091-a0f0-284e25715ac9
  spec:
    metadata: {}
    spec:
      devices:
        requests:
        - exactly:
            allocationMode: ExactCount
            count: 4
            deviceClassName: gpu.amd.com
            selectors:
            - cel:
                expression: device.attributes["resource.kubernetes.io"].pcieRoot in
                  ["pci0000:90", "pci0000:98", "pci0000:a0", "pci0000:a8"]
          name: gpu-4-pcie-picked
kind: List
metadata:
  resourceVersion: ""
```

要点：Class 的 selector 用**普通字段**（`device.driver`），用户 claim 的 selector 用**属性命名空间**（`device.attributes[...]`）——两类可寻址内容不同；`extendedResourceName: amd.com/gpu` 是 DO 的兼容桥（监控仍按旧口径读数）；当前仅存 2345 一个模板（合并版双模板随 `delete -f` 清理）。

### 3.3 硬件拓扑与选卡语义

sysfs 回溯（每卡链路：根域 → host bridge → switch 上行/下行 → GPU）：

```
NUMA 0:  80(83卡)  88(8b卡)  90(93卡)  98(9b卡)
NUMA 1:  a0(a3卡)  a8(ab卡)  b0(b3卡)  b8(bb卡)
```

- 每块 MI325X **独享一个 PCIe 根复合体**——"两卡同 pcieRoot"约束在本机**天然不可满足**（上游该类示例的 `cannot allocate all claims` 是拓扑的正确回答，不是 bug）
- 本机有意义的亲和单位是 **NUMA**（2 域 × 4 卡）——numaNode selector/constraint 是拓扑对齐的正确工具
- 需精确点名某卡：用标准组 pcieRoot 点名（每卡根唯一，点名根=点名卡）——已实测 GPU 2/3/4/5 跨域组合精确命中（3.1 写法 C）

### 3.4 CPU NUMA 对齐：numactl 模式（待实测）

**为什么重要**：TP 推理中，引擎 CPU 进程与其 GPU 的 NUMA 对齐**比 GPU 间 PCIe 局部性对吞吐影响更大**——prefill/decode 的 CPU 工作（tokenize/预处理）在关键路径上；CPU/内存跨域还会**禁用 GPUDirect RDMA**。

**分工**（DOKS 的 NRI 已启用，但 dra-driver-cpu 未部署且属实验性——本节 numactl 方案是当前现实做法，概念见 [concepts2.md 3.4](concepts2.md#34-nriruntime-侧的修改钩子)）：

```
GPU↔GPU 同域：DRA matchAttribute 约束（调度器保证，本章已实测）
CPU↔GPU 同域：容器内 numactl（应用自保证，本节）
```

**模式**（指南给的完整套路，可叠加进我们的 vLLM 清单）：

```bash
# 1. GPU 约束已保证所有卡同域 → 从任意一张 CDI 注入的卡读出 NUMA 域即可
FIRST_RENDER=$(ls /dev/dri/renderD* | sort -V | head -1 | xargs basename)
NUMA_NODE=$(cat /sys/class/drm/${FIRST_RENDER}/device/numa_node)

# 2. 只绑核，不绑内存：Linux first-touch 策略下线程在哪写、页就落在哪
exec numactl --cpunodebind=${NUMA_NODE} vllm serve ...
```

**两条关键原则**：

1. **不要 `--membind`**：本地内存耗尽时内核会优雅回退到远端节点；`--membind` 把回退变成硬 OOM kill——严格更差的行为。正确做法是靠 first-touch：`--cpunodebind` 保证线程在正确域，内存自然跟随
2. **K8s memory limit 兜底局部性**：limit 设在单 NUMA 域内存预算内（如 1TB 机约 512GB/域 → TP=4 Pod 设 400Gi），cgroup OOM 先于内核跨域回退触发——局部性被 cgroup 保护

**验证三层**（指南给的方法）：

```bash
# 分配层：claim 是否成功
kubectl describe resourceclaim
# 绑核层：进程的 CPU 是否在单域（Mems_allowed_list 显示全域是正常的）
kubectl exec <pod> -- bash -c 'cat /proc/$(pgrep -f vllm | head -1)/status | grep Cpus_allowed_list'
# 内存层： warmed up 后用 numastat 看页实际落在哪个域
kubectl exec <pod> -- numastat -p $(pgrep -f vllm | head -1)
```

> 待实测：把 numactl 包装叠加进 vLLM 清单（`--cpunodebind` + memory limit），对比绑核前后的推理吞吐——本集群 2 域布局正好是天然实验台。

### 3.5 工程注意事项

1. **claim 同名复用**：StatefulSet 生成的 claim 名确定性（`<pod>-<name>-<hash>`），同名 Pod 重建复用旧分配——改模板后必须先 `kubectl delete resourceclaim`
2. **模板 spec immutable**：改 selector/constraint 需删模板重建（先确认无 claim 引用）
3. **RDMA 额度清理延迟**：force-delete Pod 后 checkpoint 释放要几十秒，期间 `Insufficient rdma` 干扰判断
4. **host-device 与 RDMA 插件的动态交互**（第 2 章动机，ipvlan 已解决）：Pod 持有 fabric 网卡期间宿主机插件枚举不到、额度掉 0——第二个要网卡的 Pod 被"额度 0 + 网卡被占"双重挡住
5. **vLLM 池贪心预留**：默认 `--gpu-memory-utilization 0.9`，KV 池占 ~93% 显存属正常，不是泄漏
6. `>` 重定向跟随符号链接；同机多版本库 ctypes 陷阱（amd-smi 安装实录见 [amd-smi-node-install.md](amd-smi-node-install.md)）

## 附录

[↑ 返回目录](#目录)

- DOKS DRA 文档: https://docs.digitalocean.com/products/kubernetes/details/supported-gpus/#dynamic-resource-allocation
