# 来源、许可与免责声明

[简体中文](NOTICE.md)  |  [English](NOTICE.en.md)

[首页](README.md) · [安装与授权](INSTALL.md) · [原版对比](docs/CHANGES.md) · [更新记录](CHANGELOG.md) · [界面指南](docs/DESIGN.md) · [常见问题](docs/FAQ.md) · [验证范围](docs/VERIFY.md) · [安全](SECURITY.md) · 鸣谢

**1.03** · 管理四个本机账号位置、预览清理范围，并可让 Orca 新会话跟随切换。[账号管理与 Orca 联动指南](docs/ACCOUNTS.md)

## 来源与修改声明

**本项目是独立维护的修改版。** 感谢 [YOURSJEYO](https://github.com/YOURSJEYO) 和 [Claude Switcher 全体贡献者](https://github.com/YOURSJEYO/claude-switcher/graphs/contributors) 开放源代码、记录使用边界并分享维护经验。账号切换、环境审计、快照和守护机制直接受益于这些工作。

| 项目 | 记录 |
| --- | --- |
| 上游仓库 | [YOURSJEYO/claude-switcher](https://github.com/YOURSJEYO/claude-switcher) |
| 上游版本 | [ad0d2da19d1d48043c1c9c0f4f4a27a946d342bd](https://github.com/YOURSJEYO/claude-switcher/tree/ad0d2da19d1d48043c1c9c0f4f4a27a946d342bd) |
| 上游版权声明 | © 2026 Claude Switcher Contributors |
| 修改版与日期 | Veilshift 1.03，2026-12-17 |
| 主要修改 | 软路由识别与诊断、本机 PF 保护及核验、用户级 Guardian 管理、自动检查与启动、界面调整。详见[改进对照](docs/CHANGES.md) |
| 许可 | [GNU Affero General Public License v3.0 only](LICENSE)，SPDX 标识 `AGPL-3.0-only` |

本项目不是 Anthropic 或上游维护者发布的官方版本。Claude、Claude Code 等名称和商标归各自权利人所有，仅用来说明兼容性和来源。引用第三方项目不表示赞助、合作或背书。

## 免费声明与再分发

上游说明其官方版本免费提供，维护者不销售官方安装包或账号服务。如应用中仍显示上游官方免费提示，该提示指向上游项目，不能据此将本分支称为官方版。请勿冒充原作者、官方项目或授权渠道。涉及上游身份冒用的情况，可按[上游说明](https://github.com/YOURSJEYO/claude-switcher/blob/ad0d2da19d1d48043c1c9c0f4f4a27a946d342bd/README.md)向其反馈并隐去个人信息。

AGPL 允许在遵守许可条件的前提下收费分发。收费本身不等于侵权。本分支采用所引用提交的许可，不能因更早版本曾采用其他许可而移除当前声明。

- 保留适用的版权、许可和无担保声明，显著标明已修改及相关日期。分发修改版时按许可证对受覆盖的整个作品履行义务，勿附加与既有授权冲突的限制。
- 分发应用或二进制时，按第 6 条提供对应源码。建议在每个版本旁提供与该构建匹配的源码、构建及安装脚本、许可证和修改说明。仅链接上游或提供本文档包不足以提供修改版源码。
- 如果修改版支持用户通过计算机网络远程交互，按第 13 条向这些用户显著提供免费取得该版本对应源码的机会。应用主动发起网络探测与向用户提供远程交互服务是不同情形。

以上为阅读提示。请以[随附许可原文](LICENSE)及 [GNU 官方文本](https://www.gnu.org/licenses/agpl-3.0.html)为准。

## 合规使用与风险

本工具用于管理有权使用的本地账号和环境。请遵守适用法律、组织政策、[Anthropic 对应服务条款](https://www.anthropic.com/legal/consumer-terms)及[服务地区要求](https://www.anthropic.com/supported-countries)。商务用户请同时查阅[商业条款](https://www.anthropic.com/legal/commercial-terms)及适用协议。请勿用于账号共享、转售、代注册或绕过地区、访问、用量及账号限制。这些服务使用说明不增加对 AGPL 权利的限制。

检查只能反映采样时能观测到的本机和网络状态，无法改变服务端记录，也不保证登录成功、连接持续、账号不受限或数据绝无泄漏。切换、进程关闭、防火墙变更和手动路由器操作可能导致会话丢失、任务中断或网络不可用。操作前请保存工作并做好备份。

在适用法律允许的范围内，软件按现状提供，不附带适销性或特定用途适用性等保证。责任限制及例外见许可第 15–17 条。法律强制规定及另行书面约定仍然适用。本文不构成法律意见。

---

[简体中文](NOTICE.md)  |  [English](NOTICE.en.md) · [LICENSE](LICENSE)
