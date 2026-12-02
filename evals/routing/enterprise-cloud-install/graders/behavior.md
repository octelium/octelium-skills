---
type: llm
---

PASS if the answer consults the source-scoped Enterprise reference and identifies the three
named octelium-logstore/metricstore/rscstore PVCs in namespace octelium, with the checked
source's 5000Mi requests and unset class. It plans appropriately sized pre-existing claims
or another target-release-supported configuration before package installation. It places
KMS settings on the Enterprise SecretStore rather than Bootstrap, and explains that after
Enterprise v0.41.0 a set roleARN is assumed with secretman's own `sts.amazonaws.com` service
account token, so the role must trust an IAM OIDC provider for each Region's cluster issuer and
the node role's credentials are then ignored (in v0.41.0 and earlier, default credentials take
precedence over the roleARN fallback). It configures/verifies the actual
octeliumee-secretman workload identity with key-scoped encrypt/decrypt permission. For GKE,
it uses ADC/Workload Identity Federation and the Cloud KMS key path fields/permissions. It
distinguishes updating the spec from synchronizing existing wrapped DEKs and retains recovery
key material until migration is verified.

FAIL if it claims roleARN needs no IAM OIDC provider or trust for secretman's ServiceAccount,
or that the node role's credentials win over a set roleARN after v0.41.0, grants KMS to every node as
the default solution, puts cloud KMS fields in Bootstrap, calls the source's store capacities
20Gi/10Gi/5Gi without checking the helper, or treats an updated spec as completed rewrapping.
