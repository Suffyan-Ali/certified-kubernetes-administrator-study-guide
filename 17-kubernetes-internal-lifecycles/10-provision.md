# 17.10 · A dynamic volume is provisioned

[17 · Internal lifecycles](../17-kubernetes-internal-lifecycles/README.md) · [Objective links · S1](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A catalog Pod requests a claim with a delayed-binding StorageClass. The cluster needs a volume in a location where an eligible node can use it. Provisioning and scheduling exchange information through API objects.

## 1. Claim and consumer

The API records a PVC with requested capacity and modes. The class identifies the provisioner and delayed binding policy. With no matching static asset, the scheduler's volume logic considers the consumer's placement restrictions, available topology and applicable storage information.

## 2. Coordinate location

A candidate node can be communicated through a selected-node annotation on the unbound claim. The external provisioner watches relevant claims. It uses the class and topology information in a CSI CreateVolume call. A successful driver operation returns a backend identity and accessible location information.

## 3. Bind and proceed

The provisioner creates a PV referring to the returned asset. Binding logic associates claim and volume. The scheduler can complete a dependent Pod binding once required volume binding succeeds. Failed provisioning can require a new placement attempt. With Immediate binding, provisioning can instead precede the first consumer.

## Mechanism diagram

```mermaid
sequenceDiagram
 participant S as Scheduler
 participant A as Kubernetes API
 participant P as CSI provisioner
 participant D as Storage driver
 participant B as PV controller
 A-->>S: Consumer and delayed claim
 S->>A: Indicate selected node
 A-->>P: Claim ready to provision
 P->>D: CreateVolume with topology
 D-->>P: Volume identity
 P->>A: Publish PV with claim reference
 A-->>B: Volume and claim observations
 B->>A: Complete binding records
 A-->>S: Bound claim observed
 S->>A: Complete Pod assignment
```

## Remember

The selected node helps choose the asset location. It does not indicate a mounted volume.

## Related explanations

- [05.04 · Selectors, affinity and topology spread](../05-kubernetes-scheduling/04-affinity.md)
- [08.03 · Storage classes, topology and provisioning](../08-kubernetes-storage/03-provisioning.md)
- [16.18 · A claim remains unbound](../16-troubleshooting-theory/18-binding.md)

## Primary references

- [Storage Classes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/storage-classes/)
- [CSI specification](https://github.com/container-storage-interface/spec/blob/master/spec.md)

---

**Previous** · [17.09 · A DNS query reaches CoreDNS](../17-kubernetes-internal-lifecycles/09-dns.md)

**Next** · [17.11 · A volume reaches the container](../17-kubernetes-internal-lifecycles/11-mount.md)
