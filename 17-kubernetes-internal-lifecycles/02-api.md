# 17.02 · The API request and durable response

[17 · Internal lifecycles](../17-kubernetes-internal-lifecycles/README.md) · [Supporting theory](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Follow one ordinary update to an existing namespaced object. It is useful to mark the points where an error can still leave persistent state untouched and where a lost response instead leaves the outcome uncertain.

## 1. Establish the request

A client resolves a resource path and sends an HTTPS operation. TLS authenticates the server. The API request machinery derives attributes such as resource, namespace, verb and subresource. Authentication establishes the caller. Priority and fairness can queue eligible traffic. Authorization determines whether that caller may attempt the operation.

## 2. Prepare the candidate

The handler decodes data, negotiates versions, loads existing state where required and computes a candidate. Mutating admission can change it. Resource validation and validating admission examine the resulting state. Some decoding and schema errors can occur earlier. A dry-run request can stop without persistence.

## 3. Commit or conflict

The storage layer tests relevant preconditions when updating the encoded record. A conflicting revision can require a fresh decision. After a successful store transaction, the API can return the resulting representation and notify observers through watches. A client timeout after commit can leave the update real even if the caller saw no success.

## Mechanism diagram

```mermaid
sequenceDiagram
 participant C as Client
 participant A as API server
 participant P as Admission
 participant E as Etcd
 C->>A: Authenticated update request
 A->>A: Check permission and decode
 A->>P: Evaluate proposed change
 P-->>A: Mutated and validated result
 A->>E: Conditional storage transaction
 alt Version still matches
 E-->>A: Committed version
 A-->>C: Updated representation
 else Concurrent change
 E-->>A: Comparison failed
 A-->>C: Conflict for stale update
 end
```

## Remember

The storage decision is the boundary for durable API state. A client response and a watch event are separate observations.

## Related explanations

- [03.05 · Lists, watches and consistent progress](../03-api-server-and-api-internals/05-watch.md)
- [03.06 · Informers, work queues and reconciliation](../03-api-server-and-api-internals/06-informers.md)
- [04.04 · Compaction, defragmentation and snapshots](../04-etcd-architecture/04-maintenance.md)

## Primary references

- [Kubernetes API Concepts · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/api-concepts/)
- [Admission Control in Kubernetes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)

---

**Previous** · [17.01 · From kubectl apply to Running and Ready](../17-kubernetes-internal-lifecycles/01-apply.md)

**Next** · [17.03 · A Deployment creates a new revision](../17-kubernetes-internal-lifecycles/03-deployment.md)
