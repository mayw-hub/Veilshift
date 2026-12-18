# Veilshift 1.03 · 2026-12-17

[简体中文](CHANGELOG.md)  |  [English](CHANGELOG.en.md)

[Home](README.en.md) · [Install](INSTALL.en.md) · [Comparison](docs/CHANGES.en.md) · Release notes · [Interface](docs/DESIGN.en.md) · [FAQ](docs/FAQ.en.md) · [Verification](docs/VERIFY.en.md) · [Security](SECURITY.en.md) · [Credits](NOTICE.en.md)

**1.03** · Manage four local slots, preview cleanup and optionally select a linked Orca account for new sessions. [Accounts and Orca](docs/ACCOUNTS.en.md)

**1.02** · Review service installation, active local rules and STUN results separately. Enabling protection prompts for confirmation and runs a recheck. Different exits alone do not prove a leak. If Automation reports an outdated binding, reinstall only the local verification service. Review automatic repair manually. Protection can affect calls.

**New in 1.01** · The menu bar now uses the V logo. Choose **Setup guide** below Settings to select a local client or a router, save and check the configuration, review Guardian and see the result. You can skip or repeat the guide. A first launch without saved settings opens it automatically.

![Setup guide](docs/images/EN-guide-0.png)

**Upgrading from 1.0** · Quit 1.0 first. Settings are shared. The optional verification service checks the app signature. If verification fails after upgrading, review Automation and reinstall that service with administrator approval if needed. Removing the service turns off automation. Check the setting again afterwards. Guardian is separate.

- New SwiftUI navigation, seasonal landscapes, account cards and original icon. Choose English or Simplified Chinese independently of environment checks. Follow macOS appearance or force light or dark.
- Rename A–D under Settings. Empty names revert to defaults. Account folders and automation use stable letters. Window geometry persists across launches.
- Set the private IPv4 gateway and HTTP proxy port in Settings. Configuration lives in the current user’s Application Support/Veilshift/router.conf. The quick check tests connectivity, not sign-in.
- Automation shows progress and cancellation. The optional verification service uses a separate identifier. Existing 0.81 login items and services are not migrated. Avoid enabling login items for both builds. The underlying account archives and protection rules are shared.
- Preview or save a status-only summary. Never publish raw reports or credentials.

## Verification and limits

Local arm64 build, ad hoc signature, macOS 14 minimum. No Apple notarization or release feed. No live router, user account, persistent service, login item or power-cycle tests. Core output, system dialogs and original support notes can retain their original language. Screenshots show synthetic accounts. Save work before switching. See [Security](SECURITY.en.md) for recovery and [Notice](NOTICE.en.md) for attribution.

Run bash tests/suite.sh in the source directory on macOS with Command Line Tools. Encrypted test images and anonymous XPC need normal macOS access. The optional tests/test_focus.py briefly opens simulated windows.

## Updating an existing installation

Quit the prior switcher and leave its data intact. Review [first-run permissions](INSTALL.en.md) and [changes from 0.81](docs/CHANGES.en.md) before enabling login or automation. [Test record](docs/VERIFY.en.md).

---

[简体中文](CHANGELOG.md)  |  [English](CHANGELOG.en.md) · [LICENSE](LICENSE)
