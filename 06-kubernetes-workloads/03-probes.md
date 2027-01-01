# 06.03 · Startup, readiness and liveness probes

[06 · Workloads and availability](../06-kubernetes-workloads/README.md) · [Objective links · W4](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Probes are checks the kubelet uses to distinguish slow initialization, temporary inability to serve and a process that needs replacement. Each check should measure the condition that its consequence can actually improve.

## Startup and liveness

A startup probe delays normal liveness and readiness probing until it succeeds. Repeated startup failure can trigger termination. Liveness failure can also lead the kubelet to stop the affected container. Restart policy determines what happens next. Replacing a container leaves the surrounding Pod identity intact.

## Readiness and routing

Repeated readiness failure changes a condition. That change travels through status, EndpointSlices and the traffic implementation. The process can continue working and later become ready again. Existing connections may outlive the change. A TCP check proves that a port accepts connections. HTTP, gRPC or an in-container command can express a stronger application contract.

## Avoiding a cascading failure

A database outage causes every instance's liveness URL to return an error. All instances restart and lose warm caches, adding load when the database recovers. A shallow liveness check can detect local deadlock. A separate readiness check can express whether this instance can do useful work. Thresholds, timeouts and periods determine sensitivity.

## Time budgets and check semantics

A startup probe attempted roughly every ten seconds with a failure threshold of thirty gives a slow application a window on the order of five minutes. Scheduling delay, timeouts and actual check timing affect the observed interval. HTTP probes normally accept response codes from 200 through 399. A redirect can succeed even when its destination would fail an end-user operation. The meaning of the endpoint matters.

## Mechanism diagram

```mermaid
flowchart TD
 A["Container started"] --> B{"Startup passed or absent?"}
 B -->|"Still starting"| B
 B -->|"Failure threshold"| T["Stop container"]
 B -->|Yes| C["Periodic checks"]
 C --> D{"Ready?"}
 C --> L{"Live?"}
 D -->|No| E["Withdraw normal eligibility"]
 D -->|Yes| F["Evaluate Pod readiness gates"]
 L -->|"Failure threshold"| T
 L -->|Yes| C
 T --> R{"Restart policy permits?"}
 R -->|Yes| A
 R -->|No| X["Terminated"]
```

## Remember

Startup controls when checks matter, readiness influences traffic, and liveness can trigger process replacement.

## Related explanations

- [06.01 · Pods and container lifecycle](../06-kubernetes-workloads/01-pods.md)
- [16.06 · CrashLoopBackOff and repeated exits](../16-troubleshooting-theory/06-crash.md)
- [17.01 · From kubectl apply to Running and Ready](../17-kubernetes-internal-lifecycles/01-apply.md)

## Primary references

- [Liveness, Readiness, and Startup Probes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/probes/)
- [Pod Lifecycle · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)

---

**Previous** · [06.02 · Init, sidecar and ephemeral containers](../06-kubernetes-workloads/02-companions.md)

**Next** · [06.04 · ReplicaSets, ownership and adoption](../06-kubernetes-workloads/04-replicas.md)
