# 05.04 · Selectors, affinity and topology spread

[05 · Scheduling and placement](../05-kubernetes-scheduling/README.md) · [Objective links · W5](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A placement rule can express a hard requirement or a preference. A hard requirement removes nodes. A preference contributes to ranking. The distinction determines whether a workload remains available when infrastructure changes.

## Node labels and affinity

A `nodeSelector` requires all specified labels. Required node affinity supports alternatives between selector terms and conjunction inside a term. A selector and required affinity must both hold. A preferred rule contributes weight. The common IgnoredDuringExecution form allows a running Pod to remain after a later label change. Security-sensitive placement needs labels a node cannot assign to itself.

## Relationships between Pods

Pod affinity selects existing Pods and uses a topology label such as zone to define closeness. Anti-affinity discourages or prohibits co-location. Three replicas with hard host anti-affinity cannot all fit on two eligible hosts. A topology key missing from part of a fleet can lead to gaps or unexpected decisions. Namespace scope also changes which peers count.

## Topology spread

A spread constraint counts matching Pods per eligible domain. `maxSkew` limits imbalance for DoNotSchedule. For counts 2, 2 and 1, placing another in the first zone produces a difference of two from the minimum. With maxSkew one that choice fails. A soft ScheduleAnyway rule influences scores. The minimum domain setting can make the global minimum zero when too few domains exist.

## Spread and hard separation

With one replica in each of three zones, a fourth copy necessarily shares a zone. Hard zone-level anti-affinity can prevent it entirely. A hard spread constraint with maximum skew one can permit a distribution of two, one and one. Both policies sound like spreading, but only the latter expresses a bounded imbalance that can survive growing beyond the number of domains.

## Remember

Model the eligible domains before reasoning about distance or replica balance.

## Related explanations

- [08.03 · Storage classes, topology and provisioning](../08-kubernetes-storage/03-provisioning.md)
- [16.18 · A claim remains unbound](../16-troubleshooting-theory/18-binding.md)
- [17.10 · A dynamic volume is provisioned](../17-kubernetes-internal-lifecycles/10-provision.md)

## Primary references

- [Assigning Pods to Nodes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
- [Pod Topology Spread Constraints · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)

---

**Previous** · [05.03 · Resource fit and effective requests](../05-kubernetes-scheduling/03-fit.md)

**Next** · [05.05 · Taints, tolerations and static Pods](../05-kubernetes-scheduling/05-taints.md)
