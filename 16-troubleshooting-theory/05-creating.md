# 16.05 · ContainerCreating without a process

[16 · Troubleshooting theory](../16-troubleshooting-theory/README.md) · [Objective links · T2](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

An assigned Pod shows ContainerCreating for several minutes. This is a waiting reason within the Pod status. It covers several operations before the application becomes a running process.

## Preparation dependencies

The kubelet needs usable storage, a functioning runtime, a sandbox and suitable network configuration. The workload may also require credentials and configuration. FailedMount suggests a storage or projection problem. FailedCreatePodSandBox points toward the runtime, network plugin or isolation setup. Some configuration errors instead surface as CreateContainerConfigError.

## Scope narrows the cause

If only consumers of one claim fail across reschedules, the shared storage dependency stands out. If unrelated new Pods fail on one machine while older Pods remain healthy, a broken node plugin or exhausted address pool is more likely.

## Missing logs

An application has no current standard output until its process runs. The relevant evidence belongs to the node, events, driver and runtime at the time of creation. A working image cache alone cannot compensate for an absent required configuration source.

## Remember

During creation, identify the earliest missing prerequisite before expecting application logs.

## Related explanations

- [09.01 · ConfigMaps and configuration delivery](../09-configuration-management/01-configmaps.md)
- [09.02 · Secrets, projection and encryption at rest](../09-configuration-management/02-secrets.md)
- [17.12 · A rolling update replaces old capacity](../17-kubernetes-internal-lifecycles/12-rollout.md)

## Primary references

- [Pod Lifecycle · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Network Plugins · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/)
- [Introduction - Kubernetes CSI Developer Documentation](https://kubernetes-csi.github.io/docs/)

---

**Previous** · [16.04 · ImagePullBackOff and delayed recovery](../16-troubleshooting-theory/04-backoff.md)

**Next** · [16.06 · CrashLoopBackOff and repeated exits](../16-troubleshooting-theory/06-crash.md)
