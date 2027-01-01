# 05 · Scheduling and placement

[Guide](../README.md) · [Syllabus](../SYLLABUS.md) · [Glossary](../GLOSSARY.md) · [Objective map](../COVERAGE-MATRIX.md)

Explain why a Pod waits even when dashboards report free machines. Separate feasibility, preference, reservation and binding.

**Useful background** · Pod identity, nodes, labels and control loops

## Chapter index

- [05.01 · Scheduling cycles, queues and cache](../05-kubernetes-scheduling/01-queues.md)
- [05.02 · Framework plugins, profiles and custom schedulers](../05-kubernetes-scheduling/02-framework.md)
- [05.03 · Resource fit and effective requests](../05-kubernetes-scheduling/03-fit.md)
- [05.04 · Selectors, affinity and topology spread](../05-kubernetes-scheduling/04-affinity.md)
- [05.05 · Taints, tolerations and static Pods](../05-kubernetes-scheduling/05-taints.md)
- [05.06 · Priority, preemption and unsuccessful placement](../05-kubernetes-scheduling/06-preemption.md)

## Illustrated explanations

- [05.02 · Framework plugins, profiles and custom schedulers](../05-kubernetes-scheduling/02-framework.md)

## Revision notes

- [05.01](../05-kubernetes-scheduling/01-queues.md) · Eligibility, a decision in memory and an accepted binding are different milestones.
- [05.02](../05-kubernetes-scheduling/02-framework.md) · Hard constraints remove candidates. Scoring compares survivors. Reserve and Bind have different durability.
- [05.03](../05-kubernetes-scheduling/03-fit.md) · Resource fit is evaluated for a complete Pod against capacity on one candidate node.
- [05.04](../05-kubernetes-scheduling/04-affinity.md) · Model the eligible domains before reasoning about distance or replica balance.
- [05.05](../05-kubernetes-scheduling/05-taints.md) · A toleration permits a match. A positive constraint or resource requirement directs placement.
- [05.06](../05-kubernetes-scheduling/06-preemption.md) · Preemption can free occupied capacity. It cannot manufacture a missing capability.

## Primary references

- [Kubernetes Scheduler · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/)
- [Scheduler source at v1.37.0](https://github.com/kubernetes/kubernetes/blob/v1.37.0/pkg/scheduler/schedule_one.go)
- [Scheduling Framework · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework/)
- [Pods · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/)
- [Scheduler Configuration · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/scheduling/config/)
- [KEP 624 · Scheduling framework](https://github.com/kubernetes/enhancements/tree/master/keps/sig-scheduling/624-scheduling-framework)
- [Resource Management for Pods and Containers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Sidecar Containers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)
- [Assigning Pods to Nodes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
- [Pod Topology Spread Constraints · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)
- [Taints and Tolerations · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)
- [Create static Pods · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/configure-pod-container/static-pod/)
- [Pod Priority and Preemption · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/)
- [Disruptions · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/disruptions/)

---

**Continue** · [06 · Workloads and availability](../06-kubernetes-workloads/README.md)
