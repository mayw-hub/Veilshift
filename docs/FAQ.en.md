# Frequently asked questions

[简体中文](FAQ.md)  |  [English](FAQ.en.md)

[Home](../README.en.md) · [Install](../INSTALL.en.md) · [Comparison](CHANGES.en.md) · [Release notes](../CHANGELOG.en.md) · [Interface](DESIGN.en.md) · FAQ · [Verification](VERIFY.en.md) · [Security](../SECURITY.en.md) · [Credits](../NOTICE.en.md)

**1.03** · Manage four local slots, preview cleanup and optionally select a linked Orca account for new sessions. [Accounts and Orca](ACCOUNTS.en.md)

**1.02** · Review service installation, active local rules and STUN results separately. Enabling protection prompts for confirmation and runs a recheck. Different exits alone do not prove a leak. If Automation reports an outdated binding, reinstall only the local verification service. Review automatic repair manually. Protection can affect calls.

### Which file should I download?

Choose the DMG under Releases to install. The source ZIP is for building. The docs ZIP contains text and screenshots. If Releases is missing, check whether a build has been published.

### Why is Open Anyway missing?

Try launching from Applications before checking Privacy & Security. Stop on damage or malware alerts. Managed devices may restrict exceptions. [First launch](../INSTALL.en.md)

### Why are visible accounts disabled?

Quit older versions and review failed items in Network health. Checks, repairs, switching and loading settings can temporarily disable buttons. An installed Guardian may still have a failed last check.

### Why does the API show a warning when the website loads?

The two paths may differ. Try Quick and optional SSH diagnosis. Warnings indicate uncertainty. Checks cannot guarantee successful sign-in or freedom from service restrictions.

### Does local protection change my router?

Local protection restricts three UDP ports on this Mac. SSH diagnosis is read-only. Only separately enabled and confirmed advanced repair writes router rules. If calls are affected, cancel automation and choose Network health → Repair → Restore.

### Why am I still prompted for a password?

Installing the service or manually restoring protection may require Mac administrator approval. SSH diagnosis uses router credentials. A legacy service does not become the 1.03 service automatically. Check what triggered the prompt.

### Will choosing Chinese change macOS?

No. The language selector changes Veilshift text only. Existing environment checks and separately authorized repairs operate independently. Renaming a profile leaves account folders unchanged.

### How do I return to the old build?

Cancel automation and turn off the new login item. [Review services and local rules](../SECURITY.en.md), quit Veilshift and reopen the older version. Keep shared profile folders intact and check Guardian ownership before removal.

---

[简体中文](FAQ.md)  |  [English](FAQ.en.md) · [LICENSE](../LICENSE)
