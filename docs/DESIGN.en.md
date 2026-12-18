# Interface and personalization

[简体中文](DESIGN.md)  |  [English](DESIGN.en.md)

[Home](../README.en.md) · [Install](../INSTALL.en.md) · [Comparison](CHANGES.en.md) · [Release notes](../CHANGELOG.en.md) · Interface · [FAQ](FAQ.en.md) · [Verification](VERIFY.en.md) · [Security](../SECURITY.en.md) · [Credits](../NOTICE.en.md)

**1.03** · Manage four local slots, preview cleanup and optionally select a linked Orca account for new sessions. [Accounts and Orca](ACCOUNTS.en.md)

**1.02** · Review service installation, active local rules and STUN results separately. Enabling protection prompts for confirmation and runs a recheck. Different exits alone do not prove a leak. If Automation reports an outdated binding, reinstall only the local verification service. Review automatic repair manually. Protection can affect calls.

**New in 1.01** · The menu bar now uses the V logo. Choose **Setup guide** below Settings to select a local client or a router, save and check the configuration, review Guardian and see the result. You can skip or repeat the guide. A first launch without saved settings opens it automatically.

![Setup guide](images/EN-guide-0.png)

**Upgrading from 1.0** · Quit 1.0 first. Settings are shared. The optional verification service checks the app signature. If verification fails after upgrading, review Automation and reinstall that service with administrator approval if needed. Removing the service turns off automation. Check the setting again afterwards. Guardian is separate.

| Location | Usage |
| --- | --- |
| Overview | The current profile appears above four scenes. A is the snowy peak, B the forest, C the lighthouse and D the desert. If cards are disabled, review Network health |
| Bottom of sidebar | The globe selects Simplified Chinese or English. Display, sun and moon select System, Light and Dark |
| Settings → Display names | Edits save automatically. Clear a field, enter whitespace or choose Reset to restore defaults. Duplicate names retain distinct slot letters |
| Window edge | Drag to resize. Reopening restores position and size. Veilshift tries to fit the visible area when a screen disconnects |
| Settings → Reset interface | Resets language, appearance, aliases and layout. Leaves account data and router rules intact |
| Automation | Follow the current step and countdown. Language, appearance and aliases preserve the selected letter. Changing the launch target cancels the current scheduled launch |

![Light appearance](images/EN-1-980.png)

![Dark appearance](images/EN-2-980.png)

Screenshots use synthetic data. Hide aliases, addresses and raw output before sharing your own screenshots.

---

[简体中文](DESIGN.md)  |  [English](DESIGN.en.md) · [LICENSE](../LICENSE)
