# 07 · Networking and traffic

[Guide](../README.md) · [Syllabus](../SYLLABUS.md) · [Glossary](../GLOSSARY.md) · [Objective map](../COVERAGE-MATRIX.md)

Trace a packet from one namespace to another and a request from a public name to a ready backend. Separate discovery, packet forwarding and access policy.

**Useful background** · Pod lifecycle, labels, node components

## Chapter index

- [07.01 · Network namespaces, veth and routes](../07-kubernetes-networking/01-linux.md)
- [07.02 · Pod connectivity, CNI and IP allocation](../07-kubernetes-networking/02-cni.md)
- [07.03 · Overlays, underlays, Calico and Cilium](../07-kubernetes-networking/03-routing.md)
- [07.04 · Services, selectors and EndpointSlices](../07-kubernetes-networking/04-services.md)
- [07.05 · ClusterIP, NodePort and LoadBalancer](../07-kubernetes-networking/05-exposure.md)
- [07.06 · Packet translation, kube-proxy and eBPF](../07-kubernetes-networking/06-proxy.md)
- [07.07 · CoreDNS, headless discovery and ExternalName](../07-kubernetes-networking/07-dns.md)
- [07.08 · NetworkPolicy and bidirectional permission](../07-kubernetes-networking/08-policies.md)
- [07.09 · Ingress resources and controllers](../07-kubernetes-networking/09-ingress.md)
- [07.10 · Gateway API listeners, routes and cross-namespace trust](../07-kubernetes-networking/10-gateway.md)

## Illustrated explanations

- [07.02 · Pod connectivity, CNI and IP allocation](../07-kubernetes-networking/02-cni.md)
- [07.10 · Gateway API listeners, routes and cross-namespace trust](../07-kubernetes-networking/10-gateway.md)

## Revision notes

- [07.01](../07-kubernetes-networking/01-linux.md) · Namespace boundaries determine which interfaces, sockets and routes a process sees.
- [07.02](../07-kubernetes-networking/02-cni.md) · CNI connects a sandbox. Service backend selection and DNS resolution are additional mechanisms.
- [07.03](../07-kubernetes-networking/03-routing.md) · An overlay adds a transport envelope. Native routing asks the network to carry the relevant prefixes.
- [07.04](../07-kubernetes-networking/04-services.md) · Read the client port, the resolved endpoint port and actual listener as three separate facts.
- [07.05](../07-kubernetes-networking/05-exposure.md) · Choose the entry point, then identify the implementation that forwards from it to a backend.
- [07.06](../07-kubernetes-networking/06-proxy.md) · Backend decisions usually apply to a flow or socket. Equal replica counts do not guarantee equal request rates.
- [07.07](../07-kubernetes-networking/07-dns.md) · Name resolution proves that a record was returned. Backend readiness must be established separately.
- [07.08](../07-kubernetes-networking/08-policies.md) · For each new connection, compute the union on each isolated side and require both sides to permit it.
- [07.09](../07-kubernetes-networking/09-ingress.md) · An Ingress resource expresses HTTP intent. A matching controller and a reachable proxy implement it.
- [07.10](../07-kubernetes-networking/10-gateway.md) · Read attachment, reference resolution, programming and backend health in that order.

## Primary references

- [network_namespaces(7) - Linux manual page](https://man7.org/linux/man-pages/man7/network_namespaces.7.html)
- [veth(4) - Linux manual page](https://man7.org/linux/man-pages/man4/veth.4.html)
- [Ethernet Bridging · The Linux Kernel  documentation](https://docs.kernel.org/networking/bridge.html)
- [Services, Load Balancing, and Networking · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/)
- [CNI specification](https://github.com/containernetworking/cni/blob/main/SPEC.md)
- [Network Plugins · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/)
- [Determine best networking option · Calico Documentation](https://docs.tigera.io/calico/latest/networking/determine-best-networking)
- [Routing · Cilium 1.20.6 documentation](https://docs.cilium.io/en/stable/network/concepts/routing/)
- [Kubernetes Without kube-proxy · Cilium 1.20.6 documentation](https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/)
- [Service · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/service/)
- [EndpointSlices · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/endpoint-slices/)
- [Virtual IPs and Service Proxies · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/networking/virtual-ips/)
- [DNS for Services and Pods · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [CoreDNS · Kubernetes discovery plugin](https://coredns.io/plugins/kubernetes/)
- [Network Policies · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Ingress · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/ingress/)
- [API Overview · Gateway API](https://gateway-api.sigs.k8s.io/docs/concepts/api-overview/)
- [ReferenceGrant · Gateway API](https://gateway-api.sigs.k8s.io/reference/api-types/referencegrant/)
- [Troubleshooting and Status · Gateway API](https://gateway-api.sigs.k8s.io/docs/concepts/troubleshooting/)
- [Gateway API · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/gateway/)

---

**Continue** · [08 · Storage and data lifetime](../08-kubernetes-storage/README.md)
