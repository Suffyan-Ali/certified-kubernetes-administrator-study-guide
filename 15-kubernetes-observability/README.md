# 15 · Observability and evidence

[Guide](../README.md) · [Syllabus](../SYLLABUS.md) · [Glossary](../GLOSSARY.md) · [Objective map](../COVERAGE-MATRIX.md)

Choose a signal that can answer a specific question. Compare transient state, retained measurements, logs and traces.

**Useful background** · Workload status, networking, resource measurements

## Chapter index

- [15.01 · Metrics Server, resource signals and health](../15-kubernetes-observability/01-metrics.md)
- [15.02 · Events, status and audit trails](../15-kubernetes-observability/02-events.md)
- [15.03 · Container streams, node logs and retention](../15-kubernetes-observability/03-logs.md)
- [15.04 · Prometheus, Grafana and monitoring design](../15-kubernetes-observability/04-monitoring.md)
- [15.05 · Distributed traces and cross-layer correlation](../15-kubernetes-observability/05-traces.md)

## Illustrated explanations

- [15.03 · Container streams, node logs and retention](../15-kubernetes-observability/03-logs.md)

## Revision notes

- [15.01](../15-kubernetes-observability/01-metrics.md) · Every metric needs an object, a unit, a window and a question it can answer.
- [15.02](../15-kubernetes-observability/02-events.md) · Use status for reported state, events for reported transitions and audit records for API activity.
- [15.03](../15-kubernetes-observability/03-logs.md) · Attribute each line to a stream, container instance, Pod UID, node and time range.
- [15.04](../15-kubernetes-observability/04-monitoring.md) · Look for user impact, then correlate it with saturation and change history.
- [15.05](../15-kubernetes-observability/05-traces.md) · Traces explain the timing of sampled operations. Metrics help determine how widespread the impact is.

## Primary references

- [Resource metrics pipeline · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/)
- [Metrics Server](https://github.com/kubernetes-sigs/metrics-server)
- [Kubernetes API health endpoints · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/health-checks/)
- [kubectl top · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/kubectl/generated/kubectl_top/)
- [Auditing · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/debug/debug-cluster/audit/)
- [Debug Pods · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/debug/debug-application/debug-pods/)
- [Kubernetes API Concepts · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/api-concepts/)
- [Event · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/kubernetes-api/cluster-resources/event-v1/)
- [Logging Architecture · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/cluster-administration/logging/)
- [Container Runtime Interface (CRI) · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/cri/)
- [Metrics For Kubernetes System Components · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/cluster-administration/system-metrics/)
- [Overview · Prometheus](https://prometheus.io/docs/introduction/overview/)
- [Dashboards · Grafana documentation](https://grafana.com/docs/grafana/latest/dashboards/)
- [Traces For Kubernetes System Components · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/cluster-administration/system-traces/)
- [Traces · OpenTelemetry](https://opentelemetry.io/docs/concepts/signals/traces/)

---

**Continue** · [16 · Troubleshooting theory](../16-troubleshooting-theory/README.md)
