# 02 · Cluster architecture

[Guide](../README.md) · [Syllabus](../SYLLABUS.md) · [Glossary](../GLOSSARY.md) · [Objective map](../COVERAGE-MATRIX.md)

Separate the components that decide what should happen from the ones that actually run and connect programs. Identify which path an outage interrupts.

**Useful background** · Objects, labels, asynchronous control loops

## Chapter index

- [02.01 · Control plane and worker responsibilities](../02-kubernetes-architecture/01-cluster.md)
- [02.02 · The API server and its durable store](../02-kubernetes-architecture/02-state.md)
- [02.03 · Controller managers and cloud integration](../02-kubernetes-architecture/03-controllers.md)
- [02.04 · The scheduler and the kubelet](../02-kubernetes-architecture/04-placement.md)
- [02.05 · Data paths, proxies and availability](../02-kubernetes-architecture/05-paths.md)

## Illustrated explanations

- [02.01 · Control plane and worker responsibilities](../02-kubernetes-architecture/01-cluster.md)
- [02.02 · The API server and its durable store](../02-kubernetes-architecture/02-state.md)
- [02.04 · The scheduler and the kubelet](../02-kubernetes-architecture/04-placement.md)

## Revision notes

- [02.01](../02-kubernetes-architecture/01-cluster.md) · Separate the path that changes a decision from the path that carries the resulting traffic.
- [02.02](../02-kubernetes-architecture/02-state.md) · API availability, storage availability and application availability can diverge.
- [02.03](../02-kubernetes-architecture/03-controllers.md) · Find the controller responsible for the missing child record or external resource.
- [02.04](../02-kubernetes-architecture/04-placement.md) · The binding is the boundary between selecting a machine and preparing the Pod on it.
- [02.05](../02-kubernetes-architecture/05-paths.md) · Test each direction conceptually. A working heartbeat does not prove the reverse connection works.

## Primary references

- [Kubernetes Components · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/components/)
- [Communication between Nodes and the Control Plane · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/control-plane-node-communication/)
- [Operating etcd clusters for Kubernetes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/)
- [Kubernetes API Concepts · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/api-concepts/)
- [Controllers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/controller/)
- [Cloud Controller Manager · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/cloud-controller/)
- [Leases · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/leases/)
- [Kubernetes Scheduler · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/)
- [Nodes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/nodes/)
- [Container Runtime Interface (CRI) · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/cri/)
- [Virtual IPs and Service Proxies · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/networking/virtual-ips/)
- [Options for Highly Available Topology · Kubernetes](https://v1-37.docs.kubernetes.io/docs/setup/production-environment/tools/kubeadm/ha-topology/)

---

**Continue** · [03 · API server and API internals](../03-api-server-and-api-internals/README.md)
