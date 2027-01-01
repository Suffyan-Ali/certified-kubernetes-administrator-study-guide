# 08.05 · Access modes, reclaim and local volumes

[08 · Storage and data lifetime](../08-kubernetes-storage/README.md) · [Objective links · S2](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Access modes describe supported patterns of use. Volume mode specifies whether the consumption model is a file system or a raw block device. Reclaim policy describes what should happen to the underlying asset when the claim is released.

## Readers and writers

ReadWriteOnce permits a read-write mount on one node. Two Pods on that node can share it. ReadWriteOncePod expresses one Pod across the cluster for supported CSI volumes. ReadOnlyMany describes many nodes reading. ReadWriteMany supports multiple writer nodes if the backend provides it. Access modes used in matching are not a complete enforcement or locking mechanism. File permissions and database concurrency still matter.

## Retain and Delete

With Retain, the released PV and underlying data can require administrator action before safe reuse. Delete asks a supporting integration to remove the asset as well as its record. Deletion protection can delay removal while consumers or cleanup remain. Recycle is a deprecated legacy policy. Reclaim behavior is independent of how a StatefulSet retains its claims.

## Local persistent volumes

A local PV describes storage tied to a particular node and uses node affinity. A replacement process on the same node can recover its data. A new Pod in a different zone cannot turn that disk into shared storage. Delayed binding helps with selection. Replication or backup must address physical loss.

## Block and filesystem semantics

With Filesystem volume mode, the workload normally sees a mounted directory and ordinary file operations. With Block mode, it receives a raw block device through a device mapping and the application must understand its layout. A database designed for a directory cannot interpret an unformatted device just because the claim says Bound.

## Remember

One bound claim, one writer node and one writer Pod describe three different constraints.

## Related explanations

- [06.07 · StatefulSets and DaemonSets](../06-kubernetes-workloads/07-identity.md)
- [17.15 · Node failure and replacement work](../17-kubernetes-internal-lifecycles/15-failure.md)

## Primary references

- [Persistent Volumes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Storage Classes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/storage-classes/)

---

**Previous** · [08.04 · CSI architecture, attachment and publication](../08-kubernetes-storage/04-csi.md)

**Next** · [08.06 · Expansion, snapshots and stateful recovery](../08-kubernetes-storage/06-recovery.md)
