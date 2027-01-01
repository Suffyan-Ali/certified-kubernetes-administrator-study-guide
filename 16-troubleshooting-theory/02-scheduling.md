# 16.02 · No feasible node for a large Pod

[16 · Troubleshooting theory](../16-troubleshooting-theory/README.md) · [Objective links · T1](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

An inference service has a new replica waiting while the fleet appears lightly used. The scheduler reports zero suitable nodes. Its decision is a per-node intersection of constraints.

## A fit calculation

Each of four nodes has two CPUs of allocatable space remaining after requests. A new Pod needs three. Eight CPUs remain in total but none of the nodes can satisfy the indivisible request. Observed utilization can be substantially lower because most existing reservations are idle.

## A hidden second filter

Adding a large node only helps if it also meets the required zone, labels, taints, volume topology and Pod count constraints. Several filter failure counts can overlap. A node that lacks both memory and a label is one failed candidate with two reasons.

## Preemption limits

Victim removal can release occupied capacity. It cannot fix an unrepresented hardware label. An autoscaler also needs a node template capable of satisfying the whole request. The durable remedy depends on whether the restriction represents a real dependency or an accidental constraint.

## Remember

Cluster totals hide fragmentation. Evaluate all hard conditions on each candidate.

## Related explanations

- [05.02 · Framework plugins, profiles and custom schedulers](../05-kubernetes-scheduling/02-framework.md)
- [05.06 · Priority, preemption and unsuccessful placement](../05-kubernetes-scheduling/06-preemption.md)
- [17.05 · A Pod finds a node](../17-kubernetes-internal-lifecycles/05-schedule.md)

## Primary references

- [Kubernetes Scheduler · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/)
- [Pod Topology Spread Constraints · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)
- [Resource Management for Pods and Containers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/configuration/manage-resources-containers/)

---

**Previous** · [16.01 · Pending after a successful submission](../16-troubleshooting-theory/01-pending.md)

**Next** · [16.03 · ErrImagePull and the first failed request](../16-troubleshooting-theory/03-pull.md)
