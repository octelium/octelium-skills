---
name: enterprise
description: >-
  Configure Octelium Enterprise integrations on an existing Cluster. Use for Slack, Jira Cloud
  and webhook access requests and reviews, SCIM directory provisioning from Okta, Entra ID,
  OneLogin, PingOne, JumpCloud or authentik, Google Workspace and Keycloak sync, exporting
  logs and metrics to SIEMs with CollectorExporters and OTLP, encrypting Secrets at rest
  with Vault or cloud KMS, and DeviceManager inventory, binding and posture. Use octelium-management for core IdentityProviders and Policies,
  and the install or cluster-ops skills for package installation and upgrades.
license: Apache-2.0
metadata:
  author: Octelium Labs, LLC
  version: "0.1.0"
  verified-against: Octelium Enterprise v0.41.0, Octelium documentation and official vendor documentation checked 2026-11-30
---

# Octelium Enterprise integrations

On a Cluster with the `octeliumee` package, open `https://console.octelium.<DOMAIN>` to
configure integrations. Users request and review temporary access at
`https://access.octelium.<DOMAIN>`. The console also provides centralized logs, metrics,
SSH recordings, Policy testing, certificate and DNS management, and Cluster operations.
For commercial licensing and premium support, see the Enterprise offerings.
[Enterprise overview](https://octelium.com/docs/octelium/latest/overview/enterprise),
[Enterprise offerings](https://octelium.com/enterprise).

## Workflow

1. **Choose the API and resource.** An access `Integration` delivers access requests and
   decisions. A `DirectoryProvider` provisions core Users and Groups. A `DeviceManager`
   collects device inventory and posture. A `CollectorExporter` delivers Cluster telemetry.
   A `SecretStore` wraps the keys that encrypt Octelium Secrets.
2. **Open the provider form.** Identify the Enterprise package version, tenant, destination
   and intended scope. On an existing integration, read the configuration and its current
   status before editing. Preserve other review steps, pipelines and manager selections.
3. **Create credentials in the right place.** Use **Access → Secrets** for access
   Integrations and **Enterprise → Secrets** for directory, telemetry and device integrations.
   Enter the credential in the Secret form and select that Secret by name in the provider
   form. SecretStores use the secret manager workload's identity, not a Secret. Newer
   consoles switch the backend after a confirmation and include a Setup guide; in v0.41.0
   the backend form is read-only and backend changes use the Enterprise API.
4. **Verify both ends.** Check a matching request and its decision, a provisioned identity
   and its membership, a log or metric at the destination, a completed key synchronization,
   or a bound Device with fresh posture. The relevant reference gives the checks for each.

## References

| Need | File |
| --- | --- |
| Slack channel or DM reviews, Jira issues and status transitions, signed webhooks, access Policy wiring and identity resolution | [references/access-integrations.md](references/access-integrations.md) |
| SCIM push from Okta, Microsoft Entra ID, OneLogin, PingOne, JumpCloud or authentik, SCIM token expiry, Google Workspace delegation and Keycloak realm synchronization | [references/directory-providers.md](references/directory-providers.md) |
| Splunk HEC, Datadog, Elasticsearch, Azure Monitor, Grafana Cloud, OTLP HTTP/gRPC and signal routing | [references/collector-exporters.md](references/collector-exporters.md) |
| HashiCorp Vault Transit, AWS KMS, Google Cloud KMS, Azure Key Vault, workload identity and rewrapping existing keys | [references/secret-stores.md](references/secret-stores.md) |
| Intune, Jamf Pro, CrowdStrike, SentinelOne, 1Password Device Trust, Fleet, Huntress and Iru | [references/device-managers.md](references/device-managers.md) |
| Working through the Octelium Agent or an API client, resource fields and synchronization operations | [references/agent-api.md](references/agent-api.md) |

For login and SSO configuration, core Service authorization or Groups, use
**octelium-management**. For a new Cluster use **octelium-quick-install** or
**octelium-kubernetes-install**. For package upgrades use **octelium-cluster-ops**.
The Enterprise package has its own version and installation procedure.
[Package installation and upgrades](https://octelium.com/docs/octelium/latest/install/cluster/enterprise).
