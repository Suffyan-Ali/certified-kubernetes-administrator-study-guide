# 17.06 · A container becomes a running process

[17 · Internal lifecycles](../17-kubernetes-internal-lifecycles/README.md) · [Objective links · A7](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Follow a Linux application container using containerd and runc. Its Pod sandbox exists, prerequisite volumes are ready and preceding initialization requirements have been satisfied. Other runtimes can implement the same CRI contract differently.

## 1. Resolve content

The kubelet asks the image service to satisfy the workload's image policy. The runtime can consult a registry, choose the platform manifest and reuse verified layers already in local content storage. A snapshotter supplies a root file system view with the required writable state.

## 2. Describe and create

The kubelet supplies a container configuration and sandbox identity through CRI. Containerd records the container and prepares execution metadata. Its runtime integration and shim arrange an OCI specification containing arguments, credentials, namespace references, mounts and resource controls. The low-level runtime establishes the process environment.

## 3. Start and observe

The start operation lets the program execute. The shim and runtime track exit and output. Kubelet reconciles reported state and begins applicable probes, then writes Pod status through the API. A created container can fail to start. A started process can fail readiness without exiting.

## Remember

Image materialization, container metadata, an executing task and a ready application are four distinct outcomes.

## Related explanations

- [14.04 · OCI, runc and process creation](../14-linux-and-container-internals/04-oci.md)
- [14.05 · Kubelet, CRI and containerd](../14-linux-and-container-internals/05-runtime.md)
- [15.03 · Container streams, node logs and retention](../15-kubernetes-observability/03-logs.md)

## Primary references

- [containerd CRI architecture](https://github.com/containerd/containerd/blob/main/docs/cri/architecture.md)
- [OCI runtime lifecycle](https://github.com/opencontainers/runtime-spec/blob/main/runtime.md)

---

**Previous** · [17.05 · A Pod finds a node](../17-kubernetes-internal-lifecycles/05-schedule.md)

**Next** · [17.07 · Network setup for a new sandbox](../17-kubernetes-internal-lifecycles/07-network.md)
