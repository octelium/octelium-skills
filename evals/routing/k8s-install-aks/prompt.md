---
description: Plans AKS Gateway public IPs and host-port rules independently of HTTPS exposure.
tags: [routing, octelium-kubernetes-install, azure]
runs: 3
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

We have an AKS Standard Linux cluster on AKS 1.35 with a bring-your-own VNet. Our current
workers have no public IPs, and HTTPS goes through a public Azure Load Balancer. Please plan
an Octelium install with WireGuard and QUIC, including the node pools, permissions, networking
checks, and what has to be ready before octops init. Don't provision anything yet.
