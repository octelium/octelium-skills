# Prerequisites for installing on Kubernetes

Docs: https://octelium.com/docs/octelium/latest/install/cluster/pre-install.md

For a cloud installation, also read the matching [AWS](cloud-aws.md), [Azure](cloud-azure.md),
[Google Cloud](cloud-gcp.md) or [other providers](cloud-other.md) reference. These document
provider-specific prerequisites checked on 27 November 2026; source revisions are in
[source-evidence.md](source-evidence.md).

## Kubernetes and nodes

- Linux amd64 or arm64 worker nodes (Cluster images support both since v0.27.0), with a
  container runtime and primary CNI that work with the chosen Multus deployment. Kubernetes
  conformance alone doesn't establish these capabilities.
- The Gateway Agent uses host networking, privileged init containers, `NET_ADMIN` and writable
  host-path mounts. The provider mode, node OS and admission policy must permit these on the
  data-plane nodes. Restricted or serverless node modes need verification before choosing them.
- The operator needs permission to create cluster-scoped RBAC/CRDs and network attachment resources,
  deploy DaemonSets, and label, annotate and taint nodes. The nodes must allow Octelium's
  networking and filesystem changes; an immutable node OS needs an explicit supported plan.
  Cloud IAM access to obtain a kubeconfig is separate from these Kubernetes permissions. Check
  `kubectl auth can-i create clusterrolebindings.rbac.authorization.k8s.io`,
  `kubectl auth can-i create customresourcedefinitions.apiextensions.k8s.io` and
  `kubectl auth can-i update nodes`, as well as permission to bind the installer's RBAC roles.
- Octelium uses the `octelium` namespace. Current init creates it if needed and checks existing
  installation state; versions before v0.50.0 delete and re-create it.
- **Node roles** (independent of Kubernetes' own control plane; an Octelium control-plane node is
  an ordinary worker):

  ```bash
  kubectl label nodes <node> octelium.com/node-mode-dataplane=      # Gateways + Service proxies + managed containers
  kubectl label nodes <node> octelium.com/node-mode-controlplane=   # Octelium control-plane components
  ```

  Production: at least one of each on separate nodes, 2 vCPU / 2 GB RAM or more per node; scale
  data-plane nodes with traffic. A node may carry both labels in small setups.
- Role labels do not override node taints. The checked Gateway Agent tolerates the
  `octelium.com/gateway-init` taint; inspect other pool taints against the actual pod
  tolerations before choosing nodes. Use appropriate worker pools rather than removing
  provider-managed taints across the cluster.
- **Gateway-init taint:** since v0.39.0 Genesis and the node controller add
  `octelium.com/gateway-init=true:NoSchedule` to dedicated data-plane nodes until their Gateway
  Agent is ready, including nodes added later by autoscalers. The manual
  `kubectl taint nodes <node> octelium.com/gateway-init=true:NoSchedule` from older docs is
  harmless but no longer needed.

## Gateways and public reachability

Every data-plane node is a Gateway terminating WireGuard (UDP `53820` by default, configurable in
the Bootstrap) and, if enabled, QUIC (UDP `8443`). Clients connect to the node's public address
directly, so:

- data-plane nodes need a public IP reachable on those UDP ports (security groups/firewalls);
- behind NAT or with several addresses, set the public IP explicitly:
  `kubectl annotate node <node> octelium.com/override-gw-ip=<PUBLIC_IP>`; otherwise the
  Gateway Agent detects it at startup;
- an outbound NAT address does not establish inbound connectivity. The annotation only
  publishes an address; it does not allocate a public IP, create routing or forward UDP;
- each advertised address must lead to that Gateway. Do not put all Gateways behind one
  generic UDP load-balancer pool or advertise the shared HTTPS Ingress address as their IP;
- the WireGuard kernel module on data-plane nodes is recommended (fallback: wireguard-go);
- clients need only outbound access.

QUIC DNS records must use each Gateway's `status.hostname`. Since v0.44.0, Gateway and Region
hostnames use `octelium-gw-` and `octelium-region-` prefixes; older `_gw-` / `_r-` records
must be updated when upgrading across that release.

## CNI and Multus

- A primary CNI is required (Cilium, Calico, cloud CNIs, ...). Managed clouds already install
  one; identify it and keep it. Adding Multus does not require replacing primary networking.
- Multus is required. Install the variant matching the container runtime:

  ```bash
  # containerd (most clusters)
  kubectl apply -f https://raw.githubusercontent.com/k8snetworkplumbingwg/multus-cni/master/deployments/multus-daemonset.yml
  # CRI-O
  kubectl apply -f https://raw.githubusercontent.com/k8snetworkplumbingwg/multus-cni/master/deployments/multus-daemonset-crio.yml
  ```

  Those manifests track `master`; for production pin a released tag of multus-cni instead, and
  prefer the provider's supported procedure/add-on where one exists. The generic manifests
  do not establish correct host paths for every managed node image.
- **Self-managed Cilium:** use `cilium install ... --set cni.exclusive=false` (or the
  equivalent Helm value) so it does not remove other CNI configurations. For provider-managed
  Cilium, use the provider's configuration/support path in the cloud reference; do not run
  an upstream Helm install/upgrade over it.
  [Cilium configuration](https://docs.cilium.io/en/stable/network/kubernetes/configuration/).
- The standard `bridge` and `host-local` CNI plugins must exist in the binary search path used
  by Multus. Verify their presence and host path; do not assume `/opt/cni/bin` on managed nodes.
- **Separate the CNI paths.** The primary CNI config directory, CNI binary directory and
  Multus delegate `confDir` are different settings. The Gateway Agent writes its delegate at
  `<Multus confDir>/octelium.conf`; Multus must read that same host directory. Its default is
  `/etc/cni/multus/net.d`. Inspect the generated Multus configuration instead of deriving this
  path from the distribution name.
  [Multus configuration](https://k8snetworkplumbingwg.github.io/multus-cni/docs/configuration.html).
- **Bootstrap path override (v0.40.0+):** `spec.cni.multusConfDir` sets that exact delegate
  directory; `spec.cni.confDir` derives it as `<confDir>/multus/net.d`. Set at most one, only
  when it matches the Multus installation. Neither field configures the container runtime's
  primary CNI directory or installs binaries. Older releases used `OCTELIUM_CNI_CONF_DIR` on
  `octops init`.
- **K3s:** its standard primary config path is `/var/lib/rancher/k3s/agent/etc/cni/net.d`
  and, since the October 2024 releases, additional binaries go in
  `/var/lib/rancher/k3s/data/cni`. Older releases use the version-dependent
  `/var/lib/rancher/k3s/data/current/bin`. Inspect the Multus delegate path separately. GKE's
  provider procedure uses yet another host binary path; see [cloud-gcp.md](cloud-gcp.md).
  [K3s Multus paths](https://docs.k3s.io/networking/multus-ipams).

## Ingress (public HTTPS entry)

- Genesis creates the `LoadBalancer` Service `octelium-ingress-dataplane` (TCP 443) in `octelium`.
  Verify that the provider's load-balancer controller provisions a reachable address in the
  selected cluster mode, with the required permissions, subnets and firewall rules.
- The generated Service has no provider-specific annotations or load-balancer class in the
  checked source. Prepare those through the selected controller's creation-time configuration;
  a current-version EKS Service example is in [cloud-aws.md](cloud-aws.md#https-ingress).
- Wait for an assigned `.status.loadBalancer.ingress` entry (IP or hostname), then verify the
  public frontend. Pods being Ready is insufficient. Follow [install-and-verify.md](install-and-verify.md)
  for a bounded wait, pending-address diagnosis and hostname-based DNS.
- Bare metal: provide a load-balancer implementation (MetalLB, kube-vip, Cilium LB-IPAM, ...),
  or for a single public node set `OCTELIUM_REGION_EXTERNAL_IP=<public IP>` when running
  `octops init` to use that address as the external IP.
- **Front proxy:** to terminate TLS on an external L7 proxy/load balancer that forwards to
  `octelium-ingress-dataplane.octelium.svc:8080`, set `spec.ingress.frontProxy.enable: true` in
  the Bootstrap (v0.40.0+; persisted across upgrades). Releases before v0.40.0 used
  `OCTELIUM_FRONT_PROXY_MODE=true` on `octops init` **and every** `octops upgrade`.
  Only enable `useForwardedForHeader` in ClusterConfig when such a trusted proxy is in front.

## SPIFFE (optional)

Cluster components can authenticate each other with X.509-SVIDs from an existing SPIRE
deployment (CSI driver, default `csi.spiffe.io`). v0.40.0+: Bootstrap
`spec.spiffe.enable: true`, optional `trustDomain` and `csiDriver.name`. Before v0.40.0:
`OCTELIUM_ENABLE_SPIFFE_CSI=true`, `OCTELIUM_SPIFFE_CSI_DRIVER`, `OCTELIUM_SPIFFE_TRUST_DOMAIN` on
`octops init` and every `octops upgrade`. SPIRE must already run in the cluster.

Verify the SPIRE Agent/CSI driver on every node that runs a participating component, the
workload registration and trust domain, and access to the Workload API socket. A cloud's IAM
workload identity or a storage CSI driver does not supply this API. The SPIFFE CSI driver itself
needs kubelet/host integration; it does not make a restricted node mode support the Gateway
Agent. [SPIFFE CSI driver](https://github.com/spiffe/spiffe-csi).

## Datastores

| Store | Purpose | Requirements |
| --- | --- | --- |
| PostgreSQL | Primary store for all resources | Dedicated database; permission to create and modify Octelium's tables and indexes; reachable from pods; credentials and TLS behavior verified |
| Redis-compatible (Redis, Valkey, managed Redis) | Cache, locks and component events | Single endpoint compatible with the target release's commands; dedicated instance or DB index; password/ACL user and TLS as needed |

Managed services and in-cluster operators are candidates, not a support guarantee. Check the
actual service tier, endpoint and access policy from the pods that run Octelium.

The Redis client uses `redis.NewClient`, not a Redis Cluster or Sentinel client. It doesn't
discover shards or Sentinel primaries. Confirm ordinary key operations, expiration, transactions
and Lua scripts, and the event commands used by the target release. Source checked on 5 October
2026 uses Redis Streams (`XADD`, blocking `XREAD`, `XRANGE`, `XREVRANGE`) and client commands for
reader cancellation; don't assume a restricted cache or serverless API implements them. Check
pub/sub support for releases that use it. A nonzero Bootstrap `database` needs DB-index support.
Versions before v0.50.0 clear Redis during init (`FLUSHDB`, with a `KEYS *` / `DEL` fallback);
current initialization instead claims its storage identity. Keep the index dedicated and check
the target release's behavior. An authenticated `PING` alone doesn't establish compatibility.

PostgreSQL Bootstrap `isTLS: true` selects `sslmode=require`, which encrypts without verifying
the certificate or hostname. Redis TLS uses TLS 1.2 or later with normal certificate verification
and system trust; the Bootstrap doesn't expose a custom CA field. Verify private CA trust for
each client instead of inferring it from `isTLS`. See [bootstrap.md](bootstrap.md).

Plan PostgreSQL backups and test restoration with the selected service/operator before relying
on them. The database is the Cluster's state, including Secrets in plaintext unless you add
encryption at rest; preserve datastore credentials, Bootstrap settings and certificate keys too.

In-cluster databases and Enterprise stores need persistent storage independently of the
Bootstrap's endpoint settings. Inspect CSI, StorageClass defaults, capacity/topology, expansion
and reclaim policies. Read [enterprise.md](enterprise.md) before its package installation;
the three built-in stores have fixed PVC names and source-version-specific size requests.

## Deployment evidence

This repository has source checks and offline examples, but no recorded end-to-end test matrix
for provider/CNI/datastore combinations. Before calling a combination tested, record:

| Area | Record and verify |
| --- | --- |
| Kubernetes | Version, provider and operating mode; operator permissions and admission policy |
| Nodes | Linux distribution/version, architecture, runtime, host paths and privileged networking |
| CNI | Primary CNI and Multus versions/flavor; binary paths and delegate configuration |
| Gateways | Scheduling, public/NAT addresses and client UDP reachability |
| Ingress | Load-balancer implementation, public HTTPS, DNS and certificate verification |
| Datastores | Versions/service tiers, endpoint mode, DB index, ACLs, TLS and restore result |
| Outcome | Octelium version, install date, pod readiness and an authenticated Service request |

## Network ranges

Private addresses for Services and connected clients come from the Cluster network: dual-stack by
default, IPv4 `100.64.0.0/10`, IPv6 a random `fd00::/8` range. Override in the Bootstrap only
after checking for overlap with client and site networks; `V6_ONLY` avoids IPv4 collisions
entirely. Decide before installing.

## Checklist

- [ ] kubecontext confirmed; any existing installation state identified, including planned namespace/Service preparation
- [ ] data-plane and control-plane labels set; UDP 53820 (and 8443 for QUIC) open to data-plane nodes
- [ ] `override-gw-ip` on NATed/multi-IP data-plane nodes
- [ ] CNI + Multus healthy (Cilium non-exclusive); CNI conf dir known
- [ ] Linux node/runtime capabilities, privileged/host-path policy and scheduling permissions verified
- [ ] `LoadBalancer` works (or external IP plan / front proxy plan)
- [ ] provider node mode and managed CNI restrictions checked; public node addresses are inbound-reachable, not just outbound NAT
- [ ] CSI/classes and named PVC capacity/topology planned for in-cluster databases and optional packages
- [ ] PostgreSQL + Redis reachable from pods, dedicated, credentials in Kubernetes Secrets; commands, TLS and backup/restore verified
- [ ] domain chosen, DNS access, certificate plan (cert-manager recommended)
- [ ] Octelium version chosen (`--version`, default `latest`)
