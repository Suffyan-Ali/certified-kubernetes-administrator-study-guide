# 08 · Storage and data lifetime

[Guide](../README.md) · [Syllabus](../SYLLABUS.md) · [Glossary](../GLOSSARY.md) · [Objective map](../COVERAGE-MATRIX.md)

Follow a storage request across the claim, the control plane, the storage provider and the node. Distinguish capacity from attachment and data recovery.

**Useful background** · Workload identity, scheduling constraints and failure domains

## Chapter index

- [08.01 · Ephemeral data and volume lifetimes](../08-kubernetes-storage/01-lifetimes.md)
- [08.02 · Claims, persistent volumes and binding](../08-kubernetes-storage/02-binding.md)
- [08.03 · Storage classes, topology and provisioning](../08-kubernetes-storage/03-provisioning.md)
- [08.04 · CSI architecture, attachment and publication](../08-kubernetes-storage/04-csi.md)
- [08.05 · Access modes, reclaim and local volumes](../08-kubernetes-storage/05-modes.md)
- [08.06 · Expansion, snapshots and stateful recovery](../08-kubernetes-storage/06-recovery.md)

## Revision notes

- [08.01](../08-kubernetes-storage/01-lifetimes.md) · Select the lifetime first. Sharing, performance and storage medium come next.
- [08.02](../08-kubernetes-storage/02-binding.md) · Binding assigns an asset to a claim. A usable file path requires additional node work.
- [08.03](../08-kubernetes-storage/03-provisioning.md) · Delayed binding lets the scheduler and provisioner agree on a feasible location before committing storage.
- [08.04](../08-kubernetes-storage/04-csi.md) · Provision creates storage, attach connects it to a node, and publish exposes it to a workload.
- [08.05](../08-kubernetes-storage/05-modes.md) · One bound claim, one writer node and one writer Pod describe three different constraints.
- [08.06](../08-kubernetes-storage/06-recovery.md) · Recovery is credible when both storage contents and application invariants can be restored together.

## Primary references

- [Volumes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/volumes/)
- [Ephemeral Volumes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/ephemeral-volumes/)
- [Resource Management for Pods and Containers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Persistent Volumes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Storage Classes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/storage-classes/)
- [Introduction - Kubernetes CSI Developer Documentation](https://kubernetes-csi.github.io/docs/)
- [CSI specification](https://github.com/container-storage-interface/spec/blob/master/spec.md)
- [Volume Snapshots · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/volume-snapshots/)
- [StatefulSets · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/statefulset/)

---

**Continue** · [09 · Configuration, Helm and Kustomize](../09-configuration-management/README.md)
