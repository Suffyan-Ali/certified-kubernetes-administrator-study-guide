# 07.07 · CoreDNS, headless discovery and ExternalName

[07 · Networking and traffic](../07-kubernetes-networking/README.md) · [Objective links · N6](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

DNS turns a name into records. A resolver in the application or operating system forms questions. CoreDNS commonly answers cluster names using a local view of Kubernetes resources. The subsequent connection is a separate operation.

## Search paths and records

A Pod's DNS policy influences the resolver settings supplied by kubelet. In a common cluster, looking up `ledger` from namespace shop tries a name like `ledger.shop.svc.cluster.local`. A cross-namespace name must identify its namespace. The cluster domain is configurable. The ndots setting affects when a name is tried as absolute. Search expansion can multiply queries.

## Virtual address or endpoint address

An ordinary Service usually returns A or AAAA records for its virtual addresses. A headless Service with `clusterIP: None` can publish endpoint addresses directly. The client then chooses a destination. Named ports can also have SRV records. An ExternalName Service returns a DNS CNAME to another name, with no built-in proxy. HTTP host headers and certificate names still need to match the destination.

## Caches and forwarding

The CoreDNS Kubernetes plugin learns cluster records through API watches. Other names may be forwarded upstream. Both positive and negative results can be cached. A newly created member may therefore remain undiscoverable briefly. A correct ClusterIP answer can persist even when the backend list is empty.

## The name in the certificate

An alias such as billing.shop.svc.cluster.local can ultimately resolve to a vendor host through ExternalName. A client can still send the original name in TLS or the HTTP Host field. If the vendor's certificate and virtual host configuration expect a different name, DNS succeeds while application authentication or routing fails. A DNS alias cannot translate application protocol semantics.

## Remember

Name resolution proves that a record was returned. Backend readiness must be established separately.

## Related explanations

- [16.13 · DNS fails for one workload](../16-troubleshooting-theory/13-dns.md)
- [17.09 · A DNS query reaches CoreDNS](../17-kubernetes-internal-lifecycles/09-dns.md)

## Primary references

- [DNS for Services and Pods · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [CoreDNS · Kubernetes discovery plugin](https://coredns.io/plugins/kubernetes/)
- [Service · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/service/)

---

**Previous** · [07.06 · Packet translation, kube-proxy and eBPF](../07-kubernetes-networking/06-proxy.md)

**Next** · [07.08 · NetworkPolicy and bidirectional permission](../07-kubernetes-networking/08-policies.md)
