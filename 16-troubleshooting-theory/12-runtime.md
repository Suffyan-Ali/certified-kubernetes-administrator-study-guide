# 16.12 · The runtime cannot create a sandbox

[16 · Troubleshooting theory](../16-troubleshooting-theory/README.md) · [Objective links · T2](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Several unrelated new Pods fail on one worker before application creation. Existing containers still answer traffic. The common operation is establishing new runtime environments.

## The CRI boundary

A failed connection to the configured runtime socket indicates a service or endpoint problem. A version mismatch can prevent the kubelet from using the required CRI. A successful connection followed by a sandbox failure narrows the search to runtime prerequisites, sandbox image retrieval, namespace setup or delegated networking.

## CNI inside a runtime error

The runtime can return a failure originating in a network plugin. A missing network configuration, unavailable node agent or empty address pool can all surface as a sandbox creation event. The outer RPC error identifies the caller's boundary. The nested reason identifies the failed dependency.

## Continuity of old tasks

A shim can keep an existing task alive while the higher-level daemon is unavailable. Neither this continuity nor an old successful Pod startup proves that a new sandbox can be created now. A complete recovery requires both management communication and fresh sandbox creation.

## Remember

Separate failure to reach CRI from a failure returned by a reachable runtime.

## Related explanations

- [07.02 · Pod connectivity, CNI and IP allocation](../07-kubernetes-networking/02-cni.md)
- [07.03 · Overlays, underlays, Calico and Cilium](../07-kubernetes-networking/03-routing.md)
- [17.07 · Network setup for a new sandbox](../17-kubernetes-internal-lifecycles/07-network.md)

## Primary references

- [Container Runtime Interface (CRI) · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/cri/)
- [containerd CRI architecture](https://github.com/containerd/containerd/blob/main/docs/cri/architecture.md)

---

**Previous** · [16.11 · A kubelet stops reporting](../16-troubleshooting-theory/11-kubelet.md)

**Next** · [16.13 · DNS fails for one workload](../16-troubleshooting-theory/13-dns.md)
