# 13.04 · Extension contracts across the cluster

[13 · Extending Kubernetes](../13-kubernetes-extensibility/README.md) · [Objective links · A7](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Kubernetes extensions cooperate through contracts. A contract names an operation and its expected result while allowing providers to choose an implementation. The fastest way to understand a failure is often to identify the caller that is waiting.

## Interfaces at the node

The kubelet asks a CRI runtime for sandboxes, images and containers, generally through local gRPC. That runtime commonly invokes CNI executables to arrange the sandbox network. Kubelet's volume manager talks to CSI node services for supported storage. A successful image pull says little about whether CNI has a free address or CSI can publish a volume.

## Interfaces at the control plane

A scheduler plugin participates inside the scheduler. A controller uses the resource API asynchronously. A webhook answers synchronously during a request. A CRD adds an API record. An aggregated API server owns a resource path and its own implementation. A slow synchronous dependency can delay a client, while a stalled controller may leave an accepted record with old status.

## Failure boundaries

A storage controller might provision a volume while the CSI node plugin is missing on just one worker. Only consumers selected there fail to mount. A network agent installed as a DaemonSet can have the same node-specific gap. Components with host sockets or integrated control plane permissions deserve separate trust and availability reviews.

## Remember

Identify who calls the extension, what success means and which workloads depend on that particular instance.

## Related explanations

- [08.04 · CSI architecture, attachment and publication](../08-kubernetes-storage/04-csi.md)
- [07.02 · Pod connectivity, CNI and IP allocation](../07-kubernetes-networking/02-cni.md)
- [14.05 · Kubelet, CRI and containerd](../14-linux-and-container-internals/05-runtime.md)

## Primary references

- [CNI specification](https://github.com/containernetworking/cni/blob/main/SPEC.md)
- [CSI specification](https://github.com/container-storage-interface/spec/blob/master/spec.md)
- [Container Runtime Interface (CRI) · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/cri/)

---

**Previous** · [13.03 · API aggregation and admission webhooks](../13-kubernetes-extensibility/03-aggregation.md)

**Next** · [14.01 · Kernel boundaries, processes and system calls](../14-linux-and-container-internals/01-kernel.md)
