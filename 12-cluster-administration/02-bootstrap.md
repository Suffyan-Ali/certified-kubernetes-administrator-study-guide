# 12.02 · kubeadm and the bootstrap dependency chain

[12 · Cluster administration and resilience](../12-cluster-administration/README.md) · [Objective links · A3](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

kubeadm coordinates creation and maintenance of the core Kubernetes control plane. It supplies a conventional bootstrap process. The machine fleet, operating system, compatible runtime and chosen Pod network remain separate responsibilities.

## Breaking the dependency cycle

An API server cannot initially rely on a scheduler that itself needs the API. kubeadm prepares configuration, certificates, component credentials and static Pod descriptions. A locally running kubelet can start those control plane containers from disk. A stacked design also runs local etcd. External etcd must already be reachable and trusted.

## Establishing shared state

Once the API becomes available, bootstrap logic can publish cluster configuration, arrange trust and RBAC for joining machines, identify the control plane node and register add-ons. CoreDNS normally runs as a Deployment. Kube-proxy commonly runs as a DaemonSet unless the platform uses another implementation. An API response can succeed before add-ons have usable Pod networking.

## Trust during join

A new machine must authenticate the cluster it is joining and demonstrate authority to enroll. Discovery can use a trusted CA key hash and a time-limited bootstrap token. The kubelet then obtains its own identity through certificate request and approval. A joining control plane instance also needs appropriate signing material and, for stacked topology, safe etcd membership coordination.

## Configuration responsibilities

In the kubeadm API, ClusterConfiguration describes shared choices such as Kubernetes version, networking and the stable control plane endpoint. InitConfiguration supplies local bootstrap details for the first control plane host. JoinConfiguration describes discovery and registration for another machine. Kubelet configuration controls node-agent behavior. Editing a bootstrap record alone cannot guarantee every already-running component has adopted the new values.

## Remember

Local static manifests let core components start before the API can manage ordinary workloads.

## Related explanations

- [10.05 · Node authorization and NodeRestriction](../10-kubernetes-security/05-nodes.md)
- [17.14 · A machine registers as a node](../17-kubernetes-internal-lifecycles/14-register.md)
- [12.05 · Certificate lifecycle and cluster recovery](../12-cluster-administration/05-recovery.md)

## Primary references

- [Implementation details · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/setup-tools/kubeadm/implementation-details/)
- [TLS bootstrapping · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/kubelet-tls-bootstrapping/)
- [Create static Pods · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/configure-pod-container/static-pod/)
- [kubeadm Configuration (v1beta4) · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/config-api/kubeadm-config.v1beta4/)

---

**Previous** · [12.01 · Infrastructure readiness and cluster boundaries](../12-cluster-administration/01-foundation.md)

**Next** · [12.03 · Node registration, health and maintenance](../12-cluster-administration/03-nodes.md)
