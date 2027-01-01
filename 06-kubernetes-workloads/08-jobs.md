# 06.08 · Jobs, CronJobs and retry semantics

[06 · Workloads and availability](../06-kubernetes-workloads/README.md) · [Objective links · W4](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A Job aims to complete a finite amount of work. A CronJob creates Jobs according to a calendar. Successful completion has different meaning from keeping a server continuously available.

## Completions and parallelism

A Job can require multiple successful completions while limiting concurrent active Pods through parallelism. Indexed Jobs give each piece a stable index. Container retries within a Pod and new Pod attempts are separate mechanisms. A backoff limit bounds counted failures. An active deadline can end work even before the retry budget is exhausted.

## Time and overlap

A CronJob schedule is interpreted using the configured time zone when supplied. Allow permits overlapping runs. Forbid skips an overlapping occurrence. Replace requests replacement of an active run. These controls apply to Jobs from that CronJob. A starting deadline limits how late a missed run can begin.

## A duplicate invoice

A worker commits a payment then loses connectivity before Kubernetes observes completion. A retry can run the same unit again. A durable transaction key or application-side record prevents a second charge. Even a Job with one desired completion can see more than one attempt. Finished Job history and TTL cleanup govern record retention. Business deduplication remains separate.

## Failure and deadline policy

A Job's podFailurePolicy can classify some failures differently from ordinary retry counting. An invalid input may justify failing early, while an infrastructure disruption might justify another attempt. Parallelism limits concurrently active work but does not guarantee simultaneous start. An indexed worker should make durable output depend on the work index so a repeated attempt cannot produce a second result for the same unit.

## Remember

Successful execution may require more than one attempt. External effects need their own identity.

## Related explanations

- [16.06 · CrashLoopBackOff and repeated exits](../16-troubleshooting-theory/06-crash.md)
- [15.03 · Container streams, node logs and retention](../15-kubernetes-observability/03-logs.md)

## Primary references

- [Jobs · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/job/)
- [CronJob · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)

---

**Previous** · [06.07 · StatefulSets and DaemonSets](../06-kubernetes-workloads/07-identity.md)

**Next** · [06.09 · Garbage collection, finalizers and termination](../06-kubernetes-workloads/09-deletion.md)
