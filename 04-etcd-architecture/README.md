# 04 · etcd and distributed state

[Guide](../README.md) · [Syllabus](../SYLLABUS.md) · [Glossary](../GLOSSARY.md) · [Objective map](../COVERAGE-MATRIX.md)

Understand what must agree before the API can promise a write. Distinguish surviving a server failure from recovering after data loss.

**Useful background** · API storage, revisions, network delays

## Chapter index

- [04.01 · The key space and revision history](../04-etcd-architecture/01-revisions.md)
- [04.02 · Raft, elections and quorum](../04-etcd-architecture/02-consensus.md)
- [04.03 · Write durability, replication and read consistency](../04-etcd-architecture/03-durability.md)
- [04.04 · Compaction, defragmentation and snapshots](../04-etcd-architecture/04-maintenance.md)
- [04.05 · Trust, disaster recovery and lost quorum](../04-etcd-architecture/05-recovery.md)

## Illustrated explanations

- [04.02 · Raft, elections and quorum](../04-etcd-architecture/02-consensus.md)

## Revision notes

- [04.01](../04-etcd-architecture/01-revisions.md) · The store retains an ordered history of state changes within a bounded window.
- [04.02](../04-etcd-architecture/02-consensus.md) · Count reachable voting members in the same communicating majority.
- [04.03](../04-etcd-architecture/03-durability.md) · Use quorum to reason about commitment and read guarantees to reason about visibility.
- [04.04](../04-etcd-architecture/04-maintenance.md) · Compaction limits history, defragmentation returns free pages and an independent backup supports recovery.
- [04.05](../04-etcd-architecture/05-recovery.md) · Quorum preserves progress through some failures. A recovery design must also account for lost history and external effects.

## Primary references

- [etcd API guarantees · etcd](https://etcd.io/docs/v3.6/learning/api_guarantees/)
- [Operating etcd clusters for Kubernetes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/)
- [Leases · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/leases/)
- [etcd API · etcd](https://etcd.io/docs/v3.6/learning/api/)
- [etcd Raft library](https://github.com/etcd-io/raft)
- [Learning · etcd](https://etcd.io/docs/v3.6/learning/)
- [Maintenance · etcd](https://etcd.io/docs/v3.6/op-guide/maintenance/)
- [Disaster recovery · etcd](https://etcd.io/docs/v3.6/op-guide/recovery/)
- [Transport security model · etcd](https://etcd.io/docs/v3.6/op-guide/security/)

---

**Continue** · [05 · Scheduling and placement](../05-kubernetes-scheduling/README.md)
