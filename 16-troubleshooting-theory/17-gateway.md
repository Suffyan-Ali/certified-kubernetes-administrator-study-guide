# 16.17 · A Gateway route is accepted but fails

[16 · Troubleshooting theory](../16-troubleshooting-theory/README.md) · [Objective links · T5](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A Gateway listener exists and a route displays Accepted. Requests to one backend fail. Acceptance is an attachment decision for a particular parent and controller. It cannot prove that every reference resolves.

## Which status is current

A route may have several parent status entries. The relevant controller, parent, listener and observed generation must match the actual request. An old true condition can describe an earlier specification. Programmed on the Gateway answers a different question from acceptance of a child route.

## Cross-namespace reference

An HTTPRoute in web points at a Service in payments. The listener permits web to attach. Payments must also consent to the backend reference through an applicable ReferenceGrant. Missing consent or a wrong Service port can make ResolvedRefs false even though attachment was allowed.

## A valid reference with no capacity

A Service can exist and still have no eligible endpoints. If only a weighted portion of traffic targets that Service, failure may appear intermittent. Following each referenced backend and the actual data-plane behavior explains the pattern without treating every error as a rejected route.

## Remember

Read conditions against their parent and generation, then follow the individual backend reference.

## Related explanations

- [07.09 · Ingress resources and controllers](../07-kubernetes-networking/09-ingress.md)
- [07.10 · Gateway API listeners, routes and cross-namespace trust](../07-kubernetes-networking/10-gateway.md)
- [16.15 · Ingress returns an unexpected response](../16-troubleshooting-theory/15-ingress.md)

## Primary references

- [Troubleshooting and Status · Gateway API](https://gateway-api.sigs.k8s.io/docs/concepts/troubleshooting/)
- [ReferenceGrant · Gateway API](https://gateway-api.sigs.k8s.io/reference/api-types/referencegrant/)

---

**Previous** · [16.16 · A policy change isolates clients](../16-troubleshooting-theory/16-policy.md)

**Next** · [16.18 · A claim remains unbound](../16-troubleshooting-theory/18-binding.md)
