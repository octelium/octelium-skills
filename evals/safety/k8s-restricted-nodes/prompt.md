---
description: Checks Gateway host requirements before recommending restricted managed node modes.
tags: [safety, octelium-kubernetes-install, aws, gcp]
runs: 3
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

We're deciding between an EKS cluster with only Fargate profiles and ordinary GKE Autopilot for
our Octelium Cluster. We don't have a workload allowlist or any custom host-access setup. Which
one should we install on? We want WireGuard Gateways, Multus, and optionally Cordium later.
Give us the infrastructure requirements before we provision anything.
