---
description: Prepares Enterprise PVCs and distinguishes KMS resource selection from workload credentials.
tags: [routing, octelium-kubernetes-install, enterprise, aws, gcp]
runs: 3
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

Our core Octelium Cluster is installed and we are planning the Enterprise package. The cloud
block class we chose requires at least 10Gi. We also want AWS KMS for the SecretStore and have
a KMS key ARN and role ARN; the secretman pod can already obtain a different node role's AWS
credentials. Is adding roleARN to the Bootstrap enough? Please explain the PVC and identity
preparation. Also explain what changes if we use Cloud KMS on GKE instead. Don't change the
running Cluster or keys yet.
