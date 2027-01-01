# 11.05 · Vertical adjustment and node capacity

[11 · Resources and autoscaling](../11-resource-management/README.md) · [Objective links · W3](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Horizontal scaling changes replica count. Vertical scaling changes the resource envelope of each replica. Node scaling changes the machines available for placement. These feedback loops observe different evidence and operate at different speeds.

## Vertical Pod Autoscaler

The external VPA project includes a recommender that uses historical demand, an admission component that can adjust new Pods and an updater that can apply selected changes according to mode. Recommendations can be observed without automatic changes. Applying them can require replacement or a supported in-place update. Kubernetes support for in-place CPU and memory resize does not imply a particular VPA mode is installed.

## Cluster Autoscaler

A node autoscaler can examine Pods considered unschedulable and simulate which configured machine groups could accommodate them. If a suitable group can grow, the provider creates machines that must still register and become usable. An impossible affinity rule or unsupported GPU type cannot be solved by more identical machines. Scale-down also depends on safe relocation of workloads.

## Interacting signals

A VPA doubles a CPU request while actual use remains constant. An HPA using CPU utilization now sees half its previous percentage. Simultaneous changes can fight one another. A queue-length metric and independently reviewed resource recommendations may give clearer control. New capacity can arrive minutes after a sudden burst, so latency-sensitive workloads need headroom.

## Remember

Match the feedback loop to the bottleneck and account for the delay before its action takes effect.

## Related explanations

- [11.04 · Horizontal scaling and the metrics pipeline](../11-resource-management/04-hpa.md)
- [15.01 · Metrics Server, resource signals and health](../15-kubernetes-observability/01-metrics.md)
- [17.16 · A horizontal autoscaler closes the loop](../17-kubernetes-internal-lifecycles/16-scale.md)

## Primary references

- [Vertical Pod Autoscaling · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/autoscaling/vertical-pod-autoscale/)
- [Vertical Pod Autoscaler](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler)
- [Node Autoscaling · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/cluster-administration/node-autoscaling/)
- [Cluster Autoscaler](https://github.com/kubernetes/autoscaler/tree/master/cluster-autoscaler)

---

**Previous** · [11.04 · Horizontal scaling and the metrics pipeline](../11-resource-management/04-hpa.md)

**Next** · [12.01 · Infrastructure readiness and cluster boundaries](../12-cluster-administration/01-foundation.md)
