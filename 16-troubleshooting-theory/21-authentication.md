# 16.21 · A client cannot establish identity

[16 · Troubleshooting theory](../16-troubleshooting-theory/README.md) · [Objective links · T2](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A workload that operated for an hour begins receiving HTTP 401 responses. The API is reachable and other workloads still authenticate. A time-dependent credential problem is now more plausible than a cluster outage.

## Tokens and audiences

A projected ServiceAccount token may expire while an old in-memory copy remains in use. A token issued for a different audience can have a valid signature and still be inappropriate for this API. A deleted bound object can also invalidate an identity relationship.

## Client selection

A human client's context might select a different cluster or a credential helper whose session has ended. A server certificate error occurs before a normal HTTP authentication response. Missing credentials can be treated as anonymous under some configurations, causing a later denial instead.

## Narrow recovery

A useful distinction is whether the caller presents current material for the intended endpoint and whether the authenticator accepts its claims. Increasing RBAC access cannot make a stale token current. Sharing raw bearer material for diagnosis would create a second security incident.

## Remember

Establish which identity, if any, the server accepted before reasoning about grants.

## Related explanations

- [10.03 · ServiceAccounts and bound tokens](../10-kubernetes-security/03-accounts.md)
- [17.17 · Identity becomes an authorization decision](../17-kubernetes-internal-lifecycles/17-auth.md)

## Primary references

- [Authenticating · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/authentication/)
- [Service Accounts · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/security/service-accounts/)

---

**Previous** · [16.20 · Certificate expiry across different paths](../16-troubleshooting-theory/20-tls.md)

**Next** · [16.22 · A recognized user receives a denial](../16-troubleshooting-theory/22-authorization.md)
