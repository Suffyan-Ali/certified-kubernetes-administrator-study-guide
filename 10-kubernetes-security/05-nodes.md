# 10.05 · Node authorization and NodeRestriction

[10 · Security and access control](../10-kubernetes-security/README.md) · [Objective links · A1](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A kubelet needs enough access to serve its assigned Pods and report node state. Giving every node unrestricted access would allow a single compromised host to expose unrelated workloads. Node authorization and NodeRestriction address different parts of this problem.

## Recognizing the node

A normal node identity belongs to the system:nodes group and follows the system:node name convention with its registered node name. The Node authorizer uses relationships between objects to decide which supporting records the kubelet needs. Examples include selected Pods, their referenced configuration and storage relationships.

## Restricting writes

NodeRestriction is an admission plugin that constrains changes by recognized kubelet identities, including edits to other nodes and unauthorized Pod changes. Protected label namespaces can keep a node from granting itself a trusted placement label. A general-purpose label that the node can change is a poor foundation for a sensitive workload boundary.

## Consequences for design

A node legitimately serving a workload has access to sensitive local material. Narrow node permissions reduce the reach of a failure elsewhere. A separate broad RBAC grant can still enlarge what an identity may do through the authorization chain. Hardware placement, admission, runtime isolation and access review must reinforce one another.

## Remember

The Node authorizer controls allowed requests. NodeRestriction constrains the content of permitted changes.

## Related explanations

- [12.02 · kubeadm and the bootstrap dependency chain](../12-cluster-administration/02-bootstrap.md)
- [17.14 · A machine registers as a node](../17-kubernetes-internal-lifecycles/14-register.md)

## Primary references

- [Using Node Authorization · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/node/)
- [Admission Control in Kubernetes · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)

---

**Previous** · [10.04 · Roles, bindings and effective RBAC scope](../10-kubernetes-security/04-rbac.md)

**Next** · [10.06 · Security contexts, capabilities and privilege](../10-kubernetes-security/06-isolation.md)
