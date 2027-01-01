# 16.13 · DNS fails for one workload

[16 · Troubleshooting theory](../16-troubleshooting-theory/README.md) · [Objective links · T5](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A checkout Pod cannot resolve inventory, while another namespace can. The error appears before any TCP connection to the application. Distinct DNS outcomes imply different boundaries.

## Name construction

A short name normally searches the caller's namespace. The same name in another namespace may refer to a different Service or no Service. A correct fully qualified name that works when the short form fails points to search domains, namespace or resolver settings.

## Negative answers and silence

NXDOMAIN describes a negative answer about a queried name. A timeout means the resolver received no usable reply in time. SERVFAIL describes a server-side inability to answer. An isolated client may have no egress to DNS, while a CoreDNS instance missing API access can have trouble maintaining cluster records. Upstream failures can affect only external names.

## Resolution versus connection

A cached positive ClusterIP can outlive healthy backends. A previously absent headless endpoint may remain negatively cached. Names, record types, query source and cache timing matter before any conclusion about the Service itself.

## Remember

Separate how the client formed a name, whether it received a DNS reply and what happened after that reply.

## Related explanations

- [07.07 · CoreDNS, headless discovery and ExternalName](../07-kubernetes-networking/07-dns.md)
- [17.09 · A DNS query reaches CoreDNS](../17-kubernetes-internal-lifecycles/09-dns.md)

## Primary references

- [Debugging DNS Resolution · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/)
- [CoreDNS · Kubernetes discovery plugin](https://coredns.io/plugins/kubernetes/)

---

**Previous** · [16.12 · The runtime cannot create a sandbox](../16-troubleshooting-theory/12-runtime.md)

**Next** · [16.14 · Service connections fail intermittently](../16-troubleshooting-theory/14-service.md)
