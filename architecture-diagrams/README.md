# Architecture atlas

[Home](../README.md) · [All lifecycles](../17-kubernetes-internal-lifecycles/README.md)

Each link opens the chapter containing the corresponding diagram. A sequence diagram shows causal order for one common path. Watchers may lag or run concurrently. Flowchart arrows carry the meaning on their labels. These are conceptual views of a cluster.

| Diagram | Relationship to follow |
| --- | --- |
| [01.03 · Distributed systems and convergence](../01-kubernetes-fundamentals/03-distributed.md) | A timeout leaves an unknown outcome. Reconciliation starts again from evidence. |
| [02.01 · Control plane and worker responsibilities](../02-kubernetes-architecture/01-cluster.md) | Separate the path that changes a decision from the path that carries the resulting traffic. |
| [02.02 · The API server and its durable store](../02-kubernetes-architecture/02-state.md) | API availability, storage availability and application availability can diverge. |
| [02.04 · The scheduler and the kubelet](../02-kubernetes-architecture/04-placement.md) | The binding is the boundary between selecting a machine and preparing the Pod on it. |
| [03.06 · Informers, work queues and reconciliation](../03-api-server-and-api-internals/06-informers.md) | An event signals that work may be needed. Current state determines the work. |
| [04.02 · Raft, elections and quorum](../04-etcd-architecture/02-consensus.md) | Count reachable voting members in the same communicating majority. |
| [05.02 · Framework plugins, profiles and custom schedulers](../05-kubernetes-scheduling/02-framework.md) | Hard constraints remove candidates. Scoring compares survivors. Reserve and Bind have different durability. |
| [06.03 · Startup, readiness and liveness probes](../06-kubernetes-workloads/03-probes.md) | Startup controls when checks matter, readiness influences traffic, and liveness can trigger process replacement. |
| [07.02 · Pod connectivity, CNI and IP allocation](../07-kubernetes-networking/02-cni.md) | CNI connects a sandbox. Service backend selection and DNS resolution are additional mechanisms. |
| [07.10 · Gateway API listeners, routes and cross-namespace trust](../07-kubernetes-networking/10-gateway.md) | Read attachment, reference resolution, programming and backend health in that order. |
| [09.01 · ConfigMaps and configuration delivery](../09-configuration-management/01-configmaps.md) | Distinguish a stored change, a delivered value and a process that has actually adopted it. |
| [10.04 · Roles, bindings and effective RBAC scope](../10-kubernetes-security/04-rbac.md) | Evaluate the exact subject, verb, API group, resource, subresource and binding scope together. |
| [11.04 · Horizontal scaling and the metrics pipeline](../11-resource-management/04-hpa.md) | The HPA changes demand for replicas. The rest of the cluster determines when they serve. |
| [12.04 · Highly available endpoints and etcd topologies](../12-cluster-administration/04-ha.md) | Availability is the intersection of endpoint reachability, serving replicas and durable quorum. |
| [13.02 · Controller design and the Operator pattern](../13-kubernetes-extensibility/02-operators.md) | An Operator should safely reconcile the same observation twice and explain incomplete work through status. |
| [14.05 · Kubelet, CRI and containerd](../14-linux-and-container-internals/05-runtime.md) | The kubelet speaks CRI. Containerd coordinates resources. An OCI runtime creates the Linux process. |
| [15.03 · Container streams, node logs and retention](../15-kubernetes-observability/03-logs.md) | Attribute each line to a stream, container instance, Pod UID, node and time range. |
| [16.01 · Pending after a successful submission](../16-troubleshooting-theory/01-pending.md) | Locate the resource and last accepted transition before interpreting the displayed phase. |
| [17.01 · From kubectl apply to Running and Ready](../17-kubernetes-internal-lifecycles/01-apply.md) | Each arrow across a controller boundary can involve another observed record, queue and API write. |
| [17.02 · The API request and durable response](../17-kubernetes-internal-lifecycles/02-api.md) | The storage decision is the boundary for durable API state. A client response and a watch event are separate observations. |
| [17.08 · Service discovery and endpoint publication](../17-kubernetes-internal-lifecycles/08-service.md) | The DNS answer identifies the Service. Endpoint state and local forwarding determine its current reachability. |
| [17.09 · A DNS query reaches CoreDNS](../17-kubernetes-internal-lifecycles/09-dns.md) | A DNS query and the application request use distinct destinations, policies and timeouts. |
| [17.10 · A dynamic volume is provisioned](../17-kubernetes-internal-lifecycles/10-provision.md) | The selected node helps choose the asset location. It does not indicate a mounted volume. |
| [17.11 · A volume reaches the container](../17-kubernetes-internal-lifecycles/11-mount.md) | The provider, kubelet and application each observe a different stage of the same volume. |
| [17.13 · A Pod is deleted gracefully](../17-kubernetes-internal-lifecycles/13-delete.md) | Design shutdown for overlapping traffic withdrawal and process termination. |
| [17.15 · Node failure and replacement work](../17-kubernetes-internal-lifecycles/15-failure.md) | Recovery starts with uncertain evidence and ends with verified replacement capacity and safe handling of the old instance. |
| [17.17 · Identity becomes an authorization decision](../17-kubernetes-internal-lifecycles/17-auth.md) | The subject's namespace identifies the caller. The target namespace determines where a namespaced grant must apply. |
| [17.18 · An admission decision becomes a stored object](../17-kubernetes-internal-lifecycles/18-admit.md) | Authorization permits an attempt. Admission examines the proposed result. Storage makes the result observable. |
