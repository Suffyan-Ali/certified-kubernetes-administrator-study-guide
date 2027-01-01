# 07.06 · Packet translation, kube-proxy and eBPF

[07 · Networking and traffic](../07-kubernetes-networking/README.md) · [Objective links · N3](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A Service address is a stable abstraction. Different implementations translate it into a concrete destination. Kube-proxy normally observes Services and EndpointSlices, then updates node-local state. It need not copy each application packet through a user-space loop.

## iptables and connection tracking

In iptables mode, kernel netfilter rules match a Service IP, protocol and port. A selected endpoint becomes the destination through destination network address translation. Connection tracking remembers the translation so return packets make sense to the client. Source translation may also be needed for some paths. A long-lived HTTP/2 connection can concentrate many requests on one replica.

## IPVS and nftables

IPVS uses kernel virtual service tables plus supporting rules. Its semantics did not match every Kubernetes Service edge case. This kube-proxy mode is deprecated since v1.35 and still described in v1.37. The newer Linux nftables mode uses kernel sets and maps for efficient updates. It requires compatible kernel, userspace and network integration. Host firewall behavior can differ between backends.

## eBPF alternatives

eBPF allows verified programs to run at selected kernel hooks and consult maps. A Cilium deployment can replace Service handling at a socket or packet hook. In a socket-based design the application can already be connected to the chosen backend before a normal packet capture point. Missing iptables rules are then expected. Always interpret evidence in the active design.

## Remember

Backend decisions usually apply to a flow or socket. Equal replica counts do not guarantee equal request rates.

## Related explanations

- [07.04 · Services, selectors and EndpointSlices](../07-kubernetes-networking/04-services.md)
- [16.14 · Service connections fail intermittently](../16-troubleshooting-theory/14-service.md)
- [17.08 · Service discovery and endpoint publication](../17-kubernetes-internal-lifecycles/08-service.md)

## Primary references

- [Virtual IPs and Service Proxies · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/networking/virtual-ips/)
- [Kubernetes Without kube-proxy · Cilium 1.20.6 documentation](https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/)

---

**Previous** · [07.05 · ClusterIP, NodePort and LoadBalancer](../07-kubernetes-networking/05-exposure.md)

**Next** · [07.07 · CoreDNS, headless discovery and ExternalName](../07-kubernetes-networking/07-dns.md)
