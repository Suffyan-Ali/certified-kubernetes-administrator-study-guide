# 07.10 · Gateway API listeners, routes and cross-namespace trust

[07 · Networking and traffic](../07-kubernetes-networking/README.md) · [Objective links · N4](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Gateway API separates responsibility for traffic infrastructure from responsibility for application routes. Its resources are commonly delivered as CRDs. A compatible controller supplies the actual data plane and reports status.

## Classes, gateways and listeners

A cluster-scoped GatewayClass identifies a controller and its infrastructure model. A namespaced Gateway requests listeners. Each listener declares protocol, port and optional hostname and TLS settings. Its allowedRoutes rules constrain which route kinds and namespaces can attach. Supported capabilities vary by implementation and API channel.

## The two directions of consent

An HTTPRoute uses parentRefs to request attachment, optionally to a named listener. Hostnames must intersect where applicable. Matches can examine a path or other HTTP attributes. Backend references identify Services and ports. Cross-namespace access to a backend generally requires a ReferenceGrant in the destination namespace. Listener consent to attach and backend permission to refer are separate checks.

## A weighted migration

An accepted route assigns weights 9 and 1 to old and new Service backends. This describes proportional traffic, with no guarantee about a particular ten requests. The relevant parent status can show Accepted while ResolvedRefs is false for a bad backend. Programmed on the Gateway describes data-plane configuration. Even these conditions together cannot prove a healthy application. Compare their observed generation with the current spec.

## Attachment is directional

Imagine a listener that accepts HTTPRoutes only from namespaces labeled shared-edge. A route in reports may request attachment using parentRefs and still be refused if its namespace lacks the label. A ReferenceGrant created by a separate database namespace cannot override that listener rule. Permission for a route to attach belongs to the listener owner. Permission to reference an external backend belongs to that backend's namespace.

## Mechanism diagram

```mermaid
flowchart TD
 C["GatewayClass"] --> G["Gateway listener"]
 R["HTTPRoute"] --> A{"Parent and listener agree?"}
 G --> A
 A -->|No| X["Attachment rejected"]
 A -->|Yes| B{"Backend reference valid?"}
 P["Destination ReferenceGrant when required"] --> B
 B -->|No| Y["Unresolved reference"]
 B -->|Yes| D["Controller programs data plane"]
 D --> S["Selected Service and endpoints"]
```

## Remember

Read attachment, reference resolution, programming and backend health in that order.

## Related explanations

- [06.06 · Release strategies and rollback boundaries](../06-kubernetes-workloads/06-rollback.md)
- [17.12 · A rolling update replaces old capacity](../17-kubernetes-internal-lifecycles/12-rollout.md)
- [07.09 · Ingress resources and controllers](../07-kubernetes-networking/09-ingress.md)

## Primary references

- [API Overview · Gateway API](https://gateway-api.sigs.k8s.io/docs/concepts/api-overview/)
- [ReferenceGrant · Gateway API](https://gateway-api.sigs.k8s.io/reference/api-types/referencegrant/)
- [Troubleshooting and Status · Gateway API](https://gateway-api.sigs.k8s.io/docs/concepts/troubleshooting/)
- [Gateway API · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/gateway/)

---

**Previous** · [07.09 · Ingress resources and controllers](../07-kubernetes-networking/09-ingress.md)

**Next** · [08.01 · Ephemeral data and volume lifetimes](../08-kubernetes-storage/01-lifetimes.md)
