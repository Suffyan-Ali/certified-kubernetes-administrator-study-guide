# 17.17 · Identity becomes an authorization decision

[17 · Internal lifecycles](../17-kubernetes-internal-lifecycles/README.md) · [Objective links · A1](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A controller in namespace support requests the logs of a Pod in shop. Its own location and the namespace of the requested object play different roles. This is a read of a subresource.

## 1. Verify the connection and caller

The client validates the API server's certificate. It presents a projected bearer token inside TLS. The configured authenticator checks signature, audience, time and relevant bound identity. A successful result yields the ServiceAccount username and group memberships used by later policy decisions.

## 2. Evaluate the exact action

Request information identifies the core API group, namespace shop, resource pods, subresource log and the get verb. A matching shop RoleBinding can refer to the ServiceAccount from support. An applicable role must actually allow that subresource. A permission to list Pods alone is insufficient. The configured authorizer chain determines the result.

## 3. Continue or stop

An authorization denial stops the operation. An allowed read can proceed to the serving path, commonly an API server connection to the kubelet. That connection has its own authentication and transport requirements. The original caller can be authorized even when the log stream later fails because a node is unreachable.

## Mechanism diagram

```mermaid
sequenceDiagram
 participant C as Controller client
 participant A as API server
 participant Z as Authorizers
 participant K as Kubelet
 C->>A: HTTPS request for Pod logs
 A->>A: Authenticate ServiceAccount
 A->>Z: Evaluate get on pods/log in shop
 alt Allowed
 Z-->>A: Authorized
 A->>K: Separate authenticated log request
 K-->>A: Container output
 A-->>C: Log stream
 else No grant
 Z-->>A: Access denied
 A-->>C: Forbidden
 end
```

## Remember

The subject's namespace identifies the caller. The target namespace determines where a namespaced grant must apply.

## Related explanations

- [02.05 · Data paths, proxies and availability](../02-kubernetes-architecture/05-paths.md)
- [12.04 · Highly available endpoints and etcd topologies](../12-cluster-administration/04-ha.md)
- [16.11 · A kubelet stops reporting](../16-troubleshooting-theory/11-kubelet.md)

## Primary references

- [Authenticating · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/authentication/)
- [Authorization · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/authorization/)
- [Using RBAC Authorization · Kubernetes](https://v1-37.docs.kubernetes.io/docs/reference/access-authn-authz/rbac/)

---

**Previous** · [17.16 · A horizontal autoscaler closes the loop](../17-kubernetes-internal-lifecycles/16-scale.md)

**Next** · [17.18 · An admission decision becomes a stored object](../17-kubernetes-internal-lifecycles/18-admit.md)
