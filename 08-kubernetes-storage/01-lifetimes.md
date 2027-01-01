# 08.01 · Ephemeral data and volume lifetimes

[08 · Storage and data lifetime](../08-kubernetes-storage/README.md) · [Objective links · S2](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

The first storage question is which event is allowed to destroy the data. A process restart, a replacement container, a replacement Pod and a lost node have different consequences.

## Writable layers and emptyDir

An image supplies read-only layers. A container normally adds a private writable layer. When Kubernetes replaces the container, the new instance starts with a fresh layer. An emptyDir belongs to a Pod on a node. It can let an initializer prepare files for a web process and survive a container restart. A replacement Pod receives a different emptyDir. Node loss removes any assumption of availability.

## Memory and local disk

A memory-backed emptyDir uses tmpfs. Its contents can count against memory of the writing container. Disk-backed temporary files, logs and writable layers can consume node-local ephemeral storage. Resource limits and actual node pressure can lead to eviction. A volume size ceiling and a reservation of disk capacity are separate concepts.

## Other volume sources

Projected volumes combine selected data such as a Secret, configuration and an identity token. Generic ephemeral volumes can request storage through a per-Pod claim owned by the Pod. Their backing storage lifecycle still depends on the driver and reclaim policy. A hostPath exposes a node path and can create serious isolation and portability risks.

## How a mount changes the file tree

A volume attached at /data covers the prior contents of that path inside the image. It need not erase those lower-layer files. Two containers can mount the same volume at different paths or mount separate subdirectories. A writer can therefore update a shared file without either container having access to the other's entire writable root.

## Remember

Select the lifetime first. Sharing, performance and storage medium come next.

## Related explanations

- [14.03 · Images, layers and OverlayFS](../14-linux-and-container-internals/03-images.md)
- [16.10 · Pressure eviction and local disk exhaustion](../16-troubleshooting-theory/10-pressure.md)

## Primary references

- [Volumes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/volumes/)
- [Ephemeral Volumes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/ephemeral-volumes/)
- [Resource Management for Pods and Containers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/configuration/manage-resources-containers/)

---

**Previous** · [07.10 · Gateway API listeners, routes and cross-namespace trust](../07-kubernetes-networking/10-gateway.md)

**Next** · [08.02 · Claims, persistent volumes and binding](../08-kubernetes-storage/02-binding.md)
