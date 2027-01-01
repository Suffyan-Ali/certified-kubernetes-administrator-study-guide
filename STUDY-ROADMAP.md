# Three routes through the guide

[Home](README.md) · [All chapters](SYLLABUS.md) · [Short revision notes](revision-notes/README.md)

## First reading

The order below brings the Linux material forward. It makes the kubelet, runtime and network paths easier to understand when they reappear later.

| Stage | Chapters to read in order | Central idea |
| --- | --- | --- |
| 1. Build the vocabulary | [01 · Kubernetes fundamentals](01-kubernetes-fundamentals/README.md) → [02 · Cluster architecture](02-kubernetes-architecture/README.md) | Separate a process, a Pod, a Node and the object describing each responsibility. |
| 2. Follow a decision | [03 · API server and API internals](03-api-server-and-api-internals/README.md) → [04 · etcd and distributed state](04-etcd-architecture/README.md) | A successful response has a precise boundary. The rest of the cluster catches up over time. |
| 3. Follow a process | [14 · Linux and the container runtime](14-linux-and-container-internals/README.md) → [05 · Scheduling and placement](05-kubernetes-scheduling/README.md) → [06 · Workloads and availability](06-kubernetes-workloads/README.md) | A host must be selected before the node can prepare execution and report availability. |
| 4. Follow traffic and data | [07 · Networking and traffic](07-kubernetes-networking/README.md) → [08 · Storage and data lifetime](08-kubernetes-storage/README.md) | Service names and storage claims refer to resources that must become reachable through additional systems. |
| 5. Understand constraints | [09 · Configuration, Helm and Kustomize](09-configuration-management/README.md) → [10 · Security and access control](10-kubernetes-security/README.md) → [11 · Resources and autoscaling](11-resource-management/README.md) | Admission, resource accounting and runtime security can all change an outcome. |
| 6. Follow the cluster itself | [12 · Cluster administration and resilience](12-cluster-administration/README.md) → [13 · Extending Kubernetes](13-kubernetes-extensibility/README.md) | Bootstrap and extensions create dependencies that have to survive changes in version and membership. |
| 7. Interpret evidence | [15 · Observability and evidence](15-kubernetes-observability/README.md) → [16 · Troubleshooting theory](16-troubleshooting-theory/README.md) → [17 · Internal lifecycles](17-kubernetes-internal-lifecycles/README.md) | Each symptom describes an observation at one stage in a longer chain. |

## Curriculum review

Use the [objective map](COVERAGE-MATRIX.md) in descending order of published weight. Weighting measures the assessment domain. The number of pages is an editorial choice. Some chapters support more than one competency.

### Troubleshooting · 30%

Diagnose cluster-wide and node failures. Diagnose failures in cluster components. Interpret cluster and application resource use. Understand and evaluate container output. Diagnose Service and network failures.

### Cluster architecture, installation and configuration · 25%

Control access through role-based permissions. Prepare the infrastructure a cluster depends on. Understand cluster creation and management through kubeadm. Maintain a cluster through its lifecycle. Design a highly available control plane. Use Helm and Kustomize for cluster components. Understand Kubernetes integration interfaces. Understand CRDs and deploying and configuring Operators.

### Services and networking · 20%

Explain communication between Pods. Define and enforce network isolation. Relate Service types to endpoint selection. Route inbound requests with Gateway API. Explain Ingress rules and controller behavior. Understand cluster DNS and CoreDNS.

### Workloads and scheduling · 15%

Understand Deployments, rolling change and rollback. Supply application settings through ConfigMaps and Secrets. Understand workload autoscaling. Select resilient, self-healing workload primitives. Understand Pod admission and placement.

### Storage · 10%

Explain StorageClasses and dynamic provisioning. Distinguish volume types, access modes and reclaim behavior. Manage the relationship between PVs and PVCs.

## Interview and production reading

A clear explanation names the owner of a decision, its input, the durable result and what can still go wrong. These connected readings emphasize those boundaries.

- **A deployment exists but no traffic arrives.** [17.01 · From kubectl apply to Running and Ready](17-kubernetes-internal-lifecycles/01-apply.md) → [06.03 · Startup, readiness and liveness probes](06-kubernetes-workloads/03-probes.md) → [17.08 · Service discovery and endpoint publication](17-kubernetes-internal-lifecycles/08-service.md) → [16.14 · Service connections fail intermittently](16-troubleshooting-theory/14-service.md)
- **A cluster reports spare capacity but work is waiting.** [05.03 · Resource fit and effective requests](05-kubernetes-scheduling/03-fit.md) → [05.04 · Selectors, affinity and topology spread](05-kubernetes-scheduling/04-affinity.md) → [11.03 · LimitRange and ResourceQuota admission](11-resource-management/03-admission.md) → [16.02 · No feasible node for a large Pod](16-troubleshooting-theory/02-scheduling.md)
- **A node fails during a database write.** [17.15 · Node failure and replacement work](17-kubernetes-internal-lifecycles/15-failure.md) → [08.05 · Access modes, reclaim and local volumes](08-kubernetes-storage/05-modes.md) → [16.19 · A bound volume cannot mount](16-troubleshooting-theory/19-mount.md) → [12.05 · Certificate lifecycle and cluster recovery](12-cluster-administration/05-recovery.md)
- **An authorized caller still cannot create a Pod.** [10.04 · Roles, bindings and effective RBAC scope](10-kubernetes-security/04-rbac.md) → [03.03 · Mutation, validation and admission](03-api-server-and-api-internals/03-admission.md) → [10.07 · Pod Security Standards and policy enforcement](10-kubernetes-security/07-standards.md) → [17.18 · An admission decision becomes a stored object](17-kubernetes-internal-lifecycles/18-admit.md)
- **An API change is durable but invisible to one controller.** [04.03 · Write durability, replication and read consistency](04-etcd-architecture/03-durability.md) → [03.05 · Lists, watches and consistent progress](03-api-server-and-api-internals/05-watch.md) → [03.06 · Informers, work queues and reconciliation](03-api-server-and-api-internals/06-informers.md) → [16.23 · The API responds but changes stall](16-troubleshooting-theory/23-control.md)

The CKA is a performance-based examination. This collection is deliberately limited to reading and conceptual understanding. It does not measure speed or independent operational execution.
