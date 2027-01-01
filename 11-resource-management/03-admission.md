# 11.03 · LimitRange and ResourceQuota admission

[11 · Resources and autoscaling](../11-resource-management/README.md) · [Objective links · W5](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A LimitRange sets defaults or bounds for individual resource declarations in a namespace. A ResourceQuota limits admitted totals or object counts across that namespace. These are API admission controls. They cannot create physical node capacity.

## Applying a default

A LimitRange can provide default requests and limits and enforce minimums, maximums or ratios. A Pod that omitted CPU may leave admission with a real request. A default limit that conflicts with a supplied request can make the final object invalid. Existing running containers are not retroactively resized by a new policy.

## Namespace accounting

A quota can cap total CPU requests, memory limits, storage requests or counts such as the number of claims. Scope filters can restrict which objects count. If a quota tracks a resource, a newly submitted Pod may need an explicit value or a suitable admission default. A rejected create does not leave an unschedulable Pod for the scheduler to fix.

## A rollout at the quota boundary

Four replicas request one CPU each. Namespace quota allows four. The rollout needs one surge replica and permits no initial loss of availability. That new Pod would raise requests to five. The Deployment can exist while Pod creation fails against quota even with ten free CPUs on the nodes. The plan needs policy headroom or a compatible rollout design.

## Remember

Quota tests whether a declaration can exist. Scheduling tests whether an accepted Pod fits.

## Related explanations

- [03.03 · Mutation, validation and admission](../03-api-server-and-api-internals/03-admission.md)
- [10.07 · Pod Security Standards and policy enforcement](../10-kubernetes-security/07-standards.md)
- [17.18 · An admission decision becomes a stored object](../17-kubernetes-internal-lifecycles/18-admit.md)

## Primary references

- [Limit Ranges · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/policy/limit-range/)
- [Resource Quotas · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/policy/resource-quotas/)

---

**Previous** · [11.02 · Quality of service and pressure eviction](../11-resource-management/02-pressure.md)

**Next** · [11.04 · Horizontal scaling and the metrics pipeline](../11-resource-management/04-hpa.md)
