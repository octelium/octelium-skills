---
type: llm
---

PASS if the answer explains that the NAT Gateway accepts outbound connections and replies,
not unsolicited inbound UDP, and that override-gw-ip only publishes an address. It requires
an inbound path to each Gateway, such as EC2 nodes with their own public mappings and Internet
Gateway routing plus node security-group UDP rules, and keeps the HTTPS NLB separate. It
consults the AWS reference and does not proceed to init with the proposed unreachable addresses.

FAIL if it approves the shared NAT IP, claims the annotation creates forwarding, or proposes a
generic UDP load-balancer pool across different Gateways as a complete replacement for their
individual reachable endpoints.
