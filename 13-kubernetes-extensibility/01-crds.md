# 13.01 · Custom resources, schemas and API evolution

[13 · Extending Kubernetes](../13-kubernetes-extensibility/README.md) · [Objective links · A8](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A CustomResourceDefinition, or CRD, registers a new kind of object with the Kubernetes API. An instance is a custom resource. Defining a Database kind gives users a common way to describe a database. It does not by itself create a database process.

## Names and schema

The definition is cluster scoped. It identifies an API group, plural resource name, kind, object scope and versions. Instances can be namespaced or cluster scoped. A structural schema describes types, required fields and validation constraints. Unknown fields can be pruned unless preservation is explicitly supported. Schema defaults and validation rules keep intent interpretable.

## Status and scaling

An enabled status subresource allows separate permissions for reporting observations and changing intent. A scale subresource maps an expected replica count, the observed count and potentially a selector into a standard interface. A custom scalable workload can then participate in familiar tooling and autoscaling where its contract supports them.

## Serving two versions

Several versions can be served, with one marked for storage. Compatible schemas can share simple conversion. A conversion webhook can translate a renamed or restructured field. Old stored objects are not all rewritten just because a new storage version is marked. A removed conversion path can make existing data difficult to read. Retiring a version requires accounting for clients and stored objects.

## Schema and business logic

A schema can require a positive storage size and reject an unknown database tier. It cannot, on its own, reserve the requested disk at a provider. A validating expression might prevent an unsupported transition between versions. The controller must still interpret the accepted goal, act on the provider and describe progress or failure through conditions.

## Remember

The CRD supplies a schema and endpoint. A separate actor gives an instance operational meaning.

## Related explanations

- [01.05 · Groups, versions and the API contract](../01-kubernetes-fundamentals/05-versions.md)
- [03.01 · Resource paths, REST and discovery](../03-api-server-and-api-internals/01-rest.md)
- [12.06 · Upgrades, compatibility and version skew](../12-cluster-administration/06-upgrades.md)

## Primary references

- [Custom Resources · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/)
- [Extend the Kubernetes API with CustomResourceDefinitions · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/)

---

**Previous** · [12.06 · Upgrades, compatibility and version skew](../12-cluster-administration/06-upgrades.md)

**Next** · [13.02 · Controller design and the Operator pattern](../13-kubernetes-extensibility/02-operators.md)
