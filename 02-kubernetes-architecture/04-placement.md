# 02.04 · The scheduler and the kubelet

[02 · Cluster architecture](../02-kubernetes-architecture/README.md) · [Objective links · W5](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

The scheduler answers where a Pod should run. The kubelet is responsible for the work needed to run the Pod assigned to its own node. Their shared record is the Pod object.

## Assignment

The scheduler observes an eligible Pod without a node, filters possible nodes, ranks survivors and requests a binding through the API. The resulting node name is durable. A running Pod never moves intact between nodes. Movement normally means a different Pod with a different UID.

## Local reconciliation

The kubelet watches assigned Pods and compares them with runtime state. It handles local admission, coordinates storage, requests a sandbox and containers, arranges probes and reports status. A successful scheduling decision can still be followed by a failed mount, missing image or local admission failure.

## A split diagnosis

A team sees a Pending Pod. An empty node assignment suggests admission gates, scheduling constraints or scheduler health. A recorded node shifts attention toward kubelet, volume preparation, networking and image acquisition. The phase alone cannot distinguish those paths.

## What kubelet reports back

A node agent can report container identifiers, images, restart counts, previous termination details and Pod conditions. It also reports machine capacity separately. Each report is an API update that can fail during a partition. An accurate diagnosis distinguishes when a condition last changed from when the agent last communicated successfully.

## Mechanism diagram

```mermaid
flowchart TD
 A["API server"] <-->|"Pod spec and status"| K["Kubelet"]
 K -->|"CRI"| R["Runtime"]
 K -->|"CSI calls"| V["Node storage plugin"]
 R -->|"CNI calls"| N["Network integration"]
 N -->|"Network namespace"| P["Pod sandbox"]
 V -->|"Volume target"| C["Application container"]
 R -->|"Process setup"| C
 P -->|"Shared network"| C
```

## Remember

The binding is the boundary between selecting a machine and preparing the Pod on it.

## Related explanations

- [05.01 · Scheduling cycles, queues and cache](../05-kubernetes-scheduling/01-queues.md)
- [17.05 · A Pod finds a node](../17-kubernetes-internal-lifecycles/05-schedule.md)
- [16.01 · Pending after a successful submission](../16-troubleshooting-theory/01-pending.md)

## Primary references

- [Kubernetes Scheduler · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/)
- [Nodes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/nodes/)
- [Container Runtime Interface (CRI) · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/cri/)

---

**Previous** · [02.03 · Controller managers and cloud integration](../02-kubernetes-architecture/03-controllers.md)

**Next** · [02.05 · Data paths, proxies and availability](../02-kubernetes-architecture/05-paths.md)
