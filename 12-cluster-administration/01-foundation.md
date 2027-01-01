# 12.01 · Infrastructure readiness and cluster boundaries

[12 · Cluster administration and resilience](../12-cluster-administration/README.md) · [Objective links · A2](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Cluster provisioning begins with a set of infrastructure agreements. A control plane needs a reachable identity and durable state. Workers need compatible operating systems, runtime services, address space and routes. A provisioning tool cannot infer the right failure domains or application recovery objectives.

## Host identity and kernel resources

Distinct machine identities and predictable node names prevent two systems from competing for one Node object. Kubelet and runtime need compatible cgroup management so both agree on resource ownership. A Linux host managed by systemd commonly uses the systemd cgroup driver. Kubelet normally rejects active swap by default. Deliberate swap support has separate configuration and operating-system requirements.

## Network planning

The API endpoint must resolve and be reachable from every intended component. Node addresses, Pod pools and the Service range must be planned to avoid ambiguous routing. The network implementation must support the chosen Pod addressing and MTU. The API path, node agent path, etcd peer connections and application traffic have different trust and firewall boundaries.

## Availability dependencies

A saturated disk can delay Raft. Clock errors can invalidate TLS. An unavailable registry can strand new nodes while old workloads continue from cache. Reliable time, low-latency storage, sufficient allocatable capacity and supported runtime interfaces are part of cluster design. A production plan also identifies who owns DNS, the load balancer and key recovery.

## Network and credential boundaries

In conventional defaults, the main secure API listener uses TCP 6443. etcd commonly separates client traffic on 2379 from peer traffic on 2380. Kubelet commonly exposes its authenticated API on 10250. These defaults describe different trusted relationships. External API reachability should never imply external access to store peers or every node agent. Managed services may hide these paths.

## Remember

Many apparent Kubernetes failures originate in a prerequisite shared by several components.

## Related explanations

- [14.05 · Kubelet, CRI and containerd](../14-linux-and-container-internals/05-runtime.md)
- [16.09 · A node reports NotReady](../16-troubleshooting-theory/09-notready.md)

## Primary references

- [Installing kubeadm · Kubernetes](https://v1-37.docs.kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
- [Container Runtimes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Network Plugins · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/)
- [Ports and Protocols · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/networking/ports-and-protocols/)

---

**Previous** · [11.05 · Vertical adjustment and node capacity](../11-resource-management/05-capacity.md)

**Next** · [12.02 · kubeadm and the bootstrap dependency chain](../12-cluster-administration/02-bootstrap.md)
