---
description: Distinguishes OVHcloud plans, managed Cilium and node Floating IP exposure.
tags: [routing, octelium-kubernetes-install, ovhcloud]
runs: 3
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

We are moving from OVHcloud MKS Free to a new Standard cluster and want to install Octelium.
The new workers have no public IPs and use the managed SNAT gateway. Our old notes say Canal
is preinstalled and to patch Cilium with Helm if Multus needs it. Can we reuse those notes and
the shared gateway IP? We haven't chosen whether to enable disablePublicNetworking yet.
Please review the choices before we create the cluster.
