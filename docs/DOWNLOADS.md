# 银杏可研下载说明

银杏可研（原名：清禾可研 / ScholarClue）闭源免费版 **`v0.1.4`** 现已通过本资料库的 [GitHub Releases](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/tag/v0.1.4) 提供 **macOS Apple Silicon（`arm64`）** 与 **Windows `x64`** 安装包下载。

自 `v0.1.4` 起，产品中文名升级为“银杏可研”，安装包统一启用 `ginkgo-` 命名，原有本机资料与项目保持兼容。Intel 芯片 Mac（`x64`）用户可继续下载 [v0.1.3](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/tag/v0.1.3) 中的 `qinghe-0.1.3-mac-x64.dmg`。

## 平台与架构（v0.1.4）

| 平台 | 适用说明 | 安装包文件名 | 字节数 | 签名与校验状态 | 下载入口 |
| --- | --- | --- | ---: | --- | --- |
| **macOS Apple 芯片（`arm64`）** | Apple Silicon Mac（M1–M4，macOS 12.0+） | `ginkgo-0.1.4-mac-arm64.dmg` | `249,302,787` | Developer ID 签名 + Apple 公证 | [直接下载](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/download/v0.1.4/ginkgo-0.1.4-mac-arm64.dmg) |
| **Windows 64 位（`x64`）** | Windows 10 / 11（64 位），支持自定义安装目录 | `ginkgo-0.1.4-win-x64.exe` | `213,465,386` | 未做 Windows 代码签名（见下方提醒） | [直接下载](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/download/v0.1.4/ginkgo-0.1.4-win-x64.exe) |

## SHA-256 校验值

Release 附件中同时提供 `ginkgo-0.1.4-mac-arm64.dmg.sha256` 与 `ginkgo-0.1.4-win-x64.exe.sha256`：

```text
999ef75498162299eb8d91e4889c81e139c86d73cca76d1d1f78f304e4465b9e  ginkgo-0.1.4-mac-arm64.dmg
28464379577a5d0df5f23b922ed9769d04e8c8a8363f92c058d48845ab640b90  ginkgo-0.1.4-win-x64.exe
```

核对命令示例：
- **macOS**：`shasum -a 256 ginkgo-0.1.4-mac-arm64.dmg`
- **Windows (PowerShell)**：`Get-FileHash .\ginkgo-0.1.4-win-x64.exe -Algorithm SHA256`

## 获取和安装

安装包仅通过 [GitHub Releases](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/tag/v0.1.4) 中的独立附件分发。GitHub 自动生成的资料库 `Source code (zip / tar.gz)` 只包含这里的说明文档，不是银杏可研安装包。

- **macOS**：打开 `ginkgo-0.1.4-mac-arm64.dmg` 镜像，将“银杏可研”拖入 `Applications`（应用程序）文件夹即可。旧版“清禾可研.app”可在确认数据正常后移除。
- **Windows**：双击 `ginkgo-0.1.4-win-x64.exe`，按安装向导选择安装目录完成安装。

### Windows 安全与签名提醒

当前 `ginkgo-0.1.4-win-x64.exe` **未做 Windows 代码签名**。下载或安装时可能出现以下系统提示：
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
