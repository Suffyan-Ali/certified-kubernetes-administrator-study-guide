# 17.14 · A machine registers as a node

[17 · Internal lifecycles](../17-kubernetes-internal-lifecycles/README.md) · [Objective links · A3](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A new worker must trust the cluster and become a recognized client before it can participate in workload placement. Assume ordinary kubeadm discovery and kubelet TLS bootstrap.

## 1. Trust the endpoint

The joining machine discovers the cluster endpoint and verifies expected trust information. A short-lived bootstrap credential authenticates the initial enrollment path. The kubelet prepares a key and submits a request for its own client certificate. Approval policy and a functioning signer govern issuance.

## 2. Establish a node identity

Using the issued credentials, the kubelet communicates as the specific node. It creates or updates the Node record under the applicable authorization and admission controls. It reports capacity, addresses, system details and conditions. It maintains a Lease for lightweight heartbeat reporting.

## 3. Become eligible

Runtime health, network integration, cloud initialization and startup taints can affect readiness or placement. The scheduler observes Node updates through its cache and can consider eligible workloads as constraints allow. Registration may have succeeded while the worker is still unable to start an ordinary Pod.

## Remember

Discovery authenticates the destination. Bootstrap establishes the worker identity. Readiness concerns its ability to serve.

## Related explanations

- [10.05 · Node authorization and NodeRestriction](../10-kubernetes-security/05-nodes.md)
- [12.02 · kubeadm and the bootstrap dependency chain](../12-cluster-administration/02-bootstrap.md)
- [12.05 · Certificate lifecycle and cluster recovery](../12-cluster-administration/05-recovery.md)

## Primary references

- [TLS bootstrapping · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/kubelet-tls-bootstrapping/)
- [Nodes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/nodes/)
- [Implementation details · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/setup-tools/kubeadm/implementation-details/)

---

**Previous** · [17.13 · A Pod is deleted gracefully](../17-kubernetes-internal-lifecycles/13-delete.md)

**Next** · [17.15 · Node failure and replacement work](../17-kubernetes-internal-lifecycles/15-failure.md)
