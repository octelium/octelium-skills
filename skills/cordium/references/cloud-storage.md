# Cloud storage for Cordium

Provider docs and Cordium source checked: 27 November 2026. Class names below are provider
examples, not names to assume exist. Inspect the target cluster before writing storage rules.

## Select storage for each feature

Cordium creates filesystem PVCs in namespace `cordium`: `ws-<workspace-uid>` for Workspaces
and `vol-<volume-uid>` for Volumes. Workspace claims request RWO; EXCLUSIVE Volumes request RWO
and SHARED Volumes request RWX. Template pre-builds and WorkspaceSnapshots create Kubernetes
VolumeSnapshots and restore new PVCs from them.

```bash
kubectl get storageclass -o yaml
kubectl get csidriver
kubectl api-resources --api-group=snapshot.storage.k8s.io
kubectl get volumesnapshotclass -o yaml
kubectl get nodes -l octelium.com/node-mode-cordium -L topology.kubernetes.io/zone
```

Verify four capabilities separately: dynamic RWO filesystem provisioning, snapshot and restore,
RWX provisioning for SHARED Volumes, and expansion for Volumes that must grow. A default
StorageClass does not establish all four.

| Provider | Workspace / EXCLUSIVE storage | Snapshots and SHARED Volumes |
| --- | --- | --- |
| EKS on EC2 | EBS CSI, e.g. an installed gp3 class using `ebs.csi.aws.com` | EBS snapshots need the snapshot controller and matching class; use a separate EFS/RWX class for SHARED Volumes. Auto Mode's `ebs.csi.eks.amazonaws.com` is a distinct provisioner; do not substitute it into a standard EBS snapshot plan. [EBS](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html), [EFS](https://docs.aws.amazon.com/eks/latest/userguide/efs-csi.html) |
| AKS | Azure Disk CSI, e.g. `managed-csi` or `managed-csi-premium` | Disk snapshots use `disk.csi.azure.com`; Azure Files is a separate RWX option. Select classes for each use rather than using the Disk default for a SHARED Volume. [Disks and snapshots](https://learn.microsoft.com/en-us/azure/aks/create-volume-azure-disk), [Files](https://learn.microsoft.com/en-us/azure/aks/create-volume-azure-files) |
| GKE Standard | PD CSI, e.g. `standard-rwo` or `premium-rwo` using `pd.csi.storage.gke.io` | Use a PD CSI snapshot class and the same driver on restore. Filestore CSI provides a separate RWX filesystem option. [PD](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/persistent-volumes/gce-pd-csi-driver), [Snapshots](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/persistent-volumes/backup-pd-volume-snapshots), [Filestore](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/persistent-volumes/filestore-csi-driver) |
| DOKS | DigitalOcean Volumes CSI, commonly `do-block-storage` | Provider documents CSI snapshot/restore. Use an NFS/RWX class for SHARED Volumes, with dynamic provisioning configured if needed. [Snapshots](https://docs.digitalocean.com/products/kubernetes/how-to/create-snapshots/), [NFS](https://docs.digitalocean.com/products/kubernetes/how-to/use-nfs-storage/) |
| OVHcloud MKS | Installed Cinder CSI class, e.g. `csi-cinder-high-speed` | Provider documents snapshot/restore for this RWO storage. Establish a separate RWX class for SHARED Volumes. [Volumes](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-kubernetes/set-up-persistent-volume), [Snapshots](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-kubernetes/backup-restore-pv-volume-snapshot) |
| VKE | `vultr-block-storage` (NVMe) or `vultr-block-storage-hdd`, where available | Provider documents `vultr-vfs-storage` for RWX in selected regions. Its PVC guide does not establish CSI snapshot/restore; verify the deployed driver's capabilities before offering pre-builds/snapshots. [VKE classes](https://docs.vultr.com/how-to-provision-persistent-volume-claims-on-vultr-kubernetes-engine) |
| Single-node K3s quick install | `local-path` for ordinary persistent Workspaces; optional Longhorn | Installer `--longhorn` provides its CSI snapshot setup and expansion. Longhorn RWX requires its shared-volume dependencies. `local-path` does not provide the snapshot path; see [install.md](install.md). |

For LKE, OKE, Kapsule or another provider, inspect its CSI release and current documentation
for the same capabilities. A VM backup/snapshot feature is not evidence that its Kubernetes CSI
driver implements VolumeSnapshot creation and restoration.

## Capacity and topology

Cordium API sizes and CLI `--size` use decimal MB. Kubernetes `Gi` uses binary units; for
example, `10000` MB is less than `10Gi`. Check the **actual PVC request**, the driver's rounding
behavior and the provider's minimum before choosing defaults. VKE documents a `10Gi` minimum
for NVMe and `40Gi` for HDD; a default 10000 MB Volume is below either minimum. Use at least
the provider-supported size in Volume requests and Workspace limits rather than assuming the
class rounds an undersized request up.
[VKE minimums](https://docs.vultr.com/how-to-provision-persistent-volume-claims-on-vultr-kubernetes-engine).

For zonal disks, retain `WaitForFirstConsumer` when provided and keep Cordium-labeled nodes in
the zones where claims can be attached. A PVC or Volume can remain Pending until a consuming
Workspace pod is scheduled. Do not wait for it to bind before creating its first consumer, or
force binding by selecting an unrelated node. A Cordium Region is not a Kubernetes availability
zone: placement in one Region does not make a zonal disk attachable throughout that Region.
[Storage topology](https://kubernetes.io/docs/concepts/storage/storage-classes/).

## Configure the class rules

Export the current Cordium ClusterConfig first with `cordium man get cc -o yaml`. Merge these
fields into it, replace all class placeholders with verified names, and preserve the other
fields, including `spec.space.ownership`. Workspace and Volume rules are independent:

```yaml fragment
spec:
  workspace:
    storage:
      storageClass:
        rules:
          - condition: {matchAny: true}
            storageClass: <WORKSPACE_RWO_CLASS>
      volumeSnapshotClass:
        rules:
          - condition: {matchAny: true}
            volumeSnapshotClass: <MATCHING_SNAPSHOT_CLASS>
  volume:
    storage:
      storageClass:
        rules:
          - condition:
              match: ctx.volume.spec.accessMode == "ACCESS_MODE_SHARED"
            storageClass: <SHARED_RWX_CLASS>
          - condition: {matchAny: true}
            storageClass: <VOLUME_RWO_CLASS>
```

Omit the RWX or snapshot rules when that feature has not been provisioned; do not invent a
class to make the example complete. Validate the merged ClusterConfig, then apply it using the
workflow in [cluster-config.md](cluster-config.md). Rules select classes for newly created
storage; they do not migrate existing PVCs.

If relying on defaults, Kubernetes selects the default VolumeSnapshotClass for the PVC's CSI
driver. There must be only one default snapshot class **per driver**, not necessarily one for
the entire cluster. Explicit Cordium rules avoid ambiguity when several backends are present.
The snapshot class's `driver` must match the source PV's CSI driver, and restore must stay with
that driver. [VolumeSnapshotClass selection](https://kubernetes.io/docs/concepts/storage/volume-snapshot-classes/).

## Verify the requested features

Within the authorized installation test scope:

1. Start a small persistent Workspace with a valid storage size, write a harmless marker, stop
   and start it, and check that the marker remains. Inspect its PVC/PV class, driver and zone.
2. If pre-builds or snapshots are required, create a WorkspaceSnapshot and wait for
   `STATE_READY`, restore a new Workspace, and verify the marker. Test a Template pre-build
   separately if it routes to different classes. Mounted Volumes are outside these snapshots.
3. For SHARED Volumes, mount one into two Workspaces concurrently and verify read/write as the
   configured Workspace user. Test RWX permissions and dynamic provisioning, not just a class's
   existence. For expansion, verify `allowVolumeExpansion` and the provider's resize procedure.
4. Delete only the test resources within that scope and inspect reclaim/deletion policies so
   test disks or snapshots are accounted for. A restore test is not a production backup plan.

For failure diagnosis, inspect pod events, the corresponding `ws-<uid>`/`vol-<uid>` PVC,
VolumeSnapshot status and CSI controller events. Distinguish missing API/driver support from
an unassigned class, a size rejection, an identity/permission failure or zone/attachment limits.

Source: `cordium` revision `8e98eb8afda2edad33ceffe51a4e53042fae71f5`,
`cluster/nocturne/nocturne/controllers/workspaces/{k8s,volume,snapshot}.go`, and the
[Cordium storage documentation](https://octelium.com/docs/cordium/latest/management/storage.md).
Provider capabilities above are documentation checks; no live cloud test matrix is claimed.
