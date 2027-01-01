# 04.05 · Trust, disaster recovery and lost quorum

[04 · etcd and distributed state](../04-etcd-architecture/README.md) · [Objective links · A4](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A surviving majority normally continues after a minority failure. Permanent loss of a majority requires a different decision. Recovering an earlier snapshot creates a new logical history and may undo recent intentions.

## Protecting the trust boundary

API servers authenticate to etcd using client credentials. Members use a separate peer relationship for replication. Restrict both paths, validate certificate identity and protect private material. A direct store reader could see data otherwise protected by Kubernetes permissions. Encryption keys and any external key service must remain recoverable independently of the protected snapshot.

## Recovery semantics

A restored cluster must have a single authoritative membership, isolated from the failed history. A restore can move revisions backwards relative to controllers' cached observations. etcd documents revision bumping with marking the new revision compacted for Kubernetes recovery. Together these measures invalidate stale watch assumptions and prompt fresh reads. They do not reconstruct changes made after the saved point.

## Reconciling the outside world

An old snapshot can remember a deleted database or forget a newly issued grant. Reconnected controllers may try to recreate infrastructure. Modern volume data can disagree with older workload definitions. Recovery must account for credentials, trust roots, volume state, service endpoints and the acceptable time and data loss.

## Remember

Quorum preserves progress through some failures. A recovery design must also account for lost history and external effects.

## Related explanations

- [12.05 · Certificate lifecycle and cluster recovery](../12-cluster-administration/05-recovery.md)
- [16.24 · etcd loses progress](../16-troubleshooting-theory/24-etcd.md)
- [08.06 · Expansion, snapshots and stateful recovery](../08-kubernetes-storage/06-recovery.md)

## Primary references

- [Transport security model · etcd](https://etcd.io/docs/v3.6/op-guide/security/)
- [Disaster recovery · etcd](https://etcd.io/docs/v3.6/op-guide/recovery/)
- [Operating etcd clusters for Kubernetes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/)

---

**Previous** · [04.04 · Compaction, defragmentation and snapshots](../04-etcd-architecture/04-maintenance.md)

**Next** · [05.01 · Scheduling cycles, queues and cache](../05-kubernetes-scheduling/01-queues.md)
