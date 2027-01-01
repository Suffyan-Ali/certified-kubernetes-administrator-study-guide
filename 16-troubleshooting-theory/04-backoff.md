# 16.04 · ImagePullBackOff and delayed recovery

[16 · Troubleshooting theory](../16-troubleshooting-theory/README.md) · [Objective links · T2](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A registry incident has ended. Pods still show ImagePullBackOff. The current waiting reason describes retry timing. It need not mean the latest request failed after the repair.

## Why retries slow down

Continuously asking an unavailable registry for the same image can overload the registry and the worker. The kubelet delays retries after failures. The wait grows to a cap. Each affected node and workload can therefore recover at a different time.

## Distinguishing delay from a new fault

An old event describing a timeout followed by a waiting interval fits backoff. A newly dated response reporting denied access after connectivity returns identifies a second problem. Repeated Pod replacement can obscure the timeline and create a sudden load spike.

## The boundary with crash loops

A successful pull followed by a short-lived application is a later failure. Container restart count, image identity and last termination information distinguish process retries from download retries. The same release can have both problems on different nodes.

## Remember

Use the timestamp and reason of the most recent actual attempt to interpret a backoff state.

## Related explanations

- [14.03 · Images, layers and OverlayFS](../14-linux-and-container-internals/03-images.md)
- [16.03 · ErrImagePull and the first failed request](../16-troubleshooting-theory/03-pull.md)

## Primary references

- [Images · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/containers/images/)
- [Pod Lifecycle · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)

---

**Previous** · [16.03 · ErrImagePull and the first failed request](../16-troubleshooting-theory/03-pull.md)

**Next** · [16.05 · ContainerCreating without a process](../16-troubleshooting-theory/05-creating.md)
