# 08.03 · Storage classes, topology and provisioning

[08 · Storage and data lifetime](../08-kubernetes-storage/README.md) · [Objective links · S1](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A StorageClass tells Kubernetes which provisioner should satisfy a category of requests and what parameters and lifecycle policies to use. Dynamic provisioning creates an asset in response to a claim. Static provisioning starts with an existing asset.

## Provisioner and policy

A default class can serve claims that omit a class. The provisioner name selects an implementation. Parameters may describe a backend tier or performance profile. The reclaim policy becomes a property of the created PV. Optional allowed topologies limit where storage may exist. A class is a policy for creation. Changing the class does not automatically rebuild existing assets.

## Immediate versus delayed binding

With Immediate binding, a claim may trigger provisioning before the scheduler knows where its consumer can run. A disk created in zone A may strand a Pod restricted to zone B. WaitForFirstConsumer defers the decision so Pod constraints, available nodes and storage topology can be considered together. A selected node is a coordination hint during provisioning.

## A failure that looks like inactivity

An unconsumed delayed claim can remain Pending by design. Once a consumer appears, a missing CSI provisioner, exhausted quota or impossible topology can prevent progress. Directly specifying a node can bypass the scheduler logic needed by delayed binding. A matching class name alone cannot guarantee a usable disk.

## Matching before creation

Dynamic provisioning is not simply “make a disk for every claim.” A suitable existing PV can satisfy a claim. A selector can further narrow static matching and currently prevents ordinary dynamic provisioning for that claim. A Pod with multiple claims needs a joint location where all required volumes can be used. Two individually satisfiable requests can have incompatible zone requirements.

## Remember

Delayed binding lets the scheduler and provisioner agree on a feasible location before committing storage.

## Related explanations

- [05.04 · Selectors, affinity and topology spread](../05-kubernetes-scheduling/04-affinity.md)
- [16.18 · A claim remains unbound](../16-troubleshooting-theory/18-binding.md)
- [17.10 · A dynamic volume is provisioned](../17-kubernetes-internal-lifecycles/10-provision.md)

## Primary references

- [Storage Classes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/storage-classes/)
- [Persistent Volumes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Introduction - Kubernetes CSI Developer Documentation](https://kubernetes-csi.github.io/docs/)

---

**Previous** · [08.02 · Claims, persistent volumes and binding](../08-kubernetes-storage/02-binding.md)

**Next** · [08.04 · CSI architecture, attachment and publication](../08-kubernetes-storage/04-csi.md)
