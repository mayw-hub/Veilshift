# Veilshift 1.03 compared with Claude Switcher

[简体中文](CHANGES.md)  |  [English](CHANGES.en.md)

[Home](../README.en.md) · [Install](../INSTALL.en.md) · Comparison · [Release notes](../CHANGELOG.en.md) · [Interface](DESIGN.en.md) · [FAQ](FAQ.en.md) · [Verification](VERIFY.en.md) · [Security](../SECURITY.en.md) · [Credits](../NOTICE.en.md)

**1.03** · Manage four local slots, preview cleanup and optionally select a linked Orca account for new sessions. [Accounts and Orca](ACCOUNTS.en.md)

**1.02** · Review service installation, active local rules and STUN results separately. Enabling protection prompts for confirmation and runs a recheck. Different exits alone do not prove a leak. If Automation reports an outdated binding, reinstall only the local verification service. Review automatic repair manually. Protection can affect calls.

**New in 1.01** · The menu bar now uses the V logo. Choose **Setup guide** below Settings to select a local client or a router, save and check the configuration, review Guardian and see the result. You can skip or repeat the guide. A first launch without saved settings opens it automatically.

![Setup guide](images/EN-guide-0.png)

**Upgrading from 1.0** · Quit 1.0 first. Settings are shared. The optional verification service checks the app signature. If verification fails after upgrading, review Automation and reinstall that service with administrator approval if needed. Removing the service turns off automation. Check the setting again afterwards. Guardian is separate.

The comparison uses the [macOS documentation at the upstream base commit](https://github.com/YOURSJEYO/claude-switcher/blob/ad0d2da19d1d48043c1c9c0f4f4a27a946d342bd/README.en.md) and Veilshift 1.03. It does not cover future upstream releases or every platform. No comparative performance, security, or account reliability benchmarks were conducted.

## What we inherited

The A–D account slots, snapshots, Claude Code configuration mapping, menu bar, 14 environment checks, optional check controls, and process-level Guardian all build on upstream work. We thank the original contributors for this foundation.

## What changes for a Mac behind a router

| Situation | Upstream foundation | Added through 0.81 and retained in 1.0 |
| --- | --- | --- |
| No local proxy app | Local clients, TUN, and active rules | Router mode checks the default gateway, DNS, and proxy handshake, reducing dependence on a local proxy process. |
| Different routes or intermittent failures | Network audits, WebRTC checks, and proxy diagnostics | Three quick rounds across four sites. Optional SSH sampling alternates between two paths and presents a dated conclusion with expandable details. |
| STUN intentionally blocked | Egress comparisons and reject policies for selected clients | Mac PF rule verification, counter changes, and STUN retesting can distinguish verified local blocking from unexplained silence. |
| Intermittent handshakes | Anthropic reachability checks | Home, login, and API endpoints are tested separately. With at least one acceptable response, failures limited to two consecutive TLS handshake errors per failed endpoint yield a warning. Certificate errors, persistent timeouts, and total loss still fail by default. |
| Repeated authorization | Some system operations require administrator privileges | An optional service accepts only verification and enable requests. It renews short-lived evidence on demand and keeps expiry checks. |
| Repetitive launch steps | Pre-switch checks and menu bar controls | Slots remain visible when locked. Two minutes after opening, the app can check, repair locally, and recheck. A preferred account can start after another minute. Runs can be canceled and retries are bounded. |
| Guardian management | Process monitoring and shutdown | Per-user installation and removal from the UI, plus router-aware gateway, DNS, and proxy checks. Existing system Guardian detection remains. |

## From 0.81 to 1.0

| Area | ClaudeRouter 0.81 | Veilshift 1.0 |
| --- | --- | --- |
| Interface | Fixed-width window, Chinese UI | Resizable sidebar layout, remembered geometry, English and Simplified Chinese, System / Light / Dark |
| Profiles | A–D labels | Custom aliases, stable letters and scene cards. Existing profile directories stay intact |
| Network | Gateway and proxy port embedded in the build | Editable private IPv4 and port, with input checks. DNS pool and region assumptions remain |
| Automation | Startup delay, retries and optional launch already present | Dedicated view, step indicators, countdown and cancellation. Existing timings retained |
| Diagnostics | Sanitized log archive | Additional preview and export of a status-only summary |
| Coexistence | Legacy application identity | Separate bundle ID and helper identity, detects older running instances. Profile data and some system state can still be shared |

## Scope and tradeoffs

The upstream project covers more platforms. This build targets Apple Silicon Macs. Different paths alone do not prove a leak. A warning may coexist with an unavailable API. Local protection covers only three common UDP ports. No comparative security or performance benchmark was conducted.

[Verification scope](VERIFY.en.md) · [Upgrade instructions](../INSTALL.en.md)

---

[简体中文](CHANGES.md)  |  [English](CHANGES.en.md) · [LICENSE](../LICENSE)
