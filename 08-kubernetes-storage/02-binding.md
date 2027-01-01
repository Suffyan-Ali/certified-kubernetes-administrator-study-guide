# 08.02 · Claims, persistent volumes and binding

[08 · Storage and data lifetime](../08-kubernetes-storage/README.md) · [Objective links · S3](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A PersistentVolume, or PV, is a cluster-scoped record describing a storage asset. A PersistentVolumeClaim, or PVC, is a namespaced request for a suitable asset. A Pod references the claim by name in its own namespace.

## Matching a static asset

An administrator or integration can describe an existing volume as a PV. The binding logic considers storage class, requested capacity, volume mode, compatible access modes and any selector or reservation. A no-class request with an explicit empty class differs from an omitted class that can receive a default. A large but differently classed PV can remain unused.

## An exclusive relationship

A bound claim names its PV through `volumeName`. The PV records a claim reference including identity. This forms a one-to-one binding between the resources. Several Pods may still use that one claim if the access mode and backend permit it. Matching a 20 GiB claim to a 50 GiB PV does not leave another independently bindable 30 GiB PV.

## What Bound proves

A bound claim has an assigned asset. A process still needs a compatible node, successful driver operations and suitable ownership and permissions. A user who can create a Pod referring to a sensitive claim may gain practical access to its contents. Namespace and workload permissions matter to storage confidentiality.

## Protection while in use

A claim requested for deletion can remain visible while a Pod still references it. A bound PV can also be protected while its claim relationship exists. The Terminating display can therefore be correct. Cleanup controllers use finalizers to avoid treating a live dependency as disposable. Reclaim policy becomes the next question once that dependency ends.

## Remember

Binding assigns an asset to a claim. A usable file path requires additional node work.

## Related explanations

- [08.03 · Storage classes, topology and provisioning](../08-kubernetes-storage/03-provisioning.md)
- [16.18 · A claim remains unbound](../16-troubleshooting-theory/18-binding.md)
- [17.10 · A dynamic volume is provisioned](../17-kubernetes-internal-lifecycles/10-provision.md)

## Primary references

- [Persistent Volumes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Storage Classes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/storage-classes/)

---

**Previous** · [08.01 · Ephemeral data and volume lifetimes](../08-kubernetes-storage/01-lifetimes.md)

**Next** · [08.03 · Storage classes, topology and provisioning](../08-kubernetes-storage/03-provisioning.md)
