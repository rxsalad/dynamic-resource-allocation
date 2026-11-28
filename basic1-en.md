# DRA Experiments (Phase 1: device-plugin baseline)

Goal: deploy an AMD MI325X GPU cluster on DigitalOcean DOKS and validate the Dynamic Resource Allocation (DRA) mechanism in Kubernetes 1.37.

> This document is **Phase 1**: build the cluster the traditional device-plugin way, install infrastructure, get a GPU+RDMA+Fabric workload running, and dissect the delivery chains by which four classes of resources enter a Pod.

## Table of Contents

- [1 Cluster Creation](#1-cluster-creation)
- [2 Shared Storage (DO Spaces + rclone)](#2-shared-storage-do-spaces--rclone)
- [3 Enabling the AMD GPU Device Plugin](#3-enabling-the-amd-gpu-device-plugin)
- [4 Deploying the device-plugin Test Workload (GPU+RDMA+Fabric)](#4-deploying-the-device-plugin-test-workload-gpurdmafabric)
- [5 Delivery Mechanism Analysis: How GPU, RDMA, Fabric, and Shared Storage Enter a Pod](#5-delivery-mechanism-analysis-how-gpu-rdma-fabric-and-shared-storage-enter-a-pod)
- [Appendix](#appendix)

## 1 Cluster Creation

[↑ Back to TOC](#table-of-contents)

### 1.1 Architecture

The cluster is deployed in the SFO2 region with two node pools:

| Node pool | Size | Count | Purpose |
|---|---|---|---|
| `rs-cpu-pool` | `s-4vcpu-16gb-320gb-intel` (4 vCPU / 16GB) | 2 | General compute: system components, ordinary workloads, test clients |
| `rs-mi325x8-pool` | `gpu-mi325x8-2048gb-fabric-contracted` | 1 | AMD Instinct MI325X GPU node: 8 GPUs + 2048GB fabric interconnect, with 8 fabric NICs (fabric0-7), RoCE/RDMA capable |

Pod network architecture (a multi-NIC Pod on the GPU node):

- **Primary NIC (eth0)**: the DOKS default CNI (Cilium) allocates a veth pair, providing the Pod network, Services, DNS, etc.
- **Additional NICs (fabric0-7)**: via Multus + NAD (host-device), the physical fabric NICs of the GPU node are moved directly into the Pod, so GPU-to-GPU RoCE traffic bypasses the kernel network stack

### 1.2 Creation Steps

``` bash
# 1. Create the cluster (~10 minutes; the GPU node is the slow one)
doctl kubernetes cluster create rs-sfo2-solutions \
  --region sfo2 \
  --version 1.37.2-do.0 \
  --node-pool "name=rs-cpu-pool;size=s-4vcpu-16gb-320gb-intel;count=2" \
  --node-pool "name=rs-mi325x8-pool;size=gpu-mi325x8-2048gb-fabric-contracted;count=1" \
  --tag "rs-test"

# 2. Save the kubeconfig and switch the current context to the new cluster
doctl kubernetes cluster kubeconfig save rs-sfo2-solutions

# 3. Install Multus (thick flavor): the multi-NIC CNI meta-plugin.
#    The primary NIC is still provisioned by Cilium; additional NICs are
#    configured per the NAD referenced by the Pod annotation.
#    The thick flavor uses the CRD-based (NetworkAttachmentDefinition)
#    delegation model and, unlike thin, ships health checks and readiness
#    probes for its own DaemonSet.
kubectl apply -f https://raw.githubusercontent.com/k8snetworkplumbingwg/multus-cni/master/deployments/multus-daemonset-thick.yml

# 4. Create the NADs (see network-attachments.yaml): MI325x8, Rail-Only, 8 total.
#    Each NAD corresponds to one fabric NIC of the GPU node (fabric0-7);
#    the host-device plugin moves the host's physical NIC straight into
#    the Pod namespace.
kubectl apply -f network-attachments.yaml

# 5. Install the SSH public key (DaemonSet idempotently writes the key into
#    /root/.ssh/authorized_keys on every node, for direct SSH access when
#    debugging GPU/network issues)
kubectl apply -f ~/work/access/ssh-key-installer.yaml
```

### 1.3 Verification (measured 2026-11-23)

Cluster state:

- Cluster: sfo2, v1.37.2-do.0, running
- Nodes 3/3 Ready:

| Node | Private IP | Public IP | Note |
|---|---|---|---|
| `rs-cpu-pool-36oji0` | 10.120.0.13 | 165.232.54.60 | CPU node |
| `rs-cpu-pool-36ojid` | 10.120.0.12 | 157.230.146.205 | CPU node |
| `rs-mi325x8-pool-36oji1` | 10.120.0.9 | 159.65.103.166 | MI325X GPU node |

- kubeconfig context: `do-sfo2-rs-sfo2-solutions`

DOKS built-in components (kube-system, all healthy):

| Component | Type | Note |
|---|---|---|
| cilium | DaemonSet 3/3 | CNI plugin |
| hubble-relay / hubble-ui | Deployment | Cilium observability (with UI) |
| konnectivity-agent | Deployment 2/2 | Managed control-plane tunnel |
| coredns | Deployment 2/2 | Cluster DNS |
| csi-do-node | DaemonSet 3/3 | DO block-storage CSI driver |
| do-node-agent | DaemonSet 2/2 | DO node monitoring agent |
| doks-telemetry-config-reloader | DaemonSet 3/3 | Telemetry config hot reload |
| do-node-agent-amd-device-metrics-exporter | DaemonSet 1/1 | AMD GPU metrics (GPU node) |
| rdma-shared-dp-ds | DaemonSet 1/1 | RDMA device plugin (GPU fabric node) |
| do-node-agent-nvidia-dcgm-exporter | DaemonSet 0/0 | NVIDIA GPU metrics (no NVIDIA nodes; unscheduled, as expected) |

Components installed in this chapter:

| Component | Status | Note |
|---|---|---|
| kube-multus-ds (thick) | DaemonSet 3/3 Running | Multus; also creates the `network-attachment-definitions.k8s.cni.cncf.io` CRD, RBAC, ConfigMap |
| NAD ×8 | Created | `roce-net-fabric0` ~ `roce-net-fabric7` (host-device → fabric0-7) |
| ssh-pubkey-installer | DaemonSet 3/3 Running | Key written to `/root/.ssh/authorized_keys` on all nodes (idempotent) |

### 1.4 Usage

Pods attach fabric NICs via annotation:

```yaml
metadata:
  annotations:
    k8s.v1.cni.cncf.io/networks: roce-net-fabric0,roce-net-fabric1
```

After attaching, the Pod sees the corresponding physical NICs (e.g. `fabric0`) directly; RoCE communication can be configured on them.

SSH into a node (public key installed; resolve the IP at runtime with `kubectl get node -o wide`):

```bash
ssh root@<GPU_NODE_PUBLIC_IP>
```

### 1.5 GPU Node Labels and Taints

Key facts from the labels/taints of GPU node `rs-mi325x8-pool-36oji1`:

**(1) The node carries a `NoSchedule` taint — GPU workloads must tolerate it**

```yaml
# taints: [{key: amd.com/gpu, effect: NoSchedule}]
tolerations:
  - key: amd.com/gpu
    operator: Exists
    effect: NoSchedule
```

DOKS automatically applies the `amd.com/gpu:NoSchedule` taint to GPU nodes so ordinary Pods cannot be scheduled there — keeping non-GPU workloads off expensive GPU nodes.

**(2) `amd.com/gpu=8` is only a label, not an allocatable resource**

The node label says `amd.com/gpu=8`, but that is a descriptive label applied by DOKS — not a scheduler-allocatable resource (absent from allocatable). The label only states "this machine has 8 GPUs"; to allocate them you must still enable the device plugin or DRA.

**(3) Topology / node-selection labels**

| Label | Value | Purpose |
|---|---|---|
| `doks.digitalocean.com/gpu-model` | `mi325x` | Select by model (nodeSelector) |
| `doks.digitalocean.com/gpu-brand` | `amd` | Node selection for the AMD metrics DaemonSet |
| `doks.digitalocean.com/is-gpu-fabric-connected` | `true` | Node selection for the RDMA device plugin |
| `doks.digitalocean.com/gpu-fabric-nic-count` | `8` | Fabric NIC count, matching the 8 NADs |
| `doks.digitalocean.com/image-variant` | `gpu-amd` | GPU-AMD image variant (ROCm preinstalled); switching variants requires node rebuild |
| `topology.kubernetes.io/region` | `sfo2` | Topology scheduling |

**(4) Resource availability (state at the end of chapter 1)**

| Resource | Status | Reason |
|---|---|---|
| GPU (`amd.com/gpu` / DRA) | ❌ not allocatable | Neither `amd_gpu_device_plugin` nor `amd_gpu_dra_driver` enabled; no allocatable entry, no DeviceClass/ResourceSlice |
| RDMA (`rdma/fabric0-7`) | ✅ 100 each, allocatable | `rdma-shared-dp-ds` is deployed by default on fabric nodes, independent of the GPU switches |

> The full recipe for a GPU workload = **toleration (taint) + resource (DRA or device plugin) + optional nodeSelector**. At the end of this chapter only "resource" is missing — chapter 3 fills it in by enabling the device plugin (GPU allocatable=8).

## 2 Shared Storage (DO Spaces + rclone)

[↑ Back to TOC](#table-of-contents)

**Goal:** give every node a shared directory (scripts, data, job output). The approach follows chapter 2 of `~/work/slinky/medium.md`: **DO Spaces (S3-compatible object storage) + rclone mount** — a DaemonSet mounts bucket `rs-hpc` at `/mnt/ds` on every node, and application Pods consume it via hostPath. Deployed and verified on this cluster 2026-11-23.

### 2.1 Design

| Item | Value |
|------|------|
| Object storage | DO Spaces bucket `rs-hpc` (sfo2, same region as the nodes) |
| K8s side | DaemonSet `rclone-ds` (`kube-system`, cluster-infrastructure level, tolerates all taints so it covers the GPU node): a privileged Pod runs `rclone mount`; hostPath `/mnt/ds` with **Bidirectional mountPropagation** |
| Credentials | Spaces access/secret keys in Secret `rclone-config` (`kube-system`), generated from the local `~/.config/rclone/rclone.conf` |
| Mount options | `--vfs-cache-mode=writes --vfs-write-back=1s --dir-cache-time=5s --umask=000 --file-perms=0755 --dir-perms=0775 --allow-other --allow-non-empty` (`--file-perms=0755` preserves the execute bit; `--allow-other` lets other Pods access the fuse mount) |
| Data propagation | Pod write → local VFS cache → upload to S3 after 1s → peer directory cache refreshes within 5s; total ~2–6 s |
| Application usage | hostPath `/mnt/ds` + `mountPropagation: HostToContainer`; no PV/PVC |

Unlike NFS: not a POSIX filesystem, no cross-machine file locks; the upside is the data lives in object storage, independent of the cluster's fate.

### 2.2 Deployment

``` bash
# 0. Precheck: rclone config works (local remote "ds")
rclone lsd ds:                       # should list rs-hpc

# 1. Secret (kube-system, same namespace as the DaemonSet)
kubectl -n kube-system create secret generic rclone-config \
  --from-file=rclone.conf=$HOME/.config/rclone/rclone.conf

# 2. DaemonSet (manifest: rclone-ds.yaml, copied from slinky/medium, unmodified)
kubectl apply -f rclone-ds.yaml
kubectl -n kube-system rollout status daemonset/rclone-ds --timeout=180s
```

Measured: **3/3 Running** (one per node: 2×CPU + 1×MI325X). Key points (same as the medium cluster):

- `mountPropagation: Bidirectional` is mandatory: the fuse mount happens inside the Pod's mount namespace; without bidirectional propagation the host side sees only an empty directory
- Privileged + hostPID: required by fuse mount
- VFS write-cache memory limit is 1Gi; watch it during large-write bursts

### 2.3 Verification (measured 2026-11-23)

Start one throwaway Pod on each node class (CPU + AMD GPU, `default` namespace, `rclone-test.yaml` — adapted from the medium version by dropping the NVIDIA Pod), and have them write and read each other's files:

``` bash
kubectl apply -f rclone-test.yaml
kubectl -n default wait --for=condition=Ready pod/ds-test-cpu pod/ds-test-amd --timeout=180s
kubectl -n default exec ds-test-cpu -- cat /mnt/ds/ds-test-cpu.txt /mnt/ds/ds-test-amd.txt
kubectl -n default exec ds-test-amd -- cat /mnt/ds/ds-test-cpu.txt /mnt/ds/ds-test-amd.txt
```

Measured: files written by the two Pods (`ds-test-cpu` landed on a CPU node, `ds-test-amd` on the GPU node) are **mutually visible and identical**; readable on the peer within 8 s of writing.

Cleanup: `kubectl delete -f rclone-test.yaml`; deletion of test files is asynchronous (the delete may be lost if the VFS container dies first), so confirm with `rclone delete ds:rs-hpc/ds-test-*.txt` that the bucket is clean (verified clean this run).

### 2.4 Boundaries and Caveats

- **No cross-machine file locks**: concurrent writes to the same file from multiple nodes overwrite each other; adopt the convention "one file is written by one node", and keep binaries/environments requiring atomic read-modify-write off the shared directory
- **Writes/deletes are asynchronous**: after deleting important data, wait a few seconds or confirm with `rclone ls` before destroying the Pod holding the mount; for bulk transfers use `rclone copy/sync` directly rather than through the mount
- **Single mount point**: if the `rclone-ds` Pod dies, that node's shared directory is unavailable (the DaemonSet restarts it)
- **Ownership**: files are written root:root 0755 (execute bit kept)
- **Data outlives the cluster**: destroy or replace the cluster; the bucket keeps its data

### 2.5 Cleanup (when needed)

``` bash
kubectl -n kube-system delete ds rclone-ds
kubectl -n kube-system delete secret rclone-config
# bucket data is not deleted; node /mnt/ds becomes an empty directory, harmless
```

## 3 Enabling the AMD GPU Device Plugin

[↑ Back to TOC](#table-of-contents)

### 3.1 Configuration

``` bash
# Enable the AMD GPU device plugin (classic device-plugin allocation)
doctl kubernetes cluster update rs-sfo2-solutions --enable-amd-gpu-device-plugin
```

Corresponding cluster setting: `amd_gpu_device_plugin: false → true`

### 3.2 Observations (measured 2026-11-23)

**Node: not rebuilt.** The GPU node is still `rs-mi325x8-pool-36oji1` (age not reset); labels and taints unchanged.

**New component**

| Component | Status | Note |
|---|---|---|
| `amd-gpu-device-plugin` | DaemonSet 1/1, Pod Running | Image `ghcr.io/digitalocean-packages/amd-gpu-device-plugin:1.31.0.10`; nodeSelector `gpu-brand=amd`, scheduled only on GPU nodes |

**Resource registration change (the core change)**

| Field | Before | After |
|---|---|---|
| `status.capacity.amd.com/gpu` | absent | `8` |
| `status.allocatable.amd.com/gpu` | absent | `8` |

The node goes from "labeled `amd.com/gpu=8` but no resource" to label and resource agreeing — the scheduler can now allocate GPUs via `resources.limits: amd.com/gpu: N`.

**Unchanged**

- Node labels and taints (`amd.com/gpu:NoSchedule`)
- RDMA (`rdma/fabric0-7`) and the other system components
- All 26 kube-system Pods Running, no restarts

## 4 Deploying the device-plugin Test Workload (GPU+RDMA+Fabric)

[↑ Back to TOC](#table-of-contents)

### 4.1 Configuration

``` bash
kubectl apply -f test-server-dp-mi325x8.yaml
```

Manifest highlights (StatefulSet `server-mi325x8`, 1 replica):

- **GPU**: `requests/limits amd.com/gpu: 8` (exclusive use of all 8 cards)
- **RDMA**: `rdma/fabric0-7`, 10 each (device plugin allocates RDMA device handles)
- **Additional NICs**: annotation `k8s.v1.cni.cncf.io/networks` attaches all 8 fabric NICs (`roce-net-fabric0@fabric0` … `roce-net-fabric7@fabric7`; the name after `@` is the in-Pod interface name)
- **Scheduling**: nodeSelector `gpu-brand=amd` + toleration `amd.com/gpu:NoSchedule`
- **Image**: `rocm/pytorch:rocm7.2.2_ubuntu24.04_py3.12_pytorch_release_2.7.1` (ROCm 7.2 + PyTorch 2.7.1)
- **Storage**: `/dev/shm` as a 128Gi memory emptyDir (NCCL shared memory); HF cache via hostPath; **`/shared` mounts the node's `/mnt/ds` (chapter 2 storage, `HostToContainer` propagation)**
- **Capabilities**: `IPC_LOCK` (memory locking, required by RDMA)

### 4.2 Observations (measured 2026-11-23, success)

The Pod scheduled onto GPU node `rs-mi325x8-pool-36oji1` (10.152.1.36), 1/1 Running.

| Check | Result |
|---|---|
| **GPU injection** | 8 `/dev/dri/cardX` + 8 `renderDXXX` visible in the container; `rocm-smi` sees 8 AMD Radeon Graphics (MI325X); **PyTorch `torch.cuda.device_count()=8`** |
| **RDMA devices** | `ibv_devices` lists mlx5_0 ~ mlx5_7, 8 RDMA devices; `/dev/infiniband/` contains uverbs0-7, umad, etc. |
| **fabric NICs** | `ip link` in the Pod shows fabric0-7, 8 physical NICs (moved in by host-device, hardware MACs), plus eth0 (Cilium veth) |
| **Shared storage `/shared`** | `mount` shows `ds:rs-hpc on /shared type fuse.rclone`; GPU Pod write → CPU-node Pod (hostPath + HostToContainer) read it in ~4 s, bucket in sync; test files cleaned up (2026-11-23) |

Storage verification details and debugging lessons:

- Verification path: GPU Pod wrote `/shared/dra-xnode.txt` → local `rclone cat` confirmed the bucket upload → a CPU-node throwaway Pod (explicit hostPath + `HostToContainer`) polled and read it in ~4 s → deleted and confirmed clean with `rclone ls`
- Debugging lesson: a `kubectl run` verification Pod was once started without the volume and failed with "directory does not exist", resembling a storage fault; only after SSHing to the node and seeing the fuse mount healthy was it traced to a manifest error. **When debugging, first distinguish "not mounted in the Pod" from "not mounted on the node" — going straight to the node is fastest**
- `/shared` shows the medium cluster's existing directories (app-test, hpc, …) — **this cluster shares bucket `rs-hpc` with the medium cluster**; mind the §2.4 boundaries when writing to the same directories

### 4.3 In-Pod Resource Panorama

```
eth0@if21      ← Cilium veth (Pod network / Service / DNS)
fabric0-7      ← 8 physical NICs (moved in by Multus host-device)
mlx5_0-7       ← 8 RDMA devices (allocated by the rdma/fabric0-7 device plugin)
/dev/dri/*     ← 8 AMD GPUs (allocated by the amd.com/gpu device plugin)
/dev/shm       ← 128Gi tmpfs (IPC_LOCK + memory emptyDir)
/shared        ← DO Spaces rs-hpc (rclone fuse, propagated from node /mnt/ds)
```

### 4.4 Conclusions

- On the device-plugin path, `resources.limits` + toleration is enough to get the whole machine's GPUs; combined with Multus NADs and the RDMA plugin, GPU exclusivity + direct Fabric attach + RDMA are all in place simultaneously
- This workload can serve later series analyses: RoCE/NCCL performance, GPU topology, etc.

## 5 Delivery Mechanism Analysis: How GPU, RDMA, Fabric, and Shared Storage Enter a Pod

[↑ Back to TOC](#table-of-contents)

Method: in-Pod observation + SSH into the GPU node (resolve the IP at runtime with `kubectl get node -o wide`), cross-validated, tracing from the K8s API all the way down to kernel device numbers.

Reading guide: **start with [5.7 four-chain overview](#57-four-chain-overview) for the conclusions, then unpack each chain**. The component chains in 5.2/5.3 split into an **advertisement** line (a bottom-up ledger built at plugin startup, independent of any Pod) and a **consumption** line (top-down per-Pod device pickup and injection); 5.4/5.5 have no advertisement stage (annotation/mount — self-selected, self-served), only the consumption line. Adjacent components do not necessarily call each other directly; kubelet/API Server relay positions appear in the diagrams as they occur.

### 5.0 Dissection Specimen: full-chain record of server-mi325x8-0

Using the actually deployed Pod as the specimen, the key numbers at each layer (measured 2026-11-23); the following sections unpack each chain.

**Pod identity and request**

| Item | Value |
|---|---|
| Pod UID | `7f0f2304-2449-4114-8ef1-fc249766e9ab` |
| Node | `rs-mi325x8-pool-36oji1` |
| requests | `amd.com/gpu: 8` + `rdma/fabric0-7: 10`×8 |
| annotation | `roce-net-fabric0@fabric0 … fabric7@fabric7` |
| Image | `rocm/pytorch:rocm7.2.2` (user-space driver ships with the image) |

**① Scheduler ledger**: node allocatable 8 − requests 8 = 0 remaining; binding writes nodeName (landing in etcd via the API Server).

**② kubelet allocation** (node checkpoint, exact PodUID match):

```
amd.com/gpu → ["0000:83:00.0","0000:8b:00.0","0000:93:00.0","0000:9b:00.0",
               "0000:a3:00.0","0000:ab:00.0","0000:b3:00.0","0000:bb:00.0"]
```

The PCIe addresses originate from `location_id` in the kfd sysfs.

**③ OCI spec (config.json of container task `0b5485…`)** — **34 device files** injected in total:

| Group | Count | Contents |
|---|---|---|
| `/dev/dri` | 16 | 8×cardN (226:x) + 8×renderDN |
| `/dev` | 1 | `/dev/kfd` (240:0, the shared compute entry point of all 8 cards) |
| `/dev/infiniband` | 17 | uverbs0-7 + umad0-7 + rdma_cm |

cgroup allowlist = **one deny-all rule + 34 per-device allows**, strictly one-to-one with the OCI devices.

**④ netns and mounts**: the 8 physical fabric NICs moved into the Pod (gone from the node); `/shared` ← fuse.rclone (mount propagation).

**⑤ The two halves of the driver**: inside the container `libhsakmt.so` is present, `rocminfo` sees 8 GPUs, `lsmod` shows no amdgpu (the kernel module is on the node); `torch.cuda.device_count()=8`.

> One sentence: Pod 7f0f2304 traded 8 requests for 8 PCIe addresses in the checkpoint, which became 34 device files + 34 cgroup allows + the netns migration of 8 NICs + 1 fuse mount tree inside the container; the ROCm user space in the image finally reaches the node kernel's amdgpu/amdkfd by ioctl across those device files.

Primary evidence file: `server-mi325x8-0.config.json` (the complete OCI spec of this Pod, downloaded from the node's task directory and archived pretty-printed; tasks change when the Pod is rebuilt, so this is a snapshot at dissection time).

### 5.1 Panorama: a Pod's resources from request to ready

The end-to-end flow of Pod creation, and where each resource class enters:

```
kubectl apply (Pod spec: resources.limits / annotation / volume)
   ↓
API Server → etcd
   ↓
Scheduler (sees only "counts"): filter (taints/nodeSelector) → score → bind node
   ↓                    ← GPU: amd.com/gpu=8 ✅  RDMA: rdma/fabric0-7 ✅
kubelet (obtains "specific devices" via the plugin's Allocate())
   ↓                    ← GPU: 8 PCIe addresses   RDMA: uverbs device list
CRI → containerd: assemble OCI spec
   ↓                    ← GPU/RDMA written into linux.devices + cgroup allowlist
   ↓                    ← Fabric NICs: Multus/host-device performs netns migration here
   ↓                    ← /shared: mountPropagation attaches the fuse mount tree
Container starts (runc)
```

Key division of labor across the four chains:

| Chain | Who defines "what it is" | Who decides "who gets it" | Who performs "injection" |
|---|---|---|---|
| GPU | device plugin (PCIe addresses) | scheduler + kubelet | containerd (OCI devices + cgroup) |
| RDMA | device plugin (verbs devices) | scheduler + kubelet | containerd (OCI devices + cgroup) |
| Fabric | NAD (NIC names) | Pod annotation, self-selected | host-device (kernel netns migration) |
| Shared storage | rclone (fuse mount) | any Pod that mounts the volume | kernel mount propagation |

> Key observation: in the scheduler's eyes there are only counts; "which 8" is decided by kubelet only after binding.

### 5.2 The GPU Delivery Chain

**Component chain** (two lines — advertisement and consumption: advertisement happens at plugin startup and is unrelated to any Pod; after the Pod binds, the consumption line runs, direction flipped, top-down):

```
① Advertisement line (beforehand, bottom-up, resident ListAndWatch):
amd-gpu-device-plugin ──8× PCIe addresses──→ kubelet ──folded into node status──→ scheduler (ledger built)

② Consumption line (per Pod, top-down):
scheduler ──filter/bind node per ledger──→ kubelet
kubelet ──Allocate(): request specific devices──→ plugin ──Mounts+Envs+ID──→ kubelet
kubelet ──CRI: device numbers──→ containerd ──OCI devices + cgroup──→ runc
```

**Cross-validation** (three pieces of evidence that interlock, measured 2026-11-23):

```
kubelet checkpoint (/var/lib/kubelet/device-plugins/kubelet_internal_checkpoint):
  server container amd.com/gpu →
  ["0000:83:00.0","0000:8b:00.0","0000:93:00.0","0000:9b:00.0",
   "0000:bb:00.0","0000:a3:00.0","0000:ab:00.0","0000:b3:00.0"]

lspci (node): 83/8b/93/9b/a3/ab/b3/bb:00.0 → Instinct MI325X VF ✅ matches checkpoint

container OCI spec: linux.devices injects /dev/kfd(240:0) + 8×card(226:x) + 8×renderDN one by one;
              resources.devices deny-all first, then per-device allows (cgroup allowlist)
```

> Conclusion: GPU delivery = three layers — PCIe addresses (plugin allocation) → OCI devices (node-side creation) → cgroup allowlist (kernel isolation); the whole chain from "which 8" to "only these 8" is traceable.

### 5.3 The RDMA Delivery Chain

**Component chain** (isomorphic to the GPU chain, likewise two lines; scans `/dev/infiniband/` and registers `rdma/fabric0-7` grouped by fabricX, 100 shared slots each):

```
① Advertisement line (beforehand, bottom-up):
rdma-shared-dp-ds ──fabric0-7, 100 slots each──→ kubelet ──ledger──→ scheduler

② Consumption line (per Pod, top-down):
scheduler ──bind node per ledger──→ kubelet
kubelet ──Allocate(): request handles──→ plugin ──uverbs/umad/rdma_cm list──→ kubelet
kubelet ──CRI──→ containerd ──OCI devices + cgroup──→ runc
```

**Cross-validation**:

- Node `ibv_devices`: mlx5_0~7 (NIC hardware ownership unchanged)
- checkpoint: `rdma/fabric0-7` each allocated 10 device IDs to the server container
- OCI spec injects `uverbs0-7`, `umad0-7`, `rdma_cm` (major 231/10), cgroup allows in sync; `ibv_devices` inside the Pod sees the same ✅
- Detail: RDMA delivers **device handles**; the NICs stay on the host and can be shared by multiple Pods; the plugin log's `rdma/fabric8-15 exposing 0` is normal enumeration on an 8-NIC machine

**Two paths distinguished**: the device-plugin path advertises to the scheduler (an integer ledger isomorphic to GPU's); the Multus host-device path does not — this Pod took both paths for every NIC.

### 5.4 The Fabric NIC Delivery Chain

**Component chain** (chronological; arrows = what is passed):

```
Pod annotation (self-selected NAD; bypasses the scheduler ledger)
kubelet ──CNI ADD delegation──→ multus-daemon (thick shim)
multus-daemon ──reads NAD, invokes──→ host-device plugin
host-device ──NIC moved into Pod netns (kernel)──→ done
```

**Cross-validation**:

```
Node (host netns): ip -br link → only eth0; fabric0-7 all gone ✅
Pod netns:         ip -br link → eth0 (Cilium veth) + fabric0-7 (real hardware MACs)
```

- The in-Pod fabric0 MAC (`52:00:e6:8f:47:44`) and the node's mlx5_0 GUID (`5200e6fffe8f4744`) share the **same origin** — it is that physical NIC
- multus-daemon logs each `Add: …:default/roce-net-fabric1(roce-net-fabric1):fabric1` (with netns path and MAC), each accompanied by K8s Event `AddedInterface`; 9 interfaces complete in ~4 s

**Contrast with RDMA**: Fabric is whole-NIC exclusive (the NIC leaves the host); RDMA capability is shared (the NIC stays; verbs are metered out).

### 5.5 The Shared Storage Delivery Chain (fuse + mount propagation)

**Component chain** (chronological; arrows = what is passed):

```
rclone-ds (node-resident) ──fuse mount /mnt/ds (shared:722)──→ kernel
Pod spec: hostPath + mountPropagation:HostToContainer
kubelet ──mount request──→ containerd ──bind mount──→ runc (/shared appears in the container)
```

**Cross-validation**:

1. Node `/proc/<rclone-pid>/mountinfo`: `/mnt/ds` tagged `shared:722` (Bidirectional, propagated back to the host)
2. In-Pod `mount`: `ds:rs-hpc on /shared type fuse.rclone` — the same mount as on the node
3. Cross-node read/write: GPU Pod writes → CPU-node Pod reads in ~4 s, bucket in sync (measured in 4.2)

**Is CSI involved? No** — hostPath points straight at the directory; no PVC/PV/StorageClass; `csi-do-node` (DOKS block-storage CSI) is present but uninvolved. Reason: object storage is not a block device; we chose the "infrastructure-first" bypass pattern.

### 5.6 Is the CDI interface used? (Measured: no)

CDI (Container Device Interface) is a standard for "drivers define device-injection specs, runtimes expand them" — note that it **specifies file formats and locations (`/etc/cdi` etc.), not a socket-style call interface**: the driver writes spec files, the runtime reads and expands them; the two sides never interact. Measured on this cluster, **neither device-class injection (GPU/RDMA) goes through CDI** (Fabric/storage have no device-injection stage by nature). Four pieces of evidence:

| Check | Measured result | Meaning |
|---|---|---|
| OCI spec `linux.devices` | all explicit major/minor (e.g. card0 = 226:0), no `driver: cdi` | devices injected directly by kubelet as device numbers — the classic device-plugin path |
| Container annotations | no `cdi.k8s.io/*` annotations at all | kubelet passed no CDI device IDs through CRI |
| `/etc/cdi`, `/var/run/cdi` | **directories do not exist** | no CDI spec files on the node; no component ever produced CDI specs |
| kubelet checkpoint `AllocResp` | the classic `Mounts + Envs + ID` triple | no CDIDevice field in the plugin's Allocate response |

Worth noting: containerd has `enable_cdi = true` and `cdi_spec_dirs` configured — **the runtime side of CDI is ready**; what's missing is only the plugin side: `amd-gpu-device-plugin:1.31.0.10` and the RDMA shared plugin (v1.5.4) are both classic-mode.

Contrast with DRA (to be verified when redoing the DRA experiment): DRA drivers in K8s 1.37 typically emit device specs via CDI (driver generates CDI spec → kubelet passes only the device name → containerd expands per the spec). The same checks (`/etc/cdi`, annotations, the devices driver field) can then compare the two chains.

### 5.7 Four-Chain Overview

| | GPU | RDMA | Fabric NIC | Shared storage |
|---|---|---|---|---|
| Providing component | amd-gpu-device-plugin | rdma-shared-dp-ds | Multus + NAD (host-device) | rclone-ds (fuse) |
| API surface | `resources.limits` | `resources.limits` | Pod annotation | volume + mountPropagation |
| Allocation granularity | per PCIe address | verbs device sharing slots | whole physical NIC | per directory (whole bucket) |
| Kernel mechanism | OCI devices + cgroup | OCI devices + cgroup | netns migration | mount propagation |
| Exclusive/shared | exclusive | shared | exclusive | shared (eventually consistent, async) |
| Node-side residue | devices still there (cgroup-isolated) | NICs + devices all there | NICs gone (moved into the Pod) | mount resident on the node (Pods merely view it) |
| Essence of delivery | device nodes (char devices) | device nodes (char devices) | physical interfaces | mount tree |

> The four chains reduce to three kernel mechanisms: **device-node injection** (GPU/RDMA, cgroup isolation), **network-namespace migration** (Fabric, physical relocation), and **mount propagation** (storage, tree reference). K8s's "resource" concept is a unified scheduling abstraction layered on top of these mechanisms.

## Appendix

[↑ Back to TOC](#table-of-contents)

- DOKS Changelog: https://docs.digitalocean.com/products/kubernetes/details/changelog/
- DOKS support for GPUs and Dynamic Resource Allocation (DRA): https://docs.digitalocean.com/products/kubernetes/details/supported-gpus/#dynamic-resource-allocation
