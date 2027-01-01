# 01.02 · Declarative intent and imperative operations

[01 · Kubernetes fundamentals](../01-kubernetes-fundamentals/README.md) · [Supporting theory](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Imperative management describes an operation to perform now. Declarative management supplies the result the system should continue to pursue. Both ultimately interact with the API. The difference matters most when changes overlap or must be repeated.

## Commands, objects and intent

An immediate scale operation changes the desired replica count. An applied manifest describes fields a manager intends to own. A manifest is a serialized description of API objects. In both cases a controller may continue reconciling after the client exits. An immediate command can therefore create lasting desired state.

## Drift and ownership

Drift is a difference between an intended configuration and the live one. Some differences are normal. The server can fill defaults and controllers write observations. A source repository only becomes continuously enforced when something keeps comparing it with the live cluster. A single successful apply has no continuing connection to that repository.

## Competing replica counts

A release process repeatedly writes three replicas while a demand controller asks for ten. Each operation may succeed individually. Capacity still oscillates. Let the autoscaler own the live count and the release process own the template. Changing field ownership requires a deliberate handover.

## How a change reaches live state

A user can make an imperative edit to the live replica count without changing a stored manifest. A later apply can preserve the edit or reverse it depending on declared fields, merge behavior and ownership. A continuously reconciling GitOps controller can shorten that interval. A manual fix that appears to vanish is often evidence that two sources of intent disagree.

## Remember

Ask which actor owns each field and how long that actor keeps enforcing it.

## Related explanations

- [03.07 · Applying objects and resolving conflicts](../03-api-server-and-api-internals/07-apply.md)
- [09.03 · Kustomize bases, overlays and generated configuration](../09-configuration-management/03-kustomize.md)
- [09.04 · Helm charts, releases and cluster components](../09-configuration-management/04-helm.md)

## Primary references

- [Objects In Kubernetes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/working-with-objects/)
- [Declarative Management of Kubernetes Objects Using Configuration Files · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/manage-kubernetes-objects/declarative-config/)
- [Server-Side Apply · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/server-side-apply/)

---

**Previous** · [01.01 · Orchestration and the unit of work](../01-kubernetes-fundamentals/01-orchestration.md)

**Next** · [01.03 · Distributed systems and convergence](../01-kubernetes-fundamentals/03-distributed.md)
