# Veilshift

[简体中文](README.md)  |  [English](README.en.md)

Home · [Install](INSTALL.en.md) · [Comparison](docs/CHANGES.en.md) · [Release notes](CHANGELOG.en.md) · [Interface](docs/DESIGN.en.md) · [FAQ](docs/FAQ.en.md) · [Verification](docs/VERIFY.en.md) · [Security](SECURITY.en.md) · [Credits](NOTICE.en.md)

**1.03** · Manage four local slots, preview cleanup and optionally select a linked Orca account for new sessions. [Accounts and Orca](docs/ACCOUNTS.en.md)

**1.02** · Review service installation, active local rules and STUN results separately. Enabling protection prompts for confirmation and runs a recheck. Different exits alone do not prove a leak. If Automation reports an outdated binding, reinstall only the local verification service. Review automatic repair manually. Protection can affect calls.

![Simulated example](docs/images/EN-PF-off.png)

**New in 1.01** · The menu bar now uses the V logo. Choose **Setup guide** below Settings to select a local client or a router, save and check the configuration, review Guardian and see the result. You can skip or repeat the guide. A first launch without saved settings opens it automatically.

![Setup guide](docs/images/EN-guide-0.png)

**Upgrading from 1.0** · Quit 1.0 first. Settings are shared. The optional verification service checks the app signature. If verification fails after upgrading, review Automation and reinstall that service with administrator approval if needed. Removing the service turns off automation. Check the setting again afterwards. Guardian is separate.

**Manage four local Claude profiles on a Mac and check connectivity before switching.** If OpenWrt and ShellCrash handle your traffic, Veilshift can check the gateway, DNS and proxy port directly without a second proxy client on your Mac.

**1.03 local build** · Apple Silicon · macOS 14 or later · [AGPL-3.0-only](LICENSE)

[Install and authorize](INSTALL.en.md) · [Compare with upstream](docs/CHANGES.en.md) · [Release notes](CHANGELOG.en.md) · [FAQ](docs/FAQ.en.md)

> Based on [YOURSJEYO/claude-switcher](https://github.com/YOURSJEYO/claude-switcher). Thanks to the author and contributors for sharing profile switching, snapshots, environment checks and Guardian. Veilshift is independently maintained and unaffiliated with Anthropic or upstream. [Attribution and disclaimer](NOTICE.en.md)

![English light overview with synthetic profiles and check results](docs/images/EN-1-980.png)

## Get started

1. Look for `Veilshift-1.03.dmg` under **Releases** in this repository. If a disk image is unavailable, build from source. Verify downloaded files before opening them. [First launch and security prompts](INSTALL.en.md)
2. Save your work and quit any older switcher. In Settings, choose a proxy client. For ShellCrash, enter your actual gateway and HTTP proxy port.
3. Review blockers in Network health. Read about [Guardian's impact](INSTALL.en.md) before enabling it. Once switching is available, choose a profile manually and sign in.

> The local build is ad hoc signed and has not been notarized by Apple. Guardian can close Claude Desktop and Claude Code when checks fail. Save your work before enabling it. Screenshots use synthetic data. Connectivity checks cannot confirm sign-in or guarantee availability.

## What this fork adds

| Goal | Where to look in 1.03 |
| --- | --- |
| Rename four profiles | Settings → Display names. Cards, menus and automation use aliases while A–D stay fixed |
| Find out why switching is locked | Cards stay visible on Overview. Expand Network health to distinguish failures, warnings and skipped checks |
| Investigate intermittent API failures | Run three rounds of quick tests. Optional read-only SSH sampling helps compare routes |
| Verify local WebRTC protection | Network health → Repair checks rules and hits. Restore manually. Coverage is limited to three common STUN ports |
| Reduce repeated prompts | Automation offers an optional local service that renews short-lived verification results |
| Start a preferred profile | Check two minutes after opening, repair locally if needed, then wait one minute after passing and verify again before launch. Cancel at any time during the countdown |

### Language and appearance

Use the bottom of the sidebar to choose English or Simplified Chinese and System, Light or Dark. Window size and position persist. Switching language changes UI copy only. Environment checks and repairs follow their existing rules. Raw diagnostics and system dialogs may retain their original language.

<details>
<summary>Preview dark mode</summary>

![Dark appearance](docs/images/EN-2-980.png)

</details>

## Compatibility

- Requires Claude Desktop, system Python 3 and command line tools. Router mode expects the configured address to match the default gateway and DNS. DNS checks assume a `28.0.0.0/8` pool. SSH features require the first three IPv4 octets of the Mac and router to match.
- The inherited environment checks use `US`, `America/Los_Angeles` and `en_US` defaults. Assess compatibility with your actual environment and observe service terms and regional availability.
- Use only authorized accounts. Keep personal configuration, account snapshots and raw logs out of public repositories. [Security, privacy and removal](SECURITY.en.md)

## Build from source

Install Xcode Command Line Tools, then run these commands from the full source tree.

```bash
bash build.sh "$PWD/Veilshift.app"
codesign --verify --deep --strict "$PWD/Veilshift.app"
```

[Build and test evidence](docs/VERIFY.en.md) · [Report a problem](SECURITY.en.md) · [License](LICENSE)

---

[简体中文](README.md)  |  [English](README.en.md) · [LICENSE](LICENSE)
