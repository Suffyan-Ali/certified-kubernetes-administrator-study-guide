# 12.03 · Node registration, health and maintenance

[12 · Cluster administration and resilience](../12-cluster-administration/README.md) · [Objective links · A3 A4](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A Node object describes a machine known to Kubernetes. The kubelet reports addresses, system information, capacity, allocatable resources and conditions. The scheduler uses the resulting view when considering new placements.

## Health over time

A kubelet sends status updates and renews a lightweight Lease in kube-node-lease. A known problem can produce Ready false. Silence can eventually produce Ready Unknown. The control plane can add not-ready or unreachable taints. Common Pods receive finite NoExecute tolerations for these conditions, often 300 seconds by default. Explicit tolerations and special controllers can change this.

## Cordon, drain and return

Cordoning marks the node unschedulable for ordinary new placements. Existing processes remain. A drain attempts to evacuate eligible work, usually through the eviction API. Budgets can delay it. DaemonSet Pods, mirror Pods, unmanaged work and disposable local data need special consideration. Uncordoning permits future scheduling. Existing Pods elsewhere are not automatically moved back.

## Risk during maintenance

A healthy replacement may require a volume detach, a free zone slot or a local cache warm-up. A node can appear Ready before every workload dependency is functional. A safe maintenance design evaluates healthy replicas and alternate placement before disruption, then checks actual application recovery as well as node condition.

## Protected local data

A Pod backed by emptyDir can lose its local state during evacuation. A Pod with a local PV can retain its data on disk yet have nowhere else to use it. A controller-backed workload on shared storage may still wait for a previous attachment. “Replaceable Pod” describes orchestration ownership and does not prove that its application can relocate safely.

## Remember

Schedulability, node health and successful evacuation are three independent properties.

## Related explanations

- [05.05 · Taints, tolerations and static Pods](../05-kubernetes-scheduling/05-taints.md)
- [17.15 · Node failure and replacement work](../17-kubernetes-internal-lifecycles/15-failure.md)
- [06.10 · Voluntary disruption and availability budgets](../06-kubernetes-workloads/10-budgets.md)

## Primary references

- [Nodes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/nodes/)
- [Safely Drain a Node · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/)
- [Leases · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/leases/)

---

**Previous** · [12.02 · kubeadm and the bootstrap dependency chain](../12-cluster-administration/02-bootstrap.md)

**Next** · [12.04 · Highly available endpoints and etcd topologies](../12-cluster-administration/04-ha.md)
