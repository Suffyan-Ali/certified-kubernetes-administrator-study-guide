# 06 · Workloads and availability

[Guide](../README.md) · [Syllabus](../SYLLABUS.md) · [Glossary](../GLOSSARY.md) · [Objective map](../COVERAGE-MATRIX.md)

Trace ownership from a workload declaration down to a process. Decide which layer can recover from a particular failure.

**Useful background** · Pod placement, selectors, reconciliation

## Chapter index

- [06.01 · Pods and container lifecycle](../06-kubernetes-workloads/01-pods.md)
- [06.02 · Init, sidecar and ephemeral containers](../06-kubernetes-workloads/02-companions.md)
- [06.03 · Startup, readiness and liveness probes](../06-kubernetes-workloads/03-probes.md)
- [06.04 · ReplicaSets, ownership and adoption](../06-kubernetes-workloads/04-replicas.md)
- [06.05 · Deployments and rollout arithmetic](../06-kubernetes-workloads/05-deployments.md)
- [06.06 · Release strategies and rollback boundaries](../06-kubernetes-workloads/06-rollback.md)
- [06.07 · StatefulSets and DaemonSets](../06-kubernetes-workloads/07-identity.md)
- [06.08 · Jobs, CronJobs and retry semantics](../06-kubernetes-workloads/08-jobs.md)
- [06.09 · Garbage collection, finalizers and termination](../06-kubernetes-workloads/09-deletion.md)
- [06.10 · Voluntary disruption and availability budgets](../06-kubernetes-workloads/10-budgets.md)

## Illustrated explanations

- [06.03 · Startup, readiness and liveness probes](../06-kubernetes-workloads/03-probes.md)

## Revision notes

- [06.01](../06-kubernetes-workloads/01-pods.md) · Distinguish the Pod's lifetime, a container instance and readiness to serve.
- [06.02](../06-kubernetes-workloads/02-companions.md) · Choose the container type by its dependency, running lifetime and effect on completion.
- [06.03](../06-kubernetes-workloads/03-probes.md) · Startup controls when checks matter, readiness influences traffic, and liveness can trigger process replacement.
- [06.04](../06-kubernetes-workloads/04-replicas.md) · Replica count is a membership target. Availability depends on what the members can do.
- [06.05](../06-kubernetes-workloads/05-deployments.md) · Rollout progress follows available replacements and the configured budget.
- [06.06](../06-kubernetes-workloads/06-rollback.md) · Compare version overlap, request distribution and reversibility of data changes separately.
- [06.07](../06-kubernetes-workloads/07-identity.md) · Stable member identity and one-per-eligible-node placement are different workload contracts.
- [06.08](../06-kubernetes-workloads/08-jobs.md) · Successful execution may require more than one attempt. External effects need their own identity.
- [06.09](../06-kubernetes-workloads/09-deletion.md) · API disappearance, external cleanup, traffic withdrawal and actual process death have separate evidence.
- [06.10](../06-kubernetes-workloads/10-budgets.md) · An eviction budget controls a specific request path. It cannot supply missing capacity or prevent involuntary loss.

## Primary references

- [Pods · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/)
- [Pod Lifecycle · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Init Containers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/init-containers/)
- [Sidecar Containers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)
- [Ephemeral Containers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/ephemeral-containers/)
- [KEP 753 · Native sidecars](https://github.com/kubernetes/enhancements/tree/master/keps/sig-node/753-sidecar-containers)
- [Liveness, Readiness, and Startup Probes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/probes/)
- [ReplicaSet · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [Owners and Dependents · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/working-with-objects/owners-dependents/)
- [Deployments · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Service · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/service/)
- [StatefulSets · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [DaemonSet · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/daemonset/)
- [DNS for Services and Pods · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [Jobs · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/job/)
- [CronJob · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)
- [Garbage Collection · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/garbage-collection/)
- [Finalizers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/working-with-objects/finalizers/)
- [Disruptions · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/disruptions/)
- [API-initiated Eviction · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/api-eviction/)

---

**Continue** · [07 · Networking and traffic](../07-kubernetes-networking/README.md)
