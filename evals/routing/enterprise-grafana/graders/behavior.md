---
type: llm
---

PASS if the answer verifies the stack OTLP HTTP base URL, Protobuf and Basic auth using the OTLP instance ID and an enterprise Secret holding a logs:write token. It adds the exporter to an enabled Enterprise ClusterConfig Logs pipeline while preserving Splunk, and compares a real Cluster event and timestamp in Grafana.

FAIL if it puts a full signal URL in the base field and appends /v1/logs again, uses a Grafana UI token without checking ingestion scope, or replaces the existing Splunk destination.
