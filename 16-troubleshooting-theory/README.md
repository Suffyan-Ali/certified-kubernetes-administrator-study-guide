# 16 · Troubleshooting theory

[Guide](../README.md) · [Syllabus](../SYLLABUS.md) · [Glossary](../GLOSSARY.md) · [Objective map](../COVERAGE-MATRIX.md)

Compare competing explanations for the same symptom. Identify the last transition known to have succeeded and the component responsible for the next one.

**Useful background** · Modules 01–15, especially the API path, conditions and signal sources

## Chapter index

- [16.01 · Pending after a successful submission](../16-troubleshooting-theory/01-pending.md)
- [16.02 · No feasible node for a large Pod](../16-troubleshooting-theory/02-scheduling.md)
- [16.03 · ErrImagePull and the first failed request](../16-troubleshooting-theory/03-pull.md)
- [16.04 · ImagePullBackOff and delayed recovery](../16-troubleshooting-theory/04-backoff.md)
- [16.05 · ContainerCreating without a process](../16-troubleshooting-theory/05-creating.md)
- [16.06 · CrashLoopBackOff and repeated exits](../16-troubleshooting-theory/06-crash.md)
- [16.07 · OOMKilled despite spare node memory](../16-troubleshooting-theory/07-oom.md)
- [16.08 · A Pod stays Terminating](../16-troubleshooting-theory/08-terminating.md)
- [16.09 · A node reports NotReady](../16-troubleshooting-theory/09-notready.md)
- [16.10 · Pressure eviction and local disk exhaustion](../16-troubleshooting-theory/10-pressure.md)
- [16.11 · A kubelet stops reporting](../16-troubleshooting-theory/11-kubelet.md)
- [16.12 · The runtime cannot create a sandbox](../16-troubleshooting-theory/12-runtime.md)
- [16.13 · DNS fails for one workload](../16-troubleshooting-theory/13-dns.md)
- [16.14 · Service connections fail intermittently](../16-troubleshooting-theory/14-service.md)
- [16.15 · Ingress returns an unexpected response](../16-troubleshooting-theory/15-ingress.md)
- [16.16 · A policy change isolates clients](../16-troubleshooting-theory/16-policy.md)
- [16.17 · A Gateway route is accepted but fails](../16-troubleshooting-theory/17-gateway.md)
- [16.18 · A claim remains unbound](../16-troubleshooting-theory/18-binding.md)
- [16.19 · A bound volume cannot mount](../16-troubleshooting-theory/19-mount.md)
- [16.20 · Certificate expiry across different paths](../16-troubleshooting-theory/20-tls.md)
- [16.21 · A client cannot establish identity](../16-troubleshooting-theory/21-authentication.md)
- [16.22 · A recognized user receives a denial](../16-troubleshooting-theory/22-authorization.md)
- [16.23 · The API responds but changes stall](../16-troubleshooting-theory/23-control.md)
- [16.24 · etcd loses progress](../16-troubleshooting-theory/24-etcd.md)
- [16.25 · A cluster upgrade stalls partway](../16-troubleshooting-theory/25-upgrade.md)

## Illustrated explanations

- [16.01 · Pending after a successful submission](../16-troubleshooting-theory/01-pending.md)

## Revision notes

- [16.01](../16-troubleshooting-theory/01-pending.md) · Locate the resource and last accepted transition before interpreting the displayed phase.
- [16.02](../16-troubleshooting-theory/02-scheduling.md) · Cluster totals hide fragmentation. Evaluate all hard conditions on each candidate.
- [16.03](../16-troubleshooting-theory/03-pull.md) · ErrImagePull describes the failed retrieval attempt. The runtime's underlying reason carries the diagnosis.
- [16.04](../16-troubleshooting-theory/04-backoff.md) · Use the timestamp and reason of the most recent actual attempt to interpret a backoff state.
- [16.05](../16-troubleshooting-theory/05-creating.md) · During creation, identify the earliest missing prerequisite before expecting application logs.
- [16.06](../16-troubleshooting-theory/06-crash.md) · Backoff explains the waiting interval. The previous exit explains why a restart was needed.
- [16.07](../16-troubleshooting-theory/07-oom.md) · Compare the killed process's accounting boundary with the sampling interval and the node's condition.
- [16.08](../16-troubleshooting-theory/08-terminating.md) · Treat deletion intent, workload termination and confirmed cleanup as separate facts.
- [16.09](../16-troubleshooting-theory/09-notready.md) · Ready false and missing heartbeats describe different kinds of evidence.
- [16.10](../16-troubleshooting-theory/10-pressure.md) · Identify which signal crossed which threshold on which file system or resource boundary.
- [16.11](../16-troubleshooting-theory/11-kubelet.md) · An unchanging Lease identifies lost reporting. It cannot by itself prove that local processes stopped.
- [16.12](../16-troubleshooting-theory/12-runtime.md) · Separate failure to reach CRI from a failure returned by a reachable runtime.
- [16.13](../16-troubleshooting-theory/13-dns.md) · Separate how the client formed a name, whether it received a DNS reply and what happened after that reply.
- [16.14](../16-troubleshooting-theory/14-service.md) · Correlate failures with a destination, a source node and a period of change.
- [16.15](../16-troubleshooting-theory/15-ingress.md) · Identify who generated the HTTP response before changing route or backend assumptions.
- [16.16](../16-troubleshooting-theory/16-policy.md) · An allowed request must satisfy every isolated side of the actual network flow.
- [16.17](../16-troubleshooting-theory/17-gateway.md) · Read conditions against their parent and generation, then follow the individual backend reference.
- [16.18](../16-troubleshooting-theory/18-binding.md) · Interpret Pending relative to the class binding mode and the consumer's feasible topology.
- [16.19](../16-troubleshooting-theory/19-mount.md) · Bound, attached, mounted and writable are four separate storage assertions.
- [16.20](../16-troubleshooting-theory/20-tls.md) · Locate the TLS peers and active trust material before attributing the error to expiry.
- [16.21](../16-troubleshooting-theory/21-authentication.md) · Establish which identity, if any, the server accepted before reasoning about grants.
- [16.22](../16-troubleshooting-theory/22-authorization.md) · Compare the denied operation with the exact granted action, including its subresource.
- [16.23](../16-troubleshooting-theory/23-control.md) · Follow the ownership chain until the expected record or state transition is absent.
- [16.24](../16-troubleshooting-theory/24-etcd.md) · Determine whether the store lacks a majority, lacks timely progress or refuses writes for another reason.
- [16.25](../16-troubleshooting-theory/25-upgrade.md) · Treat an upgrade as a sequence of mixed states. Each state must remain compatible and recoverable.

## Primary references

- [Pod Lifecycle · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Kubernetes Scheduler · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/)
- [Persistent Volumes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Troubleshooting Clusters · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/debug/debug-cluster/)
- [Pod Topology Spread Constraints · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)
- [Resource Management for Pods and Containers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Images · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/containers/images/)
- [Network Plugins · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/)
- [Introduction - Kubernetes CSI Developer Documentation](https://kubernetes-csi.github.io/docs/)
- [Logging Architecture · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/cluster-administration/logging/)
- [Liveness, Readiness, and Startup Probes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/probes/)
- [Node-pressure Eviction · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/)
- [Finalizers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/working-with-objects/finalizers/)
- [Nodes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/nodes/)
- [Leases · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/leases/)
- [TLS bootstrapping · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/kubelet-tls-bootstrapping/)
- [Container Runtime Interface (CRI) · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/cri/)
- [containerd CRI architecture](https://github.com/containerd/containerd/blob/main/docs/cri/architecture.md)
- [Debugging DNS Resolution · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/)
- [CoreDNS · Kubernetes discovery plugin](https://coredns.io/plugins/kubernetes/)
- [Debug Services · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/debug/debug-application/debug-service/)
- [EndpointSlices · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/endpoint-slices/)
- [Virtual IPs and Service Proxies · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/networking/virtual-ips/)
- [Ingress · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/ingress/)
- [Network Policies · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/network-policies/)
- [DNS for Services and Pods · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [Troubleshooting and Status · Gateway API](https://gateway-api.sigs.k8s.io/docs/concepts/troubleshooting/)
- [ReferenceGrant · Gateway API](https://gateway-api.sigs.k8s.io/reference/api-types/referencegrant/)
- [Storage Classes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/storage-classes/)
- [CSI specification](https://github.com/container-storage-interface/spec/blob/master/spec.md)
- [Certificate Management with kubeadm · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/)
- [PKI certificates and requirements · Kubernetes](https://v1-37.docs.kubernetes.io/docs/setup/best-practices/certificates/)
- [Authenticating · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/authentication/)
- [Service Accounts · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/security/service-accounts/)
- [Authorization · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/authorization/)
- [Using RBAC Authorization · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Admission Control in Kubernetes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)
- [Kubernetes Components · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/components/)
- [Kubernetes API health endpoints · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/health-checks/)
- [Maintenance · etcd](https://etcd.io/docs/v3.6/op-guide/maintenance/)
- [Disaster recovery · etcd](https://etcd.io/docs/v3.6/op-guide/recovery/)
- [etcd Raft library](https://github.com/etcd-io/raft)
- [Upgrading kubeadm clusters · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/)
- [Version Skew Policy · Kubernetes](https://kubernetes.io/releases/version-skew-policy/)

---

**Continue** · [17 · Internal lifecycles](../17-kubernetes-internal-lifecycles/README.md)
