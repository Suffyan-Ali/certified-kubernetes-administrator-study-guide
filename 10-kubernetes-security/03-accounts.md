# 10.03 · ServiceAccounts and bound tokens

[10 · Security and access control](../10-kubernetes-security/README.md) · [Objective links · A1](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A ServiceAccount represents a namespaced workload identity. It lets an application authenticate without borrowing a person's credentials. Pods without an explicit account ordinarily use the namespace's default ServiceAccount.

## Projected credentials

The kubelet can request a time-limited token through the TokenRequest API. A projected volume can present the token, a trust bundle and namespace information. A token can be bound to the Pod's UID and an intended audience. The API verifies claims and binding. A token intended for a separate service should not be assumed valid for the Kubernetes API.

## Rotation and expiry

The kubelet refreshes projected credentials before expiry. A long-running client that reads a token only once can start failing while the mounted token remains valid. An external verifier checking signatures offline may have different revocation knowledge from a TokenReview against the API. Historically auto-created long-lived token Secrets are not the normal current default.

## Minimizing ambient access

A frontend that never calls Kubernetes can disable automatic credential mounting. A controller needing one namespace's ConfigMaps can use a dedicated account bound only to that scope. Every container receiving the credential is part of the trust boundary. The ability to run Pods as a powerful account can be as sensitive as a direct grant.

## What automatic mounting controls

An account or Pod can set automountServiceAccountToken to false, with the Pod setting taking precedence. This controls default injection. It does not prevent every explicitly requested credential projection, every other mounted Secret or an external identity provider from supplying credentials. A review of the final admitted Pod tells more than the default account definition alone.

## Remember

A token proves a bounded identity. The account's effective permissions come from authorization policy.

## Related explanations

- [09.02 · Secrets, projection and encryption at rest](../09-configuration-management/02-secrets.md)
- [16.03 · ErrImagePull and the first failed request](../16-troubleshooting-theory/03-pull.md)
- [16.21 · A client cannot establish identity](../16-troubleshooting-theory/21-authentication.md)

## Primary references

- [Service Accounts · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/security/service-accounts/)
- [Authenticating · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/authentication/)

---

**Previous** · [10.02 · Certificates, CSRs and authenticators](../10-kubernetes-security/02-identity.md)

**Next** · [10.04 · Roles, bindings and effective RBAC scope](../10-kubernetes-security/04-rbac.md)
