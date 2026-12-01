# Encrypt Octelium Secrets with Vault or cloud KMS

Open **Enterprise → Secret Stores → default**. The initial backend is Kubernetes. Octelium
encrypts each Secret value with a data encryption key (DEK) and wraps the DEKs with the key
encryption key (KEK) of this store. The encrypted values and wrapped DEKs stay in the Cluster's
database; only the DEKs travel to the external service.

Select the backend in the store's **Configure** tab. The console asks for a confirmation
before switching, and the **Setup guide** tab of the Overview walks through each provider
with the commands for the saved configuration. If the backend form is read-only
(Enterprise v0.41.0 and earlier), update the existing `default` SecretStore through the
Enterprise API instead. See [the agent/API workflow](agent-api.md).

The workload that calls the provider is the `octeliumee-secretman` Kubernetes
ServiceAccount in namespace `octelium`, running on the control-plane nodes
(`octelium.com/node-mode-controlplane`). No credential is stored in the SecretStore. Verify
the identity available to the running workload and that it can reach the key endpoint. An
administrator's successful key operation from a laptop tests a different principal.

Every Region runs its own secretman. With several Regions, each Region's cluster needs the
same access to the key.

## How a switch works

secretman unwraps every DEK once when it starts and keeps them in memory. Saving a new
backend only changes the spec: the existing DEKs stay wrapped by the previous KEK until
**Synchronize now** (`SynchronizeSecretStore`) succeeds and rewraps them all.

- Until that synchronization succeeds, a secretman restart (upgrade, node drain,
  eviction) fails, because secretman would unwrap the old DEKs with the new backend.
- If a synchronization fails, nothing is lost while secretman keeps running. Fix the
  access and synchronize again, or select the previous backend, save and synchronize.
- A restart is safe again once the latest synchronization succeeded after the change.

## HashiCorp Vault Transit

1. Enable the **Transit** secrets engine at `transit/` and create a key, for example
   `vault write -f transit/keys/octelium-kek` (type `aes256-gcm96` by default).
   `aes128-gcm96` and `chacha20-poly1305` keys also work. Derived and convergent keys are
   rejected. The connector encrypts and decrypts with associated data.
   [Vault Transit API](https://developer.hashicorp.com/vault/api-docs/secret/transit).
2. Give the workload's Vault policy **read** on `transit/keys/octelium-kek` and
   **update** on both `transit/encrypt/octelium-kek` and `transit/decrypt/octelium-kek`.
   The connector reads the key's type before using it.
3. Configure Vault's **Kubernetes** auth method at `auth/kubernetes/` for the Cluster that
   runs secretman. Inside that cluster, set `kubernetes_host` and let Vault use its own
   service account (the official Helm chart binds the TokenReview permission by default).
   Outside it, either give Vault a token reviewer JWT, or omit `token_reviewer_jwt` and
   bind `system:auth-delegator` to `octelium:octeliumee-secretman`; a Vault that runs in
   another Kubernetes cluster then also needs `disable_local_ca_jwt=true`. Create a role
   with `bound_service_account_names=octeliumee-secretman`,
   `bound_service_account_namespaces=octelium` and `token_policies`. secretman logs in with
   its mounted ServiceAccount token, renews its Vault token and logs in again when needed.
   [Vault Kubernetes auth](https://developer.hashicorp.com/vault/docs/auth/kubernetes).
4. Supply the **Vault address**, Kubernetes auth **Role** and Transit **Key** name. For a
   key at `transit/keys/octelium-kek`, enter `octelium-kek` as **Key**.

Current limits, from the connector source:

- The mount paths `transit/` and `auth/kubernetes/` are fixed. The workload variables in the
  source are not set by the generated Deployment, and Genesis resets its pod template.
- Vault Enterprise and HCP Vault Dedicated namespaces cannot be selected; use the root
  namespace.
- The Vault certificate must chain to a public CA; a private CA cannot be added.
- One Kubernetes auth mount verifies one API server, so Vault fits single-Region Clusters.
- After `vault write -f transit/keys/<key>/rotate`, synchronize to rewrap with the new
  version before raising `min_decryption_version`.

## AWS KMS

1. Create or select an enabled symmetric encryption KMS key (`SYMMETRIC_DEFAULT`,
   `ENCRYPT_DECRYPT`). Grant the secretman role `kms:Encrypt` and `kms:Decrypt` on the key
   ARN and ensure the key policy permits that access. The connector supplies an encryption
   context. Rotation keeps old key material, so keys wrapped earlier keep decrypting.
   [KMS Encrypt](https://docs.aws.amazon.com/kms/latest/APIReference/API_Encrypt.html),
   [KMS key policies](https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html).
2. On EKS, prefer **EKS Pod Identity**: a role trusting `pods.eks.amazonaws.com` with
   `sts:AssumeRole` and `sts:TagSession`, the `eks-pod-identity-agent` add-on (not needed on
   EKS Auto Mode) and an association for namespace `octelium` and ServiceAccount
   `octeliumee-secretman`. IRSA also works: the ServiceAccount annotation
   `eks.amazonaws.com/role-arn` survives Cluster upgrades. Restart secretman while the
   store is in sync so that new pods receive the credentials.
   [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-association.html),
   [IRSA](https://docs.aws.amazon.com/eks/latest/userguide/associate-service-account-role.html).
3. Supply the **Key ID** (key ID, key ARN, alias name or alias ARN; use an ARN for a key in
   another account) and **Region**. **Role ARN** is a fallback used only when the AWS SDK
   finds no default credentials. If the SDK already finds a role, for example a node
   instance profile reachable from pods, that role makes the KMS calls, even if KMS denies
   it. The fallback uses the token mounted at `/var/run/secrets/kubernetes.io/serviceaccount/token`
   and requires an IAM OIDC provider and trust for that token's actual issuer, subject and
   audience. Check the calling identity in CloudTrail before changing key permissions.

## Google Cloud KMS

1. Enable the Cloud KMS API, select the project, location and key ring, and create a
   symmetric key with purpose `encryption`. Grant **Cloud KMS CryptoKey
   Encrypter/Decrypter** (`roles/cloudkms.cryptoKeyEncrypterDecrypter`) on the CryptoKey.
   [Cloud KMS keys](https://docs.cloud.google.com/kms/docs/create-encryption-keys),
   [Cloud KMS roles](https://docs.cloud.google.com/kms/docs/reference/permissions-and-roles).
2. Use GKE with **Workload Identity Federation for GKE**, including on the node pool that runs
   secretman (`--workload-metadata=GKE_METADATA`; always on in Autopilot). Grant the role
   directly to
   `principal://iam.googleapis.com/projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/<PROJECT_ID>.svc.id.goog/subject/ns/octelium/sa/octeliumee-secretman`.
   Clusters in the same project share that principal for the same namespace and
   ServiceAccount. [GKE workload identity](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/workload-identity).
3. Supply **Project**, **Location**, **Key ring** and **Key**. The connector constructs the
   resource path, and Cloud KMS encrypts with the primary version. After a rotation,
   synchronize to rewrap with the new primary version, and keep older versions enabled.

secretman uses Application Default Credentials and its generated pod cannot receive a
credential configuration file, so Cloud KMS currently requires GKE. On Compute Engine nodes
without workload identity it would use the node's service account.

## Azure Key Vault

1. Create or select an RSA (or RSA-HSM) Key Vault key permitting **wrapKey** and
   **unwrapKey** in a vault with purge protection. Octelium uses **RSA-OAEP-256** and records
   the key version used for each wrap, so keep older versions enabled. Grant the managed
   identity **Key Vault Crypto Service Encryption User** on the key in an RBAC vault.
   [Key algorithms](https://learn.microsoft.com/en-us/azure/key-vault/keys/about-keys-details),
   [Azure Key Vault roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/security).
2. On AKS, enable the OIDC issuer and Microsoft Entra Workload ID. Create a federated
   credential for the issuer, subject `system:serviceaccount:octelium:octeliumee-secretman`
   and audience `api://AzureADTokenExchange`. The connector passes the client ID itself, so
   the ServiceAccount client ID annotation is optional.
3. Add the pod-template label `azure.workload.identity/use: "true"` to the
   `octeliumee-secretman` Deployment and check that a running pod receives
   `AZURE_FEDERATED_TOKEN_FILE`. Genesis resets the pod template on Cluster upgrades, so
   re-apply the label right after each upgrade or add it with an admission policy; without
   it secretman cannot start.
   [AKS workload identity setup](https://learn.microsoft.com/en-us/azure/aks/workload-identity-deploy-cluster).
4. Supply the identity's **Client ID**, **Tenant ID**, HTTPS **Vault URL** and **Key** name.

## Change and verify an existing store

1. Record the original backend configuration, back up the database and export the initial
   key: `kubectl get secret sys-init-kek -n octelium -o jsonpath='{.data.data}'`. Keep the
   `sys-init-kek` Secret itself; switching back to Kubernetes needs it.
2. Prepare the key and the workload identity, then switch the backend in the console or
   with `UpdateSecretStore`. For example, ask the Console Agent to “Update the default
   SecretStore to use HashiCorp Vault at `<VAULT_URL>` with Kubernetes auth role `<ROLE>`
   and Transit key `<KEY>`.”
3. Immediately choose **Synchronize now**. Follow this run through to **Successful** and
   check its completion time. A prior success or a backend name change does not establish
   that this run succeeded; the console flags a store that changed after its last
   synchronization.
4. If it fails, keep secretman running, read its logs
   (`kubectl logs -n octelium deployment/octeliumee-secretman`) and the provider audit
   records, then synchronize again or revert to the previous backend and synchronize.
5. Verify an existing Secret and a newly written test Secret through an authorized consumer
   without exposing the values. Test recovery with the database and required key versions
   before retiring any previous key. Backups taken before the change may still need it.
