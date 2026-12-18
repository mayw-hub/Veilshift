# 构建与验证记录

[简体中文](VERIFY.md)  |  [English](VERIFY.en.md)

[首页](../README.md) · [安装与授权](../INSTALL.md) · [原版对比](CHANGES.md) · [更新记录](../CHANGELOG.md) · [界面指南](DESIGN.md) · [常见问题](FAQ.md) · 验证范围 · [安全](../SECURITY.md) · [鸣谢](../NOTICE.md)

**1.03** · 管理四个本机账号位置、预览清理范围，并可让 Orca 新会话跟随切换。[账号管理与 Orca 联动指南](ACCOUNTS.md)

**1.02** · 分别查看核验服务、当前本机规则和 STUN 实测结果。出口不同不能单独证明泄漏。进入「网络健康 → 修复方案」，确认开启本机保护后会自动复查，保护可能影响通话。若「自动化」提示版本不匹配，仅卸载并重装本机核验服务。按需确认自动修复开关。

1.01 新增首次进入、跳过、再次进入、客户端保存失败、Guardian 安装条件、10 张引导界面及 V 模板图标的隔离检查。测试不安装真实 Guardian。

从完整源码根目录运行以下命令。构建需要 macOS、Swift、Python 3 和 Xcode 命令行工具。

```bash
bash build.sh "$PWD/Veilshift.app"
codesign --verify --deep --strict "$PWD/Veilshift.app"
bash tests/suite.sh
```

测试会创建临时加密镜像并使用匿名 XPC，受限沙箱可能阻止这些操作。另行运行 `python3 tests/test_focus.py` 会短暂弹出模拟窗口。重新构建会产生新的临时签名，可能需要重新授权本机服务。

| 1.0 已有记录 | 验证方法 |
| --- | --- |
| 15 项多账号、8 项快照安全、6 项加密快照 | 临时目录与模拟账号 |
| 14 种 TLS、7 种 WebRTC 结果 | 模拟网络响应和核验记录 |
| 计划任务、重试、取消、跳过、登录项 | 加速时钟、模拟服务 |
| Guardian、PF 规则、SSH 诊断 | 隔离脚本和测试替身 |
| 18 种概览组合、10 张其他页面截图 | 双语离屏渲染，人工抽查部分页面 |
| 源码重建、签名与 DMG | 源码包重建、严格验签和镜像完整性检查 |

尚未验证真实多账号登录、实际路由修复、服务迁移、断电重启、全新设备安装和来自 GitHub 的首次下载授权。模拟结果不能替代这些实机检查。当前发行物是临时签名的本地构建。

---

[简体中文](VERIFY.md)  |  [English](VERIFY.en.md) · [LICENSE](../LICENSE)
