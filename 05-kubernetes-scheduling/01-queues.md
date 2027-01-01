# 05.01 · Scheduling cycles, queues and cache

[05 · Scheduling and placement](../05-kubernetes-scheduling/README.md) · [Objective links · W5](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

The default scheduler turns an unscheduled Pod into a request to bind it to one node. It observes API objects through local caches. This chapter follows ordinary single-Pod placement. Group scheduling is a separate, version-sensitive extension.

## Eligibility and queues

A scheduling gate can keep a Pod out of consideration until a prerequisite is met. For eligible work, the active queue contains candidates ready for a cycle. The default priority sorter prefers higher priority and then earlier arrival. A temporarily failed Pod may wait in backoff or an unschedulable pool. A relevant change such as a node label update can make a retry worthwhile.

## The scheduler's view

A snapshot of node information combines capacity, assigned Pods and placement constraints. The scheduler may stop searching after finding enough feasible nodes on a large cluster. It ranks the candidates it actually considers. The result is a suitable choice under current information, without a guarantee of the globally best placement.

## Assumption and binding

The scheduling cycle selects a node and tentatively accounts for the Pod so the next cycle sees its demand. Scheduling cycles are serialized in the usual path. Binding work can overlap. A rejected binding requires cleanup of the assumption and any plugin reservations before retry. A tentative cache entry is not a durable node assignment.

## Scheduling groups in this edition

A group of workers for distributed training may need a minimum number of simultaneous placements to do useful work. In the v1.37 Pod documentation, scheduling group support is beta and disabled by default. Its availability depends on feature configuration and implementation. The ordinary independent-Pod path here should not be mistaken for a gang scheduling guarantee.

## Remember

Eligibility, a decision in memory and an accepted binding are different milestones.

## Related explanations

- [02.04 · The scheduler and the kubelet](../02-kubernetes-architecture/04-placement.md)
- [17.05 · A Pod finds a node](../17-kubernetes-internal-lifecycles/05-schedule.md)
- [16.01 · Pending after a successful submission](../16-troubleshooting-theory/01-pending.md)

## Primary references

- [Kubernetes Scheduler · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/)
- [Scheduler source at v1.37.0](https://github.com/kubernetes/kubernetes/blob/v1.37.0/pkg/scheduler/schedule_one.go)
- [Scheduling Framework · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework/)
- [Pods · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/)

---

**Previous** · [04.05 · Trust, disaster recovery and lost quorum](../04-etcd-architecture/05-recovery.md)

**Next** · [05.02 · Framework plugins, profiles and custom schedulers](../05-kubernetes-scheduling/02-framework.md)
