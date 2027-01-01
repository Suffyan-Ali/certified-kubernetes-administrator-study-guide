# 01.04 · Objects, names and identity

[01 · Kubernetes fundamentals](../01-kubernetes-fundamentals/README.md) · [Supporting theory](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A Kubernetes object is an API record representing an entity or intent. A resource is the API collection or endpoint through which instances are managed. A kind names their schema. The resource `pods` contains objects of kind `Pod`.

## Identity and scope

The combination of API group, resource, namespace where applicable and name locates a live object. A namespace divides names and provides a scope for policy and quota. Nodes and PersistentVolumes are cluster scoped. The server assigns a UID to a particular lifetime. Deleting and recreating the same name produces a new UID. API version is a representation choice.

## Specification and observation

Metadata holds identity and classification. Many resources have `spec` for intent and `status` for observations. Conditions describe individual facts, often with reason and time. Where provided, comparing `observedGeneration` with `metadata.generation` helps distinguish a current report from one describing older intent. A ConfigMap instead holds configuration in data fields.

## Labels, selectors and annotations

Labels are small key-value attributes used for selection. A selector can test equality or membership. Multiple requirements usually combine with AND. Field selectors query a limited set of supported fields. Annotations carry non-selecting metadata. A Service selecting only `app=store` might include preview Pods. A track label narrows the group.

## Scope and access

A namespace makes two Services called catalog distinguishable. It does not automatically prevent traffic between them or prevent a privileged identity from reading both. API authorization, Pod isolation, resource budgets and network policy supply separate boundaries. A tenant design that relies on namespace names alone does little to contain an accidental cross-tenant connection.

## Remember

A name can return, a UID identifies one lifetime, and a label describes membership.

## Related explanations

- [06.04 · ReplicaSets, ownership and adoption](../06-kubernetes-workloads/04-replicas.md)
- [06.09 · Garbage collection, finalizers and termination](../06-kubernetes-workloads/09-deletion.md)
- [07.04 · Services, selectors and EndpointSlices](../07-kubernetes-networking/04-services.md)

## Primary references

- [Objects In Kubernetes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/working-with-objects/)
- [Object Names and IDs · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/working-with-objects/names/)
- [Namespaces · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
- [Labels and Selectors · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/working-with-objects/labels/)
- [Field Selectors · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/working-with-objects/field-selectors/)

---

**Previous** · [01.03 · Distributed systems and convergence](../01-kubernetes-fundamentals/03-distributed.md)

**Next** · [01.05 · Groups, versions and the API contract](../01-kubernetes-fundamentals/05-versions.md)
