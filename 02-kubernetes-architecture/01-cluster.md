# 02.01 · Control plane and worker responsibilities

[02 · Cluster architecture](../02-kubernetes-architecture/README.md) · [Supporting theory](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

The control plane records intent and coordinates work. The data plane runs the application and moves its traffic. These are logical responsibilities. A small cluster may place several of them on the same machine.

## Control plane responsibilities

The API server accepts requests and exposes stored state. The etcd store maintains the durable record. Controllers compare intent with observations. The scheduler chooses a node for eligible unscheduled Pods. Most coordination happens through API records and watches, so the components do not need to call each other in a fixed order.

## Worker responsibilities

A kubelet on each node supervises assigned Pods. A runtime manages containers. Storage and network integrations prepare volumes and connectivity. A Service implementation maintains forwarding behavior. The operating system supplies process isolation, resource accounting and packet handling.

## Control traffic and application traffic

An authenticated API request might change a Service. New forwarding rules appear later. Application requests generally go through the network to a backend without passing through the API server. A running web page can therefore remain reachable during an API outage even though a new deployment cannot start.

## Which objects participate in a request

A Deployment describes a population, a ReplicaSet maintains members and a Pod represents one scheduled instance. A Service associates a network destination with labels. A client request can traverse a load balancer and a worker even if those controller processes are temporarily offline. Controller placement in a diagram should never be confused with the application request route.

## Mechanism diagram

```mermaid
flowchart TD
 U["API clients"] -->|HTTPS| A["API servers"]
 subgraph CP["Control plane"]
 A <-->|"State transactions"| S["etcd"]
 D["Controllers"] <-->|"Watches and writes"| A
 K["Scheduler"] <-->|"Observations and bindings"| A
 end
 subgraph W["Worker"]
 L["Kubelet"] -->|CRI| R["Container runtime"]
 R --> P["Pod"]
 F["Service data plane"] -->|Traffic| P
 end
 L <-->|"Assignments and status"| A
 A -->|"Services and slices via watch"| F
```

## Remember

Separate the path that changes a decision from the path that carries the resulting traffic.

## Related explanations

- [01.01 · Orchestration and the unit of work](../01-kubernetes-fundamentals/01-orchestration.md)
- [06.01 · Pods and container lifecycle](../06-kubernetes-workloads/01-pods.md)
- [17.01 · From kubectl apply to Running and Ready](../17-kubernetes-internal-lifecycles/01-apply.md)

## Primary references

- [Kubernetes Components · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/components/)
- [Communication between Nodes and the Control Plane · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/control-plane-node-communication/)

---

**Previous** · [01.05 · Groups, versions and the API contract](../01-kubernetes-fundamentals/05-versions.md)

**Next** · [02.02 · The API server and its durable store](../02-kubernetes-architecture/02-state.md)
