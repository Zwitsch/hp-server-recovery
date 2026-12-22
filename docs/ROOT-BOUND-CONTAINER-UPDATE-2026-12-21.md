# Root-bound container update workflow (engineering milestone, 2026-12-21)

This is a sanitized design note for the recovery project's application-lifecycle work. It does not contain production host identities, private paths, credentials, application version inventories, security-rule contents or production backups.

## Problem and boundary

An automation account with unrestricted Docker socket access, arbitrary privileged shell commands, or write access to Compose control files can defeat the intended host security boundary. Restricting only the container-facing web interface is not enough. Preserve the existing automation triggers and signals while separating authority from orchestration.

## Design

1. A privileged release checker obtains upstream release metadata and publishes an atomic, root-owned per-application approval record. The record binds application identity, installed and candidate versions, update classification, check time and expiry. Failed checks withdraw approval; stale, malformed, downgrade and non-certified major candidates are not actionable.
2. The automation adapter reads the approval and invokes only a fixed systemd service for a known stack. No caller-supplied shell program, path, image repository or environment-variable name reaches the privileged worker.
3. The worker independently validates approval and live image identity. A reviewed Compose-file manifest binds the executable configuration. Parent directories and configuration files must be trusted, regular and appropriately protected; symlinks, alternate hardlinks and non-owner writes are refused. Environment files are private.
4. Acquire a common exclusive lock across minor and certified major workflows. Save the original version configuration and establish a persistent incomplete-transaction marker before mutation. Change exactly the declared version variable and verify that the resolved configuration has no other unexpected change.
5. Pull only the approved application images. Recreate only the designated services, with no new build, implicit pull or dependency recreation. Verify exact image IDs, running state and available health checks; use application-specific functional probes when applicable.
6. On failure, restore the previous environment and image binding and verify the rollback. If rollback cannot be proved, retain the marker and backup and refuse subsequent automated updates. Version/configuration rollback is not a database or file-data restore.
7. The adapter consumes a fresh structured root result, updates the existing UI states and notifications, and reconciles worker status across adapter restart. UI state and the caller's exit status are not independent authorization or proof of a successful update.
8. Major migrations require separate version-specific certification, pre-migration backup/restore proof, and an explicit confirmation workflow. Historic migration helpers are not silently re-certified after the authorization model changes.

## Deployment and recovery

- Stage and hash-check complete replacement files; run offline tests before installing root-owned helpers and service units.
- Save configuration, access-control metadata and the automation object before switching. A temporary timed rollback plus direct rollback on errors protects the cutover. Pause only the relevant automation and checker, not unrelated services.
- Validate a fresh automation version state, all reviewed control paths and timer state before cancelling rollback.
- Remove legacy unrestricted privilege only after the replacement path is installed and verified. Apply an exact command allowlist; remove the automation account from the Docker-access group. A running process retains inherited supplementary groups until restarted, so verify effective process credentials rather than only the account database.
- Audit package upgrades and repair tools for reintroduced broad sudo policy, group access or changed file ownership. Update approved manifests only after authorized review. Keep production approvals, secrets and deployment backups out of this public repository.

## Verification stage

| Gate | Evidence class |
| --- | --- |
| Approval schema, expiry, version bounds, major rejection | Offline positive and negative tests passed |
| Protected path / link rejection | Offline tests passed |
| Successful update, pull/up failures, verified and failed rollback | Mock runtime tests passed |
| Automation trigger, queue, fresh result, restart reconciliation | Mock adapter tests passed |
| Root service installation and no-candidate plan check | Installed/read-only validation passed |
| Cutover and live current-image/configuration preflight | Read-only checks passed for the configured stacks |
| Removal of legacy privileges and inherited process groups | Live checks passed: unrestricted privileged commands denied, direct socket access denied, no automation processes retain the Docker-access group |
| A real subsequent eligible update through the new worker | Live end-to-end trigger and minor update passed; exact target image running and persistent worker result VERIFIED, no rollback required |

The automation service restarted successfully with its expected active adapters and a functioning CLI. A CLI wrapper required an exact interpreter-path rule restricted to the automation account itself, not root. The release checker also completed after the privilege cutover. The proof now covers two real minor updates, not every future application update or certified major migration. Existing narrowly retained permissions and network capabilities remain separate audit subjects.

The actual deployment is kept in the private recovery workspace. These checks complement the repository's existing fail-closed recovery contracts; they are not a full restore certification or an external penetration test.

## Post-cutover regression (2026-12-22)

- A second real eligible application update completed with a persistent VERIFIED result and no rollback needed. Its read-only remote-library mount configuration was preserved; shallow directory operations from the updated container succeeded for every configured library. This is not a full media-content verification.
- Refined host-service ingress scopes for local and reverse-proxied access. A timed fallback restored the prior firewall rules when confirmation was not completed in time; the change was then reapplied, access tested, and the fallback cancelled only after confirmation. Required local, VPN and external application access was retained.
- Completed controlled reboots, including booting the newly installed kernel. Before restarting, check for active backup/update work, the persistent incomplete-transaction marker and the common update lock. Require a recovery path and wait for successful reconnection before leaving the machine unattended; a longer startup is not itself proof of a crash.
- Post-boot checks confirmed expected containers and automation services running, the scheduled release checker active, direct automation-account Docker access still denied, read-only remote-library mount present, ingress rules persisted with both IP-family hooks present, and no outstanding packages in the package-manager simulation or reboot-required flag.

This completes the agreed host-hardening and update-workflow deployment scope. Remaining application-specific permissions, external exposure verification, major migration certification and independent backup/restore assurance are separate audit subjects. No production configuration or private topology is published here.
