# 03.03 · Mutation, validation and admission

[03 · API server and API internals](../03-api-server-and-api-internals/README.md) · [Objective links · W5](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Admission decides whether an authorized object-changing request is acceptable. Policy can supply defaults, enforce organizational requirements or reject unsafe combinations before storage. Read operations such as get, list and watch bypass admission.

## Mutation and reinvocation

Built-in plugins and matching mutating webhooks can adjust a proposed object. A webhook receives a structured AdmissionReview over HTTPS and may return a patch. Mutators can run in sequence, so a later decision may see an earlier change. An opted-in mutator may be invoked again. Repeating an injection should not add a second copy.

## Validation and persistence

Decoding, conversion and defaulting participate at several points. Resource-specific validation checks structural and semantic rules. Validating admission sees the mutated result and can accept or reject it. Matching validating webhooks can run concurrently. A ValidatingAdmissionPolicy can evaluate expressions inside the API server. Only an accepted request can proceed to the storage transaction.

## An extra sidecar changes the outcome

A web Deployment is accepted. Later, a Pod mutation adds a logging container. The resulting Pod now exceeds namespace quota. The ReplicaSet exists but the Pod creation is rejected. Scope a policy to the correct resource and examine the object as it would look after mutation.

## Unknown fields and defaulting

A misspelled field can be rejected, warned about or discarded according to field validation and schema behavior. An unknown field that disappears cannot influence a downstream controller. Defaulting can then make an apparently correct resource run with a different value. Comparing intended meaning with the admitted representation explains why a syntactically valid document can still produce a surprising outcome.

## Remember

Admission evaluates each relevant API request, including controller-created children.

## Related explanations

- [10.07 · Pod Security Standards and policy enforcement](../10-kubernetes-security/07-standards.md)
- [11.03 · LimitRange and ResourceQuota admission](../11-resource-management/03-admission.md)
- [17.18 · An admission decision becomes a stored object](../17-kubernetes-internal-lifecycles/18-admit.md)

## Primary references

- [Admission Control in Kubernetes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)
- [Dynamic Admission Control · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/)
- [Validating Admission Policy · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/)

---

**Previous** · [03.02 · Identity and permission gates](../03-api-server-and-api-internals/02-gates.md)

**Next** · [03.04 · API storage, serialization and etcd](../03-api-server-and-api-internals/04-persistence.md)
