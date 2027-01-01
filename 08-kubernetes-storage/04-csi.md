# 08.04 · CSI architecture, attachment and publication

[08 · Storage and data lifetime](../08-kubernetes-storage/README.md) · [Objective links · A7 S3](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

The Container Storage Interface is a contract between a storage system and an orchestrator. Kubernetes uses controller-side integrations for cluster operations and a node plugin for operations near the workload. Many drivers expose these operations through local gRPC sockets.

## Provisioning and attachment

An external provisioner observes eligible claims and calls CreateVolume. A PV records the driver and a volume handle. For drivers that require attachment, the attach/detach controller can create a VolumeAttachment object. An external attacher translates that request into ControllerPublishVolume and reports the outcome. Some file services need no separate attachment phase.

## Node staging and publication

The kubelet discovers a registered driver on the selected node. For a driver that supports staging, NodeStageVolume prepares a node-wide location. NodePublishVolume exposes the volume at a workload target. The kubelet supplies appropriate mounts or devices to the runtime. A raw block device follows different preparation from a mounted file system. A successful attach alone provides no application permissions.

## Removal and retries

After use, the node can unpublish the target. When no consumer needs the shared staging location, it can unstage. Detachment and asset deletion are further separate operations. Drivers must cope with a repeated request after a lost response. Prematurely attaching a writer elsewhere before confirming isolation of the old node can damage data.

## A driver on only half the nodes

CSI controller replicas can successfully create volumes while a node plugin DaemonSet is missing from one restricted pool. The controller's success indicates the backend accepted the operation. The kubelet on that pool still needs the correct driver registration and socket. A fleet-level storage incident can therefore appear limited to workloads with one placement label.

## Remember

Provision creates storage, attach connects it to a node, and publish exposes it to a workload.

## Related explanations

- [16.19 · A bound volume cannot mount](../16-troubleshooting-theory/19-mount.md)
- [17.11 · A volume reaches the container](../17-kubernetes-internal-lifecycles/11-mount.md)
- [13.04 · Extension contracts across the cluster](../13-kubernetes-extensibility/04-interfaces.md)

## Primary references

- [CSI specification](https://github.com/container-storage-interface/spec/blob/master/spec.md)
- [Introduction - Kubernetes CSI Developer Documentation](https://kubernetes-csi.github.io/docs/)
- [Volumes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/volumes/)

---

**Previous** · [08.03 · Storage classes, topology and provisioning](../08-kubernetes-storage/03-provisioning.md)

**Next** · [08.05 · Access modes, reclaim and local volumes](../08-kubernetes-storage/05-modes.md)
