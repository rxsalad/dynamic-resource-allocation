# DOKS + AMD MI325X 上的 DRA 实验

[**English**](README.md)

在 DigitalOcean DOKS 集群（K8s 1.37）上对 Kubernetes **动态资源分配（DRA）** 的实测实验记录。集群带一台 **AMD Instinct MI325X** GPU 节点（8 GPU + fabric 互联 + RoCE/RDMA），实验将 DRA 与经典 device-plugin 基线逐层对比。**全部结论来自活集群实测**，不是文档汇编。

## 做了什么

- **阶段一（基线）**：经典 AMD GPU 设备插件——8 卡独占负载，同时拿到 RDMA verbs + 全部 8 块 fabric 网卡（Multus host-device 移入 Pod）+ 共享对象存储（rclone fuse）；随后解剖每类资源**物理上如何到达容器**（调度器账本 → kubelet checkpoint → OCI devices → cgroup 白名单）。
- **阶段二（DRA）**：禁用设备插件、启用 AMD DRA 驱动——观测切换全过程（ResourceSlice/DeviceClass/CDI 三个产物、readiness 污点），搭建 ipvlan + Whereabouts 共享网络支撑多 Pod 共享网卡，并实测完整选卡谱系：**按数量 → 按 NUMA 域 → 按卡点名（pcieRoot）**——全部经 ResourceClaim 的 CEL selector 表达。

## 文档地图

| 文件 | 内容 |
|---|---|
| [basic1.md](basic1.md)（[EN](basic1-en.md)） | 阶段一实验记录：建集群、共享存储、设备插件、测试负载、传递机制分析（第 5 章） |
| [basic2.md](basic2.md)（[EN](basic2-en.md)） | 阶段二实验记录：DRA 切换、ipvlan 网络、ResourceClaim 写法（A/B/C）、vLLM 负载 |
| [concepts1.md](concepts1.md) | 阶段一概念集：K8s 通用机制（账本、gRPC、checkpoint、注入流水线）+ GPU/RDMA 特有部分 |
| [concepts2.md](concepts2.md) | 阶段二概念集：DRA 对象模型、调度前移、CDI/驱动循环/NRI 注入三件套、与 device-plugin 逐层对照 |
| [amd-smi-node-install.md](amd-smi-node-install.md) | 节点侧 amd-smi 26.2.2 安装（ROCm apt 仓路线）+ GPU 观测参考 |

实验清单与证据：`test-server-dp-*.yaml` / `test-server-dra-*.yaml`（负载清单）、`*-network-attachments.yaml`（NAD）、`rclone-*.yaml`（存储）、`server-mi325x8-0.config.json`（被解剖 Pod 的完整 OCI spec 存档）。

## 关键发现（实测）

1. **账本从节点本地搬进 etcd**：device-plugin 只向 Node.allocatable 注册一个整数（kubelet 内存 + 本地 checkpoint）；DRA 发布结构化的 ResourceSlice，全集群可读。
2. **"分哪 8 块"从 kubelet 前移到调度器**：device-plugin 的分配发生在绑定之后（Allocate()，零属性感知）；DRA 的 CEL selector 在**调度期间**按 NUMA/PCIe/容量过滤打分——选卡谱系（数量 → 域 → 点名）在 device-plugin 模型里无法表达。
3. **注入从 gRPC 载荷变成 CDI 文件**：经典路径由 kubelet 注入显式设备号；DRA 驱动写 CDI spec（`/var/run/cdi/`）、containerd 照文件展开——CDI 是**文件契约**，不是 socket 接口。
4. **就绪门控**：DRA 节点在驱动就绪前带 NoSchedule 污点（DeviceTaintRule 支撑）——设备可用成为节点可调度的前置条件。
5. **DOKS 约束（2026-11 实测）**：GPU 的 DRA 开箱即用；当前节点（containerd 2.3）NRI 已启用，但 dra-driver-cpu/dranet 未部署未实测——CPU↔GPU 对齐仍用容器内 numactl（待实测），GPU↔NIC（GPUDirect RDMA）待 dranet 实验。

## 状态

阶段一/二记录已定稿。待办项在文档中显式标注：numactl 吞吐对比（basic2 §3.4）、dranet/dra-driver-cpu 部署（concepts2 §1.5）、readiness 污点失联回归验证。

## 许可

见 [LICENSE](LICENSE)。
