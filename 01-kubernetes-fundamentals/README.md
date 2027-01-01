# 01 · Kubernetes fundamentals

[Guide](../README.md) · [Syllabus](../SYLLABUS.md) · [Glossary](../GLOSSARY.md) · [Objective map](../COVERAGE-MATRIX.md)

Start with one application that must keep serving while its machines change. Learn how the API expresses intent and how independent actors move reality toward it.

**Useful background** · A process is a running program. A host is the machine running it. An IP address identifies a network destination.

## Chapter index

- [01.01 · Orchestration and the unit of work](../01-kubernetes-fundamentals/01-orchestration.md)
- [01.02 · Declarative intent and imperative operations](../01-kubernetes-fundamentals/02-management.md)
- [01.03 · Distributed systems and convergence](../01-kubernetes-fundamentals/03-distributed.md)
- [01.04 · Objects, names and identity](../01-kubernetes-fundamentals/04-objects.md)
- [01.05 · Groups, versions and the API contract](../01-kubernetes-fundamentals/05-versions.md)

## Illustrated explanations

- [01.03 · Distributed systems and convergence](../01-kubernetes-fundamentals/03-distributed.md)

## Revision notes

- [01.01](../01-kubernetes-fundamentals/01-orchestration.md) · Count independent places a workload can survive as well as the number of running copies.
- [01.02](../01-kubernetes-fundamentals/02-management.md) · Ask which actor owns each field and how long that actor keeps enforcing it.
- [01.03](../01-kubernetes-fundamentals/03-distributed.md) · A timeout leaves an unknown outcome. Reconciliation starts again from evidence.
- [01.04](../01-kubernetes-fundamentals/04-objects.md) · A name can return, a UID identifies one lifetime, and a label describes membership.
- [01.05](../01-kubernetes-fundamentals/05-versions.md) · Check the served resource, the schema and the feature state independently.

## Primary references

- [Overview · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/)
- [Pods · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/)
- [Objects In Kubernetes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/working-with-objects/)
- [Declarative Management of Kubernetes Objects Using Configuration Files · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/manage-kubernetes-objects/declarative-config/)
- [Server-Side Apply · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/server-side-apply/)
- [Controllers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/controller/)
- [Leases · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/leases/)
- [etcd API guarantees · etcd](https://etcd.io/docs/v3.6/learning/api_guarantees/)
- [Object Names and IDs · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/working-with-objects/names/)
- [Namespaces · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
- [Labels and Selectors · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/working-with-objects/labels/)
- [Field Selectors · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/working-with-objects/field-selectors/)
- [The Kubernetes API · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/kubernetes-api/)
- [Kubernetes Deprecation Policy · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/deprecation-policy/)
- [Deprecated API Migration Guide · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/deprecation-guide/)

---

**Continue** · [02 · Cluster architecture](../02-kubernetes-architecture/README.md)
