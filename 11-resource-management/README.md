# 11 · Resources and autoscaling

[Guide](../README.md) · [Syllabus](../SYLLABUS.md) · [Glossary](../GLOSSARY.md) · [Objective map](../COVERAGE-MATRIX.md)

Distinguish a scheduling promise from a runtime ceiling. Connect metrics, demand, new replicas and physical capacity.

**Useful background** · Scheduling, containers, controllers and metrics as measurements over time

## Chapter index

- [11.01 · CPU scheduling, memory and limits](../11-resource-management/01-limits.md)
- [11.02 · Quality of service and pressure eviction](../11-resource-management/02-pressure.md)
- [11.03 · LimitRange and ResourceQuota admission](../11-resource-management/03-admission.md)
- [11.04 · Horizontal scaling and the metrics pipeline](../11-resource-management/04-hpa.md)
- [11.05 · Vertical adjustment and node capacity](../11-resource-management/05-capacity.md)

## Illustrated explanations

- [11.04 · Horizontal scaling and the metrics pipeline](../11-resource-management/04-hpa.md)

## Revision notes

- [11.01](../11-resource-management/01-limits.md) · CPU saturation often appears as delay. Memory exhaustion can terminate a process.
- [11.02](../11-resource-management/02-pressure.md) · QoS is one signal. Identify the scarce resource and the actor choosing the victim.
- [11.03](../11-resource-management/03-admission.md) · Quota tests whether a declaration can exist. Scheduling tests whether an accepted Pod fits.
- [11.04](../11-resource-management/04-hpa.md) · The HPA changes demand for replicas. The rest of the cluster determines when they serve.
- [11.05](../11-resource-management/05-capacity.md) · Match the feedback loop to the bottleneck and account for the delay before its action takes effect.

## Primary references

- [Resource Management for Pods and Containers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Control Group v2 · The Linux Kernel  documentation](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [Pod Quality of Service Classes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/pod-qos/)
- [Node-pressure Eviction · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/)
- [Limit Ranges · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/policy/limit-range/)
- [Resource Quotas · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/policy/resource-quotas/)
- [Horizontal Pod Autoscaling · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)
- [Metrics Server](https://github.com/kubernetes-sigs/metrics-server)
- [Resource metrics pipeline · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/)
- [Vertical Pod Autoscaling · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/autoscaling/vertical-pod-autoscale/)
- [Vertical Pod Autoscaler](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler)
- [Node Autoscaling · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/cluster-administration/node-autoscaling/)
- [Cluster Autoscaler](https://github.com/kubernetes/autoscaler/tree/master/cluster-autoscaler)

---

**Continue** · [12 · Cluster administration and resilience](../12-cluster-administration/README.md)
