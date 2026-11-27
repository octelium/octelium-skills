---
type: llm
---

PASS if the answer reads the OVHcloud reference, distinguishes Free's Canal from Standard's
managed Cilium, and uses the provider's CiliumNodeConfig support boundary rather than an
upstream Helm patch. It rejects the shared SNAT IP as an inbound Gateway endpoint and plans
per-node Floating IPs with the required private-network router and UDP rules, or another
verified inbound design. It explains that disablePublicNetworking prevents public node and
LoadBalancer exposure and therefore conflicts with the direct public installation plan. It
keeps Multus compatibility as a requirement to establish rather than claiming a tested recipe.

FAIL if it assumes Standard uses Canal, advertises the shared SNAT gateway as each Gateway,
recommends unsupported managed-Cilium Helm changes, or enables disablePublicNetworking while
promising public Gateways and HTTPS load balancing.
