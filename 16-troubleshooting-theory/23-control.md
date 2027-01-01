# 16.23 · The API responds but changes stall

[16 · Troubleshooting theory](../16-troubleshooting-theory/README.md) · [Objective links · T2](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

The API accepts an update, yet no new application instances appear. An available front door proves only part of the control plane can make progress.

## Finding the missing transition

A Deployment whose reported generation lags its spec suggests controller observation or reconciliation delay. An updated ReplicaSet with FailedCreate suggests child admission. Admitted but unassigned Pods across many namespaces may indicate scheduler availability or a shared impossible constraint. Assigned Pods move the question to worker dependencies.

## Shared dependencies

Controller managers and schedulers rely on watches, credentials and leadership. An API server may answer simple reads while writes suffer from webhooks or store latency. Multiple API replicas can hide the failure of a single backend. API readiness, current Lease changes, component logs and API error classes answer different questions.

## Why existing traffic can survive

Previously created processes and forwarding entries may remain usable even when new intent is stuck. Healthy user traffic is encouraging but cannot establish that replacements will appear after the next node failure. Observe actual new reconciliation before declaring recovery.

## Remember

Follow the ownership chain until the expected record or state transition is absent.

## Related explanations

- [02.02 · The API server and its durable store](../02-kubernetes-architecture/02-state.md)
- [03.04 · API storage, serialization and etcd](../03-api-server-and-api-internals/04-persistence.md)
- [04.01 · The key space and revision history](../04-etcd-architecture/01-revisions.md)

## Primary references

- [Kubernetes Components · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/components/)
- [Kubernetes API health endpoints · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/health-checks/)

---

**Previous** · [16.22 · A recognized user receives a denial](../16-troubleshooting-theory/22-authorization.md)

**Next** · [16.24 · etcd loses progress](../16-troubleshooting-theory/24-etcd.md)
