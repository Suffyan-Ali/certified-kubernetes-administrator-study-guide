# 07.05 · ClusterIP, NodePort and LoadBalancer

[07 · Networking and traffic](../07-kubernetes-networking/README.md) · [Objective links · N3](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A Service type determines how clients reach its logical destination. The type also influences which supporting controller or infrastructure resources are required. Several types build on the same underlying endpoint set.

## ClusterIP

A normal internal Service receives a virtual IP from the Service address range. Clients connect to that address and a Service port. Local data-plane rules choose an eligible destination. The IP need not belong to a listening process. A connection generally stays with its selected backend through connection tracking or an equivalent implementation.

## NodePort

A NodePort adds a port on eligible node addresses. A request to a node with no local replica can still reach a remote backend under the Cluster traffic policy. With externalTrafficPolicy Local only nodes with eligible local backends normally serve that external traffic. This can preserve source IP and reduce extra hops but uneven placement can skew load.

## LoadBalancer

A controller can provision an external address and health checks. Some providers forward to node ports. Others route directly to Pod targets. NodePort allocation can be disabled when the implementation supports it. A pending external address can mean missing integration, provider quota or unsuccessful provisioning despite working internal service. A public address also requires a deliberate exposure policy.

## Internal and external locality

Internal traffic policy can constrain traffic originating within the cluster. External traffic policy governs the supported external entry paths. A Local policy can leave a node without an eligible destination even though the Service has healthy endpoints elsewhere. A softer preference for locality has a different failure trade-off because it can allow remote fallback.

## Remember

Choose the entry point, then identify the implementation that forwards from it to a backend.

## Related explanations

- [02.03 · Controller managers and cloud integration](../02-kubernetes-architecture/03-controllers.md)
- [06.05 · Deployments and rollout arithmetic](../06-kubernetes-workloads/05-deployments.md)
- [13.02 · Controller design and the Operator pattern](../13-kubernetes-extensibility/02-operators.md)

## Primary references

- [Service · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/service/)
- [Virtual IPs and Service Proxies · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/networking/virtual-ips/)

---

**Previous** · [07.04 · Services, selectors and EndpointSlices](../07-kubernetes-networking/04-services.md)

**Next** · [07.06 · Packet translation, kube-proxy and eBPF](../07-kubernetes-networking/06-proxy.md)
