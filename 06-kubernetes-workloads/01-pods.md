# 06.01 · Pods and container lifecycle

[06 · Workloads and availability](../06-kubernetes-workloads/README.md) · [Objective links · W4](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A Pod is a particular execution environment with one UID and at most one assigned node. A container inside it can be created several times. Pod phase summarizes the overall lifecycle, while each container has a more precise state.

## Phases and conditions

Pending covers both waiting for placement and waiting for containers to be set up. Running means the Pod is bound, its containers have been created and at least one is running, starting or restarting. Succeeded and Failed are terminal outcomes. Unknown indicates that the state cannot be determined. Conditions such as PodScheduled, Initialized, ContainersReady and Ready answer narrower questions.

## Process lifetime

A container status can be Waiting, Running or Terminated. A final exit includes a reason, exit code and timestamps. Restart behavior commonly follows Always, OnFailure or Never. A restart replaces a process and its container instance. A replacement Pod receives a new identity and a fresh lifetime for Pod-scoped data.

## An apparently healthy dashboard

A web process is running but still constructing its index. The Pod can show Running with Ready false. A readiness gate can keep it unready even after its containers pass their own checks. A client needs an actual responsive backend, so phase alone is an insufficient availability signal.

## Readiness gates and custom controllers

A Pod can require an additional status condition from an external controller. For example, a provider may confirm that the Pod is registered with an external target group. Until the corresponding condition is true, healthy containers alone cannot make the Pod Ready. A missing condition writer can therefore stall a rollout despite successful application probes.

## Remember

Distinguish the Pod's lifetime, a container instance and readiness to serve.

## Related explanations

- [01.01 · Orchestration and the unit of work](../01-kubernetes-fundamentals/01-orchestration.md)
- [02.01 · Control plane and worker responsibilities](../02-kubernetes-architecture/01-cluster.md)
- [17.01 · From kubectl apply to Running and Ready](../17-kubernetes-internal-lifecycles/01-apply.md)

## Primary references

- [Pods · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/)
- [Pod Lifecycle · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)

---

**Previous** · [05.06 · Priority, preemption and unsuccessful placement](../05-kubernetes-scheduling/06-preemption.md)

**Next** · [06.02 · Init, sidecar and ephemeral containers](../06-kubernetes-workloads/02-companions.md)
