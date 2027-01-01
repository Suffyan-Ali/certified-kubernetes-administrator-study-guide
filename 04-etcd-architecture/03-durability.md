# 04.03 · Write durability, replication and read consistency

[04 · etcd and distributed state](../04-etcd-architecture/README.md) · [Supporting theory](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A replicated log records decisions in order. Each member applies committed entries to its state machine, the code that turns a command into a new key-value state. The log and the current database have different jobs.

## From proposal to commit

An eligible member forwards a proposal toward the leader. The leader assigns an ordered log position and replicates entries. Members preserve required log and term information in a write-ahead log before acknowledging durable progress. The leader can advance commitment under Raft's majority and current-term rule. Committing an entry also commits its preceding history.

## Applying and reading

Members apply committed operations in order. A client can receive a successful write while a slow follower is still catching up. A default linearizable range read must reflect completed writes before that read starts. A lower-cost serializable read may use a member's local state and return older data. A watch is ordered within its guarantees but can lag.

## Slow disks and elections

An overloaded disk can delay durable log writes even on a quiet network. A slow majority delays writes. Long stalls can interfere with leader communication. The resulting API timeouts affect many unrelated controllers. A missing response does not prove a proposal failed to commit.

## A read during a leadership change

A former leader can still have an internally consistent copy of old data. A linearizable read must establish that its answer is current under the consensus rules and wait for the relevant committed progress to be applied. When that cannot be established, the request may wait or fail. Returning a quick local answer trades away that freshness guarantee.

## Remember

Use quorum to reason about commitment and read guarantees to reason about visibility.

## Related explanations

- [01.03 · Distributed systems and convergence](../01-kubernetes-fundamentals/03-distributed.md)
- [03.06 · Informers, work queues and reconciliation](../03-api-server-and-api-internals/06-informers.md)
- [17.04 · A ReplicaSet restores its target](../17-kubernetes-internal-lifecycles/04-replicas.md)

## Primary references

- [etcd API guarantees · etcd](https://etcd.io/docs/v3.6/learning/api_guarantees/)
- [etcd Raft library](https://github.com/etcd-io/raft)
- [Maintenance · etcd](https://etcd.io/docs/v3.6/op-guide/maintenance/)

---

**Previous** · [04.02 · Raft, elections and quorum](../04-etcd-architecture/02-consensus.md)

**Next** · [04.04 · Compaction, defragmentation and snapshots](../04-etcd-architecture/04-maintenance.md)
