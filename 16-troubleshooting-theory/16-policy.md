# 16.16 · A policy change isolates clients

[16 · Troubleshooting theory](../16-troubleshooting-theory/README.md) · [Objective links · T5](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A new default-deny policy is followed by application timeouts. The database is available to an existing client. The first distinction is whether the new flow and old flow traverse the same policy boundary.

## The selected populations

A policy selects Pods in its own namespace. A combined namespace and Pod selector in a single peer requires both matches. Two separate peers broaden the choice. Unexpected namespace labels can therefore explain either denial or accidental access. Examine every applicable policy and the namespace of each endpoint.

## Direction and dependencies

The client may permit traffic to the database while the database permits only another client group. The application may also depend on DNS, a local proxy or an identity service. An existing established connection can survive a policy change depending on implementation. Its success does not demonstrate that a new connection is allowed.

## Policy versus implementation

A cluster can accept a valid policy without an enforcing network plugin. Address translation can also change the identity evaluated by IP-based rules. A broad temporary allowance would conceal which dependency was missing. A precise explanation names source, destination, direction, protocol and port.

## Remember

An allowed request must satisfy every isolated side of the actual network flow.

## Related explanations

- [07.08 · NetworkPolicy and bidirectional permission](../07-kubernetes-networking/08-policies.md)
- [10.07 · Pod Security Standards and policy enforcement](../10-kubernetes-security/07-standards.md)

## Primary references

- [Network Policies · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/network-policies/)
- [DNS for Services and Pods · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/dns-pod-service/)

---

**Previous** · [16.15 · Ingress returns an unexpected response](../16-troubleshooting-theory/15-ingress.md)

**Next** · [16.17 · A Gateway route is accepted but fails](../16-troubleshooting-theory/17-gateway.md)
