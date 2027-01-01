# 15.04 · Prometheus, Grafana and monitoring design

[15 · Observability and evidence](../15-kubernetes-observability/README.md) · [Objective links · T3](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Monitoring relates observations to a service objective. A time series is a sequence of samples with a metric name and one set of labels. Prometheus collects and queries series. Grafana can present results from Prometheus and other data sources.

## Collection and storage

Prometheus commonly discovers targets, relabels their metadata and scrapes endpoints at intervals. It stores samples in a time-series database. A scrape failure means that the collector could not obtain that measurement. The workload could still be serving users. Recording rules can precompute frequent queries. Alert rules evaluate sustained conditions and can send results to Alertmanager for routing and deduplication.

## Choosing measurements

A counter accumulates events and can reset when a process restarts. A rate over a suitable period estimates throughput. A gauge reports a value such as queue depth. A histogram groups observations into buckets so a distribution or approximate percentile can be estimated. Combining rates before calculating a service error ratio avoids giving quiet replicas the same weight as busy ones.

## Useful dashboards

A Grafana view can align request rate, failure ratio, latency, saturation and rollout timing. A shared time range is essential. Per-request identifiers make poor metric labels because they create unbounded series. Store that detail in logs or traces. An alert about slow checkout should connect to an affected operation and meaningful threshold.

## Remember

Look for user impact, then correlate it with saturation and change history.

## Related explanations

- [03.08 · API Priority and Fairness](../03-api-server-and-api-internals/08-apf.md)
- [16.23 · The API responds but changes stall](../16-troubleshooting-theory/23-control.md)
- [15.05 · Distributed traces and cross-layer correlation](../15-kubernetes-observability/05-traces.md)

## Primary references

- [Metrics For Kubernetes System Components · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/cluster-administration/system-metrics/)
- [Overview · Prometheus](https://prometheus.io/docs/introduction/overview/)
- [Dashboards · Grafana documentation](https://grafana.com/docs/grafana/latest/dashboards/)

---

**Previous** · [15.03 · Container streams, node logs and retention](../15-kubernetes-observability/03-logs.md)

**Next** · [15.05 · Distributed traces and cross-layer correlation](../15-kubernetes-observability/05-traces.md)
