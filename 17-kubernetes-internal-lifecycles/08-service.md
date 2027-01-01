# 17.08 · Service discovery and endpoint publication

[17 · Internal lifecycles](../17-kubernetes-internal-lifecycles/README.md) · [Objective links · N3](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A Deployment already has ready Pods when a team creates a matching ClusterIP Service. Service discovery has a publication path and a consumption path. Neither requires the application to register itself with a central load balancer.

## 1. Allocate the contract

The API assigns an available virtual IP under ordinary automatic allocation. The Service records how callers address it and how to select Pods. A controller observes both Service and Pod state. It resolves target ports and writes EndpointSlices with endpoint conditions.

## 2. Independent consumers

CoreDNS learns the Service name and address through Kubernetes watches. Kube-proxy or a replacement observes the Service and endpoint data and updates local forwarding. There is no common transaction joining these two consumers. The name can resolve before any endpoint accepts traffic.

## 3. Use the destination

A client resolves the name and opens a connection to the Service port. The data plane selects an eligible destination and forwards toward its Pod address and resolved target port. When a replica changes readiness, updated slices and local rules affect subsequent decisions. Existing connections may outlive an update.

## Mechanism diagram

```mermaid
flowchart TD
 P["Pod state"] --> E["EndpointSlice controller"]
 S["Service selector"] --> E
 E --> W["EndpointSlices"]
 S --> K["Service implementation"]
 W --> K
 S --> D["CoreDNS record for ClusterIP"]
 D -->|"Name response"| A["Client"]
 A -->|"Connection to virtual IP"| F["Local forwarding state"]
 K -->|"Programs"| F
 F --> B["Eligible backend"]
```

## Remember

The DNS answer identifies the Service. Endpoint state and local forwarding determine its current reachability.

## Related explanations

- [07.04 · Services, selectors and EndpointSlices](../07-kubernetes-networking/04-services.md)
- [07.06 · Packet translation, kube-proxy and eBPF](../07-kubernetes-networking/06-proxy.md)
- [16.14 · Service connections fail intermittently](../16-troubleshooting-theory/14-service.md)

## Primary references

- [Service · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/service/)
- [EndpointSlices · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/endpoint-slices/)

---

**Previous** · [17.07 · Network setup for a new sandbox](../17-kubernetes-internal-lifecycles/07-network.md)

**Next** · [17.09 · A DNS query reaches CoreDNS](../17-kubernetes-internal-lifecycles/09-dns.md)
