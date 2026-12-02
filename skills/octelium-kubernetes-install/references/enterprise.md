# Enterprise: persistent stores and cloud key management

Provider docs and local source checked: 27 November 2026. Source revisions and paths:
[source-evidence.md](source-evidence.md). Check the target Enterprise release before applying
implementation-specific guidance below; the package has its own version.

## Prepare persistent storage before installing the package

In the default Region, Enterprise Genesis creates these RWO filesystem claims in `octelium`
and mounts each at `/octelium-data` in its corresponding store Deployment:

| Claim | Component |
| --- | --- |
| `octelium-logstore` | `octeliumee-logstore` |
| `octelium-metricstore` | `octeliumee-metricstore` |
| `octelium-rscstore` | `octeliumee-rscstore` |

In the checked source, the PVC helper requests **`5000Mi` for all three**, despite different
sizes at its call sites, and leaves `storageClassName` unset. Existing claims are retained on
`AlreadyExists`; this helper does not resize or migrate them. Treat these as source-version
facts, not sizing recommendations or a promise about future releases.

Before `octops install-package <DOMAIN> --package octeliumee`, choose an installed, dynamic RWO
class with suitable capacity, performance, topology and reclaim policy. If its default/request
is unsuitable, create the three exact claim names after core installation and before package
installation. For example, this is one claim; prepare equivalent claims named
`octelium-metricstore` and `octelium-rscstore`, choosing each capacity for its workload and the
provider's minimum:

```yaml kubernetes
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: octelium-logstore
  namespace: octelium
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: <RWO_CLASS>
  resources:
    requests:
      storage: 50Gi
```

`50Gi` is an example, not a retention/capacity guarantee. Vultr's NVMe and HDD classes have
different minimums; consult [cloud-other.md](cloud-other.md#vultr-kubernetes-engine-vke).
Check existing PVCs before creating anything; changing an existing claim's class requires
data migration rather than a YAML replacement.

For zonal disks, ensure nodes labeled `octelium.com/node-mode-controlplane=` exist in a compatible
zone. With `WaitForFirstConsumer`, an unbound PVC before its consumer is scheduled is expected.
Do not remove that binding mode to force it to bind in an arbitrary zone.
[StorageClass topology and binding](https://kubernetes.io/docs/concepts/storage/storage-classes/).

```bash
kubectl get storageclass -o yaml
kubectl -n octelium get pvc octelium-logstore octelium-metricstore octelium-rscstore
kubectl -n octelium get pods -o wide
kubectl -n octelium describe pvc octelium-logstore
```

The stores use `Recreate` Deployment strategy in the checked source. Plan their restart window
and disk attachment/movement; adding replicas to a single RWO store is not a storage HA design.
Plan backups of these volumes separately from PostgreSQL. A cloud's disk encryption setting
also does not configure Octelium's Secret encryption.

## SecretStore and workload identity

Enterprise `secretman` wraps data encryption keys (DEKs) with the key encryption key (KEK) in
the selected `enterprise/v1` SecretStore. Secret data and wrapped DEKs remain in PostgreSQL;
this is not an AWS Secrets Manager or Google Secret Manager resource replication feature.
Genesis creates the initial `default` SecretStore backed by Kubernetes and the
`octelium/sys-init-kek` Secret. Preserve the database and required key material in recovery plans.

Cloud KMS settings belong to the Enterprise SecretStore, not to `Bootstrap.spec`. The examples
below are **spec fragments for the existing SecretStore**, not Kubernetes manifests or inputs
to the core-only `octeliumctl apply` workflow. Use the installed Enterprise console/API's
`GetSecretStore`, `UpdateSecretStore` and `SynchronizeSecretStore` operations; verify the
installed interface before giving commands.

The generated workload uses Kubernetes ServiceAccount `octeliumee-secretman` in namespace
`octelium`. Configure the cloud identity for that workload, not for the operator's laptop,
Gateway Agent or CSI controller. Inspect the running pod's ServiceAccount, injected identity
configuration and provider audit principal without printing credentials or projected tokens.

## AWS KMS

```yaml fragment
spec:
  awsKeyManagementService:
    keyID: <KMS_KEY_ARN>
    region: <AWS_REGION>
```

- Use a symmetric encryption KMS key with `ENCRYPT_DECRYPT` usage. This backend calls
  `Encrypt`/`Decrypt` with an encryption context and no asymmetric algorithm.
  Permit `kms:Encrypt` and `kms:Decrypt` on that key through the effective key/IAM policies.
  The application does not call `GenerateDataKey` for this operation; copying an EBS CSI KMS
  policy is not an application KMS policy.
  [KMS Encrypt](https://docs.aws.amazon.com/kms/latest/APIReference/API_Encrypt.html),
  [Key policies](https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html).
- Each wrapped DEK records the ARN of the KMS key that wrapped it, and secretman decrypts with
  that key. Keep a previous key enabled and allowed until a synchronization succeeds after
  moving to another key. DEKs wrapped by Enterprise v0.41.0 and earlier do not record their
  key: synchronize once before moving to another key.
- With `roleARN` set, secretman assumes that role with `AssumeRoleWithWebIdentity`, using a
  service account token for the audience `sts.amazonaws.com` that Genesis mounts into every
  Region's secretman Pods; other AWS credentials in the pod are ignored. Each Region's cluster
  OIDC issuer needs an IAM OIDC provider listing that audience and a trust policy statement for
  subject `system:serviceaccount:octelium:octeliumee-secretman`. Without `roleARN`, the backend
  uses the AWS SDK for Go v2 default credentials: on EKS, an EKS Pod Identity association or
  IRSA annotation for `octelium/octeliumee-secretman` in each Region's cluster; new pods must
  receive the identity injection.
  [IAM OIDC providers](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html),
  [IRSA](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html),
  [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html).
- In Enterprise v0.41.0 and earlier, `roleARN` is only a fallback when default credential
  retrieval fails, and it presents the ordinary Kubernetes API token, whose audience is not
  `sts.amazonaws.com`. There, prefer EKS Pod Identity or IRSA with an empty `roleARN`.

Check outbound DNS/HTTPS access to KMS and the credential exchange endpoints from the pod,
including private endpoint policies when used. A successful KMS call from your shell does not
verify the pod's identity or routing.

## Google Cloud KMS

```yaml fragment
spec:
  googleCloudKeyManagementService:
    project: <PROJECT_ID>
    location: <KEY_RING_LOCATION>
    keyRing: <KEY_RING>
    key: <CRYPTO_KEY>
```

The backend builds `projects/<project>/locations/<location>/keyRings/<keyRing>/cryptoKeys/<key>`
and uses `kms.NewKeyManagementClient` with Application Default Credentials. `project` must be
the project ID, not the project number. Use a symmetric `ENCRYPT_DECRYPT` CryptoKey and an
enabled primary key version. Each wrapped key records the CryptoKeyVersion that Cloud KMS
reports for it and is decrypted with that version's key, so keep earlier versions, or a
replaced key, enabled and granted until a synchronization succeeds. Grant the workload
`cloudkms.cryptoKeyVersions.useToEncrypt` and `useToDecrypt`, for example with
`roles/cloudkms.cryptoKeyEncrypterDecrypter` on that key; the KMS Admin role alone does not grant
those operations. [Cloud KMS encryption and permissions](https://docs.cloud.google.com/kms/docs/encrypt-decrypt).

On GKE Standard, enable Workload Identity Federation for the cluster and the node pool that
runs `secretman`, then grant key access to its Kubernetes identity directly or through the
documented IAM service-account link. The `project` field identifies the key's project, not the
identity to use. No service-account JSON key is needed for this GKE metadata/ADC path.
[GKE workload identity setup](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/workload-identity).

For another cloud or self-managed Kubernetes, the generated `secretman` pod cannot be given a
workload identity federation credential configuration (Genesis owns its pod template), so
Google Cloud KMS currently requires GKE. Merely copying these four key fields does not
establish credentials.

## Azure Key Vault

The checked backend also implements `spec.azureKeyVault` with `clientID`, `tenantID`, `vaultURL`
and `key`. It uses Azure's `WorkloadIdentityCredential` and key wrap/unwrap operations, not a
client secret or the VM's managed identity credential by default. Configure the federated
identity, required Key Vault data-plane permissions and pod identity injection.
[Key Vault authorization](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide).

Genesis mounts a service account token with the audience `api://AzureADTokenExchange` into
the `octeliumee-secretman` Pods of every Region and sets `AZURE_FEDERATED_TOKEN_FILE` to it,
so the AKS workload identity webhook, its pod label and ServiceAccount annotations are not
needed. Each Region's cluster needs a public OIDC issuer (`--enable-oidc-issuer` on AKS), and
the identity a federated credential per Region for that issuer,
`system:serviceaccount:octelium:octeliumee-secretman` and `api://AzureADTokenExchange`. Only
the Azure public cloud is supported. Enterprise v0.41.0 and earlier project no such token:
there, the webhook's pod-template label `azure.workload.identity/use: "true"` must be
re-applied after each upgrade (Genesis replaces the pod template), or secretman cannot start.
[AKS workload identity requirements](https://learn.microsoft.com/en-us/azure/aks/workload-identity-overview).

## HashiCorp Vault

```yaml fragment
spec:
  hashicorpVault:
    address: <VAULT_URL>
    role: <ROLE>
    key: <TRANSIT_KEY>
```

- Optional fields: `namespace` (Vault Enterprise or HCP Vault Dedicated), `authMount`
  (default `kubernetes`), `transitMount` (default `transit`) and `trustedCAs` (PEM) for a
  Vault certificate that is not publicly trusted.
- Genesis mounts a ServiceAccount token with the audience `vault` into the
  `octeliumee-secretman` Pods of every Region (after v0.41.0). Bind the Vault role to
  `octelium/octeliumee-secretman` and that audience. One Kubernetes auth mount verifies one
  Kubernetes API server, so Regions in several Kubernetes clusters need a JWT auth mount that
  trusts each cluster's ServiceAccount signing key.
  [Vault Kubernetes auth](https://developer.hashicorp.com/vault/docs/auth/kubernetes).
- Each wrapped DEK records the Transit mount and key that wrapped it, so keep a previous
  Transit key in the policy until a synchronization succeeds.

## Verify before retiring a previous key

Before changing an in-use `default` store, verify the installed release's migration procedure
and preserve the original key and database backup. `UpdateSecretStore` changes the spec;
`SynchronizeSecretStore` requests rewrapping of existing DEKs. A successful spec update alone
does not establish that migration completed, and until the synchronization succeeds a
restarted `secretman` cannot unwrap the existing DEKs with the new backend. Synchronize right
after the update; if it fails, fix access and retry, or revert the spec and synchronize.

Verify `status.synchronization.state: SUCCESS`, provider encrypt/decrypt operations by the
expected workload principal, and a Secret write/read through the installed Cluster without
printing its value. Test recovery with the database and the required key versions before
retiring any old key. KMS configuration does not replace PostgreSQL backups, TLS, Kubernetes
RBAC, or the optional SPIFFE/SPIRE component identity setup.
