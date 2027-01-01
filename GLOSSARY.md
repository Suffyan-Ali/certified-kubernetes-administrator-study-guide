# Kubernetes glossary

[Home](README.md) · [Syllabus](SYLLABUS.md) · [Revision](revision-notes/README.md)

[A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) · [J](#j) · [K](#k) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [Q](#q) · [R](#r) · [S](#s) · [T](#t) · [U](#u) · [V](#v) · [W](#w)

## A

| Term | Meaning in this guide | Chapter |
| --- | --- | --- |
| **Admission** | Evaluation and possible modification of an authorized proposed operation before persistence. | [03.03](03-api-server-and-api-internals/03-admission.md) |
| **AdmissionReview** | The structured request and response used by admission webhooks. | [03.03](03-api-server-and-api-internals/03-admission.md) |
| **Affinity** | Placement requirements or preferences based on node attributes or peer location. | [05.04](05-kubernetes-scheduling/04-affinity.md) |
| **Allocatable** | The resource amount a node reports as available for Pods. | [05.03](05-kubernetes-scheduling/03-fit.md) |
| **Annotation** | Metadata used to carry information outside ordinary label selection. | [01.04](01-kubernetes-fundamentals/04-objects.md) |
| **Anti-affinity** | A placement rule encouraging or requiring separation from selected peers. | [05.04](05-kubernetes-scheduling/04-affinity.md) |
| **APF** | API Priority and Fairness, which allocates request processing capacity among flows. | [03.08](03-api-server-and-api-internals/08-apf.md) |
| **API aggregation** | Serving another API through a registered path behind the main API server. | [13.03](13-kubernetes-extensibility/03-aggregation.md) |
| **API discovery** | Information about served groups, versions, resource types and operations. | [03.01](03-api-server-and-api-internals/01-rest.md) |
| **API group** | A family of related API resources with one or more served versions. | [01.05](01-kubernetes-fundamentals/05-versions.md) |
| **API server** | The service implementing access to the Kubernetes resource API. | [02.02](02-kubernetes-architecture/02-state.md) |
| **Audience** | The intended recipient a token was issued for. | [10.03](10-kubernetes-security/03-accounts.md) |
| **Audit record** | Evidence of an API request at a particular recorded stage. | [15.02](15-kubernetes-observability/02-events.md) |
| **Authentication** | Establishing the identity presented by a caller. | [03.02](03-api-server-and-api-internals/02-gates.md) |
| **Authorization** | Determining whether a caller may attempt a specified action. | [03.02](03-api-server-and-api-internals/02-gates.md) |

## B

| Term | Meaning in this guide | Chapter |
| --- | --- | --- |
| **BGP** | Border Gateway Protocol, a way to exchange routing information between peers. | [07.03](07-kubernetes-networking/03-routing.md) |
| **Binding** | Recording an assignment, such as a Pod to a node or a claim to a volume. | [05.01](05-kubernetes-scheduling/01-queues.md) |

## C

| Term | Meaning in this guide | Chapter |
| --- | --- | --- |
| **Canary** | Exposure of a limited group of requests to a new version before wider release. | [06.06](06-kubernetes-workloads/06-rollback.md) |
| **Capability** | A discrete category of Linux privilege that can be granted or removed. | [10.06](10-kubernetes-security/06-isolation.md) |
| **Cgroup** | A kernel resource accounting and control boundary for processes. | [14.02](14-linux-and-container-internals/02-isolation.md) |
| **Chart** | A Helm package containing metadata, templates, values and optional dependencies. | [09.04](09-configuration-management/04-helm.md) |
| **Cloud controller manager** | Provider integration handling supported infrastructure relationships. | [02.03](02-kubernetes-architecture/03-controllers.md) |
| **Cluster** | Machines and control plane components operating through a shared Kubernetes API. | [01.01](01-kubernetes-fundamentals/01-orchestration.md) |
| **ClusterIP** | An internal virtual address and the default Service type. | [07.05](07-kubernetes-networking/05-exposure.md) |
| **ClusterRole** | A cluster-scoped collection of reusable permission rules. | [10.04](10-kubernetes-security/04-rbac.md) |
| **ClusterRoleBinding** | A cluster-wide grant of an applicable ClusterRole to subjects. | [10.04](10-kubernetes-security/04-rbac.md) |
| **CNI** | Container Network Interface, a plugin contract for network setup and removal. | [07.02](07-kubernetes-networking/02-cni.md) |
| **Compaction** | Making obsolete historical revisions unavailable so space can be reused. | [04.04](04-etcd-architecture/04-maintenance.md) |
| **Condition** | An individual reported fact about a resource, often True, False or Unknown. | [06.01](06-kubernetes-workloads/01-pods.md) |
| **ConfigMap** | Non-secret configuration distributed independently of a container image. | [09.01](09-configuration-management/01-configmaps.md) |
| **Connection tracking** | State recording a flow and its translations so later traffic stays consistent. | [07.06](07-kubernetes-networking/06-proxy.md) |
| **containerd** | A runtime service coordinating images, snapshots and tasks with CRI support. | [14.05](14-linux-and-container-internals/05-runtime.md) |
| **Control plane** | The components that expose cluster state and coordinate decisions. | [02.01](02-kubernetes-architecture/01-cluster.md) |
| **Controller** | A feedback loop responsible for keeping some aspect of state aligned. | [02.03](02-kubernetes-architecture/03-controllers.md) |
| **Convergence** | Observed behavior approaches the desired state as corrections succeed. | [01.03](01-kubernetes-fundamentals/03-distributed.md) |
| **Cordon** | A change marking a node unavailable for ordinary new placements. | [12.03](12-cluster-administration/03-nodes.md) |
| **CoreDNS** | An extensible DNS server commonly used for Kubernetes service discovery. | [07.07](07-kubernetes-networking/07-dns.md) |
| **CrashLoopBackOff** | A waiting reason describing delayed restart after repeated container exits. | [16.06](16-troubleshooting-theory/06-crash.md) |
| **CRD** | CustomResourceDefinition, which registers an additional Kubernetes API resource. | [13.01](13-kubernetes-extensibility/01-crds.md) |
| **CRI** | Container Runtime Interface, the kubelet's protocol for runtime and image operations. | [14.05](14-linux-and-container-internals/05-runtime.md) |
| **CronJob** | A time-based controller that requests Jobs on a schedule. | [06.08](06-kubernetes-workloads/08-jobs.md) |
| **CSI** | Container Storage Interface, a standard contract for storage operations. | [08.04](08-kubernetes-storage/04-csi.md) |
| **CSR** | Certificate signing request, a request for a signer to attest to an identity and public key. | [10.02](10-kubernetes-security/02-identity.md) |

## D

| Term | Meaning in this guide | Chapter |
| --- | --- | --- |
| **DaemonSet** | A controller maintaining a local copy of work on each eligible node. | [06.07](06-kubernetes-workloads/07-identity.md) |
| **Data plane** | The workload execution and traffic paths carrying application work. | [02.01](02-kubernetes-architecture/01-cluster.md) |
| **Defragmentation** | Reorganizing a backend file to release its unused space. | [04.04](04-etcd-architecture/04-maintenance.md) |
| **Deployment** | A workload describing desired replicas and the transition between templates. | [06.05](06-kubernetes-workloads/05-deployments.md) |
| **Deprecation** | A supported transition period warning clients to move away from a feature. | [01.05](01-kubernetes-fundamentals/05-versions.md) |
| **DNAT** | Destination network address translation, changing where a packet is delivered. | [07.06](07-kubernetes-networking/06-proxy.md) |
| **DNS** | Domain Name System, which resolves names to records such as addresses. | [07.07](07-kubernetes-networking/07-dns.md) |
| **Drain** | An attempt to evacuate eligible workloads from a node. | [12.03](12-cluster-administration/03-nodes.md) |

## E

| Term | Meaning in this guide | Chapter |
| --- | --- | --- |
| **eBPF** | A kernel facility for running verified programs at supported hooks. | [07.06](07-kubernetes-networking/06-proxy.md) |
| **emptyDir** | Node-local storage whose lifetime follows the Pod on that node. | [08.01](08-kubernetes-storage/01-lifetimes.md) |
| **EndpointSlice** | A resource exposing a subset of endpoint addresses, ports and conditions. | [07.04](07-kubernetes-networking/04-services.md) |
| **Ephemeral container** | A temporary diagnostic container added to a compatible existing Pod. | [06.02](06-kubernetes-workloads/02-companions.md) |
| **etcd** | The replicated key-value database commonly used for Kubernetes API persistence. | [04.01](04-etcd-architecture/01-revisions.md) |
| **Event** | A best-effort report of an observed Kubernetes transition or problem. | [15.02](15-kubernetes-observability/02-events.md) |
| **Eviction** | Termination of a Pod through a specific administrative or resource-pressure mechanism. | [11.02](11-resource-management/02-pressure.md) |

## F

| Term | Meaning in this guide | Chapter |
| --- | --- | --- |
| **Fencing** | Preventing an old owner from continuing unsafe access to shared state. | [08.05](08-kubernetes-storage/05-modes.md) |
| **Filter** | A scheduling stage that excludes nodes failing required conditions. | [05.02](05-kubernetes-scheduling/02-framework.md) |
| **Finalizer** | A named cleanup obligation that can defer removal of an API record. | [06.09](06-kubernetes-workloads/09-deletion.md) |

## G

| Term | Meaning in this guide | Chapter |
| --- | --- | --- |
| **Garbage collection** | Removal of dependents according to ownership and deletion propagation. | [06.09](06-kubernetes-workloads/09-deletion.md) |
| **Gateway** | An infrastructure request specifying one or more traffic listeners. | [07.10](07-kubernetes-networking/10-gateway.md) |
| **GatewayClass** | A cluster-wide definition identifying the implementation for a class of gateways. | [07.10](07-kubernetes-networking/10-gateway.md) |
| **Generation** | An object-specific counter that commonly advances when desired state changes. | [01.04](01-kubernetes-fundamentals/04-objects.md) |
| **Grafana** | A visualization platform for exploring and correlating data from different sources. | [15.04](15-kubernetes-observability/04-monitoring.md) |

## H

| Term | Meaning in this guide | Chapter |
| --- | --- | --- |
| **HA** | High availability, preserving a defined service through specified failures. | [12.04](12-cluster-administration/04-ha.md) |
| **Headless Service** | A Service with no virtual cluster IP, often exposing endpoint records through DNS. | [07.07](07-kubernetes-networking/07-dns.md) |
| **Helm** | A packaging and release management tool for Kubernetes resources. | [09.04](09-configuration-management/04-helm.md) |
| **HPA** | HorizontalPodAutoscaler, a controller adjusting replica targets using measurements. | [11.04](11-resource-management/04-hpa.md) |
| **HTTPRoute** | Routing rules mapping matching HTTP requests to backends. | [07.10](07-kubernetes-networking/10-gateway.md) |

## I

| Term | Meaning in this guide | Chapter |
| --- | --- | --- |
| **Idempotence** | Repeating an operation has the same intended effect as performing it once. | [01.03](01-kubernetes-fundamentals/03-distributed.md) |
| **Image digest** | A content identifier for a particular image manifest, index or blob. | [14.03](14-linux-and-container-internals/03-images.md) |
| **Informer** | A local cache and notification mechanism maintained from API observations. | [03.06](03-api-server-and-api-internals/06-informers.md) |
| **Ingress** | An HTTP routing resource implemented by a controller. | [07.09](07-kubernetes-networking/09-ingress.md) |
| **Init container** | A preparatory container that normally finishes before later initialization stages. | [06.02](06-kubernetes-workloads/02-companions.md) |
| **IPAM** | IP address management, allocating addresses and tracking their use. | [07.02](07-kubernetes-networking/02-cni.md) |

## J

| Term | Meaning in this guide | Chapter |
| --- | --- | --- |
| **Job** | A workload that pursues successful completion of finite work. | [06.08](06-kubernetes-workloads/08-jobs.md) |

## K

| Term | Meaning in this guide | Chapter |
| --- | --- | --- |
| **Kind** | The schema name of an object, such as Pod or Deployment. | [01.04](01-kubernetes-fundamentals/04-objects.md) |
| **Kube-proxy** | A common component that programs Service forwarding rules on nodes. | [02.05](02-kubernetes-architecture/05-paths.md) |
| **kubeadm** | A Kubernetes tool coordinating common control plane bootstrap and lifecycle operations. | [12.02](12-cluster-administration/02-bootstrap.md) |
| **Kubeconfig** | A client configuration containing cluster entries, identities and contexts. | [10.01](10-kubernetes-security/01-trust.md) |
| **Kubelet** | The agent responsible for local Pod reconciliation and reporting. | [02.04](02-kubernetes-architecture/04-placement.md) |
| **Kustomize** | A renderer transforming existing Kubernetes resources using declared customizations. | [09.03](09-configuration-management/03-kustomize.md) |

## L

| Term | Meaning in this guide | Chapter |
| --- | --- | --- |
| **Label** | A key-value attribute used to group or select objects. | [01.04](01-kubernetes-fundamentals/04-objects.md) |
| **Lease** | A renewable API record used for coordination or lightweight heartbeats. | [02.03](02-kubernetes-architecture/03-controllers.md) |
| **Limit** | An upper resource constraint with enforcement dependent on the resource type. | [11.01](11-resource-management/01-limits.md) |
| **LimitRange** | Namespaced defaulting and bounds for individual resource declarations. | [11.03](11-resource-management/03-admission.md) |
| **Linearizable read** | A read consistent with a single ordering that respects completed earlier operations. | [04.03](04-etcd-architecture/03-durability.md) |
| **LIST** | A collection read that supplies a snapshot and progress version. | [03.05](03-api-server-and-api-internals/05-watch.md) |
| **Liveness probe** | A check that can lead kubelet to terminate a malfunctioning container. | [06.03](06-kubernetes-workloads/03-probes.md) |
| **LoadBalancer** | A Service type requesting implementation-provided load balancing. | [07.05](07-kubernetes-networking/05-exposure.md) |

## M

| Term | Meaning in this guide | Chapter |
| --- | --- | --- |
| **Metrics Server** | A provider of recent resource measurements through an aggregated API. | [15.01](15-kubernetes-observability/01-metrics.md) |
| **MTU** | Maximum transmission unit, the packet size a link can carry without fragmentation at that layer. | [07.03](07-kubernetes-networking/03-routing.md) |
| **MVCC** | Multi-version concurrency control, retaining multiple revisions of data. | [04.01](04-etcd-architecture/01-revisions.md) |

## N

| Term | Meaning in this guide | Chapter |
| --- | --- | --- |
| **Namespace** | A scope for many Kubernetes resource names and policies. | [01.04](01-kubernetes-fundamentals/04-objects.md) |
| **Network namespace** | A Linux view of interfaces, routes and network sockets. | [07.01](07-kubernetes-networking/01-linux.md) |
| **NetworkPolicy** | A namespaced description of allowed network flows for selected Pods. | [07.08](07-kubernetes-networking/08-policies.md) |
| **Node** | A registered machine available to run eligible workloads. | [02.04](02-kubernetes-architecture/04-placement.md) |
| **NodePort** | A Service type exposing a port on eligible node addresses. | [07.05](07-kubernetes-networking/05-exposure.md) |
| **NodeRestriction** | An admission plugin restricting changes by recognized node identities. | [10.05](10-kubernetes-security/05-nodes.md) |

## O

| Term | Meaning in this guide | Chapter |
| --- | --- | --- |
| **OCI** | Open Container Initiative, defining image and runtime contracts among other standards. | [14.04](14-linux-and-container-internals/04-oci.md) |
| **OOMKilled** | A reason indicating a process was terminated under out-of-memory conditions. | [16.07](16-troubleshooting-theory/07-oom.md) |
| **OpenAPI** | A machine-readable description of supported API shapes and fields. | [03.01](03-api-server-and-api-internals/01-rest.md) |
| **Operator** | A controller encoding application-specific operational knowledge. | [13.02](13-kubernetes-extensibility/02-operators.md) |
| **Optimistic concurrency** | A write is accepted only when relevant assumptions about prior state still hold. | [03.07](03-api-server-and-api-internals/07-apply.md) |
| **Orchestration** | Coordinating placement, replacement and connectivity across changing machines. | [01.01](01-kubernetes-fundamentals/01-orchestration.md) |
| **Overlay** | A logical network transported across another network, commonly using tunnels. | [07.03](07-kubernetes-networking/03-routing.md) |
| **OverlayFS** | A Linux file system combining lower layers with an upper writable view. | [14.03](14-linux-and-container-internals/03-images.md) |

## P

| Term | Meaning in this guide | Chapter |
| --- | --- | --- |
| **PDB** | PodDisruptionBudget, an allowance for eligible voluntary disruptions. | [06.10](06-kubernetes-workloads/10-budgets.md) |
| **PKI** | Public key infrastructure, the trust relationships governing certificates and signers. | [10.02](10-kubernetes-security/02-identity.md) |
| **Pod** | A scheduling unit with one or more containers sharing a lifecycle context. | [06.01](06-kubernetes-workloads/01-pods.md) |
| **Preemption** | Considering removal of lower-priority occupants to make feasible placement possible. | [05.06](05-kubernetes-scheduling/06-preemption.md) |
| **Prometheus** | A time-series monitoring system supporting queries and alert evaluation. | [15.04](15-kubernetes-observability/04-monitoring.md) |
| **PSA** | Pod Security Admission, the mechanism applying profiles to namespaces. | [10.07](10-kubernetes-security/07-standards.md) |
| **PSS** | Pod Security Standards, the Privileged, Baseline and Restricted profiles. | [10.07](10-kubernetes-security/07-standards.md) |
| **PV** | PersistentVolume, the cluster record of an available or assigned storage asset. | [08.02](08-kubernetes-storage/02-binding.md) |
| **PVC** | PersistentVolumeClaim, a namespaced request for suitable storage. | [08.02](08-kubernetes-storage/02-binding.md) |

## Q

| Term | Meaning in this guide | Chapter |
| --- | --- | --- |
| **QoS** | Quality of Service class derived from applicable CPU and memory declarations. | [11.02](11-resource-management/02-pressure.md) |
| **Quorum** | The voting majority required to make progress under the current membership. | [04.02](04-etcd-architecture/02-consensus.md) |

## R

| Term | Meaning in this guide | Chapter |
| --- | --- | --- |
| **Raft** | A consensus protocol coordinating a replicated log through elected leadership. | [04.02](04-etcd-architecture/02-consensus.md) |
| **RBAC** | Role-based access control, linking subjects to permission rules through bindings. | [10.04](10-kubernetes-security/04-rbac.md) |
| **Readiness probe** | A check contributing to whether a Pod should receive ordinary new traffic. | [06.03](06-kubernetes-workloads/03-probes.md) |
| **Reclaim policy** | The treatment of a persistent asset after release from its claim. | [08.05](08-kubernetes-storage/05-modes.md) |
| **Reconciliation** | Repeated comparison and correction of desired and observed state. | [01.03](01-kubernetes-fundamentals/03-distributed.md) |
| **ReferenceGrant** | Permission from a target namespace for supported cross-namespace references. | [07.10](07-kubernetes-networking/10-gateway.md) |
| **Reflector** | Client code that obtains API state and follows changes to maintain a local view. | [03.06](03-api-server-and-api-internals/06-informers.md) |
| **ReplicaSet** | A controller-managed population of active Pods matching a selector. | [06.04](06-kubernetes-workloads/04-replicas.md) |
| **Request** | A declared resource amount used for placement and certain runtime decisions. | [11.01](11-resource-management/01-limits.md) |
| **Resource** | A named API endpoint representing a collection or related operation. | [01.04](01-kubernetes-fundamentals/04-objects.md) |
| **Resource version** | A server-issued string used for read consistency, watch progress and update preconditions. | [03.05](03-api-server-and-api-internals/05-watch.md) |
| **ResourceQuota** | A namespace-level budget for tracked resource totals or object counts. | [11.03](11-resource-management/03-admission.md) |
| **Role** | A namespaced set of RBAC permissions. | [10.04](10-kubernetes-security/04-rbac.md) |
| **RoleBinding** | A grant of applicable permissions in the binding's namespace. | [10.04](10-kubernetes-security/04-rbac.md) |
| **RPO** | Recovery point objective, the tolerable amount of lost history expressed as time. | [04.05](04-etcd-architecture/05-recovery.md) |
| **RTO** | Recovery time objective, the acceptable time before service is restored. | [04.05](04-etcd-architecture/05-recovery.md) |
| **runc** | A low-level OCI runtime that creates and manages Linux container processes. | [14.04](14-linux-and-container-internals/04-oci.md) |

## S

| Term | Meaning in this guide | Chapter |
| --- | --- | --- |
| **Sandbox** | The shared execution context in which a Pod's containers run. | [14.05](14-linux-and-container-internals/05-runtime.md) |
| **Scheduler** | The component selecting a feasible node for eligible unscheduled work. | [05.01](05-kubernetes-scheduling/01-queues.md) |
| **Score** | A scheduling stage that ranks feasible candidates by preference. | [05.02](05-kubernetes-scheduling/02-framework.md) |
| **Seccomp** | A Linux mechanism restricting which system calls a process may make. | [10.06](10-kubernetes-security/06-isolation.md) |
| **Secret** | A resource for confidential data that still needs access controls and protection at rest. | [09.02](09-configuration-management/02-secrets.md) |
| **Selector** | A set of conditions deciding which objects belong to a group. | [01.04](01-kubernetes-fundamentals/04-objects.md) |
| **Server-side apply** | A merge operation in which the API server tracks field management. | [03.07](03-api-server-and-api-internals/07-apply.md) |
| **Service** | A stable way to describe and reach a logical group of backends. | [07.04](07-kubernetes-networking/04-services.md) |
| **ServiceAccount** | A namespaced identity used by processes interacting with the API. | [10.03](10-kubernetes-security/03-accounts.md) |
| **Sidecar** | A companion running alongside the main application to supply a supporting function. | [06.02](06-kubernetes-workloads/02-companions.md) |
| **Span** | A timed unit of work inside a distributed trace. | [15.05](15-kubernetes-observability/05-traces.md) |
| **Spec** | Desired state supplied for a resource that supports it. | [01.04](01-kubernetes-fundamentals/04-objects.md) |
| **Standard streams** | The process channels for input, normal output and diagnostic output. | [15.03](15-kubernetes-observability/03-logs.md) |
| **Startup probe** | An initial check that protects slow startup before ongoing health checks begin. | [06.03](06-kubernetes-workloads/03-probes.md) |
| **StatefulSet** | A workload controller providing stable member identity and optional individual claims. | [06.07](06-kubernetes-workloads/07-identity.md) |
| **Static Pod** | A Pod managed from node-local configuration by the kubelet. | [05.05](05-kubernetes-scheduling/05-taints.md) |
| **Status** | Observations reported about a resource's current or recent state. | [01.04](01-kubernetes-fundamentals/04-objects.md) |
| **StorageClass** | Provisioning and policy choices for a category of storage. | [08.03](08-kubernetes-storage/03-provisioning.md) |
| **Subresource** | A specialized API path for part of a resource or an operation on it. | [03.01](03-api-server-and-api-internals/01-rest.md) |
| **Surge** | Temporary extra replica allowance during a rolling replacement. | [06.05](06-kubernetes-workloads/05-deployments.md) |
| **System call** | A controlled request from a program to the kernel. | [14.01](14-linux-and-container-internals/01-kernel.md) |

## T

| Term | Meaning in this guide | Chapter |
| --- | --- | --- |
| **Taint** | A node condition carrying a scheduling or eviction effect. | [05.05](05-kubernetes-scheduling/05-taints.md) |
| **TLS** | Transport Layer Security, protecting communication and authenticating endpoints. | [10.01](10-kubernetes-security/01-trust.md) |
| **Toleration** | A Pod rule accepting a matching taint's effect under defined conditions. | [05.05](05-kubernetes-scheduling/05-taints.md) |
| **Topology domain** | A group of nodes with one value of a topology label such as a zone. | [05.04](05-kubernetes-scheduling/04-affinity.md) |

## U

| Term | Meaning in this guide | Chapter |
| --- | --- | --- |
| **UID** | A server-assigned identifier for one particular object's lifetime. | [01.04](01-kubernetes-fundamentals/04-objects.md) |
| **Underlay** | The physical or virtual infrastructure providing connectivity between machines. | [07.03](07-kubernetes-networking/03-routing.md) |

## V

| Term | Meaning in this guide | Chapter |
| --- | --- | --- |
| **Version skew** | The difference in software versions among interacting cluster components. | [12.06](12-cluster-administration/06-upgrades.md) |
| **Veth** | A pair of connected virtual network interfaces. | [07.01](07-kubernetes-networking/01-linux.md) |
| **Volume** | A data source exposed to containers with a defined lifetime and access model. | [08.01](08-kubernetes-storage/01-lifetimes.md) |
| **VolumeAttachment** | A cluster resource representing the intent to attach a volume to a node. | [08.04](08-kubernetes-storage/04-csi.md) |
| **VolumeSnapshot** | A namespaced object representing a requested or existing point-in-time storage copy. | [08.06](08-kubernetes-storage/06-recovery.md) |
| **VPA** | Vertical Pod Autoscaler, an extension for recommending or changing workload resource settings. | [11.05](11-resource-management/05-capacity.md) |

## W

| Term | Meaning in this guide | Chapter |
| --- | --- | --- |
| **WaitForFirstConsumer** | A binding mode allowing placement needs to inform volume location. | [08.03](08-kubernetes-storage/03-provisioning.md) |
| **WAL** | Write-ahead log recording durable operations needed for replay. | [04.03](04-etcd-architecture/03-durability.md) |
| **WATCH** | A streaming request delivering changes after a chosen point. | [03.05](03-api-server-and-api-internals/05-watch.md) |
| **Webhook** | An HTTP callback to an external service participating in a defined decision. | [13.03](13-kubernetes-extensibility/03-aggregation.md) |
| **Work queue** | Pending reconciliation keys managed independently of event delivery. | [03.06](03-api-server-and-api-internals/06-informers.md) |
