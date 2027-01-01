# 16.20 · Certificate expiry across different paths

[16 · Troubleshooting theory](../16-troubleshooting-theory/README.md) · [Objective links · T2](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Several clients receive a TLS verification error around the same time. Certificate expiry is only one explanation. The failing handshake establishes which identity and clock matter.

## The affected peer

A failure at the shared API address implicates its serving chain or client trust. Failures confined to log access on one node can involve that kubelet's serving identity. A webhook can reject only writes matching its rules because the API server cannot verify that particular endpoint.

## Time, issuer and name

A certificate outside its validity period can indicate actual expiration or clock skew. An unknown issuer points toward a trust bundle. A name mismatch points toward subject alternative names or an unexpected endpoint. Replacing a healthy client credential cannot repair the wrong server name.

## Renewal and reloading

New certificate files do not imply every process loaded them. A mixed set of replicas behind one load balancer can produce intermittent failures. A sound explanation identifies the serving process, active certificate, client trust source, time and affected requests without exposing private keys.

## Remember

Locate the TLS peers and active trust material before attributing the error to expiry.

## Related explanations

- [10.01 · Trust boundaries, TLS and kubeconfig](../10-kubernetes-security/01-trust.md)
- [10.02 · Certificates, CSRs and authenticators](../10-kubernetes-security/02-identity.md)

## Primary references

- [Certificate Management with kubeadm · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/)
- [PKI certificates and requirements · Kubernetes](https://v1-37.docs.kubernetes.io/docs/setup/best-practices/certificates/)

---

**Previous** · [16.19 · A bound volume cannot mount](../16-troubleshooting-theory/19-mount.md)

**Next** · [16.21 · A client cannot establish identity](../16-troubleshooting-theory/21-authentication.md)
