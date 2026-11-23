# 清禾可研下载说明

清禾可研闭源免费版 **`v0.1.3`（2026-11-23 构建）** 现已通过本资料库的 [GitHub Releases](https://github.com/Mellowing-Potato/medical-qinghe-research/releases/tag/v0.1.3) 提供 macOS 双架构安装包下载。

本次发布包含外置 Magpie 模型网关接入、免费版设置与反馈收口、首启与双对话入口引导优化、R 分析结果页改版及文献指标展示优化。如您此前已安装旧版 `0.1.3`，由于版本号沿用 `0.1.3`，应用内不会弹出更新提示；请直接下载下方安装包覆盖安装，并核对 SHA-256 校验值确认使用最新构建。

## 平台与架构（v0.1.3 · 2026-11-23）

| 平台 | 适用说明 | 安装包文件名 | 字节数 | 状态与下载 |
| --- | --- | --- | ---: | --- |
| macOS Apple 芯片（`arm64`） | Apple Silicon Mac（macOS 12.0+），Developer ID 签名并经 Apple 公证 | `qinghe-0.1.3-mac-arm64.dmg` | `248,533,321` | [前往 Releases 下载](https://github.com/Mellowing-Potato/medical-qinghe-research/releases/tag/v0.1.3) |
| macOS Intel 芯片（`x64`） | Intel 芯片 Mac（macOS 12.0+），Developer ID 签名并经 Apple 公证 | `qinghe-0.1.3-mac-x64.dmg` | `255,800,279` | [前往 Releases 下载](https://github.com/Mellowing-Potato/medical-qinghe-research/releases/tag/v0.1.3) |
| Windows（`x64`） | Windows 安装包将单独在 Windows 环境打包验收后补充上传 | — | — | 待补充上传 |

### SHA-256 校验值

Release 附件中同时提供 `SHA256SUMS-mac-0.1.3.txt`，下载后可在终端运行 `shasum -a 256` 核对：

```text
3339bd00fa34b7a4fbb6314bbb0c7644b63b47a8633cdedd5f6882881097b242  qinghe-0.1.3-mac-arm64.dmg
c8566f0e92be275892c2f545d215f3b50639eb718d0314fb8f4070970217e5ca  qinghe-0.1.3-mac-x64.dmg
```

## 获取和安装

安装包仅通过 Releases 中的独立附件分发。GitHub 自动生成的资料库 `Source code (zip / tar.gz)` 只包含这里的说明文档，不是清禾可研安装包。

macOS 安装步骤：打开对应架构的 `.dmg` 镜像，将“清禾可研”拖入 `Applications`（应用程序）文件夹即可。更新或迁移前请先保管好现有研究资料。

## 相关说明

- [上手指南](QUICKSTART.md)
- [版本说明](../CHANGELOG.md)
- [使用与版权说明](../COPYRIGHT.md)
- [用户协议](../USER_AGREEMENT.md)
- [隐私政策](../PRIVACY_POLICY.md)
