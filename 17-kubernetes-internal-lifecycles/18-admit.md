# 17.18 · An admission decision becomes a stored object

[17 · Internal lifecycles](../17-kubernetes-internal-lifecycles/README.md) · [Objective links · W5](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A ReplicaSet requests a new Pod for an already accepted Deployment. The API server has authorized the controller to attempt creation. A separate admission decision concerns what this specific Pod would introduce.

## 1. Produce the candidate

The server decodes and converts the request and applies relevant defaults. Mutating logic can assign a service identity, resource defaults or a companion container. A matching external mutator returns an AdmissionReview response that may include a patch. Later decisions see the changed object. Exact plugin ordering depends on configuration.

## 2. Validate the result

Resource validation checks the resulting structure and field semantics. Validating admission can apply Pod security rules, quota and configured expressions or webhooks. An injected container can increase total requests enough to trigger denial. An unavailable webhook follows its failure policy. A deliberate negative response is a policy decision.

## 3. Persist or report failure

Only an accepted non-dry-run operation reaches successful storage. A denied Pod does not enter a scheduling queue. Its parent can retain desired replicas and report failed creation. A fresh attempt is evaluated against the policies and available quota at that later time.

## Mechanism diagram

```mermaid
flowchart TD
 A["Authorized Pod create"] --> B["Mutating admission"]
 B -->|"Candidate"| C["Resource validation"]
 B -->|"Rejection"| X["No Pod created"]
 C -->|Invalid| X
 C -->|Valid| D["Validating policies and webhooks"]
 D -->|Rejected| X
 D -->|Accepted| E{"Storage accepts write?"}
 E -->|Yes| F["Pod visible to observers"]
 E -->|No| G["Storage error or conflict"]
```

## Remember

Authorization permits an attempt. Admission examines the proposed result. Storage makes the result observable.

## Related explanations

- [03.03 · Mutation, validation and admission](../03-api-server-and-api-internals/03-admission.md)
- [10.07 · Pod Security Standards and policy enforcement](../10-kubernetes-security/07-standards.md)
- [11.03 · LimitRange and ResourceQuota admission](../11-resource-management/03-admission.md)

## Primary references

- [Admission Control in Kubernetes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)
- [Dynamic Admission Control · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/)
- [Validating Admission Policy · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/)

---

**Previous** · [17.17 · Identity becomes an authorization decision](../17-kubernetes-internal-lifecycles/17-auth.md)

**Next** · [Revision](../revision-notes/README.md)
