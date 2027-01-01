# 16.09 · A node reports NotReady

[16 · Troubleshooting theory](../16-troubleshooting-theory/README.md) · [Objective links · T1](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A monitoring dashboard groups several worker problems as NotReady. The Node's actual Ready condition distinguishes a reported negative result from an absence of trustworthy recent reports.

## False and Unknown

A kubelet can explicitly report that its runtime or network is unhealthy. A control plane that stops receiving heartbeats can eventually mark the condition Unknown. Lease renewal time and the last status transition help distinguish a reporting node with a fault from a silent one.

## One node or one path

One affected host suggests the kubelet, local disk, node identity or its uplink. A synchronized loss across a zone suggests shared routing or a provider dependency. If many node Leases stop updating while application traffic continues, the common API or storage path also deserves attention.

## Effects on replicas

Taints influence scheduling and eventual eviction. Ordinary tolerations can delay replacement. An isolated workload may still be alive. New replicas become useful only after capacity, attachment and readiness conditions succeed.

## Remember

Ready false and missing heartbeats describe different kinds of evidence.

## Related explanations

- [12.01 · Infrastructure readiness and cluster boundaries](../12-cluster-administration/01-foundation.md)
- [14.05 · Kubelet, CRI and containerd](../14-linux-and-container-internals/05-runtime.md)
- [16.11 · A kubelet stops reporting](../16-troubleshooting-theory/11-kubelet.md)

## Primary references

- [Nodes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/nodes/)
- [Leases · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/leases/)

---

**Previous** · [16.08 · A Pod stays Terminating](../16-troubleshooting-theory/08-terminating.md)

**Next** · [16.10 · Pressure eviction and local disk exhaustion](../16-troubleshooting-theory/10-pressure.md)
