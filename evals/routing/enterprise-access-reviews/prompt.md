---
description: Routes Slack and Jira review setup to the Enterprise console.
tags: [routing, enterprise, slack, jira]
runs: 3
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

Our Octelium Cluster already has the Enterprise console. We want requests for the production Catalog posted in a Slack channel and a separate team to review its requests by moving Jira Cloud issues. Walk me through the app settings, where the credentials go and how I can tell a real decision worked. We use the console.
