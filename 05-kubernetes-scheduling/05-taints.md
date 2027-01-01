# 05.05 · Taints, tolerations and static Pods

[05 · Scheduling and placement](../05-kubernetes-scheduling/README.md) · [Objective links · W5](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A taint places a condition on a node. A toleration on a Pod says it can accept a matching condition. Taints can reserve capacity or express health problems. Their effects also depend on whether the Pod is already running.

## Matching rules and effects

A taint has a key, optional value and effect. Equal checks a matching value. Exists can match the key regardless of value. Unmatched NoSchedule blocks new ordinary placements. PreferNoSchedule discourages them. NoExecute can also lead to eviction of existing Pods. A matching NoExecute toleration can include `tolerationSeconds` to delay that eviction.

## Dedicated machines

An inference Pod tolerating a GPU taint is allowed through that particular filter. Without a GPU request or a required label it might run on a general-purpose node. Taint the dedicated pool to repel unrelated work and express a separate positive requirement for the intended workloads. A tolerant Pod must still fit.

## The static Pod exception

A kubelet can manage a Pod from a local manifest. It starts independently of the scheduler and may publish a mirror Pod in the API. Deleting the mirror leaves the local source intact. A manually assigned API Pod with `nodeName` also bypasses ordinary scheduling but has a different source of truth. Bypassing selection does not ensure local admission or immunity from eviction.

## Expiring tolerance

A NoExecute toleration permitting 120 seconds of continued binding gives a transient outage time to recover. If the matching taint persists beyond that allowance, eviction can be requested. Removal of the condition can cancel pending eviction. A separate NoSchedule effect still requires its own matching treatment. A node may carry several taints evaluated independently.

## Remember

A toleration permits a match. A positive constraint or resource requirement directs placement.

## Related explanations

- [12.03 · Node registration, health and maintenance](../12-cluster-administration/03-nodes.md)
- [17.15 · Node failure and replacement work](../17-kubernetes-internal-lifecycles/15-failure.md)

## Primary references

- [Taints and Tolerations · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)
- [Create static Pods · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/configure-pod-container/static-pod/)

---

**Previous** · [05.04 · Selectors, affinity and topology spread](../05-kubernetes-scheduling/04-affinity.md)

**Next** · [05.06 · Priority, preemption and unsuccessful placement](../05-kubernetes-scheduling/06-preemption.md)
