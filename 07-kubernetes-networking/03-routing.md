# 07.03 · Overlays, underlays, Calico and Cilium

[07 · Networking and traffic](../07-kubernetes-networking/README.md) · [Objective links · N1](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

The underlay is the network between hosts. An overlay carries a logical network across that infrastructure. The choice changes what intermediate routers must know and where operators should look when packets disappear.

## Encapsulation and packet size

In a VXLAN example the inner packet still targets the remote Pod. An outer packet targets a tunnel endpoint on the remote node. The underlay only needs a suitable host path. Headers consume space inside the maximum transmission unit, or MTU. Small requests can pass while larger responses stall when the effective MTU or path discovery is wrong.

## Native routing and Calico

In a routed fabric the network knows Pod prefixes or has a next hop for them. BGP can distribute that reachability between routers. Calico can use native routing and can also encapsulate using IP-in-IP or VXLAN, depending on design. A policy rule and an advertised route address different questions. Permission does not supply a missing path.

## Cilium and the forwarding implementation

Cilium supports tunneling and native routing. Its eBPF programs can implement policy and Service handling at kernel hooks. The routing mode and the choice to replace kube-proxy are separate decisions. A comparison between clusters must identify the actual mode, address pools, upstream routes and enforcement location before interpreting packet behavior.

## A directional failure

A remote worker may have a route back to the source network while the source lacks a route to the remote prefix. A tunnel port can also be blocked in one direction by an underlay control. Local same-node communication therefore establishes little about cross-node connectivity. Source node, destination node, protocol and packet size distinguish several otherwise similar failures.

## Remember

An overlay adds a transport envelope. Native routing asks the network to carry the relevant prefixes.

## Related explanations

- [07.02 · Pod connectivity, CNI and IP allocation](../07-kubernetes-networking/02-cni.md)
- [16.12 · The runtime cannot create a sandbox](../16-troubleshooting-theory/12-runtime.md)
- [17.07 · Network setup for a new sandbox](../17-kubernetes-internal-lifecycles/07-network.md)

## Primary references

- [Determine best networking option · Calico Documentation](https://docs.tigera.io/calico/latest/networking/determine-best-networking)
- [Routing · Cilium 1.20.6 documentation](https://docs.cilium.io/en/stable/network/concepts/routing/)
- [Kubernetes Without kube-proxy · Cilium 1.20.6 documentation](https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/)

---

**Previous** · [07.02 · Pod connectivity, CNI and IP allocation](../07-kubernetes-networking/02-cni.md)

**Next** · [07.04 · Services, selectors and EndpointSlices](../07-kubernetes-networking/04-services.md)
