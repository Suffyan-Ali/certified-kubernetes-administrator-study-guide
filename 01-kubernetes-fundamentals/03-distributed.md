# 01.03 · Distributed systems and convergence

[01 · Kubernetes fundamentals](../01-kubernetes-fundamentals/README.md) · [Supporting theory](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A distributed system is a group of processes that must cooperate across communication links. Components can restart independently, messages can arrive late and a missing response can leave the outcome uncertain.

## Desired and observed state

A controller reads a target, compares it with what it currently observes and requests a small correction. It then observes again. This repeated comparison is reconciliation. A loop that works from the latest state can recover from a missed event. One that blindly repeats an old instruction may produce extra work.

## Retries and convergence

A request can succeed on the server just before its reply is lost. An idempotent operation has the same intended effect when repeated. A controller can check a stable identity before creating an external resource again. Backoff lengthens the delay between failed attempts so an outage does not produce a storm of requests.

## Consistency across components

The store can commit a change before all readers have observed it. During replacement, a replica controller can see a new Pod while a traffic proxy still uses old endpoints. Convergence requires a stable target, functioning components and enough resources. An impossible placement can remain unresolved indefinitely.

## Level-driven and edge-driven reactions

An edge-driven rule might say “on a delete event, create one replacement.” If delivery is repeated it might create two. A level-driven rule says “while the count is below three, reconcile the difference.” This remains meaningful after a restart or relist. Because the observed count can still lag, production controllers also need coordination around outstanding writes.

## Mechanism diagram

```mermaid
flowchart TD
 A["Desired state"] --> C{"Difference?"}
 B["Observed state"] --> C
 C -->|Yes| D["Request a correction"]
 C -->|No| E["Wait for change"]
 D --> F{"Outcome known?"}
 F -->|No| G["Back off and reread"]
 F -->|Yes| E
 G --> B
 E --> B
```

## Remember

A timeout leaves an unknown outcome. Reconciliation starts again from evidence.

## Related explanations

- [03.06 · Informers, work queues and reconciliation](../03-api-server-and-api-internals/06-informers.md)
- [04.03 · Write durability, replication and read consistency](../04-etcd-architecture/03-durability.md)
- [17.04 · A ReplicaSet restores its target](../17-kubernetes-internal-lifecycles/04-replicas.md)

## Primary references

- [Controllers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/controller/)
- [Leases · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/leases/)
- [etcd API guarantees · etcd](https://etcd.io/docs/v3.6/learning/api_guarantees/)

---

**Previous** · [01.02 · Declarative intent and imperative operations](../01-kubernetes-fundamentals/02-management.md)

**Next** · [01.04 · Objects, names and identity](../01-kubernetes-fundamentals/04-objects.md)
