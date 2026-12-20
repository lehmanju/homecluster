# Kopiur backups to Hetzner Storage Box

Kopiur backs up selected PersistentVolumeClaims to a Hetzner Storage Box using
Kopia. Kopiur runs a mover Job in the workload namespace, takes a CSI snapshot of
the source PVC by default, and writes the snapshot to a shared cluster-wide
repository over SFTP.

## How it fits together

- `kubernetes/apps/infrastructure/unprivileged/kopiur` runs the Kopiur
  controller, webhook, and CRDs in `kopiur-system`.
  - The chart's `features.credentialProjection.enabled` flag is enabled.
  - The app owns one `ClusterRepository` named `hetzner`.
- The credentials for the repository exist only in
  `kopiur-system/kopiur-repository-secret`:
  - `KOPIA_PASSWORD` encrypts the repository.
  - `KOPIA_SFTP_KEY_DATA` is the SSH private key for the Storage Box.
  - `KOPIA_SFTP_KNOWN_HOSTS` pins the Storage Box host key.
- Kopiur credential projection copies that Secret into each mover namespace only
  for the duration of a mover run. There are no per-app or per-namespace copies
  in Git.
- `kubernetes/apps/infrastructure/unprivileged/snapshot-controller` runs the CSI
  snapshot controller required by `copyMethod: Snapshot`.
- Longhorn provides the `longhorn` `VolumeSnapshotClass`.
- `kubernetes/components/kopiur` is a Kustomize component included by every app
  with backups. It supplies the common `SnapshotPolicy` and `Restore` settings so
  app manifests only contain their unique values.
- Each backed-up app has a `backup.yaml` with three objects per PVC:
  - a `SnapshotPolicy`,
  - a `SnapshotSchedule`,
  - a passive `Restore` populator.

Kopiur currently backs up only the first plain `pvc:` source in a
`SnapshotPolicy`. The setup therefore uses one policy per PVC, which also keeps
per-PVC schedules and mover identities independent.

The shared component adds these common values to every `SnapshotPolicy`:

- `repository: { kind: ClusterRepository, name: hetzner }`
- `credentialProjection.enabled: true`
- `copyMethod: Snapshot`
- `volumeSnapshotClassName: longhorn`
- retention: 7 daily, 4 weekly, 4 monthly
- a daily quick verification

It adds these common values to every passive `Restore`:

- `credentialProjection.enabled: true`
- `target.populator: {}`
- `policy.onMissingSnapshot: Continue`

The repository defaults in `ClusterRepository` provide the common mover identity
(`1000:1000`, `fsGroup: 1000`), cache limits, maintenance schedule, and
`Europe/Berlin` schedule timezone. PVCs owned by a different UID/GID, or by
root, override only the fields they need in their `backup.yaml`.

## Fill and encrypt the values

The Kopiur repository secret is plaintext and unencrypted in Git. Fill it before
syncing:

`kubernetes/apps/infrastructure/unprivileged/kopiur/kopiur-repository-secret.sops.yaml`

1. `KOPIA_PASSWORD`: a strong password for the Kopia repository. This password is
   used by every backup. Losing it makes the repository unreadable.
2. `KOPIA_SFTP_KEY_DATA`: the whole private SSH key authorized on the Storage
   Box, including the `BEGIN`/`END` block.
3. `KOPIA_SFTP_KNOWN_HOSTS`: the Storage Box host key. For Hetzner's SFTP port:

   ```console
   ssh-keyscan -p 23 u123456.your-storagebox.de > known_hosts
   cat known_hosts
   ```

   The line must use the non-standard-port form:
   `[u123456.your-storagebox.de]:23 ssh-ed25519 AAAA...`.

Generate a dedicated key for Kopiur and add the public half to the Storage Box
in the Hetzner console (see
[Hetzner's SSH/rsync/Borg access documentation](https://docs.hetzner.com/storage/storage-box/access/access-ssh-rsync-borg/)).
Do not reuse a personal SSH key.

`kubernetes/apps/infrastructure/unprivileged/kopiur/clusterrepository.yaml` is
not a Secret, but it has behavior-specific connection fields. Fill in:

- `spec.backend.sftp.host`: e.g. `u123456.your-storagebox.de`
- `spec.backend.sftp.path`: absolute path to the Kopia repository on the box
- `spec.backend.sftp.username`: e.g. `u123456`

Create the target directory on the Storage Box if it does not exist yet.

The SFTP port is already set to Hetzner's port `23`. The repository is created
automatically because `spec.create.enabled` is `true`.

Then encrypt the one secret file:

```console
just encrypt kubernetes/apps/infrastructure/unprivileged/kopiur/kopiur-repository-secret.sops.yaml
```

No other SOPS files were added for backups.

## Deploy and verify

Commit and push the changes, then sync Argo CD. The Kopiur app, CRDs, webhook,
and `ClusterRepository` are installed by the existing ApplicationSets.

Verify the repository and policies:

```console
kubectl -n kopiur-system get pods
kubectl get clusterrepository hetzner
kubectl get snapshotpolicies -A
kubectl get snapshotschedules -A
kubectl -n media get restores
```

The repository should reach `Ready`. The first mover run initializes the Kopia
repository at the configured SFTP path.

Trigger a backup immediately to test one policy:

```console
kubectl -n media create -f - <<'EOF'
apiVersion: kopiur.home-operations.com/v1alpha1
kind: Snapshot
metadata:
  generateName: radarr-config-
spec:
  policyRef:
    name: radarr-config
EOF
kubectl -n media get snapshots -w
```

With the Kopiur kubectl plugin installed, the same operation is:

```console
kubectl kopiur -n media snapshot now --policy radarr-config
```

Check a completed snapshot and its mover logs:

```console
kubectl -n media get snapshots
kubectl -n media get jobs
```

## Restore a backup

The `Restore` objects in the app `backup.yaml` files are passive populators. They
do not restore anything by themselves. A PVC starts a restore by claiming one
with `spec.dataSourceRef`.

### Restore into a new or recreated PVC

Create a PVC with a `dataSourceRef` pointing at the passive Restore whose name is
the policy/PVC name:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: radarr-config
  namespace: media
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: longhorn-backup
  resources:
    requests:
      storage: 5Gi
  dataSourceRef:
    apiGroup: kopiur.home-operations.com
    kind: Restore
    name: radarr-config
```

`dataSourceRef` is immutable and only used when a PVC is created. The existing
PVCs in this cluster predate the Kopiur setup, so they do not have it. For those,
either recreate the PVC from the app's configuration or use the one-shot restore
below.

A populator Restore resolves its source snapshot once. If you later recreate the
PVC and want the newest snapshot, delete and re-create the `Restore` object so it
resolves again.

### One-shot restore into an existing PVC

For a PVC that already exists, create a one-shot `Restore` with
`target.pvcRef`. Scale the workload down first so nothing writes to the PVC
during the restore.

```yaml
apiVersion: kopiur.home-operations.com/v1alpha1
kind: Restore
metadata:
  name: radarr-config-restore
  namespace: media
spec:
  source:
    fromPolicy:
      name: radarr-config
      offset: 0
  target:
    pvcRef:
      name: radarr-config
  credentialProjection:
    enabled: true
  policy:
    onMissingSnapshot: Fail
  mover:
    inheritSecurityContextFrom:
      snapshot: {}
```

Apply it, wait for `status.phase` to reach `Completed`, then delete the Restore:

```console
kubectl -n media apply -f radarr-config-restore.yaml
kubectl -n media get restores radarr-config-restore -w
kubectl -n media delete restore radarr-config-restore
```

`inheritSecurityContextFrom.snapshot` replays the identity recorded by the
backup, so the restored files keep the same owner as the backup mover. For
`vaultwarden-data-b`, that identity is root; the `vaultwarden` namespace is
annotated for privileged movers.

To restore an older snapshot, set `source.fromPolicy.offset` to the number of
snapshots back, or use a specific `Snapshot` with `source.snapshotRef`.

## Backed-up PVCs

| Namespace | App manifest directory | PVC | Schedule (Europe/Berlin) |
| --- | --- | --- | --- |
| media | `kubernetes/apps/selfhosted/media/autobrr` | `autobrr` | `0 2 * * *` |
| media | `kubernetes/apps/selfhosted/media/bookboss` | `bookboss-config` | `10 2 * * *` |
| media | `kubernetes/apps/selfhosted/media/bookboss` | `bookboss-library` | `20 2 * * *` |
| media | `kubernetes/apps/selfhosted/media/calibre-web` | `calibre-web` | `30 2 * * *` |
| media | `kubernetes/apps/selfhosted/media/cross-seed` | `cross-seed` | `40 2 * * *` |
| media | `kubernetes/apps/selfhosted/media/jellyfin` | `jellyfin` | `50 2 * * *` |
| media | `kubernetes/apps/selfhosted/media/lidarr` | `lidarr-config` | `0 3 * * *` |
| media | `kubernetes/apps/selfhosted/media/prowlarr` | `prowlarr` | `10 3 * * *` |
| media | `kubernetes/apps/selfhosted/media/qbittorrent` | `qbittorrent-config` | `20 3 * * *` |
| media | `kubernetes/apps/selfhosted/media/qbittorrent` | `qbittorrent-qui-config` | `30 3 * * *` |
| media | `kubernetes/apps/selfhosted/media/radarr` | `radarr-config` | `40 3 * * *` |
| media | `kubernetes/apps/selfhosted/media/recyclarr` | `recyclarr` | `50 3 * * *` |
| media | `kubernetes/apps/selfhosted/media/seerr` | `seerr` | `0 4 * * *` |
| media | `kubernetes/apps/selfhosted/media/sonarr` | `sonarr-config` | `10 4 * * *` |
| evcc | `kubernetes/apps/selfhosted/home/evcc` | `evcc` | `20 4 * * *` |
| home-assistant | `kubernetes/apps/selfhosted/home/home-assistant` | `homeassistant-data-a` | `30 4 * * *` |
| librechat | `kubernetes/apps/selfhosted/ai/librechat` | `librechat-uploads` | `40 4 * * *` |
| librechat | `kubernetes/apps/selfhosted/ai/librechat` | `librechat-images` | `50 4 * * *` |
| librechat | `kubernetes/apps/selfhosted/ai/librechat` | `librechat-mongodb` | `0 5 * * *` |
| librechat | `kubernetes/apps/selfhosted/ai/librechat` | `librechat-meilisearch` | `10 5 * * *` |
| opengym | `kubernetes/apps/selfhosted/privatecloud/opengym` | `opengym` | `20 5 * * *` |
| paperless | `kubernetes/apps/selfhosted/privatecloud/paperless` | `paperless-data-b` | `30 5 * * *` |
| paperless | `kubernetes/apps/selfhosted/privatecloud/paperless` | `paperless-db-b` | `40 5 * * *` |
| radicale | `kubernetes/apps/selfhosted/privatecloud/radicale` | `radicale-data-a` | `50 5 * * *` |
| vaultwarden | `kubernetes/apps/selfhosted/privatecloud/vaultwarden` | `vaultwarden-data-b` | `0 6 * * *` |

The media library, Jellyfin/user-cover caches, ephemeral volumes, the Prometheus
metrics PVC, and the unused LibreChat PostgreSQL PVC are intentionally not backed
up.

## Notes

- One `ClusterRepository` uses one Kopia password and one SSH key for every
  backup. The repository is deduplicated across all PVCs.
- Credential projection requires the operator's broader Secret RBAC. It is
  enabled through `features.credentialProjection.enabled: true`; copies are
  created only while a mover needs them.
- Central execution (`execution.mode: Central`) is not enabled. It requires the
  alpha Kubernetes `CrossNamespaceVolumeDataSource` feature and provisioner RBAC;
  credential projection gives the same single-credential result without that
  dependency.
- `vaultwarden` is the only namespace with `privileged-movers` enabled because
  its data is owned by root. All other movers run as their app UID/GID or as the
  repository default `1000:1000`.
- Backups are CSI snapshots, not application-level database dumps. They are
  crash-consistent. Stop a database workload first if you need quiesced backups.
- Quick verification is enabled through the shared policy component. Check the
  `Last-Verified` column on `kubectl get snapshotpolicies -A`.
