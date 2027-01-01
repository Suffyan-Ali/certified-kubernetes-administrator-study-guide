# 05.06 · Priority, preemption and unsuccessful placement

[05 · Scheduling and placement](../05-kubernetes-scheduling/README.md) · [Objective links · W5](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A PriorityClass assigns a numeric importance to a Pod. Higher priority normally moves waiting work forward. Preemption is a separate mechanism that may make a node feasible by removing lower-priority occupants.

## When preemption can help

After filtering fails, the scheduler can model candidate nodes with lower-priority Pods removed. If the incoming Pod would then fit, it can search for a smaller or less disruptive set of victims. A non-preempting class with `preemptionPolicy: Never` still benefits from queue priority. It waits for capacity to become free.

## Nomination and race conditions

A nominated node indicates an intention. Victims may still be in their grace periods. A different, more important Pod might become eligible first. The original Pod must pass placement checks again. Disruption budgets influence victim selection on a best-effort basis and cannot guarantee protection against preemption.

## When waiting is the right result

A missing zone label, an untolerated taint or hardware absent from every node cannot be fixed by freeing CPU. Default preemption does not generally remove Pods on a second node to satisfy cross-node anti-affinity. Letting everyone claim top priority removes the distinction needed during overload.

## Remember

Preemption can free occupied capacity. It cannot manufacture a missing capability.

## Related explanations

- [05.02 · Framework plugins, profiles and custom schedulers](../05-kubernetes-scheduling/02-framework.md)
- [16.02 · No feasible node for a large Pod](../16-troubleshooting-theory/02-scheduling.md)
- [17.05 · A Pod finds a node](../17-kubernetes-internal-lifecycles/05-schedule.md)

## Primary references

- [Pod Priority and Preemption · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/)
- [Disruptions · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/disruptions/)

---

**Previous** · [05.05 · Taints, tolerations and static Pods](../05-kubernetes-scheduling/05-taints.md)

**Next** · [06.01 · Pods and container lifecycle](../06-kubernetes-workloads/01-pods.md)
