# 02.02 · The API server and its durable store

[02 · Cluster architecture](../02-kubernetes-architecture/README.md) · [Supporting theory](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

The API server is the front door to cluster state. The backing store supplies durable ordering. A successful API write means the desired record was accepted and saved. A controller still needs to turn that record into operational work.

## Stateless replicas and local state

Several API servers can share a store behind one endpoint. Each has its own requests, connections and caches. A load balancer can send a new connection to a healthy replica. An existing watch on a failed replica must reconnect. The record survives because the durable state is elsewhere.

## Read and write paths

An ordinary persisted write passes access checks and validation. The storage layer encodes the object and sends a transaction to etcd. Reads with suitable consistency guarantees may use an API server watch cache. A cache can serve many observers without requiring an independent etcd connection for each one.

## A misleading health signal

A TCP connection to an API server proves the process accepts connections. Its readiness can fail when storage is unavailable or initialization is incomplete. Conversely, a healthy store cannot fix an invalid webhook certificate. Isolate the failing dependency before blaming persistence.

## Load and bottlenecks

Adding an API replica can increase concurrent request handling and spread watch connections. It also creates another process maintaining caches and observing storage. A bottleneck in slow majority writes or one shared admission service remains. Capacity planning should separate request arrival rate, bytes returned, watch fan-out and persistent write latency.

## Mechanism diagram

```mermaid
flowchart TD
 C["Clients and controllers"] --> B["Stable API endpoint"]
 B --> A["API replica A"]
 B --> D["API replica B"]
 A --> E["Local watch cache A"]
 D --> F["Local watch cache B"]
 A <-->|"Transactions and watches"| G["Shared etcd cluster"]
 D <-->|"Transactions and watches"| G
 E -->|"Watched changes"| C
 F -->|"Watched changes"| C
```

## Remember

API availability, storage availability and application availability can diverge.

## Related explanations

- [03.04 · API storage, serialization and etcd](../03-api-server-and-api-internals/04-persistence.md)
- [04.01 · The key space and revision history](../04-etcd-architecture/01-revisions.md)
- [16.23 · The API responds but changes stall](../16-troubleshooting-theory/23-control.md)

## Primary references

- [Kubernetes Components · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/components/)
- [Operating etcd clusters for Kubernetes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/)
- [Kubernetes API Concepts · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/api-concepts/)

---

**Previous** · [02.01 · Control plane and worker responsibilities](../02-kubernetes-architecture/01-cluster.md)

**Next** · [02.03 · Controller managers and cloud integration](../02-kubernetes-architecture/03-controllers.md)
