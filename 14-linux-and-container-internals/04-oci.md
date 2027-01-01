# 14.04 · OCI, runc and process creation

[14 · Linux and the container runtime](../14-linux-and-container-internals/README.md) · [Objective links · A7](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

The Open Container Initiative separates the format of image content from the contract for running a process. A low-level runtime such as runc can create a Linux container from a prepared runtime bundle. It has no need to understand a Deployment or Service.

## Preparing a bundle

A higher-level runtime arranges a root file system and an OCI runtime specification. The specification can include arguments, working directory, user IDs, environment, namespaces, mounts, resource controls and security settings. An OCI image configuration and this final runtime configuration are related but different. Kubernetes settings can override image defaults.

## Create, start and exit

During creation, the runtime prepares isolation, filesystem and process state. The created state is distinct from the running state. A start request lets the intended program run. On exit the container enters a stopped state and retains status until cleanup. Runtime hooks can perform integration work at defined points. Failure before start may produce no application output.

## Supervision beyond runc

In a common containerd configuration, a shim mediates the long-lived task and reports exit status. The short-lived runc invocation need not stay attached as the application's parent for its entire lifetime. This design helps running tasks survive some higher-level daemon restarts. It does not protect them from loss of the host kernel.

## Remember

The OCI runtime consumes a prepared execution description. Higher layers own images and Kubernetes intent.

## Related explanations

- [14.05 · Kubelet, CRI and containerd](../14-linux-and-container-internals/05-runtime.md)
- [17.06 · A container becomes a running process](../17-kubernetes-internal-lifecycles/06-container.md)

## Primary references

- [OCI runtime lifecycle](https://github.com/opencontainers/runtime-spec/blob/main/runtime.md)
- [OCI runc implementation](https://github.com/opencontainers/runc)
- [containerd runtime v2 and shims](https://github.com/containerd/containerd/blob/main/docs/runtime-v2.md)
- [runtime-spec/config.md at main · opencontainers/runtime-spec · GitHub](https://github.com/opencontainers/runtime-spec/blob/main/config.md)

---

**Previous** · [14.03 · Images, layers and OverlayFS](../14-linux-and-container-internals/03-images.md)

**Next** · [14.05 · Kubelet, CRI and containerd](../14-linux-and-container-internals/05-runtime.md)
