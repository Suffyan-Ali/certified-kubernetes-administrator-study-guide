# 06.10 · Voluntary disruption and availability budgets

[06 · Workloads and availability](../06-kubernetes-workloads/README.md) · [Objective links · W4](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A PodDisruptionBudget, or PDB, limits how many selected healthy replicas can be voluntarily disrupted through the eviction API. The aim is to preserve service while administrators perform ordinary maintenance.

## How the allowance is determined

A selector identifies the protected Pods. A budget sets either `minAvailable` or `maxUnavailable`. The disruption controller evaluates expected scale and healthy members, accounting for pending disruptions. With five expected healthy replicas and a minimum of four, one voluntary eviction may be allowed. If one member is already unavailable the allowance normally falls to zero.

## What honors the budget

A normal drain uses eviction requests where appropriate and can wait for a permitted disruption. A machine crash cannot wait. Direct Pod deletion can bypass the budget. Deployment rolling replacement is controlled by its own strategy. An unhealthy Pod's eligibility also depends on the budget's unhealthy eviction policy.

## A blocked maintenance window

A three-member service requires all three available. An administrator cannot voluntarily remove one healthy member under that budget. Extra replicas help only if the application supports them, a new node can host them and the budget arithmetic produces an allowance. A permanent lack of spare capacity is a design constraint.

## Remember

An eviction budget controls a specific request path. It cannot supply missing capacity or prevent involuntary loss.

## Related explanations

- [12.03 · Node registration, health and maintenance](../12-cluster-administration/03-nodes.md)
- [16.25 · A cluster upgrade stalls partway](../16-troubleshooting-theory/25-upgrade.md)

## Primary references

- [Disruptions · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/disruptions/)
- [API-initiated Eviction · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/api-eviction/)
- [Deployments · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/deployment/)

---

**Previous** · [06.09 · Garbage collection, finalizers and termination](../06-kubernetes-workloads/09-deletion.md)

**Next** · [07.01 · Network namespaces, veth and routes](../07-kubernetes-networking/01-linux.md)
