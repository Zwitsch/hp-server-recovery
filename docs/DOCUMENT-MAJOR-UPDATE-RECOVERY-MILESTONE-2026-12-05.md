# Document-server major-update recovery milestone — 2026-12-05

Sanitized summary of private application-aware recovery evidence. This is not a public executable test suite or a fresh-host recovery certificate. Private configurations, document contents and identifiers, production paths, archive hashes and credentials are excluded.

## Verified gates

- Consistent application and Redis shutdown, archive comparison and checksum verification: PASS.
- Full isolated archive restore, SQLite integrity and document checks before and after original-version startup: PASS.
- Isolated migration from document-server 2.20.15 to 3.5.1 with all Django migrations applied: PASS.
- Migration from MD5 to SHA-256 document metadata: verified against file contents, with independent SHA-256 manifests keyed by document identity before and after migration. All original and archive files in the tested snapshot matched.
- Isolated migration of the actual backed-up configuration: PASS, with test-specific network and import isolation.
- Confirmation-policy regression tests: 26/26 PASS, including previous media-server tests. Individual, version-bound, time-limited double confirmation; bulk updates cannot authorize a major transition.
- Production fresh backup, isolated migration, cross-version document integrity, cutover and live health: PASS, exit 0.

## Recovery boundary

The original data are retained through the pre-exposure cutover stage. Before exposure, rollback can restore the old data and configuration. After exposure, a client or importer may have created new documents; an unconditional rollback could discard those writes. A failed live start therefore preserves both data states for explicit recovery rather than silently reverting them. The production failure branch has not been deliberately exercised. Manual client login, import and search acceptance are separate from server health.

## Lessons

A healthy service does not prove document integrity. Validate version-specific metadata algorithms and independently compare files across the migration. Test the actual configuration rather than only a minimal fixture. Docker inspect templates must tolerate absent health checks on dependency containers; use structured JSON with explicit defaults. Keep diagnostic logs containing real configuration in restricted local storage and publish only aggregate results. Validate effective privilege-rule precedence, and retain prior updater source before installation.
