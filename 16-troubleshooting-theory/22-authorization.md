# 16.22 · A recognized user receives a denial

[16 · Troubleshooting theory](../16-troubleshooting-theory/README.md) · [Objective links · T2](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A support engineer can list Pods but cannot read their output. The server recognizes the engineer. The effective action differs from the one the existing rule permits.

## Exact request attributes

Listing Pods uses list on pods. Reading an individual log usually needs get on pods/log. A grant in one namespace does not cover another. A RoleBinding can refer to a ClusterRole while still providing only namespace-local access. The caller's effective groups and ServiceAccount namespace affect matching.

## Beyond the authorization decision

A 403 on a create request might describe a denied subject, exhausted quota or a Pod Security rejection. The response explanation and audit information separate authorization from later admission. A normal log GET does not go through object-changing admission, so that branch is different.

## A proportionate solution

The access requirement is to read one kind of diagnostic evidence. Broad administrative access would also permit unrelated changes and data access. A focused rule should reflect the intended namespace, operation and subresource. Existing broader inherited grants should be reviewed as part of the same effective identity.

## Remember

Compare the denied operation with the exact granted action, including its subresource.

## Related explanations

- [03.02 · Identity and permission gates](../03-api-server-and-api-internals/02-gates.md)
- [10.04 · Roles, bindings and effective RBAC scope](../10-kubernetes-security/04-rbac.md)
- [17.17 · Identity becomes an authorization decision](../17-kubernetes-internal-lifecycles/17-auth.md)

## Primary references

- [Authorization · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/authorization/)
- [Using RBAC Authorization · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Admission Control in Kubernetes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)

---

**Previous** · [16.21 · A client cannot establish identity](../16-troubleshooting-theory/21-authentication.md)

**Next** · [16.23 · The API responds but changes stall](../16-troubleshooting-theory/23-control.md)
