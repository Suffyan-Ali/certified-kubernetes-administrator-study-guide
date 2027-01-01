# 16.15 · Ingress returns an unexpected response

[16 · Troubleshooting theory](../16-troubleshooting-theory/README.md) · [Objective links · T5](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A public application begins returning an unexpected page after a new domain is added. An inbound request crosses name resolution, transport, TLS, HTTP routing and backend selection. A failure near the front may never reach a Pod.

## Before route selection

An incorrect external address can reach the wrong controller. A certificate name mismatch can occur before the HTTP path is considered. A rule associated with a different IngressClass may never be programmed into the receiving controller.

## Route or upstream

A default page or 404 can indicate an unmatched host or path. The application itself might also return 404. A proxy-generated 502 or 503 can reflect an unreachable port, missing ready targets or a protocol mismatch. Status codes are clues. Controller access logs and application request identifiers locate the responder.

## Path-specific breakage

Only /orders fails while /health works under the same hostname. Shared TLS and external routing have succeeded for that request. Attention shifts to the selected path rule, controller-specific rewriting, Service port and receiving application's expected path.

## Remember

Identify who generated the HTTP response before changing route or backend assumptions.

## Related explanations

- [07.09 · Ingress resources and controllers](../07-kubernetes-networking/09-ingress.md)
- [07.10 · Gateway API listeners, routes and cross-namespace trust](../07-kubernetes-networking/10-gateway.md)
- [16.17 · A Gateway route is accepted but fails](../16-troubleshooting-theory/17-gateway.md)

## Primary references

- [Ingress · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/ingress/)
- [Debug Services · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/debug/debug-application/debug-service/)

---

**Previous** · [16.14 · Service connections fail intermittently](../16-troubleshooting-theory/14-service.md)

**Next** · [16.16 · A policy change isolates clients](../16-troubleshooting-theory/16-policy.md)
