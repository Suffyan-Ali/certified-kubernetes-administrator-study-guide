# 03.08 · API Priority and Fairness

[03 · API server and API internals](../03-api-server-and-api-internals/README.md) · [Supporting theory](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

API Priority and Fairness protects the control plane when demand exceeds available request capacity. The design separates categories of traffic so a busy client has less opportunity to crowd out unrelated work.

## Flow classification

A FlowSchema matches requests using the caller and operation. Precedence determines which matching schema wins. The schema points to a priority level. A flow distinguisher, often a user or namespace, helps separate independent callers within that level. This decision governs access to processing time. It does not grant API permission.

## Seats and queues

A limited priority level has a share of concurrent work expressed in seats. An expensive list can occupy more than one seat. A configured set of queues can distribute flows over subsets of queues to reduce collisions. Work beyond capacity can wait or be rejected, often with HTTP 429. Borrowing rules can make unused capacity available elsewhere.

## When controllers overwhelm the API

A broken integration lists all Secrets every second. Latency rises and controllers retry. Fairness can contain the pressure, but the cause remains a needless high-cost read. A scoped shared informer reduces repeated work. Unbounded simultaneous retries can turn brief throttling into sustained load.

## Remember

API request fairness and Pod scheduling priority operate on different resources.

## Related explanations

- [15.04 · Prometheus, Grafana and monitoring design](../15-kubernetes-observability/04-monitoring.md)
- [16.23 · The API responds but changes stall](../16-troubleshooting-theory/23-control.md)

## Primary references

- [API Priority and Fairness · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/cluster-administration/flow-control/)
- [KEP 1040 · Priority and fairness](https://github.com/kubernetes/enhancements/tree/master/keps/sig-api-machinery/1040-priority-and-fairness)

---

**Previous** · [03.07 · Applying objects and resolving conflicts](../03-api-server-and-api-internals/07-apply.md)

**Next** · [04.01 · The key space and revision history](../04-etcd-architecture/01-revisions.md)
