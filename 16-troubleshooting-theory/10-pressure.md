# 16.10 · Pressure eviction and local disk exhaustion

[16 · Troubleshooting theory](../16-troubleshooting-theory/README.md) · [Objective links · T1 T3](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A busy node starts evicting Pods even though CPU utilization is low. Node pressure is driven by specific scarce resources. The signal might be a shortage of bytes, free inodes, memory or process identifiers.

## Local storage accounting

Writable layers, container logs, disk-backed emptyDir and image contents can occupy different file systems. An image cache can fill one device while the root volume looks comfortable. Millions of small files can exhaust inodes while many data blocks remain free.

## Reclamation and eviction

The kubelet can attempt node-level cleanup, such as removing unused images, before selecting workloads to evict. Soft and hard thresholds differ in timing. DiskPressure can also add a scheduling obstacle. The placement system may move the burden to another node if a controller replaces the evicted Pod.

## A repeating incident

An application writing unbounded debug logs can fill each new node in succession. Treating the lost replica as the sole problem leaves the producer unchanged. Log retention, realistic local-storage requests, size controls and monitoring of both space and inodes address different parts of the risk.

## Remember

Identify which signal crossed which threshold on which file system or resource boundary.

## Related explanations

- [08.01 · Ephemeral data and volume lifetimes](../08-kubernetes-storage/01-lifetimes.md)
- [14.03 · Images, layers and OverlayFS](../14-linux-and-container-internals/03-images.md)

## Primary references

- [Node-pressure Eviction · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/)
- [Resource Management for Pods and Containers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/configuration/manage-resources-containers/)

---

**Previous** · [16.09 · A node reports NotReady](../16-troubleshooting-theory/09-notready.md)

**Next** · [16.11 · A kubelet stops reporting](../16-troubleshooting-theory/11-kubelet.md)
