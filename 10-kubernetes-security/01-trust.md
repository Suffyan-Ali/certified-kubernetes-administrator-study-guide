# 10.01 · Trust boundaries, TLS and kubeconfig

[10 · Security and access control](../10-kubernetes-security/README.md) · [Objective links · A1](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A secure cluster must answer which server the client reached, who the caller is and which action is allowed. A kubeconfig gathers connection and credential choices. It does not itself grant cluster permission.

## Clusters, users and contexts

A cluster entry supplies the API address and trust information. A user entry supplies a credential or a mechanism for obtaining one. A context joins a cluster, a user and optionally a default namespace. The current context selects the combination. A default namespace is a convenience. It cannot constrain a user who has wider grants.

## TLS and identity

A certificate associates a public key with an identity under a trusted signer. During TLS the server proves possession of its private key. The client validates the chain, validity period and expected server name or address. Mutual TLS adds a client certificate. Bearer authentication can instead happen within the protected HTTP connection.

## A new control plane address

A load balancer name that is absent from certificate subject alternative names can fail verification despite a reachable address and a trusted issuer. A kubeconfig can also reference executable credential helpers. Treat an unfamiliar file as sensitive, executable input. Bypassing verification gives away the assurance that credentials are going to the intended server.

## A direction people overlook

A kubelet presents a client identity to the API when it sends status. In a log retrieval path the API server may act as a TLS client to a kubelet serving endpoint. The name used, trust bundle and certificate on the server side change with direction. This explains how one apparently valid cluster certificate can coexist with a broken management action.

## Remember

A context selects a destination and credentials. The server independently establishes identity and rights.

## Related explanations

- [10.02 · Certificates, CSRs and authenticators](../10-kubernetes-security/02-identity.md)
- [16.20 · Certificate expiry across different paths](../16-troubleshooting-theory/20-tls.md)

## Primary references

- [PKI certificates and requirements · Kubernetes](https://v1-37.docs.kubernetes.io/docs/setup/best-practices/certificates/)
- [Organizing Cluster Access Using kubeconfig Files · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/)
- [Authenticating · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/authentication/)

---

**Previous** · [09.04 · Helm charts, releases and cluster components](../09-configuration-management/04-helm.md)

**Next** · [10.02 · Certificates, CSRs and authenticators](../10-kubernetes-security/02-identity.md)
