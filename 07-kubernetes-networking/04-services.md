# 07.04 · Services, selectors and EndpointSlices

[07 · Networking and traffic](../07-kubernetes-networking/README.md) · [Objective links · N3](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A Service represents a logical destination whose actual backend addresses may change. The Service describes the contract. EndpointSlices publish the candidate addresses and ports that consumers can use.

## From labels to endpoint records

For a selector-based Service, a controller observes Pods in the same namespace with matching labels. It groups addresses into EndpointSlices linked to the Service. Each slice describes an address family, ports and individual endpoints. A Service can own many slices. Consumers must combine them and tolerate duplicate observations during changes. The older Endpoints API is deprecated since v1.33.

## Ready, serving and terminating

A ready condition usually describes eligibility for normal traffic. Terminating signals deletion. Serving can describe an endpoint still handling work while terminating. Traffic implementations can make limited fallback decisions when only terminating backends remain. Publishing not-ready addresses changes normal assumptions. A client that ignores conditions can send work too early.

## Ports and selectorless Services

A Service can offer port 80 and resolve a named target to port 8080 on a Pod. A declared container port does not make a process listen. A Service without a selector can use independently managed EndpointSlices for external backends. Only trusted controllers should publish such destinations because they influence where client data travels.

## Readiness under change

When a Pod is deleted, a terminating endpoint can still be serving existing traffic. The conditions let an implementation distinguish a draining process from an immediately unusable one. Consumers should also handle unknown values according to the API's compatibility rules. An EndpointSlice record is a published observation and can lag a process that just exited.

## Remember

Read the client port, the resolved endpoint port and actual listener as three separate facts.

## Related explanations

- [01.04 · Objects, names and identity](../01-kubernetes-fundamentals/04-objects.md)
- [06.04 · ReplicaSets, ownership and adoption](../06-kubernetes-workloads/04-replicas.md)
- [06.09 · Garbage collection, finalizers and termination](../06-kubernetes-workloads/09-deletion.md)

## Primary references

- [Service · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/service/)
- [EndpointSlices · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/endpoint-slices/)

---

**Previous** · [07.03 · Overlays, underlays, Calico and Cilium](../07-kubernetes-networking/03-routing.md)

**Next** · [07.05 · ClusterIP, NodePort and LoadBalancer](../07-kubernetes-networking/05-exposure.md)
