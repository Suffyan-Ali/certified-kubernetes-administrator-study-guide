# 12.05 · Certificate lifecycle and cluster recovery

[12 · Cluster administration and resilience](../12-cluster-administration/README.md) · [Objective links · A4](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A cluster contains multiple credentials and several kinds of durable data. Maintaining access over time requires knowing which signer, which service and which consumer are involved. Disaster recovery must restore a coherent combination of these assets.

## Renewal versus trust replacement

End-entity certificates expire. Renewing one under the same trusted CA can preserve existing trust. Rotating the CA changes what clients and servers must trust, usually requiring an overlap period. Under standard kubeadm management, upgrades can renew managed certificates. Kubelet client rotation and external CA arrangements have separate responsibilities. A process may require a reload or restart to use a new file.

## What a backup covers

An etcd snapshot captures stored API state. Other critical material can include PKI, encryption provider configuration, external key service access, static component configuration, workload data and external service configuration. Protect recovery material in separate failure domains. An accessible snapshot without its decryption path may be unusable.

## A recovery timeline

A recovery point objective describes tolerable lost history. A recovery time objective describes tolerable interruption. Restoring an older store can bring back stale credentials, claims and cloud references. A coherent recovery isolates old writers, establishes one valid store history, restores trusted API access and checks dependent storage and controller effects before traffic returns.

## What certificate expiry affects

A failed API serving certificate can prevent otherwise valid clients from reaching the cluster. A failed scheduler client certificate can stop new placement while ordinary API reads continue. A failed etcd peer certificate can interrupt replication. Matching the first failing connection to the identity it actually uses is more precise than describing every case as expired cluster certificates.

## Remember

Protect the trust chain and real application data along with the record of intended state.

## Related explanations

- [04.05 · Trust, disaster recovery and lost quorum](../04-etcd-architecture/05-recovery.md)
- [16.24 · etcd loses progress](../16-troubleshooting-theory/24-etcd.md)
- [08.06 · Expansion, snapshots and stateful recovery](../08-kubernetes-storage/06-recovery.md)

## Primary references

- [Certificate Management with kubeadm · Kubernetes](https://v1-37.docs.kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/)
- [PKI certificates and requirements · Kubernetes](https://v1-37.docs.kubernetes.io/docs/setup/best-practices/certificates/)
- [Disaster recovery · etcd](https://etcd.io/docs/v3.6/op-guide/recovery/)

---

**Previous** · [12.04 · Highly available endpoints and etcd topologies](../12-cluster-administration/04-ha.md)

**Next** · [12.06 · Upgrades, compatibility and version skew](../12-cluster-administration/06-upgrades.md)
