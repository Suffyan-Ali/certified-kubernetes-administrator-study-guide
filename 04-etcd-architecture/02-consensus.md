# 04.02 · Raft, elections and quorum

[04 · etcd and distributed state](../04-etcd-architecture/README.md) · [Objective links · A5](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Raft is the consensus protocol etcd uses to agree on an ordered log despite server failures. Agreement requires a majority of voting members. A learner can catch up with history before promotion and contributes no vote while learning.

## Leader and election terms

A follower expects periodic communication from a leader. After an election timeout it may seek votes for a new term. A voter considers the candidate's log freshness and votes at most once in a term. A successful candidate has majority support. Randomized timeouts reduce repeated split votes. Higher terms cause old leaders to step down when they learn of them.

## Quorum arithmetic

A group of N voters requires floor(N/2) plus one. Three voters need two and survive one loss. Four need three and still survive one loss. Five need three and survive two. Losing a majority prevents new commits even when some servers are reachable. A temporary partition can therefore stop writes without corrupting committed history.

## Placement across failure domains

Two of three members in one rack leave that rack able to take quorum down. Distributing one voter to each of three independent zones improves fault tolerance. Increasing inter-zone latency can increase commit time. The Raft leader orders database operations, while a scheduler leader makes placement decisions using a separate election.

## What the majority protects

Any two majorities overlap in at least one voter. In a three-member cluster, a majority of A and B overlaps a majority of B and C at B. Combined with the log freshness voting rule, this prevents a candidate missing committed history from simply winning a disjoint election. Uncommitted entries on an old isolated leader can be replaced when it reconnects.

## Mechanism diagram

```mermaid
sequenceDiagram
 participant A as API server
 participant L as Leader
 participant F as Follower A
 participant G as Follower B
 A->>L: Propose transaction
 L->>L: Record log entry
 par Reachable voter
 L->>F: Replicate entry
 F->>F: Persist log
 F-->>L: Acknowledge
 and Delayed peer
 L-->>G: Replication delayed
 end
 L->>L: Majority reached, commit and apply
 L-->>A: Return transaction result
 L-->>F: Advance commit index
 L->>G: Catch up when reachable
```

## Remember

Count reachable voting members in the same communicating majority.

## Related explanations

- [12.04 · Highly available endpoints and etcd topologies](../12-cluster-administration/04-ha.md)
- [16.24 · etcd loses progress](../16-troubleshooting-theory/24-etcd.md)

## Primary references

- [etcd Raft library](https://github.com/etcd-io/raft)
- [Learning · etcd](https://etcd.io/docs/v3.6/learning/)
- [etcd API guarantees · etcd](https://etcd.io/docs/v3.6/learning/api_guarantees/)

---

**Previous** · [04.01 · The key space and revision history](../04-etcd-architecture/01-revisions.md)

**Next** · [04.03 · Write durability, replication and read consistency](../04-etcd-architecture/03-durability.md)
