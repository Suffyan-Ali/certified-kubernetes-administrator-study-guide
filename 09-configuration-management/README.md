# 09 · Configuration, Helm and Kustomize

[Guide](../README.md) · [Syllabus](../SYLLABUS.md) · [Glossary](../GLOSSARY.md) · [Objective map](../COVERAGE-MATRIX.md)

Connect configuration sources to the actual bytes a process sees. Compare rendered resources, cluster ownership and application state.

**Useful background** · Pod templates, API writes and namespaced objects

## Chapter index

- [09.01 · ConfigMaps and configuration delivery](../09-configuration-management/01-configmaps.md)
- [09.02 · Secrets, projection and encryption at rest](../09-configuration-management/02-secrets.md)
- [09.03 · Kustomize bases, overlays and generated configuration](../09-configuration-management/03-kustomize.md)
- [09.04 · Helm charts, releases and cluster components](../09-configuration-management/04-helm.md)

## Illustrated explanations

- [09.01 · ConfigMaps and configuration delivery](../09-configuration-management/01-configmaps.md)

## Revision notes

- [09.01](../09-configuration-management/01-configmaps.md) · Distinguish a stored change, a delivered value and a process that has actually adopted it.
- [09.02](../09-configuration-management/02-secrets.md) · Protect creation, API access, storage, delivery, logging and rotation as separate exposure points.
- [09.03](../09-configuration-management/03-kustomize.md) · Review the rendered identities, references and selectors. The API sees the resulting objects.
- [09.04](../09-configuration-management/04-helm.md) · Chart rendering, release management and the installed controller's ongoing reconciliation are distinct layers.

## Primary references

- [ConfigMaps · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/configuration/configmap/)
- [Volumes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/volumes/)
- [Pod API field reference](https://v1-37.docs.kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/)
- [Secrets · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/configuration/secret/)
- [Encrypting Confidential Data at Rest · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/encrypt-data/)
- [Declarative Management of Kubernetes Objects Using Kustomize · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/)
- [Declarative Management of Kubernetes Objects Using Configuration Files · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/manage-kubernetes-objects/declarative-config/)
- [Charts · Helm](https://helm.sh/docs/topics/charts/)
- [Introduction to Helm · Helm](https://helm.sh/docs/topics/architecture/)
- [Custom Resource Definitions · Helm](https://helm.sh/docs/chart_best_practices/custom_resource_definitions/)

---

**Continue** · [10 · Security and access control](../10-kubernetes-security/README.md)
