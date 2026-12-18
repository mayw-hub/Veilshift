# Build and verification record

[简体中文](VERIFY.md)  |  [English](VERIFY.en.md)

[Home](../README.en.md) · [Install](../INSTALL.en.md) · [Comparison](CHANGES.en.md) · [Release notes](../CHANGELOG.en.md) · [Interface](DESIGN.en.md) · [FAQ](FAQ.en.md) · Verification · [Security](../SECURITY.en.md) · [Credits](../NOTICE.en.md)

**1.03** · Manage four local slots, preview cleanup and optionally select a linked Orca account for new sessions. [Accounts and Orca](ACCOUNTS.en.md)

**1.02** · Review service installation, active local rules and STUN results separately. Enabling protection prompts for confirmation and runs a recheck. Different exits alone do not prove a leak. If Automation reports an outdated binding, reinstall only the local verification service. Review automatic repair manually. Protection can affect calls.

1.01 adds isolated checks for first use, opting out, replay, client selection and save errors, Guardian eligibility, ten guide previews and the V menu template. The test never installs Guardian.

Run from the full source tree on macOS with Swift, Python 3 and Xcode Command Line Tools.

```bash
bash build.sh "$PWD/Veilshift.app"
codesign --verify --deep --strict "$PWD/Veilshift.app"
bash tests/suite.sh
```

Tests create temporary encrypted images and use anonymous XPC. Restricted sandboxes can block these operations. The optional `python3 tests/test_focus.py` briefly displays simulated windows. Rebuilding changes the ad hoc signature and may require reauthorizing the local service.

| Existing 1.0 evidence | Method |
| --- | --- |
| 15 account, 8 snapshot safety and 6 encrypted snapshot cases | Temporary directories and synthetic accounts |
| 14 TLS and 7 WebRTC outcomes | Mock responses and verification records |
| Scheduling, retries, cancellation, skipping and login items | Accelerated clock and test doubles |
| Guardian, PF rules and SSH diagnosis | Isolated scripts and mocks |
| 18 overview combinations and 10 other screens | Bilingual offscreen rendering with selected visual checks |
| Source rebuild, signature and DMG | Rebuilt from archive, strict signature and image checks |

Live multi-account sign-in, router modifications, service migration, power-cycle recovery, fresh-device installation and first launch after downloading from GitHub remain unverified. This is a local ad hoc signed build.

---

[简体中文](VERIFY.md)  |  [English](VERIFY.en.md) · [LICENSE](../LICENSE)
