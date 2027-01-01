# 03.04 · API storage, serialization and etcd

[03 · API server and API internals](../03-api-server-and-api-internals/README.md) · [Supporting theory](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Kubernetes normally persists built-in state in etcd through the API server's storage layer. This layer translates API objects into the representation and key used by the backend.

## From object to bytes

A request can enter as JSON. For supported types the stored encoding can be Protocol Buffers. The storage version can differ from the external version. A storage transformer can encrypt selected resources before persistence. The precise backend key layout is an implementation detail. Clients should use the Kubernetes API contract.

## A transactional update

The storage layer tests expectations against the existing record. A creation can require that the key be absent. An update can require that the record still match the observed revision. An etcd transaction performs comparison and change atomically. A controller cannot claim success merely because it previously read a matching value.

## What a successful transaction covers

Creation of a Deployment is separate from creation of its children. A storage commit cannot also guarantee a cloud load balancer, a volume or a listening socket. External actions can lag, fail or succeed despite a lost reply. Writing directly into the store bypasses normal Kubernetes validation, authorization and audit boundaries.

## What encrypted records reveal

A transformer protects selected stored values. It does not automatically hide every storage key, access pattern or API response. A valid API reader can still obtain the decoded object. A snapshot also depends on the key configuration from its own era. Treat database access, API permissions, backup retention and cryptographic key custody as distinct responsibilities.

## Remember

One object's persistence is a narrow guarantee. Dependent objects and external systems converge separately.

## Related explanations

- [02.02 · The API server and its durable store](../02-kubernetes-architecture/02-state.md)
- [04.01 · The key space and revision history](../04-etcd-architecture/01-revisions.md)
- [16.23 · The API responds but changes stall](../16-troubleshooting-theory/23-control.md)

## Primary references

- [Kubernetes API Concepts · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/api-concepts/)
- [Operating etcd clusters for Kubernetes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/)
- [Encrypting Confidential Data at Rest · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/encrypt-data/)

---

**Previous** · [03.03 · Mutation, validation and admission](../03-api-server-and-api-internals/03-admission.md)

**Next** · [03.05 · Lists, watches and consistent progress](../03-api-server-and-api-internals/05-watch.md)
