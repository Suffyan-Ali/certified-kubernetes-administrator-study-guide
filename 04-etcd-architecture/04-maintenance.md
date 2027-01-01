# 04.04 · Compaction, defragmentation and snapshots

[04 · etcd and distributed state](../04-etcd-architecture/README.md) · [Supporting theory](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Repeated changes create old revisions, log entries and unused pages. These consume space for different reasons. The correct maintenance concept depends on which form of history occupies the disk.

## Logical compaction

Compaction discards old revisions from the available key history. Readers requesting a removed revision must restart from an available state. Compacting too aggressively can force frequent full relists. Compacting too slowly can let a high-churn cluster approach its storage quota.

## Physical defragmentation

A backend may keep reusable free pages inside its file. The file can occupy substantial disk space even though live data is small. Defragmentation reorganizes a member's backend so unused space can return to the file system. A live member can be blocked during this work. Simultaneous disruption of a majority threatens availability.

## Two meanings of snapshot

Internal Raft snapshots limit the log a member needs for catch-up. An independent database backup captures a recoverable state and must survive the loss of the original machines. A high-churn cluster can need both storage maintenance and independently protected backups. None of these snapshots captures external application volumes automatically.

## Remember

Compaction limits history, defragmentation returns free pages and an independent backup supports recovery.

## Related explanations

- [03.05 · Lists, watches and consistent progress](../03-api-server-and-api-internals/05-watch.md)
- [03.06 · Informers, work queues and reconciliation](../03-api-server-and-api-internals/06-informers.md)
- [17.02 · The API request and durable response](../17-kubernetes-internal-lifecycles/02-api.md)

## Primary references

- [Maintenance · etcd](https://etcd.io/docs/v3.6/op-guide/maintenance/)
- [Disaster recovery · etcd](https://etcd.io/docs/v3.6/op-guide/recovery/)

---

**Previous** · [04.03 · Write durability, replication and read consistency](../04-etcd-architecture/03-durability.md)

**Next** · [04.05 · Trust, disaster recovery and lost quorum](../04-etcd-architecture/05-recovery.md)
