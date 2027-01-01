# 06.05 · Deployments and rollout arithmetic

[06 · Workloads and availability](../06-kubernetes-workloads/README.md) · [Objective links · W1](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A Deployment coordinates ReplicaSets to move a replicated application from one Pod template to another. Its rollout controller changes the numbers assigned to old and new ReplicaSets. Each ReplicaSet manages its own Pods.

## What creates a revision

A change under `spec.template`, such as a different image reference, normally creates or selects a ReplicaSet for the new template. A generated template hash separates populations. Scaling alone changes counts without making a new template revision. A referenced ConfigMap changing elsewhere does not automatically change the template.

## Surge and unavailable budget

With ten desired replicas, 25% maxSurge rounds up to three and 25% maxUnavailable rounds down to two. The controller can plan for thirteen non-terminating replicas and tries to preserve eight available copies during normal rollout. Terminating Pods can keep using resources beyond this planning envelope. Independent failures can reduce availability further.

## Progress and readiness

New Pods need to become ready and remain so for any configured `minReadySeconds` before counting as available. A broken readiness check can fill the surge allowance and stall replacement. A progress deadline can publish ProgressDeadlineExceeded. Kubernetes does not automatically revert the template merely because this condition appears.

## Understanding rollout counters

Updated replicas match the desired template. Ready replicas satisfy readiness. Available replicas have also met the minimum availability time. A controller can report five updated, four ready and three available without contradiction. Its most recently observed generation matters when a second release has been requested while the first is still progressing.

## Remember

Rollout progress follows available replacements and the configured budget.

## Related explanations

- [02.03 · Controller managers and cloud integration](../02-kubernetes-architecture/03-controllers.md)
- [07.05 · ClusterIP, NodePort and LoadBalancer](../07-kubernetes-networking/05-exposure.md)
- [13.02 · Controller design and the Operator pattern](../13-kubernetes-extensibility/02-operators.md)

## Primary references

- [Deployments · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [ReplicaSet · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/replicaset/)

---

**Previous** · [06.04 · ReplicaSets, ownership and adoption](../06-kubernetes-workloads/04-replicas.md)

**Next** · [06.06 · Release strategies and rollback boundaries](../06-kubernetes-workloads/06-rollback.md)
