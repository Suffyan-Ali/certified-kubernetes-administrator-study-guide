# 07.02 · Pod connectivity, CNI and IP allocation

[07 · Networking and traffic](../07-kubernetes-networking/README.md) · [Objective links · N1 A7](../COVERAGE-MATRIX.md) · [Glossary](../GLOSSARY.md)

The Kubernetes network model gives each Pod an address and expects direct Pod communication across nodes without application-level address translation in the normal Pod network. Policy can intentionally restrict that reachability.

## The CNI contract

The Container Network Interface specifies how a runtime invokes network plugins. In a typical Linux CRI setup the runtime prepares a sandbox and network namespace. It supplies the network configuration, container identifier, namespace reference and interface name. The plugin's ADD operation creates connectivity and returns a structured result. IP address management can be delegated to a separate plugin.

## Across two nodes

A source process sends to the remote Pod IP. The packet enters the source node's forwarding path, traverses the infrastructure using a route or tunnel, and reaches the destination node. That node delivers it into the right namespace. Policy can be enforced at multiple points. The API server distributes state and normally sees none of these application packets.

## Teardown and failure

A DEL operation releases allocated resources when the sandbox is removed. Cleanup must handle partial creation. Some integrations also support checks and garbage collection. An exhausted address pool can block new sandboxes while healthy existing Pods keep communicating. A broken remote route instead affects traffic after an address exists.

## Mechanism diagram

```mermaid
flowchart TD
 subgraph X["Node A"]
 A["Pod A network namespace"] --> H["Host forwarding"]
 H --> P{"Route to remote prefix"}
 end
 P -->|"Native routing"| U["Underlay"]
 P -->|"Encapsulate"| T["Tunnel endpoint"]
 T --> U
 subgraph Y["Node B"]
 U -->|"Direct"| F["Destination forwarding"]
 U -->|"Tunnel packet"| D["Decapsulation"]
 D --> F
 F --> G["Policy and Pod B interface"]
 end
```

## Remember

CNI connects a sandbox. Service backend selection and DNS resolution are additional mechanisms.

## Related explanations

- [07.03 · Overlays, underlays, Calico and Cilium](../07-kubernetes-networking/03-routing.md)
- [16.12 · The runtime cannot create a sandbox](../16-troubleshooting-theory/12-runtime.md)
- [17.07 · Network setup for a new sandbox](../17-kubernetes-internal-lifecycles/07-network.md)

## Primary references

- [CNI specification](https://github.com/containernetworking/cni/blob/main/SPEC.md)
- [Network Plugins · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/)
- [Services, Load Balancing, and Networking · Kubernetes](https://v1-37.docs.kubernetes.io/docs/concepts/services-networking/)

---

**Previous** · [07.01 · Network namespaces, veth and routes](../07-kubernetes-networking/01-linux.md)

**Next** · [07.03 · Overlays, underlays, Calico and Cilium](../07-kubernetes-networking/03-routing.md)
