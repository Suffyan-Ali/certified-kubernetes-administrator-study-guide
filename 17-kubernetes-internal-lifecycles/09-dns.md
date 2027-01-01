# 17.09 · A DNS query reaches CoreDNS

[17 · Internal lifecycles](../17-kubernetes-internal-lifecycles/README.md) · [Objective links · N6](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A process in namespace shop asks for ledger. Assume ordinary ClusterFirst DNS behavior, a CoreDNS-backed cluster resolver, a default-style cluster domain and a normal Service in the same namespace.

## 1. Construct the question

A client library may consult local caches and host sources first. Resolver search entries can expand ledger to ledger.shop.svc.cluster.local. It sends an address query to the configured resolver, commonly over UDP with TCP available when needed. A node-local DNS cache can answer or forward the request.

## 2. Resolve from observed state

The DNS Service data plane can select a CoreDNS instance. Its Kubernetes plugin answers from observed Service and EndpointSlice data as appropriate. A normal Service yields a virtual address. A headless record may return multiple endpoints. A name outside configured cluster zones may be forwarded to another resolver.

## 3. Return and connect

The answer carries a cache lifetime. The application chooses an address and opens its own connection. Negative caching can delay visibility of newly available records. Failure at the later TCP or TLS stage does not invalidate an earlier correct DNS answer.

## Mechanism diagram

```mermaid
sequenceDiagram
 participant A as Application
 participant R as Resolver
 participant C as CoreDNS
 participant U as Upstream DNS
 A->>R: Resolve a name
 R->>R: Apply cache and search rules
 R->>C: Send query through DNS path
 alt Cluster zone
 C->>C: Consult watched records
 else Forwarded zone
 C->>U: Ask upstream
 U-->>C: Answer or error
 end
 C-->>R: DNS result and cache lifetime
 R-->>A: Addresses or lookup error
```

## Remember

A DNS query and the application request use distinct destinations, policies and timeouts.

## Related explanations

- [07.07 · CoreDNS, headless discovery and ExternalName](../07-kubernetes-networking/07-dns.md)
- [16.13 · DNS fails for one workload](../16-troubleshooting-theory/13-dns.md)

## Primary references

- [DNS for Services and Pods · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [CoreDNS · Kubernetes discovery plugin](https://coredns.io/plugins/kubernetes/)

---

**Previous** · [17.08 · Service discovery and endpoint publication](../17-kubernetes-internal-lifecycles/08-service.md)

**Next** · [17.10 · A dynamic volume is provisioned](../17-kubernetes-internal-lifecycles/10-provision.md)
