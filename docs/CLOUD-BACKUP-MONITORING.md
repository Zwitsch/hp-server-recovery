# Cloud backup monitoring contract

Local backup success does not imply successful off-site replication. A cloud backup chain must distinguish local snapshot creation, remote synchronization and monthly archive verification.

## Monitoring requirements

- Attach a systemd failure notification to each stage, including downstream cloud synchronization and monthly archive jobs.
- Include downstream services in the periodic health check and check exit status, completion freshness and excessively long running jobs. For event-triggered jobs, monitor the upstream timer rather than requiring a separate timer.
- Check the cloud quota via a read-only provider query. Warn at 80% and escalate at 90%; a failed or invalid quota query must not count as a successful check.
- Check the current monthly archive for its completion evidence and manifest. Marker presence alone is not a full integrity verification; the archive workflow must independently validate the content.
- Preserve fail-closed synchronization behavior. Never force deletion of existing backups merely to clear a quota error. Reconcile active file sizes and provider quota before deciding on cleanup.

## Acceptance checks

1. Verify the effective systemd failure handlers for all stages, without restarting an active backup.
2. Exercise the notification handler with an existing failed service or a controlled test event; confirm actual delivery.
3. Run the periodic health check while a downstream stage is failed; confirm that the failed stage, stale completion and missing archive evidence are detected and delivered.
4. After a successful retry, verify the remote synchronization, monthly archive completion and a healthy monitoring result.

## Collection lessons

Use `systemctl show` with explicitly selected properties instead of dumping full units or environments. Query quota with `rclone about <remote>: --json` and logical directory sizes with `rclone size <remote>:<path> --json`. Provider quota can differ from visible file sizes; the difference is not proof of trash or file versions. Keep log excerpts bounded and redact identifiers, URLs and credentials. Do not publish production paths, account identifiers, quotas, live failure states or notification secrets.

This document describes monitoring design and acceptance criteria, not a production deployment package or a certification of a specific backup.

## Verified snapshot rotation

Replacing a timestamped tree with a mirror sync can fill provider trash with entire prior snapshots. To limit that growth, copy the new snapshot under a shared lock and compare the complete file inventories by relative path, byte count and BLAKE3. Require agreement between both clients on directory identity. Stop on unexpected entries, missing hashes, changed identities or more than one previous snapshot.

Only the strictly older snapshot is eligible for permanent removal. Recheck both identities immediately before removal and verify the resulting listing. The final operation is path-based, so exclude concurrent external writers. Never empty account-wide trash. A read-only audit verifies current data but cannot certify permanent removal. On the first scheduled rotation, confirm the new snapshot, removal of the prior directory, downstream archive success and quota behavior.
