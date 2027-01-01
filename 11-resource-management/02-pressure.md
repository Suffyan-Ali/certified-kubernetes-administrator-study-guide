# 11.02 · Quality of service and pressure eviction

[11 · Resources and autoscaling](../11-resource-management/README.md) · [Objective links · W5](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Quality of Service, or QoS, classifies Pods by declared CPU and memory resources. It helps explain behavior under pressure. Priority, actual consumption and the scarce resource also influence the outcome.

## Three classes

Under standard container-level accounting, Guaranteed requires positive CPU and memory requests equal to their limits for every relevant container. BestEffort has no CPU or memory requests or limits. Other combinations are Burstable. One unbudgeted companion can change the classification of an otherwise Guaranteed Pod. With the beta Pod-level resources feature, applicable Pod-wide budgets also affect the rules. The reported status is the direct classification.

## Node signals and thresholds

The kubelet evaluates signals such as available memory, file system space, free inodes and process IDs. A soft threshold needs a sustained breach for its configured grace period. A hard threshold can trigger immediate reclamation. The kubelet can try to recover node-level resources before evicting Pods. Pressure conditions and taints can also discourage further placement.

## Choosing what to remove

For relevant resources kubelet considers whether use exceeds requests, then Pod priority and consumption relative to requests. Disk pressure does not follow a simple CPU and memory QoS ordering. A kubelet pressure eviction is separate from a kernel OOM kill and from an API eviction. A disruption budget does not prevent a node from reclaiming resources in an emergency.

## A companion changes the effective class

An application declares 1 CPU and 1 GiB for both its requests and limits. A monitoring companion has a CPU request but no matching memory reservation. Under container-level accounting the shared Pod is Burstable. Selecting only the business container in a dashboard can hide the difference. A QoS class is a property of the admitted Pod.

## Remember

QoS is one signal. Identify the scarce resource and the actor choosing the victim.

## Related explanations

- [06.02 · Init, sidecar and ephemeral containers](../06-kubernetes-workloads/02-companions.md)
- [14.02 · Namespaces, cgroups and container isolation](../14-linux-and-container-internals/02-isolation.md)
- [15.03 · Container streams, node logs and retention](../15-kubernetes-observability/03-logs.md)

## Primary references

- [Pod Quality of Service Classes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/pod-qos/)
- [Node-pressure Eviction · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/)

---

**Previous** · [11.01 · CPU scheduling, memory and limits](../11-resource-management/01-limits.md)

**Next** · [11.03 · LimitRange and ResourceQuota admission](../11-resource-management/03-admission.md)
