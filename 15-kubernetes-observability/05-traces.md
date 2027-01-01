# 15.05 · Distributed traces and cross-layer correlation

[15 · Observability and evidence](../15-kubernetes-observability/README.md) · [Supporting theory](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A distributed trace follows one operation through multiple components. A span represents one timed unit within it. Trace identity ties related spans together. Parent and child relationships help explain causal work and overlap.

## Context propagation

An instrumented client creates or receives context and passes it through supported request metadata. A downstream server starts another span. Instrumentation can export spans through an OpenTelemetry collector to a backend. A missing propagation step splits one operation across apparently unrelated traces. Trust boundaries matter because incoming headers can originate outside the cluster.

## Reading elapsed time

A gateway spends 900 milliseconds on checkout. Two backend spans each last 600 milliseconds but run concurrently. Summing them overstates the user delay. The critical path follows dependent work and gaps. Queuing, retries and uninstrumented operations can explain time missing from the visible spans.

## Cluster versus application traces

Supported Kubernetes components can export traces when configured. A control plane trace may show a slow admission call even though the application data plane is fine. Sampling means some paths have no retained trace. A useful investigation aligns trace identifiers with redacted logs and uses metrics to judge prevalence. Payloads and personal identifiers should stay out of attributes.

## Remember

Traces explain the timing of sampled operations. Metrics help determine how widespread the impact is.

## Related explanations

- [15.04 · Prometheus, Grafana and monitoring design](../15-kubernetes-observability/04-monitoring.md)
- [16.14 · Service connections fail intermittently](../16-troubleshooting-theory/14-service.md)

## Primary references

- [Traces For Kubernetes System Components · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/cluster-administration/system-traces/)
- [Traces · OpenTelemetry](https://opentelemetry.io/docs/concepts/signals/traces/)

---

**Previous** · [15.04 · Prometheus, Grafana and monitoring design](../15-kubernetes-observability/04-monitoring.md)

**Next** · [16.01 · Pending after a successful submission](../16-troubleshooting-theory/01-pending.md)
