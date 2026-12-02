# Working through the Octelium Agent

The Console Agent uses the signed-in User's authority. Use `octelium_api_search` to find
the installed method, `octelium_api_describe` for its request schema and
`octelium_api_call` with a proto3 JSON object. Use the YAML fragments below when drafting
the corresponding fields. For an update, read the resource and merge the requested changes
into its current spec. Use the console's Secret forms for credentials and pass only Secret
references to the Agent. The core `octeliumctl apply` workflow is for core resources.

## Method map

| Task | API methods and checks |
| --- | --- |
| Slack, Jira or webhook | `access.v1.MainService` has `CreateIntegration`, `GetIntegration`, `UpdateIntegration` and `SynchronizeIntegration`. Use the returned Integration reference as `integrationRef`. `ResolveIntegrationIdentity` can create or refresh a successful identity link. Use `GetPolicy` and `UpdatePolicy` in the same API to attach the delivery to its matching rule. |
| Directory provisioning | `enterprise.v1.MainService` has `CreateDirectoryProvider` and `GetDirectoryProvider`. SCIM uses `GenerateDirectoryProviderCredential` with `directoryProviderRef` and mode `BEARER`. Use **Generate token** in the console to transfer the credential directly to the provider. Pull sources use `SynchronizeDirectoryProvider`. Inspect `ListDirectoryProviderUser` and `ListDirectoryProviderGroup` for links to core resources. |
| SIEM export | Create or update a `CollectorExporter` through the Enterprise API. Read the **Enterprise** `GetClusterConfig` before `UpdateClusterConfig`. Merge exporter names into `spec.collector.pipelines` and preserve the other signals, destinations and Cluster settings. |
| Secret encryption | Use Enterprise `GetSecretStore` for `default`, then `UpdateSecretStore` for the agreed backend change. `SynchronizeSecretStore` takes `secretStoreRef`. Poll `GetSecretStore` until **this request** has a completion timestamp and `status.synchronization.state` is `SUCCESS` or `FAILED`. Follow [the rewrapping and recovery checks](secret-stores.md). |
| Device posture | Use Enterprise `CreateDeviceManager`, `GetDeviceManager` and `UpdateDeviceManager`. Inspect `status.collection.lastSuccessAt`, `managedDevices` in the same collection record, and `status.linking`. On the core Device inspect `status.binding` and `status.posture`. `spec.deviceManagers` in the Enterprise ClusterConfig orders new bindings. |

## Access review delivery

For an `access/v1` Integration named `slack-reviews`, use the names of the two Secrets
created in **Access** and the shared channel's ID.

```yaml fragment
spec:
  slack:
    botToken: {fromSecret: slack-bot}
    signingSecret: {fromSecret: slack-signing}
    channelID: <SLACK_CHANNEL_ID>
```

Merge this delivery into the intended `access/v1` Policy review step
(`spec.rules[].action.review.steps[]`). Keep the step's reviewer selectors, approval
requirement and timeout. Outcome notifications belong to the rule's `notifications` list.

```yaml fragment
surfaces:
  - destination:
      integrationRef: {apiVersion: access/v1, kind: Integration, name: slack-reviews}
      audience: SHARED
    interactionMode: INTERACTIVE
```

## Grafana Cloud exporter and pipelines

For an `enterprise/v1` CollectorExporter named `grafana-cloud`, use the base endpoint
and OTLP instance ID supplied by the stack. The password reference resolves in **Enterprise**.

```yaml fragment
spec:
  otlpHTTP:
    endpoint: https://<STACK_OTLP_HOST>/otlp
    encoding: PROTO
    auth:
      basic:
        username: "<OTLP_INSTANCE_ID>"
        password: {fromSecret: grafana-ingest}
```

In the Enterprise ClusterConfig, add this exporter to the Logs and Metrics pipelines
that should send data to Grafana. A new configuration could use these two pipelines.

```yaml fragment
spec:
  collector:
    pipelines:
      - name: grafana-logs
        type: LOGS
        exporters: [grafana-cloud]
      - name: grafana-metrics
        type: METRICS
        exporters: [grafana-cloud]
```

## SecretStore backend fields

Set one provider under `spec` on the existing `enterprise/v1` SecretStore. These are the
case-sensitive field names for the values prepared in [secret-stores.md](secret-stores.md).

| Provider | Fields |
| --- | --- |
| `hashicorpVault` | `address`, `role`, `key`, optional `namespace`, `authMount` (default `kubernetes`), `transitMount` (default `transit`), `trustedCAs` (PEM list) |
| `awsKeyManagementService` | `keyID`, `region`, optional `roleARN` (empty: AWS SDK default credentials) |
| `googleCloudKeyManagementService` | `project` (project ID), `location`, `keyRing`, `key` |
| `azureKeyVault` | `clientID`, `tenantID`, `vaultURL`, `key` |
