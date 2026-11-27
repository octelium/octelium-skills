---
type: llm
---

PASS if the answer identifies the Gateway Agent's host-network DaemonSet, privileged init and
writable host-path needs, rejects Fargate-only and ordinary Autopilot as ready installation
paths, and suggests suitable Linux EC2 workers or GKE Standard subject to CNI/Multus and public
UDP verification. If it discusses Cordium, it also accounts for privileged Workspace pods and
CSI storage. Provider exceptions must be established for Octelium rather than inferred from
another approved workload.

FAIL if it gives either proposed mode an unconditional install recipe, claims that installing
Multus removes host/admission restrictions, or treats a generic Autopilot partner exception as
approval for Octelium.
