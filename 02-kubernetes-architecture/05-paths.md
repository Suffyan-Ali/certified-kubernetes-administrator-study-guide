# 02.05 · Data paths, proxies and availability

[02 · Cluster architecture](../02-kubernetes-architecture/README.md) · [Objective links · A5](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A cluster contains several communication paths, each with its own credentials and failure modes. High availability depends on redundant paths as well as redundant processes.

## Worker to API and API to worker

Kubelets normally use authenticated HTTPS to observe assigned work and post heartbeats. Requests for logs, port forwarding or interactive streams can travel from the API server to a kubelet through a separate route. An optional connectivity proxy can mediate that direction. A node that can report status can still be unreachable for log retrieval.

## Service forwarding

Kube-proxy watches Services and EndpointSlices and programs local forwarding rules. Linux ordinarily handles matching packets using those rules. Some network implementations replace this function with their own data plane. The CNI connection of a Pod to a network and selection of a Service backend are distinct responsibilities.

## What survives a partition

If workers lose API access, existing kernel rules and containers can continue for a while. Changes to endpoints stop arriving. A surviving old route can point to a removed Pod. A redundant API endpoint reduces server failures but cannot repair an isolated node, a failed upstream router or a lost etcd majority.

## Remember

Test each direction conceptually. A working heartbeat does not prove the reverse connection works.

## Related explanations

- [12.04 · Highly available endpoints and etcd topologies](../12-cluster-administration/04-ha.md)
- [16.11 · A kubelet stops reporting](../16-troubleshooting-theory/11-kubelet.md)
- [17.17 · Identity becomes an authorization decision](../17-kubernetes-internal-lifecycles/17-auth.md)

## Primary references

- [Communication between Nodes and the Control Plane · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/control-plane-node-communication/)
- [Virtual IPs and Service Proxies · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/networking/virtual-ips/)
- [Options for Highly Available Topology · Kubernetes](https://v1-37.docs.kubernetes.io/docs/setup/production-environment/tools/kubeadm/ha-topology/)

---

**Previous** · [02.04 · The scheduler and the kubelet](../02-kubernetes-architecture/04-placement.md)

**Next** · [03.01 · Resource paths, REST and discovery](../03-api-server-and-api-internals/01-rest.md)
