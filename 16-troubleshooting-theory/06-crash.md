# 16.06 · CrashLoopBackOff and repeated exits

[16 · Troubleshooting theory](../16-troubleshooting-theory/README.md) · [Objective links · T4](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A container starts, exits and returns after increasing delays. CrashLoopBackOff describes a restart wait. A Pod may still have phase Running during this pattern.

## Exit evidence

A previous termination reason, exit status, start and finish times and previous-instance logs describe the most recent run. A successful exit under Always can cause a loop if an intended one-time task was packaged as a continuously running server. A nonzero exit can indicate an invalid setting or application failure.

## External termination

A kubelet may terminate a process after a failing startup or liveness check. The process can appear healthy until that deadline. An OOM kill can leave the log abruptly truncated. A readiness failure alone does not normally trigger a restart. Repeated fixed-length lifetimes can help distinguish probe-driven stops from immediate exits.

## Why replacing the Pod can mislead

A new Pod can temporarily clear the visible delay while reusing the same failing template. Match the revision and affected container. A logging sidecar may remain healthy through the application's repeated exits, or the reverse.

## Remember

Backoff explains the waiting interval. The previous exit explains why a restart was needed.

## Related explanations

- [06.01 · Pods and container lifecycle](../06-kubernetes-workloads/01-pods.md)
- [06.03 · Startup, readiness and liveness probes](../06-kubernetes-workloads/03-probes.md)
- [17.01 · From kubectl apply to Running and Ready](../17-kubernetes-internal-lifecycles/01-apply.md)

## Primary references

- [Pod Lifecycle · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Logging Architecture · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/cluster-administration/logging/)
- [Liveness, Readiness, and Startup Probes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/probes/)

---

**Previous** · [16.05 · ContainerCreating without a process](../16-troubleshooting-theory/05-creating.md)

**Next** · [16.07 · OOMKilled despite spare node memory](../16-troubleshooting-theory/07-oom.md)
