# 16.24 · etcd loses progress

[16 · Troubleshooting theory](../16-troubleshooting-theory/README.md) · [Objective links · T2](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Several otherwise unrelated API writes time out. The store is a shared dependency, but many failures can produce a timeout. Membership, peer reachability, disk behavior and alarms distinguish them.

## Quorum versus latency

In a three-voter group, two communicating healthy members can normally commit. An isolated minority cannot. A single leader displayed in stale metrics is weak evidence of current progress. A delayed majority can preserve safety yet deliver unacceptable latency. Durable log synchronization and peer round-trip time are important context.

## Space pressure versus election failure

A space alarm can prevent ordinary writes while members remain mutually reachable. Logical data size, total backend size and retained history separate this condition from a network partition. Slow storage can also disrupt heartbeats and cause repeated elections. Treat repeated leadership change as a symptom with possible physical causes.

## Recovery boundaries

Temporary loss of connectivity can heal with the existing majority. Permanent majority loss may require an authoritative backup and a new logical history. Replacing functioning membership casually risks the remaining state. External application data and stale observer caches remain separate recovery concerns.

## Remember

Determine whether the store lacks a majority, lacks timely progress or refuses writes for another reason.

## Related explanations

- [04.02 · Raft, elections and quorum](../04-etcd-architecture/02-consensus.md)
- [12.04 · Highly available endpoints and etcd topologies](../12-cluster-administration/04-ha.md)
- [04.05 · Trust, disaster recovery and lost quorum](../04-etcd-architecture/05-recovery.md)

## Primary references

- [Maintenance · etcd](https://etcd.io/docs/v3.6/op-guide/maintenance/)
- [Disaster recovery · etcd](https://etcd.io/docs/v3.6/op-guide/recovery/)
- [etcd Raft library](https://github.com/etcd-io/raft)

---

**Previous** · [16.23 · The API responds but changes stall](../16-troubleshooting-theory/23-control.md)

**Next** · [16.25 · A cluster upgrade stalls partway](../16-troubleshooting-theory/25-upgrade.md)
