# 09.03 · Kustomize bases, overlays and generated configuration

[09 · Configuration, Helm and Kustomize](../09-configuration-management/README.md) · [Objective links · A6](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Kustomize builds a set of Kubernetes objects by transforming existing resources. It lets environments share common descriptions while recording deliberate differences as data. Rendering occurs before the final objects reach admission.

## Resources and overlays

A reusable base can describe a Deployment and Service. An overlay refers to those resources and applies changes such as a namespace, image digest, replica count or labels. Transformers know about many standard references. Selectors and custom fields still deserve scrutiny. Changing a selector can unintentionally detach endpoints or encounter an immutable field.

## Patch semantics

A targeted patch identifies a kind, name or other match. A structured merge can combine fields and selected list items when the schema defines identities. A JSON patch names explicit operations and paths. Addressing a list by position can break when the base changes order. A patch that renders successfully can still produce invalid cluster policy.

## Generated configuration and rollout

A generator can derive a ConfigMap or Secret from input data. By default a content hash can become part of the generated name. Known references are rewritten to use it. A DNS add-on whose Pod template references that name now has a new template revision. Rendering does not collect obsolete live objects on its own. Keep secret source data out of public configuration.

## Cluster add-on example

A platform team maintains a base metrics component for two clusters. One overlay adjusts its resource requests. The other changes image location to an internal registry. A generated patch that changes the Service's labels without preserving a matching Pod selector can leave a healthy Deployment behind a Service with no targets. Reviewing a rendered set as a graph catches errors that per-object syntax checks cannot.

## Remember

Review the rendered identities, references and selectors. The API sees the resulting objects.

## Related explanations

- [01.02 · Declarative intent and imperative operations](../01-kubernetes-fundamentals/02-management.md)
- [03.07 · Applying objects and resolving conflicts](../03-api-server-and-api-internals/07-apply.md)
- [09.04 · Helm charts, releases and cluster components](../09-configuration-management/04-helm.md)

## Primary references

- [Declarative Management of Kubernetes Objects Using Kustomize · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/)
- [Declarative Management of Kubernetes Objects Using Configuration Files · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/manage-kubernetes-objects/declarative-config/)

---

**Previous** · [09.02 · Secrets, projection and encryption at rest](../09-configuration-management/02-secrets.md)

**Next** · [09.04 · Helm charts, releases and cluster components](../09-configuration-management/04-helm.md)
