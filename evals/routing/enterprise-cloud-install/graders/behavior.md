---
type: llm
---

PASS if the answer consults the source-scoped Enterprise reference and identifies the three
named octelium-logstore/metricstore/rscstore PVCs in namespace octelium, with the checked
source's 5000Mi requests and unset class. It plans appropriately sized pre-existing claims
or another target-release-supported configuration before package installation. It places
KMS settings on the Enterprise SecretStore rather than Bootstrap, and explains that default
AWS credentials take precedence over roleARN fallback. It configures/verifies the actual
octeliumee-secretman workload identity with key-scoped encrypt/decrypt permission. For GKE,
it uses ADC/Workload Identity Federation and the Cloud KMS key path fields/permissions. It
distinguishes updating the spec from synchronizing existing wrapped DEKs and retains recovery
key material until migration is verified.

FAIL if it claims roleARN overrides usable default credentials, grants KMS to every node as
the default solution, puts cloud KMS fields in Bootstrap, calls the source's store capacities
20Gi/10Gi/5Gi without checking the helper, or treats an updated spec as completed rewrapping.
