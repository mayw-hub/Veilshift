<div align="center">

# Veilshift

**在 Mac 上管理 Claude 多账号，让 Orca 新会话跟随你的选择。**

[简体中文](README.md) · [English](README.en.md)

[![Version 1.03](https://img.shields.io/badge/Veilshift-1.03-5264DA)](https://github.com/mayw-hub/Veilshift/releases/tag/V1.03)
![macOS 14+](https://img.shields.io/badge/macOS-14%2B-24292F?logo=apple)
![Apple Silicon](https://img.shields.io/badge/Apple-Silicon-36688D)
[![AGPL-3.0-only](https://img.shields.io/badge/License-AGPL--3.0--only-287A53)](LICENSE)

**[下载 1.03 安装包 · DMG](https://github.com/mayw-hub/Veilshift/releases/download/V1.03/Veilshift-1.03.dmg)**　·　[安装与首次授权](INSTALL.md)　·　[账号与 Orca 指南](docs/ACCOUNTS.md)

</div>

**想在 Orca 使用账号 B？可以先保留 A。** 在 Veilshift 中把 B 绑定到 Orca 托管的 Claude 账号，开启跟随。以后切到 B，Veilshift 会为 Orca 的新会话选中 B，并回读结果。正在运行的 Orca 会话继续使用原身份。

> [!IMPORTANT]
> **用途声明**
>
> 本项目用于在合规地区管理多个 Claude 账号的本地环境与登录态，面向因出差、旅居等原因身处支持地区的用户。请遵守 Anthropic 服务条款；禁止用于账号转售、共享、代注册或规避地区限制。本地环境检查只影响本机配置，不改变服务端记录，也不构成账号不被限制的保证。

![账号管理：A–D 的桌面快照、Claude Code 目录和 Orca 绑定入口（模拟数据）](docs/images/ZH-page-7.png)

## 相比原版，哪些操作更方便了？

Veilshift 基于 [Claude Switcher](https://github.com/YOURSJEYO/claude-switcher) 独立开发。四个账号位置、快照、环境检查和 Guardian 守护均来自上游。下表列出这个分支在这些基础上增加的能力。

| 你遇到的情况 | 原版已有基础 | Veilshift 1.03 的改进 |
| --- | --- | --- |
| Mac 上没装 Clash，网络由 OpenWrt 管理 | 本机代理客户端检查 | **软路由模式**直接检查网关、DNS 和代理握手，支持 ShellCrash，无需额外安装本机 Clash |
| 网页正常，API 却偶尔连不上 | 服务可达性检查 | **三轮快速检测**分开看首页、登录页和 API。可选只读 SSH 采样，排查不同请求是否走了不同出口 |
| 开启保护后，WebRTC 仍提示异常 | WebRTC 探测与出口比对 | **Mac 本机保护**分开显示核验服务、PF 规则和 STUN 实测结果，可手动开启、复查和恢复 |
| 每次打开电脑都要重复检查 | 切换前检查 | **启动自动化**可按需启用本机保护、重新检查并启动预选账号。可选核验服务减少重复授权 |
| 四个账号难辨认，旧账号数据难清理 | A–D 快照与 Claude Code 目录映射 | **账号管理**支持别名、登录与退出引导、清理预览和二次确认 |
| Desktop 已切到 B，Orca 仍用 A | 本机账号切换 | **Orca 联动**按托管账号 ID 绑定，切换后核对实际选择，未绑定时提醒 |

[对比所用的上游版本](https://github.com/YOURSJEYO/claude-switcher/blob/ad0d2da19d1d48043c1c9c0f4f4a27a946d342bd/README.md) · [完整对比](docs/CHANGES.md)

## 第一次使用

1. **安装并核验。** 适用于 Apple Silicon、macOS 14 或更新版本。下载 [DMG](https://github.com/mayw-hub/Veilshift/releases/download/V1.03/Veilshift-1.03.dmg)，对照 [SHA-256](SHA256SUMS) 校验。应用使用本地临时签名，未经 Apple 公证。首次打开请阅读[授权说明](INSTALL.md)。请先退出旧版，两版共享本机资料。
2. **选择网络模式。** 从侧栏「新手引导」选择本机代理客户端或软路由。使用 ShellCrash 时填写实际网关和 HTTP 代理端口，再到「网络健康」检查结果。
3. **登录并命名。** 在「账号管理」选择位置并完成 Claude Desktop 登录。在「设置」为 A–D 起名，例如「工作」和「个人」。目录存在只代表有本地数据，登录状态请在客户端确认。
4. **按需连接 Orca。** 打开 Orca，在 Veilshift「设置 → 第三方应用联动」添加账号或刷新已有账号。核对身份后绑定 B，启用联动和跟随，点击「同步当前账号」。在 Orca「AI 提供商账户」刷新，并用新会话验证。

> [!NOTE]
> Orca 未绑定时会保留原选择。勾号表示最近一次回读的选择。「用量不可用」无法判断是否为免费账号或额度已耗尽。

<details>
<summary>查看新手引导</summary>

![查看新手引导](docs/images/ZH-guide-0.png)

</details>

## 打开应用后，哪些步骤可以自动完成？

自动化默认关闭。**软路由模式**下，安装本机核验服务并开启自动化后，手动打开应用和登录 macOS 后自动打开应用都会触发同一流程。开机自启动可单独设置。

```mermaid
flowchart TD
    A["打开 Veilshift"] -->|等待 2 分钟| B["检查网络环境"]
    B --> C{"符合本机修复条件？"}
    C -->|是| D["启用 Mac STUN 保护并复查"]
    C -->|否| E{"检查允许继续？"}
    D --> E
    E -->|否| F{"还有重试次数？"}
    F -->|每分钟一次，最多再试 3 次| B
    F -->|否| G["停止并提示"]
    E -->|是| H{"已预选账号？"}
    H -->|否| I["等待手动选择"]
    H -->|尚未初始化| O["提示先手动登录"]
    H -->|已初始化| J["等待 1 分钟并复查"]
    J -->|复查未通过| F
    J -->|复查通过| M{"Claude 已在运行？"}
    M -->|是| N["跳过启动"]
    M -->|否| K["启动预选账号"]
    K -->|已开启跟随且绑定| L["同步 Orca 并核验选择"]
```

自动修复仅在 WebRTC 检查失败且必要检查通过时尝试开启本机保护，不会改写软路由。未初始化的账号会提示先手动登录。Claude Desktop 或 Claude Code 已在运行时跳过自动启动，保留现有任务。等待期间可以取消。

<details>
<summary>查看自动化设置</summary>

![查看自动化设置](docs/images/ZH-page-3.png)

</details>

## 本机保护、隐私与使用范围

- **WebRTC**：在「网络健康 → 修复方案」核对实际拦截结果。保护只限制三个常见 STUN 端口，可能影响会议与通话。可手动恢复，重启后规则失效。
- **Guardian**：可选守护。巡检异常时可能关闭 Claude Desktop 和 Claude Code，启用前请保存工作。
- **账号清理**：保留聊天和设置时，优先在官方客户端退出。清除独立目录可能永久删除该账号的历史、插件和设置。共享 `~/.claude` 和钥匙串不会被直接清空。快照可能含登录数据，请勿公开上传。
- **环境要求**：需要 Claude Desktop、系统 Python 3 和相应命令行工具。软路由检测要求网关和 DNS 与配置匹配，沿用 `28.0.0.0/8` 检测特征。SSH 诊断要求本机和网关 IPv4 前三段相同。检查预设为 `US`、`America/Los_Angeles`、`en_US`。切换界面语言只改变应用文案。

<details>
<summary>查看本机保护核验面板</summary>

![查看本机保护核验面板](docs/images/ZH-PF-off.png)

</details>

在侧栏底部切换简体中文和 English，选择日间、夜间或跟随系统。Veilshift 会记住窗口大小和位置。

<details>
<summary>查看日间概览</summary>

![查看日间概览](docs/images/ZH-1-980.png)

</details>

<details>
<summary>查看夜间概览</summary>

![查看夜间概览](docs/images/ZH-2-980.png)

</details>

## 源码与文档

下载并解压[完整源码](Veilshift-1.03-Source.zip)，安装 Xcode 命令行工具，在包含 `build.sh` 的解压目录运行以下命令。

```bash
bash build.sh "$PWD/Veilshift.app"
codesign --verify --deep --strict "$PWD/Veilshift.app"
```

[界面与外观](docs/DESIGN.md) · [FAQ](docs/FAQ.md) · [验证范围](docs/VERIFY.md) · [更新记录](CHANGELOG.md) · [安全与隐私](SECURITY.md)

## 鸣谢与许可

感谢 [YOURSJEYO 和 Claude Switcher 的贡献者](https://github.com/YOURSJEYO/claude-switcher) 开放源码，让 Veilshift 能在原有的账号切换、快照、环境检查与 Guardian 基础上继续改进。项目独立维护，与 Anthropic 及上游项目无官方隶属关系。

[来源、鸣谢与免责声明](NOTICE.md) · [AGPL-3.0-only](LICENSE) · [简体中文](README.md) · [English](README.en.md)
