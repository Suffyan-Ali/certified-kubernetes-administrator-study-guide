# 17.07 · Network setup for a new sandbox

[17 · Internal lifecycles](../17-kubernetes-internal-lifecycles/README.md) · [Objective links · N1 A7](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A typical non-host-network Linux Pod needs a shared network environment before its application containers start. The exact device layout is a provider decision. CNI defines how the integration is invoked.

## 1. Sandbox request

Kubelet asks the runtime to create the Pod sandbox through RunPodSandbox. The runtime prepares an isolated network namespace and selects a network configuration. It invokes the appropriate CNI plugin chain with identity, namespace and interface details.

## 2. Network allocation

A plugin can request an address from IP address management, create a virtual interface pair and arrange addresses, routes and host-side connectivity. An agent may distribute routes or install policy. The result includes information the runtime uses when reporting the sandbox. Failed work requires cleanup even if only some steps succeeded.

## 3. Shared access and cleanup

The application containers join that environment. Kubelet reports addresses in Pod status. Controllers can then publish the addresses for discovery when appropriate. A later sandbox replacement can require network setup again. During teardown the runtime requests plugin cleanup so addresses and device state can be released.

## Remember

A sandbox can acquire an address before all route updates, policy or readiness decisions converge.

## Related explanations

- [07.01 · Network namespaces, veth and routes](../07-kubernetes-networking/01-linux.md)
- [14.02 · Namespaces, cgroups and container isolation](../14-linux-and-container-internals/02-isolation.md)
- [07.02 · Pod connectivity, CNI and IP allocation](../07-kubernetes-networking/02-cni.md)

## Primary references

- [CNI specification](https://github.com/containernetworking/cni/blob/main/SPEC.md)
- [Container Runtime Interface (CRI) · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/cri/)

---

**Previous** · [17.06 · A container becomes a running process](../17-kubernetes-internal-lifecycles/06-container.md)

**Next** · [17.08 · Service discovery and endpoint publication](../17-kubernetes-internal-lifecycles/08-service.md)
