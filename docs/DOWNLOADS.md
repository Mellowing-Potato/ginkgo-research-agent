# 银杏可研（ScholarClue）下载说明

银杏可研（ScholarClue）闭源免费桌面版当前最新正式版本为 **`v0.3.0`**（发布于 `2026-12-25`），已同步提供 **macOS Apple Silicon（`arm64`）**、**macOS Intel（`x64`）** 与 **Windows 64 位（`x64`）** 安装包，通过本仓库的 [GitHub Releases](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/tag/v0.3.0)、国内高速直链（`cdcccm.com`）与官方飞书云盘分发。

> **重要说明**：本仓库用于发布公开文档与安装包，银杏可研（ScholarClue）客户端为闭源免费软件，非开源代码仓库。GitHub 自动生成的 `Source code (zip / tar.gz)` 只包含这里的说明文档，**不是**桌面安装包。现行唯一官方品牌名为「银杏可研（ScholarClue）」，早期历史名称已停用。

- **macOS Apple Silicon（`arm64`）与 Intel（`x64`）**：已发布最新 **`v0.3.0`** 安装包（均已完成 Developer ID 签名、Apple 公证与应用/镜像双票据装订）。
- **Windows `x64`**：已发布最新 **`v0.3.0`** 安装包（未做代码签名，见下方说明）。
- **应用内静默升级（自 `v0.1.9` 起）**：内置独立国内静态更新源（[latest.json](https://cdcccm.com/ginkgo-updates/latest.json)｜[latest-mac.json](https://cdcccm.com/ginkgo-updates/latest-mac.json)｜[latest-win.json](https://cdcccm.com/ginkgo-updates/latest-win.json)），支持后台静默下载与一键重启更新。

## 平台与架构

| 平台 | 适用说明 | 当前最新安装包 | 字节数 | 签名与校验状态 | 下载入口 |
| --- | --- | --- | ---: | --- | --- |
| **macOS Apple 芯片（`arm64`）** | Apple Silicon Mac（M1–M4，macOS 12.0+） | `ginkgo-0.3.0-mac-arm64.dmg` | `246,756,190` | Developer ID 签名 + Apple 公证与装订 | [GitHub 下载](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/download/v0.3.0/ginkgo-0.3.0-mac-arm64.dmg)｜[国内直链](https://cdcccm.com/ginkgo-updates/ginkgo-0.3.0-mac-arm64.dmg)｜[飞书云盘](https://my.feishu.cn/file/VZ9CbTmO0oxsBXxWWFLcJ4BqnRg) |
| **macOS Intel 芯片（`x64`）** | Intel Mac（macOS 12.0+） | `ginkgo-0.3.0-mac-x64.dmg` | `254,031,196` | Developer ID 签名 + Apple 公证与装订 | [GitHub 下载](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/download/v0.3.0/ginkgo-0.3.0-mac-x64.dmg)｜[国内直链](https://cdcccm.com/ginkgo-updates/ginkgo-0.3.0-mac-x64.dmg)｜[飞书云盘](https://my.feishu.cn/file/O60qbpZI1owP3fx7MOGcEpS6ngd) |
| **Windows 64 位（`x64`）** | Windows 10 / 11（64 位），支持自定义安装目录 | `ginkgo-0.3.0-win-x64.exe` | `211,847,468` | 未做 Windows 代码签名（见下方提醒） | [GitHub 下载](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/download/v0.3.0/ginkgo-0.3.0-win-x64.exe)｜[国内直链](https://cdcccm.com/ginkgo-updates/ginkgo-0.3.0-win-x64.exe)｜[飞书云盘](https://my.feishu.cn/file/EsClbV1d6oXaDNxilJVcnZtbnFg) |

## SHA-256 校验值

Release 附件中同时提供对应的 `.sha256` 校验文件：

```text
7ebf7d61cc5d648b284a009fb6f6ead48cb026be8b641f5b2254de4b048f8e16  ginkgo-0.3.0-mac-arm64.dmg
c68651758d25966aa9fe02acdec57091c89644e15c7b057845f580a1a514634c  ginkgo-0.3.0-mac-x64.dmg
db3b36c511d0a7e6f06f9936a0bc76c81c991061acbb0e95ff417a53463af899  ginkgo-0.3.0-win-x64.exe
```

核对命令示例：
- **Windows (PowerShell)**：`Get-FileHash .\ginkgo-0.3.0-win-x64.exe -Algorithm SHA256`
- **macOS（Apple Silicon / Intel）**：`shasum -a 256 ginkgo-0.3.0-mac-arm64.dmg`（Intel 芯片换为 `ginkgo-0.3.0-mac-x64.dmg`）

## 获取和安装

安装包通过 [GitHub Releases](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases) 独立附件、国内高速直链（`cdcccm.com`）与官方飞书云盘分发。

- **macOS**：打开对应架构的 `ginkgo-0.3.0-mac-arm64.dmg` 或 `ginkgo-0.3.0-mac-x64.dmg` 镜像，将“银杏可研”拖入 `Applications`（应用程序）文件夹即可。
- **Windows**：双击 `ginkgo-0.3.0-win-x64.exe`，按安装向导选择安装目录完成安装。

### Windows 安全与签名提醒

当前 `ginkgo-0.3.0-win-x64.exe` **未做 Windows 代码签名**。下载或安装时可能出现以下系统提示：
- 浏览器（如 Edge）提示“不常下载”：确认来自本仓库 Releases、官方国内直链（`cdcccm.com`）或官方飞书链接且 SHA-256 一致后，选择“保留 → 显示更多 → 仍然保留”；
- Windows SmartScreen 提示“Windows 已保护你的电脑 / 未知发布者”：核对校验值无误后，点击“更多信息 → 仍要运行”；
- 如遇到安全软件直接隔离或拦截，请保留检测提示截图并按 [问题反馈](../SUPPORT.md) 联系核验。

更新或迁移前请先通过应用内 **设置 → 数据管理** 备份现有本机研究资料。

## 历史版本兼容备注

<details>
<summary>展开查看：数据目录统一说明与 Intel 芯片 Mac 升级说明</summary>

- **数据目录统一（自历史版本 `v0.1.6` 起）**：本机数据目录统一为 `ginkgo`（macOS：`~/Library/Application Support/ginkgo`；Windows：`%APPDATA%\ginkgo`；导出文档：`~/Documents/ginkgo`），不再自动读取早期历史目录中的本机资料。从 `v0.1.5` 及更早版本升级前请先在旧版 **设置 → 数据管理** 完成工作区备份，再按需在新版中恢复；从 `v0.1.6`–`v0.2.0` 升级至 `v0.3.0` 自动沿用现有 `ginkgo` 目录。
- **Intel 芯片 Mac（`x64`）**：自 `v0.1.9` 起已持续发布经过 Apple 公证与装订的 Intel Mac 安装包（当前最新 `ginkgo-0.3.0-mac-x64.dmg`），Intel Mac 用户可直接升级至最新版。

</details>

## 相关说明

- [上手指南](QUICKSTART.md)
- [版本说明](../CHANGELOG.md)
- [使用与版权说明](../COPYRIGHT.md)
- [用户协议](../USER_AGREEMENT.md)
- [隐私政策](../PRIVACY_POLICY.md)
