# Azure: AKS

Provider docs checked: 27 November 2026. Octelium source checks:
[source-evidence.md](source-evidence.md).

## Cluster mode, permissions and CNI

Use Linux worker VMs on which the Gateway Agent can run its DaemonSet, host networking,
privileged init container and writable host paths. Check the actual admission policies and node
pool taints before assigning Octelium roles. Do not infer these permissions from the AKS brand
or from access to its kubeconfig.

With Azure RBAC for Kubernetes authorization, `Azure Kubernetes Service RBAC Cluster Admin`
provides cluster-wide Kubernetes administration. Obtaining credentials with
`az aks get-credentials` alone does not grant those permissions. Octelium needs cluster RBAC,
node updates and CRDs as well as namespace access.
[AKS authorization](https://learn.microsoft.com/en-us/azure/aks/entra-id-authorization).

Inspect `az aks show --resource-group <RG> --name <CLUSTER>` and the running network agents to
identify the network plugin, mode and data plane. AKS manages its selected primary networking;
installing another primary CNI is not an Octelium prerequisite.

For Azure CNI Powered by Cilium, Microsoft supports only label exclusion changes to the
`cilium-config` ConfigMap. A generic `cilium install --set cni.exclusive=false` or Helm upgrade
is not a supported way to configure that managed Cilium. Establish a Multus/delegate path for
the actual AKS network configuration before init; do not claim it is verified just because
upstream Cilium supports Multus. For a new cluster, choose the networking configuration with
this requirement in mind.
[Managed Cilium configuration](https://learn.microsoft.com/en-us/azure/aks/azure-cni-powered-by-cilium),
[AKS support boundaries](https://learn.microsoft.com/en-us/azure/aks/support-policies).

## Gateway node pool

The public IP used for AKS outbound traffic or for the HTTPS load balancer is not a public IP
for each Gateway. For direct Gateway access, AKS supports an instance-level public IP per node
with `--enable-node-public-ip` when creating a cluster or adding a node pool.

For example, when adding an already-planned Linux data-plane pool, the relevant options are:

```bash
az aks nodepool add --resource-group <RG> --cluster-name <CLUSTER> --name <POOL> \
  --enable-node-public-ip --allowed-host-ports 53820/UDP 8443/UDP \
  --labels octelium.com/node-mode-dataplane=
```

Choose the pool's VM size, count, zones and other settings before running this command. Omit
`8443/UDP` when QUIC is disabled, or replace the ports with the Bootstrap values. Check
`az aks nodepool add --help` of the installed CLI: the current core command documents a
space-separated port list; older `aks-preview` examples use commas.
[CLI port syntax](https://learn.microsoft.com/en-us/cli/azure/aks/nodepool#az-aks-nodepool-add).
Allowed host ports require AKS 1.29+. On a bring-your-own VNet, also add the required allow rule to the subnet
NSG; node-pool rules do not override that NSG. Inspect the node's actual public IP through the
VM scale set instances and use it for `octelium.com/override-gw-ip` if detection is wrong.
[Node public IPs and allowed host ports](https://learn.microsoft.com/en-us/azure/aks/use-node-public-ips).

Keep control-plane worker nodes labeled `octelium.com/node-mode-controlplane=`. They need
connectivity to the datastores and other components, but do not need public UDP endpoints.
Persist the role labels in each node pool so replacement nodes are scheduled correctly.

## HTTPS Ingress and storage

The `LoadBalancer` Service `octelium-ingress-dataplane` uses TCP 443 with TLS terminated at
Octelium. AKS integrates public LoadBalancer Services with Azure Standard Load Balancer.
Check the assigned frontend, health checks, quotas, networking permissions and NSGs, and wait
for the Service address before publishing DNS. An internal frontend requires a separate public
exposure plan. [AKS public LoadBalancer](https://learn.microsoft.com/en-us/azure/aks/load-balancer-standard).

Azure Application Gateway or another L7 TLS terminator is a different installation choice:
set `spec.ingress.frontProxy.enable: true` before init and arrange forwarding to port 8080.
Do not enable it for a TCP pass-through load balancer.

For Enterprise stores or in-cluster databases, inspect the Azure Disk CSI classes, such as
`managed-csi` and `managed-csi-premium` (`disk.csi.azure.com`). Verify the chosen class's zone
behavior and expansion settings. Azure Files provides a separate shared filesystem option;
an Azure Disk RWO claim does not become RWX by adding Cordium's `--shared` flag.
[AKS storage](https://learn.microsoft.com/en-us/azure/aks/concepts-storage),
[Disk provisioning and snapshots](https://learn.microsoft.com/en-us/azure/aks/create-volume-azure-disk).

Read [enterprise.md](enterprise.md) for the named Enterprise PVCs and Azure Key Vault workload
identity requirements. Cordium's cloud storage reference covers class selection and snapshots.

## SPIFFE and identities

Microsoft Entra Workload ID supplies credentials for Azure APIs. Octelium's SPIFFE setting
instead mounts the SPIRE Workload API through a CSI driver; it requires SPIRE and workload
registration before init. Enabling either mechanism does not install or configure the other.
See [prerequisites.md](prerequisites.md#spiffe-optional).
