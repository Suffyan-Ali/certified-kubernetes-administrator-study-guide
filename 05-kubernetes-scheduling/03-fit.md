# 05.03 · Resource fit and effective requests

[05 · Scheduling and placement](../05-kubernetes-scheduling/README.md) · [Objective links · W5](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A request describes the resources a workload needs accounted for during placement. A limit describes a runtime constraint where supported. Node capacity is the total reported resource. Allocatable is what remains available for Pods after system reservations.

## Effective per-Pod demand

For ordinary concurrent containers, sum requests per resource. For sequential standard init containers, consider the largest initialization requirement and the concurrent running sum, taking the larger for each resource. Restartable init sidecars continue through later stages, so count them wherever they overlap. Account for Pod overhead. A declared Pod-level budget can replace the aggregate for supported resources. That API is beta in v1.37.

## A numerical example

Two application containers request 300 and 400 millicores. An ordinary initializer requests 900 millicores and finishes first. With no overhead or overlapping sidecars the scheduler accounts for 900 millicores. The letter m means one thousandth of a CPU. Very low observed CPU use after initialization does not reduce the declared fit requirement.

## Fragmented accelerators

Two workers each have two allocatable, unrequested GPUs remaining. A single Pod asks for four standard device-plugin GPUs. Each worker fails the fit test independently. A different distributed application could use two cooperating Pods if it supports that architecture. Increasing priority cannot combine devices across machines.

## A sidecar calculation

Suppose a 200m restartable init container starts first and continues while an 800m ordinary initializer runs. The application later needs 600m. The initialization peak is 1000m. The steady total is 800m. Without other adjustments the larger figure determines CPU fit. If the 200m sidecar came after the ordinary initializer, the overlap would differ. Container order matters for this calculation.

## Remember

Resource fit is evaluated for a complete Pod against capacity on one candidate node.

## Related explanations

- [06.02 · Init, sidecar and ephemeral containers](../06-kubernetes-workloads/02-companions.md)
- [11.01 · CPU scheduling, memory and limits](../11-resource-management/01-limits.md)
- [17.16 · A horizontal autoscaler closes the loop](../17-kubernetes-internal-lifecycles/16-scale.md)

## Primary references

- [Resource Management for Pods and Containers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Sidecar Containers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)
- [Kubernetes Scheduler · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/)

---

**Previous** · [05.02 · Framework plugins, profiles and custom schedulers](../05-kubernetes-scheduling/02-framework.md)

**Next** · [05.04 · Selectors, affinity and topology spread](../05-kubernetes-scheduling/04-affinity.md)
