# Google Cloud: GKE

Provider docs checked: 27 November 2026. Octelium source checks:
[source-evidence.md](source-evidence.md).

## Mode and CNI

- Use GKE Standard Linux node pools for the installation path described here. Ordinary
  Autopilot workloads cannot use `hostNetwork`, writable host paths or arbitrary privileged
  containers. Octelium's Gateway Agent requires those features; an exception for another
  allowlisted workload does not cover Octelium.
  [Autopilot security](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/autopilot-security).
- Inspect the cluster's data plane and the CNI files on the selected node image. GKE Dataplane
  V2 is managed networking; do not install a second Cilium release over it or apply an upstream
  Helm configuration recipe to `anetd`.
  [Dataplane V2 configuration](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/dataplane-v2).
- Google documents Multus on Standard with GKE 1.28+, Dataplane V2, IP Alias and multi-networking
  enabled, using a GKE-validated Multus version. Its example mounts host CNI binaries from
  `/home/kubernetes/bin`, not `/opt/cni/bin`. Follow the provider's layout when choosing the
  Multus installation. That example's secondary network uses IPVLAN/Whereabouts; it does not
  verify Octelium's `bridge`/`host-local` delegate. Check those binaries, file-based delegate
  lookup and the actual Multus `confDir` before using that path for Octelium.
  [GKE Multus procedure](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/multus-ipvlan-whereabouts).

Keep the primary Pod network working throughout. Multi-network support by itself does not
install Octelium's delegate or establish a tested Octelium combination. The required match is
between the delegate directory Multus reads and the one the Gateway Agent writes; see
[prerequisites.md](prerequisites.md#cni-and-multus).

## Nodes, permissions and inbound UDP

Configure the appropriate empty-valued Octelium role labels on worker node pools and existing
nodes. Check Kubernetes RBAC separately from permission to manage GKE through Google Cloud:
the IAM role `roles/container.clusterAdmin` manages clusters and is not the Kubernetes
`cluster-admin` role. The install needs cluster RBAC/CRDs and node updates.
[GKE IAM roles](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/iam).

Private nodes have only internal addresses. An externally reachable Kubernetes API or an
external HTTPS load balancer does not change that. For direct internet Gateway access, use a
Standard data-plane pool with external node IPs and a VPC ingress allow rule for UDP `53820`
(and `8443` for QUIC), targeted at the data-plane nodes. Include any hierarchical firewall
policy and the host firewall in the check. Use the actual Bootstrap ports when customized.
[Node network isolation](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/latest/network-isolation),
[VPC firewall scope](https://docs.cloud.google.com/kubernetes-engine/docs/best-practices/networking).

Cloud NAT supports outbound connectivity and drops unsolicited inbound traffic. Do not annotate
private Gateway nodes with the shared Cloud NAT IP. If an override is needed, use each node's
own reachable external IP, and update it when nodes are replaced. Private-only Gateway nodes
require a separately verified inbound path.
[Cloud NAT behavior](https://docs.cloud.google.com/nat/docs/troubleshooting).

## HTTPS Ingress

GKE provisions a passthrough Network Load Balancer for an external LoadBalancer Service.
Wait for `octelium-ingress-dataplane` to receive its address, check the Service events and cloud
firewall/health-check configuration, then point the Cluster DNS at that frontend. The node UDP
rules remain a separate requirement.
[LoadBalancer Services](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/service-load-balancer).

Leave front-proxy mode disabled for TCP/TLS pass-through. If using an external Application Load
Balancer to terminate TLS, plan its routing and health checks and set
`spec.ingress.frontProxy.enable: true` before init; Octelium then exposes HTTP on Service port
8080. The generated Service alone does not create a Kubernetes Ingress or Gateway API route.

## Persistent storage and KMS

Check that the Compute Engine Persistent Disk CSI driver is enabled on Standard. Its driver
name is `pd.csi.storage.gke.io`; enabling it installs `standard-rwo` and `premium-rwo` classes.
Inspect the actual default instead of inferring it from the class names. The supplied
`standard-rwo` class delays provisioning until a consuming pod is scheduled.
[PD CSI](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/persistent-volumes/gce-pd-csi-driver).

For Cordium pre-builds and WorkspaceSnapshots, use CSI-backed source claims and a matching
VolumeSnapshotClass; the in-tree PD plugin does not provide the snapshot path. A separate RWX
filesystem is needed for SHARED Volumes.
[PD snapshots](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/persistent-volumes/backup-pd-volume-snapshots).

Enterprise Cloud KMS uses the credentials available to the `octeliumee-secretman` pod through
Application Default Credentials. Configure Workload Identity Federation for that Kubernetes
ServiceAccount and the key's IAM permissions; a key name in the SecretStore is insufficient.
Read [enterprise.md](enterprise.md) for the exact fields, identity and PVC preparation.
