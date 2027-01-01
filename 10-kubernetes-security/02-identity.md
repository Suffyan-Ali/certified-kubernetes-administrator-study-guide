# 10.02 · Certificates, CSRs and authenticators

[10 · Security and access control](../10-kubernetes-security/README.md) · [Objective links · A1](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Public key infrastructure, or PKI, organizes trusted signers, certificates and private keys. A certificate signing request, or CSR, asks an authority to attest to a proposed public identity. Issuance and authorization are separate responsibilities.

## From request to credential

A requester keeps the private key and submits a signed request for the corresponding public key, a signer and intended usages. An approver evaluates whether the requester should hold that identity. A signer verifies that the request meets its own rules and can issue a certificate in status. Approval alone cannot supply a missing signer or make an invalid usage acceptable.

## Different trust paths

A kubelet commonly has client credentials to identify itself to the API. Its serving certificate is used when a client contacts the kubelet. The API server also has serving credentials and a separate client identity for etcd. Rotating one path does not repair the others. A certificate used as a Kubernetes client identity can map a common name to a username and organizations to groups.

## Other authenticators

An external identity system can issue a token that is checked for signature, issuer, audience and validity. A webhook authenticator delegates a decision to another service. Authentication precedes the decision about a particular API verb. Automatic approval restricted to a known bootstrap purpose is different from trusting any requested identity.

## Service accounts versus certificate users

A certificate-authenticated human commonly has no persistent User object to edit in Kubernetes. The authentication layer derives the identity from external material. A ServiceAccount is a namespaced API object with a lifecycle and UID. Removing a role grant changes allowed actions for either identity even if the presented credential remains otherwise valid.

## Remember

Identify the peer, the signer, the certificate purpose and the authorization the identity receives.

## Related explanations

- [10.01 · Trust boundaries, TLS and kubeconfig](../10-kubernetes-security/01-trust.md)
- [16.20 · Certificate expiry across different paths](../16-troubleshooting-theory/20-tls.md)

## Primary references

- [Certificates and Certificate Signing Requests · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/certificate-signing-requests/)
- [TLS bootstrapping · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/kubelet-tls-bootstrapping/)
- [Authenticating · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/authentication/)

---

**Previous** · [10.01 · Trust boundaries, TLS and kubeconfig](../10-kubernetes-security/01-trust.md)

**Next** · [10.03 · ServiceAccounts and bound tokens](../10-kubernetes-security/03-accounts.md)
