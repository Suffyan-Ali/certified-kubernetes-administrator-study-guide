# CKA curriculum coverage matrix

[Home](README.md) · [Detailed inventory](SYLLABUS.md) · [Research notes](REFERENCES.md)

**1 January 2027** · [Linux Foundation exam environment FAQ](https://docs.linuxfoundation.org/tc-docs/certification/faq-cka-ckad-cks) · [CNCF curriculum version index](https://github.com/cncf/curriculum) · [CNCF CKA outline at the reviewed commit](https://github.com/cncf/curriculum/blob/1e0dae46548505a7e7cb6f3b692bd04bf2c12381/CKA_Curriculum.pdf) · [CNCF exam domains](https://www.cncf.io/training/certification/cka/)

This edition follows Kubernetes **v1.37**. These 27 rows paraphrase the published competencies. The short IDs and reading order belong to this guide. A chapter with an ID contributes to the row. Its examples and implementation details may go beyond exam scope. Other chapters are supporting theory.

The last column identifies what the explanation must account for. The exam assesses performance. This matrix measures subject coverage only. It does not establish practical proficiency or predict a score.

## Cluster architecture, installation and configuration · 25%

| ID | Competency in plain English | Reading | Conceptual coverage |
| --- | --- | --- | --- |
| A1 | Control access through role-based permissions | [03.02](03-api-server-and-api-internals/02-gates.md), [10.01](10-kubernetes-security/01-trust.md), [10.02](10-kubernetes-security/02-identity.md), [10.03](10-kubernetes-security/03-accounts.md), [10.04](10-kubernetes-security/04-rbac.md), [10.05](10-kubernetes-security/05-nodes.md), [17.17](17-kubernetes-internal-lifecycles/17-auth.md) | Identify the subject, action, resource and scope of a grant. Separate permissions from authentication and admission. |
| A2 | Prepare the infrastructure a cluster depends on | [12.01](12-cluster-administration/01-foundation.md), [14.02](14-linux-and-container-internals/02-isolation.md) | Relate host prerequisites, network ranges, kernels, CRI and cgroups to readiness. |
| A3 | Understand cluster creation and management through kubeadm | [12.02](12-cluster-administration/02-bootstrap.md), [12.03](12-cluster-administration/03-nodes.md), [17.14](17-kubernetes-internal-lifecycles/14-register.md) | Explain bootstrap phases, trust discovery, control plane startup and node join. |
| A4 | Maintain a cluster through its lifecycle | [04.05](04-etcd-architecture/05-recovery.md), [12.03](12-cluster-administration/03-nodes.md), [12.05](12-cluster-administration/05-recovery.md), [12.06](12-cluster-administration/06-upgrades.md) | Account for maintenance, compatible upgrades, credentials and recovery dependencies. |
| A5 | Design a highly available control plane | [02.05](02-kubernetes-architecture/05-paths.md), [04.02](04-etcd-architecture/02-consensus.md), [12.04](12-cluster-administration/04-ha.md) | Explain redundant endpoints, independent failure domains, leader election and store quorum. |
| A6 | Use Helm and Kustomize for cluster components | [09.03](09-configuration-management/03-kustomize.md), [09.04](09-configuration-management/04-helm.md) | Explain how source files become live resources and what manages their lifecycle. |
| A7 | Understand Kubernetes integration interfaces | [07.02](07-kubernetes-networking/02-cni.md), [08.04](08-kubernetes-storage/04-csi.md), [13.04](13-kubernetes-extensibility/04-interfaces.md), [14.03](14-linux-and-container-internals/03-images.md), [14.04](14-linux-and-container-internals/04-oci.md), [14.05](14-linux-and-container-internals/05-runtime.md), [17.06](17-kubernetes-internal-lifecycles/06-container.md), [17.07](17-kubernetes-internal-lifecycles/07-network.md) | Tell which caller invokes CNI, CSI or CRI, the contracts they expose and where they fail. |
| A8 | Understand CRDs and deploying and configuring Operators | [13.01](13-kubernetes-extensibility/01-crds.md), [13.02](13-kubernetes-extensibility/02-operators.md), [13.03](13-kubernetes-extensibility/03-aggregation.md) | Distinguish API installation, controller deployment, permissions, configuration and status. |

## Workloads and scheduling · 15%

| ID | Competency in plain English | Reading | Conceptual coverage |
| --- | --- | --- | --- |
| W1 | Understand Deployments, rolling change and rollback | [06.05](06-kubernetes-workloads/05-deployments.md), [06.06](06-kubernetes-workloads/06-rollback.md), [17.01](17-kubernetes-internal-lifecycles/01-apply.md), [17.03](17-kubernetes-internal-lifecycles/03-deployment.md), [17.12](17-kubernetes-internal-lifecycles/12-rollout.md) | Trace revisions, replacement arithmetic, progress and what a rollback can recover. |
| W2 | Supply application settings through ConfigMaps and Secrets | [09.01](09-configuration-management/01-configmaps.md), [09.02](09-configuration-management/02-secrets.md) | Compare references, update timing, confidentiality and failure modes. |
| W3 | Understand workload autoscaling | [11.04](11-resource-management/04-hpa.md), [11.05](11-resource-management/05-capacity.md), [17.16](17-kubernetes-internal-lifecycles/16-scale.md) | Explain the control signal, scale target, time lag and capacity constraints. |
| W4 | Select resilient, self-healing workload primitives | [02.03](02-kubernetes-architecture/03-controllers.md), [06.01](06-kubernetes-workloads/01-pods.md), [06.02](06-kubernetes-workloads/02-companions.md), [06.03](06-kubernetes-workloads/03-probes.md), [06.04](06-kubernetes-workloads/04-replicas.md), [06.07](06-kubernetes-workloads/07-identity.md), [06.08](06-kubernetes-workloads/08-jobs.md), [06.09](06-kubernetes-workloads/09-deletion.md), [06.10](06-kubernetes-workloads/10-budgets.md), [17.01](17-kubernetes-internal-lifecycles/01-apply.md), [17.04](17-kubernetes-internal-lifecycles/04-replicas.md), [17.13](17-kubernetes-internal-lifecycles/13-delete.md) | Locate the recovery boundary for process restarts, replacement replicas and disruption. |
| W5 | Understand Pod admission and placement | [02.04](02-kubernetes-architecture/04-placement.md), [03.03](03-api-server-and-api-internals/03-admission.md), [05.01](05-kubernetes-scheduling/01-queues.md), [05.02](05-kubernetes-scheduling/02-framework.md), [05.03](05-kubernetes-scheduling/03-fit.md), [05.04](05-kubernetes-scheduling/04-affinity.md), [05.05](05-kubernetes-scheduling/05-taints.md), [05.06](05-kubernetes-scheduling/06-preemption.md), [10.07](10-kubernetes-security/07-standards.md), [11.01](11-resource-management/01-limits.md), [11.02](11-resource-management/02-pressure.md), [11.03](11-resource-management/03-admission.md), [17.05](17-kubernetes-internal-lifecycles/05-schedule.md), [17.18](17-kubernetes-internal-lifecycles/18-admit.md) | Explain defaults, budget checks, fit, affinity and the binding decision. |

## Services and networking · 20%

| ID | Competency in plain English | Reading | Conceptual coverage |
| --- | --- | --- | --- |
| N1 | Explain communication between Pods | [07.01](07-kubernetes-networking/01-linux.md), [07.02](07-kubernetes-networking/02-cni.md), [07.03](07-kubernetes-networking/03-routing.md), [17.07](17-kubernetes-internal-lifecycles/07-network.md) | Follow namespace, routing and address assignment across local and remote nodes. |
| N2 | Define and enforce network isolation | [07.08](07-kubernetes-networking/08-policies.md) | Determine source egress, destination ingress, selector scope and enforcement support. |
| N3 | Relate Service types to endpoint selection | [07.04](07-kubernetes-networking/04-services.md), [07.05](07-kubernetes-networking/05-exposure.md), [07.06](07-kubernetes-networking/06-proxy.md), [17.08](17-kubernetes-internal-lifecycles/08-service.md) | Compare ClusterIP, NodePort and LoadBalancer with publication of actual destinations. |
| N4 | Route inbound requests with Gateway API | [07.10](07-kubernetes-networking/10-gateway.md) | Trace class, listener, route attachment, permissions, backend and status. |
| N5 | Explain Ingress rules and controller behavior | [07.09](07-kubernetes-networking/09-ingress.md) | Separate API configuration from the actual reverse proxy and its backends. |
| N6 | Understand cluster DNS and CoreDNS | [07.07](07-kubernetes-networking/07-dns.md), [17.09](17-kubernetes-internal-lifecycles/09-dns.md) | Relate resolver rules, records, watches, caching and the eventual connection. |

## Storage · 10%

| ID | Competency in plain English | Reading | Conceptual coverage |
| --- | --- | --- | --- |
| S1 | Explain StorageClasses and dynamic provisioning | [08.03](08-kubernetes-storage/03-provisioning.md), [08.06](08-kubernetes-storage/06-recovery.md), [17.10](17-kubernetes-internal-lifecycles/10-provision.md) | Trace provisioner selection, topology, binding and later capacity changes. |
| S2 | Distinguish volume types, access modes and reclaim behavior | [08.01](08-kubernetes-storage/01-lifetimes.md), [08.05](08-kubernetes-storage/05-modes.md) | Reason about data lifetime, writer scope, node locality and deletion consequences. |
| S3 | Manage the relationship between PVs and PVCs | [08.02](08-kubernetes-storage/02-binding.md), [08.04](08-kubernetes-storage/04-csi.md), [08.06](08-kubernetes-storage/06-recovery.md), [17.11](17-kubernetes-internal-lifecycles/11-mount.md) | Explain matching, exclusive binding, attachment, mounting and release. |

## Troubleshooting · 30%

| ID | Competency in plain English | Reading | Conceptual coverage |
| --- | --- | --- | --- |
| T1 | Diagnose cluster-wide and node failures | [16.01](16-troubleshooting-theory/01-pending.md), [16.02](16-troubleshooting-theory/02-scheduling.md), [16.09](16-troubleshooting-theory/09-notready.md), [16.10](16-troubleshooting-theory/10-pressure.md), [16.25](16-troubleshooting-theory/25-upgrade.md), [17.15](17-kubernetes-internal-lifecycles/15-failure.md) | Use the scope of symptoms, node conditions and lost heartbeats to identify the failing layer. |
| T2 | Diagnose failures in cluster components | [15.02](15-kubernetes-observability/02-events.md), [16.03](16-troubleshooting-theory/03-pull.md), [16.04](16-troubleshooting-theory/04-backoff.md), [16.05](16-troubleshooting-theory/05-creating.md), [16.08](16-troubleshooting-theory/08-terminating.md), [16.11](16-troubleshooting-theory/11-kubelet.md), [16.12](16-troubleshooting-theory/12-runtime.md), [16.18](16-troubleshooting-theory/18-binding.md), [16.19](16-troubleshooting-theory/19-mount.md), [16.20](16-troubleshooting-theory/20-tls.md), [16.21](16-troubleshooting-theory/21-authentication.md), [16.22](16-troubleshooting-theory/22-authorization.md), [16.23](16-troubleshooting-theory/23-control.md), [16.24](16-troubleshooting-theory/24-etcd.md), [16.25](16-troubleshooting-theory/25-upgrade.md) | Distinguish API, store, controller, scheduler, runtime, kubelet and dependency failures. |
| T3 | Interpret cluster and application resource use | [11.04](11-resource-management/04-hpa.md), [15.01](15-kubernetes-observability/01-metrics.md), [15.04](15-kubernetes-observability/04-monitoring.md), [16.07](16-troubleshooting-theory/07-oom.md), [16.10](16-troubleshooting-theory/10-pressure.md) | Relate measurements to requests, limits, periods, pressure and retained history. |
| T4 | Understand and evaluate container output | [15.03](15-kubernetes-observability/03-logs.md), [16.06](16-troubleshooting-theory/06-crash.md) | Attribute stdout and stderr to the right container, instance and time period. |
| T5 | Diagnose Service and network failures | [16.13](16-troubleshooting-theory/13-dns.md), [16.14](16-troubleshooting-theory/14-service.md), [16.15](16-troubleshooting-theory/15-ingress.md), [16.16](16-troubleshooting-theory/16-policy.md), [16.17](16-troubleshooting-theory/17-gateway.md) | Separate DNS resolution, backend discovery, routing, policy, forwarding and incoming traffic. |
