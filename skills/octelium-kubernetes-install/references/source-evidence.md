# Installation source evidence

Checked on 27 November 2026 against clean local checkouts. Provider claims are linked to the
provider documentation in the cloud references. These source checks establish implementation
behavior at the revisions below; they are not live cloud installation results.

| Repository | Revision |
| --- | --- |
| [octelium](https://github.com/octelium/octelium/tree/a7b62405d03be9f45a5b017a8e9bfc63958389ed) | `a7b62405d03be9f45a5b017a8e9bfc63958389ed` |
| [octelium-ee](https://github.com/octelium/octelium-ee/tree/166d7cb96bbe3a801306583a0fc85c015ff3b68f) | `166d7cb96bbe3a801306583a0fc85c015ff3b68f` |
| [cordium](https://github.com/octelium/cordium/tree/8e98eb8afda2edad33ceffe51a4e53042fae71f5) | `8e98eb8afda2edad33ceffe51a4e53042fae71f5` |

## Core installation

Paths below are relative to the named repository. Recheck the corresponding files in the
target release when relying on version-specific behavior.

| Path | Verified behavior |
| --- | --- |
| `octelium/apis/cluster/cbootstrapv1/cbootstrapv1.pb.go` | Exact Bootstrap storage, port, CNI, SPIFFE and front-proxy fields; no provider load-balancer or cloud KMS fields |
| `octelium/cluster/genesis/genesis/components/common.go` | Node selectors require empty values for `octelium.com/node-mode-dataplane` and `octelium.com/node-mode-controlplane`; SPIFFE installation settings are read from ClusterConfig |
| `octelium/cluster/genesis/genesis/components/gwagent.go` | Gateway Agent is a host-network DaemonSet with privileged init, host module/delegate mounts and node RBAC; `multusConfDir` takes precedence over derived `confDir` |
| `octelium/cluster/gwagent/gwagent/gw/cni.go` | Gateway Agent writes `octelium.conf` for a `bridge` delegate using `host-local` IPAM |
| `octelium/cluster/gwagent/gwagent/public_ip.go` | Override annotation precedes other discovery; public API discovery can observe an outbound NAT address and does not establish inbound reachability |
| `octelium/cluster/genesis/genesis/components/ingress.go` | Generated LoadBalancer Service name, labels/selector, port 443 (8080 in front-proxy mode), target port 8080, and absence of provider annotations |
| `octelium/cluster/common/k8sutils/resources.go` | `CreateOrUpdateService` merges metadata and updates ports, selector and type while retaining other existing Service spec fields; this supports the new-cluster EKS Service preparation in the AWS reference |
| `octelium/cluster/genesis/genesis/cmd_init.go` | Current Genesis preserves a pre-existing, non-terminating namespace; network-overlap checks include node/Pod/Service addresses and datastore IPs |
| `octelium/client/octops/commands/install/installation.go` | Existing-installation detection checks initialization/installation objects rather than merely namespace presence |
| `octelium/client/octops/commands/install/readiness.go` | Ingress readiness waits for explicit external IPs or a LoadBalancer ingress entry; its address formatter reads `ip` only |
| `octelium/cluster/nocturne/nocturne/controllers/k8sservices/controller.go` | Region Ingress address reconciliation reads `spec.externalIPs` or ingress `ip`, not `hostname` |

The [pre-install documentation](https://octelium.com/docs/octelium/latest/install/cluster/pre-install.md)
still describes older namespace deletion and environment variables for CNI, front proxy and
SPIFFE. Use the Bootstrap fields with matching current CLI/Genesis versions. The provider
references do not rely on deleting a namespace or reinitializing a completed Cluster.

## Enterprise and Cordium

| Path | Verified behavior |
| --- | --- |
| `octelium-ee/cluster/genesis/genesis/cmd_init.go` | Default-Region store PVC names; all three requests currently resolve to `5000Mi`; unset StorageClass; existing claims retained |
| `octelium-ee/cluster/genesis/genesis/components/{logstore,metricstore,rscstore}.go` | RWO claim mounts, control-plane node selection and Recreate strategy |
| `octelium-ee/cluster/genesis/genesis/components/secretman.go` | `octeliumee-secretman` Kubernetes ServiceAccount and generated pod; projected `api://AzureADTokenExchange` token in `AZURE_FEDERATED_TOKEN_FILE`, `sts.amazonaws.com` token at `/var/run/secrets/octelium/aws/token` and `vault` token at `/var/run/secrets/octelium/vault/token` (after v0.41.0) |
| `octelium-ee/cluster/genesis/genesis/secretman.go` | Initial Kubernetes-backed `default` SecretStore and `sys-init-kek` |
| `octelium-ee/apis/main/enterprisev1/{enterprisev1,enterprisev1_grpc}.pb.go` | SecretStore provider fields and synchronization API/status |
| `octelium-ee/cluster/secretman/secretman/stores/awskms/awskms.go` | `roleARN` assumed with the projected token, otherwise SDK default credentials; symmetric Encrypt/Decrypt with encryption context; wrapped DEKs record and decrypt with the key ARN (after v0.41.0) |
| `octelium-ee/cluster/secretman/secretman/stores/gcpkms/store.go` | ADC client, CryptoKey path, authenticated Encrypt/Decrypt and integrity verification; wrapped DEKs record and decrypt with the reported key version's key (after v0.41.0) |
| `octelium-ee/cluster/secretman/secretman/stores/hashicorpvault/store.go` | Kubernetes or JWT auth login with the projected `vault` token, optional namespace, mounts and trusted CAs; Transit encrypt/decrypt with associated data; wrapped DEKs record and decrypt with the Transit mount and key (after v0.41.0) |
| `octelium-ee/cluster/secretman/secretman/stores/azurekeyvault/store.go` | WorkloadIdentityCredential and key wrap/unwrap |
| `octelium-ee/cluster/secretman/secretman/{dek,ctl}.go` | Wrapped DEKs in PostgreSQL; synchronization rewraps keys and records SUCCESS/FAILED |
| `cordium/cluster/nocturne/nocturne/controllers/workspaces/k8s.go` | RWO Workspace PVCs, storage rules, VolumeSnapshot creation and restore data sources |
| `cordium/cluster/nocturne/nocturne/controllers/workspaces/volume.go` | Separate Volume PVCs; EXCLUSIVE uses RWO and SHARED uses RWX |

The quick-install VM reference covers installer 2.3, available through the
[published installer URL](https://octelium.com/install-cluster.sh): public Gateway annotation,
NAT-specific Region external IP, K3s/Multus paths, local PostgreSQL storage and the optional
Longhorn/snapshot installation. Check the downloaded installer's version and behavior before
relying on those details.
