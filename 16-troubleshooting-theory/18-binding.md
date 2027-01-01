# 16.18 · A claim remains unbound

[16 · Troubleshooting theory](../16-troubleshooting-theory/README.md) · [Objective links · T2](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A PVC remains Pending and its consumer has no node. The two symptoms can represent intentional coordination or a cycle of unsatisfied requirements.

## Immediate and delayed decisions

An Immediate claim normally seeks an asset without waiting for a Pod. WaitForFirstConsumer can wait for a scheduler decision. With no consumer, an empty claim may be expected. With a consumer, incompatible node affinity or a scheduling bypass can prevent the topology hint needed by the provisioner.

## Matching and supply

A static PV may have enough capacity but a different class, volume mode, selector or access pattern. A dynamic class can reference an unavailable provisioner. Storage provider quota or an unsupported zone can block the external create operation after a candidate node is selected.

## Why the distinction matters

Changing the storage request to an arbitrary available class can violate durability or locality requirements. The diagnostic boundary is whether there is no eligible consumer location, no matching existing asset, or no successful provisioning response. Each has a different responsible component.

## Remember

Interpret Pending relative to the class binding mode and the consumer's feasible topology.

## Related explanations

- [05.04 · Selectors, affinity and topology spread](../05-kubernetes-scheduling/04-affinity.md)
- [08.03 · Storage classes, topology and provisioning](../08-kubernetes-storage/03-provisioning.md)
- [17.10 · A dynamic volume is provisioned](../17-kubernetes-internal-lifecycles/10-provision.md)

## Primary references

- [Persistent Volumes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Storage Classes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/storage-classes/)

---

**Previous** · [16.17 · A Gateway route is accepted but fails](../16-troubleshooting-theory/17-gateway.md)

**Next** · [16.19 · A bound volume cannot mount](../16-troubleshooting-theory/19-mount.md)
