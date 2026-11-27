---
description: Plans Cordium storage by CSI capability, capacity and access mode.
tags: [routing, cordium, vultr]
runs: 3
max_turns: 15
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

We're adding Cordium to an existing Octelium Cluster on VKE. The default StorageClass is
vultr-block-storage-hdd. We want prebuilt templates, WorkspaceSnapshots and a shared cache
mounted by several Workspaces. Can we keep the default 10000 MB Volume size and use the one
class for everything? Plan the ClusterConfig changes while preserving our ownership rules.
