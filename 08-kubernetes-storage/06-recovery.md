# 08.06 · Expansion, snapshots and stateful recovery

[08 · Storage and data lifetime](../08-kubernetes-storage/README.md) · [Objective links · S1 S3](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Growing a volume, saving a point in time and recovering an application are separate operations. Each crosses boundaries between Kubernetes records, storage systems and the program using the data.

## Expansion and visible size

An increased claim request can trigger expansion if the class permits it and the driver supports it. Controller-side growth extends the backing asset. Node-side expansion may then grow the file system. A large device with an old file system can still report the previous usable size. Online support varies. Decreasing a claim is not a general shrink operation.

## Snapshot objects

A VolumeSnapshot is a namespaced request or handle. A VolumeSnapshotContent describes the cluster-scoped backing snapshot. A VolumeSnapshotClass selects driver policy including deletion behavior. The snapshot controller, CSI snapshotter and supporting driver cooperate. These extension resources must actually exist. A ready snapshot can become the data source of a new claim.

## Application consistency

A crash-consistent snapshot may capture a database partway through related writes. Transaction logs, coordinated application flushing and a consistent point across related volumes may be necessary. A snapshot retained in the same failed storage system may be unavailable during disaster recovery. An etcd backup restores API records and does not reproduce the application bytes.

## Restoration creates another lifecycle

A new PVC can name a snapshot as its data source. The supporting provisioner can create a new volume from that saved state. Existing application Pods continue referencing their earlier claims unless their workload relationship changes. Restoring bytes and deliberately directing traffic and writers to the restored application are separate recovery decisions.

## Remember

Recovery is credible when both storage contents and application invariants can be restored together.

## Related explanations

- [04.05 · Trust, disaster recovery and lost quorum](../04-etcd-architecture/05-recovery.md)
- [12.05 · Certificate lifecycle and cluster recovery](../12-cluster-administration/05-recovery.md)

## Primary references

- [Persistent Volumes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Volume Snapshots · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/volume-snapshots/)
- [StatefulSets · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/statefulset/)

---

**Previous** · [08.05 · Access modes, reclaim and local volumes](../08-kubernetes-storage/05-modes.md)

**Next** · [09.01 · ConfigMaps and configuration delivery](../09-configuration-management/01-configmaps.md)
