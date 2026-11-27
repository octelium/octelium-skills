# AWS: EKS

Provider docs checked: 27 November 2026. Octelium source checks:
[source-evidence.md](source-evidence.md). These are installation prerequisites, not a recorded
end-to-end test of every EKS mode, AMI and add-on version.

## Nodes and CNI

- Use Linux EC2 worker nodes for Octelium. EKS Fargate cannot run DaemonSets, privileged
  containers or `hostNetwork` pods, which the Gateway Agent requires.
  [Fargate considerations](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html).
- Keep the Amazon VPC CNI as the primary network and add Multus. AWS documents this delegate
  combination; its support for chaining does not extend to every secondary plugin. Octelium
  uses `bridge` and `host-local` for its additional interface; verify those binaries as well.
  [EKS Multus](https://docs.aws.amazon.com/eks/latest/userguide/pod-multus.html).
- Treat Auto Mode separately: it manages networking and does not support alternate CNIs.
  Its support for `HostNetwork` alone does not establish an Octelium/Multus installation path.
  Use an ordinary EC2 node group when that path has not been established.
  [Auto Mode networking](https://docs.aws.amazon.com/eks/latest/userguide/auto-networking.html).
- Put the empty-valued `octelium.com/node-mode-dataplane` and
  `octelium.com/node-mode-controlplane` labels in the corresponding node group configuration
  as well as on existing nodes. Octelium control-plane components run on worker nodes; they do
  not run on AWS's managed Kubernetes control plane. Preserve these labels on replacement nodes.

Access to the EKS API is separate from authorization to install cluster RBAC and CRDs. Check the
actual Kubernetes permissions. AWS's `AmazonEKSClusterAdminPolicy` grants cluster-wide access
when associated at that scope; a namespace-scoped administrator is insufficient for this install.
[Access policy permissions](https://docs.aws.amazon.com/eks/latest/userguide/access-policy-permissions.html).

## Gateway exposure

Choose the Gateway node group's networking before init:

1. Give each data-plane EC2 node its own public IPv4/Elastic IP and a subnet route to an Internet
   Gateway. Public-subnet managed node groups require automatic public IPv4 assignment on the
   subnet. A public Kubernetes API endpoint does not establish public worker-node connectivity.
   [EKS subnet requirements](https://docs.aws.amazon.com/eks/latest/userguide/network-reqs.html),
   [Internet Gateway routing](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html).
2. Allow inbound UDP `53820`, and UDP `8443` when QUIC is enabled, in the security groups attached
   to those node interfaces. Use the actual Bootstrap ports if overridden; check subnet ACLs
   and the host firewall too. An NLB security group for TCP 443 does not open the node's UDP ports.
3. Check each node's published address. If it needs an override, annotate that node with its own
   reachable public IP: `kubectl annotate node <node> octelium.com/override-gw-ip=<PUBLIC_IP>`.
   Keep the mapping current when the node is replaced.

An AWS NAT Gateway permits outbound connections and their replies, not unsolicited inbound
connections. Its Elastic IP must not be advertised as every Gateway's public IP. An annotation
does not create forwarding. Private-only data-plane nodes need a separately designed inbound
path to each Gateway; the HTTPS Ingress NLB does not provide it.
[NAT Gateway behavior](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html).

## HTTPS Ingress

Install/configure the AWS Load Balancer Controller and its IAM permissions before Octelium.
Its Service mutating webhook sets `loadBalancerClass: service.k8s.aws/nlb` on new LoadBalancer
Services in controller v2.5+. The generated Octelium Service has no AWS annotations, so plan its
scheme and targets explicitly.
[Controller behavior](https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html).

For a new Cluster using the behavior checked in [source-evidence.md](source-evidence.md), one
option is to create the `octelium` namespace and the following Service before init. Verify this
behavior in the chosen CLI/Genesis release first. Current Genesis preserves
an existing namespace, merges Service annotations, and updates its ports, selector and type
without replacing `loadBalancerClass`. Check that there is no previous installation first;
older Genesis deletes the namespace. This example uses VPC-routable Pod IP targets and keeps
TLS termination at Octelium:

```yaml kubernetes
apiVersion: v1
kind: Namespace
metadata:
  name: octelium
  labels:
    app: octelium
---
apiVersion: v1
kind: Service
metadata:
  name: octelium-ingress-dataplane
  namespace: octelium
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-scheme: internet-facing
    service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: ip
spec:
  type: LoadBalancer
  loadBalancerClass: service.k8s.aws/nlb
  selector:
    app: octelium
    octelium.com/component: ingress-dataplane
    octelium.com/component-type: cluster
  ports:
    - protocol: TCP
      port: 443
      targetPort: 8080
```

Use tagged public subnets (`kubernetes.io/role/elb=1`) or explicit controller subnet selection,
with capacity and routing for the NLB. These settings belong on the Kubernetes Service; the
Bootstrap has no AWS load-balancer fields. Do not change an existing load balancer's controller
or scheme as an init retry.
[NLB prerequisites and annotations](https://docs.aws.amazon.com/eks/latest/userguide/network-load-balancing.html).

Wait for `.status.loadBalancer.ingress` and inspect both `ip` and `hostname`; AWS commonly
returns a DNS hostname. Use that hostname in an appropriate DNS CNAME/ALIAS rather than pinning
an address resolved from it. [Route 53 ELB alias records](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-to-elb-load-balancer.html).
Current Octelium readiness accepts the entry but its address
message and Region controller read only `ip`; a blank printed address is not evidence that the
NLB is unassigned. See [install-and-verify.md](install-and-verify.md).

## Datastores and packages

- For RDS PostgreSQL, use a dedicated database and a password-authenticated endpoint reachable
  from Octelium pods; apply the Bootstrap TLS caveat in [bootstrap.md](bootstrap.md). The
  Bootstrap does not configure RDS IAM authentication or rotate its database auth tokens.
- For ElastiCache, choose the writable primary endpoint of a node-based, cluster-mode-disabled
  Valkey/Redis deployment and verify the commands in [prerequisites.md](prerequisites.md).
  Octelium uses a non-cluster client. ElastiCache Serverless uses cluster mode; do not substitute
  it merely because it has a single DNS endpoint.
  [Endpoint types](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Endpoints.html),
  [Serverless cluster mode](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WorkingWithRedis.html).
- Enterprise stores and in-cluster databases need a working CSI driver and suitable
  StorageClasses. Standard EBS CSI uses `ebs.csi.aws.com`; Auto Mode uses
  `ebs.csi.eks.amazonaws.com`. They manage volumes separately. EBS snapshots also require the
  CSI snapshot controller. [EBS CSI](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html).
- Read [enterprise.md](enterprise.md) before installing Enterprise or configuring AWS KMS.
  For Cordium, use the cordium skill's cloud storage reference for EBS snapshots and separate
  RWX storage for SHARED Volumes.
