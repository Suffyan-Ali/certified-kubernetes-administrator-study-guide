# 15.02 · Events, status and audit trails

[15 · Observability and evidence](../15-kubernetes-observability/README.md) · [Objective links · T2](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Status describes a current observation. Events describe noteworthy transitions reported by components. Audit records describe interactions with the API. These three sources can disagree in time without contradicting each other.

## Status and conditions

A condition can include a type, True, False or Unknown status, a reason and a transition time. Unknown differs from a confirmed negative observation. Where exposed, observed generation distinguishes current reconciliation from an old report. A status from a disconnected node may be the last known fact rather than a current measurement.

## Events as supporting evidence

A scheduler can explain why no node fit. A kubelet can report failure to pull an image. Similar reports can be aggregated into an event series. Retention is limited, events can be dropped and their absence proves little. Match the involved object's UID as well as its name when two replicas or successive lifetimes look alike.

## API auditing

Audit policy determines which requests and stages are recorded and at what detail. Metadata can show a caller, verb and target. Request and response bodies can add evidence but also expose confidential values. Stages distinguish an arriving request, a started stream, completion and a panic. A successful audit record for a deletion request alone does not prove the process has exited.

## Audit detail and retention

An audit policy can choose None, Metadata, Request or RequestResponse for a match. Capturing more information consumes space and can create a second copy of sensitive material. A useful design records who changed permissions and when, limits body capture for confidential resources and protects the audit sink from the subjects it is intended to monitor.

## Remember

Use status for reported state, events for reported transitions and audit records for API activity.

## Related explanations

- [16.22 · A recognized user receives a denial](../16-troubleshooting-theory/22-authorization.md)
- [17.02 · The API request and durable response](../17-kubernetes-internal-lifecycles/02-api.md)

## Primary references

- [Auditing · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/debug/debug-cluster/audit/)
- [Debug Pods · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/debug/debug-application/debug-pods/)
- [Kubernetes API Concepts · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/api-concepts/)
- [Event · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/kubernetes-api/cluster-resources/event-v1/)

---

**Previous** · [15.01 · Metrics Server, resource signals and health](../15-kubernetes-observability/01-metrics.md)

**Next** · [15.03 · Container streams, node logs and retention](../15-kubernetes-observability/03-logs.md)
