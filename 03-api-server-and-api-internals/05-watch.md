# 03.05 · Lists, watches and consistent progress

[03 · API server and API internals](../03-api-server-and-api-internals/README.md) · [Supporting theory](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A client needs a starting picture of a collection and a way to learn subsequent changes. LIST supplies the picture. WATCH delivers a stream of changes. A resource version connects the two without relying on wall-clock time.

## A consistent starting point

A collection response has its own `metadata.resourceVersion`. It marks the point represented by the list. Individual objects can have much earlier versions. Large collections can be paginated using a continuation token. Continuing the same snapshot avoids mixing unrelated points in time. Streaming initial events are another supported pattern. In v1.37 streaming lists remain beta.

## Following changes and recovering

A watch after the collection version can deliver ADDED, MODIFIED and DELETED events. A BOOKMARK can indicate progress without changing an object. Bookmarks have no promised interval. After a disconnection the client can resume from a suitable version. If the server no longer has the requested history, an HTTP 410 Gone response requires rebuilding the view, usually through a fresh list.

## Interpreting resource versions

Pass the server-issued string back unchanged. It is not a timestamp or a count of changes to one object. For conformant Kubernetes 1.35 and later, documented numeric ordering applies to well-formed decimal versions of the same resource type within one cluster. Arbitrary precision is required. Never order unrelated resource types or assume the next version increases by exactly one.

## Freshness versus progress

For a normal list, an omitted resource version requests the most recent view under the API contract. The special value zero can permit an available view that may be older. A supported NotOlderThan request expresses a minimum freshness bound. An exact historical view can become unavailable after compaction. These choices help explain why two correct clients might briefly display different counts.

## Remember

A list version is a collection checkpoint. The newest item in that list cannot safely replace it.

## Related explanations

- [03.06 · Informers, work queues and reconciliation](../03-api-server-and-api-internals/06-informers.md)
- [04.04 · Compaction, defragmentation and snapshots](../04-etcd-architecture/04-maintenance.md)
- [17.02 · The API request and durable response](../17-kubernetes-internal-lifecycles/02-api.md)

## Primary references

- [Kubernetes API Concepts · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/using-api/api-concepts/)
- [etcd API guarantees · etcd](https://etcd.io/docs/v3.6/learning/api_guarantees/)

---

**Previous** · [03.04 · API storage, serialization and etcd](../03-api-server-and-api-internals/04-persistence.md)

**Next** · [03.06 · Informers, work queues and reconciliation](../03-api-server-and-api-internals/06-informers.md)
