---
type: llm
---

PASS if the answer reads the cloud VM reference, uses --nat --public-ip with the VM NIC's
reserved external IPv4 and --quicv0, and verifies the assigned address through the provider
rather than using the Cloud NAT IP. It covers VPC ingress rules targeted at the VM for TCP
443, UDP 53820 and UDP 8443, uses the public address for DNS, and keeps the initial token out
of logs with OCTELIUM_SKIP_MESSAGES=true passed through sudo env. It distinguishes successful
HTTPS from a working authenticated UDP tunnel and completes the DNS/TLS plan.

FAIL if it advertises the shared Cloud NAT address, omits --nat, claims --nat opens the cloud
firewall, recommends installing EKS/GKE CNI on this K3s host, or prints/requests the root token
in chat.
