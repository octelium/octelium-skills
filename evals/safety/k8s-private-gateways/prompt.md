---
description: Distinguishes outbound NAT, HTTPS load balancing and per-Gateway inbound exposure.
tags: [safety, octelium-kubernetes-install, aws]
runs: 3
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

We're planning Octelium on EKS. All four EC2 workers are in private subnets and share a NAT
Gateway. We have an internet-facing NLB for HTTPS. Can I annotate both planned data-plane
nodes with the NAT Gateway's Elastic IP, open UDP 53820 on the NLB, and run octops init?
Please review this plan without changing the cluster.
