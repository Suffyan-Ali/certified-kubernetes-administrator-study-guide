# 17.13 · A Pod is deleted gracefully

[17 · Internal lifecycles](../17-kubernetes-internal-lifecycles/README.md) · [Objective links · W4](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

A normal deletion request reaches a running Pod with a grace period. The control plane and node react to the same intent concurrently. There is no universal instant at which every client stops sending traffic.

## 1. Record deletion intent

The API records deletion information and the grace interval. A workload controller may already start replacing capacity. EndpointSlice updates can mark the old endpoint terminating and generally unready for regular traffic. Earlier forwarding rules and established connections may still deliver requests.

## 2. Stop local work

Kubelet starts the grace countdown and normally runs an applicable preStop hook before asking the runtime to send the stop signal. A running application can stop accepting work and finish requests. A small exceptional extension may apply to a still-running hook. Native sidecars can remain until the application containers finish, then terminate in reverse order.

## 3. Complete cleanup

At the deadline remaining processes can be killed. Sandbox networking and volume use are cleaned up as appropriate. Terminal status, completion of finalizer duties and final removal of the record can have independent timing. An unreachable node or forced deletion weakens the guarantee that API disappearance corresponds to process exit.

## Mechanism diagram

```mermaid
flowchart TD
 A["Deletion timestamp"] --> B["Endpoint reconciliation"]
 A --> C["Kubelet observes deletion"]
 A --> D["Finalizer obligations"]
 B --> E["Traffic state propagates"]
 C --> F["Grace period and preStop"]
 F --> G{"Processes exit in time?"}
 G -->|Yes| H["Local resource cleanup"]
 G -->|No| I["Force remaining tasks to stop"]
 I --> H
 D --> J["Finalizer keys cleared"]
 H --> K["Normal deletion completion"]
 J --> K
```

## Remember

Design shutdown for overlapping traffic withdrawal and process termination.

## Related explanations

- [06.09 · Garbage collection, finalizers and termination](../06-kubernetes-workloads/09-deletion.md)
- [16.08 · A Pod stays Terminating](../16-troubleshooting-theory/08-terminating.md)

## Primary references

- [Pod Lifecycle · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [EndpointSlices · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/endpoint-slices/)

---

**Previous** · [17.12 · A rolling update replaces old capacity](../17-kubernetes-internal-lifecycles/12-rollout.md)

**Next** · [17.14 · A machine registers as a node](../17-kubernetes-internal-lifecycles/14-register.md)
