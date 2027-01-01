# 07.01 · Network namespaces, veth and routes

[07 · Networking and traffic](../07-kubernetes-networking/README.md) · [Objective links · N1](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Linux gives each network namespace its own view of devices, addresses, routes and sockets. Containers in an ordinary Pod share one such view. They can reach one another on localhost and can collide if both try to bind the same address and port.

## Crossing a namespace

A virtual Ethernet pair behaves like two connected interfaces. A frame sent through one end arrives at the other. A common design places one end in the Pod namespace and keeps its peer on the host. Other implementations can use different devices. A host-networked Pod shares the node network namespace and changes port and exposure assumptions.

## Switching and routing

An Ethernet bridge learns which link leads to a hardware address and forwards frames at layer two. A router compares a destination IP with prefixes and chooses a next hop at layer three. A routed design can connect each Pod with host routes and no central bridge. The return path also needs to know how to reach the source.

## Two listeners on one machine

Two Pods can each use port 8080 because their IP contexts differ. Two ordinary containers in the same Pod usually share the same port space. A server listening only on the Pod's loopback address can pass a local check and still reject traffic to the Pod IP.

## The route and the neighbor

A route lookup identifies an outgoing interface and a next hop. On a conventional Ethernet network, IPv4 ARP or IPv6 neighbor discovery resolves an on-link next hop to a link-layer destination. The next hop can be a router even when the final IP belongs to a remote Pod. A valid route with broken neighbor reachability can still lose the first packet.

## Remember

Namespace boundaries determine which interfaces, sockets and routes a process sees.

## Related explanations

- [14.02 · Namespaces, cgroups and container isolation](../14-linux-and-container-internals/02-isolation.md)
- [17.07 · Network setup for a new sandbox](../17-kubernetes-internal-lifecycles/07-network.md)

## Primary references

- [network_namespaces(7) - Linux manual page](https://man7.org/linux/man-pages/man7/network_namespaces.7.html)
- [veth(4) - Linux manual page](https://man7.org/linux/man-pages/man4/veth.4.html)
- [Ethernet Bridging · The Linux Kernel  documentation](https://docs.kernel.org/networking/bridge.html)
- [Services, Load Balancing, and Networking · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/)

---

**Previous** · [06.10 · Voluntary disruption and availability budgets](../06-kubernetes-workloads/10-budgets.md)

**Next** · [07.02 · Pod connectivity, CNI and IP allocation](../07-kubernetes-networking/02-cni.md)
