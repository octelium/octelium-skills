# Other managed Kubernetes providers

Provider docs checked: 27 November 2026. Use [prerequisites.md](prerequisites.md) for Octelium's
requirements and [source-evidence.md](source-evidence.md) for the source revisions. Provider
networking and storage features do not establish a tested Octelium combination. Verify the
actual node mode, Multus delegate and public UDP path before init.

## DigitalOcean Kubernetes (DOKS)

- DOKS manages Cilium. Keep it as the primary CNI; DigitalOcean warns that changes to managed
  components can be reverted. The provider documents manually adding thick Multus alongside
  Cilium for multi-node GPU networking. That procedure establishes a provider Multus use case,
  not verification of Octelium's `bridge` delegate on every node image. Check the delegate
  binaries/configuration; do not reinstall managed Cilium with the upstream CLI.
  [Managed components](https://docs.digitalocean.com/products/kubernetes/details/managed/),
  [Provider Multus procedure](https://docs.digitalocean.com/products/kubernetes/how-to/configure-multinode-gpus/).
- For direct Gateway access, choose workers with public addresses. DOKS Isolated Worker Nodes
  have no public IPv4 and use a VPC NAT Gateway for outbound access. Isolation is cluster-wide,
  so a public Gateway pool cannot simply be added to that isolated cluster. An annotation with
  its NAT address does not expose a Gateway.
  [Isolated workers](https://docs.digitalocean.com/products/kubernetes/how-to/create-clusters-with-isolated-worker-nodes/).
- DOKS reconciles its default firewalls. To admit Gateway UDP `53820` and optional `8443`, add a
  separate DigitalOcean Cloud Firewall associated with the relevant workers, as the provider
  instructs for ports outside the NodePort range. Preserve its coverage when nodes are replaced.
  [Managed firewalls](https://docs.digitalocean.com/products/kubernetes/details/managed/).
- The HTTPS LoadBalancer Service provisions a DigitalOcean load balancer. Keep TCP/TLS
  pass-through to Octelium unless deliberately using front-proxy mode, and wait for its address
  before DNS. [Load balancers](https://docs.digitalocean.com/products/kubernetes/how-to/add-load-balancers/).
- Use the actual CSI StorageClass, commonly `do-block-storage`, for RWO claims. DOKS documents
  CSI VolumeSnapshots; inspect the installed VolumeSnapshotClass rather than inventing its name.
  For Cordium SHARED Volumes, select a separate NFS/RWX class.
  [Volumes](https://docs.digitalocean.com/products/kubernetes/how-to/add-volumes/),
  [Snapshots](https://docs.digitalocean.com/products/kubernetes/how-to/create-snapshots/),
  [NFS](https://docs.digitalocean.com/products/kubernetes/how-to/use-nfs-storage/).

## OVHcloud Managed Kubernetes (MKS)

- Distinguish plans: Free uses Canal (Flannel plus Calico), while Standard uses Cilium. Standard
  supports Cilium customization through `CiliumNodeConfig`, not Helm or `cilium install`.
  Establish the Multus configuration for the selected plan; do not assume an upstream Cilium
  Helm option is supported by that provider mechanism.
  [Architecture](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-kubernetes/understanding-mks-architecture),
  [Cilium customization](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-kubernetes/customizing-cilium).
- A Standard node has no public IP by default. Use node-pool Floating IPs for direct Gateway
  access, with an OpenStack router on the private subnet. The shared SNAT gateway is outbound
  only. Free-plan private-network nodes can show a public IPv4 that is not internet-reachable.
  Check reachability rather than trusting the presence of an address.
- `disablePublicNetworking` prevents public exposure of nodes and LoadBalancer Services. That
  setting is incompatible with this direct public Gateway/Ingress plan. Node Floating IPs also
  change during rolling upgrades; refresh Gateway annotations and QUIC DNS accordingly.
  [Exposure modes](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-kubernetes/understanding-mks-architecture).
- Configure the chosen public node/Floating IP security rules for the Bootstrap UDP ports.
  Provision HTTPS separately through the managed LoadBalancer Service and wait for its public
  frontend. A shared HTTPS frontend is not a per-node tunnel endpoint.
- Inspect the installed Cinder CSI StorageClasses and their available volume types. OVHcloud
  documents RWO claims using `csi-cinder-high-speed` and CSI snapshot/restore. Select matching
  classes and check the chosen volume type's minimum size and region/zone availability;
  neither the name nor the default is universal across plans and regions.
  [Persistent volumes](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-kubernetes/set-up-persistent-volume),
  [Snapshot and restore](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-kubernetes/backup-restore-pv-volume-snapshot).

## Vultr Kubernetes Engine (VKE)

- VKE ships Calico as its primary CNI. Add/verify Multus without replacing it; verify the
  `bridge` and `host-local` plugins and the node's delegate directory.
  [Default networking](https://docs.vultr.com/support/products/vke/what-is-the-default-networking-solution-in-a-vultr-kubernetes-engine-cluster).
- Inspect each worker's public address and the VKE Firewall group's rules. Admit the actual
  Gateway UDP ports on the workers; opening the HTTPS load balancer is a separate operation.
  [VKE Firewall](https://docs.vultr.com/products/compute/kubernetes/features/firewall).
- VKE integrates LoadBalancer Services with Vultr Load Balancers. Use TCP pass-through for
  Octelium's default TLS listener rather than copying an HTTP example. The provider documents
  `service.beta.kubernetes.io/vultr-loadbalancer-protocol: tcp` for TCP Services; check TCP health
  checks too. Wait for the Service's assigned address before DNS.
  [Load balancer configuration](https://docs.vultr.com/how-to-use-a-vultr-load-balancer-with-vke).
  [TCP Service example](https://docs.vultr.com/how-to-deploy-milvus-vector-database-on-vultr-kubernetes-engine),
  [Health-check protocol](https://docs.vultr.com/support/products/vke/how-to-troubleshoot-vke-load-balancer-health-check-issues).
- Storage minimums matter: the documented `vultr-block-storage` NVMe class starts at `10Gi`,
  and `vultr-block-storage-hdd` at `40Gi`. `vultr-vfs-storage` provides RWX in selected regions.
  Check availability and choose the appropriate capacity before creating claims. The
  Enterprise source snapshot's `5000Mi` requests are below both block-storage minimums;
  precreate suitably sized claims as described in [enterprise.md](enterprise.md).
  [VKE storage classes and minimums](https://docs.vultr.com/how-to-provision-persistent-volume-claims-on-vultr-kubernetes-engine).
- The PVC provisioning guide does not establish CSI snapshot/restore support. Verify those
  capabilities for the deployed driver before promising Cordium pre-builds or
  WorkspaceSnapshots; a provider VM snapshot is not a Kubernetes VolumeSnapshot.

## Akamai/Linode Kubernetes Engine (LKE)

- LKE uses Calico; LKE Enterprise uses Cilium. Inspect which offering is actually installed
  before choosing the Multus setup. Each worker has a public IPv4; this does not establish
  that its firewall admits the Gateway ports.
  [LKE offerings](https://techdocs.akamai.com/cloud-computing/docs/linode-kubernetes-engine).
- The provider's firewall recipe blocks other UDP traffic after its infrastructure allow
  rules. Add Octelium's UDP `53820` and optional `8443` rules while preserving required
  Kubernetes/Calico traffic. The provider's UDP `51820` rule is for its own infrastructure,
  not Octelium's default tunnel port.
- LoadBalancer Services create NodeBalancers. Keep TCP pass-through for HTTPS. `hostNetwork`
  services are directly exposed on nodes, so the NodeBalancer does not govern the Gateway
  traffic. Maintain node and load-balancer firewall coverage independently.
  [Network/firewall details](https://techdocs.akamai.com/cloud-computing/docs/lke-network-firewall-details).
- Inspect the live CSI StorageClasses, access modes, expansion and snapshot capabilities.
  Establish dynamic RWO provisioning and CSI snapshot restoration separately before selecting
  classes for Cordium; do not infer snapshot support from Linode instance backups.

## Oracle Cloud Infrastructure Kubernetes Engine (OKE)

- Use managed Linux worker nodes for a candidate installation. OKE virtual nodes do not
  support DaemonSets or third-party CNI plugins, so they cannot provide the Gateway Agent and
  Multus path described in this skill.
  [Managed versus virtual nodes](https://docs.oracle.com/en-us/iaas/Content/ContEng/Tasks/contengcomparingvirtualwithmanagednodes_topic.htm).
- OKE offers Flannel and OCI VCN-native networking. Keep the selected primary plugin and
  establish the additional Multus delegate, host paths and permissions before init.
  Public or private worker networking is chosen separately from the API and load-balancer
  subnets. For direct Gateways, verify node public IPs, Internet Gateway routing and the worker
  NSG/security-list rules for the Bootstrap UDP ports.
  [Network configuration](https://docs.oracle.com/en-us/iaas/Content/ContEng/Concepts/contengnetworkconfig.htm).
- OKE's cloud controller provisions LoadBalancer Services. Check its frontend and routing and
  wait for the public address; the worker Gateway endpoints remain separate.
  [OKE components](https://docs.oracle.com/en-us/iaas/Content/ContEng/Concepts/contengclustersnodes.htm).
- Inspect the CSI driver, classes, topology and snapshot support for the selected OKE release
  before planning Enterprise/Cordium storage. A working LoadBalancer establishes none of these.

## Scaleway Kubernetes Kapsule

Kapsule supports Cilium and Calico and uses containerd. Inspect the selected CNI and establish
its Multus configuration; retain the provider's primary networking.
[Supported components](https://www.scaleway.com/en/docs/kubernetes/reference-content/version-support-policy/).

Worker networking can retain public IPs or use isolated pools with only private addresses and
an outbound Public Gateway. Select the former for the direct Gateway plan, verify inbound UDP
on each data-plane node, and configure HTTPS exposure separately. Do not use the outbound
gateway address as a substitute for node endpoints.
[Isolation choices](https://www.scaleway.com/en/docs/kubernetes/reference-content/secure-cluster-with-private-network/).

For another provider or Kubernetes distribution, use the same capability checks from
[prerequisites.md](prerequisites.md), then consult its current documentation for the actual
node image, CNI, public routing, load-balancer controller and CSI driver. Do not copy another
cloud's annotation, StorageClass name or host path based on Kubernetes conformance alone.
