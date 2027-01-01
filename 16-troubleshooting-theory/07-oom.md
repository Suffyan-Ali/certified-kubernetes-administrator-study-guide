# 16.07 · OOMKilled despite spare node memory

[16 · Troubleshooting theory](../16-troubleshooting-theory/README.md) · [Objective links · T3](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A report container terminates as OOMKilled, yet its node shows several GiB available. This is consistent with a smaller memory boundary around the workload.

## Which boundary failed

A memory cgroup has its own accounting and limit. Allocation can hit that limit even while the node is comfortable. A system-wide shortage can also trigger kernel OOM handling. Correlating the relevant cgroup's memory events, ancestor limits, node kernel evidence and Pod status separates these cases.

## The invisible peak

A 30-second series can miss a rapid allocation spike. A language heap may be smaller than total memory because native libraries, caches and memory-backed temporary files consume space too. Exit 137 often accompanies a forced kill but is insufficient proof of an OOM by itself.

## What recovery means

A kubelet may restart the affected container inside the same Pod. A node pressure eviction ends the Pod. A larger limit can move pressure to other tenants if requests remain unrealistic. A durable explanation compares peak demand and concurrency with both the container budget and node headroom.

## Remember

Compare the killed process's accounting boundary with the sampling interval and the node's condition.

## Related explanations

- [11.01 · CPU scheduling, memory and limits](../11-resource-management/01-limits.md)
- [11.02 · Quality of service and pressure eviction](../11-resource-management/02-pressure.md)

## Primary references

- [Resource Management for Pods and Containers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Node-pressure Eviction · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/)

---

**Previous** · [16.06 · CrashLoopBackOff and repeated exits](../16-troubleshooting-theory/06-crash.md)

**Next** · [16.08 · A Pod stays Terminating](../16-troubleshooting-theory/08-terminating.md)
