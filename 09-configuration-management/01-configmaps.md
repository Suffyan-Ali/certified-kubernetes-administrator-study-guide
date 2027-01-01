# 09.01 · ConfigMaps and configuration delivery

[09 · Configuration, Helm and Kustomize](../09-configuration-management/README.md) · [Objective links · W2](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A ConfigMap separates non-confidential settings from a container image. It can hold UTF-8 strings under `data` or binary values under `binaryData`. An application can therefore run the same image with different settings in different namespaces.

## How a process receives values

A Pod can select one key for an environment variable, import multiple keys through envFrom or mount selected keys as files. The kubelet resolves references for the local Pod. A required missing source or key can prevent startup. Optional references can leave the application using a fallback value. A reference normally resolves within the Pod's namespace.

## Why edits appear at different times

Environment values belong to a process created with them. Existing processes keep their previous environment. A normal projected volume can receive updates after kubelet synchronization and cache delay. A subPath mount does not receive those automatic replacements. Even a refreshed file can be ignored by a process holding the old file descriptor or caching parsed settings.

## A safe configuration revision

An immutable ConfigMap prevents data edits on that object. A release can instead reference a new named version, changing the Pod template and triggering a rollout. Keeping the prior object lets a previous template resolve its old settings. A service that reloads dynamically still needs to reject malformed updates safely.

## Collisions and deliberate overrides

An environment import can expose many keys at once. If several imported sources provide the same name, later sources can override earlier sources. Explicit env entries take precedence over imported values. Selecting individual keys makes the dependency easier to review and reduces the risk that an unrelated future setting silently changes application behavior.

## Mechanism diagram

```mermaid
flowchart TD
 A["Configuration changes"] --> B{"Delivery method"}
 B -->|Environment| C["Value fixed at container start"]
 B -->|"Projected file"| D["Kubelet refresh"]
 B -->|subPath| E["Existing mount retains old view"]
 C --> F["New container required"]
 E --> F
 D --> G{"Application rereads path?"}
 G -->|Yes| H["New setting adopted"]
 G -->|No| I["Old value remains cached"]
```

## Remember

Distinguish a stored change, a delivered value and a process that has actually adopted it.

## Related explanations

- [09.02 · Secrets, projection and encryption at rest](../09-configuration-management/02-secrets.md)
- [16.05 · ContainerCreating without a process](../16-troubleshooting-theory/05-creating.md)
- [17.12 · A rolling update replaces old capacity](../17-kubernetes-internal-lifecycles/12-rollout.md)

## Primary references

- [ConfigMaps · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/configuration/configmap/)
- [Volumes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/storage/volumes/)
- [Pod API field reference](https://v1-37.docs.kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/)

---

**Previous** · [08.06 · Expansion, snapshots and stateful recovery](../08-kubernetes-storage/06-recovery.md)

**Next** · [09.02 · Secrets, projection and encryption at rest](../09-configuration-management/02-secrets.md)
