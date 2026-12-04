# Application-aware major-update recovery milestone — 2026-12-04

This document summarizes a private operational validation of a media-server major upgrade. It is not a public executable test suite, a general authorization for major upgrades, or a fresh-host recovery certificate. Production paths, machine identities, archive hashes, credentials, raw logs and privilege configuration are intentionally omitted.

## Recovery evidence

| Gate | Result |
| --- | --- |
| Consistent application backup with stopped application | PASS |
| Archive checksum and SQLite integrity verification | PASS |
| Isolated restore and application startup on the original release | PASS |
| Isolated major-version migration and migrated SQLite integrity | PASS |
| Offline confirmation-policy regression tests | 17/17 PASS |
| Live first-trigger warning and positive notification API response | PASS |
| Second explicit confirmation and fresh verified backup | PASS |
| Production migration, expected image identity and application health | PASS |
| Post-update version/status reconciliation and lock release | PASS |

## Operational safety contract

- A major upgrade is distinct from a routine update and excluded from bulk update execution.
- The first individual request produces a warning; a second individual request is accepted only after successful notification API confirmation and within a bounded time window for the same source and target release.
- Missing, stale or inconsistent version evidence and uncertified transitions fail closed.
- The privileged execution boundary is a dedicated application-specific service, not a generic update command.
- A fresh consistent backup is verified immediately before the production migration. Rollback must restore the pre-migration application data before restarting the original image; merely reverting the image or environment is insufficient.
- An initial execution attempt failed at the authorization boundary before the application was changed. Rule precedence was corrected and the subsequent confirmed execution succeeded.

## Limits

The isolated restore and migration tests and successful production upgrade are distinct evidence. The automatic rollback branch has not been exercised by deliberately failing the production upgrade. Application health and GPU-device accessibility passed; actual media playback and hardware transcoding still require functional verification. This certification applies only to the tested release transition, not to arbitrary future versions or other applications. The private evidence does not change the repository's existing fresh-installed-host recovery acceptance criteria.

## Engineering lessons

Use bounded, filtered diagnostic output. Distinguish notification submission from API acceptance, image identity from a mutable tag, and service inactivity from proof of successful execution. Validate effective privilege-rule precedence; a syntactically valid rule and command listing alone do not prove non-interactive execution. A timed-out CLI read is not evidence that an object is absent. Read-only persisted state may be useful for diagnostics, but it is a snapshot rather than a live authoritative query. Preserve complete pre-change versions and verify replacements before activating the new checker.
