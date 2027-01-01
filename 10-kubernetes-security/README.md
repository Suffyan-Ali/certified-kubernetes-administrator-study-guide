# 10 · Security and access control

[Guide](../README.md) · [Syllabus](../SYLLABUS.md) · [Glossary](../GLOSSARY.md) · [Objective map](../COVERAGE-MATRIX.md)

Follow a caller across trust checks, API permissions and admission. Then examine the separate boundary around a process running on a node.

**Useful background** · API request path, ServiceAccounts as workload identities, Pod networking

## Chapter index

- [10.01 · Trust boundaries, TLS and kubeconfig](../10-kubernetes-security/01-trust.md)
- [10.02 · Certificates, CSRs and authenticators](../10-kubernetes-security/02-identity.md)
- [10.03 · ServiceAccounts and bound tokens](../10-kubernetes-security/03-accounts.md)
- [10.04 · Roles, bindings and effective RBAC scope](../10-kubernetes-security/04-rbac.md)
- [10.05 · Node authorization and NodeRestriction](../10-kubernetes-security/05-nodes.md)
- [10.06 · Security contexts, capabilities and privilege](../10-kubernetes-security/06-isolation.md)
- [10.07 · Pod Security Standards and policy enforcement](../10-kubernetes-security/07-standards.md)

## Illustrated explanations

- [10.04 · Roles, bindings and effective RBAC scope](../10-kubernetes-security/04-rbac.md)

## Revision notes

- [10.01](../10-kubernetes-security/01-trust.md) · A context selects a destination and credentials. The server independently establishes identity and rights.
- [10.02](../10-kubernetes-security/02-identity.md) · Identify the peer, the signer, the certificate purpose and the authorization the identity receives.
- [10.03](../10-kubernetes-security/03-accounts.md) · A token proves a bounded identity. The account's effective permissions come from authorization policy.
- [10.04](../10-kubernetes-security/04-rbac.md) · Evaluate the exact subject, verb, API group, resource, subresource and binding scope together.
- [10.05](../10-kubernetes-security/05-nodes.md) · The Node authorizer controls allowed requests. NodeRestriction constrains the content of permitted changes.
- [10.06](../10-kubernetes-security/06-isolation.md) · Consider the identity, permitted operations, host exposure and writable paths independently.
- [10.07](../10-kubernetes-security/07-standards.md) · Identify the profile, mode, version and exact object evaluated before interpreting a denial.

## Primary references

- [PKI certificates and requirements · Kubernetes](https://v1-37.docs.kubernetes.io/docs/setup/best-practices/certificates/)
- [Organizing Cluster Access Using kubeconfig Files · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/)
- [Authenticating · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/authentication/)
- [Certificates and Certificate Signing Requests · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/certificate-signing-requests/)
- [TLS bootstrapping · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/kubelet-tls-bootstrapping/)
- [Service Accounts · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/security/service-accounts/)
- [Using RBAC Authorization · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Authorization · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/authorization/)
- [Using Node Authorization · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/node/)
- [Admission Control in Kubernetes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)
- [Configure a Security Context for a Pod or Container · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/configure-pod-container/security-context/)
- [capabilities(7) - Linux manual page](https://man7.org/linux/man-pages/man7/capabilities.7.html)
- [Security Checklist · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/security/security-checklist/)
- [Pod Security Standards · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Pod Security Admission · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/security/pod-security-admission/)
- [Validating Admission Policy · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/)

---

**Continue** · [11 · Resources and autoscaling](../11-resource-management/README.md)
