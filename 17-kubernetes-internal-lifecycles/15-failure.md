# 17.15 · Node failure and replacement work

[17 · Internal lifecycles](../17-kubernetes-internal-lifecycles/README.md) · [Objective links · T1](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A worker loses control plane connectivity while hosting one of three web replicas. Silence can mean either a failed machine or a network partition. Kubernetes must make progress without assuming those two cases are identical.

## 1. Missing observations

Lease renewals and node status updates stop reaching the API. After the monitoring grace conditions are met, the control plane can mark readiness Unknown and add an unreachable taint. Pod readiness and endpoint publication can change. The old process may still run in the isolated network.

## 2. Eviction and replacement

NoExecute tolerations determine how long affected Pods can remain bound before taint-based eviction, subject to wider failure handling. When a managed Pod is no longer counted as active, the ReplicaSet can request a replacement. The scheduler chooses another feasible machine and the new kubelet prepares the new Pod. Its identity is different.

## 3. Restore service safely

The replacement must pass readiness before normal endpoint selection. A stateful member may wait for its previous identity or storage to be safely released. If the original worker returns, its kubelet reconciles local tasks with the authoritative assignments. Application-level fencing protects against simultaneous writers during uncertainty.

## Mechanism diagram

```mermaid
flowchart TD
 A["Lease renewals stop"] --> B{"Reporting returns in time?"}
 B -->|Yes| C["Evaluate current health"]
 B -->|No| D["Readiness unknown and taints"]
 D --> E["Traffic eligibility changes"]
 D --> F{"Eviction becomes eligible?"}
 F -->|No| G["Continue observing"]
 F -->|Yes| H["Controller detects missing capacity"]
 H --> I["New Pod placement and startup"]
 I --> J["Replacement readiness"]
 J --> E
 G --> B
```

## Remember

Recovery starts with uncertain evidence and ends with verified replacement capacity and safe handling of the old instance.

## Related explanations

- [05.05 · Taints, tolerations and static Pods](../05-kubernetes-scheduling/05-taints.md)
- [12.03 · Node registration, health and maintenance](../12-cluster-administration/03-nodes.md)
- [06.07 · StatefulSets and DaemonSets](../06-kubernetes-workloads/07-identity.md)

## Primary references

- [Nodes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/nodes/)
- [Taints and Tolerations · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)
- [StatefulSets · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/statefulset/)

---

**Previous** · [17.14 · A machine registers as a node](../17-kubernetes-internal-lifecycles/14-register.md)

**Next** · [17.16 · A horizontal autoscaler closes the loop](../17-kubernetes-internal-lifecycles/16-scale.md)
