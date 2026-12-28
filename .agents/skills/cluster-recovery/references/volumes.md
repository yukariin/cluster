# Volume and SQLite recovery

Current storage reference:

- [Ceph to miroir migration and retirement record](../../../../docs/migration/ceph-to-miroir.md)

Historical references:

- [Volsync to Kopiur migration](../../../../docs/migration/volsync-to-kopiur.md)
- [RBD/ext4 corruption incident](../../../../docs/incidents/ext4-directory-checksum-corruption.md)
- [Three-node Ceph migration](../../../../docs/migration/3-node-ceph.md)

## Snapshot selection and PVCs

Inspect `kubernetes/components/kopiur`, the app's substitutions, and current
SnapshotPolicy and Restore status. The component defaults to the `miroir-snap`
CSI snapshot class, `miroir-local` for backup staging, and `miroir-replicated`
for application claims. Check the source claim's StorageClass and the policy's
effective snapshot and staging classes. Preserve the repository identity and
`sourcePathOverride: /data` to keep the existing snapshot lineage.

`Restore.spec.policy.onMissingSnapshot: Continue` can populate an empty volume
when no matching snapshot exists. For an explicit recovery, use `Fail` and
select the intended snapshot. Check `status.resolved.resolution` and
`status.resolved.kopiaSnapshotID` even when the Restore is `Completed`.

Populator Restores pin their source resolution at admission. An existing
Restore with `offset: 0` can still point to an older snapshot or have
`NoSnapshot` pinned. Plan a fresh Restore and target claim together and leave
the source claim available for verification or rollback.

Inspect the live PVC and the controller that reconciles it before changing
`dataSourceRef` or `storageClassName`. Use a new claim for a different restore
source or storage class. For a capacity-only change, check whether the existing
claim can be expanded in place. Both miroir classes use `WaitForFirstConsumer`.
If a scratch claim is waiting for a consumer, use a controlled pod before
starting the application writer.

## Ownership

The recorded Kopiur 0.9.0 restore preserved snapshot file ownership/modes.
Mover `fsGroup` affected the mount root; it did not rewrite all restored files.
Check both the volume root and representative restored files before diagnosing
permissions. The current component supplies app-specific mover user, group, and
pod `fsGroup`; inspect overrides and repository moverDefaults too.

## SQLite consistency

The older hostpath migration captured live SQLite files without an atomic
snapshot and restored malformed databases. Distinguish that failure from the
separate RBD directory-metadata incident in the canonical document.

For live SQLite, choose a database-native online backup, application quiescing,
or a verified atomic snapshot covering the database and WAL together. A loose
file copy or checkpoint alone is not a consistency guarantee while writers run.
When relying on CSI, confirm the policy uses `copyMethod: Snapshot` and that
the miroir snapshot covers the database and WAL together. Check integrity on a
disposable restored copy and then verify the application's data. Keep the source
copy available for recovery.
