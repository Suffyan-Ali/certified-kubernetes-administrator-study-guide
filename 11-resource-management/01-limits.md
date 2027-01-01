# 11.01 · CPU scheduling, memory and limits

[11 · Resources and autoscaling](../11-resource-management/README.md) · [Objective links · W5](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

The scheduler accounts for requests when placing Pods. The kubelet and runtime translate resource policies into operating system controls. CPU is divisible over time. Memory pages hold current state, so a shortage can require reclaim or process termination.

## CPU time and throttling

One CPU unit corresponds to one logical CPU's processing time in this accounting model. A request of 250m represents a quarter of one CPU. Under contention a CPU request influences scheduling weight. With bandwidth control enabled, a CPU limit imposes a time budget per period. Several busy threads can spend that budget early and wait, increasing latency even when a longer average looks modest.

## Memory requests and limits

A memory request contributes to placement. A limit constrains accounted memory through the workload's cgroup. The kernel can reclaim eligible pages. If it cannot satisfy an allocation within the applicable limit, an out-of-memory decision can kill a process. File cache and memory-backed temporary files can matter alongside a language runtime's heap. A node with spare memory can still have a container at its own ceiling.

## Reading quantities

512Mi denotes 512 binary mebibytes. A lowercase m means one thousandth of the base unit, so using it for memory can describe a tiny fraction of a byte. When only a limit is supplied, Kubernetes commonly assigns the same request unless another default applies. Capacity reasoning should use the admitted object, including defaults and injected containers.

## Request, limit and observed consumption

A process requesting 500m with a 2 CPU limit can often use more than half a CPU when the machine has spare time. If it consumes 1 CPU, its utilization relative to request is 200%, while it uses half of its declared limit. Both numbers are correct. A dashboard labeled only “CPU percentage” conceals which denominator was used.

## Remember

CPU saturation often appears as delay. Memory exhaustion can terminate a process.

## Related explanations

- [05.03 · Resource fit and effective requests](../05-kubernetes-scheduling/03-fit.md)
- [06.02 · Init, sidecar and ephemeral containers](../06-kubernetes-workloads/02-companions.md)
- [17.16 · A horizontal autoscaler closes the loop](../17-kubernetes-internal-lifecycles/16-scale.md)

## Primary references

- [Resource Management for Pods and Containers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Control Group v2 · The Linux Kernel  documentation](https://docs.kernel.org/admin-guide/cgroup-v2.html)

---

**Previous** · [10.07 · Pod Security Standards and policy enforcement](../10-kubernetes-security/07-standards.md)

**Next** · [11.02 · Quality of service and pressure eviction](../11-resource-management/02-pressure.md)
