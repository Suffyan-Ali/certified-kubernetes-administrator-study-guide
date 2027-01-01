# 07.08 · NetworkPolicy and bidirectional permission

[07 · Networking and traffic](../07-kubernetes-networking/README.md) · [Objective links · N2](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A NetworkPolicy describes allowed connections for selected Pods. A network implementation must enforce it. Merely storing the object does not change traffic on a network without that support.

## Isolation and additive rules

A Pod begins unrestricted in a direction under the standard model. A policy selecting it for ingress or egress isolates that direction. The union of applicable allow rules defines what remains possible. An empty ingress rule list allows no ordinary incoming Pod traffic for that selected direction. An empty rule object inside the list can allow everything. A later policy does not subtract an earlier allowance.

## A two-sided decision

For a fresh connection from a frontend to a database, the frontend's egress and database's ingress both need to permit the flow whenever their respective sides are isolated. Reply traffic for an allowed connection is implicitly permitted. A namespace selector and Pod selector in the same peer must both match. Separate peer entries express alternatives. The policy's own Pod selector is local to its namespace.

## DNS and other boundaries

A team permits TCP 5432 outbound to the database but blocks DNS to the resolver. The application fails before attempting the database connection. DNS can require both UDP and TCP. Address translation order can affect ipBlock matching. Host traffic, existing connections and provider-specific extensions deserve separate analysis. Standard policy cannot express arbitrary HTTP paths.

## Reading the selector scope

An empty top-level Pod selector targets every Pod in the policy's namespace. A peer containing only a Pod selector normally selects peers in that same namespace. Adding a namespace selector to the peer changes the population in which its Pod selector is evaluated. For a frontend in another namespace, just adding its application label to a same-namespace peer will not authorize that flow.

## Remember

For each new connection, compute the union on each isolated side and require both sides to permit it.

## Related explanations

- [10.07 · Pod Security Standards and policy enforcement](../10-kubernetes-security/07-standards.md)
- [16.16 · A policy change isolates clients](../16-troubleshooting-theory/16-policy.md)

## Primary references

- [Network Policies · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Services, Load Balancing, and Networking · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/)

---

**Previous** · [07.07 · CoreDNS, headless discovery and ExternalName](../07-kubernetes-networking/07-dns.md)

**Next** · [07.09 · Ingress resources and controllers](../07-kubernetes-networking/09-ingress.md)
