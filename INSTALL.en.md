# Install Veilshift 1.03 and understand first-run permissions

[简体中文](INSTALL.md)  |  [English](INSTALL.en.md)

[Home](README.en.md) · Install · [Comparison](docs/CHANGES.en.md) · [Release notes](CHANGELOG.en.md) · [Interface](docs/DESIGN.en.md) · [FAQ](docs/FAQ.en.md) · [Verification](docs/VERIFY.en.md) · [Security](SECURITY.en.md) · [Credits](NOTICE.en.md)

**1.03** · Manage four local slots, preview cleanup and optionally select a linked Orca account for new sessions. [Accounts and Orca](docs/ACCOUNTS.en.md)

**1.02** · Review service installation, active local rules and STUN results separately. Enabling protection prompts for confirmation and runs a recheck. Different exits alone do not prove a leak. If Automation reports an outdated binding, reinstall only the local verification service. Review automatic repair manually. Protection can affect calls.

**New in 1.01** · The menu bar now uses the V logo. Choose **Setup guide** below Settings to select a local client or a router, save and check the configuration, review Guardian and see the result. You can skip or repeat the guide. A first launch without saved settings opens it automatically.

![Setup guide](docs/images/EN-guide-0.png)

**Upgrading from 1.0** · Quit 1.0 first. Settings are shared. The optional verification service checks the app signature. If verification fails after upgrading, review Automation and reinstall that service with administrator approval if needed. Removing the service turns off automation. Check the setting again afterwards. Guardian is separate.

**Just exploring?** After verifying the download, you can open the app without installing the verification service, starting Guardian or enabling automation. Network checks may start on launch. Cards remain visible when switching is locked.

## 1. Check compatibility

Choose Apple menu → About This Mac. This build targets Apple Silicon and macOS 14 or later. Install Claude Desktop and make sure system Python 3 is available. Save your work and quit the older switcher, including its menu bar instance. Keep 0.81 and its account folders.

In this GitHub repository, open **Releases → 1.03 → Assets** and download `Veilshift-1.03.dmg`. GitHub’s automatic source archives are intended for developers.

## 2. Verify the image

For a file in Downloads, run these read-only commands in Terminal.

```bash
cd ~/Downloads
shasum -a 256 Veilshift-1.03.dmg
```

Expected SHA-256 for this 1.03 disk image

```text
52ad652905e0313d3413ce7c149433385f7641b6d6094d99cee3b4914f4411de
```

Compare every character with a trusted release record. The checksum verifies file consistency. It cannot establish publisher identity on its own. Stop if the source is uncertain or the hash differs.

## 3. Open for the first time

1. Open the DMG, drag Veilshift to Applications, eject the image and double-click Veilshift in Applications.
2. If it opens, continue to the next section. If macOS cannot verify the developer or check the app for malicious software, dismiss the message. **This build is ad hoc signed and has not been notarized by Apple.** Continue only if you trust the source, verified the file and accept the risk.
3. Go to System Settings → Privacy & Security. Scroll to Security, verify the blocked app’s name, click **Open Anyway**, authenticate if prompted and confirm Open.
4. Apple makes this option available for about an hour after the launch attempt. If missing, try launching again from Applications and check the warning. On managed devices, ask your administrator.

**Stop if macOS reports damage, malware, harm to your computer or moves the file to Trash.** Keep system protections enabled and leave quarantine attributes intact. See [Apple’s first-launch guidance](https://support.apple.com/en-us/guide/mac-help/mh40616/mac) and [warning descriptions](https://support.apple.com/en-us/102445).

Local mode needs a matching system Guardian. The guide offers per-user installation only for router mode after successful proxy and gateway checks. Installation requires explicit confirmation.

## 4. Configure connectivity

Open Settings → Proxy client. Choose the client you use. For OpenWrt and ShellCrash, select Router · ShellCrash, enter the router’s private IPv4 address and HTTP proxy port, and choose Save and test. The default port 7890 may differ from yours. Keep admin web ports and SSH passwords out of these fields.

![Settings with example accounts](docs/images/EN-page-4.png)

Expand failed checks in Network health. Start with Quick, which requires no SSH password. Use SSH diagnosis only when investigating actual routing. If host trust fails, verify the host fingerprint with the device administrator first.

## 5. What each prompt authorizes

| Action | Permission or effect | Cancel or undo |
| --- | --- | --- |
| First launch | Allows the app to run. Other privileges remain separate | Cancel if uncertain |
| Automation → Open at login | Registers a macOS login item. Approval may be required. Runs after user login | Switch off or cancel a pending registration |
| Automation → Local verification service → Install and authorize | Mac administrator approval installs a separate background service. It can verify or enable specific local restrictions. The app does not save your admin password | Uninstall under Automation. Restore active rules separately |
| Network health → Repair → Enable, Verify or Restore | Without the service, checking or enabling may require Mac authorization. Manual restoration can still prompt. Mac-wide restrictions cover UDP 3478, 5349 and 19302 and may affect calls | Restore or reboot. Enabled automation may reapply protection |
| Guardian → Install and start | Starts immediately and at login for the current user. Checks every ten seconds and may close Claude Desktop and Claude Code on failure. Continues when Veilshift exits | Save work and choose Stop and remove. Switching may lock |
| Network health → SSH diagnosis | Read-only sampling on a trusted router may require its SSH password. Never enter an Apple Account or Claude password here | Cancel if unnecessary |
| Repair → Advanced | Writes are disabled by default. A separate opt-in and confirmation allow changes to ShellCrash rules and restart its service, potentially interrupting all devices | Local Restore leaves router rules in place. Verify state before using the separate undo action |

Approve administrator prompts only when you initiated the action. This guide requires no advance grant of Full Disk Access. Cancel unexpected prompts.

## 6. First switch and automation

If Guardian fails, open its page and review installation and last check. Avoid duplicate installations. After reviewing the interruption risk above, install if appropriate, wait for a check and recheck. Once eligible, choose A–D to initialize a profile manually and sign in. Leave automatic launch off during setup.

![Automation in an isolated test environment](docs/images/EN-page-3.png)

In router mode, install the local verification service if you want automation. Enable automatic checks, then select Do not launch or a previously initialized account. Manual and login launches both start a two-minute countdown. Failures retry once a minute up to three additional times. An eligible target waits one more minute before a final check. Launch is skipped if Claude is running. Automated repair only affects this Mac.

**Upgrading from 0.81?** Avoid enabling both login items. 1.03 does not automatically take over the older verification service. The builds can share account data, Guardian and firewall state. Manage an older service through the version that installed it.

[FAQ](docs/FAQ.en.md) · [Stop services and uninstall](SECURITY.en.md) · [Release notes](CHANGELOG.en.md)

---

[简体中文](INSTALL.md)  |  [English](INSTALL.en.md) · [LICENSE](LICENSE)
