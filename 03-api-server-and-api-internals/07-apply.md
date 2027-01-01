# 03.07 · Applying objects and resolving conflicts

[03 · API server and API internals](../03-api-server-and-api-internals/README.md) · [Supporting theory](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Several actors can update different parts of one object. Kubernetes offers both whole-object concurrency checks and field-aware ways to express intent. They solve different coordination problems.

## Client-side apply

Traditional client-side apply compares the local declaration, live object and previously applied configuration stored in an annotation. This three-way comparison helps infer which formerly declared fields were removed. A field introduced by a different actor may be preserved. The annotation is historical input and may include sensitive material.

## Server-side apply

An apply request gives the server a field manager and the fields that manager declares. The server records ownership in `managedFields`. Changing another manager's field to a different value can return a conflict. Managers agreeing on a value can share ownership. Omitting an owned field can relinquish it or remove the value when no other owner retains it. List merging depends on the schema.

## Optimistic concurrency

A full update based on an old `resourceVersion` can fail with 409 Conflict when a second writer gets there first. The right reasoning is to reread and recompute the intended change. For an apply conflict, first resolve who should own the field. Repeating a forced update against an autoscaler can cause endless disagreement.

## Ownership of list members

A list can have atomic semantics, making the entire list a single ownership unit. A map-like list can identify entries by keys, such as a container name, permitting independent ownership where the schema supports it. Without the right structural markers, a controller trying to edit one custom resource list entry may effectively compete for the whole list.

## Remember

A stale object and a field ownership conflict can report the same status while requiring different decisions.

## Related explanations

- [01.02 · Declarative intent and imperative operations](../01-kubernetes-fundamentals/02-management.md)
- [09.03 · Kustomize bases, overlays and generated configuration](../09-configuration-management/03-kustomize.md)
- [09.04 · Helm charts, releases and cluster components](../09-configuration-management/04-helm.md)

## Primary references

- [Server-Side Apply · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/server-side-apply/)
- [Declarative Management of Kubernetes Objects Using Configuration Files · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/manage-kubernetes-objects/declarative-config/)
- [KEP 555 · Server-side apply](https://github.com/kubernetes/enhancements/tree/master/keps/sig-api-machinery/555-server-side-apply)

---

**Previous** · [03.06 · Informers, work queues and reconciliation](../03-api-server-and-api-internals/06-informers.md)

**Next** · [03.08 · API Priority and Fairness](../03-api-server-and-api-internals/08-apf.md)
