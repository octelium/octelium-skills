# Encrypt Octelium Secrets with Vault or cloud KMS

Open **Enterprise → Secret Stores → default**. The initial backend is Kubernetes. Octelium
encrypts Secret values with data encryption keys (DEKs) and wraps those keys using this
store. The encrypted values and wrapped DEKs stay in the Cluster's database.

**In Enterprise v0.41.0 the console's backend editor is read-only.** Use the console to
inspect **Backend** and **Synchronization**. To change the backend, prepare the key and
workload identity below and update the existing `default` SecretStore via the Enterprise
API. Then use **Synchronize now** in the console. See [the agent/API workflow](agent-api.md).

The workload that calls the provider is the `octeliumee-secretman` Kubernetes
ServiceAccount in namespace `octelium`. Verify the identity available to the running
workload and that it can reach the key endpoint. An administrator's successful key
operation from a laptop tests a different principal.

## HashiCorp Vault Transit

1. Enable the **Transit** secrets engine and create a non-derived `aes256-gcm96` key,
   for example `octelium-secrets`. The connector uses Transit encrypt and decrypt with
   associated data. Its default mount path is `transit`.
   [Vault Transit key and encryption API](https://developer.hashicorp.com/vault/api-docs/secret/transit).
2. Give the workload's Vault policy **read** on `transit/keys/octelium-secrets` and
   **update** on both `transit/encrypt/octelium-secrets` and
   `transit/decrypt/octelium-secrets`. The connector reads key metadata during startup.
   Pre-create the key under a provisioning identity.
3. Configure Vault's **Kubernetes** auth method for the Cluster that runs secretman,
   including access to Kubernetes TokenReview. Create a Vault role bound to the
   `octeliumee-secretman` ServiceAccount and the `octelium` namespace, with that policy.
   The connector logs in using its mounted ServiceAccount token. When using custom mounts,
   match the workload settings `OCTELIUM_VAULT_KUBERNETES_AUTH_MOUNT_PATH` and
   `OCTELIUM_VAULT_TRANSIT_MOUNT_PATH` to the actual mount names.
   [Vault Kubernetes auth](https://developer.hashicorp.com/vault/docs/auth/kubernetes).
4. Supply the HTTPS **Vault address**, Kubernetes auth **Role** and Transit **Key** name
   for the HashiCorp Vault backend. For a key at `transit/keys/octelium-secrets`, enter
   `octelium-secrets` as **Key**.

## AWS KMS

1. Create or select an enabled symmetric encryption KMS key with `ENCRYPT_DECRYPT` usage.
   Grant the secretman workload role `kms:Encrypt` and `kms:Decrypt` on this key and
   ensure the key policy permits that access. The connector supplies an encryption context.
   [KMS Encrypt](https://docs.aws.amazon.com/kms/latest/APIReference/API_Encrypt.html),
   [KMS key policies](https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html).
2. On EKS, associate a workload identity with the secretman ServiceAccount, for example
   through IRSA. Scope the trust to the cluster OIDC issuer, the ServiceAccount subject
   and the intended audience. Verify that the running pod receives the credentials.
   [IAM roles for service accounts](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html).
3. Supply the **Key ID** (the full key ARN identifies both key and account) and **Region**.
   **Role ARN** is an API fallback when the AWS SDK cannot retrieve default credentials.
   If the SDK already finds a role, that role makes the KMS calls, even if KMS denies it.
   The fallback uses the token mounted at `/var/run/secrets/kubernetes.io/serviceaccount/token`
   and requires trust for that token's actual issuer, subject and audience. Check the
   calling identity in CloudTrail before changing key permissions.

## Google Cloud KMS

1. Enable the Cloud KMS API, select the project, location and key ring, and create a
   symmetric key with purpose `ENCRYPT_DECRYPT`. Grant **Cloud KMS CryptoKey
   Encrypter/Decrypter** (`roles/cloudkms.cryptoKeyEncrypterDecrypter`) on the CryptoKey
   to the principal that secretman will use. [Cloud KMS encryption](https://docs.cloud.google.com/kms/docs/encrypting-application-data),
   [Cloud KMS IAM](https://docs.cloud.google.com/kms/docs/iam).
2. Configure **Application Default Credentials** for the workload. On GKE use Workload
   Identity Federation for GKE, granting key access to the Kubernetes principal or to
   the IAM service account it impersonates. On Standard, check the node pool running
   secretman also uses the GKE metadata server. [GKE workload identity](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/workload-identity).
3. Supply **Project**, **Location**, **Key ring** and **Key**. Use the CryptoKey name
   within the ring. The connector constructs the resource path and Cloud KMS selects
   the primary key version for encryption.

## Azure Key Vault

1. Create or select an enabled RSA Key Vault key permitting **wrapKey** and **unwrapKey**.
   Octelium uses **RSA-OAEP-256** and records the key version for unwrapping. Grant the
   federated workload identity the required data-plane rights, e.g. **Key Vault Crypto
   Service Encryption User** for an RBAC-enabled vault. [Key algorithms](https://learn.microsoft.com/en-us/azure/key-vault/keys/about-keys-details),
   [Azure Key Vault roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/security).
2. On AKS, enable the OIDC issuer and Microsoft Entra Workload ID. Create a federated
   credential for the issuer, subject `system:serviceaccount:octelium:octeliumee-secretman`
   and audience `api://AzureADTokenExchange`. Configure the ServiceAccount client ID
   annotation and pod-template label `azure.workload.identity/use: "true"`. Check that
   a running secretman pod receives `AZURE_FEDERATED_TOKEN_FILE`. Arrange for the label
   and annotation to survive reconciliation of the Enterprise workload.
   [AKS workload identity setup](https://learn.microsoft.com/en-us/azure/aks/workload-identity-deploy-cluster).
3. Supply the identity's **Client ID**, **Tenant ID**, HTTPS **Vault URL** and **Key**
   name. This connector uses the federated token file and a Key Vault key.

## Change and verify an existing store

1. Record the original backend configuration, back up the database and retain the
   corresponding key material, including `octelium/sys-init-kek` for the initial store.
   Plan the change while secretman can still read the existing keys.
2. Update the existing store through the Enterprise API. For example, after preparing
   Vault, ask the Console Agent to “Update the default SecretStore to use HashiCorp Vault
   at `<VAULT_URL>` with Kubernetes auth role `<ROLE>` and Transit key `<KEY>`.” Reopen
   **Enterprise → Secret Stores → default**, verify the backend and choose **Synchronize
   now**. This rewraps existing DEKs. Follow this run through to **Successful** and
   check its completion time. A prior success or a
   backend name change does not establish that this run succeeded.
3. If it fails, retain both keys and inspect the secretman component logs and provider
   audit records. Rewrapping updates individual DEKs as it progresses. Resolve the
   reported error before retrying, and avoid restarting secretman during a partial change.
4. Verify an existing Secret and a newly written test Secret through an authorized consumer
   without exposing the values. Test recovery with the database and required key versions
   before retiring any previous key. Backups taken before the change may still need it.
