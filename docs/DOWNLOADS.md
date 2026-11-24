# 清禾可研下载说明

清禾可研（ScholarClue）闭源免费版 **`v0.1.3`（2026-11-23 / 2026-11-24 构建）** 现已通过本资料库的 [GitHub Releases](https://github.com/Mellowing-Potato/medical-qinghe-research/releases/tag/v0.1.3) 提供 **macOS 双架构** 与 **Windows x64** 安装包下载。

本次发布沿用版本号 `0.1.3`，包含外置本机 Magpie 模型网关接入、免费版设置与反馈收口、首启与双对话入口引导优化、R 分析步骤 5 结果页重构与溯源防错，以及文献指标展示统一。如您此前已安装早期 `0.1.3`，因版本号相同应用内不会弹出更新提示；请直接下载下方安装包覆盖安装，并核对 SHA-256 校验值确认使用最新构建。

## 平台与架构（v0.1.3）

| 平台 | 适用说明 | 安装包文件名 | 字节数 | 签名与校验状态 | 下载入口 |
| --- | --- | --- | ---: | --- | --- |
| **macOS Apple 芯片（`arm64`）** | Apple Silicon Mac（macOS 12.0+） | `qinghe-0.1.3-mac-arm64.dmg` | `248,533,321` | Developer ID 签名 + Apple 公证 | [直接下载](https://github.com/Mellowing-Potato/medical-qinghe-research/releases/download/v0.1.3/qinghe-0.1.3-mac-arm64.dmg) |
| **macOS Intel 芯片（`x64`）** | Intel 芯片 Mac（macOS 12.0+） | `qinghe-0.1.3-mac-x64.dmg` | `255,800,279` | Developer ID 签名 + Apple 公证 | [直接下载](https://github.com/Mellowing-Potato/medical-qinghe-research/releases/download/v0.1.3/qinghe-0.1.3-mac-x64.dmg) |
| **Windows 64 位（`x64`）** | Windows 10 / 11（64 位），支持自定义安装目录 | `qinghe-0.1.3-win-x64.exe` | `213,289,205` | 未做 Windows 代码签名（见下方提醒） | [直接下载](https://github.com/Mellowing-Potato/medical-qinghe-research/releases/download/v0.1.3/qinghe-0.1.3-win-x64.exe) |

## SHA-256 校验值

Release 附件中同时提供 `SHA256SUMS-mac-0.1.3.txt` 与 `qinghe-0.1.3-win-x64.exe.sha256`：

```text
3339bd00fa34b7a4fbb6314bbb0c7644b63b47a8633cdedd5f6882881097b242  qinghe-0.1.3-mac-arm64.dmg
c8566f0e92be275892c2f545d215f3b50639eb718d0314fb8f4070970217e5ca  qinghe-0.1.3-mac-x64.dmg
25d985adca22e562492ecce05950f490ef6e2428a5faccd7dc145f8bdfdad3e0  qinghe-0.1.3-win-x64.exe
```

核对命令示例：
- **macOS**：`shasum -a 256 qinghe-0.1.3-mac-arm64.dmg`（或 `qinghe-0.1.3-mac-x64.dmg`）
- **Windows (PowerShell)**：`Get-FileHash .\qinghe-0.1.3-win-x64.exe -Algorithm SHA256`

## 获取和安装

安装包仅通过 [GitHub Releases](https://github.com/Mellowing-Potato/medical-qinghe-research/releases/tag/v0.1.3) 中的独立附件分发。GitHub 自动生成的资料库 `Source code (zip / tar.gz)` 只包含这里的说明文档，不是清禾可研安装包。

- **macOS**：打开对应架构的 `.dmg` 镜像，将“清禾可研”拖入 `Applications`（应用程序）文件夹即可。
- **Windows**：双击 `qinghe-0.1.3-win-x64.exe`，按安装向导选择安装目录完成安装。

### Windows 安全与签名提醒

当前 `qinghe-0.1.3-win-x64.exe` **未做 Windows 代码签名**（已在 Windows 打包环境完成自动化构建与隔离实例启动验证，尚未完成干净 Windows 系统的完整手工安装/卸载回归）。下载或安装时可能出现以下系统提示：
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
