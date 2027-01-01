# 03.02 · Identity and permission gates

[03 · API server and API internals](../03-api-server-and-api-internals/README.md) · [Objective links · A1](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

An API server must identify a caller and determine whether that identity may perform the requested action. The first question is authentication. The second is authorization. Each has independent input and failure behavior.

## Establishing identity

The client checks the server certificate during TLS. The server may identify a caller through a client certificate, bearer token or integration with an identity provider. A successful authenticator yields a username, groups and sometimes additional attributes. A client configuration's local user nickname is not necessarily the server's username.

## Deciding an action

Request attributes include verb, group, resource, subresource, namespace and sometimes an object name. The server consults configured authorizers in order. A decisive allow or deny ends the chain. If none grants access, access is refused. Non-resource requests such as a health path have a different set of attributes.

## Unexpected denials

An invalid credential commonly produces HTTP 401. A recognized identity lacking permission commonly receives 403. A request without credentials may become anonymous if that behavior is enabled. Admission can also return 403. The response message and audit decision provide stronger evidence than the status code alone.

## Remember

Identity belongs to a request. Permission belongs to a particular action on a particular target.

## Related explanations

- [10.04 · Roles, bindings and effective RBAC scope](../10-kubernetes-security/04-rbac.md)
- [16.22 · A recognized user receives a denial](../16-troubleshooting-theory/22-authorization.md)
- [17.17 · Identity becomes an authorization decision](../17-kubernetes-internal-lifecycles/17-auth.md)

## Primary references

- [Authenticating · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/authentication/)
- [Authorization · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/authorization/)

---

**Previous** · [03.01 · Resource paths, REST and discovery](../03-api-server-and-api-internals/01-rest.md)

**Next** · [03.03 · Mutation, validation and admission](../03-api-server-and-api-internals/03-admission.md)
