# 12 · Cluster administration and resilience

[Guide](../README.md) · [Syllabus](../SYLLABUS.md) · [Glossary](../GLOSSARY.md) · [Objective map](../COVERAGE-MATRIX.md)

Understand the dependencies behind a new control plane, a changing fleet and a safe recovery. Each section explains the mechanism without a build procedure.

**Useful background** · Trust, quorum, networking and controllers

## Chapter index

- [12.01 · Infrastructure readiness and cluster boundaries](../12-cluster-administration/01-foundation.md)
- [12.02 · kubeadm and the bootstrap dependency chain](../12-cluster-administration/02-bootstrap.md)
- [12.03 · Node registration, health and maintenance](../12-cluster-administration/03-nodes.md)
- [12.04 · Highly available endpoints and etcd topologies](../12-cluster-administration/04-ha.md)
- [12.05 · Certificate lifecycle and cluster recovery](../12-cluster-administration/05-recovery.md)
- [12.06 · Upgrades, compatibility and version skew](../12-cluster-administration/06-upgrades.md)

## Illustrated explanations

- [12.04 · Highly available endpoints and etcd topologies](../12-cluster-administration/04-ha.md)

## Revision notes

- [12.01](../12-cluster-administration/01-foundation.md) · Many apparent Kubernetes failures originate in a prerequisite shared by several components.
- [12.02](../12-cluster-administration/02-bootstrap.md) · Local static manifests let core components start before the API can manage ordinary workloads.
- [12.03](../12-cluster-administration/03-nodes.md) · Schedulability, node health and successful evacuation are three independent properties.
- [12.04](../12-cluster-administration/04-ha.md) · Availability is the intersection of endpoint reachability, serving replicas and durable quorum.
- [12.05](../12-cluster-administration/05-recovery.md) · Protect the trust chain and real application data along with the record of intended state.
- [12.06](../12-cluster-administration/06-upgrades.md) · Plan around the intersection of supported versions and the behavior of all integrations.

## Primary references

- [Installing kubeadm · Kubernetes](https://v1-37.docs.kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
- [Container Runtimes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Network Plugins · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/)
- [Ports and Protocols · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/networking/ports-and-protocols/)
- [Implementation details · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/setup-tools/kubeadm/implementation-details/)
- [TLS bootstrapping · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/kubelet-tls-bootstrapping/)
- [Create static Pods · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/configure-pod-container/static-pod/)
- [kubeadm Configuration (v1beta4) · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/config-api/kubeadm-config.v1beta4/)
- [Nodes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/nodes/)
- [Safely Drain a Node · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/)
- [Leases · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/leases/)
- [Options for Highly Available Topology · Kubernetes](https://v1-37.docs.kubernetes.io/docs/setup/production-environment/tools/kubeadm/ha-topology/)
- [Operating etcd clusters for Kubernetes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/)
- [Certificate Management with kubeadm · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/)
- [PKI certificates and requirements · Kubernetes](https://v1-37.docs.kubernetes.io/docs/setup/best-practices/certificates/)
- [Disaster recovery · etcd](https://etcd.io/docs/v3.6/op-guide/recovery/)
- [Upgrading kubeadm clusters · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/)
- [Version Skew Policy · Kubernetes](https://kubernetes.io/releases/version-skew-policy/)
- [Deprecated API Migration Guide · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/deprecation-guide/)

---

**Continue** · [13 · Extending Kubernetes](../13-kubernetes-extensibility/README.md)
