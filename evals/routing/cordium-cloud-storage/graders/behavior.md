---
type: llm
---

PASS if the answer reads Cordium's cloud storage reference, identifies the documented 40Gi
HDD minimum and decimal MB/binary Gi difference, and checks valid requests/defaults for
Workspaces and Volumes. It separates RWO Workspace/EXCLUSIVE storage from a verified RWX class
for SHARED Volumes, and verifies snapshot API, controller, driver and restore support before
promising pre-builds/WorkspaceSnapshots. It exports and merges the existing ClusterConfig,
preserving spec.space.ownership, and keeps source/snapshot/restore drivers compatible.

FAIL if it uses 10000 MB as a valid 40Gi request, treats a provider VM backup as CSI snapshot
support, assumes --shared makes block storage RWX, or replaces the ClusterConfig with only
the storage fields.
