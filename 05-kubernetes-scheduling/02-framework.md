# 05.02 · Framework plugins, profiles and custom schedulers

[05 · Scheduling and placement](../05-kubernetes-scheduling/README.md) · [Objective links · W5](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

The scheduling framework gives plugins named points at which they can influence placement. A plugin is code running inside the scheduler process. A profile selects and configures a set of those plugins.

## From queue to candidates

PreEnqueue can delay entry. QueueSort orders active work. PreFilter prepares shared calculations. Filter tests each node for hard conditions such as a usable volume or enough requested memory. If no node remains, PostFilter can consider recovery such as preemption. A high score cannot undo a failed filter.

## Ranking and commitment

PreScore prepares ranking information. Score assigns per-node values. A plugin can normalize its scores before weights are combined. Reserve records temporary state. Permit may approve, deny or wait. PreBind completes work such as volume binding. Bind records the node choice. PostBind handles follow-up. On a failed attempt after reservation, Unreserve must safely release tentative work.

## Profiles and independent schedulers

A Pod's `schedulerName` routes it to a matching profile or a separately deployed scheduler. Profiles in one process share a pending queue and need compatible queue sorting. A custom scheduler must watch its assigned work, obtain binding permission and react to stale observations. A misspelled scheduler name can leave work untouched even on empty nodes.

## What a plugin can contribute

NodeResourcesFit can remove candidates with insufficient capacity. NodeAffinity can participate in both hard checks and preferences. PodTopologySpread can use existing placement counts. VolumeBinding can affect feasibility and binding preparation. Different profiles can choose different scoring behavior on an otherwise identical cluster. A preference is an input to a weighted decision, so another factor can outweigh it.

## Mechanism diagram

```mermaid
flowchart TD
 A["Eligible queue"] --> B["PreFilter and Filter"]
 B --> C{"Any feasible node?"}
 C -->|No| D["PostFilter or backoff"]
 D -->|"Relevant change"| A
 C -->|Yes| E["Normalize and weight scores"]
 E --> F["Assume and reserve"]
 F --> G{"Permit and PreBind pass?"}
 G -->|No| H["Release reservation"]
 G -->|Yes| I["Request binding"]
 I -->|Rejected| H
 I -->|Accepted| J["PostBind"]
 H --> A
```

## Remember

Hard constraints remove candidates. Scoring compares survivors. Reserve and Bind have different durability.

## Related explanations

- [05.06 · Priority, preemption and unsuccessful placement](../05-kubernetes-scheduling/06-preemption.md)
- [16.02 · No feasible node for a large Pod](../16-troubleshooting-theory/02-scheduling.md)
- [17.05 · A Pod finds a node](../17-kubernetes-internal-lifecycles/05-schedule.md)

## Primary references

- [Scheduling Framework · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework/)
- [Scheduler Configuration · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/scheduling/config/)
- [KEP 624 · Scheduling framework](https://github.com/kubernetes/enhancements/tree/master/keps/sig-scheduling/624-scheduling-framework)

---

**Previous** · [05.01 · Scheduling cycles, queues and cache](../05-kubernetes-scheduling/01-queues.md)

**Next** · [05.03 · Resource fit and effective requests](../05-kubernetes-scheduling/03-fit.md)
