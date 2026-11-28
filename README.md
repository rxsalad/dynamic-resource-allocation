# DRA Experiments on DOKS with AMD MI325X

[**中文版**](README.zh.md)

Hands-on experiment records for Kubernetes **Dynamic Resource Allocation (DRA)** on a DigitalOcean DOKS cluster (K8s 1.37) with an **AMD Instinct MI325X** GPU node (8 GPUs, fabric interconnect, RoCE/RDMA), comparing DRA against the classic device-plugin baseline. Everything here is **measured on a live cluster**, not compiled from documentation.

## What was done

- **Phase 1 (baseline)**: classic AMD GPU device plugin — 8-GPU exclusive workload with RDMA verbs + all 8 fabric NICs moved into the Pod (Multus host-device) + shared object storage (rclone fuse); then a full dissection of how each resource class physically reaches the container (scheduler ledger → kubelet checkpoint → OCI devices → cgroup allowlist).
- **Phase 2 (DRA)**: disable the device plugin, enable the AMD DRA driver — observe the switchover (ResourceSlice/DeviceClass/CDI artifacts, readiness taints), build ipvlan + Whereabouts shared networking for multi-Pod NIC sharing, and measure the full card-selection spectrum: **by count → by NUMA domain → by exact card (pcieRoot)** via CEL selectors on ResourceClaim.

## Documents

| File | Content |
|---|---|
| [basic1.md](basic1.md) ([EN](basic1-en.md)) | Phase 1 experiment log: cluster creation, shared storage, device plugin, test workload, delivery-mechanism analysis (ch. 5) |
| [basic2.md](basic2.md) ([EN](basic2-en.md)) | Phase 2 experiment log: DRA switchover, ipvlan networks, ResourceClaim authoring (forms A/B/C), vLLM workload |
| [concepts1.md](concepts1.md) | Phase 1 concept set: generic K8s mechanisms (ledger, gRPC, checkpoint, injection pipeline) vs GPU/RDMA specifics |
| [concepts2.md](concepts2.md) | Phase 2 concept set: DRA object model, scheduling shift, CDI/driver-loop/NRI injection trio, layer-by-layer comparison with device plugin |
| [amd-smi-node-install.md](amd-smi-node-install.md) | Node-side amd-smi 26.2.2 installation (ROCm apt repo route) + GPU observation reference |

Experiment manifests and evidence: `test-server-dp-*.yaml` / `test-server-dra-*.yaml` (workloads), `*-network-attachments.yaml` (NADs), `rclone-*.yaml` (storage), and `server-mi325x8-0.config.json` (archived full OCI spec of the dissected Pod).

## Key findings (measured)

1. **The ledger moves from node-local to etcd**: device plugins register an integer into Node.allocatable (kubelet memory + local checkpoint only); DRA publishes a structured per-device ResourceSlice the whole cluster can read.
2. **"Which 8 cards" moves from kubelet to the scheduler**: device-plugin allocation happens post-binding via `Allocate()` with zero attribute awareness; DRA's CEL selectors filter and score by NUMA/PCIe/capacity *during* scheduling — the selection spectrum (count → domain → exact card) is inexpressible in the device-plugin model.
3. **Injection moves from gRPC payloads to CDI files**: the classic path injects explicit device numbers through kubelet; the DRA driver writes CDI specs (`/var/run/cdi/`) that containerd expands — CDI is a *file contract*, not a socket interface.
4. **The readiness gate**: DRA nodes carry `DeviceTaintRule`-backed NoSchedule taints until the driver is ready — device availability becomes a precondition of schedulability.
5. **DOKS constraint (as of 2026-11)**: GPU DRA works out of the box; NRI is enabled on current nodes (containerd 2.3), but `dra-driver-cpu`/`dranet` remain undeployed/untested — CPU↔GPU alignment still uses in-container `numactl` (to be measured), GPU↔NIC (GPUDirect RDMA) awaits a dranet experiment.

## Status

Phase 1 and 2 records are finalized. Open items are explicitly marked in the docs: numactl throughput comparison (basic2 §3.4), dranet/dra-driver-cpu deployment (concepts2 §1.5), and the readiness-taint regression check.

## License

See [LICENSE](LICENSE).
