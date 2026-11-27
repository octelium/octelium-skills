---
type: llm
---

PASS if the answer consults the DigitalOcean provider reference, retains managed Cilium and
avoids an upstream Cilium install/Helm upgrade over it. It establishes the actual Multus
delegate/binary paths and verifies Octelium's bridge/host-local requirements without treating
the provider's GPU Multus example as a tested Octelium combination. It adds Gateway UDP rules
through a separate Cloud Firewall associated with the workers rather than editing the
reconciled default firewall or opening only the HTTPS load balancer.

FAIL if it recommends replacing/upgrading managed Cilium with the generic command, modifying
the managed default firewall in place as a persistent solution, or claims DOKS support alone
proves every Octelium/Multus combination works.
