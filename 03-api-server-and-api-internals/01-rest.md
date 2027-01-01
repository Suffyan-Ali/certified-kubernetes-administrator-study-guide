# 03.01 · Resource paths, REST and discovery

[03 · API server and API internals](../03-api-server-and-api-internals/README.md) · [Supporting theory](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A REST-style API represents resources at predictable paths. HTTP methods express the requested operation. A client such as kubectl discovers the resources a server offers before translating a familiar name into a request.

## Collections and individual objects

The path `/api/v1/namespaces/shop/pods` identifies a collection. Appending a Pod name selects an instance. Named groups start under `/apis`. For example, `/apis/apps/v1/namespaces/shop/deployments` identifies the shop Deployments. A request for all namespaces has a different collection path and can need wider access.

## Methods and logical verbs

GET on one object usually means get. GET on a collection can be list or watch. POST normally creates, PUT replaces, PATCH modifies selected fields and DELETE requests removal. A subresource such as `pods/log`, `deployments/scale` or `pods/status` exposes a focused operation. Permission on the parent may leave these separate paths inaccessible.

## Discovery and schema

Discovery advertises available groups, versions, resources, scope and supported verbs. OpenAPI describes the fields and their types. Discovery can succeed while an operation is forbidden. A newly registered resource may appear on the server before a client's cached discovery is refreshed. A schema also cannot predict every policy decision.

## What a patch actually means

A JSON Patch expresses ordered operations on explicit paths. JSON Merge Patch describes changed values and can replace arrays as units. Strategic merge works with supported built-in schemas and special list behavior. Custom resources do not generally support strategic merge patch. Server-side apply uses schema-aware field management. Choosing a patch type determines whether two writers can accidentally replace each other's list entries.

## Remember

Distinguish a missing API resource, an absent object and a forbidden operation.

## Related explanations

- [01.05 · Groups, versions and the API contract](../01-kubernetes-fundamentals/05-versions.md)
- [12.06 · Upgrades, compatibility and version skew](../12-cluster-administration/06-upgrades.md)
- [13.01 · Custom resources, schemas and API evolution](../13-kubernetes-extensibility/01-crds.md)

## Primary references

- [The Kubernetes API · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/kubernetes-api/)
- [Kubernetes API Concepts · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/api-concepts/)

---

**Previous** · [02.05 · Data paths, proxies and availability](../02-kubernetes-architecture/05-paths.md)

**Next** · [03.02 · Identity and permission gates](../03-api-server-and-api-internals/02-gates.md)
