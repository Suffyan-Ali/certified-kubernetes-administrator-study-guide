# 10.07 · Pod Security Standards and policy enforcement

[10 · Security and access control](../10-kubernetes-security/README.md) · [Objective links · W5](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Pod Security Standards describe three policy levels for workload security. Pod Security Admission applies selected profiles to incoming Pods. Policy enforcement occurs before the workload runs.

## Privileged, Baseline and Restricted

Privileged leaves the broadest freedom. Baseline rejects common high-risk options such as privileged containers and sharing host namespaces. Restricted adds stronger requirements including non-root execution, limited capabilities, restricted volume choices and seccomp requirements where applicable. The precise checks depend on policy version and operating system. Linux restrictions cannot be copied blindly to Windows.

## Enforce, warn and audit

A namespace can select a level and version for each mode. Enforce can reject a violating Pod. Warn returns a message. Audit annotates relevant audit records when auditing is in use. A version pin gives administrators a predictable rule set. Changing a namespace level does not automatically terminate existing Pods.

## A rollout stops at child creation

Workload resources can receive policy warnings even when enforcement happens against the resulting Pods. A Deployment may be stored while its ReplicaSet cannot create a violating Pod. A more specific rule, such as requiring an approved registry, may require a separate validating policy. Strong Pod settings do not replace network isolation or least-privilege identities.

## How rollout policy changes propagate

Suppose an older Deployment contains a privileged init container and its existing Pods predate a stricter namespace rule. They may continue to serve. When a worker disappears, the replacement Pod faces current admission and may be rejected. This turns a previously invisible policy mismatch into a recovery failure. A warning phase can expose template incompatibilities before enforcement changes.

## Remember

Identify the profile, mode, version and exact object evaluated before interpreting a denial.

## Related explanations

- [03.03 · Mutation, validation and admission](../03-api-server-and-api-internals/03-admission.md)
- [11.03 · LimitRange and ResourceQuota admission](../11-resource-management/03-admission.md)
- [17.18 · An admission decision becomes a stored object](../17-kubernetes-internal-lifecycles/18-admit.md)

## Primary references

- [Pod Security Standards · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Pod Security Admission · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/security/pod-security-admission/)
- [Validating Admission Policy · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/)

---

**Previous** · [10.06 · Security contexts, capabilities and privilege](../10-kubernetes-security/06-isolation.md)

**Next** · [11.01 · CPU scheduling, memory and limits](../11-resource-management/01-limits.md)
