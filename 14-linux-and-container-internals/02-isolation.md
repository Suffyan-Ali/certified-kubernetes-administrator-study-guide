# 14.02 · Namespaces, cgroups and container isolation

[14 · Linux and the container runtime](../14-linux-and-container-internals/README.md) · [Objective links · A2](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Namespaces change which system resources a process can see. Control groups, or cgroups, account for groups of processes and can constrain their resource use. A process may have a private view and still compete for the same physical CPU and memory.

## Views of the system

PID namespaces give processes local numbers. Mount namespaces separate mount trees. Network namespaces contain interfaces and sockets. UTS namespaces separate host names. IPC namespaces isolate certain interprocess mechanisms. A user namespace can map an apparent root identity to an unprivileged host identity. Which namespaces are shared depends on the runtime and Pod configuration.

## Cgroup v2 hierarchy

A unified hierarchy nests groups so parent constraints also affect descendants. CPU weight influences relative shares under contention. CPU bandwidth settings can impose a quota per period. `memory.current` reports usage and `memory.max` limits an allocation boundary. A leaf process can experience pressure from an ancestor even if its own limit looks generous. Process count limits can block creation of new threads.

## Security implications

A cgroup does not hide another process's files. A namespace does not reserve RAM. Linux capabilities, seccomp, filesystem permissions and mandatory access controls complement both mechanisms. A workload using the host network changes which sockets it can reach even if its CPU limit remains unchanged.

## How cgroups relate to scheduling

Once a Pod is placed, a Linux runtime can create a Pod-level group and child groups for its containers. A CPU request can influence relative sharing without pinning a process to a particular core. Explicit CPU allocation policies can change that behavior for eligible workloads. Scheduling one Pod on one node and assigning a particular logical CPU are separate decisions.

## Remember

Visibility, accounting and authority are different dimensions of container isolation.

## Related explanations

- [06.02 · Init, sidecar and ephemeral containers](../06-kubernetes-workloads/02-companions.md)
- [11.02 · Quality of service and pressure eviction](../11-resource-management/02-pressure.md)
- [15.03 · Container streams, node logs and retention](../15-kubernetes-observability/03-logs.md)

## Primary references

- [namespaces(7) - Linux manual page](https://man7.org/linux/man-pages/man7/namespaces.7.html)
- [Control Group v2 · The Linux Kernel  documentation](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [About cgroup v2 · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/cgroups/)
- [Control CPU Management Policies on the Node · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/cpu-management-policies/)

---

**Previous** · [14.01 · Kernel boundaries, processes and system calls](../14-linux-and-container-internals/01-kernel.md)

**Next** · [14.03 · Images, layers and OverlayFS](../14-linux-and-container-internals/03-images.md)
