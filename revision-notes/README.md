# Revision by module

[Home](../README.md) · [Glossary](../GLOSSARY.md) · [Coverage matrix](../COVERAGE-MATRIX.md)

Follow a chapter number to recover the full reasoning behind a distinction.

## [01 · Kubernetes fundamentals](../01-kubernetes-fundamentals/README.md)

- [01.01](../01-kubernetes-fundamentals/01-orchestration.md) · **Orchestration and the unit of work** — Count independent places a workload can survive as well as the number of running copies.
- [01.02](../01-kubernetes-fundamentals/02-management.md) · **Declarative intent and imperative operations** — Ask which actor owns each field and how long that actor keeps enforcing it.
- [01.03](../01-kubernetes-fundamentals/03-distributed.md) · **Distributed systems and convergence** — A timeout leaves an unknown outcome. Reconciliation starts again from evidence.
- [01.04](../01-kubernetes-fundamentals/04-objects.md) · **Objects, names and identity** — A name can return, a UID identifies one lifetime, and a label describes membership.
- [01.05](../01-kubernetes-fundamentals/05-versions.md) · **Groups, versions and the API contract** — Check the served resource, the schema and the feature state independently.

## [02 · Cluster architecture](../02-kubernetes-architecture/README.md)

- [02.01](../02-kubernetes-architecture/01-cluster.md) · **Control plane and worker responsibilities** — Separate the path that changes a decision from the path that carries the resulting traffic.
- [02.02](../02-kubernetes-architecture/02-state.md) · **The API server and its durable store** — API availability, storage availability and application availability can diverge.
- [02.03](../02-kubernetes-architecture/03-controllers.md) · **Controller managers and cloud integration** — Find the controller responsible for the missing child record or external resource.
- [02.04](../02-kubernetes-architecture/04-placement.md) · **The scheduler and the kubelet** — The binding is the boundary between selecting a machine and preparing the Pod on it.
- [02.05](../02-kubernetes-architecture/05-paths.md) · **Data paths, proxies and availability** — Test each direction conceptually. A working heartbeat does not prove the reverse connection works.

## [03 · API server and API internals](../03-api-server-and-api-internals/README.md)

- [03.01](../03-api-server-and-api-internals/01-rest.md) · **Resource paths, REST and discovery** — Distinguish a missing API resource, an absent object and a forbidden operation.
- [03.02](../03-api-server-and-api-internals/02-gates.md) · **Identity and permission gates** — Identity belongs to a request. Permission belongs to a particular action on a particular target.
- [03.03](../03-api-server-and-api-internals/03-admission.md) · **Mutation, validation and admission** — Admission evaluates each relevant API request, including controller-created children.
- [03.04](../03-api-server-and-api-internals/04-persistence.md) · **API storage, serialization and etcd** — One object's persistence is a narrow guarantee. Dependent objects and external systems converge separately.
- [03.05](../03-api-server-and-api-internals/05-watch.md) · **Lists, watches and consistent progress** — A list version is a collection checkpoint. The newest item in that list cannot safely replace it.
- [03.06](../03-api-server-and-api-internals/06-informers.md) · **Informers, work queues and reconciliation** — An event signals that work may be needed. Current state determines the work.
- [03.07](../03-api-server-and-api-internals/07-apply.md) · **Applying objects and resolving conflicts** — A stale object and a field ownership conflict can report the same status while requiring different decisions.
- [03.08](../03-api-server-and-api-internals/08-apf.md) · **API Priority and Fairness** — API request fairness and Pod scheduling priority operate on different resources.

## [04 · etcd and distributed state](../04-etcd-architecture/README.md)

- [04.01](../04-etcd-architecture/01-revisions.md) · **The key space and revision history** — The store retains an ordered history of state changes within a bounded window.
- [04.02](../04-etcd-architecture/02-consensus.md) · **Raft, elections and quorum** — Count reachable voting members in the same communicating majority.
- [04.03](../04-etcd-architecture/03-durability.md) · **Write durability, replication and read consistency** — Use quorum to reason about commitment and read guarantees to reason about visibility.
- [04.04](../04-etcd-architecture/04-maintenance.md) · **Compaction, defragmentation and snapshots** — Compaction limits history, defragmentation returns free pages and an independent backup supports recovery.
- [04.05](../04-etcd-architecture/05-recovery.md) · **Trust, disaster recovery and lost quorum** — Quorum preserves progress through some failures. A recovery design must also account for lost history and external effects.

## [05 · Scheduling and placement](../05-kubernetes-scheduling/README.md)

- [05.01](../05-kubernetes-scheduling/01-queues.md) · **Scheduling cycles, queues and cache** — Eligibility, a decision in memory and an accepted binding are different milestones.
- [05.02](../05-kubernetes-scheduling/02-framework.md) · **Framework plugins, profiles and custom schedulers** — Hard constraints remove candidates. Scoring compares survivors. Reserve and Bind have different durability.
- [05.03](../05-kubernetes-scheduling/03-fit.md) · **Resource fit and effective requests** — Resource fit is evaluated for a complete Pod against capacity on one candidate node.
- [05.04](../05-kubernetes-scheduling/04-affinity.md) · **Selectors, affinity and topology spread** — Model the eligible domains before reasoning about distance or replica balance.
- [05.05](../05-kubernetes-scheduling/05-taints.md) · **Taints, tolerations and static Pods** — A toleration permits a match. A positive constraint or resource requirement directs placement.
- [05.06](../05-kubernetes-scheduling/06-preemption.md) · **Priority, preemption and unsuccessful placement** — Preemption can free occupied capacity. It cannot manufacture a missing capability.

## [06 · Workloads and availability](../06-kubernetes-workloads/README.md)

- [06.01](../06-kubernetes-workloads/01-pods.md) · **Pods and container lifecycle** — Distinguish the Pod's lifetime, a container instance and readiness to serve.
- [06.02](../06-kubernetes-workloads/02-companions.md) · **Init, sidecar and ephemeral containers** — Choose the container type by its dependency, running lifetime and effect on completion.
- [06.03](../06-kubernetes-workloads/03-probes.md) · **Startup, readiness and liveness probes** — Startup controls when checks matter, readiness influences traffic, and liveness can trigger process replacement.
- [06.04](../06-kubernetes-workloads/04-replicas.md) · **ReplicaSets, ownership and adoption** — Replica count is a membership target. Availability depends on what the members can do.
- [06.05](../06-kubernetes-workloads/05-deployments.md) · **Deployments and rollout arithmetic** — Rollout progress follows available replacements and the configured budget.
- [06.06](../06-kubernetes-workloads/06-rollback.md) · **Release strategies and rollback boundaries** — Compare version overlap, request distribution and reversibility of data changes separately.
- [06.07](../06-kubernetes-workloads/07-identity.md) · **StatefulSets and DaemonSets** — Stable member identity and one-per-eligible-node placement are different workload contracts.
- [06.08](../06-kubernetes-workloads/08-jobs.md) · **Jobs, CronJobs and retry semantics** — Successful execution may require more than one attempt. External effects need their own identity.
- [06.09](../06-kubernetes-workloads/09-deletion.md) · **Garbage collection, finalizers and termination** — API disappearance, external cleanup, traffic withdrawal and actual process death have separate evidence.
- [06.10](../06-kubernetes-workloads/10-budgets.md) · **Voluntary disruption and availability budgets** — An eviction budget controls a specific request path. It cannot supply missing capacity or prevent involuntary loss.

## [07 · Networking and traffic](../07-kubernetes-networking/README.md)

- [07.01](../07-kubernetes-networking/01-linux.md) · **Network namespaces, veth and routes** — Namespace boundaries determine which interfaces, sockets and routes a process sees.
- [07.02](../07-kubernetes-networking/02-cni.md) · **Pod connectivity, CNI and IP allocation** — CNI connects a sandbox. Service backend selection and DNS resolution are additional mechanisms.
- [07.03](../07-kubernetes-networking/03-routing.md) · **Overlays, underlays, Calico and Cilium** — An overlay adds a transport envelope. Native routing asks the network to carry the relevant prefixes.
- [07.04](../07-kubernetes-networking/04-services.md) · **Services, selectors and EndpointSlices** — Read the client port, the resolved endpoint port and actual listener as three separate facts.
- [07.05](../07-kubernetes-networking/05-exposure.md) · **ClusterIP, NodePort and LoadBalancer** — Choose the entry point, then identify the implementation that forwards from it to a backend.
- [07.06](../07-kubernetes-networking/06-proxy.md) · **Packet translation, kube-proxy and eBPF** — Backend decisions usually apply to a flow or socket. Equal replica counts do not guarantee equal request rates.
- [07.07](../07-kubernetes-networking/07-dns.md) · **CoreDNS, headless discovery and ExternalName** — Name resolution proves that a record was returned. Backend readiness must be established separately.
- [07.08](../07-kubernetes-networking/08-policies.md) · **NetworkPolicy and bidirectional permission** — For each new connection, compute the union on each isolated side and require both sides to permit it.
- [07.09](../07-kubernetes-networking/09-ingress.md) · **Ingress resources and controllers** — An Ingress resource expresses HTTP intent. A matching controller and a reachable proxy implement it.
- [07.10](../07-kubernetes-networking/10-gateway.md) · **Gateway API listeners, routes and cross-namespace trust** — Read attachment, reference resolution, programming and backend health in that order.

## [08 · Storage and data lifetime](../08-kubernetes-storage/README.md)

- [08.01](../08-kubernetes-storage/01-lifetimes.md) · **Ephemeral data and volume lifetimes** — Select the lifetime first. Sharing, performance and storage medium come next.
- [08.02](../08-kubernetes-storage/02-binding.md) · **Claims, persistent volumes and binding** — Binding assigns an asset to a claim. A usable file path requires additional node work.
- [08.03](../08-kubernetes-storage/03-provisioning.md) · **Storage classes, topology and provisioning** — Delayed binding lets the scheduler and provisioner agree on a feasible location before committing storage.
- [08.04](../08-kubernetes-storage/04-csi.md) · **CSI architecture, attachment and publication** — Provision creates storage, attach connects it to a node, and publish exposes it to a workload.
- [08.05](../08-kubernetes-storage/05-modes.md) · **Access modes, reclaim and local volumes** — One bound claim, one writer node and one writer Pod describe three different constraints.
- [08.06](../08-kubernetes-storage/06-recovery.md) · **Expansion, snapshots and stateful recovery** — Recovery is credible when both storage contents and application invariants can be restored together.

## [09 · Configuration, Helm and Kustomize](../09-configuration-management/README.md)

- [09.01](../09-configuration-management/01-configmaps.md) · **ConfigMaps and configuration delivery** — Distinguish a stored change, a delivered value and a process that has actually adopted it.
- [09.02](../09-configuration-management/02-secrets.md) · **Secrets, projection and encryption at rest** — Protect creation, API access, storage, delivery, logging and rotation as separate exposure points.
- [09.03](../09-configuration-management/03-kustomize.md) · **Kustomize bases, overlays and generated configuration** — Review the rendered identities, references and selectors. The API sees the resulting objects.
- [09.04](../09-configuration-management/04-helm.md) · **Helm charts, releases and cluster components** — Chart rendering, release management and the installed controller's ongoing reconciliation are distinct layers.

## [10 · Security and access control](../10-kubernetes-security/README.md)

- [10.01](../10-kubernetes-security/01-trust.md) · **Trust boundaries, TLS and kubeconfig** — A context selects a destination and credentials. The server independently establishes identity and rights.
- [10.02](../10-kubernetes-security/02-identity.md) · **Certificates, CSRs and authenticators** — Identify the peer, the signer, the certificate purpose and the authorization the identity receives.
- [10.03](../10-kubernetes-security/03-accounts.md) · **ServiceAccounts and bound tokens** — A token proves a bounded identity. The account's effective permissions come from authorization policy.
- [10.04](../10-kubernetes-security/04-rbac.md) · **Roles, bindings and effective RBAC scope** — Evaluate the exact subject, verb, API group, resource, subresource and binding scope together.
- [10.05](../10-kubernetes-security/05-nodes.md) · **Node authorization and NodeRestriction** — The Node authorizer controls allowed requests. NodeRestriction constrains the content of permitted changes.
- [10.06](../10-kubernetes-security/06-isolation.md) · **Security contexts, capabilities and privilege** — Consider the identity, permitted operations, host exposure and writable paths independently.
- [10.07](../10-kubernetes-security/07-standards.md) · **Pod Security Standards and policy enforcement** — Identify the profile, mode, version and exact object evaluated before interpreting a denial.

## [11 · Resources and autoscaling](../11-resource-management/README.md)

- [11.01](../11-resource-management/01-limits.md) · **CPU scheduling, memory and limits** — CPU saturation often appears as delay. Memory exhaustion can terminate a process.
- [11.02](../11-resource-management/02-pressure.md) · **Quality of service and pressure eviction** — QoS is one signal. Identify the scarce resource and the actor choosing the victim.
- [11.03](../11-resource-management/03-admission.md) · **LimitRange and ResourceQuota admission** — Quota tests whether a declaration can exist. Scheduling tests whether an accepted Pod fits.
- [11.04](../11-resource-management/04-hpa.md) · **Horizontal scaling and the metrics pipeline** — The HPA changes demand for replicas. The rest of the cluster determines when they serve.
- [11.05](../11-resource-management/05-capacity.md) · **Vertical adjustment and node capacity** — Match the feedback loop to the bottleneck and account for the delay before its action takes effect.

## [12 · Cluster administration and resilience](../12-cluster-administration/README.md)

- [12.01](../12-cluster-administration/01-foundation.md) · **Infrastructure readiness and cluster boundaries** — Many apparent Kubernetes failures originate in a prerequisite shared by several components.
- [12.02](../12-cluster-administration/02-bootstrap.md) · **kubeadm and the bootstrap dependency chain** — Local static manifests let core components start before the API can manage ordinary workloads.
- [12.03](../12-cluster-administration/03-nodes.md) · **Node registration, health and maintenance** — Schedulability, node health and successful evacuation are three independent properties.
- [12.04](../12-cluster-administration/04-ha.md) · **Highly available endpoints and etcd topologies** — Availability is the intersection of endpoint reachability, serving replicas and durable quorum.
- [12.05](../12-cluster-administration/05-recovery.md) · **Certificate lifecycle and cluster recovery** — Protect the trust chain and real application data along with the record of intended state.
- [12.06](../12-cluster-administration/06-upgrades.md) · **Upgrades, compatibility and version skew** — Plan around the intersection of supported versions and the behavior of all integrations.

## [13 · Extending Kubernetes](../13-kubernetes-extensibility/README.md)

- [13.01](../13-kubernetes-extensibility/01-crds.md) · **Custom resources, schemas and API evolution** — The CRD supplies a schema and endpoint. A separate actor gives an instance operational meaning.
- [13.02](../13-kubernetes-extensibility/02-operators.md) · **Controller design and the Operator pattern** — An Operator should safely reconcile the same observation twice and explain incomplete work through status.
- [13.03](../13-kubernetes-extensibility/03-aggregation.md) · **API aggregation and admission webhooks** — An APIService serves a path. A webhook participates in decisions on defined requests.
- [13.04](../13-kubernetes-extensibility/04-interfaces.md) · **Extension contracts across the cluster** — Identify who calls the extension, what success means and which workloads depend on that particular instance.

## [14 · Linux and the container runtime](../14-linux-and-container-internals/README.md)

- [14.01](../14-linux-and-container-internals/01-kernel.md) · **Kernel boundaries, processes and system calls** — Container behavior still follows process identity, system call, signal and memory rules.
- [14.02](../14-linux-and-container-internals/02-isolation.md) · **Namespaces, cgroups and container isolation** — Visibility, accounting and authority are different dimensions of container isolation.
- [14.03](../14-linux-and-container-internals/03-images.md) · **Images, layers and OverlayFS** — An image identifies starting files. A writable layer and a mounted volume have independent lifetimes.
- [14.04](../14-linux-and-container-internals/04-oci.md) · **OCI, runc and process creation** — The OCI runtime consumes a prepared execution description. Higher layers own images and Kubernetes intent.
- [14.05](../14-linux-and-container-internals/05-runtime.md) · **Kubelet, CRI and containerd** — The kubelet speaks CRI. Containerd coordinates resources. An OCI runtime creates the Linux process.

## [15 · Observability and evidence](../15-kubernetes-observability/README.md)

- [15.01](../15-kubernetes-observability/01-metrics.md) · **Metrics Server, resource signals and health** — Every metric needs an object, a unit, a window and a question it can answer.
- [15.02](../15-kubernetes-observability/02-events.md) · **Events, status and audit trails** — Use status for reported state, events for reported transitions and audit records for API activity.
- [15.03](../15-kubernetes-observability/03-logs.md) · **Container streams, node logs and retention** — Attribute each line to a stream, container instance, Pod UID, node and time range.
- [15.04](../15-kubernetes-observability/04-monitoring.md) · **Prometheus, Grafana and monitoring design** — Look for user impact, then correlate it with saturation and change history.
- [15.05](../15-kubernetes-observability/05-traces.md) · **Distributed traces and cross-layer correlation** — Traces explain the timing of sampled operations. Metrics help determine how widespread the impact is.

## [16 · Troubleshooting theory](../16-troubleshooting-theory/README.md)

- [16.01](../16-troubleshooting-theory/01-pending.md) · **Pending after a successful submission** — Locate the resource and last accepted transition before interpreting the displayed phase.
- [16.02](../16-troubleshooting-theory/02-scheduling.md) · **No feasible node for a large Pod** — Cluster totals hide fragmentation. Evaluate all hard conditions on each candidate.
- [16.03](../16-troubleshooting-theory/03-pull.md) · **ErrImagePull and the first failed request** — ErrImagePull describes the failed retrieval attempt. The runtime's underlying reason carries the diagnosis.
- [16.04](../16-troubleshooting-theory/04-backoff.md) · **ImagePullBackOff and delayed recovery** — Use the timestamp and reason of the most recent actual attempt to interpret a backoff state.
- [16.05](../16-troubleshooting-theory/05-creating.md) · **ContainerCreating without a process** — During creation, identify the earliest missing prerequisite before expecting application logs.
- [16.06](../16-troubleshooting-theory/06-crash.md) · **CrashLoopBackOff and repeated exits** — Backoff explains the waiting interval. The previous exit explains why a restart was needed.
- [16.07](../16-troubleshooting-theory/07-oom.md) · **OOMKilled despite spare node memory** — Compare the killed process's accounting boundary with the sampling interval and the node's condition.
- [16.08](../16-troubleshooting-theory/08-terminating.md) · **A Pod stays Terminating** — Treat deletion intent, workload termination and confirmed cleanup as separate facts.
- [16.09](../16-troubleshooting-theory/09-notready.md) · **A node reports NotReady** — Ready false and missing heartbeats describe different kinds of evidence.
- [16.10](../16-troubleshooting-theory/10-pressure.md) · **Pressure eviction and local disk exhaustion** — Identify which signal crossed which threshold on which file system or resource boundary.
- [16.11](../16-troubleshooting-theory/11-kubelet.md) · **A kubelet stops reporting** — An unchanging Lease identifies lost reporting. It cannot by itself prove that local processes stopped.
- [16.12](../16-troubleshooting-theory/12-runtime.md) · **The runtime cannot create a sandbox** — Separate failure to reach CRI from a failure returned by a reachable runtime.
- [16.13](../16-troubleshooting-theory/13-dns.md) · **DNS fails for one workload** — Separate how the client formed a name, whether it received a DNS reply and what happened after that reply.
- [16.14](../16-troubleshooting-theory/14-service.md) · **Service connections fail intermittently** — Correlate failures with a destination, a source node and a period of change.
- [16.15](../16-troubleshooting-theory/15-ingress.md) · **Ingress returns an unexpected response** — Identify who generated the HTTP response before changing route or backend assumptions.
- [16.16](../16-troubleshooting-theory/16-policy.md) · **A policy change isolates clients** — An allowed request must satisfy every isolated side of the actual network flow.
- [16.17](../16-troubleshooting-theory/17-gateway.md) · **A Gateway route is accepted but fails** — Read conditions against their parent and generation, then follow the individual backend reference.
- [16.18](../16-troubleshooting-theory/18-binding.md) · **A claim remains unbound** — Interpret Pending relative to the class binding mode and the consumer's feasible topology.
- [16.19](../16-troubleshooting-theory/19-mount.md) · **A bound volume cannot mount** — Bound, attached, mounted and writable are four separate storage assertions.
- [16.20](../16-troubleshooting-theory/20-tls.md) · **Certificate expiry across different paths** — Locate the TLS peers and active trust material before attributing the error to expiry.
- [16.21](../16-troubleshooting-theory/21-authentication.md) · **A client cannot establish identity** — Establish which identity, if any, the server accepted before reasoning about grants.
- [16.22](../16-troubleshooting-theory/22-authorization.md) · **A recognized user receives a denial** — Compare the denied operation with the exact granted action, including its subresource.
- [16.23](../16-troubleshooting-theory/23-control.md) · **The API responds but changes stall** — Follow the ownership chain until the expected record or state transition is absent.
- [16.24](../16-troubleshooting-theory/24-etcd.md) · **etcd loses progress** — Determine whether the store lacks a majority, lacks timely progress or refuses writes for another reason.
- [16.25](../16-troubleshooting-theory/25-upgrade.md) · **A cluster upgrade stalls partway** — Treat an upgrade as a sequence of mixed states. Each state must remain compatible and recoverable.

## [17 · Internal lifecycles](../17-kubernetes-internal-lifecycles/README.md)

- [17.01](../17-kubernetes-internal-lifecycles/01-apply.md) · **From kubectl apply to Running and Ready** — Each arrow across a controller boundary can involve another observed record, queue and API write.
- [17.02](../17-kubernetes-internal-lifecycles/02-api.md) · **The API request and durable response** — The storage decision is the boundary for durable API state. A client response and a watch event are separate observations.
- [17.03](../17-kubernetes-internal-lifecycles/03-deployment.md) · **A Deployment creates a new revision** — A Deployment controls populations through ReplicaSets. It reports the progress it has observed so far.
- [17.04](../17-kubernetes-internal-lifecycles/04-replicas.md) · **A ReplicaSet restores its target** — The controller reacts to a difference in active membership, regardless of how many events described it.
- [17.05](../17-kubernetes-internal-lifecycles/05-schedule.md) · **A Pod finds a node** — Allocation in a scheduler cache reduces races. The API binding supplies the shared assignment.
- [17.06](../17-kubernetes-internal-lifecycles/06-container.md) · **A container becomes a running process** — Image materialization, container metadata, an executing task and a ready application are four distinct outcomes.
- [17.07](../17-kubernetes-internal-lifecycles/07-network.md) · **Network setup for a new sandbox** — A sandbox can acquire an address before all route updates, policy or readiness decisions converge.
- [17.08](../17-kubernetes-internal-lifecycles/08-service.md) · **Service discovery and endpoint publication** — The DNS answer identifies the Service. Endpoint state and local forwarding determine its current reachability.
- [17.09](../17-kubernetes-internal-lifecycles/09-dns.md) · **A DNS query reaches CoreDNS** — A DNS query and the application request use distinct destinations, policies and timeouts.
- [17.10](../17-kubernetes-internal-lifecycles/10-provision.md) · **A dynamic volume is provisioned** — The selected node helps choose the asset location. It does not indicate a mounted volume.
- [17.11](../17-kubernetes-internal-lifecycles/11-mount.md) · **A volume reaches the container** — The provider, kubelet and application each observe a different stage of the same volume.
- [17.12](../17-kubernetes-internal-lifecycles/12-rollout.md) · **A rolling update replaces old capacity** — Rolling replacement is a sequence of bounded count changes interleaved with independent readiness observations.
- [17.13](../17-kubernetes-internal-lifecycles/13-delete.md) · **A Pod is deleted gracefully** — Design shutdown for overlapping traffic withdrawal and process termination.
- [17.14](../17-kubernetes-internal-lifecycles/14-register.md) · **A machine registers as a node** — Discovery authenticates the destination. Bootstrap establishes the worker identity. Readiness concerns its ability to serve.
- [17.15](../17-kubernetes-internal-lifecycles/15-failure.md) · **Node failure and replacement work** — Recovery starts with uncertain evidence and ends with verified replacement capacity and safe handling of the old instance.
- [17.16](../17-kubernetes-internal-lifecycles/16-scale.md) · **A horizontal autoscaler closes the loop** — The recommendation uses past measurements. The next feedback arrives after placement and readiness delays.
- [17.17](../17-kubernetes-internal-lifecycles/17-auth.md) · **Identity becomes an authorization decision** — The subject's namespace identifies the caller. The target namespace determines where a namespaced grant must apply.
- [17.18](../17-kubernetes-internal-lifecycles/18-admit.md) · **An admission decision becomes a stored object** — Authorization permits an attempt. Admission examines the proposed result. Storage makes the result observable.
