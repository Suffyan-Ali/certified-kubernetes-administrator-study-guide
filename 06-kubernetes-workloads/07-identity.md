# 06.07 · StatefulSets and DaemonSets

[06 · Workloads and availability](../06-kubernetes-workloads/README.md) · [Objective links · W4](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A StatefulSet maintains members with stable identities. A DaemonSet maintains a local presence on eligible nodes. They answer two different questions about which instance must exist.

## Stateful identity

An ordinal produces predictable names such as ledger-0. A governing headless Service can provide stable DNS names. Volume claim templates can give each member a separate persistent claim. A replacement with the same ordinal can return to the same claim while having a different Pod UID and IP. This is useful for a database member with durable history.

## Ordering and safety

OrderedReady normally brings up members in order and waits for readiness. Parallel management changes scaling order. Rolling partitions can preserve an older subset. Claims commonly survive scale-down unless retention policy changes that. Force removal of an unreachable old writer can create a duplicate identity if its process still runs. Storage fencing and application consensus handle that danger.

## Node-local presence

A DaemonSet controller evaluates eligible nodes and creates Pods targeted to particular nodes. The scheduler normally binds them using node affinity supplied for that target. Certain tolerations are added automatically. A log collector can appear on each new eligible node without increasing an explicit replica count. A change in eligibility can remove the local copy.

## Discovery before readiness

A new database member may require a peer address before it can become ready. Normal readiness-based discovery can then create a circular dependency. A dedicated headless discovery Service can deliberately publish member addresses before readiness, while a separate client-facing Service still avoids unready replicas. The database protocol must tolerate connections to a peer that is still initializing.

## Remember

Stable member identity and one-per-eligible-node placement are different workload contracts.

## Related explanations

- [08.05 · Access modes, reclaim and local volumes](../08-kubernetes-storage/05-modes.md)
- [17.15 · Node failure and replacement work](../17-kubernetes-internal-lifecycles/15-failure.md)

## Primary references

- [StatefulSets · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [DaemonSet · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/daemonset/)
- [DNS for Services and Pods · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/dns-pod-service/)

---

**Previous** · [06.06 · Release strategies and rollback boundaries](../06-kubernetes-workloads/06-rollback.md)

**Next** · [06.08 · Jobs, CronJobs and retry semantics](../06-kubernetes-workloads/08-jobs.md)
