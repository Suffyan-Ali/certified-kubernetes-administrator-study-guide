# 06.06 · Release strategies and rollback boundaries

[06 · Workloads and availability](../06-kubernetes-workloads/README.md) · [Objective links · W1](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A release strategy determines which versions can run together and which receive traffic. A rollback normally selects a previous application template. Its safety depends on the state the newer release has already changed.

## RollingUpdate and Recreate

A rolling update permits old and new versions to overlap. API and database contracts need a period of compatibility. Recreate removes the old population during a template change before bringing up the new one. This can introduce downtime. It is not a distributed lock against every possible duplicate process.

## Blue-green and canary

Blue-green keeps two environments and changes which backend receives production traffic. It needs spare capacity and a plan for old connections. A canary sends a controlled share to a new release. Two Deployments behind one ordinary Service may approximate a ratio of endpoints. Connection reuse and traffic policies make that an unreliable request percentage. A capable route controller can express weights.

## What reverting restores

A Deployment can reuse a retained prior ReplicaSet template. History limits affect availability of older revisions. The old program may still see a new Secret, changed external configuration or an incompatible database schema. A previously valid image tag can also point to different bytes. A digest fixes image content, while compatible schema evolution protects the data path.

## Remember

Compare version overlap, request distribution and reversibility of data changes separately.

## Related explanations

- [07.10 · Gateway API listeners, routes and cross-namespace trust](../07-kubernetes-networking/10-gateway.md)
- [17.12 · A rolling update replaces old capacity](../17-kubernetes-internal-lifecycles/12-rollout.md)

## Primary references

- [Deployments · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Service · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/service/)

---

**Previous** · [06.05 · Deployments and rollout arithmetic](../06-kubernetes-workloads/05-deployments.md)

**Next** · [06.07 · StatefulSets and DaemonSets](../06-kubernetes-workloads/07-identity.md)
