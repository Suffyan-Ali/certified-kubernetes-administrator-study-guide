# 03 · API server and API internals

[Guide](../README.md) · [Syllabus](../SYLLABUS.md) · [Glossary](../GLOSSARY.md) · [Objective map](../COVERAGE-MATRIX.md)

Follow a write from a client to durable state. Then follow an observer as it catches up after a disconnection.

**Useful background** · Cluster components, desired state, HTTP requests

## Chapter index

- [03.01 · Resource paths, REST and discovery](../03-api-server-and-api-internals/01-rest.md)
- [03.02 · Identity and permission gates](../03-api-server-and-api-internals/02-gates.md)
- [03.03 · Mutation, validation and admission](../03-api-server-and-api-internals/03-admission.md)
- [03.04 · API storage, serialization and etcd](../03-api-server-and-api-internals/04-persistence.md)
- [03.05 · Lists, watches and consistent progress](../03-api-server-and-api-internals/05-watch.md)
- [03.06 · Informers, work queues and reconciliation](../03-api-server-and-api-internals/06-informers.md)
- [03.07 · Applying objects and resolving conflicts](../03-api-server-and-api-internals/07-apply.md)
- [03.08 · API Priority and Fairness](../03-api-server-and-api-internals/08-apf.md)

## Illustrated explanations

- [03.06 · Informers, work queues and reconciliation](../03-api-server-and-api-internals/06-informers.md)

## Revision notes

- [03.01](../03-api-server-and-api-internals/01-rest.md) · Distinguish a missing API resource, an absent object and a forbidden operation.
- [03.02](../03-api-server-and-api-internals/02-gates.md) · Identity belongs to a request. Permission belongs to a particular action on a particular target.
- [03.03](../03-api-server-and-api-internals/03-admission.md) · Admission evaluates each relevant API request, including controller-created children.
- [03.04](../03-api-server-and-api-internals/04-persistence.md) · One object's persistence is a narrow guarantee. Dependent objects and external systems converge separately.
- [03.05](../03-api-server-and-api-internals/05-watch.md) · A list version is a collection checkpoint. The newest item in that list cannot safely replace it.
- [03.06](../03-api-server-and-api-internals/06-informers.md) · An event signals that work may be needed. Current state determines the work.
- [03.07](../03-api-server-and-api-internals/07-apply.md) · A stale object and a field ownership conflict can report the same status while requiring different decisions.
- [03.08](../03-api-server-and-api-internals/08-apf.md) · API request fairness and Pod scheduling priority operate on different resources.

## Primary references

- [The Kubernetes API · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/overview/kubernetes-api/)
- [Kubernetes API Concepts · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/api-concepts/)
- [Authenticating · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/authentication/)
- [Authorization · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/authorization/)
- [Admission Control in Kubernetes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)
- [Dynamic Admission Control · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/)
- [Validating Admission Policy · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/)
- [Operating etcd clusters for Kubernetes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/)
- [Encrypting Confidential Data at Rest · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/encrypt-data/)
- [etcd API guarantees · etcd](https://etcd.io/docs/v3.6/learning/api_guarantees/)
- [SharedInformer contract in client-go v0.37.0](https://github.com/kubernetes/client-go/blob/v0.37.0/tools/cache/shared_informer.go)
- [Work queue code in client-go v0.37.0](https://github.com/kubernetes/client-go/tree/v0.37.0/util/workqueue)
- [Controllers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/controller/)
- [Server-Side Apply · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/server-side-apply/)
- [Declarative Management of Kubernetes Objects Using Configuration Files · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/manage-kubernetes-objects/declarative-config/)
- [KEP 555 · Server-side apply](https://github.com/kubernetes/enhancements/tree/master/keps/sig-api-machinery/555-server-side-apply)
- [API Priority and Fairness · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/cluster-administration/flow-control/)
- [KEP 1040 · Priority and fairness](https://github.com/kubernetes/enhancements/tree/master/keps/sig-api-machinery/1040-priority-and-fairness)

---

**Continue** · [04 · etcd and distributed state](../04-etcd-architecture/README.md)
