# 15.01 · Metrics Server, resource signals and health

[15 · Observability and evidence](../15-kubernetes-observability/README.md) · [Objective links · T3](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A metric is a numerical observation tied to a time and an identity. Kubernetes uses measurements to support automation and diagnosis. A healthy cluster can still host a failing application. A healthy application can briefly outlive a failing control plane.

## From node to API

The kubelet obtains container and node resource statistics using runtime and node facilities. Metrics Server gathers recent CPU and memory observations from kubelets. Through the aggregation layer it serves a resource API for consumers such as the HorizontalPodAutoscaler. It provides a recent view. Long-term incident analysis needs a separate retained time series.

## What the values mean

CPU use is expressed as an average rate over an observation interval. Memory is commonly a working-set estimate at collection time. A dashboard showing 200m for a minute cannot rule out bursts and throttling during short periods. Adding the memory requests of selected Pods measures reserved demand, a different quantity from current use or node free memory.

## Health and impact

An API liveness signal indicates whether a component should continue running. Readiness indicates whether it can serve its intended work. Node conditions summarize reported machine state. User-visible request success and latency belong to the application boundary. A single unavailable metrics endpoint can break autoscaling while ordinary API reads and the application remain healthy.

## What appears in common client views

The figures traditionally displayed by kubectl top are recent resource samples, with availability depending on the metrics API. A node summary can include host work and accounting that do not appear as a simple sum of visible application Pods. The absence of a sample is missing information. A newly started container can report status before any measurement window is complete.

## Remember

Every metric needs an object, a unit, a window and a question it can answer.

## Related explanations

- [11.04 · Horizontal scaling and the metrics pipeline](../11-resource-management/04-hpa.md)
- [11.05 · Vertical adjustment and node capacity](../11-resource-management/05-capacity.md)
- [17.16 · A horizontal autoscaler closes the loop](../17-kubernetes-internal-lifecycles/16-scale.md)

## Primary references

- [Resource metrics pipeline · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/)
- [Metrics Server](https://github.com/kubernetes-sigs/metrics-server)
- [Kubernetes API health endpoints · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/health-checks/)
- [kubectl top · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/kubectl/generated/kubectl_top/)

---

**Previous** · [14.05 · Kubelet, CRI and containerd](../14-linux-and-container-internals/05-runtime.md)

**Next** · [15.02 · Events, status and audit trails](../15-kubernetes-observability/02-events.md)
