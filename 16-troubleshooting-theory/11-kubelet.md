# 16.11 · A kubelet stops reporting

[16 · Troubleshooting theory](../16-troubleshooting-theory/README.md) · [Objective links · T2](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A worker continues to answer existing HTTP requests while its Lease no longer advances. Kubelet is the node's management agent. Containers may continue under the runtime when their manager cannot reach the control plane.

## Local process versus remote path

An absent service process or repeated startup failures suggest configuration, runtime socket or host prerequisites. A live process reporting connection deadlines points toward API routing or availability. A trust error, expiry or denied update instead indicates a credential or authorization path.

## Asymmetric reachability

Status travels from kubelet toward the API. A log request usually requires a path from the API toward the node. One direction can fail while the other works. A successful application request uses another path and can survive either interruption.

## Why replacement can be delayed

The node controller works from observed health and timeouts. Eviction behavior depends on taints, tolerations and wider zone health. A brief reporting interruption can resolve without needing a replacement. Repeating restarts without understanding the underlying failure can lengthen the interruption.

## Remember

An unchanging Lease identifies lost reporting. It cannot by itself prove that local processes stopped.

## Related explanations

- [02.05 · Data paths, proxies and availability](../02-kubernetes-architecture/05-paths.md)
- [12.04 · Highly available endpoints and etcd topologies](../12-cluster-administration/04-ha.md)
- [17.17 · Identity becomes an authorization decision](../17-kubernetes-internal-lifecycles/17-auth.md)

## Primary references

- [Nodes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/nodes/)
- [TLS bootstrapping · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/kubelet-tls-bootstrapping/)

---

**Previous** · [16.10 · Pressure eviction and local disk exhaustion](../16-troubleshooting-theory/10-pressure.md)

**Next** · [16.12 · The runtime cannot create a sandbox](../16-troubleshooting-theory/12-runtime.md)
