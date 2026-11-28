# DRA Experiments (Phase 2: DRA enabled, compared against the device-plugin baseline)

The previous phase (`basic1.md`) established the GPU baseline with device plugins: 8-card exclusivity + RDMA + Fabric + shared storage all working; mechanism background in `concepts1.md`. This phase switches to **DRA** and observes the differences step by step. For the node-side GPU observation tool amd-smi, see [amd-smi-node-install.md](amd-smi-node-install.md).

## Table of Contents

- [1 Switchover: disable the device plugin, enable DRA](#1-switchover-disable-the-device-plugin-enable-dra)
- [2 IPvlan virtual networks: Whereabouts IPAM + new NADs](#2-ipvlan-virtual-networks-whereabouts-ipam--new-nads)
- [3 Deploying the DRA test workload (ResourceClaim) + vLLM](#3-deploying-the-dra-test-workload-resourceclaim--vllm)
- [Appendix](#appendix)

## 1 Switchover: disable the device plugin, enable DRA

[↑ Back to TOC](#table-of-contents)

### 1.1 Steps

``` bash
# 0. Delete the phase-1 test workload
kubectl delete -f test-server-dp-mi325x8.yaml

# 1. Disable the device plugin
doctl kubernetes cluster update rs-sfo2-solutions --enable-amd-gpu-device-plugin=false

# 2. Enable the DRA driver
doctl kubernetes cluster update rs-sfo2-solutions --enable-amd-gpu-dra-driver
```

The ordering matters:

- **Step 0 must come first** — after the plugin is disabled, `allocatable` immediately drops to zero (see 1.2 ①); any surviving GPU Pod would be "oversold", so clean up before flipping the switch
- Both `doctl` commands are cluster-level switches (`amd_gpu_device_plugin` / `amd_gpu_dra_driver`); they **can coexist**, but then two ledgers exist at once — this experiment deliberately does "break first, then build"
- The two switches behave asymmetrically (measured in 1.2): disabling does **not** rebuild nodes; enabling **recycles and rebuilds the GPU node** (applying the `dra-enabled` label) — the latter takes ~10 minutes, during which all Pods on that node are rescheduled

### 1.2 Observations (measured 2026-11-24)

View the switchover along the timeline in three steps: **① break** (plugin disabled, ledger severed) → **② build** (node rebuilt, driver ready) → **③ artifacts** (the three things the driver leaves in the API and on the node).

**① Device plugin disabled — the ledger is severed** (inverse of the enablement in phase-1 chapter 3):

| Item | Result | Meaning |
|---|---|---|
| DaemonSet | `amd-gpu-device-plugin` gone | the registrant exits |
| allocatable | old node's `amd.com/gpu` momentarily **0**; after node rebuild the key is **entirely absent** on the new node | kubelet merely keeps the key at 0; with no registrant the key vanishes — the ledger is cut off from the device-plugin era |
| Node | **not rebuilt** (subtraction in place, consistent with phase 1) | disabling does not touch the node |
| RDMA | `rdma/fabric0-7`, 100 each, unaffected | the GPU switches are orthogonal to the RDMA plugin |

**② DRA enabled — node rebuild and driver readiness**:

| Item | Result |
|---|---|
| GPU node | **recycled and rebuilt**: `36oji1` → `36j1aw`, with the `dra-enabled=true` label (same rationale as concepts1 1.3 / the baseline conclusion: labels can only be injected at node creation — hence DRA's "addition" rebuilds the node, asymmetric with ①'s in-place subtraction) |
| New DaemonSet | `amd-dra-driver-gpu-kubelet-plugin` (image `ghcr.io/digitalocean-packages/amd-gpu-dra-driver:v1.0.1`), 1/1 Running |
| **Readiness taints (new phenomenon)** | During rebuild the node carries `readiness.k8s.io/DOKSAmdGpuReady=pending` and `DOKSCriticalComponentsReady=pending` (NoSchedule), auto-removed once the driver is ready — device readiness becomes a taint gate, one more "GPU availability" gate than phase 1. The API backing is the built-in `DeviceTaintRule` (resource.k8s.io), kin to the artifacts in ③ |

**③ The three artifacts of driver readiness** — each takes over an old device-plugin mechanism at its own layer:

| Artifact | Layer | What it replaces | Measured on this cluster |
|---|---|---|---|
| **DeviceClass** | admission template | (no direct counterpart) declares "which devices belong to this class, how to select" | `gpu.amd.com` (resource.k8s.io/v1), with `extendedResourceName: amd.com/gpu` — DRA's compatibility bridge wrapping an extended resource |
| **ResourceSlice** | device ledger | the plugin's integer registration list → a structured device catalog | `00000-gpu.amd.com-rs-mi325x8-pool-36j1aw-r5k4s`, 8 devices |
| **CDI spec** | injection manual | the plugin's Allocate response payload → a standard file | `/var/run/cdi/k8s.gpu.amd.com-gpu_common.yaml` |

> The first two are **built-in `resource.k8s.io` APIs, not CRDs** — this is the linchpin that lets DRA enter the scheduler's field of view (the scheduler natively understands built-in objects; contrast Multus's NAD, a CRD, which is why the scheduler is blind to NICs). Rationale and verification commands in [concepts2.md 1.2](concepts2.md#12-本集群的实测形态).

**What a ResourceSlice is, and who creates it** (details in [concepts2.md 1.3](concepts2.md#13-resourceslice设备的结构化描述)): DRA's device-ledger object (one "device catalog" per node, stored in etcd, cluster-visible); the **creator is the node's DRA driver** (the DaemonSet from ②, which scans hardware once ready and writes the result into the API) — the `rs-mi325x8-pool-36j1aw` inside the name is the node name; node rebuilds produce a new slice (query live with `kubectl get resourceslice`).

**ResourceSlice device attributes** (the essential difference from the device-plugin integer ledger; single-device sample):

```yaml
attributes:
  deviceID: "0x74b9"                  # MI325X
  driverVersion: "6.19.14"           # amdgpu kernel driver version
  numaNode: 1                         # NUMA affinity now visible to scheduling
  partitionProfile: "spx_nps1"        # GPU partition profile
  resource.kubernetes.io/pciBusID: "0000:a3:00.0"
  resource.kubernetes.io/pcieRoot: "pci0000:a0"
  type: "amdgpu"
capacity:
  computeUnits: 304
  memory: 261824Mi
```

Read commands (to reproduce the sample; note the stored view uses **flat bare keys**, unlike the synthesized nested view CEL sees — see 3.1):

``` bash
# ① Full YAML (attributes + capacity, most complete)
kubectl get resourceslice -o yaml

# ② Single-device sample (matching the one above)
kubectl get resourceslice -o json | jq '.items[].spec.devices[0]'

# ③ All 8 cards as a NUMA ↔ PCIe table (2 domains × 4 cards at a glance)
kubectl get resourceslice -o json | jq -r \
  '.items[].spec.devices[] | "\(.attributes.numaNode.int)\t\(.attributes["resource.kubernetes.io/pciBusID"].string)\t\(.name)"'
```

Measured output of ③ (NUMA↔BDF, consistent with the sysfs trace in 3.3):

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

**CDI check (verifying the phase-1 5.6 prediction)**. Phase-1 5.6 measured with four checks that device plugins don't use CDI, and predicted DRA would. Re-running the **same checks** here, the result flips:

| Check | device-plugin (phase 1) | DRA (this phase) |
|---|---|---|
| CDI directory | absent | **`/var/run/cdi/` exists** |
| CDI spec file | none | `k8s.gpu.amd.com-gpu_common.yaml` |
| Where the "what to inject" knowledge lives | hardcoded in the plugin's Allocate response; kubelet passes device numbers through | the driver writes a standard spec file; containerd expands per the file |

Chain confirmed: the driver continuously generates specs at runtime → when kubelet creates a Pod it passes only the device name (`gpu.amd.com/gpu_common`) → containerd reads the spec and expands into OCI devices + env. For the theory (CDI's "I" is a file contract, not a socket; the contrast with the device-plugin gRPC) see [concepts2.md chapter 3](concepts2.md#三注入); per-claim dedicated specs (one `…-gpu_<claimUID>.yaml` per claim, containing the allocated cards) are covered by the 3.1 measurements.

**New-node infrastructure auto-recovered** (DaemonSet self-healing, zero manual work): multus, rclone-ds (`/mnt/ds` ready), ssh-pubkey, rdma-shared-dp, cilium, csi, and the AMD metrics collector all in place; the node's fabric0-7 NICs are normal.

### 1.3 Phase comparison cheat sheet (before → after)

| | device-plugin (phase 1) | DRA (this phase) |
|---|---|---|
| GPU ledger | Node allocatable integer `amd.com/gpu: 8` (node-local, private) | ResourceSlice with 8 structured device objects (**built-in API, cluster-visible**) |
| Scheduler's view | counts only | counts + attributes (NUMA/PCIe/capacity/partition) |
| Injection mechanism | kubelet injects device numbers directly (no CDI) | **driver generates CDI spec; containerd expands per the spec** |
| Node | enabling the plugin doesn't rebuild | enabling DRA rebuilds (label) + readiness-taint gating |
| RDMA / Fabric / storage | unaffected by the GPU switches (measured) | same |

## 2 IPvlan Virtual Networks: Whereabouts IPAM + New NADs

[↑ Back to TOC](#table-of-contents)

**Motivation**: chapter 3 needs **multiple DRA Pods on one node** (the A/B vLLM pair), each wanting fabric networking and RDMA — the ideal is **multiple Pods sharing the same physical NIC and its RDMA capability with zero coordination** (no "you hold the card while I wait"). The chapter-1 host-device path cannot do this: it is **whole-NIC migration** — one NIC belongs to one Pod at a time (concepts1 3.3, "exclusive"), and while the NIC is inside the Pod the host's RDMA plugin cannot enumerate it and its slot count drops to 0 (a dynamic interaction discovered in practice, captured in 3.5) — a second Pod is blocked twice over: "NIC occupied + slots 0". This chapter introduces **ipvlan virtual interfaces** to hit the goal: the NIC stays on the host, the Pod gets its L2 virtual sub-interface, and **multiple Pods share one physical NIC naturally**; the RDMA plugin's enumeration stays stable and slots remain 100 — each Pod just takes verbs handles as needed (the shared model is oversubscribed by design, no coordination needed); IPs are handed out by **Whereabouts IPAM**, so Pods don't negotiate addressing either.

### 2.1 Deploy: Whereabouts IPAM CNI

``` bash
# Four manifests in one shot (from the k8snetworkplumbingwg/whereabouts upstream):
#   daemonset-install (whereabouts CNI binary on every node)
#   ippools + overlappingrangeipreservations CRDs (IP pool bookkeeping objects)
#   reconciler-deployment (reclaims IPs of exited Pods)
kubectl apply \
  -f https://raw.githubusercontent.com/k8snetworkplumbingwg/whereabouts/master/doc/crds/daemonset-install.yaml \
  -f https://raw.githubusercontent.com/k8snetworkplumbingwg/whereabouts/master/doc/crds/whereabouts.cni.cncf.io_ippools.yaml \
  -f https://raw.githubusercontent.com/k8snetworkplumbingwg/whereabouts/master/doc/crds/whereabouts.cni.cncf.io_overlappingrangeipreservations.yaml \
  -f https://raw.githubusercontent.com/k8snetworkplumbingwg/whereabouts/master/doc/crds/reconciler-deployment.yaml
```

Measured (2026-11-24): `whereabouts` DaemonSet **3/3** (one per node, including the GPU node), `whereabouts-reconciler` Deployment 1/1, both CRDs ready.

### 2.2 Deploy: ipvlan NADs (ipvlan-network-attachments.yaml)

``` bash
kubectl apply -f ipvlan-network-attachments.yaml
kubectl get network-attachment-definitions    # ipvlan-fabric0 ~ fabric7, 8 total
```

Structure of each NAD (the key differences from the chapter-1 host-device NAD):

```yaml
config: '{
    "type": "ipvlan",
    "master": "fabric0",       # parent interface: the physical NIC stays on the host;
                               # the Pod gets its virtual sub-interface
    "mode": "l2",              # L2 mode (ipvlan also has l3/l3s)
    "ipam": {
      "type": "whereabouts",   # ← the host-device version has no IPAM (fabric NICs carry
      "range": "192.168.100.0/24"   #   their own addressing); ipvlan interfaces
    }                                #   must have someone hand out IPs
  }'
```

The 8 NADs use independent /24s: fabric0→192.168.**100**.0/24 … fabric7→192.168.**107**.0/24.

### 2.3 Comparison with the host-device approach

| | host-device (chapter 1) | ipvlan + Whereabouts (this chapter) |
|---|---|---|
| What the Pod gets | the whole physical NIC (netns migration) | the NIC's L2 virtual sub-interface |
| Sharing | exclusive (one NIC, one Pod) | **multiple Pods share one physical NIC** |
| NIC location | leaves the host (gone from `ip link`) | stays on the host (stable RDMA plugin enumeration) |
| Who assigns IPs | no IPAM (fabric NICs self-addressed; the app configures) | Whereabouts from the range (IPPool objects keep books) |
| RDMA semantics | Pod holds verbs devices + the NIC itself | Pod uses RDMA via the shared netns (pairs with the rdma plugin's shared mode) |
| Best for | one Pod owning all 8 cards (vLLM TP) | multi-Pod NIC sharing / network-plane slicing |

Both NAD families coexist: `roce-net-fabricX` (host-device) and `ipvlan-fabricX`; which annotation a Pod uses decides which kind of network it gets.

### 2.4 Verification

``` bash
kubectl -n kube-system describe configmap whereabouts-config    # IPAM config
kubectl -n kube-system describe daemonset whereabouts          # node coverage
kubectl get ippools.whereabouts.cni.cncf.io                    # IP pools (allocation records appear after the first Pod attaches)
```

> Verified (during the 3.2 deployment): inside the container, 8 virtual sub-interfaces with IPs (`ip -br addr` shows fabric0@if4 …); on the host, all 8 NICs still present (`ip -br link` unchanged); IPPool bookkeeping lives in the **kube-system** namespace (`kubectl get ippools -n kube-system`; not finding them in default is a common trap), plus `OverlappingRangeIPReservation` records per IP; and RDMA slots stay at 100 without fluctuation (ipvlan doesn't migrate NICs — plugin enumeration is stable; see the 3.2 comparison table).

## 3 Deploying the DRA Test Workload (ResourceClaim) + vLLM

[↑ Back to TOC](#table-of-contents)

Manifest `test-server-dra-mi325x8.yaml` (**a merged four-object document**: one YAML with `---` separators holding 2 claim templates + 2 StatefulSets — one `kubectl apply -f` to deploy, one `delete -f` to tear down; A/B are experimental units that are each other's control, and merging guarantees the "running simultaneously" semantics): one vLLM per Pod (Qwen3-8B, TP=4), all networking via ipvlan (chapter 2), GPU-memory profiles staggered for easy distinction.

### 3.1 Claim authoring and key rules

**GA structure** (resource.k8s.io/v1; quite different from older docs — trust `kubectl explain resourceclaimtemplate.spec.spec --recursive` above all):

```yaml
devices:
  requests:
    - name: <request-name>        # semantic naming; constraints/consumers reference by name
      exactly:                    # the request wraps in exactly (there is also firstAvailable)
        deviceClassName: gpu.amd.com
        allocationMode: ExactCount      # or All
        count: N
        selectors:                       # optional: CEL attribute filters
          - cel: { expression: '...' }
  constraints:
    - matchAttribute: <fully-qualified-name>   # same-value relation across requests (no value filtering!)
      requests: [...]
```

**The correct CEL nesting (measured on this cluster)** — the slice's stored view uses flat bare keys (what kubectl shows); the scheduling runtime synthesizes a vendor/standard-namespaced nested view — CEL accepts only the latter (theory in [concepts2.md 2.1](concepts2.md#21-设备决策前移从-kubelet-到-调度器)):

| Expression | Admitted by API | Schedules |
|---|---|---|
| `device.attributes["gpu.amd.com"].numaNode == 1` | ✅ | ✅ **the correct form** |
| `device.attributes["resource.kubernetes.io"].pcieRoot == "pci0000:a0"` | ✅ | ✅ the standard group works too |
| bare key + `.int/.string` suffix | ✅ | ❌ `no such key` |
| bare key direct comparison / `device.name` | ❌ | — |

**Constraints do no value filtering** (the GA schema has only matchAttribute/distinctAttribute/requests) — to "force a domain", use the **anchor + propagation** combo: one request anchors via a selector; the constraint pulls the rest to the same value.

**Form A (semantically forced NUMA 0)**:

```yaml
- name: gpu-4-numa-0
  exactly: { count: 4, selectors: [{cel: {expression: '...numaNode == 0'}}] }
```

**Form B (three requests, mixed granularity + pure constraint)**:

```yaml
- gpu-2a: count 2        # one request takes 2 cards — granularity can differ within a claim
- gpu-1b / gpu-1c: count 1 each
constraints: [{matchAttribute: gpu.amd.com/numaNode, requests: [gpu-2a, gpu-1b, gpu-1c]}]
```

B's landing zone is **inferred, not guaranteed** (the constraint only requires same-domain; landing on NUMA 1 relies on slice order + A having taken NUMA 0 — both scheduling orders converge) — when semantics must be forced, add a selector to gpu-2a.

**Form C (exact card picking, any cross-NUMA combination)** — using the standard group's pcieRoot with an `in` list (8 cards, 8 roots; naming a root = naming a card; manifest `test-server-dra-2345-mi325x8.yaml`, measured 2026-11-24):

```yaml
- name: gpu-4-pcie-picked
  exactly:
    count: 4
    selectors:
      - cel:
          expression: 'device.attributes["resource.kubernetes.io"].pcieRoot in ["pci0000:90", "pci0000:98", "pci0000:a0", "pci0000:a8"]'
```

Measured: picking GPUs 2/3/4/5 → allocated `gpu-16-144/24-152/32-160/40-168`, an exact hit (NUMA 0×2 + NUMA 1×2). Note that a cross-domain combination **cannot add the same-domain constraint** (requiring numaNode to agree necessarily fails).

With this, the DRA card-selection spectrum is fully measured on this cluster: **by count → by domain (numaNode) → by exact card (pcieRoot in)** — the last being inexpressible in the device-plugin era.

**CDI injection chain** (measured end to end): the driver generates a dedicated spec per claim (`/var/run/cdi/k8s.gpu.amd.com-gpu_<claimUID>.yaml`, containing the allocated device nodes) → kubelet passes the device name → containerd expands per the spec into OCI devices.

### 3.2 Deployment verification (measured 2026-11-24)

| Check | Form A (server-1) | Form B (server-2) |
|---|---|---|
| Allocation result | `gpu-0-128/8-136/16-144/24-152` (**the whole NUMA 0 domain**) | `gpu-32-160/40-168/48-176/56-184` (**the whole NUMA 1 domain**, split exactly per the 2/1/1 requests) |
| Container torch | 4 cards | 4 cards |
| RDMA | 8 uverbs each; node allocatable stays **100** (stable slots under ipvlan — cf. the chapter-2 motivation) | same |
| Network | 8 ipvlan sub-interfaces, `.1` of each subnet | `.2` on the same NIC — **two Pods sharing one physical NIC** |
| GPU-memory fingerprint | `--gpu-memory-utilization 0.6` → **160812/261824 MB (61.4%)**/card | 0.8 → **213229/261824 MB (81.5%)**/card (amd-smi tells the two vLLMs apart at a glance; slightly above nominal because the pool includes overhead) |

Observation highlights:

- **GPU renumbering inside the container**: allocated cards appear as HIP-ID 0..N-1, with the BDF column revealing true identity (`cuda:0` ≠ physical card 0) — the three-way cross-check: claim status (allocation record) ⇄ node amd-smi (physical BDF) ⇄ in-container torch/amd-smi (renumbered view)
- **claim status replays per request**: B's four allocations each carry `request: gpu-2a/gpu-1b/gpu-1c` — mixed granularity is traceable at the API level
- **Whereabouts bookkeeping lives in kube-system**: 8 /24 IP pools + per-IP OverlappingRangeIPReservation; not finding them in default is a common trap

### 3.2.1 Object state (raw command output, 2026-11-24)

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

Takeaways: the class's selector uses a **plain field** (`device.driver`), while user claims use the **attribute namespace** (`device.attributes[...]`) — two different addressable surfaces; `extendedResourceName: amd.com/gpu` is DO's compatibility bridge (monitoring still reads the old name); currently only the 2345 template remains (the merged pair was removed with `delete -f`).

### 3.3 Hardware topology and selection semantics

sysfs trace (per-card chain: root domain → host bridge → switch uplink/downlink → GPU):

```
NUMA 0:  80(83-card)  88(8b-card)  90(93-card)  98(9b-card)
NUMA 1:  a0(a3-card)  a8(ab-card)  b0(b3-card)  b8(bb-card)
```

- Each MI325X **owns a dedicated PCIe root complex** — a "two cards, same pcieRoot" constraint is **naturally unsatisfiable** on this machine (upstream examples' `cannot allocate all claims` is the topology's correct answer, not a bug)
- The meaningful affinity unit here is the **NUMA domain** (2 domains × 4 cards) — the numaNode selector/constraint is the right tool for topology alignment
- To name an exact card: use the standard group's pcieRoot (each card's root is unique; naming the root = naming the card) — measured with GPUs 2/3/4/5, cross-domain, exact hit (3.1 form C)

### 3.4 CPU-NUMA alignment: the numactl pattern (to be measured)

**Why it matters**: in TP inference, the engine's CPU processes aligning with their GPUs' NUMA domain **matters more to throughput than GPU-to-GPU PCIe locality** — the CPU work of prefill/decode (tokenization/preprocessing) is on the critical path; CPU/memory crossing domains also **disables GPUDirect RDMA**.

**Division of labor** (DOKS has NRI enabled, but dra-driver-cpu is neither deployed nor past experimental stage — this section's numactl approach is the current practical recipe; concepts in [concepts2.md 3.4](concepts2.md#34-nriruntime-侧的修改钩子)):

```
GPU↔GPU same domain: DRA matchAttribute constraint (scheduler-guaranteed; measured in this chapter)
CPU↔GPU same domain: in-container numactl (application self-guarantee; this section)
```

**The pattern** (the full playbook from the guide, stackable into our vLLM manifest):

```bash
# 1. The GPU constraint already guarantees all cards in one domain → read the NUMA
#    domain from any CDI-injected card
FIRST_RENDER=$(ls /dev/dri/renderD* | sort -V | head -1 | xargs basename)
NUMA_NODE=$(cat /sys/class/drm/${FIRST_RENDER}/device/numa_node)

# 2. Bind CPUs only, never memory: under Linux first-touch, pages land where
#    the writing thread runs
exec numactl --cpunodebind=${NUMA_NODE} vllm serve ...
```

**Two key principles**:

1. **No `--membind`**: when local memory is exhausted the kernel gracefully falls back to the remote node; `--membind` turns that fallback into a hard OOM kill — strictly worse. The right way is first-touch: `--cpunodebind` puts threads in the right domain, and memory follows naturally
2. **K8s memory limit backstops locality**: set the limit within one NUMA domain's memory budget (e.g. ~512GB/domain on a 1TB machine → 400Gi for a TP=4 Pod), so cgroup OOM fires before the kernel falls back across domains — locality is protected by the cgroup

**Three-layer verification** (per the guide):

```bash
# Allocation layer: did the claim succeed?
kubectl describe resourceclaim
# CPU-affinity layer: is the process pinned to one domain? (Mems_allowed_list showing
# all domains is normal)
kubectl exec <pod> -- bash -c 'cat /proc/$(pgrep -f vllm | head -1)/status | grep Cpus_allowed_list'
# Memory layer: after warmup, use numastat to see which domain pages actually landed in
kubectl exec <pod> -- numastat -p $(pgrep -f vllm | head -1)
```

> To be measured: stack the numactl wrapper into the vLLM manifest (`--cpunodebind` + memory limit) and compare inference throughput before/after pinning — this cluster's 2-domain layout is a natural test bench.

### 3.5 Engineering notes

1. **Claim name reuse**: StatefulSet-generated claim names are deterministic (`<pod>-<name>-<hash>`); a same-name Pod rebuild reuses the old allocation — after changing a template you must `kubectl delete resourceclaim` first
2. **Template spec is immutable**: changing selectors/constraints requires deleting and recreating the template (confirm no claims reference it first)
3. **RDMA slot cleanup lag**: after force-deleting a Pod, checkpoint release takes tens of seconds; during that window `Insufficient rdma` noise can mislead
4. **host-device ↔ RDMA plugin dynamic interaction** (the chapter-2 motivation, solved by ipvlan): while a Pod holds a fabric NIC the host plugin cannot enumerate it and slots drop to 0 — a second NIC-wanting Pod is blocked by "slots 0 + NIC occupied" at once
5. **vLLM pool greed**: the default `--gpu-memory-utilization 0.9` makes the KV pool take ~93% of VRAM — that is normal, not a leak
6. `>` redirection follows symlinks; the ctypes trap with multiple library versions on one machine (amd-smi install record in [amd-smi-node-install.md](amd-smi-node-install.md))

## Appendix

[↑ Back to TOC](#table-of-contents)

- DOKS DRA docs: https://docs.digitalocean.com/products/kubernetes/details/supported-gpus/#dynamic-resource-allocation
