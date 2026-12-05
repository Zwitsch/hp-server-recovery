# DNS service major-update recovery milestone — 2026-12-05

Sanitized summary of private validation evidence; not a public executable recovery suite or fresh-host recovery certificate. Private configurations, identifiers, network addresses, raw logs, paths and archive hashes are excluded.

## Verified gates

- AdGuard Home v0.107.80 to v1.0.1.
- Two-stage consistent backup: initial live copy, stopped checksum synchronization, restart, archive comparison and checksum verification: PASS. Backup-only interruption window 14 seconds.
- Full isolated archive restoration, original-image startup, configuration semantics, web endpoint, synthetic DNS forwarding and filtering over TCP and UDP: PASS.
- Isolated target-image migration: PASS. The schema advances from 34 to 35, and disabled per-client cache sizes serialize as `0B` instead of integer `0`. Strict recursive equality after exactly those allowed changes; client UIDs, order and all remaining fields preserved.
- Seven synthetic regression checks for the configuration comparator passed, including rejection of changed filtering settings, missing clients, unexpected schema and cache values, and unexpected data types.
- External security lookups disabled only in the disconnected synthetic test environment after authentic configuration comparison. Production security configuration preserved by the strict comparison.
- Version-bound double confirmation, push acknowledgement, expiry, failure lockout and cross-service exclusion: 35/35 updater regression tests passed, including prior application tests. Bulk updates cannot authorize major transitions.
- Production fresh verified backup, pinned image transition, DNS over TCP and UDP, web response and live configuration comparison: PASS. Service exit 0. Total execution 73 seconds, measured stop-request to verified DNS restoration 45 seconds. Post-update version and updater state checked; periodic checker enabled and active.

## Limits and recovery

The upgrade helper keeps original bind data through verification and includes automatic rollback for failures. The live failure branch was not deliberately exercised. Fresh archive restore and old-version startup were tested separately. The production web endpoint and server-side DNS checks do not substitute for manual login, per-client filtering, or every end-device and external security service test. The synthetic namespace tests prove forwarding and filtering without contacting external upstreams. The DNS fallback of every client has not been independently verified.

## Lessons

- A working HTTP endpoint is not a DNS health test. Check both transports and a known non-empty answer, plus a controlled blocked query in isolation.
- External security lookups can prevent synthetic DNS tests from completing in an intentionally disconnected namespace; do not weaken the production settings to make such tests pass.
- Verify exact-version configuration migration source rather than assume the schema remains unchanged. Normalize only individually verified, semantically equivalent values; reject other differences, including type changes.
- Docker health checks are not present for all images. Verify actual service behavior and exact pinned image identity.
- Check sudoers precedence for matching commands, not simply the final line: subsequent unrelated exact-command grants do not override the desired grant.
- Keep raw configuration, logs and backup evidence local and restricted. Publish only aggregate results. Use narrow journal filters and bounded diagnostic output for mobile SSH.
