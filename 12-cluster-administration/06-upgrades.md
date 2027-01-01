# 12.06 · Upgrades, compatibility and version skew

[12 · Cluster administration and resilience](../12-cluster-administration/README.md) · [Objective links · A4](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

An upgrade temporarily produces a mixed-version system. Version skew policy specifies compatible combinations. It does not guarantee that a particular CNI, storage driver, webhook or application supports the proposed release.

## Compatibility around v1.37

In a uniform v1.37 control plane, the upstream skew policy allows kubelets and kube-proxy no newer than the API server and up to three minor releases older, subject to other constraints. Kube-proxy also has a compatibility range with its local kubelet. Scheduler, controller manager and cloud controller manager normally match the API server and may lag by one minor during transitions. Kubectl can be one minor either side.

## Mixed API servers

The newest and oldest API servers in a highly available control plane may differ by at most one minor. A client reaching either a 1.36 or a 1.37 server must satisfy both constraints. For kubectl the overlap is 1.36 and 1.37. For kubelet the older API server limits the newest eligible node agent. Skew allowances are separate from maintenance support windows.

## Why order matters

Kubeadm minor upgrades must progress through adjacent minor versions. API compatibility comes before newer clients depend on it. Workload capacity must tolerate worker maintenance. Removed API endpoints, changed feature gates, webhook rules and storage conversion can break a release even when binaries satisfy skew. Downgrading binaries alone cannot reliably undo a persisted schema migration.

## Feature gates, APIs and upgrades

A feature gate changes availability of behavior in components that implement it. An API version describes a served representation. A feature can require more than one component to agree. A workload field recognized by a newer API server may still depend on node support. A compatible binary version alone cannot prove consistent gate settings or driver support throughout a mixed fleet.

## Remember

Plan around the intersection of supported versions and the behavior of all integrations.

## Related explanations

- [01.05 · Groups, versions and the API contract](../01-kubernetes-fundamentals/05-versions.md)
- [03.01 · Resource paths, REST and discovery](../03-api-server-and-api-internals/01-rest.md)
- [13.01 · Custom resources, schemas and API evolution](../13-kubernetes-extensibility/01-crds.md)

## Primary references

- [Upgrading kubeadm clusters · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/)
- [Version Skew Policy · Kubernetes](https://kubernetes.io/releases/version-skew-policy/)
- [Deprecated API Migration Guide · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/deprecation-guide/)

---

**Previous** · [12.05 · Certificate lifecycle and cluster recovery](../12-cluster-administration/05-recovery.md)

**Next** · [13.01 · Custom resources, schemas and API evolution](../13-kubernetes-extensibility/01-crds.md)
