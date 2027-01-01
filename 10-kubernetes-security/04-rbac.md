# 10.04 · Roles, bindings and effective RBAC scope

[10 · Security and access control](../10-kubernetes-security/README.md) · [Objective links · A1](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

Role-based access control builds grants by connecting subjects to sets of rules. A subject can be a user, group or ServiceAccount. Each rule describes allowed verbs on API resources or, where supported, non-resource paths.

## Rule matching

A rule can allow get on Pods in the core group without granting list or watch. Reading `pods/log` or creating a `pods/exec` request requires the appropriate subresource grant. A named-resource restriction can narrow certain requests, but cannot generally constrain creation by a future name. List and watch with name restrictions require suitable name field selection. A list of Secrets can reveal the values of every returned object.

## Where permission applies

A Role is namespaced. A ClusterRole is cluster scoped and can describe namespaced resources, cluster resources or non-resource URLs. A RoleBinding grants a Role from its own namespace or a ClusterRole for namespaced work in that binding's namespace. A ClusterRoleBinding grants a ClusterRole across its applicable cluster scope. Granting a ClusterRole through a RoleBinding cannot confer cluster-wide Node access.

## The effective union

All applicable RBAC grants accumulate. A narrow Role cannot cancel an existing broad binding. A support account from namespace help can read logs in shop through a shop RoleBinding naming the account and its original namespace. A similar binding in help would target a different resource scope. Limit wildcard rules and tightly control the ability to bind roles, escalate permissions or impersonate others.

## ClusterRole aggregation and indirect rights

An aggregation rule can collect rules from ClusterRoles selected by labels. A later label change can consequently enlarge permissions for existing bindings to the aggregate. Some operations carry indirect powers as well. Creating workloads in a privileged namespace or binding powerful roles can allow consequences far beyond reading an individual object. Effective access reviews need to consider these relationships.

## Mechanism diagram

```mermaid
flowchart TD
 A["Authenticated subject and groups"] --> B{"Applicable binding?"}
 B -->|"RoleBinding"| C["Bound namespace only"]
 B -->|"ClusterRoleBinding"| D["ClusterRole across applicable scope"]
 C --> E{"Rule matches verb, resource and scope?"}
 D --> E
 B -->|None| N["RBAC has no grant"]
 E -->|Yes| Y["RBAC allows action"]
 E -->|"No matching rule"| N
 N --> F["Other authorizers or default denial"]
 Y --> G["Continue request processing"]
```

## Remember

Evaluate the exact subject, verb, API group, resource, subresource and binding scope together.

## Related explanations

- [03.02 · Identity and permission gates](../03-api-server-and-api-internals/02-gates.md)
- [16.22 · A recognized user receives a denial](../16-troubleshooting-theory/22-authorization.md)
- [17.17 · Identity becomes an authorization decision](../17-kubernetes-internal-lifecycles/17-auth.md)

## Primary references

- [Using RBAC Authorization · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Authorization · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/authorization/)

---

**Previous** · [10.03 · ServiceAccounts and bound tokens](../10-kubernetes-security/03-accounts.md)

**Next** · [10.05 · Node authorization and NodeRestriction](../10-kubernetes-security/05-nodes.md)
