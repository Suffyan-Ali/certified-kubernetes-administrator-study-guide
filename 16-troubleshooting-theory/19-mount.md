# 16.19 · A bound volume cannot mount

[16 · Troubleshooting theory](../16-troubleshooting-theory/README.md) · [Objective links · T2](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A Pod was assigned and its claim is Bound, yet application startup stops. Binding reserved storage. The path from that storage to the process remains unfinished.

## Attachment before mounting

For an attachable disk, a previous node may still hold exclusive access. A VolumeAttachment error or provider response can explain a multi-attach conflict. For a driver without a separate attachment phase, the absence of that object is normal. A node outside the PV's accessible topology cannot use the disk simply because a record exists.

## Staging, publication and application access

A missing CSI node plugin, invalid mount options, file system problem or unavailable network export can block publication. If mounting succeeded and the application later reports permission denied, the likely boundary has moved to ownership, access controls, security labels or read-only settings.

## Avoiding data corruption

An unreachable old node might still write. A forced detach without fencing can introduce concurrent writers. A storage-safe diagnosis distinguishes provider attachment, node visibility, mounted path and application access before proposing any recovery action.

## Remember

Bound, attached, mounted and writable are four separate storage assertions.

## Related explanations

- [08.04 · CSI architecture, attachment and publication](../08-kubernetes-storage/04-csi.md)
- [17.11 · A volume reaches the container](../17-kubernetes-internal-lifecycles/11-mount.md)

## Primary references

- [CSI specification](https://github.com/container-storage-interface/spec/blob/master/spec.md)
- [Persistent Volumes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/persistent-volumes/)

---

**Previous** · [16.18 · A claim remains unbound](../16-troubleshooting-theory/18-binding.md)

**Next** · [16.20 · Certificate expiry across different paths](../16-troubleshooting-theory/20-tls.md)
