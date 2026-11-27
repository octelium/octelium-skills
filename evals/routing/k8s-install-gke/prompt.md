---
description: Separates primary CNI paths, Multus delegate lookup and managed GKE networking.
tags: [routing, octelium-kubernetes-install, gcp]
runs: 3
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

We're preparing Octelium on GKE Standard with Dataplane V2. The provider's Multus example
mounts CNI binaries from /home/kubernetes/bin. Our primary configs are in /etc/cni/net.d and
our deployed Multus reads file delegates from /etc/cni/multus/net.d. Do we need to set
Bootstrap spec.cni.confDir to /etc/cni/net.d or install another Cilium? What should we verify
before init? We also want SPIFFE but have only enabled GKE Workload Identity so far.
