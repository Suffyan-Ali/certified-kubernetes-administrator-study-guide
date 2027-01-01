# Reading the v1.37 edition

[Home](README.md) · [Primary references](REFERENCES.md) · [Objective matrix](COVERAGE-MATRIX.md)

The [Linux Foundation FAQ](https://docs.linuxfoundation.org/tc-docs/certification/faq-cka-ckad-cks) listed Kubernetes v1.37 for the CKA environment on 1 January 2027. The [CNCF curriculum index](https://github.com/cncf/curriculum) also identified v1.37. A later upstream Kubernetes release can exist before an exam environment changes. This guide does not assume an exam patch number or a particular cloud provider.

## Behavior that can differ between study materials

| Subject | Interpretation for this edition |
| --- | --- |
| [Native sidecars](06-kubernetes-workloads/02-companions.md) | Stable since v1.33. An always-restarting init container can outlive ordinary initialization. |
| [Legacy Endpoints](07-kubernetes-networking/04-services.md) | Deprecated since v1.33. EndpointSlice is the reference model for current Service discovery. |
| [IPVS](07-kubernetes-networking/06-proxy.md) | Deprecated since v1.35. The historical kernel implementation remains relevant to existing installations. |
| [Ingress](07-kubernetes-networking/09-ingress.md) | The stable API is frozen. That status is distinct from removal of old beta versions or retirement of a particular controller. |
| [Scheduling groups](05-kubernetes-scheduling/01-queues.md) | Beta and disabled by default in the v1.37 documentation. Ordinary placement is explained separately. |
| [Resource versions](03-api-server-and-api-internals/05-watch.md) | Respect the documented same-resource comparison rules. Preserve the string when resuming a watch. |
| [Streaming lists](03-api-server-and-api-internals/05-watch.md) | Beta in this edition. The conventional list and watch path remains a useful model. |
| [Pod resource budgets](05-kubernetes-scheduling/03-fit.md) | Pod-level resources are beta. Conventional per-container accounting is the baseline for numerical examples. |
| [Container resource resizing](11-resource-management/05-capacity.md) | In-place CPU and memory resize is stable since v1.35. An installed autoscaler still controls how recommendations are applied. |
| [Separate log streams](15-kubernetes-observability/03-logs.md) | The Pod log split-stream query is alpha. Standard output and error exist independently of support for selecting them through the API. |
| [Runtime integration](14-linux-and-container-internals/05-runtime.md) | The old built-in dockershim was removed in v1.24. CRI and OCI describe different contracts. |
| [Gateway API](07-kubernetes-networking/10-gateway.md) | Version and feature support depend on installed APIs and controller conformance. A Kubernetes minor release alone is insufficient. |

## Interpretation boundaries

The ordinary examples assume Linux nodes, an API server backed by etcd, a conventional kubelet and a working implementation for each named external interface. Windows nodes, managed control planes, alternative network data planes, custom schedulers and virtualized runtimes can change the mechanism. External project guides describe examples of those implementations. Their release versions are independent of the CKA environment.
