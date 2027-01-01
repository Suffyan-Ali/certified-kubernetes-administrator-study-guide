# 01.05 · Groups, versions and the API contract

[01 · Kubernetes fundamentals](../01-kubernetes-fundamentals/README.md) · [Supporting theory](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

An API group collects related resources. A version describes a particular representation of them. Clients and the server need a shared representation to interpret a request correctly.

## Core and named groups

A Pod uses the core group with `apiVersion: v1`. A Deployment commonly uses `apps/v1`. The version inside an object describes its API, while 1.37 identifies a Kubernetes software release. Many unrelated versions can be served by the same cluster.

## Serving, conversion and storage

An API server can expose several versions of one resource and convert between a client's version and the storage representation. Existing stored objects can survive a change in the preferred API. A client asking for a removed endpoint still fails. A conversion must preserve the meaning of fields through a round trip.

## Stability and retirement

Alpha behavior is experimental and often gated off. Beta behavior can be enabled by default and still change. Stable APIs carry stronger compatibility promises. Deprecation announces a future transition. Removal ends serving. Historical Ingress manifests using `extensions/v1beta1` cannot target the v1.37 API. The stable Ingress API is `networking.k8s.io/v1`.

## Backward compatibility in clients

Old clients can discard fields they do not understand when they replace a whole object. A narrow patch can limit that damage. A version change also has meaning beyond spelling. A field can move, become required or change default behavior. The running server's discovery and schema determine what a particular cluster accepts.

## Remember

Check the served resource, the schema and the feature state independently.

## Related explanations

- [03.01 · Resource paths, REST and discovery](../03-api-server-and-api-internals/01-rest.md)
- [12.06 · Upgrades, compatibility and version skew](../12-cluster-administration/06-upgrades.md)
- [13.01 · Custom resources, schemas and API evolution](../13-kubernetes-extensibility/01-crds.md)

## Primary references

- [The Kubernetes API · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/kubernetes-api/)
- [Kubernetes Deprecation Policy · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/deprecation-policy/)
- [Deprecated API Migration Guide · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/deprecation-guide/)

---

**Previous** · [01.04 · Objects, names and identity](../01-kubernetes-fundamentals/04-objects.md)

**Next** · [02.01 · Control plane and worker responsibilities](../02-kubernetes-architecture/01-cluster.md)
