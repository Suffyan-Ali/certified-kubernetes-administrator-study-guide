# 07.09 · Ingress resources and controllers

[07 · Networking and traffic](../07-kubernetes-networking/README.md) · [Objective links · N5](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Ingress is a namespaced API for HTTP and HTTPS routing. An Ingress controller watches that API and configures a reverse proxy or external load balancer. The object alone cannot open a public port.

## Class and routing rules

An IngressClass identifies the controller responsible for a class. `ingressClassName` connects the resource to it. A controller evaluates the requested host and path. Exact matches a full case-sensitive path. Prefix uses path elements, so /shop matches /shop/cart but not /shopping. Longest matching paths take precedence, with Exact winning a tie against Prefix. ImplementationSpecific delegates semantics to the implementation.

## TLS and the upstream hop

A client resolves the external address and offers a server name during TLS. The proxy needs matching certificate material, commonly in a referenced Secret. HTTP host and path then select a backend Service and Service port. A controller may use endpoint addresses directly. TLS termination at the edge does not automatically encrypt the backend hop.

## Operational boundaries

A wrong class can leave rules unapplied. A default backend response can mean no matching route. An upstream failure can follow a correct route match. The Ingress API is stable but frozen. A particular controller has its own support lifecycle. Gateway API is the direction for newer routing capabilities.

## The backend Service port

An Ingress backend usually names a Service in the same namespace and one of that Service's ports. If the Service exposes 443 and forwards to container port 8443, using 8443 as the Ingress Service port is incorrect unless the Service explicitly exposes it. The backend transport protocol is a separate implementation-specific decision. A numeric port alone does not prove the protocol spoken there.

## Remember

An Ingress resource expresses HTTP intent. A matching controller and a reachable proxy implement it.

## Related explanations

- [07.10 · Gateway API listeners, routes and cross-namespace trust](../07-kubernetes-networking/10-gateway.md)
- [16.15 · Ingress returns an unexpected response](../16-troubleshooting-theory/15-ingress.md)
- [16.17 · A Gateway route is accepted but fails](../16-troubleshooting-theory/17-gateway.md)

## Primary references

- [Ingress · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/ingress/)
- [Service · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/service/)

---

**Previous** · [07.08 · NetworkPolicy and bidirectional permission](../07-kubernetes-networking/08-policies.md)

**Next** · [07.10 · Gateway API listeners, routes and cross-namespace trust](../07-kubernetes-networking/10-gateway.md)
