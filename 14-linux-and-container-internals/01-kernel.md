# 14.01 · Kernel boundaries, processes and system calls

[14 · Linux and the container runtime](../14-linux-and-container-internals/README.md) · [Supporting theory](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A container ultimately runs processes. On a typical Linux node those processes share the host kernel. User space holds applications and libraries. Kernel space controls privileged operations such as memory mapping, network access and scheduling.

## System calls and descriptors

A process requests an operation through a system call. Opening a file can return a small descriptor number meaningful to that process. Reads and writes use that descriptor. The kernel resolves paths through the process's mount view and checks credentials and access policy. A path visible in one container can resolve differently in another even on the same host.

## Process lifetime and PID 1

A parent can create a child, and exec replaces a process image with a program. A terminated child leaves status for its parent to collect. The first process in a PID namespace has special responsibilities including reaping orphaned children. A wrapper that neither forwards a stop signal nor replaces itself with the application can prevent graceful shutdown.

## Isolation limits

The kernel schedules runnable threads rather than entire Pods as one indivisible CPU task. Kernel memory management maps virtual pages and can reclaim caches. A kernel fault or compromised host can affect many containers. Virtual machines generally introduce a separate guest kernel. Some sandboxed runtimes change the usual host-kernel relationship.

## Remember

Container behavior still follows process identity, system call, signal and memory rules.

## Related explanations

- [10.06 · Security contexts, capabilities and privilege](../10-kubernetes-security/06-isolation.md)
- [14.02 · Namespaces, cgroups and container isolation](../14-linux-and-container-internals/02-isolation.md)

## Primary references

- [namespaces(7) - Linux manual page](https://man7.org/linux/man-pages/man7/namespaces.7.html)
- [capabilities(7) - Linux manual page](https://man7.org/linux/man-pages/man7/capabilities.7.html)
- [Control Group v2 · The Linux Kernel  documentation](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [execve(2) - Linux manual page](https://man7.org/linux/man-pages/man2/execve.2.html)

---

**Previous** · [13.04 · Extension contracts across the cluster](../13-kubernetes-extensibility/04-interfaces.md)

**Next** · [14.02 · Namespaces, cgroups and container isolation](../14-linux-and-container-internals/02-isolation.md)
