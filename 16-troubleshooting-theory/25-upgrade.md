# 16.25 · A cluster upgrade stalls partway

[16 · Troubleshooting theory](../16-troubleshooting-theory/README.md) · [Objective links · T1 T2](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

An upgrade pauses after the first control plane machine changes. Some requests succeed, while one class of updates begins failing. A mixed cluster has more than one possible compatibility boundary.

## Compatibility and request routing

A client behind a load balancer can reach API servers at adjacent versions. A removed API path may fail only on the newer replica. A webhook or conversion service may not recognize newly served schemas. A kubelet newer than one reachable API server can violate skew even when another server is compatible.

## Capacity during change

An eviction blocked by a disruption budget can stall a planned worker transition. Unavailable replacements may require storage or a zone with no spare space. If a new node registers but never becomes Ready, its runtime, cgroup setup and network plugin deserve separate consideration from API server health.

## A reliable recovery decision

Progress requires a known compatible combination, functioning request paths and viable replacement workloads. A blind binary rollback cannot undo external changes or stored schema transitions. Evidence should distinguish a blocked maintenance action from a failed component transformation before further changes are considered.

## Remember

Treat an upgrade as a sequence of mixed states. Each state must remain compatible and recoverable.

## Related explanations

- [06.10 · Voluntary disruption and availability budgets](../06-kubernetes-workloads/10-budgets.md)
- [12.03 · Node registration, health and maintenance](../12-cluster-administration/03-nodes.md)
- [12.06 · Upgrades, compatibility and version skew](../12-cluster-administration/06-upgrades.md)

## Primary references

- [Upgrading kubeadm clusters · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/)
- [Version Skew Policy · Kubernetes](https://kubernetes.io/releases/version-skew-policy/)

---

**Previous** · [16.24 · etcd loses progress](../16-troubleshooting-theory/24-etcd.md)

**Next** · [17.01 · From kubectl apply to Running and Ready](../17-kubernetes-internal-lifecycles/01-apply.md)
