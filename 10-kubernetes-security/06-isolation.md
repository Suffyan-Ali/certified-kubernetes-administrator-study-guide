# 10.06 · Security contexts, capabilities and privilege

[10 · Security and access control](../10-kubernetes-security/README.md) · [Supporting theory](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A security context describes the operating-system identity and privileges a container should receive. Pod-level settings supply supported defaults. Container-level settings refine or override applicable values for a particular process.

## Users, groups and files

A numeric runAsUser sets the process identity. runAsNonRoot expresses a restriction and may prevent launch if the runtime identity cannot be verified appropriately. Group settings affect access to shared files. A supported volume can use fsGroup or delegate ownership handling to the CSI driver. A read-only root file system still permits writing to separately writable mounts.

## Capabilities and privilege escalation

Linux capabilities divide selected privileged operations into individual powers. Dropping broad capabilities limits what a process can do even if its image contains administrative tools. The allowPrivilegeEscalation setting controls whether execution can acquire additional privilege through mechanisms such as set-user-ID binaries. A privileged container receives much wider access and can bypass normal confinement.

## System-call and host boundaries

Seccomp filters system calls. A runtime default profile can reduce available kernel operations. SELinux and AppArmor can further mediate access under host policy. Exposing host namespaces, device nodes or powerful sockets can defeat separation. An image processor needing a temporary directory can receive a dedicated writable volume while keeping its program files immutable.

## Remember

Consider the identity, permitted operations, host exposure and writable paths independently.

## Related explanations

- [14.01 · Kernel boundaries, processes and system calls](../14-linux-and-container-internals/01-kernel.md)
- [14.02 · Namespaces, cgroups and container isolation](../14-linux-and-container-internals/02-isolation.md)

## Primary references

- [Configure a Security Context for a Pod or Container · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/configure-pod-container/security-context/)
- [capabilities(7) - Linux manual page](https://man7.org/linux/man-pages/man7/capabilities.7.html)
- [Security Checklist · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/security/security-checklist/)

---

**Previous** · [10.05 · Node authorization and NodeRestriction](../10-kubernetes-security/05-nodes.md)

**Next** · [10.07 · Pod Security Standards and policy enforcement](../10-kubernetes-security/07-standards.md)
