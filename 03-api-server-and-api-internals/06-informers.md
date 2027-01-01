# 03.06 · Informers, work queues and reconciliation

[03 · API server and API internals](../03-api-server-and-api-internals/README.md) · [Supporting theory](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

An informer maintains a local view of API objects and notifies interested code when that view changes. The goal is to serve many local reads without sending every lookup across the network.

## Reflector, queue and indexed cache

In a common client-go design, a reflector obtains an initial collection and follows changes. A queue groups changes by object key. Processing those changes updates an indexed store. A lister reads this store. A shared informer lets several event handlers use one underlying view for a compatible resource and scope. Cached objects must be treated as read-only.

## Work queues and retry

An event handler can enqueue a namespace and name. A worker later reads the latest view and computes the next change. A dirty key can return after an in-flight worker finishes. Rate limiting delays repeated failures. A successful worker forgets prior retry history. The worker must handle an object that disappeared between notification and processing.

## Stale observations

Initial cache synchronization only establishes a starting view. A successful write might remain invisible locally for a short time. Recreating a name can replace the UID. A controller allocating a database must check the resource lifetime before deleting an external instance. A local resync may replay cached objects without contacting the API server.

## Shared caches and private work

Two controllers can share a Pod informer and register independent handlers. A handler that performs slow provider operations directly can accumulate notifications. Sending only a key to its own queue keeps event handling short. A worker retrieving a cached object should copy it before mutation, since another reader may still be using the same in-memory representation.

## Mechanism diagram

```mermaid
flowchart TD
 A["API server"] -->|"List and watch"| R["Reflector"]
 R --> D["Delta queue"]
 D --> C["Indexed cache"]
 C --> H["Event handlers"]
 H --> Q["Keyed work queue"]
 Q --> W["Reconcile worker"]
 C -->|"Latest observed state"| W
 W -->|"Write only if needed"| A
 W -->|"Delayed retry"| Q
```

## Remember

An event signals that work may be needed. Current state determines the work.

## Related explanations

- [01.03 · Distributed systems and convergence](../01-kubernetes-fundamentals/03-distributed.md)
- [04.03 · Write durability, replication and read consistency](../04-etcd-architecture/03-durability.md)
- [17.04 · A ReplicaSet restores its target](../17-kubernetes-internal-lifecycles/04-replicas.md)

## Primary references

- [SharedInformer contract in client-go v0.37.0](https://github.com/kubernetes/client-go/blob/v0.37.0/tools/cache/shared_informer.go)
- [Work queue code in client-go v0.37.0](https://github.com/kubernetes/client-go/tree/v0.37.0/util/workqueue)
- [Controllers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/controller/)

---

**Previous** · [03.05 · Lists, watches and consistent progress](../03-api-server-and-api-internals/05-watch.md)

**Next** · [03.07 · Applying objects and resolving conflicts](../03-api-server-and-api-internals/07-apply.md)
