# 17.12 · A rolling update replaces old capacity

[17 · Internal lifecycles](../17-kubernetes-internal-lifecycles/README.md) · [Objective links · W1](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A six-replica Deployment changes image with maxSurge two and maxUnavailable one. The intended transition can temporarily plan eight non-terminating replicas and aims to preserve five available copies under normal rollout decisions.

## 1. Create a new population

The Deployment controller observes a changed template, identifies a new revision and can scale a new ReplicaSet up to two while the old set still has six. ReplicaSet controllers request Pods. Placement may fail if the cluster cannot accommodate the surge.

## 2. Recalculate availability

The new Pods start and report readiness. Any minimum ready interval must elapse before availability credit. The controller repeatedly compares old and new population counts with the budgets. Some old capacity can be removed before a new replica is available if the unavailable allowance permits it. Endpoint publication proceeds independently.

## 3. Complete or stall

When the new set satisfies the target and old replicas are gone, the rollout can complete. Old zero-sized sets can remain for history. A failing startup check can exhaust progress and produce a deadline condition. Returning to a prior template initiates another controlled transition. Existing schema and external changes remain.

## Remember

Rolling replacement is a sequence of bounded count changes interleaved with independent readiness observations.

## Related explanations

- [06.06 · Release strategies and rollback boundaries](../06-kubernetes-workloads/06-rollback.md)
- [07.10 · Gateway API listeners, routes and cross-namespace trust](../07-kubernetes-networking/10-gateway.md)
- [09.01 · ConfigMaps and configuration delivery](../09-configuration-management/01-configmaps.md)

## Primary references

- [Deployments · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Liveness, Readiness, and Startup Probes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/probes/)

---

**Previous** · [17.11 · A volume reaches the container](../17-kubernetes-internal-lifecycles/11-mount.md)

**Next** · [17.13 · A Pod is deleted gracefully](../17-kubernetes-internal-lifecycles/13-delete.md)
