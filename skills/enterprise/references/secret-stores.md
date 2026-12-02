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

1. Enable the **Transit** secrets engine (at `transit/` unless you enter another mount path)
   and create a key, for example `vault write -f transit/keys/octelium-kek` (type
   `aes256-gcm96` by default). `aes128-gcm96` and `chacha20-poly1305` keys also work.
   Derived and convergent keys are rejected. The connector encrypts and decrypts with
   associated data. With Vault Enterprise or HCP Vault Dedicated, work in the namespace you
   will enter (HCP Vault Dedicated reserves the root namespace; its top-level one is `admin`).
   [Vault Transit API](https://developer.hashicorp.com/vault/api-docs/secret/transit).
2. Give the workload's Vault policy **read** on `transit/keys/octelium-kek` and
   **update** on both `transit/encrypt/octelium-kek` and `transit/decrypt/octelium-kek`
   (with the actual mount path). The connector reads the key's type before using it.
3. Genesis mounts a ServiceAccount token with the audience `vault` and a 10-minute expiry
   into the secretman Pods of every Region (after v0.41.0). The Kubernetes API does not
   accept that audience, so the token cannot serve as the TokenReview reviewer JWT.
   - One Kubernetes cluster: configure Vault's **Kubernetes** auth method. Inside that
     cluster, set `kubernetes_host` and let Vault use its own service account (the official
     Helm chart binds the TokenReview permission by default). Outside it, give Vault
     `token_reviewer_jwt` from a reviewer ServiceAccount bound to `system:auth-delegator`;
     a Vault that runs in another Kubernetes cluster then also needs
     `disable_local_ca_jwt=true`. Create a role with
     `bound_service_account_names=octeliumee-secretman`,
     `bound_service_account_namespaces=octelium`, `audience=vault` and `token_policies`.
     [Vault Kubernetes auth](https://developer.hashicorp.com/vault/docs/auth/kubernetes).
   - Regions in several Kubernetes clusters: one Kubernetes auth mount verifies one API
     server, so use one **JWT** auth mount whose `jwt_validation_pubkeys` hold the
     ServiceAccount signing public key (PEM) of every Region's cluster, and a role with
     `role_type=jwt`, `bound_audiences=vault`, `user_claim=sub`,
     `bound_subject=system:serviceaccount:octelium:octeliumee-secretman` and
     `token_policies`. Vault then does not ask Kubernetes, so a token stays valid until it
     expires. Update the keys when adding a Region or when a cluster rotates its signing key.
     [JWT auth with Kubernetes](https://developer.hashicorp.com/vault/docs/auth/jwt/oidc-providers/kubernetes).

   secretman renews its Vault token, logs in again with a fresh ServiceAccount token when
   needed and revokes the Vault tokens it no longer needs (allowed by the default policy).
4. Supply the **Vault address**, the auth **Role** and the Transit **Key** name (for a key at
   `transit/keys/octelium-kek`, enter `octelium-kek`). Optionally supply the **Namespace**,
   the **Auth mount** (default `kubernetes`; for example `jwt`), the **Transit mount**
   (default `transit`) and **Trusted CA certificates** (PEM) when Vault's certificate is not
   publicly trusted; they replace the system's trusted CAs.

Each wrapped DEK records the Transit mount and key that wrapped it and is decrypted with that
key (after v0.41.0). After `vault write -f transit/keys/<key>/rotate`, synchronize to rewrap
with the new version before raising `min_decryption_version`. To move to another key or mount
in the same Vault, add it to the policy first, synchronize, and keep the previous key in the
policy until a synchronization succeeds and no database backup needs it. DEKs wrapped by
Enterprise v0.41.0 and earlier record no key and cannot be read after upgrading: switch such
a Cluster to Kubernetes and synchronize before the upgrade.

Current limits, from the connector source:

- An `http://` address is accepted, but it sends the ServiceAccount token, the Vault token and
  the DEKs unencrypted; protect that network, for example with NetworkPolicies, or use https.
- Only Kubernetes or JWT login with secretman's token is supported: no AppRole, Vault tokens or
  TLS client certificates.

## AWS KMS

1. Create or select an enabled symmetric encryption KMS key (`SYMMETRIC_DEFAULT`,
   `ENCRYPT_DECRYPT`); AWS managed keys (`alias/aws/...`) cannot be used. Grant the
   secretman role `kms:Encrypt` and `kms:Decrypt` on the key ARN and ensure the key policy
   permits that access. The connector supplies an encryption context, records the key ARN
   that wrapped each DEK and decrypts with that key. Automatic rotation keeps old key
   material, so keys wrapped earlier keep decrypting. After pointing the alias at another key
   (or entering another key), keep the previous key enabled and allowed until a
   synchronization succeeds. DEKs wrapped by Enterprise v0.41.0 and earlier do not record
   their key: synchronize once before moving to another key.
   [KMS Encrypt](https://docs.aws.amazon.com/kms/latest/APIReference/API_Encrypt.html),
   [KMS key policies](https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html),
   [Manual rotation](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys-manually.html).
2. Choose how secretman gets AWS credentials:
   - **Role ARN** (any cluster, and the option for Regions on several clusters or clouds):
     Genesis mounts a service account token for the audience `sts.amazonaws.com` into every
     Region's secretman Pods, and secretman exchanges it with `AssumeRoleWithWebIdentity`.
     Register each Region's cluster OIDC issuer with IAM
     (`aws iam create-open-id-connect-provider --url <ISSUER_URL> --client-id-list sts.amazonaws.com`;
     an existing IRSA provider of an EKS cluster works if it lists that audience). The issuer
     must be a public HTTPS URL serving the OpenID discovery document and JWKS. Add one trust
     policy statement per provider allowing `sts:AssumeRoleWithWebIdentity` with
     `<ISSUER_WITHOUT_HTTPS>:sub` = `system:serviceaccount:octelium:octeliumee-secretman` and
     `<ISSUER_WITHOUT_HTTPS>:aud` = `sts.amazonaws.com`. A role trust policy holds 2,048
     characters by default and up to 8,192 after a quota increase.
     [IAM OIDC providers](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html),
     [IRSA trust policy](https://docs.aws.amazon.com/eks/latest/userguide/associate-service-account-role.html).
   - **EKS Pod Identity** (EKS only): a role trusting `pods.eks.amazonaws.com` with
     `sts:AssumeRole` and `sts:TagSession`, the `eks-pod-identity-agent` add-on (not needed on
     EKS Auto Mode) and an association for namespace `octelium` and ServiceAccount
     `octeliumee-secretman` in each Region's EKS cluster. IRSA through the ServiceAccount
     annotation `eks.amazonaws.com/role-arn` also works and survives Cluster upgrades.
     Restart secretman while the store is in sync so that new pods receive the credentials.
     [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-association.html).
3. Supply the **Key ID** (key ID, key ARN, alias name or alias ARN; use an ARN for a key in
   another account), the key's **Region** and, for the first option, the **Role ARN**. With
   a Role ARN, secretman uses only that role and ignores node instance profiles, Pod Identity
   and IRSA; without one, it uses the AWS SDK's default credentials. Check the calling
   identity in CloudTrail (the role session is `octelium-secretman-<REGION>`) before changing
   key permissions.

Enterprise v0.41.0 and earlier differ: any default credentials, including a node instance
profile reachable from pods, take precedence over the Role ARN, and the Role ARN fallback
presents the regular service account token, whose audience is the Kubernetes API server.
There, prefer EKS Pod Identity or IRSA with an empty Role ARN.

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
3. Supply **Project** (the project ID, not its number), **Location**, **Key ring** and
   **Key**. The connector constructs the resource path, Cloud KMS encrypts with the primary
   version, and secretman rejects a response naming another key. Each wrapped key records
   the key version that wrapped it and is decrypted with that version's key. After a
   rotation, or when moving to another key (grant it first), synchronize to rewrap with the
   current key's primary version, and keep the previous versions or key enabled and granted
   until a synchronization succeeds and no database backup needs them.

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
2. Give each Region's Kubernetes cluster a public OIDC issuer: on AKS,
   `az aks update --enable-oidc-issuer`; elsewhere, the API server's
   `--service-account-issuer` must be a public HTTPS URL serving the cluster's OpenID
   discovery document and JWKS.
   [Self-managed clusters](https://azure.github.io/azure-workload-identity/docs/installation/self-managed-clusters.html).
3. On the managed identity, create one federated credential per Region, one at a time, with
   that cluster's issuer URL, subject `system:serviceaccount:octelium:octeliumee-secretman`
   and audience `api://AzureADTokenExchange` (at most 20 per identity).
   [Federated credentials](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation-considerations).
4. Supply the identity's **Client ID**, **Tenant ID**, **Vault URL** (the vault only, such as
   `https://<VAULT>.vault.azure.net`) and **Key** name. Only the Azure public cloud is
   supported.

Genesis mounts a service account token for `api://AzureADTokenExchange` into every
Region's secretman Pods and keeps it across upgrades, so the AKS workload identity webhook,
its `azure.workload.identity/use` pod label and ServiceAccount annotations are not needed.
Enterprise v0.41.0 and earlier have no such token: there, enable the webhook
(`--enable-workload-identity`), add that label to the `octeliumee-secretman` Deployment's pod
template and re-apply it after every upgrade (Genesis replaces the pod template), or
secretman cannot start.
[AKS workload identity setup](https://learn.microsoft.com/en-us/azure/aks/workload-identity-deploy-cluster).

## Change and verify an existing store

1. Record the original backend configuration, back up the database and export the initial
   key: `kubectl get secret sys-init-kek -n octelium -o jsonpath='{.data.data}'`. Keep the
   `sys-init-kek` Secret itself; switching back to Kubernetes needs it.
2. Prepare the key and the workload identity, then switch the backend in the console or
   with `UpdateSecretStore`. For example, ask the Console Agent to “Update the default
   SecretStore to use HashiCorp Vault at `<VAULT_URL>` with auth role `<ROLE>`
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
