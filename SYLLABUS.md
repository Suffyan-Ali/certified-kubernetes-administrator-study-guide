# Detailed syllabus and topic inventory

[Home](README.md) · [Objective map](COVERAGE-MATRIX.md) · [Reading order](STUDY-ROADMAP.md)

Each row is one independently readable chapter. Named sections are the subtopics counted in the inventory. The scope column uses local IDs for official competencies. A dash marks supporting theory. Examples, incident diagnoses and implementation details are explanatory material.

## [01 · Kubernetes fundamentals](01-kubernetes-fundamentals/README.md)

**Background** · A process is a running program. A host is the machine running it. An IP address identifies a network destination.

| Chapter | Subtopics | Scope |
| --- | --- | --- |
| [01.01 · Orchestration and the unit of work](01-kubernetes-fundamentals/01-orchestration.md) | What a cluster provides · Where recovery happens · A checkout service at peak time · What Kubernetes leaves to other systems | - |
| [01.02 · Declarative intent and imperative operations](01-kubernetes-fundamentals/02-management.md) | Commands, objects and intent · Drift and ownership · Competing replica counts · How a change reaches live state | - |
| [01.03 · Distributed systems and convergence](01-kubernetes-fundamentals/03-distributed.md) | Desired and observed state · Retries and convergence · Consistency across components · Level-driven and edge-driven reactions | - |
| [01.04 · Objects, names and identity](01-kubernetes-fundamentals/04-objects.md) | Identity and scope · Specification and observation · Labels, selectors and annotations · Scope and access | - |
| [01.05 · Groups, versions and the API contract](01-kubernetes-fundamentals/05-versions.md) | Core and named groups · Serving, conversion and storage · Stability and retirement · Backward compatibility in clients | - |

## [02 · Cluster architecture](02-kubernetes-architecture/README.md)

**Background** · Objects, labels, asynchronous control loops

| Chapter | Subtopics | Scope |
| --- | --- | --- |
| [02.01 · Control plane and worker responsibilities](02-kubernetes-architecture/01-cluster.md) | Control plane responsibilities · Worker responsibilities · Control traffic and application traffic · Which objects participate in a request | - |
| [02.02 · The API server and its durable store](02-kubernetes-architecture/02-state.md) | Stateless replicas and local state · Read and write paths · A misleading health signal · Load and bottlenecks | - |
| [02.03 · Controller managers and cloud integration](02-kubernetes-architecture/03-controllers.md) | Dividing a large change · Leader election and retries · Cloud resources · Compensation and partial failure | W4 |
| [02.04 · The scheduler and the kubelet](02-kubernetes-architecture/04-placement.md) | Assignment · Local reconciliation · A split diagnosis · What kubelet reports back | W5 |
| [02.05 · Data paths, proxies and availability](02-kubernetes-architecture/05-paths.md) | Worker to API and API to worker · Service forwarding · What survives a partition | A5 |

## [03 · API server and API internals](03-api-server-and-api-internals/README.md)

**Background** · Cluster components, desired state, HTTP requests

| Chapter | Subtopics | Scope |
| --- | --- | --- |
| [03.01 · Resource paths, REST and discovery](03-api-server-and-api-internals/01-rest.md) | Collections and individual objects · Methods and logical verbs · Discovery and schema · What a patch actually means | - |
| [03.02 · Identity and permission gates](03-api-server-and-api-internals/02-gates.md) | Establishing identity · Deciding an action · Unexpected denials | A1 |
| [03.03 · Mutation, validation and admission](03-api-server-and-api-internals/03-admission.md) | Mutation and reinvocation · Validation and persistence · An extra sidecar changes the outcome · Unknown fields and defaulting | W5 |
| [03.04 · API storage, serialization and etcd](03-api-server-and-api-internals/04-persistence.md) | From object to bytes · A transactional update · What a successful transaction covers · What encrypted records reveal | - |
| [03.05 · Lists, watches and consistent progress](03-api-server-and-api-internals/05-watch.md) | A consistent starting point · Following changes and recovering · Interpreting resource versions · Freshness versus progress | - |
| [03.06 · Informers, work queues and reconciliation](03-api-server-and-api-internals/06-informers.md) | Reflector, queue and indexed cache · Work queues and retry · Stale observations · Shared caches and private work | - |
| [03.07 · Applying objects and resolving conflicts](03-api-server-and-api-internals/07-apply.md) | Client-side apply · Server-side apply · Optimistic concurrency · Ownership of list members | - |
| [03.08 · API Priority and Fairness](03-api-server-and-api-internals/08-apf.md) | Flow classification · Seats and queues · When controllers overwhelm the API | - |

## [04 · etcd and distributed state](04-etcd-architecture/README.md)

**Background** · API storage, revisions, network delays

| Chapter | Subtopics | Scope |
| --- | --- | --- |
| [04.01 · The key space and revision history](04-etcd-architecture/01-revisions.md) | Keys, ranges and transactions · Multiple versions of a value · Why history matters · Lease expiry in the store | - |
| [04.02 · Raft, elections and quorum](04-etcd-architecture/02-consensus.md) | Leader and election terms · Quorum arithmetic · Placement across failure domains · What the majority protects | A5 |
| [04.03 · Write durability, replication and read consistency](04-etcd-architecture/03-durability.md) | From proposal to commit · Applying and reading · Slow disks and elections · A read during a leadership change | - |
| [04.04 · Compaction, defragmentation and snapshots](04-etcd-architecture/04-maintenance.md) | Logical compaction · Physical defragmentation · Two meanings of snapshot | - |
| [04.05 · Trust, disaster recovery and lost quorum](04-etcd-architecture/05-recovery.md) | Protecting the trust boundary · Recovery semantics · Reconciling the outside world | A4 |

## [05 · Scheduling and placement](05-kubernetes-scheduling/README.md)

**Background** · Pod identity, nodes, labels and control loops

| Chapter | Subtopics | Scope |
| --- | --- | --- |
| [05.01 · Scheduling cycles, queues and cache](05-kubernetes-scheduling/01-queues.md) | Eligibility and queues · The scheduler's view · Assumption and binding · Scheduling groups in this edition | W5 |
| [05.02 · Framework plugins, profiles and custom schedulers](05-kubernetes-scheduling/02-framework.md) | From queue to candidates · Ranking and commitment · Profiles and independent schedulers · What a plugin can contribute | W5 |
| [05.03 · Resource fit and effective requests](05-kubernetes-scheduling/03-fit.md) | Effective per-Pod demand · A numerical example · Fragmented accelerators · A sidecar calculation | W5 |
| [05.04 · Selectors, affinity and topology spread](05-kubernetes-scheduling/04-affinity.md) | Node labels and affinity · Relationships between Pods · Topology spread · Spread and hard separation | W5 |
| [05.05 · Taints, tolerations and static Pods](05-kubernetes-scheduling/05-taints.md) | Matching rules and effects · Dedicated machines · The static Pod exception · Expiring tolerance | W5 |
| [05.06 · Priority, preemption and unsuccessful placement](05-kubernetes-scheduling/06-preemption.md) | When preemption can help · Nomination and race conditions · When waiting is the right result | W5 |

## [06 · Workloads and availability](06-kubernetes-workloads/README.md)

**Background** · Pod placement, selectors, reconciliation

| Chapter | Subtopics | Scope |
| --- | --- | --- |
| [06.01 · Pods and container lifecycle](06-kubernetes-workloads/01-pods.md) | Phases and conditions · Process lifetime · An apparently healthy dashboard · Readiness gates and custom controllers | W4 |
| [06.02 · Init, sidecar and ephemeral containers](06-kubernetes-workloads/02-companions.md) | Ordinary init containers · Long-lived sidecars · Ephemeral containers | W4 |
| [06.03 · Startup, readiness and liveness probes](06-kubernetes-workloads/03-probes.md) | Startup and liveness · Readiness and routing · Avoiding a cascading failure · Time budgets and check semantics | W4 |
| [06.04 · ReplicaSets, ownership and adoption](06-kubernetes-workloads/04-replicas.md) | Counting and adoption · Closing a deficit · Why three replicas can mean zero capacity · Owner reference versus selection | W4 |
| [06.05 · Deployments and rollout arithmetic](06-kubernetes-workloads/05-deployments.md) | What creates a revision · Surge and unavailable budget · Progress and readiness · Understanding rollout counters | W1 |
| [06.06 · Release strategies and rollback boundaries](06-kubernetes-workloads/06-rollback.md) | RollingUpdate and Recreate · Blue-green and canary · What reverting restores | W1 |
| [06.07 · StatefulSets and DaemonSets](06-kubernetes-workloads/07-identity.md) | Stateful identity · Ordering and safety · Node-local presence · Discovery before readiness | W4 |
| [06.08 · Jobs, CronJobs and retry semantics](06-kubernetes-workloads/08-jobs.md) | Completions and parallelism · Time and overlap · A duplicate invoice · Failure and deadline policy | W4 |
| [06.09 · Garbage collection, finalizers and termination](06-kubernetes-workloads/09-deletion.md) | Ownership and cascading deletion · Finalizers · Graceful termination | W4 |
| [06.10 · Voluntary disruption and availability budgets](06-kubernetes-workloads/10-budgets.md) | How the allowance is determined · What honors the budget · A blocked maintenance window | W4 |

## [07 · Networking and traffic](07-kubernetes-networking/README.md)

**Background** · Pod lifecycle, labels, node components

| Chapter | Subtopics | Scope |
| --- | --- | --- |
| [07.01 · Network namespaces, veth and routes](07-kubernetes-networking/01-linux.md) | Crossing a namespace · Switching and routing · Two listeners on one machine · The route and the neighbor | N1 |
| [07.02 · Pod connectivity, CNI and IP allocation](07-kubernetes-networking/02-cni.md) | The CNI contract · Across two nodes · Teardown and failure | N1 A7 |
| [07.03 · Overlays, underlays, Calico and Cilium](07-kubernetes-networking/03-routing.md) | Encapsulation and packet size · Native routing and Calico · Cilium and the forwarding implementation · A directional failure | N1 |
| [07.04 · Services, selectors and EndpointSlices](07-kubernetes-networking/04-services.md) | From labels to endpoint records · Ready, serving and terminating · Ports and selectorless Services · Readiness under change | N3 |
| [07.05 · ClusterIP, NodePort and LoadBalancer](07-kubernetes-networking/05-exposure.md) | ClusterIP · NodePort · LoadBalancer · Internal and external locality | N3 |
| [07.06 · Packet translation, kube-proxy and eBPF](07-kubernetes-networking/06-proxy.md) | iptables and connection tracking · IPVS and nftables · eBPF alternatives | N3 |
| [07.07 · CoreDNS, headless discovery and ExternalName](07-kubernetes-networking/07-dns.md) | Search paths and records · Virtual address or endpoint address · Caches and forwarding · The name in the certificate | N6 |
| [07.08 · NetworkPolicy and bidirectional permission](07-kubernetes-networking/08-policies.md) | Isolation and additive rules · A two-sided decision · DNS and other boundaries · Reading the selector scope | N2 |
| [07.09 · Ingress resources and controllers](07-kubernetes-networking/09-ingress.md) | Class and routing rules · TLS and the upstream hop · Operational boundaries · The backend Service port | N5 |
| [07.10 · Gateway API listeners, routes and cross-namespace trust](07-kubernetes-networking/10-gateway.md) | Classes, gateways and listeners · The two directions of consent · A weighted migration · Attachment is directional | N4 |

## [08 · Storage and data lifetime](08-kubernetes-storage/README.md)

**Background** · Workload identity, scheduling constraints and failure domains

| Chapter | Subtopics | Scope |
| --- | --- | --- |
| [08.01 · Ephemeral data and volume lifetimes](08-kubernetes-storage/01-lifetimes.md) | Writable layers and emptyDir · Memory and local disk · Other volume sources · How a mount changes the file tree | S2 |
| [08.02 · Claims, persistent volumes and binding](08-kubernetes-storage/02-binding.md) | Matching a static asset · An exclusive relationship · What Bound proves · Protection while in use | S3 |
| [08.03 · Storage classes, topology and provisioning](08-kubernetes-storage/03-provisioning.md) | Provisioner and policy · Immediate versus delayed binding · A failure that looks like inactivity · Matching before creation | S1 |
| [08.04 · CSI architecture, attachment and publication](08-kubernetes-storage/04-csi.md) | Provisioning and attachment · Node staging and publication · Removal and retries · A driver on only half the nodes | A7 S3 |
| [08.05 · Access modes, reclaim and local volumes](08-kubernetes-storage/05-modes.md) | Readers and writers · Retain and Delete · Local persistent volumes · Block and filesystem semantics | S2 |
| [08.06 · Expansion, snapshots and stateful recovery](08-kubernetes-storage/06-recovery.md) | Expansion and visible size · Snapshot objects · Application consistency · Restoration creates another lifecycle | S1 S3 |

## [09 · Configuration, Helm and Kustomize](09-configuration-management/README.md)

**Background** · Pod templates, API writes and namespaced objects

| Chapter | Subtopics | Scope |
| --- | --- | --- |
| [09.01 · ConfigMaps and configuration delivery](09-configuration-management/01-configmaps.md) | How a process receives values · Why edits appear at different times · A safe configuration revision · Collisions and deliberate overrides | W2 |
| [09.02 · Secrets, projection and encryption at rest](09-configuration-management/02-secrets.md) | Encoding, encryption and transport · How at-rest protection works · Exposure after delivery · Registry access versus application credentials | W2 |
| [09.03 · Kustomize bases, overlays and generated configuration](09-configuration-management/03-kustomize.md) | Resources and overlays · Patch semantics · Generated configuration and rollout · Cluster add-on example | A6 |
| [09.04 · Helm charts, releases and cluster components](09-configuration-management/04-helm.md) | Inputs and rendering · Release behavior · A controller chart · The three meanings of version | A6 |

## [10 · Security and access control](10-kubernetes-security/README.md)

**Background** · API request path, ServiceAccounts as workload identities, Pod networking

| Chapter | Subtopics | Scope |
| --- | --- | --- |
| [10.01 · Trust boundaries, TLS and kubeconfig](10-kubernetes-security/01-trust.md) | Clusters, users and contexts · TLS and identity · A new control plane address · A direction people overlook | A1 |
| [10.02 · Certificates, CSRs and authenticators](10-kubernetes-security/02-identity.md) | From request to credential · Different trust paths · Other authenticators · Service accounts versus certificate users | A1 |
| [10.03 · ServiceAccounts and bound tokens](10-kubernetes-security/03-accounts.md) | Projected credentials · Rotation and expiry · Minimizing ambient access · What automatic mounting controls | A1 |
| [10.04 · Roles, bindings and effective RBAC scope](10-kubernetes-security/04-rbac.md) | Rule matching · Where permission applies · The effective union · ClusterRole aggregation and indirect rights | A1 |
| [10.05 · Node authorization and NodeRestriction](10-kubernetes-security/05-nodes.md) | Recognizing the node · Restricting writes · Consequences for design | A1 |
| [10.06 · Security contexts, capabilities and privilege](10-kubernetes-security/06-isolation.md) | Users, groups and files · Capabilities and privilege escalation · System-call and host boundaries | - |
| [10.07 · Pod Security Standards and policy enforcement](10-kubernetes-security/07-standards.md) | Privileged, Baseline and Restricted · Enforce, warn and audit · A rollout stops at child creation · How rollout policy changes propagate | W5 |

## [11 · Resources and autoscaling](11-resource-management/README.md)

**Background** · Scheduling, containers, controllers and metrics as measurements over time

| Chapter | Subtopics | Scope |
| --- | --- | --- |
| [11.01 · CPU scheduling, memory and limits](11-resource-management/01-limits.md) | CPU time and throttling · Memory requests and limits · Reading quantities · Request, limit and observed consumption | W5 |
| [11.02 · Quality of service and pressure eviction](11-resource-management/02-pressure.md) | Three classes · Node signals and thresholds · Choosing what to remove · A companion changes the effective class | W5 |
| [11.03 · LimitRange and ResourceQuota admission](11-resource-management/03-admission.md) | Applying a default · Namespace accounting · A rollout at the quota boundary | W5 |
| [11.04 · Horizontal scaling and the metrics pipeline](11-resource-management/04-hpa.md) | Where measurements come from · Replica arithmetic · Time and stability · Utilization and raw targets | W3 T3 |
| [11.05 · Vertical adjustment and node capacity](11-resource-management/05-capacity.md) | Vertical Pod Autoscaler · Cluster Autoscaler · Interacting signals | W3 |

## [12 · Cluster administration and resilience](12-cluster-administration/README.md)

**Background** · Trust, quorum, networking and controllers

| Chapter | Subtopics | Scope |
| --- | --- | --- |
| [12.01 · Infrastructure readiness and cluster boundaries](12-cluster-administration/01-foundation.md) | Host identity and kernel resources · Network planning · Availability dependencies · Network and credential boundaries | A2 |
| [12.02 · kubeadm and the bootstrap dependency chain](12-cluster-administration/02-bootstrap.md) | Breaking the dependency cycle · Establishing shared state · Trust during join · Configuration responsibilities | A3 |
| [12.03 · Node registration, health and maintenance](12-cluster-administration/03-nodes.md) | Health over time · Cordon, drain and return · Risk during maintenance · Protected local data | A3 A4 |
| [12.04 · Highly available endpoints and etcd topologies](12-cluster-administration/04-ha.md) | The front door · Stacked and external etcd · Failure arithmetic | A5 |
| [12.05 · Certificate lifecycle and cluster recovery](12-cluster-administration/05-recovery.md) | Renewal versus trust replacement · What a backup covers · A recovery timeline · What certificate expiry affects | A4 |
| [12.06 · Upgrades, compatibility and version skew](12-cluster-administration/06-upgrades.md) | Compatibility around v1.37 · Mixed API servers · Why order matters · Feature gates, APIs and upgrades | A4 |

## [13 · Extending Kubernetes](13-kubernetes-extensibility/README.md)

**Background** · Discovery, reconciliation, admission and RBAC

| Chapter | Subtopics | Scope |
| --- | --- | --- |
| [13.01 · Custom resources, schemas and API evolution](13-kubernetes-extensibility/01-crds.md) | Names and schema · Status and scaling · Serving two versions · Schema and business logic | A8 |
| [13.02 · Controller design and the Operator pattern](13-kubernetes-extensibility/02-operators.md) | Installed pieces and configuration · An idempotent reconciliation · Failure and removal · Upgrading an installed Operator | A8 |
| [13.03 · API aggregation and admission webhooks](13-kubernetes-extensibility/03-aggregation.md) | The aggregation layer · Webhook communication · Avoiding a recovery deadlock | A8 |
| [13.04 · Extension contracts across the cluster](13-kubernetes-extensibility/04-interfaces.md) | Interfaces at the node · Interfaces at the control plane · Failure boundaries | A7 |

## [14 · Linux and the container runtime](14-linux-and-container-internals/README.md)

**Background** · Pods, images, kubelet and resource requirements

| Chapter | Subtopics | Scope |
| --- | --- | --- |
| [14.01 · Kernel boundaries, processes and system calls](14-linux-and-container-internals/01-kernel.md) | System calls and descriptors · Process lifetime and PID 1 · Isolation limits | - |
| [14.02 · Namespaces, cgroups and container isolation](14-linux-and-container-internals/02-isolation.md) | Views of the system · Cgroup v2 hierarchy · Security implications · How cgroups relate to scheduling | A2 |
| [14.03 · Images, layers and OverlayFS](14-linux-and-container-internals/03-images.md) | Index, manifest and configuration · Pulling and unpacking · OverlayFS and copy-up · Tag reuse across replicas | A7 |
| [14.04 · OCI, runc and process creation](14-linux-and-container-internals/04-oci.md) | Preparing a bundle · Create, start and exit · Supervision beyond runc | A7 |
| [14.05 · Kubelet, CRI and containerd](14-linux-and-container-internals/05-runtime.md) | Two service responsibilities · Inside containerd · Failure isolation | A7 |

## [15 · Observability and evidence](15-kubernetes-observability/README.md)

**Background** · Workload status, networking, resource measurements

| Chapter | Subtopics | Scope |
| --- | --- | --- |
| [15.01 · Metrics Server, resource signals and health](15-kubernetes-observability/01-metrics.md) | From node to API · What the values mean · Health and impact · What appears in common client views | T3 |
| [15.02 · Events, status and audit trails](15-kubernetes-observability/02-events.md) | Status and conditions · Events as supporting evidence · API auditing · Audit detail and retention | T2 |
| [15.03 · Container streams, node logs and retention](15-kubernetes-observability/03-logs.md) | Capture and retrieval · Which instance produced a line · Node and control plane evidence · A practical interpretation of stream names | T4 |
| [15.04 · Prometheus, Grafana and monitoring design](15-kubernetes-observability/04-monitoring.md) | Collection and storage · Choosing measurements · Useful dashboards | T3 |
| [15.05 · Distributed traces and cross-layer correlation](15-kubernetes-observability/05-traces.md) | Context propagation · Reading elapsed time · Cluster versus application traces | - |

## [16 · Troubleshooting theory](16-troubleshooting-theory/README.md)

**Background** · Modules 01–15, especially the API path, conditions and signal sources

| Chapter | Subtopics | Scope |
| --- | --- | --- |
| [16.01 · Pending after a successful submission](16-troubleshooting-theory/01-pending.md) | Submission versus creation · Assignment as a dividing line · Evidence under uncertainty | T1 |
| [16.02 · No feasible node for a large Pod](16-troubleshooting-theory/02-scheduling.md) | A fit calculation · A hidden second filter · Preemption limits | T1 |
| [16.03 · ErrImagePull and the first failed request](16-troubleshooting-theory/03-pull.md) | The failing boundary · A misleading comparison · Recovery evidence | T2 |
| [16.04 · ImagePullBackOff and delayed recovery](16-troubleshooting-theory/04-backoff.md) | Why retries slow down · Distinguishing delay from a new fault · The boundary with crash loops | T2 |
| [16.05 · ContainerCreating without a process](16-troubleshooting-theory/05-creating.md) | Preparation dependencies · Scope narrows the cause · Missing logs | T2 |
| [16.06 · CrashLoopBackOff and repeated exits](16-troubleshooting-theory/06-crash.md) | Exit evidence · External termination · Why replacing the Pod can mislead | T4 |
| [16.07 · OOMKilled despite spare node memory](16-troubleshooting-theory/07-oom.md) | Which boundary failed · The invisible peak · What recovery means | T3 |
| [16.08 · A Pod stays Terminating](16-troubleshooting-theory/08-terminating.md) | Process shutdown · Control plane cleanup · The danger of forced removal | T2 |
| [16.09 · A node reports NotReady](16-troubleshooting-theory/09-notready.md) | False and Unknown · One node or one path · Effects on replicas | T1 |
| [16.10 · Pressure eviction and local disk exhaustion](16-troubleshooting-theory/10-pressure.md) | Local storage accounting · Reclamation and eviction · A repeating incident | T1 T3 |
| [16.11 · A kubelet stops reporting](16-troubleshooting-theory/11-kubelet.md) | Local process versus remote path · Asymmetric reachability · Why replacement can be delayed | T2 |
| [16.12 · The runtime cannot create a sandbox](16-troubleshooting-theory/12-runtime.md) | The CRI boundary · CNI inside a runtime error · Continuity of old tasks | T2 |
| [16.13 · DNS fails for one workload](16-troubleshooting-theory/13-dns.md) | Name construction · Negative answers and silence · Resolution versus connection | T5 |
| [16.14 · Service connections fail intermittently](16-troubleshooting-theory/14-service.md) | Backend consistency · Location and time · Different network paths | T5 |
| [16.15 · Ingress returns an unexpected response](16-troubleshooting-theory/15-ingress.md) | Before route selection · Route or upstream · Path-specific breakage | T5 |
| [16.16 · A policy change isolates clients](16-troubleshooting-theory/16-policy.md) | The selected populations · Direction and dependencies · Policy versus implementation | T5 |
| [16.17 · A Gateway route is accepted but fails](16-troubleshooting-theory/17-gateway.md) | Which status is current · Cross-namespace reference · A valid reference with no capacity | T5 |
| [16.18 · A claim remains unbound](16-troubleshooting-theory/18-binding.md) | Immediate and delayed decisions · Matching and supply · Why the distinction matters | T2 |
| [16.19 · A bound volume cannot mount](16-troubleshooting-theory/19-mount.md) | Attachment before mounting · Staging, publication and application access · Avoiding data corruption | T2 |
| [16.20 · Certificate expiry across different paths](16-troubleshooting-theory/20-tls.md) | The affected peer · Time, issuer and name · Renewal and reloading | T2 |
| [16.21 · A client cannot establish identity](16-troubleshooting-theory/21-authentication.md) | Tokens and audiences · Client selection · Narrow recovery | T2 |
| [16.22 · A recognized user receives a denial](16-troubleshooting-theory/22-authorization.md) | Exact request attributes · Beyond the authorization decision · A proportionate solution | T2 |
| [16.23 · The API responds but changes stall](16-troubleshooting-theory/23-control.md) | Finding the missing transition · Shared dependencies · Why existing traffic can survive | T2 |
| [16.24 · etcd loses progress](16-troubleshooting-theory/24-etcd.md) | Quorum versus latency · Space pressure versus election failure · Recovery boundaries | T2 |
| [16.25 · A cluster upgrade stalls partway](16-troubleshooting-theory/25-upgrade.md) | Compatibility and request routing · Capacity during change · A reliable recovery decision | T1 T2 |

## [17 · Internal lifecycles](17-kubernetes-internal-lifecycles/README.md)

**Background** · Control plane, worker, networking, storage and evidence paths

| Chapter | Subtopics | Scope |
| --- | --- | --- |
| [17.01 · From kubectl apply to Running and Ready](17-kubernetes-internal-lifecycles/01-apply.md) | 1. Client and server · 2. New controller work · 3. Placement and startup · 4. Publication | W1 W4 |
| [17.02 · The API request and durable response](17-kubernetes-internal-lifecycles/02-api.md) | 1. Establish the request · 2. Prepare the candidate · 3. Commit or conflict | - |
| [17.03 · A Deployment creates a new revision](17-kubernetes-internal-lifecycles/03-deployment.md) | 1. Observe and classify · 2. Establish the revision · 3. Observe progress | W1 |
| [17.04 · A ReplicaSet restores its target](17-kubernetes-internal-lifecycles/04-replicas.md) | 1. Route the event · 2. Correct the difference · 3. Return to observation | W4 |
| [17.05 · A Pod finds a node](17-kubernetes-internal-lifecycles/05-schedule.md) | 1. Queue and filter · 2. Select and reserve · 3. Bind and release | W5 |
| [17.06 · A container becomes a running process](17-kubernetes-internal-lifecycles/06-container.md) | 1. Resolve content · 2. Describe and create · 3. Start and observe | A7 |
| [17.07 · Network setup for a new sandbox](17-kubernetes-internal-lifecycles/07-network.md) | 1. Sandbox request · 2. Network allocation · 3. Shared access and cleanup | N1 A7 |
| [17.08 · Service discovery and endpoint publication](17-kubernetes-internal-lifecycles/08-service.md) | 1. Allocate the contract · 2. Independent consumers · 3. Use the destination | N3 |
| [17.09 · A DNS query reaches CoreDNS](17-kubernetes-internal-lifecycles/09-dns.md) | 1. Construct the question · 2. Resolve from observed state · 3. Return and connect | N6 |
| [17.10 · A dynamic volume is provisioned](17-kubernetes-internal-lifecycles/10-provision.md) | 1. Claim and consumer · 2. Coordinate location · 3. Bind and proceed | S1 |
| [17.11 · A volume reaches the container](17-kubernetes-internal-lifecycles/11-mount.md) | 1. Make the disk available · 2. Prepare the target · 3. Present and retire | S3 |
| [17.12 · A rolling update replaces old capacity](17-kubernetes-internal-lifecycles/12-rollout.md) | 1. Create a new population · 2. Recalculate availability · 3. Complete or stall | W1 |
| [17.13 · A Pod is deleted gracefully](17-kubernetes-internal-lifecycles/13-delete.md) | 1. Record deletion intent · 2. Stop local work · 3. Complete cleanup | W4 |
| [17.14 · A machine registers as a node](17-kubernetes-internal-lifecycles/14-register.md) | 1. Trust the endpoint · 2. Establish a node identity · 3. Become eligible | A3 |
| [17.15 · Node failure and replacement work](17-kubernetes-internal-lifecycles/15-failure.md) | 1. Missing observations · 2. Eviction and replacement · 3. Restore service safely | T1 |
| [17.16 · A horizontal autoscaler closes the loop](17-kubernetes-internal-lifecycles/16-scale.md) | 1. Observe and calculate · 2. Apply safeguards · 3. Receive feedback | W3 |
| [17.17 · Identity becomes an authorization decision](17-kubernetes-internal-lifecycles/17-auth.md) | 1. Verify the connection and caller · 2. Evaluate the exact action · 3. Continue or stop | A1 |
| [17.18 · An admission decision becomes a stored object](17-kubernetes-internal-lifecycles/18-admit.md) | 1. Produce the candidate · 2. Validate the result · 3. Persist or report failure | W5 |
