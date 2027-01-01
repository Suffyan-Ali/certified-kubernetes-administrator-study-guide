# 13.03 · API aggregation and admission webhooks

[13 · Extending Kubernetes](../13-kubernetes-extensibility/README.md) · [Objective links · A8](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

API aggregation lets another API server serve an additional group and version behind the Kubernetes endpoint. An admission webhook is an external decision within an existing request. Both introduce dependencies with different failure reach.

## The aggregation layer

An APIService registration advertises a path and typically identifies a backing Service. The main API server handles the front door and proxies appropriate requests to the extension server. Trust between the proxy and extension protects forwarded identity. The extension server may delegate authorization using a SubjectAccessReview. Metrics Server is a common example. Failure can make metrics unavailable while core Pods remain readable.

## Webhook communication

A matching request leads to an HTTPS AdmissionReview exchange. The API server checks the webhook's serving identity with configured trust. The reply must match the request UID. A mutator may return a patch. A validator may refuse the request with a message. Failure policy controls call failures and timeouts. Ignore does not turn a deliberate rejection into approval.

## Avoiding a recovery deadlock

A policy service with no running endpoints rejects matching creations under a fail-closed policy. If it also intercepts creation of its own replacement, normal recovery can stall. Tight matching, short timeouts, redundant backends and explicit dependency analysis reduce the risk. In-process expression policies can remove a network hop for suitable checks.

## Remember

An APIService serves a path. A webhook participates in decisions on defined requests.

## Related explanations

- [15.01 · Metrics Server, resource signals and health](../15-kubernetes-observability/01-metrics.md)
- [17.18 · An admission decision becomes a stored object](../17-kubernetes-internal-lifecycles/18-admit.md)

## Primary references

- [Kubernetes API Aggregation Layer · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/extend-kubernetes/api-extension/apiserver-aggregation/)
- [Dynamic Admission Control · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/)
- [Validating Admission Policy · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/)

---

**Previous** · [13.02 · Controller design and the Operator pattern](../13-kubernetes-extensibility/02-operators.md)

**Next** · [13.04 · Extension contracts across the cluster](../13-kubernetes-extensibility/04-interfaces.md)
