# Security, privacy, and recovery

[简体中文](SECURITY.md)  |  [English](SECURITY.en.md)

[Home](README.en.md) · [Install](INSTALL.en.md) · [Comparison](docs/CHANGES.en.md) · [Release notes](CHANGELOG.en.md) · [Interface](docs/DESIGN.en.md) · [FAQ](docs/FAQ.en.md) · [Verification](docs/VERIFY.en.md) · Security · [Credits](NOTICE.en.md)

**1.03** · Manage four local slots, preview cleanup and optionally select a linked Orca account for new sessions. [Accounts and Orca](docs/ACCOUNTS.en.md)

This policy describes the independent Veilshift 1.03 fork. Upstream support, update schedules, and disclosure arrangements do not automatically apply here. See also the [upstream security policy](https://github.com/YOURSJEYO/claude-switcher/blob/ad0d2da19d1d48043c1c9c0f4f4a27a946d342bd/SECURITY.md).

## Reporting a problem

Use this repository’s **Security → Report a vulnerability** if private reporting is enabled. If unavailable, open an issue asking only for a private contact channel. Keep exploit details, real account data, passwords, tokens, full logs, IP addresses, node names, and subscription details out of public discussions. Report shared upstream issues privately according to the upstream policy.

In a private report, include the app and macOS versions, trigger, impact, reproduction steps with synthetic data, and redacted screenshots. Avoid destructive testing on live accounts or devices.

## Permissions and limits

| Component | Access | Important limitations |
| --- | --- | --- |
| Account switching | Reads, archives, and restores local profiles. A manual switch may close Claude and its CLI first. | An archive does not prove a valid session. Shared settings can persist across profiles. Direct CLI launches may bypass the switcher’s account mapping. |
| Guardian | A per-user job checks gateway, DNS, and proxy handshake every 10 seconds. It can terminate matching processes for that user. | There is a gap between checks. Termination can discard unsaved work. |
| Local verification service | Administrator approval for installation. The system service checks caller UID and code signature hash over XPC. It only verifies or enables protection. | It does not manage Claude credentials. Rebuilding can change the hash and require a binding update or reinstallation. |
| Local PF protection | A dedicated rule group restricts outgoing UDP to ports 3478, 5349, and 19302 across the Mac. | Calls, meetings, and games may be affected. Existing connections, other ports, and other protocols can remain unaffected. IPv4 counters are checked. IPv6 checks cover rules only. |
| Diagnostics | Quick checks contact Claude, the Anthropic API, Cloudflare, and GitHub. Full checks can also use external IP, ASN, and STUN services. | Remote services can observe egress addresses and request metadata. These probes do not authenticate your account. |
| Deep SSH checks | Query policies and connections on a trusted host. Router administrator authentication may be required. | The connection is privileged. Use only trusted networks and devices. Path IDs have meaning only within a report. |
| Advanced router repair | Separate confirmation can write custom ShellCrash rules over SSH and restart the service. | The whole network may disconnect briefly. Backup and rollback can fail. Normal automation never calls this operation. |

Short-lived verification checks the current interface, gateway, file ownership and permissions, and probe results. External changes may take a short time to invalidate existing evidence. Silence alone cannot prove protection. Warnings indicate uncertainty. Skipped checks remain unverified.

## Data and publication hygiene

- Protect `~/.claude-switcher/`, `~/.claude/`, and Claude application data. Never commit account folders, snapshots, keys, SSH configuration, or keychain exports.
- Check summaries, egress history, Guardian logs, and diagnostic reports may be sensitive. Deep sampling writes a summary to `~/Library/Application Support/ClaudeRouter07/link.txt` and may read older reports. Review even redacted exports before sharing.
- Use fictional accounts and networks in public demos. Never upload the entire development workspace. Review gateway configuration and region defaults before publication and keep the documentation aligned with the build.

## Pausing and removing the app

1. Cancel the current countdown. Disable automation and launch at login. Cancellation leaves completed repairs in place.
2. To lift local restrictions, select **本机保护 → 恢复原状** (Local protection → Restore), authorize, and verify. Rebooting clears temporary rules, but enabled automation may reapply them.
3. Remove the verification service under Automation. Restoring PF and uninstalling the service are separate operations. Stop Guardian only when you no longer rely on it. Removing it may lock account switching.
4. If you previously edited the router manually, review its rules and backups separately. Do not repeatedly submit after SSH interruption. Deleting the app will not restore router configuration.
5. Delete the app once the services are no longer needed. Back up data first. Other builds may share the same profiles.

## Maintainer checklist before publishing

Enable private vulnerability reporting or publish a verified security contact. Review in-app references to official releases, feedback, and updates. Preserve existing notices. For each binary, provide corresponding source, build and installation scripts, release notes, and checksums. Distinguish live verification from simulations in the stated test coverage.

---

[简体中文](SECURITY.md)  |  [English](SECURITY.en.md) · [LICENSE](LICENSE)
