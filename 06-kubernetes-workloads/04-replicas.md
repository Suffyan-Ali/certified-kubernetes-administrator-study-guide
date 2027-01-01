# 06.04 · ReplicaSets, ownership and adoption

[06 · Workloads and availability](../06-kubernetes-workloads/README.md) · [Objective links · W4](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A ReplicaSet maintains a target number of matching active Pods. Its template describes new Pods. Its selector identifies potential members. A controller reference records which controller owns each child.

## Counting and adoption

The controller compares its desired replica count with active children in the observed state. It can adopt a matching orphan when ownership rules permit. It does not normally take an object controlled by another controller. A template must match the selector. Overlapping selectors make accidental adoption and competing expectations more likely.

## Closing a deficit

If three Pods are required and only two active children remain, the controller requests another Pod. Admission, placement, runtime startup and readiness occur separately. While waiting for observed creates and deletes, the controller must avoid treating stale cache data as a fresh deficit. A failed creation is retried after the cause clears.

## Why three replicas can mean zero capacity

All three children can be active yet unready because an upstream dependency failed. The target count is satisfied. A ReplicaSet does not replace each unready Pod purely for being unready. A label change can also remove a child from selection and lead to extra running processes even though the selected count is correct.

## Owner reference versus selection

An owner reference links a child to a specific parent lifetime. A selector evaluates present labels. Deleting and recreating a parent under the same name does not give the replacement the old UID. Similarly, a manual Pod with matching labels but no controlling owner can affect replica accounting. Label design is part of the workload ownership model.

## Remember

Replica count is a membership target. Availability depends on what the members can do.

## Related explanations

- [01.04 · Objects, names and identity](../01-kubernetes-fundamentals/04-objects.md)
- [06.09 · Garbage collection, finalizers and termination](../06-kubernetes-workloads/09-deletion.md)
- [07.04 · Services, selectors and EndpointSlices](../07-kubernetes-networking/04-services.md)

## Primary references

- [ReplicaSet · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [Owners and Dependents · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/working-with-objects/owners-dependents/)

---

**Previous** · [06.03 · Startup, readiness and liveness probes](../06-kubernetes-workloads/03-probes.md)

**Next** · [06.05 · Deployments and rollout arithmetic](../06-kubernetes-workloads/05-deployments.md)
