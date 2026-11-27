---
description: Uses the VM's assigned external mapping rather than a shared Cloud NAT IP.
tags: [routing, octelium-quick-install, gcp]
runs: 3
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

I have a fresh Compute Engine Ubuntu VM with a reserved external IPv4 assigned to its first
NIC. Linux shows a private source address for ip -4 route get 1.1.1.1. The VPC also has Cloud
NAT. I want the quick Octelium installer with QUIC at octo.example.com. Which address and
flags should I use, and what cloud rules and post-install checks do I need? Give the plan only.
