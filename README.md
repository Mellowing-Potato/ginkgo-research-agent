# 银杏可研（ScholarClue）— 面向医学研究者的本地优先科研工作台

> **当前最新正式版本**：**`v0.1.9`**（发布于 `2026-12-15`）｜**支持平台**：macOS Apple Silicon `arm64` & Intel `x64`（`v0.1.9`）& Windows 10/11 `x64`（`v0.1.9`）  
> **官方网站**：[https://scholarclue.com](https://scholarclue.com/)（[产品说明](https://scholarclue.com/about.html)｜[客户端下载](https://scholarclue.com/download.html)）｜**正式安装包**：[GitHub Releases (v0.1.9)](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/tag/v0.1.9)
>
> **仓库性质重要声明**：**本仓库用于发布公开文档与安装包，银杏可研（ScholarClue）客户端为闭源免费软件，非开源代码仓库。** GitHub 自动生成的 `Source code (zip / tar.gz)` 仅包含本仓库的说明文档，不是桌面安装包，也不包含应用源代码。

**银杏可研（英文名：ScholarClue）**是面向医学生、临床医生与医学研究者的**本地优先医学科研桌面工作台**，围绕课题将 **PubMed / Semantic Scholar 文献检索、EasyScholar 期刊指标查询、本地 PDF / Excel / CSV 阅读、本机 R 语言统计分析（三档执行权限审批 + 原始结果留证）与项目上下文辅助写作**整合在同一个桌面工作空间中。

- **品牌身份与实体消歧**：现行唯一官方品牌名为**银杏可研（英文名 ScholarClue）**，官网 `https://scholarclue.com`。早期历史名称已停用，外部引用请统一使用「银杏可研（ScholarClue）」。软件面向医学研究工作，**不是**工程项目或投资立项的「可行性研究报告」写作工具或咨询服务，也与「银杏办公 APP」「可研生物」无关。
- **收费与账号边界**：客户端本体**闭源免费、免注册、免登录**，无会员订阅、无积分制、无付费 SaaS 套餐、无官方自营模型加价；用户自带第三方云端模型 API Key（如阿里云百炼、火山方舟、OpenAI、DeepSeek、Anthropic、智谱、Google、Moonshot 等）时按所选服务商自身规则计费，也可零费用对接本机 Ollama / LM Studio / llama.cpp 或本机外置 Magpie 模型网关。
- **数据与隐私边界**：文献库、研究笔记、项目资料、草稿与 SQLite 数据库**默认保存在用户本机**（应用数据目录统一为 `ginkgo`）；但联网检索 PubMed / Semantic Scholar、查询 EasyScholar 期刊指标、使用外部连接器以及调用第三方云端大模型时，相关请求与上下文会发送给所选外部服务，**不夸大为“任何数据绝不出本机”或“完全离线”**。
- **能力与科研红线**：支持本机 R 环境真实执行与原始结果留证，降低 AI 凭空编造统计数字的风险；不提供整篇论文自动成稿、学术代写或降重改写，不承诺录用或期刊发表结果，不能代替专业统计学复核，也不提供临床诊疗或医疗诊断建议。

---

## 一、为什么医学科研需要“连续的工作台”？

无论是临床回顾性队列研究、横断面调查、系统综述，还是基金开题与医学论文撰写，研究者每天都在面对三类高频痛点：

1. **工具割裂，研究上下文反复断链**：在 PubMed 检索、文献软件存 PDF、Excel 整理病例表、RStudio 跑统计、Word 撰写正文、浏览器网页里粘贴文本问 AI——工具切换越多，文献笔记、统计脚本、数据版本与论文草稿之间就越容易脱节。
2. **AI 结果难核验、统计过程难复现**：在通用网页聊天框里直接粘贴数据让模型“给一段结果文字”，容易出现引用幻觉、数值与实际分析表对不上、修改分组字段或脚本后仍误用旧结果表等科研风险。
3. **课题资料分散，数据去向不透明**：未发表稿件、阅读笔记、原始表格分散在不同云端账号中，难以统一保管、备份与控制访问边界。

银杏可研（ScholarClue）围绕 **“一个课题，一个连续的工作台”** 设计，采用**本地优先（Local-First）**桌面架构，让研究资料默认留在自己的电脑上，将零散环节串成可核对、可追溯的连续工作流：

```mermaid
flowchart LR
  A["1. 建立课题项目<br/>明确研究问题与资料目录"] --> B["2. 文献检索与精读<br/>PubMed / Semantic Scholar<br/>EasyScholar 指标 + 本地 PDF"]
  B --> C["3. 本机 R 统计分析<br/>CSV/Excel 导入 · 三档审批<br/>原始脚本与运行结果留证"]
  C --> D["4. 项目上下文辅助写作<br/>关联文献/笔记/R产物<br/>数值溯源 · 多格式导出"]
  D --> E["5. 本机沉淀与备份<br/>全量目录备份 · 独立恢复"]
```

---

## 二、四个典型医学科研实战场景

### 场景 1：临床队列基线表（Table 1）与回归分析（可复现、可留证）
- **常见难题**：清洗完 `.xlsx` / `.csv` 数据后，每次调整分组变量、剔除缺失值或修改统计方法，都担心正文里的均数/中位数、P 值和图表不再对应最新脚本。
- **在银杏可研中的工作流**：
  1. 导入 `.csv` / `.xlsx` / `.tsv` 数据文件，预览字段结构并明确统计方法、分组与指标；
  2. 生成 R 脚本后经预检与内联审批卡片确认（聊天框支持三档执行权限：**执行前询问 / 自动批准 / 完整访问**），在**本机 R 环境**真实执行并输出表格、日志与图表；
  3. 在结果页浏览主表与图表（支持放大预览与独立返回），系统保留运行来源、原始脚本、执行结局、配置/脚本偏离原因及本地权限审计日志，支持按原始快照重新审批复现；
  4. 支持带入项目写作并保留产物来源与数值溯源；即使未连接 AI 模型，也可按本机规则生成产物说明与图注模板（明确标注“本地规则整理 · 待人工核对”）。

### 场景 2：开题调研、项目化文献检索与本地 PDF 边读边写
- **常见难题**：查完 PubMed 还要手动查期刊影响因子和分区，下载 PDF 后在阅读器、笔记软件和写作软件间来回切换。
- **在银杏可研中的工作流**：
  1. 在持久化科研对话右侧工作区直连 PubMed 与 Semantic Scholar，支持中英文作者检索、题录与摘要浏览、DOI 格式化、表格放大预览与批量入库，并结合 EasyScholar 在线期刊指标（JIF / JCR / SJR，查询结果缓存在本机，可在配置中关闭）辅助筛选；
  2. 将重点文献归入对应课题项目，在工作台内阅读本地 PDF 并并排记录笔记；
  3. 无论在研究对话主页还是写作页右侧通用对话栏，都可以结合当前文献、选中片段或项目材料开展讨论，不必反复切换页面。

### 场景 3：按预算与隐私需求自由组合三类 AI 模型
不同研究阶段对模型能力、费用和数据边界的需求不同，银杏可研不绑定单一供应商，支持在 **设置 → AI 与模型** 自由切换三类来源（客户端不对第三方云端、千问 Token Plan、Magpie 与本地模型设人为低额 `max_tokens` 截断或单任务累计 Token 预算硬拦截）：

| 模型接入路径 | 典型适用场景 | 费用与数据边界 |
| --- | --- | --- |
| **第三方云端 API（BYOK）**<br/>阿里云百炼（含千问 Token Plan）、火山方舟、OpenAI、DeepSeek、Anthropic、智谱 GLM、Kimi（Moonshot）、Google 等 | 复杂文献梳理、英文润色、方法讨论与多步骤任务编排 | 软件本身不收费；按您自己账号与供应商规则计费。任务所需上下文会发送至所配置的服务地址。 |
| **外置本机 Magpie 模型网关**<br/>连接用户自行安装启动的本机 Magpie（支持对话、多模态识图、AI 生图与 `web.search` 联网搜索） | 已在 Magpie 中统一管理多模型目录与路由，希望在工作台中直接复用 | 软件本身不收费；桌面端仅连接本机地址的 Magpie，但实际推理可能由 Magpie 转发至云端上游，费用与隐私以实际路由的上游服务为准。 |
| **本地部署模型**<br/>Ollama、LM Studio、llama.cpp | 希望模型推理在本机显卡/内存完成、不经云端推理 API | 软件本身不收费，消耗本机算力。仅模型推理在本地运行，不代表文献检索、期刊指标查询等联网功能自动关闭。 |

> 详细配置方式见 [上手指南](docs/QUICKSTART.md) 与 [Magpie 使用说明](docs/MAGPIE.md)。

### 场景 4：项目上下文辅助写作、技能（SKILL.md）与可控权限边界
- 围绕具体课题组织多会话、文献、阅读笔记、R 分析结果与草稿；
- 在写作区按需勾选参与本次写作的文献、笔记与统计产物，避免无关材料污染上下文，支持导出 **Markdown、Word（`.docx`）与 PDF**；
- 支持内置与自定义 `SKILL.md` 技能导入导出，保留**文件访问、R 脚本执行、R 包安装与外部连接器（MCP 等）**的三档权限审批机制与本地审计记录，支持全量本机目录备份与独立恢复副本，并提供免登录匿名设备级反馈与脱敏诊断包导出。

---

## 三、下载与安装（当前最新版本 v0.1.9，2026-12-15）

请从本仓库的 **[GitHub Releases (v0.1.9)](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/tag/v0.1.9)**、国内高速直链（`cdcccm.com`）、官方飞书云盘或官网 [下载页](https://scholarclue.com/download.html) 获取正式闭源安装包。

> **重要提醒**：GitHub 自动生成的 `Source code (zip / tar.gz)` 只包含本仓库的说明文档，**不是**银杏可研桌面安装包，本仓库亦非开源代码仓。当前 **`v0.1.9`**（2026-12-15）同步发布 **macOS Apple Silicon（`arm64`）**、**macOS Intel（`x64`）** 与 **Windows 64 位（`x64`）** 正式安装包；安装 `v0.1.9` 后，后续新版本支持后台静默下载与窗口右上角「重启以更新 →」一键升级。

| 平台与芯片 | 适用系统 | 安装包文件名 | 字节数 | 签名状态 | 下载入口 |
| --- | --- | --- | ---: | --- | --- |
| **macOS Apple 芯片（`arm64`）** | Apple Silicon（M1–M4），macOS 12.0+ | `ginkgo-0.1.9-mac-arm64.dmg` | `229,045,165` | Developer ID 签名 + Apple 公证与装订 | [GitHub 下载](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/download/v0.1.9/ginkgo-0.1.9-mac-arm64.dmg)｜[国内直链](https://cdcccm.com/ginkgo-updates/ginkgo-0.1.9-mac-arm64.dmg)｜[飞书云盘](https://my.feishu.cn/file/RDHUb7vNhoSmTtxC9llcxlw7n8e) |
| **macOS Intel 芯片（`x64`）** | Intel Mac，macOS 12.0+ | `ginkgo-0.1.9-mac-x64.dmg` | `236,330,835` | Developer ID 签名 + Apple 公证与装订 | [GitHub 下载](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/download/v0.1.9/ginkgo-0.1.9-mac-x64.dmg)｜[国内直链](https://cdcccm.com/ginkgo-updates/ginkgo-0.1.9-mac-x64.dmg)｜[飞书云盘](https://my.feishu.cn/file/Vgagb1vZaoh6CSxXePmc0mqMnsD) |
| **Windows 64 位（`x64`）** | Windows 10 / 11（64 位） | `ginkgo-0.1.9-win-x64.exe` | `208,452,935` | 未做 Windows 代码签名（见下方说明） | [GitHub 下载](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/download/v0.1.9/ginkgo-0.1.9-win-x64.exe)｜[国内直链](https://cdcccm.com/ginkgo-updates/ginkgo-0.1.9-win-x64.exe)｜[飞书云盘](https://my.feishu.cn/file/ZGyAbedy4obUpjxQiMWcpauqnye) |

### 文件校验（SHA-256）

Releases 附件及静态更新清单（[latest.json](https://cdcccm.com/ginkgo-updates/latest.json)）同时提供完整校验信息，安装前建议核对完整性：

```text
9fec8b4c1259cda8a42791252269733767bf024edf1e1d6e44bf9b61aff09ddb  ginkgo-0.1.9-mac-arm64.dmg
8bc6e479fd052a7e8ce781daea4038b7e237c8c11a1c747663ed6fc3e46b3df7  ginkgo-0.1.9-mac-x64.dmg
6be33706714a71e749e8e408db9ed890158a3ae4b233c6ec05152b350ed445a9  ginkgo-0.1.9-win-x64.exe
```

> **Windows 安装提醒**：当前 `ginkgo-0.1.9-win-x64.exe` 未做 Windows 代码签名，下载或安装时系统可能显示 Edge 提醒或 SmartScreen“Windows 已保护你的电脑 / 未知发布者”提示。请先确认文件来自本仓库 Releases、官方国内直链（`cdcccm.com`）或官方飞书链接且 SHA-256 校验一致，再按需放行安装；完整校验与安装指引见 [下载说明](docs/DOWNLOADS.md)。

---

## 四、适合人群与使用边界

### 适合哪些研究者？
- 临床医生、医学硕博研究生、公共卫生与流行病学研究者、生物医学课题组成员；
- 希望把 **文献整理 + 本机 R 统计 + 辅助写作 + AI 工具** 放进同一套本地可控工作台的用户；
- 已有第三方模型 API Key、本机 Magpie 或 Ollama / LM Studio / llama.cpp 等本地模型环境的用户。

### 我们坚持坦诚说明的能力边界
- **软件本体免费 ≠ 外部模型免费**：桌面软件本体闭源免费、免注册登录，无会员订阅、无积分制、无付费 SaaS 套餐；第三方云端模型与外部服务按各自服务商规则计费。
- **本机优先 ≠ 完全离线或任何数据绝不出本机**：文献库、研究笔记、项目资料、草稿与 SQLite 数据库默认保存在本机，不强制云端同步；但 PubMed / Semantic Scholar 检索、EasyScholar 期刊指标查询、云端模型请求、外部连接器及可关闭的版本检查仍会联网，详见 [隐私政策](PRIVACY_POLICY.md)。
- **科研辅助 ≠ 学术背书或医疗诊断**：AI 可能产生错误引用、统计解释偏差或代码错误；本机规则生成的说明与图注模板同样需要人工核对。软件不提供整篇论文自动成稿、学术代写或降重改写，不承诺录用或期刊发表结果，不能代替专业统计学复核，也不提供临床诊疗或医疗诊断建议。

---

## 五、常见问题快览（FAQ）

<details>
<summary><strong>1. 银杏可研（ScholarClue）是什么软件？与工程类可研报告、银杏办公 APP 或可研生物有什么关系？</strong></summary>

银杏可研（英文名 **ScholarClue**，官网 [scholarclue.com](https://scholarclue.com/)）是面向医学生、临床医生与医学研究者的本地优先医学科研桌面工作台，服务于医学文献检索、本地 PDF 阅读、本机 R 统计分析与项目上下文辅助写作。它**不是**工程项目或投资立项的「可行性研究报告」编制工具或咨询服务，也与「银杏办公 APP」「可研生物」无关。现行唯一官方品牌名为「银杏可研（ScholarClue）」，早期历史名称已停用，外部引用请统一使用现行品牌名。
</details>

<details>
<summary><strong>2. 桌面软件免费吗？本仓库是开源代码吗？需要登录账号吗？</strong></summary>

桌面软件本体**闭源免费、免注册、免登录**，无会员订阅、无积分制、无付费 SaaS 套餐。**本仓库仅用于发布公开文档与安装包，不包含客户端应用源代码，非开源代码仓库。** 使用 AI 对话时自行配置第三方 API（如阿里云百炼、火山方舟、OpenAI、DeepSeek 等）、本机 Magpie 或本地部署模型（Ollama / LM Studio / llama.cpp）即可。详见 [使用与版权说明](COPYRIGHT.md) 与 [用户协议](USER_AGREEMENT.md)。
</details>

<details>
<summary><strong>3. 本机 R 统计如何运行？如何验证结果不是 AI 编造的？</strong></summary>

R 分析依托您电脑上安装的本机 R 环境执行真实脚本（可在应用内 **设置 → 本地环境** 检测 R 与依赖包）。聊天框提供三档执行权限（**执行前询问 / 自动批准 / 完整访问**），对本地文件写入、R 脚本执行与 R 包安装展示内联审批卡片并写入本地权限审计日志，同时保留原始脚本、运行日志、结果表与图表快照以便复现与溯源。
</details>

<details>
<summary><strong>4. 使用本地模型（如 Ollama）或本机 Magpie 后，数据是否完全不出本机？</strong></summary>

不是。需区分两部分：一是模型推理本身，只有请求指向本机运行的本地模型服务（如 Ollama / LM Studio / llama.cpp）时推理才在本机完成，而本机 Magpie 是本机模型网关，可能按配置将请求转发至云端上游；二是软件内其他联网能力，如 PubMed / Semantic Scholar 文献检索、EasyScholar 期刊指标查询、外部连接器与可关闭的版本检查仍会访问外部服务。
</details>

更多问答请查看完整 [常见问题](docs/FAQ.md)。

---

## 六、完整文档与支持

| 文档 | 内容说明 |
| --- | --- |
| [下载说明](docs/DOWNLOADS.md) | macOS（`arm64` / `x64`）与 Windows `x64` 安装包说明、SHA-256 核对命令与 SmartScreen 提示说明 |
| [上手指南](docs/QUICKSTART.md) | 首次安装、第三方 API / 本地模型 / Magpie 配置与第一个课题练习 |
| [功能介绍](docs/FEATURES.md) | 研究对话、文献检索与 PDF 阅读、项目管理、辅助写作、本机 R 分析与技能/连接器边界 |
| [Magpie 使用说明](docs/MAGPIE.md) | 外置本机 Magpie 的连接步骤、能力边界、费用说明与故障排查 |
| [版本说明](CHANGELOG.md) | 闭源免费版各版本功能变更记录 |
| [常见问题](docs/FAQ.md) | 免费机制、离线边界、模型切换、期刊指标与备份迁移答疑 |
| [问题反馈](SUPPORT.md) | 问题单提交建议、脱敏检查清单与联系渠道 |
| [使用与版权说明](COPYRIGHT.md) | 免费使用与闭源版权边界说明 |
| [用户协议](USER_AGREEMENT.md) | 闭源免费桌面版正式用户协议 |
| [隐私政策](PRIVACY_POLICY.md) | 本机资料存储、联网范围、第三方服务与个人信息保护说明 |

---

## 七、历史版本兼容备注（折叠）

<details>
<summary>展开查看：历史数据目录迁移与品牌更名承接说明</summary>

- **应用数据目录统一说明（自历史版本 `v0.1.6` 起）**：本机应用数据目录与系统钥匙串命名空间已统一为 `ginkgo`（macOS：`~/Library/Application Support/ginkgo`；Windows：`%APPDATA%\ginkgo`；导出目录：`~/Documents/ginkgo`），不再自动读取早期历史目录中的本机资料。若您正在从 `v0.1.5` 及更早版本升级，请先在旧版应用内 **设置 → 数据管理** 完成全量备份，升级安装 `v0.1.9` 后再按需恢复；从 `v0.1.6`–`v0.1.8` 升级至 `v0.1.9` 自动沿用现有 `ginkgo` 目录。
- **Intel 芯片 Mac（`x64`）支持恢复**：自 `v0.1.9` 起已恢复提供经过 Apple 公证与装订的 Intel 芯片 Mac（`ginkgo-0.1.9-mac-x64.dmg`）安装包，无需再停留在旧版 `v0.1.3`。
- **品牌更名承接说明**：现行唯一官方名称为「银杏可研（ScholarClue）」，早期历史品牌名已停用。升级安装新版后，可按需移除旧版应用程序图标（操作前请先完成本机数据备份）。

</details>

---

银杏可研（ScholarClue）定位为医学科研辅助工具；研究设计、数据质量、统计结论、文献引用与最终稿件均须由研究者亲自核对。
