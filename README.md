# Veilshift

## 用途声明

本项目用于在合规地区管理多个 Claude 账号的本地环境与登录态，面向因出差、旅居等原因身处支持地区的用户。请遵守 Anthropic 服务条款；禁止用于账号转售、共享、代注册或规避地区限制。本地环境检查只影响本机配置，不改变服务端记录，也不构成账号不被限制的保证。
[简体中文](README.md)  |  [English](README.en.md)

首页 · [安装与授权](INSTALL.md) · [原版对比](docs/CHANGES.md) · [更新记录](CHANGELOG.md) · [界面指南](docs/DESIGN.md) · [常见问题](docs/FAQ.md) · [验证范围](docs/VERIFY.md) · [安全](SECURITY.md) · [鸣谢](NOTICE.md)

**1.03** · 管理四个本机账号位置、预览清理范围，并可让 Orca 新会话跟随切换。[账号管理与 Orca 联动指南](docs/ACCOUNTS.md)

**1.02** · 分别查看核验服务、当前本机规则和 STUN 实测结果。出口不同不能单独证明泄漏。进入「网络健康 → 修复方案」，确认开启本机保护后会自动复查，保护可能影响通话。若「自动化」提示版本不匹配，仅卸载并重装本机核验服务。按需确认自动修复开关。

![模拟示例](docs/images/ZH-PF-off.png)

**1.01 新增** · 菜单栏改用 V 标识。点击「设置」下方常驻的「新手引导」，依次选择本机客户端或软路由、保存并检测配置、核对 Guardian、查看结果。未配置时首次启动自动展示，可跳过或重走。

![新手引导](docs/images/ZH-guide-0.png)

**从 1.0 升级** · 请先退出 1.0，两版共享偏好。可选的本机核验服务绑定应用签名。升级后若核验失败，请在「自动化」中核对，必要时授权卸载并重新安装核验服务。卸载会关闭自动化，完成后重新检查开关。Guardian 是独立服务。

**在 Mac 上管理四个 Claude 本地账号，切换前先看网络是否就绪。** 如果你的 Mac 通过 OpenWrt 和 ShellCrash 联网，可以直接检查网关、DNS 和代理端口，无需为此在 Mac 上再运行一个代理客户端。

**1.03 本地版** · Apple Silicon · macOS 14 或更新版本 · [AGPL-3.0-only](LICENSE)

[安装与首次授权](INSTALL.md) · [与原版对比](docs/CHANGES.md) · [1.03 更新记录](CHANGELOG.md) · [常见问题](docs/FAQ.md)

> 本项目基于 [YOURSJEYO/claude-switcher](https://github.com/YOURSJEYO/claude-switcher) 修改。感谢原作者和全体贡献者开放账号切换、快照、环境检查和 Guardian 实现。Veilshift 独立维护，与 Anthropic 及上游无官方隶属关系。[来源、鸣谢及免责声明](NOTICE.md)

![简体中文日间概览，使用模拟账号和检查结果](docs/images/ZH-1-980.png)

## 第一次使用

1. 在本仓库 **Releases** 中选择 1.03 的 `Veilshift-1.03.dmg`。如未提供镜像，可从源码构建。下载后先核验文件。[首次打开及安全提示](INSTALL.md)
2. 保存工作，退出正在运行的旧版切换器。在「设置」选择代理客户端。使用 ShellCrash 时填写实际网关和 HTTP 代理端口。
3. 在「网络健康」查看未通过项。需要启用 Guardian 时先阅读[巡检影响](INSTALL.md)。账号可用后，手动选择账号并完成首次登录。

> 本地构建使用临时签名，未经 Apple 公证。Guardian 检测异常时可能关闭 Claude Desktop 和 Claude Code。先保存任务，再决定是否启用。截图仅演示布局，连接测试无法验证账号登录或保证可用性。

## 这个分支增加了什么

| 你想做的事 | 1.03 的操作入口 |
| --- | --- |
| 给四个账号起名字 | 「设置 → 账号显示名称」。别名跟随卡片、菜单和自动化选项，底层 A–D 保持不变 |
| 看出切换被阻止的原因 | 「概览」保留账号卡片。「网络健康」展开具体检查，区分失败、警告与跳过 |
| 排查网页正常、API 偶尔掉线 | 运行三轮快速检测，必要时使用只读 SSH 诊断查看分流线索 |
| 核实本机 WebRTC 保护 | 「网络健康 → 修复方案」核验规则与命中，支持手动恢复。只覆盖三个常见 STUN 端口 |
| 减少重复授权 | 「自动化」中可选装本机核验服务，按需刷新短时核验结果 |
| 自动启动预选账号 | 打开应用两分钟后检查，按需执行本机修复。通过后再等一分钟复查并启动，支持取消 |

### 外观和语言

侧栏底部可切换简体中文、English，以及跟随系统、日间、夜间外观。窗口记忆尺寸和位置。切换界面语言只更新应用文案，环境检查和修复仍按原有规则运行。部分原始诊断和系统弹窗沿用原语言。

<details>
<summary>查看夜间模式</summary>

![夜间模式示例](docs/images/ZH-2-980.png)

</details>

## 使用范围

- 需要 Claude Desktop、可用的系统 Python 3 和相关命令行工具。软路由模式要求默认网关和 DNS 与所填地址匹配，沿用 `28.0.0.0/8` 的 DNS 检测特征。SSH 功能要求本机与网关的 IPv4 前三段相同。
- 当前环境检查保留 `US`、`America/Los_Angeles`、`en_US` 预设。请依据自己的实际环境评估适用性，并遵守服务条款与地区要求。
- 仅使用有权管理的账号。请勿将个人配置、账号快照或原始诊断日志上传到公开仓库。[安全、隐私与卸载](SECURITY.md)

## 从源码构建

安装 Xcode 命令行工具，在完整源码根目录执行以下命令。

```bash
bash build.sh "$PWD/Veilshift.app"
codesign --verify --deep --strict "$PWD/Veilshift.app"
```

[构建与验证记录](docs/VERIFY.md) · [问题反馈](SECURITY.md) · [许可证原文](LICENSE)

---

[简体中文](README.md)  |  [English](README.en.md) · [LICENSE](LICENSE)
