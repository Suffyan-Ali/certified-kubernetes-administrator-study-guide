# 17.04 · A ReplicaSet restores its target

[17 · Internal lifecycles](../17-kubernetes-internal-lifecycles/README.md) · [Objective links · W4](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A ReplicaSet with a target of three loses a Pod. Its reconciliation loop must restore active membership while avoiding extra creations based on a stale local count.

## 1. Route the event

An observed Pod deletion or change in membership can enqueue the owning ReplicaSet. The worker reads the current target and nearby Pod state. Controller references identify controlled children. Matching unowned Pods can sometimes be adopted. A Pod with another controller owner is not free for adoption.

## 2. Correct the difference

With two active children and a target of three, the controller creates a Pod from the template. With too many active children, it chooses candidates for deletion. It records expectations about outstanding operations while its cache catches up. API admission can reject the requested correction.

## 3. Return to observation

The Pod and its subsequent readiness transitions arrive through watch events. A worker recalculates status and retries errors with backoff. A duplicate notification need not create a duplicate Pod because the calculation uses current membership. A failed process restart inside an existing active Pod might never create a deficit.

## Remember

The controller reacts to a difference in active membership, regardless of how many events described it.

## Related explanations

- [01.03 · Distributed systems and convergence](../01-kubernetes-fundamentals/03-distributed.md)
- [03.06 · Informers, work queues and reconciliation](../03-api-server-and-api-internals/06-informers.md)
- [04.03 · Write durability, replication and read consistency](../04-etcd-architecture/03-durability.md)

## Primary references

- [ReplicaSet · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [Controllers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/controller/)

---

**Previous** · [17.03 · A Deployment creates a new revision](../17-kubernetes-internal-lifecycles/03-deployment.md)

**Next** · [17.05 · A Pod finds a node](../17-kubernetes-internal-lifecycles/05-schedule.md)
