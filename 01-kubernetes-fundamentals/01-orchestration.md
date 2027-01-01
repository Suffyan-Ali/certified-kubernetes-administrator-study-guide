# 01.01 · Orchestration and the unit of work

[01 · Kubernetes fundamentals](../01-kubernetes-fundamentals/README.md) · [Supporting theory](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

An application can be packaged with its libraries as a container image. Starting one copy is straightforward. Keeping a useful number of healthy copies reachable while computers fail and software changes is the orchestration problem.

## What a cluster provides

A cluster is a set of machines managed through one Kubernetes API. A machine registered to run work is a node. A container packages a process environment. A Pod groups one or more tightly coupled containers on one node. They share a network identity and can share chosen volumes. Kubernetes schedules the Pod as one unit.

## Where recovery happens

A worker can restart a failed container in its existing Pod. If a machine disappears, a workload controller may arrange a replacement Pod on another machine. A Service gives clients a stable way to find changing backends. Recovery still needs spare capacity, available images and accessible data. Kubernetes cannot infer how to repair corrupt application records.

## A checkout service at peak time

Three copies across independent nodes can continue serving when one node fails. Three copies on the same node share one failure. Three independent front ends still fail together if they require the same unavailable payment database. Availability is a property of the entire dependency path.

## What Kubernetes leaves to other systems

A cluster reconciles the resources submitted to it. Source compilation, image publication, historical log storage and application-level replication require additional choices. For example, a container restart can restore a process after a crash, but only application-specific recovery can determine whether an interrupted financial transfer was committed. This boundary explains why orchestration and business correctness must be designed together.

## Remember

Count independent places a workload can survive as well as the number of running copies.

## Related explanations

- [02.01 · Control plane and worker responsibilities](../02-kubernetes-architecture/01-cluster.md)
- [06.01 · Pods and container lifecycle](../06-kubernetes-workloads/01-pods.md)
- [17.01 · From kubectl apply to Running and Ready](../17-kubernetes-internal-lifecycles/01-apply.md)

## Primary references

- [Overview · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/)
- [Pods · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/)

---

**Previous** · [Study route](../STUDY-ROADMAP.md)

**Next** · [01.02 · Declarative intent and imperative operations](../01-kubernetes-fundamentals/02-management.md)
