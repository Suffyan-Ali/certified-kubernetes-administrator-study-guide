# 14.05 · Kubelet, CRI and containerd

[14 · Linux and the container runtime](../14-linux-and-container-internals/README.md) · [Objective links · A7](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

The Container Runtime Interface, or CRI, is the kubelet's gRPC API for runtime operations. In a typical containerd configuration an integrated CRI implementation translates those requests into containerd operations. Kubernetes can also use another conforming runtime.

## Two service responsibilities

The image service handles image lookup, pull and removal. The runtime service manages Pod sandboxes, containers, status and related operations. A sandbox establishes shared Pod context. On Linux a small infrastructure process often helps preserve namespaces. The exact mechanism depends on the selected runtime. A sandbox can exist without a running application container.

## Inside containerd

Content storage holds image blobs. A snapshotter prepares file systems. Metadata records the container description. A task is the live execution. A runtime shim connects containerd to the low-level runtime and carries events and exit status. Networking can be delegated to CNI during sandbox setup. Workload volumes reach the container through mounts prepared for the runtime.

## Failure isolation

If CRI becomes unavailable, kubelet cannot reliably create new tasks or obtain fresh runtime status. Existing processes may continue under their shims. Image service failure can prevent only uncached launches. The historic in-tree dockershim was removed in Kubernetes v1.24. OCI-compatible images remain usable through supported CRI runtimes.

## Mechanism diagram

```mermaid
sequenceDiagram
 participant K as Kubelet
 participant C as Containerd CRI
 participant S as Runtime shim
 participant R as OCI runtime
 K->>C: Request Pod sandbox
 C->>C: Coordinate namespaces and networking
 C-->>K: Return sandbox ID
 K->>C: Ensure image and create container
 C->>C: Prepare snapshot and metadata
 K->>C: Start container
 C->>S: Prepare and start task
 S->>R: Create and start from bundle
 R-->>S: Process started
 S-->>C: Report task state
 C-->>K: CRI status
```

## Remember

The kubelet speaks CRI. Containerd coordinates resources. An OCI runtime creates the Linux process.

## Related explanations

- [12.01 · Infrastructure readiness and cluster boundaries](../12-cluster-administration/01-foundation.md)
- [16.09 · A node reports NotReady](../16-troubleshooting-theory/09-notready.md)
- [13.04 · Extension contracts across the cluster](../13-kubernetes-extensibility/04-interfaces.md)

## Primary references

- [Container Runtime Interface (CRI) · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/cri/)
- [containerd CRI architecture](https://github.com/containerd/containerd/blob/main/docs/cri/architecture.md)
- [Container Runtimes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [containerd runtime v2 and shims](https://github.com/containerd/containerd/blob/main/docs/runtime-v2.md)
- [Updated: Dockershim Removal FAQ · Kubernetes](https://kubernetes.io/blog/2022/02/17/dockershim-faq/)

---

**Previous** · [14.04 · OCI, runc and process creation](../14-linux-and-container-internals/04-oci.md)

**Next** · [15.01 · Metrics Server, resource signals and health](../15-kubernetes-observability/01-metrics.md)
