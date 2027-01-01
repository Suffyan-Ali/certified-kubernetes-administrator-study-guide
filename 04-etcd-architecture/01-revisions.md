# 04.01 · The key space and revision history

[04 · etcd and distributed state](../04-etcd-architecture/README.md) · [Supporting theory](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

etcd is a replicated key-value database. Kubernetes normally uses it to store API state, including workload definitions and Secrets. The bytes of a database living on a PersistentVolume normally reside in a separate storage system.

## Keys, ranges and transactions

An ordered key space allows clients to address one key or read a range of related keys. A transaction compares conditions and performs one branch atomically. For example, a client can replace a value only if nobody has updated it since it was read. Kubernetes usually performs these operations through its storage abstraction.

## Multiple versions of a value

Multi-version concurrency control keeps historical states until compaction. A modifying transaction advances the store revision. Several changes in one transaction can share a revision. A key also tracks its creation revision, last modification and version within its lifetime. These concepts should not be treated as application release numbers.

## Why history matters

An observer disconnected at an earlier revision can resume if the required history remains. Compaction limits that window. A durable current value can still exist even when old versions are gone. Event consumers must be able to rebuild their state from a current view.

## Lease expiry in the store

An etcd lease has a time to live. Keys associated with it can be removed when the lease expires. A Kubernetes Lease is an API object carrying coordination information such as renewal time and holder identity. Clients interpret that object using a protocol. Similar names do not imply that a Node Lease disappearing from the API drives every heartbeat decision.

## Remember

The store retains an ordered history of state changes within a bounded window.

## Related explanations

- [02.02 · The API server and its durable store](../02-kubernetes-architecture/02-state.md)
- [03.04 · API storage, serialization and etcd](../03-api-server-and-api-internals/04-persistence.md)
- [16.23 · The API responds but changes stall](../16-troubleshooting-theory/23-control.md)

## Primary references

- [etcd API guarantees · etcd](https://etcd.io/docs/v3.6/learning/api_guarantees/)
- [Operating etcd clusters for Kubernetes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/)
- [Leases · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/leases/)
- [etcd API · etcd](https://etcd.io/docs/v3.6/learning/api/)

---

**Previous** · [03.08 · API Priority and Fairness](../03-api-server-and-api-internals/08-apf.md)

**Next** · [04.02 · Raft, elections and quorum](../04-etcd-architecture/02-consensus.md)
