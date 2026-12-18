<div align="center">

# Veilshift

**Manage Claude accounts on your Mac and keep new Orca sessions in sync.**

[简体中文](README.md) · [English](README.en.md)

[![Version 1.03](https://img.shields.io/badge/Veilshift-1.03-5264DA)](https://github.com/mayw-hub/Veilshift/releases/tag/V1.03)
![macOS 14+](https://img.shields.io/badge/macOS-14%2B-24292F?logo=apple)
![Apple Silicon](https://img.shields.io/badge/Apple-Silicon-36688D)
[![AGPL-3.0-only](https://img.shields.io/badge/License-AGPL--3.0--only-287A53)](LICENSE)

**[Download 1.03 · DMG](https://github.com/mayw-hub/Veilshift/releases/download/V1.03/Veilshift-1.03.dmg)**　·　[Installation & permissions](INSTALL.en.md)　·　[Accounts & Orca](docs/ACCOUNTS.en.md)

</div>

**Want to use B in Orca? Keep A.** Link slot B to a Claude account managed by Orca and turn on following. When you switch to B, Veilshift selects B for new Orca sessions and checks the selection. Existing Orca sessions keep their original identity.

> [!IMPORTANT]
> **Intended use**
>
> This project manages the local environment and sign-in state of multiple Claude accounts in eligible regions. It is intended for users in supported regions, including those travelling for work or living abroad. Follow Anthropic’s terms of service. Account resale, sharing, registration on behalf of others and circumvention of regional restrictions are prohibited. Local checks affect only the configuration on this device. They do not change server-side records or guarantee that an account will remain unrestricted.

![Accounts showing Desktop snapshots, Claude Code folders and Orca bindings for A–D (sample data)](docs/images/EN-page-7.png)

## What changes in everyday use?

Veilshift is an independently maintained fork of [Claude Switcher](https://github.com/YOURSJEYO/claude-switcher). The four slots, snapshots, environment checks and Guardian come from upstream. Here’s what this fork adds.

| Situation | Upstream foundation | What Veilshift 1.03 adds |
| --- | --- | --- |
| OpenWrt handles the network and there’s no Clash client on the Mac | Local proxy checks | **Router mode** checks the gateway, DNS and proxy handshake directly. Works with ShellCrash without installing Clash locally. |
| The website works but the API sometimes fails | Service reachability checks | **Three rounds of tests** separate the homepage, sign-in page and API. Optional read-only SSH sampling helps compare routes. |
| WebRTC still shows a warning after protection is enabled | WebRTC probes and exit comparison | **Mac protection** separates service installation, PF rules and actual STUN results. Enable, recheck or restore protection manually. |
| Startup involves the same checks every day | Pre-switch checks | **Startup automation** can enable local protection when needed, recheck and launch a preset account. An optional verification service reduces repeat prompts. |
| Four slots are hard to distinguish or clean up | A–D snapshots and Claude Code folder mapping | **Account management** adds names, guided sign-in and sign-out, a cleanup preview and a second confirmation. |
| Desktop uses B but Orca still uses A | Local account switching | **Orca integration** maps slots to managed account IDs, verifies selection and flags missing bindings. |

[Upstream baseline](https://github.com/YOURSJEYO/claude-switcher/blob/ad0d2da19d1d48043c1c9c0f4f4a27a946d342bd/README.md) · [Full comparison](docs/CHANGES.en.md)

## Getting started

1. **Install and verify.** Requires Apple Silicon and macOS 14 or later. Download the [DMG](https://github.com/mayw-hub/Veilshift/releases/download/V1.03/Veilshift-1.03.dmg) and check its [SHA-256](SHA256SUMS). The build is ad hoc signed and has not been notarized by Apple. Read the [first-run instructions](INSTALL.en.md). Quit any earlier build first. Both versions share local data.
2. **Choose a network mode.** Open Setup guide in the sidebar and select a local proxy client or router. With ShellCrash, enter the actual gateway and HTTP proxy port, then review Network health.
3. **Sign in and name your slots.** Choose a slot in Accounts and sign in through Claude Desktop. Name A–D in Settings, for example Work and Personal. A folder indicates local data only. Confirm sign-in in the client.
4. **Optionally connect Orca.** Open Orca. In Veilshift under Settings → Integrations, add an account or refresh existing accounts. Verify the identity, bind B, enable integration and following, then choose Sync current. Refresh Orca’s provider accounts panel and verify in a new session.

> [!NOTE]
> An unbound slot leaves Orca’s previous selection in place. A check mark reflects the last selection read back. Unavailable usage does not establish a free plan or exhausted quota.

<details>
<summary>Preview the setup guide</summary>

![Preview the setup guide](docs/images/EN-guide-0.png)

</details>

## What happens after the app opens?

Automation is off by default. In **router mode**, install the local verification service and enable automation. Opening the app manually or at macOS login starts the same workflow. Launch at login is a separate option.

```mermaid
flowchart TD
    A["Open Veilshift"] -->|Wait 2 minutes| B["Check the network"]
    B --> C{"Eligible for local repair?"}
    C -->|Yes| D["Enable Mac STUN protection and recheck"]
    C -->|No| E{"Checks allow launch?"}
    D --> E
    E -->|No| F{"Retries left?"}
    F -->|Every minute up to 3 retries| B
    F -->|No| G["Stop and notify"]
    E -->|Yes| H{"Account preset?"}
    H -->|No| I["Wait for manual selection"]
    H -->|Not initialized| O["Sign in manually first"]
    H -->|Initialized| J["Wait 1 minute and recheck"]
    J -->|Check failed| F
    J -->|Checks passed| M{"Claude already running?"}
    M -->|Yes| N["Skip launch"]
    M -->|No| K["Launch preset account"]
    K -->|Linked and following| L["Sync Orca and verify selection"]
```

Automatic repair only attempts local protection when WebRTC fails and prerequisite checks pass. It leaves router settings untouched. Initialize a new slot manually first. If Claude Desktop or Claude Code is already running, automatic launch is skipped to preserve ongoing work. You can cancel while waiting.

<details>
<summary>Preview automation settings</summary>

![Preview automation settings](docs/images/EN-page-3.png)

</details>

## Local protection, privacy and limitations

- **WebRTC.** Check the observed result under Network health → Repair. Protection limits three common STUN ports and may affect calls. Restore manually or reboot to clear the rules.
- **Guardian.** This optional monitor may close Claude Desktop and Claude Code if checks fail. Save your work before enabling it.
- **Account cleanup.** To keep chats and settings, sign out in the official client first. Clearing private folders can permanently delete history, plugins and preferences. Shared `~/.claude` and Keychain entries are not directly erased. Snapshots may contain login data. Keep them private.
- **Requirements.** Claude Desktop, system Python 3 and the relevant CLI tools are required. Router checks expect matching gateway and DNS settings and use the `28.0.0.0/8` DNS pattern. SSH diagnostics require matching first three IPv4 octets. Checks use `US`, `America/Los_Angeles` and `en_US` presets. Changing the interface language only changes app text.

<details>
<summary>Preview local protection checks</summary>

![Preview local protection checks](docs/images/EN-PF-off.png)

</details>

Switch between English and Simplified Chinese in the sidebar. Choose light, dark or system appearance. Veilshift remembers the window size and position.

<details>
<summary>Preview the light overview</summary>

![Preview the light overview](docs/images/EN-1-980.png)

</details>

<details>
<summary>Preview the dark overview</summary>

![Preview the dark overview](docs/images/EN-2-980.png)

</details>

## Source and documentation

Download and extract the [full source](Veilshift-1.03-Source.zip). Install Xcode Command Line Tools, then run these commands from the extracted directory containing `build.sh`.

```bash
bash build.sh "$PWD/Veilshift.app"
codesign --verify --deep --strict "$PWD/Veilshift.app"
```

[Interface](docs/DESIGN.en.md) · [FAQ](docs/FAQ.en.md) · [Verification](docs/VERIFY.en.md) · [Release notes](CHANGELOG.en.md) · [Security & privacy](SECURITY.en.md)

## Credits and license

Thank you to [YOURSJEYO and the Claude Switcher contributors](https://github.com/YOURSJEYO/claude-switcher) for sharing the account switching, snapshot, environment check and Guardian implementations that Veilshift builds on. Veilshift is independently maintained and is not officially affiliated with Anthropic or the upstream project.

[Attribution and disclaimer](NOTICE.en.md) · [AGPL-3.0-only](LICENSE) · [简体中文](README.md) · [English](README.en.md)
