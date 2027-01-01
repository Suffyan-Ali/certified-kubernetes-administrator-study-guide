# 17 · Internal lifecycles

[Guide](../README.md) · [Syllabus](../SYLLABUS.md) · [Glossary](../GLOSSARY.md) · [Objective map](../COVERAGE-MATRIX.md)

Trace causality across independent components. Distinguish a synchronous reply from an eventual result, including the points where retries and races matter.

**Useful background** · Control plane, worker, networking, storage and evidence paths

## Chapter index

- [17.01 · From kubectl apply to Running and Ready](../17-kubernetes-internal-lifecycles/01-apply.md)
- [17.02 · The API request and durable response](../17-kubernetes-internal-lifecycles/02-api.md)
- [17.03 · A Deployment creates a new revision](../17-kubernetes-internal-lifecycles/03-deployment.md)
- [17.04 · A ReplicaSet restores its target](../17-kubernetes-internal-lifecycles/04-replicas.md)
- [17.05 · A Pod finds a node](../17-kubernetes-internal-lifecycles/05-schedule.md)
- [17.06 · A container becomes a running process](../17-kubernetes-internal-lifecycles/06-container.md)
- [17.07 · Network setup for a new sandbox](../17-kubernetes-internal-lifecycles/07-network.md)
- [17.08 · Service discovery and endpoint publication](../17-kubernetes-internal-lifecycles/08-service.md)
- [17.09 · A DNS query reaches CoreDNS](../17-kubernetes-internal-lifecycles/09-dns.md)
- [17.10 · A dynamic volume is provisioned](../17-kubernetes-internal-lifecycles/10-provision.md)
- [17.11 · A volume reaches the container](../17-kubernetes-internal-lifecycles/11-mount.md)
- [17.12 · A rolling update replaces old capacity](../17-kubernetes-internal-lifecycles/12-rollout.md)
- [17.13 · A Pod is deleted gracefully](../17-kubernetes-internal-lifecycles/13-delete.md)
- [17.14 · A machine registers as a node](../17-kubernetes-internal-lifecycles/14-register.md)
- [17.15 · Node failure and replacement work](../17-kubernetes-internal-lifecycles/15-failure.md)
- [17.16 · A horizontal autoscaler closes the loop](../17-kubernetes-internal-lifecycles/16-scale.md)
- [17.17 · Identity becomes an authorization decision](../17-kubernetes-internal-lifecycles/17-auth.md)
- [17.18 · An admission decision becomes a stored object](../17-kubernetes-internal-lifecycles/18-admit.md)

## Illustrated explanations

- [17.01 · From kubectl apply to Running and Ready](../17-kubernetes-internal-lifecycles/01-apply.md)
- [17.02 · The API request and durable response](../17-kubernetes-internal-lifecycles/02-api.md)
- [17.08 · Service discovery and endpoint publication](../17-kubernetes-internal-lifecycles/08-service.md)
- [17.09 · A DNS query reaches CoreDNS](../17-kubernetes-internal-lifecycles/09-dns.md)
- [17.10 · A dynamic volume is provisioned](../17-kubernetes-internal-lifecycles/10-provision.md)
- [17.11 · A volume reaches the container](../17-kubernetes-internal-lifecycles/11-mount.md)
- [17.13 · A Pod is deleted gracefully](../17-kubernetes-internal-lifecycles/13-delete.md)
- [17.15 · Node failure and replacement work](../17-kubernetes-internal-lifecycles/15-failure.md)
- [17.17 · Identity becomes an authorization decision](../17-kubernetes-internal-lifecycles/17-auth.md)
- [17.18 · An admission decision becomes a stored object](../17-kubernetes-internal-lifecycles/18-admit.md)

## Revision notes

- [17.01](../17-kubernetes-internal-lifecycles/01-apply.md) · Each arrow across a controller boundary can involve another observed record, queue and API write.
- [17.02](../17-kubernetes-internal-lifecycles/02-api.md) · The storage decision is the boundary for durable API state. A client response and a watch event are separate observations.
- [17.03](../17-kubernetes-internal-lifecycles/03-deployment.md) · A Deployment controls populations through ReplicaSets. It reports the progress it has observed so far.
- [17.04](../17-kubernetes-internal-lifecycles/04-replicas.md) · The controller reacts to a difference in active membership, regardless of how many events described it.
- [17.05](../17-kubernetes-internal-lifecycles/05-schedule.md) · Allocation in a scheduler cache reduces races. The API binding supplies the shared assignment.
- [17.06](../17-kubernetes-internal-lifecycles/06-container.md) · Image materialization, container metadata, an executing task and a ready application are four distinct outcomes.
- [17.07](../17-kubernetes-internal-lifecycles/07-network.md) · A sandbox can acquire an address before all route updates, policy or readiness decisions converge.
- [17.08](../17-kubernetes-internal-lifecycles/08-service.md) · The DNS answer identifies the Service. Endpoint state and local forwarding determine its current reachability.
- [17.09](../17-kubernetes-internal-lifecycles/09-dns.md) · A DNS query and the application request use distinct destinations, policies and timeouts.
- [17.10](../17-kubernetes-internal-lifecycles/10-provision.md) · The selected node helps choose the asset location. It does not indicate a mounted volume.
- [17.11](../17-kubernetes-internal-lifecycles/11-mount.md) · The provider, kubelet and application each observe a different stage of the same volume.
- [17.12](../17-kubernetes-internal-lifecycles/12-rollout.md) · Rolling replacement is a sequence of bounded count changes interleaved with independent readiness observations.
- [17.13](../17-kubernetes-internal-lifecycles/13-delete.md) · Design shutdown for overlapping traffic withdrawal and process termination.
- [17.14](../17-kubernetes-internal-lifecycles/14-register.md) · Discovery authenticates the destination. Bootstrap establishes the worker identity. Readiness concerns its ability to serve.
- [17.15](../17-kubernetes-internal-lifecycles/15-failure.md) · Recovery starts with uncertain evidence and ends with verified replacement capacity and safe handling of the old instance.
- [17.16](../17-kubernetes-internal-lifecycles/16-scale.md) · The recommendation uses past measurements. The next feedback arrives after placement and readiness delays.
- [17.17](../17-kubernetes-internal-lifecycles/17-auth.md) · The subject's namespace identifies the caller. The target namespace determines where a namespaced grant must apply.
- [17.18](../17-kubernetes-internal-lifecycles/18-admit.md) · Authorization permits an attempt. Admission examines the proposed result. Storage makes the result observable.

## Primary references

- [Server-Side Apply · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/server-side-apply/)
- [Deployments · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Pod Lifecycle · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Kubernetes API Concepts · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/api-concepts/)
- [Admission Control in Kubernetes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)
- [ReplicaSet · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [Controllers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/controller/)
- [Scheduling Framework · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework/)
- [Scheduler source at v1.37.0](https://github.com/kubernetes/kubernetes/blob/v1.37.0/pkg/scheduler/schedule_one.go)
- [containerd CRI architecture](https://github.com/containerd/containerd/blob/main/docs/cri/architecture.md)
- [OCI runtime lifecycle](https://github.com/opencontainers/runtime-spec/blob/main/runtime.md)
- [CNI specification](https://github.com/containernetworking/cni/blob/main/SPEC.md)
- [Container Runtime Interface (CRI) · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/cri/)
- [Service · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/service/)
- [EndpointSlices · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/endpoint-slices/)
- [DNS for Services and Pods · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [CoreDNS · Kubernetes discovery plugin](https://coredns.io/plugins/kubernetes/)
- [Storage Classes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/storage-classes/)
- [CSI specification](https://github.com/container-storage-interface/spec/blob/master/spec.md)
- [Persistent Volumes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Liveness, Readiness, and Startup Probes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/probes/)
- [TLS bootstrapping · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/kubelet-tls-bootstrapping/)
- [Nodes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/nodes/)
- [Implementation details · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/setup-tools/kubeadm/implementation-details/)
- [Taints and Tolerations · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)
- [StatefulSets · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [Horizontal Pod Autoscaling · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)
- [Resource metrics pipeline · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/)
- [Authenticating · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/authentication/)
- [Authorization · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/authorization/)
- [Using RBAC Authorization · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Dynamic Admission Control · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/)
- [Validating Admission Policy · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/)

---

[Complete revision index](../revision-notes/README.md)
