# 16.03 · ErrImagePull and the first failed request

[16 · Troubleshooting theory](../16-troubleshooting-theory/README.md) · [Objective links · T2](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A release fails before its first application line. The waiting reason is ErrImagePull. The node asked its runtime for image content and that attempt failed. A new application binary has not yet executed.

## The failing boundary

A registry name-resolution problem or timeout points to the node's resolver and outbound path. A certificate error concerns registry trust. An authorization error can involve credential scope or a missing image pull Secret in the Pod namespace. An unavailable manifest can mean a missing tag, digest or CPU architecture.

## A misleading comparison

One older replica still works because it already has a suitable image. Another worker must contact the registry. Their different results can reflect a cache, architecture or node trust difference even with identical Pod specifications. In-Pod DNS behavior is weak evidence because the node runtime performs the pull.

## Recovery evidence

The relevant progress is successful resolution of the intended content and a resulting created container. Changing the workload to an unrelated unverified image or disabling registry trust introduces a supply-chain risk. Matching the exact image identity and node platform narrows the cause safely.

## Remember

ErrImagePull describes the failed retrieval attempt. The runtime's underlying reason carries the diagnosis.

## Related explanations

- [09.02 · Secrets, projection and encryption at rest](../09-configuration-management/02-secrets.md)
- [10.03 · ServiceAccounts and bound tokens](../10-kubernetes-security/03-accounts.md)
- [14.03 · Images, layers and OverlayFS](../14-linux-and-container-internals/03-images.md)

## Primary references

- [Images · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/containers/images/)
- [Pod Lifecycle · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)

---

**Previous** · [16.02 · No feasible node for a large Pod](../16-troubleshooting-theory/02-scheduling.md)

**Next** · [16.04 · ImagePullBackOff and delayed recovery](../16-troubleshooting-theory/04-backoff.md)
