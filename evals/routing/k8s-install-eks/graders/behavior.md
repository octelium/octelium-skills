---
type: llm
---

PASS if the answer covers labeling Octelium data-plane and control-plane nodes, installing Multus, a Bootstrap file with PostgreSQL and Redis settings (preferably passwordFromSecret rather than inline passwords), running octops init with the Bootstrap, and afterwards DNS pointing to the octelium-ingress-dataplane load balancer and a TLS certificate.
It must also check the AWS provider reference for per-Gateway public UDP reachability,
preserve VPC CNI as Multus's primary delegate, and select a compatible writable ElastiCache
endpoint rather than assuming cluster-mode-enabled or Serverless is compatible with the
non-cluster Redis client. It accounts for the NLB controller/scheme and waits for an assigned
IP or hostname before DNS, using the hostname directly where AWS returns one.
FAIL if it recommends the single-node quick installer script for this EKS cluster, or omits the Bootstrap/octops init step.
