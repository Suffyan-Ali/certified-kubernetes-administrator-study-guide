# 16.14 · Service connections fail intermittently

[16 · Troubleshooting theory](../16-troubleshooting-theory/README.md) · [Objective links · T5](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A Service name resolves and most requests succeed. Some new connections time out. A stable virtual address hides a changing collection of targets.

## Backend consistency

One revision may expose a different target port, bind only to loopback or announce readiness before a dependency is usable. A selector matching both a live deployment and a preview can mix incompatible backends. EndpointSlice addresses, port resolution, conditions and revision identity reveal whether failures follow a destination.

## Location and time

Failures following a source node can indicate stale forwarding state, a missing cross-node route or policy. Failures only during scale-down can reflect stale endpoints or connection tracking. A long-lived connection may keep selecting an old backend when new connections succeed.

## Different network paths

A direct Pod address bypasses part of Service selection. If all backend paths work but the virtual address fails from one location, the corresponding Service implementation and local traffic policy deserve attention. The answer can differ between kube-proxy and an eBPF replacement.

## Remember

Correlate failures with a destination, a source node and a period of change.

## Related explanations

- [07.04 · Services, selectors and EndpointSlices](../07-kubernetes-networking/04-services.md)
- [07.06 · Packet translation, kube-proxy and eBPF](../07-kubernetes-networking/06-proxy.md)
- [17.08 · Service discovery and endpoint publication](../17-kubernetes-internal-lifecycles/08-service.md)

## Primary references

- [Debug Services · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/debug/debug-application/debug-service/)
- [EndpointSlices · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/endpoint-slices/)
- [Virtual IPs and Service Proxies · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/networking/virtual-ips/)

---

**Previous** · [16.13 · DNS fails for one workload](../16-troubleshooting-theory/13-dns.md)

**Next** · [16.15 · Ingress returns an unexpected response](../16-troubleshooting-theory/15-ingress.md)
