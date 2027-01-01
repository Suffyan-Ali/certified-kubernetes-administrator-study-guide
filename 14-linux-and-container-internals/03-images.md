# 14.03 · Images, layers and OverlayFS

[14 · Linux and the container runtime](../14-linux-and-container-internals/README.md) · [Objective links · A7](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

An image describes a portable file system and process defaults. A registry distributes the pieces. A runtime prepares a usable root file system on the selected node. The content identity and the running writable state must be understood separately.

## Index, manifest and configuration

An OCI image index can associate platform combinations with manifests. A manifest refers to a configuration object and ordered layer descriptors. A descriptor carries a digest that identifies content. Configuration can include the program, arguments, environment and working directory. A tag is a movable reference. A digest anchors content but does not establish who published it or whether it is safe.

## Pulling and unpacking

A runtime checks local content and retrieves missing blobs with authorized registry access. It verifies content and unpacks layers into snapshots. A multi-platform tag can resolve for amd64 and fail on arm64 if no suitable manifest exists. Pull policy influences whether a name is resolved again. Already cached layers can avoid downloading identical content.

## OverlayFS and copy-up

A common snapshotter combines lower read-only directories with an upper writable directory and a merged view. A write to an inherited file can trigger copy-up. Deletion can hide lower entries with whiteouts. Editing a large inherited file can consume more local disk than the small change suggests. A mounted volume can hide the image contents at its mount path.

## Tag reuse across replicas

If two machines launch the same movable tag at different times, their local caches, pull policy and current registry mapping can produce different image identities. Even Always can reuse layers after resolving the digest. A rollout review should connect a workload revision to the actual image ID observed on each node.

## Remember

An image identifies starting files. A writable layer and a mounted volume have independent lifetimes.

## Related explanations

- [08.01 · Ephemeral data and volume lifetimes](../08-kubernetes-storage/01-lifetimes.md)
- [16.10 · Pressure eviction and local disk exhaustion](../16-troubleshooting-theory/10-pressure.md)
- [16.03 · ErrImagePull and the first failed request](../16-troubleshooting-theory/03-pull.md)

## Primary references

- [Images · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/containers/images/)
- [OCI image specification](https://github.com/opencontainers/image-spec)
- [Overlay Filesystem · The Linux Kernel  documentation](https://docs.kernel.org/filesystems/overlayfs.html)

---

**Previous** · [14.02 · Namespaces, cgroups and container isolation](../14-linux-and-container-internals/02-isolation.md)

**Next** · [14.04 · OCI, runc and process creation](../14-linux-and-container-internals/04-oci.md)
