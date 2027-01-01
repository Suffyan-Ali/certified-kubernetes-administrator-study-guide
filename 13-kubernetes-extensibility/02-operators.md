# 13.02 · Controller design and the Operator pattern

[13 · Extending Kubernetes](../13-kubernetes-extensibility/README.md) · [Objective links · A8](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

An Operator is a controller that encodes operational knowledge for a particular service. Its job may include provisioning, safe upgrades, backups and recovery. A controller that only creates an initial workload has a much narrower contract.

## Installed pieces and configuration

A complete installation can involve CRDs, a controller Deployment, an identity, RBAC and optional webhook services. A chart or package can deliver these together. Definitions need to be available before clients can use the new types. Controller settings such as watched namespaces and provider credentials govern its reach. An individual custom resource supplies desired application settings.

## An idempotent reconciliation

A database controller reads a resource and looks for the matching external database using a durable identity. It creates what is missing, reconciles safe differences and writes meaningful conditions. A timeout during creation calls for an identity check before retrying. Ownership references support Kubernetes children. An external system needs its own lifecycle logic.

## Failure and removal

A controller unavailable during an upgrade may leave existing processes healthy but stop backups and new work. A finalizer can preserve the resource while the controller confirms retention or cleanup. Removing a CRD can remove its instances. The lifecycle of the API definition, controller and managed data must therefore be designed together. Scope its credentials to the smallest sufficient set.

## Upgrading an installed Operator

Suppose version two serves a renamed field through conversion while older objects remain stored in the first representation. The conversion service, controller and old clients may all need to operate during migration. Removing the old representation before stored objects and readers are accounted for can stop reconciliation. Controller version and application version are separate lifecycle decisions.

## Mechanism diagram

```mermaid
flowchart TD
 D["Custom resource"] --> I["Informer and queue"]
 I --> R{"Reconcile current state"}
 R -->|"Needs provisioning"| C["Create or adopt managed asset"]
 R -->|"Already matches"| S["Report observed status"]
 R -->|Deleting| F["Confirm external cleanup"]
 C -->|"Asset changes"| I
 C --> S
 F -->|"Completed"| G["Release finalizer"]
 F -->|"Still pending"| I
```

## Remember

An Operator should safely reconcile the same observation twice and explain incomplete work through status.

## Related explanations

- [02.03 · Controller managers and cloud integration](../02-kubernetes-architecture/03-controllers.md)
- [06.05 · Deployments and rollout arithmetic](../06-kubernetes-workloads/05-deployments.md)
- [07.05 · ClusterIP, NodePort and LoadBalancer](../07-kubernetes-networking/05-exposure.md)

## Primary references

- [Operator pattern · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/extend-kubernetes/operator/)
- [Controllers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/controller/)
- [Custom Resource Definitions · Helm](https://helm.sh/docs/chart_best_practices/custom_resource_definitions/)

---

**Previous** · [13.01 · Custom resources, schemas and API evolution](../13-kubernetes-extensibility/01-crds.md)

**Next** · [13.03 · API aggregation and admission webhooks](../13-kubernetes-extensibility/03-aggregation.md)
