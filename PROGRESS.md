# Editorial progress and review record

[Home](README.md) · [Coverage matrix](COVERAGE-MATRIX.md) · [Change history](CHANGELOG.md)

## Edition 1.0.0

**Research baseline** · 1 January 2027 · Kubernetes v1.37

| Phase | Evidence |
| --- | --- |
| Research | [Primary references](REFERENCES.md) and [version notes](VERSION-NOTES.md) |
| Curriculum | [Competency mapping](COVERAGE-MATRIX.md) and [named subtopics](SYLLABUS.md) |
| Structure | [Module navigation](README.md) and [reading paths](STUDY-ROADMAP.md) |
| Theory | Individual files with explanations, examples, summaries and chapter references |
| Internal mechanisms | [Diagram atlas](architecture-diagrams/README.md), incident narratives and lifecycles |
| Revision | [Module summaries](revision-notes/README.md) and [linked terms](GLOSSARY.md) |
| Editorial checks | Scope comparison, chapter inventory, link and Markdown review, source retrieval, diagram rendering and credential pattern screening |
| Publication | The [releases page](https://github.com/Suffyan-Ali/certified-kubernetes-administrator-study-guide/releases) identifies published editions independently of changes on main. |

## Chapter inventory

| Module | Chapters | Named subtopics | Diagrams |
| --- | ---: | ---: | ---: |
| [01 · Kubernetes fundamentals](01-kubernetes-fundamentals/README.md) | 5 | 20 | 1 |
| [02 · Cluster architecture](02-kubernetes-architecture/README.md) | 5 | 19 | 3 |
| [03 · API server and API internals](03-api-server-and-api-internals/README.md) | 8 | 30 | 1 |
| [04 · etcd and distributed state](04-etcd-architecture/README.md) | 5 | 18 | 1 |
| [05 · Scheduling and placement](05-kubernetes-scheduling/README.md) | 6 | 23 | 1 |
| [06 · Workloads and availability](06-kubernetes-workloads/README.md) | 10 | 36 | 1 |
| [07 · Networking and traffic](07-kubernetes-networking/README.md) | 10 | 38 | 2 |
| [08 · Storage and data lifetime](08-kubernetes-storage/README.md) | 6 | 24 | 0 |
| [09 · Configuration, Helm and Kustomize](09-configuration-management/README.md) | 4 | 16 | 1 |
| [10 · Security and access control](10-kubernetes-security/README.md) | 7 | 26 | 1 |
| [11 · Resources and autoscaling](11-resource-management/README.md) | 5 | 18 | 1 |
| [12 · Cluster administration and resilience](12-cluster-administration/README.md) | 6 | 23 | 1 |
| [13 · Extending Kubernetes](13-kubernetes-extensibility/README.md) | 4 | 14 | 1 |
| [14 · Linux and the container runtime](14-linux-and-container-internals/README.md) | 5 | 17 | 1 |
| [15 · Observability and evidence](15-kubernetes-observability/README.md) | 5 | 18 | 1 |
| [16 · Troubleshooting theory](16-troubleshooting-theory/README.md) | 25 | 75 | 1 |
| [17 · Internal lifecycles](17-kubernetes-internal-lifecycles/README.md) | 18 | 55 | 10 |
| **Total** | **134** | **470** | **28** |

## Counting and boundaries

One major topic equals one numbered chapter file. A subtopic is a named explanation within that file, excluding diagrams, navigation, takeaways and references. The 25 incidents and 18 timelines are part of the chapter total. Repeated summaries and glossary entries do not inflate topic counts. References count unique URLs in the source index.

The checks assess the documentation. A locally rendered diagram can differ visually across GitHub themes and Mermaid versions. External documentation can move after the review date. No live-cluster results or exam performance claims are made. The subject coverage map is independent of authorized exam materials and of any particular test assignment.
