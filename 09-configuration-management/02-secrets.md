# 09.02 · Secrets, projection and encryption at rest

[09 · Configuration, Helm and Kustomize](../09-configuration-management/README.md) · [Objective links · W2](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A Secret is a namespaced object intended for confidential data. Its type can describe a convention such as TLS certificate material or registry credentials. The object type provides useful handling and validation but cannot make every consumer trustworthy.

## Encoding, encryption and transport

The `data` representation uses base64 so arbitrary bytes fit a text format. Anyone with the value can decode it. TLS protects data moving between authenticated peers. At-rest encryption protects selected stored bytes. Kubernetes defaults alone do not guarantee encrypted Secret records. A managed provider may supply additional protection.

## How at-rest protection works

The API server can transform selected resources using configured providers before persistence. A key management service can protect data-encryption keys using a separate key hierarchy. Reading old data still requires the corresponding decryption path. A change of write provider does not rewrite existing records automatically. Incorrect key retirement can make live records and backups unreadable.

## Exposure after delivery

A Secret can appear as a selected file or environment value. A mounted Secret is normally backed by memory on Linux, with host configuration relevant to swap exposure. SubPath and application caching caveats still apply. Immutable Secrets need a replacement identity for rotation. Limit mounts to consumers, keep credentials out of logs and restrict who can create workloads or list Secret objects. A Secret reader through the API receives usable data even with store encryption.

## Registry access versus application credentials

An imagePullSecret is consumed for image retrieval by the node's runtime integration. A database credential mounted in the application is consumed by the application after startup. A registry authorization error comes before the database client could read its credential. Keeping these identities separate reduces accidental exposure and makes rotation failures easier to locate.

## Remember

Protect creation, API access, storage, delivery, logging and rotation as separate exposure points.

## Related explanations

- [09.01 · ConfigMaps and configuration delivery](../09-configuration-management/01-configmaps.md)
- [16.05 · ContainerCreating without a process](../16-troubleshooting-theory/05-creating.md)
- [17.12 · A rolling update replaces old capacity](../17-kubernetes-internal-lifecycles/12-rollout.md)

## Primary references

- [Secrets · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/configuration/secret/)
- [Encrypting Confidential Data at Rest · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/encrypt-data/)

---

**Previous** · [09.01 · ConfigMaps and configuration delivery](../09-configuration-management/01-configmaps.md)

**Next** · [09.03 · Kustomize bases, overlays and generated configuration](../09-configuration-management/03-kustomize.md)
