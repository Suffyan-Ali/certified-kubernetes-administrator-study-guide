# 17.03 · A Deployment creates a new revision

[17 · Internal lifecycles](../17-kubernetes-internal-lifecycles/README.md) · [Objective links · W1](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A new Deployment arrives with an image, selector, Pod template, strategy and desired replica count. No scheduler watches this object in order to create its replicas. The first materialized child is normally a ReplicaSet.

## 1. Observe and classify

An informer notices the Deployment. A worker retrieves its current state and examines related ReplicaSets. It must distinguish the intended revision from older populations. A template-derived hash helps keep generated selectors distinct. The owner reference links the child to the Deployment UID.

## 2. Establish the revision

If there is no suitable current ReplicaSet, the controller asks the API to create one with the appropriate template, labels and initial count. A matching existing set can be reused. The API applies child-specific checks. A temporarily stale local cache must not turn every retry into another unrelated revision.

## 3. Observe progress

ReplicaSet changes drive later reconciliation. The Deployment controller reports updated, ready and available replicas and progress conditions. These counts can differ while startup continues. Once enough replicas are available, the strategy can advance. A paused Deployment can deliberately defer parts of this progression.

## Remember

A Deployment controls populations through ReplicaSets. It reports the progress it has observed so far.

## Related explanations

- [06.04 · ReplicaSets, ownership and adoption](../06-kubernetes-workloads/04-replicas.md)
- [06.05 · Deployments and rollout arithmetic](../06-kubernetes-workloads/05-deployments.md)
- [17.04 · A ReplicaSet restores its target](../17-kubernetes-internal-lifecycles/04-replicas.md)

## Primary references

- [Deployments · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [ReplicaSet · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/replicaset/)

---

**Previous** · [17.02 · The API request and durable response](../17-kubernetes-internal-lifecycles/02-api.md)

**Next** · [17.04 · A ReplicaSet restores its target](../17-kubernetes-internal-lifecycles/04-replicas.md)
