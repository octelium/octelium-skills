# Export Cluster logs and metrics

In **Enterprise → Collector Exporters → Create**, name the exporter and pick a
**Destination**. It defines the connection and credentials. **Enterprise → ClusterConfig →
Collector → Pipelines** selects which signals go to it. If editing an exporter already in
use, its pipelines will send to the changed destination when you save.

## Grafana Cloud over OTLP HTTP

1. Open the stack's **OpenTelemetry** connection details in Grafana Cloud. Copy its
   **OTLP endpoint** and **OTLP instance ID**. Create a Cloud Access Policy token for the
   stack with `logs:write`, `metrics:write`, or both according to the signals being sent.
   [Grafana Cloud OTLP connection](https://grafana.com/docs/grafana-cloud/send-data/otlp/send-data-otlp/),
   [OTLP instance ID](https://grafana.com/docs/learning-hub/intro-to-agent-observability/07-add-traces-and-metrics/31-two-instance-ids/),
   [access policy scopes](https://grafana.com/docs/grafana-cloud/platform/security-and-account-management/security-and-access/authentication-and-permissions/access-policies/).
2. Store the raw token in **Enterprise → Secrets**. Create an exporter named, for example,
   `grafana-cloud`, pick **OTLP HTTP**, paste the stack's base URL (including `/otlp`)
   into **Endpoint**, and choose **Protobuf** encoding. Under **Authentication → Method**,
   select **Basic**. Set **Username** to the OTLP instance ID and **Password** to the Secret.
   Octelium constructs the Basic authorization header.
3. Save. Follow **Route and verify** below to add your pipelines. In Grafana **Explore**,
   check the stack's Logs data source for a recent Cluster event and its Prometheus data
   source for Cluster metrics if metrics were enabled.

## OTLP HTTP and gRPC destinations

| Destination form | What to enter |
| --- | --- |
| **OTLP HTTP** | Put the provider's base URL in **Endpoint**. The exporter adds `/v1/logs` or `/v1/metrics`. If the vendor gives a complete URL for one signal, use **Per-signal URLs → Logs URL** or **Metrics URL** for that exact URL. Point the pipeline at a signal the endpoint accepts. |
| **OTLP gRPC** | Enter the vendor's gRPC **host:port** and use TLS for a hosted endpoint. A gRPC target has no HTTP signal path. For a private CA, supply its CA certificate in the TLS settings. |

The form supports **Basic**, **Bearer token**, or **API key header** authentication. Use
the Secret picker for the credential. For example, for a New Relic US account choose
**OTLP gRPC**, set **Endpoint** to `otlp.nr-data.net:4317`, choose **API key header**,
set **Header name** to `api-key` and **Header value** to the Enterprise Secret containing
the New Relic ingest license key. Use the regional endpoint from the New Relic account.
Attach a Logs or Metrics pipeline and check the signal in that account.
[New Relic OTLP endpoints and authentication](https://docs.newrelic.com/docs/opentelemetry/best-practices/opentelemetry-otlp/),
[OTLP endpoint rules](https://opentelemetry.io/docs/specs/otel/protocol/exporter/).

## Native destinations

| Destination | Prepare at the vendor | Configure in Octelium and verify |
| --- | --- | --- |
| **Splunk** | Enable HTTP Event Collector (HEC), create a token and allow the target index. Use an event index for logs or a metrics index for metrics. | Set **Endpoint** to the HEC collector URL (e.g. `https://splunk.example.com:8088/services/collector` for a self-managed HEC listener on that port). Select the **HEC token** Secret and set **Index** if overriding the token default. Use separate exporters when signals need different indexes. Check Search for the event, or the metrics index for a datapoint. [Splunk HEC exporter](https://help.splunk.com/en/splunk-observability-cloud/manage-data/splunk-distribution-of-the-opentelemetry-collector/get-started-with-the-splunk-distribution-of-the-opentelemetry-collector/collector-components/exporters/splunk-hec-exporter). |
| **Datadog** | Create an organization API key and identify the Datadog site for that organization. | Select the **API key** Secret and set **Site**, e.g. `datadoghq.eu` for the EU site. Route Logs and/or Metrics. Check Logs Explorer and Metrics Explorer for the same time window. [Datadog Collector exporter](https://docs.datadoghq.com/opentelemetry/setup/collector_exporter/). |
| **Elasticsearch** | Obtain the Elasticsearch endpoint or deployment Cloud ID. Create an API key scoped to the destination indexes or data streams. Elastic documents `create_doc` and `auto_configure` for the exporter when it creates streams. Store the returned **encoded** key in an Enterprise Secret. | Choose **Cluster URL**, **Node URLs**, or **Elastic Cloud**. Select **API key** authentication and the Secret. Set **Logs index** or **Metrics index** when using explicit targets. Verify a recent document in the intended index or data stream. [Elasticsearch exporter privileges and key format](https://www.elastic.co/docs/reference/edot-collector/components/elasticsearchexporter). |
| **Azure Monitor** | Open the target Application Insights resource in Azure and copy its connection string. Use a resource that accepts connection-string ingestion. | Select **Connection string** and the Secret containing the complete string. Attach the relevant pipelines and check telemetry in that Application Insights resource. This destination targets Application Insights. A Microsoft Sentinel custom table has a different ingestion configuration. [Application Insights connection strings](https://learn.microsoft.com/en-us/azure/azure-monitor/app/connection-strings). |
| **Logz.io** | Obtain the log shipping token for the destination account and its listener region. | Select **Shipping token**, choose the account **Region** and attach a **Logs** pipeline. Check a recent event in that Logz.io account. [Logz.io account regions and listeners](https://docs.logz.io/docs/user-guide/admin/hosting-regions/account-region/). |

## Route and verify

1. Open **Enterprise → ClusterConfig → Collector → Pipelines**. Add to the existing
   pipeline for the intended signal, or add a uniquely named pipeline, select **Logs** or
   **Metrics**, and choose the new exporter under **Collector exporters**. Keep existing
   destinations selected. Leave **Disable this pipeline** off and save.
2. To send both signals, configure one pipeline per signal. A pipeline can send to multiple
   exporters. An exporter that cannot handle its pipeline's signal is skipped. For example,
   **Logz.io** accepts logs and **Prometheus Remote Write** accepts metrics.
3. For logs, make an authorized request to a Service that records Access Logs. Find it in
   **Visibility → Access Logs** and compare the Service and timestamp with the record at
   the destination. Check a fresh metric separately for a Metrics pipeline.
4. For missing data, first check the pipeline, signal and selected exporter. Then check
   that **Disable this exporter** is off, the destination tenant and time range are correct,
   and review the Collector's component logs. For an
   authentication error, verify the Secret, region, token scope and authentication method.
   For an HTTP path error, check whether a complete signal URL was entered as the base.
