# 06.09 · Garbage collection, finalizers and termination

[06 · Workloads and availability](../06-kubernetes-workloads/README.md) · [Objective links · W4](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Deleting an API object can initiate several independent processes. The API can mark an object for deletion, a node can begin stopping processes, and other controllers may still have cleanup to finish.

## Ownership and cascading deletion

Owner references include UIDs so a newly created owner with an old name cannot silently inherit every old dependent. Background propagation can remove the owner first and collect dependents later. Foreground propagation keeps the owner visible while qualifying blocking dependents are processed. Orphaning deliberately leaves dependents without the old owner.

## Finalizers

A finalizer is a named obligation in metadata. Once deletion is requested, the object can have a deletion timestamp while the responsible controller finishes external cleanup and removes its key. A finalizer contains no executable code. If an Operator has disappeared, the obligation can remain. Removing it without understanding the resource risks an orphaned external asset.

## Graceful termination

The kubelet observes the request and starts local shutdown. A configured preStop hook normally consumes part of the termination grace period. The runtime sends a stop signal, typically TERM, then forcibly stops remaining processes at the deadline. Endpoint updates occur independently. Applications need to handle requests arriving during propagation and finish work within the available time.

## Remember

API disappearance, external cleanup, traffic withdrawal and actual process death have separate evidence.

## Related explanations

- [01.04 · Objects, names and identity](../01-kubernetes-fundamentals/04-objects.md)
- [06.04 · ReplicaSets, ownership and adoption](../06-kubernetes-workloads/04-replicas.md)
- [07.04 · Services, selectors and EndpointSlices](../07-kubernetes-networking/04-services.md)

## Primary references

- [Pod Lifecycle · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Garbage Collection · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/garbage-collection/)
- [Finalizers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/working-with-objects/finalizers/)

---

**Previous** · [06.08 · Jobs, CronJobs and retry semantics](../06-kubernetes-workloads/08-jobs.md)

**Next** · [06.10 · Voluntary disruption and availability budgets](../06-kubernetes-workloads/10-budgets.md)
