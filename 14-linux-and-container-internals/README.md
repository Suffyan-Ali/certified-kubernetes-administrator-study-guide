# 14 · Linux and the container runtime

[Guide](../README.md) · [Syllabus](../SYLLABUS.md) · [Glossary](../GLOSSARY.md) · [Objective map](../COVERAGE-MATRIX.md)

Connect an API declaration to a real process. Follow the boundaries between CRI, containerd, OCI and the kernel.

**Useful background** · Pods, images, kubelet and resource requirements

## Chapter index

- [14.01 · Kernel boundaries, processes and system calls](../14-linux-and-container-internals/01-kernel.md)
- [14.02 · Namespaces, cgroups and container isolation](../14-linux-and-container-internals/02-isolation.md)
- [14.03 · Images, layers and OverlayFS](../14-linux-and-container-internals/03-images.md)
- [14.04 · OCI, runc and process creation](../14-linux-and-container-internals/04-oci.md)
- [14.05 · Kubelet, CRI and containerd](../14-linux-and-container-internals/05-runtime.md)

## Illustrated explanations

- [14.05 · Kubelet, CRI and containerd](../14-linux-and-container-internals/05-runtime.md)

## Revision notes

- [14.01](../14-linux-and-container-internals/01-kernel.md) · Container behavior still follows process identity, system call, signal and memory rules.
- [14.02](../14-linux-and-container-internals/02-isolation.md) · Visibility, accounting and authority are different dimensions of container isolation.
- [14.03](../14-linux-and-container-internals/03-images.md) · An image identifies starting files. A writable layer and a mounted volume have independent lifetimes.
- [14.04](../14-linux-and-container-internals/04-oci.md) · The OCI runtime consumes a prepared execution description. Higher layers own images and Kubernetes intent.
- [14.05](../14-linux-and-container-internals/05-runtime.md) · The kubelet speaks CRI. Containerd coordinates resources. An OCI runtime creates the Linux process.

## Primary references

- [namespaces(7) - Linux manual page](https://man7.org/linux/man-pages/man7/namespaces.7.html)
- [capabilities(7) - Linux manual page](https://man7.org/linux/man-pages/man7/capabilities.7.html)
- [Control Group v2 · The Linux Kernel  documentation](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [execve(2) - Linux manual page](https://man7.org/linux/man-pages/man2/execve.2.html)
- [About cgroup v2 · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/cgroups/)
- [Control CPU Management Policies on the Node · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/cpu-management-policies/)
- [Images · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/containers/images/)
- [OCI image specification](https://github.com/opencontainers/image-spec)
- [Overlay Filesystem · The Linux Kernel  documentation](https://docs.kernel.org/filesystems/overlayfs.html)
- [OCI runtime lifecycle](https://github.com/opencontainers/runtime-spec/blob/main/runtime.md)
- [OCI runc implementation](https://github.com/opencontainers/runc)
- [containerd runtime v2 and shims](https://github.com/containerd/containerd/blob/main/docs/runtime-v2.md)
- [runtime-spec/config.md at main · opencontainers/runtime-spec · GitHub](https://github.com/opencontainers/runtime-spec/blob/main/config.md)
- [Container Runtime Interface (CRI) · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/cri/)
- [containerd CRI architecture](https://github.com/containerd/containerd/blob/main/docs/cri/architecture.md)
- [Container Runtimes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Updated: Dockershim Removal FAQ · Kubernetes](https://kubernetes.io/blog/2022/02/17/dockershim-faq/)

---

**Continue** · [15 · Observability and evidence](../15-kubernetes-observability/README.md)
