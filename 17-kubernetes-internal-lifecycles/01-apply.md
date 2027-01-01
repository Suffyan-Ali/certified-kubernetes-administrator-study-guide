# 17.01 · From kubectl apply to Running and Ready

[17 · Internal lifecycles](../17-kubernetes-internal-lifecycles/README.md) · [Objective links · W1 W4](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Consider a first submission of a Deployment with one web replica through `kubectl apply`. The client receives a result for the Deployment. Several independent API transactions and node operations still separate that response from a working application.

## 1. Client and server

Kubectl selects its context, discovers the API mapping and forms an appropriate create or patch request. Traditional apply and server-side apply differ in how intent is calculated. HTTPS connects it to the API server. Authentication, authorization, admission and object validation precede successful persistence to etcd.

## 2. New controller work

A Deployment controller learns of the stored record through an API watch. Its worker creates a ReplicaSet through the API. A ReplicaSet controller observes that child and asks for a Pod. Every child write has its own identity and admission outcome. A rejection can stop progress after the original client has already received success.

## 3. Placement and startup

The scheduler evaluates the admitted Pod, coordinates required binding work and records a node choice. The kubelet observes the assignment, coordinates storage and asks its runtime through CRI for a sandbox. The network integration establishes connectivity. Images and containers are prepared, initialization completes and the application starts.

## 4. Publication

The kubelet reports container state and probe results. Running and Ready can occur at different times. Additional readiness gates must also pass. If a Service selects the Pod, EndpointSlice publication and forwarding updates happen independently. The original apply did not wait for those connections.

## Mechanism diagram

```mermaid
sequenceDiagram
 participant U as Kubectl
 participant A as API server
 participant C as Workload controllers
 participant S as Scheduler
 participant K as Kubelet
 U->>A: Submit Deployment
 A-->>U: Return persisted object
 A-->>C: Deployment watch event
 C->>A: Create ReplicaSet
 A-->>C: ReplicaSet watch event
 C->>A: Create Pod
 A-->>S: Eligible Pod
 S->>A: Bind to node
 A-->>K: Assigned Pod
 K->>K: Coordinate local startup
 K->>A: Report Running
 K->>A: Report Ready after checks
```

## Remember

Each arrow across a controller boundary can involve another observed record, queue and API write.

## Related explanations

- [01.01 · Orchestration and the unit of work](../01-kubernetes-fundamentals/01-orchestration.md)
- [02.01 · Control plane and worker responsibilities](../02-kubernetes-architecture/01-cluster.md)
- [06.01 · Pods and container lifecycle](../06-kubernetes-workloads/01-pods.md)

## Primary references

- [Server-Side Apply · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/server-side-apply/)
- [Deployments · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Pod Lifecycle · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)

---

**Previous** · [16.25 · A cluster upgrade stalls partway](../16-troubleshooting-theory/25-upgrade.md)

**Next** · [17.02 · The API request and durable response](../17-kubernetes-internal-lifecycles/02-api.md)
