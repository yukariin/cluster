# Retrospective: move Talos CRI storage off the OS disk

**Status:** completed 2026-12-13 with Talos v1.14.8 and Kubernetes v1.37.4.
Nodes were rebuilt one at a time in the order `flandre`, `remilia`, `sakuya`.
This records the migration that was performed; device selectors and reset
details must be checked against the live node before any future rebuild.

## Why

Repeated etcd and Kubernetes API latency/errors were observed during application
startup and image upgrades. Large image pulls, including Litellm and AudioMuse
updates, were a recurring correlate. The OS drives are consumer, DRAM-less SSDs
and had been about 50–53% full.

Each node has only two NVMe slots: one 2242 slot and one 2280 slot. The 2242
slot holds the system disk. Suitable enterprise-grade or DRAM-equipped consumer
2242 replacements are scarce, so replacing the OS disk with a drive more
capable of handling concurrent etcd and CRI writes was not a practical option.

The initial hypothesis was that large image writes were exhausting or slowing
the drives' SLC cache, with those writes contending with etcd WAL writes on the
same physical disk. A later image-pull experiment still produced etcd spikes
with `/var` around 17% full. That weakens fullness-driven SLC-cache exhaustion as
the main explanation. The evidence points more broadly to a storage-path latency
problem under concurrent CRI and etcd I/O, but does not isolate the SSD from its
controller, firmware, or software-level I/O behavior. No controlled
before/after disk benchmark was run. The WAL fsync p99 query also did not
consistently show large spikes, so that histogram alone did not capture every
reported stall.

The migration gives containerd's image content and snapshots a dedicated Talos
`CRI` volume on each node's data NVMe. The OS disk continues to hold Talos system
state and etcd. `CRI` and `r-miroir` occupy separate partitions on the same data
NVMe, so they still share that drive's throughput and failure domain.

## Layout and configuration

Each per-node Talos overlay defines `VolumeConfig` `CRI`, selected from that
node's non-system data disk, with a configured size range of 100–250 GiB. The
live volume is about 250 GiB on each node. The separate `r-miroir` raw volume
remains on the data disk with a 640 GiB minimum and `grow: true`.

The shared kubelet configuration also has image GC thresholds of 65%/50%, a
48-hour maximum image age, up to two parallel image pulls, and serialization
disabled. These settings manage image retention and pull concurrency; they are
separate from placing CRI on another volume. The current configuration is in
the [shared Talos template](../../talos/machineconfig.yaml.j2) and
[per-node overlays](../../talos/nodes/).

`STATE`, `EPHEMERAL` and `ETCD` were not moved. Rebuilding a node required a
Talos reset that wiped those system volumes and the old data-disk contents,
while preserving the boot/EFI partition. The reset was done serially so the
other control-plane members and storage replicas remained available.

## Migration execution

Before each rebuild, the node's workload and storage dependencies were checked.
For the final `sakuya` rebuild, PostgreSQL was promoted to `postgres-2` on
`flandre`; the replacement `postgres-1` was created on `remilia` and verified
streaming before the maintenance was considered complete.

The `sakuya` data disk held five single-copy application claims. Their data was
archived before the reset, then restored to newly provisioned claims after the
node and Miroir volumes returned. Archive checksums and full tar comparisons
passed for Forgejo Runner, Autotagger, Navidrome, Tidarr processing and Gatus.
Other Miroir data was recovered from its surviving replicas.

One Grafana replica could not use its deleted original restore snapshot. Its
healthy copy on `flandre` remained `UpToDate`; the rebuilt empty `sakuya` replica
was marked for full synchronization and resynced from that copy. The live
Grafana Miroir volume retains `fullSync: true` on the `sakuya` replica.

## Results and evidence

At completion, all three nodes were Ready and all 42 Miroir volumes were Ready.
The etcd members were healthy and within three applied Raft entries at the final
check. The PostgreSQL cluster was healthy with
`postgres-2` primary and `postgres-1` streaming asynchronously. The five
preserved workloads were running with their HelmReleases resumed.

A cold pull of Autotagger's image provided a useful post-migration observation.
Its compressed image was about 1.52 GiB, including a 1.19 GiB layer. No node
had the image in its Spegel cache, so the pull came from GHCR.
During the pull, the maximum p99 over a 30-minute window on `sakuya`
was about 7.9 ms for etcd WAL fsync and 6.7 ms for backend commit. The node had
no disk pressure and etcd remained caught up.

No migration helper pods, unbound PVs, Kubernetes VolumeSnapshots,
VolumeGroupSnapshots or Miroir snapshots/groups remained. The regular Kopiur
backup history was untouched.
