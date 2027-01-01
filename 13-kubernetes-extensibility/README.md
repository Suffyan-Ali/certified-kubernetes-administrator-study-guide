# 13 · Extending Kubernetes

[Guide](../README.md) · [Syllabus](../SYLLABUS.md) · [Glossary](../GLOSSARY.md) · [Objective map](../COVERAGE-MATRIX.md)

Distinguish extending the API vocabulary from adding new behavior or changing a decision in the request path.

**Useful background** · Discovery, reconciliation, admission and RBAC

## Chapter index

- [13.01 · Custom resources, schemas and API evolution](../13-kubernetes-extensibility/01-crds.md)
- [13.02 · Controller design and the Operator pattern](../13-kubernetes-extensibility/02-operators.md)
- [13.03 · API aggregation and admission webhooks](../13-kubernetes-extensibility/03-aggregation.md)
- [13.04 · Extension contracts across the cluster](../13-kubernetes-extensibility/04-interfaces.md)

## Illustrated explanations

- [13.02 · Controller design and the Operator pattern](../13-kubernetes-extensibility/02-operators.md)

## Revision notes

- [13.01](../13-kubernetes-extensibility/01-crds.md) · The CRD supplies a schema and endpoint. A separate actor gives an instance operational meaning.
- [13.02](../13-kubernetes-extensibility/02-operators.md) · An Operator should safely reconcile the same observation twice and explain incomplete work through status.
- [13.03](../13-kubernetes-extensibility/03-aggregation.md) · An APIService serves a path. A webhook participates in decisions on defined requests.
- [13.04](../13-kubernetes-extensibility/04-interfaces.md) · Identify who calls the extension, what success means and which workloads depend on that particular instance.

## Primary references

- [Custom Resources · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/)
- [Extend the Kubernetes API with CustomResourceDefinitions · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/)
- [Operator pattern · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/extend-kubernetes/operator/)
- [Controllers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/controller/)
- [Custom Resource Definitions · Helm](https://helm.sh/docs/chart_best_practices/custom_resource_definitions/)
- [Kubernetes API Aggregation Layer · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/extend-kubernetes/api-extension/apiserver-aggregation/)
- [Dynamic Admission Control · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/)
- [Validating Admission Policy · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/)
- [CNI specification](https://github.com/containernetworking/cni/blob/main/SPEC.md)
- [CSI specification](https://github.com/container-storage-interface/spec/blob/master/spec.md)
- [Container Runtime Interface (CRI) · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/cri/)

---

**Continue** · [14 · Linux and the container runtime](../14-linux-and-container-internals/README.md)
