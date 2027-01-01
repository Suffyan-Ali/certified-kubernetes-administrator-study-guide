# 15.03 · Container streams, node logs and retention

[15 · Observability and evidence](../15-kubernetes-observability/README.md) · [Objective links · T4](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A process writes regular output to stdout and diagnostics to stderr by convention. Both are byte streams. An application can use either for any severity, so the stream alone cannot classify an error.

## Capture and retrieval

In a standard Linux CRI setup the runtime captures output into node files. Records can identify time, stream and complete or partial lines. Kubelet handles rotation and serves the log request reached through the API server. A log request normally selects one Pod and one container. A normal combined view need not retain a separate filter for each stream. The split-stream query feature is alpha in v1.37.

## Which instance produced a line

The previous-instance selection can return output from a recently terminated container in the same Pod when retained. It cannot reconstruct a deleted Pod's history. Rotation limits what the ordinary log API can return. A file written only inside the application file system will not automatically enter standard output. A failed mount can leave no process and therefore no application logs.

## Node and control plane evidence

A node agent can collect multiple container files and forward them with namespace, Pod UID, container and node metadata. System services such as kubelet often report to the journal. Static control plane Pods commonly use container logs. Central retention should restrict access and redact sensitive payloads. Permission to read logs can expose information beyond a workload's public interface.

## A practical interpretation of stream names

A structured application can write information and warnings to stdout while reserving stderr for an unexpected crash. A library may send all messages to stderr. Container log records may also split a long message into fragments. The collector needs to preserve stream metadata and reconstruct records without assuming a single line always describes one request.

## Mechanism diagram

```mermaid
flowchart TD
 A["Application"] -->|"stdout and stderr"| R["Runtime capture"]
 R --> F["Container log files"]
 F --> K["Kubelet log reader"]
 K --> I["API server stream"]
 I --> U["Authorized reader"]
 F --> D["Node collection agent"]
 D --> B["Central log storage"]
 J["System service journal"] --> D
```

## Remember

Attribute each line to a stream, container instance, Pod UID, node and time range.

## Related explanations

- [06.02 · Init, sidecar and ephemeral containers](../06-kubernetes-workloads/02-companions.md)
- [11.02 · Quality of service and pressure eviction](../11-resource-management/02-pressure.md)
- [14.02 · Namespaces, cgroups and container isolation](../14-linux-and-container-internals/02-isolation.md)

## Primary references

- [Logging Architecture · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/cluster-administration/logging/)
- [Container Runtime Interface (CRI) · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/cri/)

---

**Previous** · [15.02 · Events, status and audit trails](../15-kubernetes-observability/02-events.md)

**Next** · [15.04 · Prometheus, Grafana and monitoring design](../15-kubernetes-observability/04-monitoring.md)
