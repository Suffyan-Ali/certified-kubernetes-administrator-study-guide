# 17.05 · A Pod finds a node

[17 · Internal lifecycles](../17-kubernetes-internal-lifecycles/README.md) · [Objective links · W5](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

An admitted Pod has no assigned node. In the ordinary scheduler path, the decision has a tentative stage and a durable stage. The kubelet takes responsibility only after it learns of an actual assignment.

## 1. Queue and filter

An informer delivers pending work to the scheduler responsible for the Pod's scheduler name. Eligibility gates and queue order determine when it is attempted. Plugins calculate shared input, then filter nodes against resource requests, topology, storage, affinity, taints and other hard requirements.

## 2. Select and reserve

If no node survives, PostFilter may consider preemption. Otherwise scoring plugins rank survivors. The scheduler assumes the Pod on the selected node in its cache. Reserve plugins track temporary commitments. Permit can hold the attempt while a condition is resolved.

## 3. Bind and release

PreBind can wait for volume-related state. A binding plugin sends the choice to the API. The recorded node name becomes visible to kubelet and other observers. On failure the scheduler must forget assumptions and unwind reservations before retry. The successful cycle still says nothing about image availability on that node.

## Remember

Allocation in a scheduler cache reduces races. The API binding supplies the shared assignment.

## Related explanations

- [02.04 · The scheduler and the kubelet](../02-kubernetes-architecture/04-placement.md)
- [05.01 · Scheduling cycles, queues and cache](../05-kubernetes-scheduling/01-queues.md)
- [16.01 · Pending after a successful submission](../16-troubleshooting-theory/01-pending.md)

## Primary references

- [Scheduling Framework · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework/)
- [Scheduler source at v1.37.0](https://github.com/kubernetes/kubernetes/blob/v1.37.0/pkg/scheduler/schedule_one.go)

---

**Previous** · [17.04 · A ReplicaSet restores its target](../17-kubernetes-internal-lifecycles/04-replicas.md)

**Next** · [17.06 · A container becomes a running process](../17-kubernetes-internal-lifecycles/06-container.md)
