# 银杏可研下载说明

银杏可研（原名：清禾可研 / ScholarClue）闭源免费版现已发布 **`v0.1.7`（macOS `arm64`）**，通过本资料库的 [GitHub Releases](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/tag/v0.1.7) 提供下载。

- **macOS Apple Silicon（`arm64`）**：已发布最新 **`v0.1.7`** 安装包（Developer ID 签名 + Apple 公证与装订）。
- **Windows `x64`**：`v0.1.7` 安装包将随后补充上传；当前可先使用 [v0.1.6](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/tag/v0.1.6) 安装包（未做代码签名，见下方说明）。
- **Intel 芯片 Mac（`x64`）**：可继续使用 [v0.1.3](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/tag/v0.1.3) 中的 `qinghe-0.1.3-mac-x64.dmg`。
- **数据目录说明（自 `v0.1.6` 起）**：本机数据目录统一为 `ginkgo`（macOS：`~/Library/Application Support/ginkgo`；Windows：`%APPDATA%\ginkgo`），**不再自动读取旧版 `qinghe` 目录中的本机资料**。从 `v0.1.5` 及更早版本升级前请先通过旧版 **设置 → 数据管理** 完成工作区备份，再按需在新版中恢复。

## 平台与架构

| 平台 | 适用说明 | 当前最新安装包 | 字节数 | 签名与校验状态 | 下载入口 |
| --- | --- | --- | ---: | --- | --- |
| **macOS Apple 芯片（`arm64`）** | Apple Silicon Mac（M1–M4，macOS 12.0+） | `ginkgo-0.1.7-mac-arm64.dmg` | `236,327,194` | Developer ID 签名 + Apple 公证与装订 | [GitHub 下载](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/download/v0.1.7/ginkgo-0.1.7-mac-arm64.dmg)｜[飞书云盘](https://my.feishu.cn/file/EEUfb51hroGfaYxI6bYclNB3nDb) |
| **Windows 64 位（`x64`）** | Windows 10 / 11（64 位），支持自定义安装目录 | `ginkgo-0.1.6-win-x64.exe`（`v0.1.7` 待补充） | `213,440,407` | 未做 Windows 代码签名（见下方提醒） | [GitHub 下载 (v0.1.6)](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/download/v0.1.6/ginkgo-0.1.6-win-x64.exe)｜[飞书云盘](https://my.feishu.cn/file/Kdu9bRcFRoKCNZxC1NVcTxsKnuh?from=from_copylink) |

## SHA-256 校验值

Release 附件中同时提供对应的 `.sha256` 校验文件：

```text
66fa951bf540611db0aebde5b0eeeeafa4015a3b4dd512544a7aa9d60ea2cd73  ginkgo-0.1.7-mac-arm64.dmg
e6862bf87a8fddebd6a7ea5eea35fa807cfe3daab88eaa0355a1dfe34796fec0  ginkgo-0.1.6-win-x64.exe
```

核对命令示例：
- **macOS**：`shasum -a 256 ginkgo-0.1.7-mac-arm64.dmg`
- **Windows (PowerShell)**：`Get-FileHash .\ginkgo-0.1.6-win-x64.exe -Algorithm SHA256`

## 获取和安装

安装包通过 [GitHub Releases](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases) 中的独立附件与官方飞书云盘分发。GitHub 自动生成的资料库 `Source code (zip / tar.gz)` 只包含这里的说明文档，不是银杏可研安装包。

- **macOS**：打开 `ginkgo-0.1.7-mac-arm64.dmg` 镜像，将“银杏可研”拖入 `Applications`（应用程序）文件夹即可。旧版“清禾可研.app”可在确认数据备份后移除。
- **Windows**：双击安装包，按安装向导选择安装目录完成安装。

### Windows 安全与签名提醒

当前 `ginkgo-0.1.6-win-x64.exe` **未做 Windows 代码签名**。下载或安装时可能出现以下系统提示：
- 浏览器（如 Edge）提示“不常下载”：确认来自本仓库 Releases 且 SHA-256 一致后，选择“保留 → 显示更多 → 仍然保留”；
- Windows SmartScreen 提示“Windows 已保护你的电脑 / 未知发布者”：核对校验值无误后，点击“更多信息 → 仍要运行”；
- 如遇到安全软件直接隔离或拦截，请保留检测提示截图并按 [问题反馈](../SUPPORT.md) 联系核验。

更新或迁移前请先通过应用内 **设置 → 数据管理** 备份现有本机研究资料。

## 相关说明

- [上手指南](QUICKSTART.md)
- [版本说明](../CHANGELOG.md)
- [使用与版权说明](../COPYRIGHT.md)
- [用户协议](../USER_AGREEMENT.md)
- [隐私政策](../PRIVACY_POLICY.md)
