# 06.02 · Init, sidecar and ephemeral containers

[06 · Workloads and availability](../06-kubernetes-workloads/README.md) · [Objective links · W4](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Containers in one Pod share a network namespace and can share selected volumes. They need not share a root file system or a process namespace. The type of companion determines how its startup, completion and failure affect the workload.

## Ordinary init containers

These run sequentially before the application. Each must complete successfully before the next ordinary stage can proceed. A failed initialization can be retried according to restart policy. Initialization must tolerate partial output from a previous attempt. Waiting indefinitely for a dependency that itself needs this Pod produces a startup deadlock.

## Long-lived sidecars

A native sidecar is an init container with container-level `restartPolicy: Always`. It starts in sequence but continues running. A startup probe can define when later initialization may proceed. Its readiness can affect the Pod. Native sidecars are stable since v1.33. They can remain for application shutdown and then stop in reverse declaration order. They do not keep a completed Job alive like a never-ending ordinary app container could.

## Ephemeral containers

An authorized diagnostic container can be added to a live Pod through a special subresource. It is temporary and is not restarted like an application container. It can observe sensitive shared state. Admission, privileges and access to the subresource matter even when the original application has a small image.

## Remember

Choose the container type by its dependency, running lifetime and effect on completion.

## Related explanations

- [05.03 · Resource fit and effective requests](../05-kubernetes-scheduling/03-fit.md)
- [11.01 · CPU scheduling, memory and limits](../11-resource-management/01-limits.md)
- [17.16 · A horizontal autoscaler closes the loop](../17-kubernetes-internal-lifecycles/16-scale.md)

## Primary references

- [Init Containers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/init-containers/)
- [Sidecar Containers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)
- [Ephemeral Containers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/ephemeral-containers/)
- [KEP 753 · Native sidecars](https://github.com/kubernetes/enhancements/tree/master/keps/sig-node/753-sidecar-containers)

---

**Previous** · [06.01 · Pods and container lifecycle](../06-kubernetes-workloads/01-pods.md)

**Next** · [06.03 · Startup, readiness and liveness probes](../06-kubernetes-workloads/03-probes.md)
