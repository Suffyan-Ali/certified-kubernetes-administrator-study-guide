# 17.11 · A volume reaches the container

[17 · Internal lifecycles](../17-kubernetes-internal-lifecycles/README.md) · [Objective links · S3](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A Pod has a bound claim and an assigned worker. Its requested file system is backed by a CSI disk that requires attachment and supports staging. The path crosses a controller service, provider API, node plugin and container runtime.

## 1. Make the disk available

The attach/detach controller reconciles the desired connection between volume and machine. A VolumeAttachment represents the request. The external attacher calls ControllerPublishVolume with the provider volume and node identities. Attachment status and any required connection details become available through the API.

## 2. Prepare the target

The kubelet's volume manager uses the node plugin through a local CSI socket. NodeStageVolume can prepare one shared node location. NodePublishVolume makes the volume available at the target for this consumer. A file system mount, permission preparation and a raw block mapping have different requirements.

## 3. Present and retire

The runtime includes the prepared target in the container's mount or device configuration. After the workload stops, publication can be reversed. Staging can be removed when no local consumer remains. A driver requiring detachment can then release the node connection. A stale old attachment can block a new writer for good reason.

## Mechanism diagram

```mermaid
sequenceDiagram
 participant A as Attach controller
 participant X as External attacher
 participant D as CSI controller
 participant K as Kubelet
 participant N as CSI node plugin
 A->>X: VolumeAttachment via API
 X->>D: ControllerPublishVolume
 D-->>X: Attachment details
 X-->>K: Status observed through API
 K->>N: NodeStageVolume if supported
 N-->>K: Node location ready
 K->>N: NodePublishVolume
 N-->>K: Workload target ready
 K->>K: Supply mount to runtime
```

## Remember

The provider, kubelet and application each observe a different stage of the same volume.

## Related explanations

- [08.04 · CSI architecture, attachment and publication](../08-kubernetes-storage/04-csi.md)
- [16.19 · A bound volume cannot mount](../16-troubleshooting-theory/19-mount.md)
- [16.05 · ContainerCreating without a process](../16-troubleshooting-theory/05-creating.md)

## Primary references

- [Persistent Volumes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [CSI specification](https://github.com/container-storage-interface/spec/blob/master/spec.md)

---

**Previous** · [17.10 · A dynamic volume is provisioned](../17-kubernetes-internal-lifecycles/10-provision.md)

**Next** · [17.12 · A rolling update replaces old capacity](../17-kubernetes-internal-lifecycles/12-rollout.md)
