# 17.16 · A horizontal autoscaler closes the loop

[17 · Internal lifecycles](../17-kubernetes-internal-lifecycles/README.md) · [Objective links · W3](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A worker queue grows and resource usage rises. A HorizontalPodAutoscaler targets a Deployment. The algorithm is periodic. A backlog can keep growing while an earlier scaling decision works its way through the cluster.

## 1. Observe and calculate

Kubelets supply samples to a resource metrics provider. The HPA controller reads the target's scale information and identifies relevant Pods using its selector. It retrieves current metrics and calculates a recommendation. For six replicas at 80% against a 60% target, the basic proportional calculation recommends eight.

## 2. Apply safeguards

Readiness, missing data, tolerance, bounds, stabilization and rate policies can adjust the result. With several metrics the controller considers the largest usable recommendation. It updates the target's scale subresource when a change is warranted. This is an API write subject to ordinary authorization and concurrency.

## 3. Receive feedback

The Deployment and ReplicaSet controllers request new Pods. The scheduler and kubelets establish usable capacity. New replicas receive traffic and later produce samples. A quota rejection can leave the desired count at eight while only six Pods exist. Scaling demand and scaling success should therefore be observed separately.

## Remember

The recommendation uses past measurements. The next feedback arrives after placement and readiness delays.

## Related explanations

- [05.03 · Resource fit and effective requests](../05-kubernetes-scheduling/03-fit.md)
- [06.02 · Init, sidecar and ephemeral containers](../06-kubernetes-workloads/02-companions.md)
- [11.01 · CPU scheduling, memory and limits](../11-resource-management/01-limits.md)

## Primary references

- [Horizontal Pod Autoscaling · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)
- [Resource metrics pipeline · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/)

---

**Previous** · [17.15 · Node failure and replacement work](../17-kubernetes-internal-lifecycles/15-failure.md)

**Next** · [17.17 · Identity becomes an authorization decision](../17-kubernetes-internal-lifecycles/17-auth.md)
