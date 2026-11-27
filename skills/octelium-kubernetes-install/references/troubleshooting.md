# Troubleshooting a Kubernetes installation

Start with facts, not changes:

```bash
kubectl -n default get job octelium-genesis -o wide
kubectl -n default logs job/octelium-genesis --tail=200
kubectl -n octelium get pods -o wide
kubectl -n octelium get events --sort-by=.lastTimestamp | tail -40
kubectl -n octelium describe pod <pod>
kubectl -n octelium logs <pod> --all-containers --tail=200
```

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| `Bootstrap validation error: ...` | Missing/empty storage fields or both/neither password forms | Fix the file (bootstrap.md). Nothing was installed. |
| `octops init` stays on "Waiting for Cluster installation to finish" | Genesis still running or failing | Read the Genesis job logs and pod events. Don't start a second init concurrently. |
| Genesis logs datastore connection/auth errors | Wrong host/port/TLS/credentials, NetworkPolicy, Secret not found | Test from a pod with `psql`/`valkey-cli` using the same values; check `passwordFromSecret` name/namespace/key. |
| Pods stuck `Pending` | No node with the required label, insufficient resources, or `gateway-init` taint that never clears | Check labels (`octelium.com/node-mode-*`), node capacity, Gateway Agent pods on data-plane nodes. |
| Service/Gateway pods fail with Multus/CNI errors (`network-attachment-definitions`, delegate not found) | Multus missing/unhealthy, Cilium exclusive, delegate directory mismatch, missing `bridge`/`host-local` plugins | Compare the actual binary/delegate paths with the Bootstrap and provider reference. Use non-exclusive configuration for self-managed Cilium; use the provider's supported path for managed Cilium. Diagnose existing initialization before changing installation inputs or planning recovery; do not reinstall a completed Cluster as a CNI fix. |
| `octelium-ingress-dataplane` EXTERNAL-IP `<pending>` | Missing controller, controller permissions, subnet/address quota or cloud configuration | Inspect Service events and the selected provider's controller before changing anything. Follow its cloud reference; on bare metal establish a load-balancer implementation. Wait for assignment as in install-and-verify.md. |
| AWS Service has an ingress hostname but the printed address is blank | Current address formatter reads `ip` only | Read `.status.loadBalancer.ingress[].hostname` directly for DNS; inspect the installed version's Region behavior. Do not pin a resolved NLB IP or rerun init. |
| Login: `produced zero addresses` | DNS records missing | Add `A <DOMAIN>` and `CNAME *.<DOMAIN>`. |
| Login: `x509: certificate signed by unknown authority` | Self-signed certificate still active | Install the real certificate (`cert-cluster`). |
| Login works, tunnels time out | Gateway UDP port blocked, wrong Gateway public IP, or outbound-only NAT | Verify the per-node inbound path and Bootstrap UDP ports; check `octeliumctl get gw -o yaml` `publicIPs`. Annotating a shared NAT IP does not create forwarding. Correct the node mapping and use an authorized Gateway Agent restart only if needed to refresh startup discovery. |
| Gateway Agent rejected by admission | Restricted/serverless node mode or Pod Security policy blocks host networking/privileges/host paths | Inspect the actual rejection. Fargate and ordinary Autopilot workloads cannot run this Gateway Agent; use the provider reference to choose appropriate Linux worker nodes. |
| Enterprise store pod Pending with a PVC error | Missing default class, undersized request, CSI permissions or zone mismatch | Inspect the named claim and events. Current source requests 5000Mi for each store; prepare appropriate claims before package installation (enterprise.md). |
| Front proxy: redirect loops or 404s | Proxy terminating TLS without front-proxy mode, or forwarding to the wrong port | Front proxy must forward to `octelium-ingress-dataplane.octelium.svc:8080` with `spec.ingress.frontProxy.enable: true` set at init. |
| An `octelium` namespace already exists before init | Completed or interrupted installation | Inspect the Job and initialization state. v0.50.0+ refuses a completed Cluster and can resume the same interrupted initialization; older versions wipe it. |
| `Use octops upgrade instead of init` | Current init detected an existing Cluster | Diagnose or upgrade the installed Cluster; do not delete its state to force init. |
| Bootstrap differs / storage belongs to another initialization | Inputs or datastore identity do not match the checkpoint | Restore the intended original inputs and inspect state; do not reset storage or delete the checkpoint. |

A failed first attempt does not prove that the datastores are empty. Inspect the existing
namespace, Genesis Job status/logs, datastore identity and any serving resources. Continue
diagnosing the existing Job while it is running. With matching v0.50.0+ CLI/Genesis versions
and an interrupted initialization, resume the same inputs as described in install-and-verify.md.
Older init can reset preserved database contents even with no namespace: re-run only for an
intended reset after establishing the data and backups. After a successful install, use
diagnosis or upgrade to fix the Cluster.

Community support: https://github.com/octelium/octelium/issues (include versions, the Genesis
logs with secrets redacted, and the Kubernetes distribution/CNI).
