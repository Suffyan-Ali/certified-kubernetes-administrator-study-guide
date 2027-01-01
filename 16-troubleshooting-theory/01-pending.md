# 16.01 · Pending after a successful submission

[16 · Troubleshooting theory](../16-troubleshooting-theory/README.md) · [Objective links · T1](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A request to create an order processor succeeds. Minutes later its Pod is Pending. The symptom tells us that startup is incomplete. The first useful question is whether the Pod exists and which component last made progress.

## Submission versus creation

The original request may have created a Deployment only. A ReplicaSet reporting FailedCreate with no Pod can indicate quota, policy or a missing ServiceAccount. There is no pending scheduling problem until an actual Pod has been admitted. Object identity matters when old and new revisions coexist.

## Assignment as a dividing line

An empty node assignment can mean scheduling gates, an unhandled scheduler name, unbound immediate storage or unsatisfied constraints. A populated assignment means the next dependency is usually local preparation. Image retrieval, volume publication and sandbox creation then become plausible.

## Evidence under uncertainty

A reason attached to a previous UID may describe a problem already fixed. A useful timeline ties the current generation to its children, conditions and recent events. An absence of events can reflect retention or an unavailable reporter. Prefer the strongest confirmed transition over a guessed cause.

## Mechanism diagram

```mermaid
flowchart TD
 A{"Current Pod exists?"} -->|No| B["Parent controller and admission"]
 A -->|Yes| C{"Node assigned?"}
 C -->|No| D["Gates, scheduler, fit and binding"]
 C -->|Yes| E{"Storage and sandbox ready?"}
 E -->|No| F["Volume, runtime and network evidence"]
 E -->|Yes| G{"Application started?"}
 G -->|No| H["Images, configuration and init state"]
 G -->|Yes| I["Container status and readiness"]
```

## Remember

Locate the resource and last accepted transition before interpreting the displayed phase.

## Related explanations

- [02.04 · The scheduler and the kubelet](../02-kubernetes-architecture/04-placement.md)
- [05.01 · Scheduling cycles, queues and cache](../05-kubernetes-scheduling/01-queues.md)
- [17.05 · A Pod finds a node](../17-kubernetes-internal-lifecycles/05-schedule.md)

## Primary references

- [Pod Lifecycle · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Kubernetes Scheduler · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/)
- [Persistent Volumes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Troubleshooting Clusters · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/debug/debug-cluster/)

---

**Previous** · [15.05 · Distributed traces and cross-layer correlation](../15-kubernetes-observability/05-traces.md)

**Next** · [16.02 · No feasible node for a large Pod](../16-troubleshooting-theory/02-scheduling.md)
