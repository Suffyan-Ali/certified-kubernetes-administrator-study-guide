# 11.04 · Horizontal scaling and the metrics pipeline

[11 · Resources and autoscaling](../11-resource-management/README.md) · [Objective links · W3 T3](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A HorizontalPodAutoscaler, or HPA, is a feedback controller. It observes a metric and changes the desired replica count of a resource exposing a scale interface. That target's own controllers create or remove Pods.

## Where measurements come from

A typical resource pipeline starts with node and container statistics exposed by kubelet. Metrics Server gathers recent samples and serves the resource metrics API through aggregation. Custom and external metrics can arrive through separate adapters. A CPU utilization target divides measured CPU use by the corresponding request. Missing requests can make utilization undefined. A raw value target has different units.

## Replica arithmetic

The basic recommendation rounds up current replicas multiplied by the observed-to-target ratio. Four replicas averaging 75% against a 50% target suggest six. Tolerance, readiness, missing samples, bounds and configured rates can change the result. For multiple metrics the controller generally takes the highest valid recommendation. A failed metric can prevent an otherwise proposed downscale.

## Time and stability

Metrics arrive over windows. Newly starting Pods can distort samples. Conservative assumptions reduce the effect of missing data. A downscale stabilization window can retain a higher recent recommendation to avoid rapid oscillation. A higher desired count reaches the application only after quota, scheduling, image startup and readiness allow the additional capacity.

## Utilization and raw targets

Four identical Pods each request 500m and use 250m. Utilization is 50%. If only requests double, the same load becomes 25%. An average raw target of 250m describes the underlying measurement instead. A queue-depth signal can be more informative for a consumer limited by a downstream database where additional idle CPU does little to reduce latency.

## Mechanism diagram

```mermaid
flowchart TD
 A["Pod resource samples"] --> M["Metric provider"]
 M --> C["HPA controller"]
 T["Current scale and selector"] --> C
 C --> D{"Change after safeguards?"}
 D -->|No| E["Wait for next period"]
 D -->|Yes| F["Write scale subresource"]
 F --> G["Workload controllers"]
 G --> H["Pods start and receive traffic"]
 H --> A
 E --> C
```

## Remember

The HPA changes demand for replicas. The rest of the cluster determines when they serve.

## Related explanations

- [11.05 · Vertical adjustment and node capacity](../11-resource-management/05-capacity.md)
- [15.01 · Metrics Server, resource signals and health](../15-kubernetes-observability/01-metrics.md)
- [17.16 · A horizontal autoscaler closes the loop](../17-kubernetes-internal-lifecycles/16-scale.md)

## Primary references

- [Horizontal Pod Autoscaling · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)
- [Metrics Server](https://github.com/kubernetes-sigs/metrics-server)
- [Resource metrics pipeline · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/)

---

**Previous** · [11.03 · LimitRange and ResourceQuota admission](../11-resource-management/03-admission.md)

**Next** · [11.05 · Vertical adjustment and node capacity](../11-resource-management/05-capacity.md)
