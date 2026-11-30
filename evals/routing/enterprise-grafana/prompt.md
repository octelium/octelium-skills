---
description: Verifies routing and authentication for an existing Grafana Cloud exporter.
tags: [routing, enterprise, otlp, grafana]
runs: 3
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

I created a Grafana Cloud exporter in the Octelium Enterprise console but Grafana Explore shows nothing. We only need logs, and Splunk must keep receiving its current feed. What should I check and change?
