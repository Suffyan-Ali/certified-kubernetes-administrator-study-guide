# 09.04 · Helm charts, releases and cluster components

[09 · Configuration, Helm and Kustomize](../09-configuration-management/README.md) · [Objective links · A6](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Helm packages Kubernetes resources as a chart. A chart version identifies the package. A release identifies an installation of that chart with particular values and a revision history. Several releases can use the same chart.

## Inputs and rendering

Chart metadata describes the package and dependencies. Templates use values, built-in context and functions to generate resource definitions. Values supplied for a release can override chart defaults. A chart's application version is distinct from its package version. A valid render can still refer to an unavailable API or violate a namespace policy.

## Release behavior

The client interacts with the API using its configured identity and records release state, commonly as Secrets. Hooks can run work at defined lifecycle points. A failed upgrade may leave partially changed resources or completed external side effects. A rollback restores a chosen resource description as another revision. It cannot reverse a database migration by itself.

## A controller chart

An Operator package may include CRDs, RBAC, a controller and webhook services. Definitions under the conventional crds directory are installed ahead of templates and existing definitions are normally skipped. Helm does not automatically manage their upgrade and deletion like ordinary templates. Compatibility between existing custom objects and a new controller needs a separate plan. Kustomize can also transform rendered manifests, but a render alone supplies no Helm release history.

## The three meanings of version

A dashboard package might be released as chart 4.2, carry application 8.1 and be installed as revision 12 of a named release. Changing values without changing either software version can still produce release revision 13. A Helm history entry describes the release action. A Deployment revision records changes to a Pod template. Neither is a backup of the application's persistent data.

## Remember

Chart rendering, release management and the installed controller's ongoing reconciliation are distinct layers.

## Related explanations

- [01.02 · Declarative intent and imperative operations](../01-kubernetes-fundamentals/02-management.md)
- [03.07 · Applying objects and resolving conflicts](../03-api-server-and-api-internals/07-apply.md)
- [09.03 · Kustomize bases, overlays and generated configuration](../09-configuration-management/03-kustomize.md)

## Primary references

- [Charts · Helm](https://helm.sh/docs/topics/charts/)
- [Introduction to Helm · Helm](https://helm.sh/docs/topics/architecture/)
- [Custom Resource Definitions · Helm](https://helm.sh/docs/chart_best_practices/custom_resource_definitions/)

---

**Previous** · [09.03 · Kustomize bases, overlays and generated configuration](../09-configuration-management/03-kustomize.md)

**Next** · [10.01 · Trust boundaries, TLS and kubeconfig](../10-kubernetes-security/01-trust.md)
