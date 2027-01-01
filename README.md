# Certified Kubernetes Administrator · Theory Study Guide

![CKA v1.37 theory guide by Suffyan Ali](architecture-diagrams/cover.svg)

![Kubernetes v1.37](https://img.shields.io/badge/Kubernetes-v1.37-2855be) ![CKA theory](https://img.shields.io/badge/CKA-theory-164476) ![Mermaid](https://img.shields.io/badge/Diagrams-Mermaid-107467)

**[Start the first chapter](01-kubernetes-fundamentals/01-orchestration.md) · [Browse the full syllabus](SYLLABUS.md) · [Read by exam objective](COVERAGE-MATRIX.md) · [Follow the study roadmap](STUDY-ROADMAP.md)**

Why can a Pod stay Pending when a cluster has free CPUs? How can DNS succeed while every request fails? What survives when a worker loses its connection to the control plane?

This guide follows decisions through the Kubernetes API, controllers, scheduler, worker and Linux kernel. It is written for administrators, platform engineers and readers preparing for the CKA. Each chapter explains one major topic, the responsible components, a failure or design trade-off and the central point to remember.

## Architecture overview

The [cluster diagram](02-kubernetes-architecture/01-cluster.md) shows the API server between clients and stored state. Controllers and the scheduler watch the API. Each worker’s kubelet acts on assigned Pods through its local runtime. The [network and storage diagrams](architecture-diagrams/README.md) show where traffic and application data travel.

## A short technical tour

A shop changes its checkout Deployment. The API accepts the change. A controller creates a new ReplicaSet. New Pods still need admission, placement, working volumes, a network and an application that can serve. Only then can updated traffic rules begin to direct customers to the new version.

- [Follow the request from apply to readiness](17-kubernetes-internal-lifecycles/01-apply.md).
- [See why a surge replica can fail even on an empty node](11-resource-management/03-admission.md).
- [Trace a connection from Service name to endpoint](17-kubernetes-internal-lifecycles/08-service.md).
- [Understand a failure during the rollout](16-troubleshooting-theory/14-service.md).

## Exam alignment

**Kubernetes v1.37** · Researched 1 January 2027 · Theory and conceptual examples

The [Linux Foundation exam FAQ](https://docs.linuxfoundation.org/tc-docs/certification/faq-cka-ckad-cks) and [CNCF curriculum repository](https://github.com/cncf/curriculum) identify v1.37 for this edition. The [CNCF certification page](https://www.cncf.io/training/certification/cka/) gives the domain weights. The [coverage matrix](COVERAGE-MATRIX.md) connects all 27 listed competencies to their chapters. The links measure documented subject coverage. The examination itself is performance-based, so a reading guide cannot confer operational readiness.

| Official domain | Weight | Objectives | Main reading |
| --- | ---: | ---: | --- |
| Cluster architecture, installation and configuration | 25% | 8 | [02](02-kubernetes-architecture/README.md), [09](09-configuration-management/README.md), [10](10-kubernetes-security/README.md), [12](12-cluster-administration/README.md), [13](13-kubernetes-extensibility/README.md) |
| Workloads and scheduling | 15% | 5 | [05](05-kubernetes-scheduling/README.md), [06](06-kubernetes-workloads/README.md), [09](09-configuration-management/README.md), [11](11-resource-management/README.md) |
| Services and networking | 20% | 6 | [07](07-kubernetes-networking/README.md), [17](17-kubernetes-internal-lifecycles/README.md) |
| Storage | 10% | 3 | [08](08-kubernetes-storage/README.md), [17](17-kubernetes-internal-lifecycles/README.md) |
| Troubleshooting | 30% | 5 | [15](15-kubernetes-observability/README.md), [16](16-troubleshooting-theory/README.md), [17](17-kubernetes-internal-lifecycles/README.md) |

CNCF calls the network domain “Servicing and Networking” in the reviewed PDF. Scope codes point to public curriculum competencies. **Supporting theory** includes details such as Raft, Linux isolation and distributed tracing. The [version notes](VERSION-NOTES.md) distinguish stable, beta, alpha, deprecated and removed behavior.

## Module index

**134 chapters** · 470 named subtopics · 28 diagrams · 175 glossary entries

| Module | Chapter index | Chapters |
| --- | --- | ---: |
| 01 | [Kubernetes fundamentals](01-kubernetes-fundamentals/README.md) | 5 |
| 02 | [Cluster architecture](02-kubernetes-architecture/README.md) | 5 |
| 03 | [API server and API internals](03-api-server-and-api-internals/README.md) | 8 |
| 04 | [etcd and distributed state](04-etcd-architecture/README.md) | 5 |
| 05 | [Scheduling and placement](05-kubernetes-scheduling/README.md) | 6 |
| 06 | [Workloads and availability](06-kubernetes-workloads/README.md) | 10 |
| 07 | [Networking and traffic](07-kubernetes-networking/README.md) | 10 |
| 08 | [Storage and data lifetime](08-kubernetes-storage/README.md) | 6 |
| 09 | [Configuration, Helm and Kustomize](09-configuration-management/README.md) | 4 |
| 10 | [Security and access control](10-kubernetes-security/README.md) | 7 |
| 11 | [Resources and autoscaling](11-resource-management/README.md) | 5 |
| 12 | [Cluster administration and resilience](12-cluster-administration/README.md) | 6 |
| 13 | [Extending Kubernetes](13-kubernetes-extensibility/README.md) | 4 |
| 14 | [Linux and the container runtime](14-linux-and-container-internals/README.md) | 5 |
| 15 | [Observability and evidence](15-kubernetes-observability/README.md) | 5 |
| 16 | [Troubleshooting theory](16-troubleshooting-theory/README.md) | 25 |
| 17 | [Internal lifecycles](17-kubernetes-internal-lifecycles/README.md) | 18 |

For a first reading, follow [the roadmap](STUDY-ROADMAP.md) through modules 01–04, then move to module 14 before scheduling and workloads.

Each numbered directory has a reading index, individual chapter files, a short revision list and primary sources. Use **Previous** and **Next** for continuous reading. **Related explanations** connect causes to consequences across modules.

## Reading resources

| Resource | Purpose |
| --- | --- |
| [Complete chapter inventory](SYLLABUS.md) | Every numbered chapter and its named subtopics |
| [Curriculum map](COVERAGE-MATRIX.md) | Coverage by official competency |
| [Three reading routes](STUDY-ROADMAP.md) | First reading, curriculum revision or interview preparation |
| [Architecture atlas](architecture-diagrams/README.md) | Diagrams embedded beside the mechanisms they explain |
| [Glossary](GLOSSARY.md) | Terms linked back to their full explanations |
| [Revision notes](revision-notes/README.md) | Key distinctions by module |
| [Version notes](VERSION-NOTES.md) | Release-sensitive concepts and implementation assumptions |
| [References](REFERENCES.md) | Versioned manuals, source code, standards and design proposals |
| [Editorial review](PROGRESS.md) · [Changes](CHANGELOG.md) | Completion record and release history |

## About the author

**Suffyan Ali** · Kubernetes, Linux administration and DevOps

[GitHub](https://github.com/Suffyan-Ali) · [LinkedIn](https://www.linkedin.com/in/suffyanali)

I wrote these notes to connect the state an administrator sees with the decision that produced it. The most valuable distinction in an incident is often between the last step we know succeeded and the next component that should have acted.

This independent educational resource has no official affiliation with CNCF or The Linux Foundation. It contains original explanations of publicly available topics. There are no exam questions, labs, installation walkthroughs or implementation assignments. The [copyright notice](LICENSE) reserves the author's rights.
