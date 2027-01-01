# 02.03 · Controller managers and cloud integration

[02 · Cluster architecture](../02-kubernetes-architecture/README.md) · [Objective links · W4](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

The kube-controller-manager hosts multiple independent control loops. Each loop owns a specific transition. The cloud-controller-manager hosts provider-specific control logic where a cluster integrates with a cloud.

## Dividing a large change

A Deployment controller adjusts ReplicaSets. A ReplicaSet controller creates or deletes Pods. Other controllers track nodes, jobs or endpoints. A change from three copies to five travels through several records. Each loop observes the output of another through the API. A paused downstream loop can leave a perfectly valid parent unchanged.

## Leader election and retries

Replicas of a controller manager commonly coordinate through a Lease object. An active instance renews it. Another may take over after renewal stops. Leader election limits concurrent work but cannot guarantee an external request happened only once. Reconcilers still need safe retries and stable external identities.

## Cloud resources

A provider controller can initialize node information, maintain routes or reconcile a LoadBalancer Service with external infrastructure. It uses both the Kubernetes API and a provider API. A provider quota may prevent a public address from appearing even when internal endpoints are healthy. Removing the Service can require corresponding external cleanup.

## Compensation and partial failure

A provider can allocate an address just before the controller loses its connection. A retry based only on an empty status might allocate another address. A safe controller remembers a durable association between resource UID and provider object, checks for earlier success and then reports the existing result. Deletion needs an equivalent association so unrelated resources remain untouched.

## Remember

Find the controller responsible for the missing child record or external resource.

## Related explanations

- [06.05 · Deployments and rollout arithmetic](../06-kubernetes-workloads/05-deployments.md)
- [07.05 · ClusterIP, NodePort and LoadBalancer](../07-kubernetes-networking/05-exposure.md)
- [13.02 · Controller design and the Operator pattern](../13-kubernetes-extensibility/02-operators.md)

## Primary references

- [Controllers · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/controller/)
- [Cloud Controller Manager · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/cloud-controller/)
- [Leases · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/architecture/leases/)

---

**Previous** · [02.02 · The API server and its durable store](../02-kubernetes-architecture/02-state.md)

**Next** · [02.04 · The scheduler and the kubelet](../02-kubernetes-architecture/04-placement.md)
