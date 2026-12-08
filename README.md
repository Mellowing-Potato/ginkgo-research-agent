# 银杏可研 ScholarClue — 面向医学研究者的本地优先科研工作台

> **Medical Research Desktop Workbench · Local-First · Free & No Login Required**  
> **官方网站**：[scholarclue.com](https://scholarclue.com/)（[关于银杏可研](https://scholarclue.com/about.html)）｜**正式安装包**：[GitHub Releases (v0.1.8)](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/tag/v0.1.8)｜**支持平台**：macOS Apple Silicon `arm64`（`v0.1.8`）& Windows `x64`（当前 `v0.1.7`，`v0.1.8` 待补充；Intel Mac 可继续使用 `v0.1.3`）

**银杏可研**（原名：清禾可研；英文品牌名：**ScholarClue**）是作者推出的**医学科研桌面工作台**，围绕课题将 **PubMed / Semantic Scholar 文献检索、影响因子/JCR 指标查询、本地 PDF 阅读、课题资料管理、本机 R 语言统计分析与论文辅助写作**整合在同一个桌面工作空间中。

- **品牌更名与消歧说明**：自 `v0.1.4` 起，产品中文名由“清禾可研”正式升级为**银杏可研**（英文名保持 **ScholarClue**，老用户升级后原有本机项目与数据完整保留）。银杏可研是服务于医学与生物医学研究者的桌面科研软件，**不是**工程可行性研究报告（工程可研）编制机构，也不提供投资立项咨询服务。
- **免费与分发边界**：桌面软件本体**免费使用、免注册登录、源码闭源**；AI 功能由用户自行连接第三方云端模型、本机 Magpie 模型网关或本地部署模型（第三方服务可能按各自规则收费）。本资料库提供公开使用指南、科研工作流说明、问题反馈与正式安装包（Releases 附件），不包含应用源码。

---

## 一、为什么医学科研需要“连续的工作台”？

无论是临床回顾性队列研究、横断面调查、系统综述，还是基金开题与医学论文撰写，研究者每天都在面对三类高频痛点：

1. **工具割裂，研究上下文反复断链**：在 PubMed 检索、文献软件存 PDF、Excel 整理病例表、RStudio 跑统计、Word 撰写正文、浏览器网页里粘贴文本问 AI——工具切换越多，文献笔记、统计脚本、数据版本与论文草稿之间就越容易脱节。
2. **AI 结果难核验、统计过程难复现**：在通用网页聊天框里直接粘贴数据让模型“给一段结果文字”，容易出现引用幻觉、数值与实际分析表对不上、修改分组字段或脚本后仍误用旧结果表等科研风险。
3. **课题资料分散，数据去向不透明**：未发表稿件、阅读笔记、原始表格分散在不同云端账号中，难以统一保管、备份与控制访问边界。

银杏可研（ScholarClue）围绕 **“一个课题，一个连续的工作台”** 设计，采用**本地优先（Local-First）**桌面架构，让研究资料留在自己的电脑上，将零散环节串成可核对、可追溯的连续工作流：

```mermaid
flowchart LR
  A["1. 建立课题项目<br/>明确研究问题与资料目录"] --> B["2. 文献检索与精读<br/>PubMed / Semantic Scholar<br/>JIF·JCR·SJR + 本地 PDF"]
  B --> C["3. 本机 R 统计分析<br/>CSV/Excel 导入 · 审批执行<br/>快照指纹 · 偏离核对"]
  C --> D["4. 论文辅助写作<br/>关联文献/笔记/R产物<br/>数值溯源 · 多格式导出"]
  D --> E["5. 本机沉淀与备份<br/>全量目录备份 · 独立恢复"]
```

---

## 二、四个典型医学科研实战场景

### 场景 1：临床队列基线表（Table 1）与组间比较（可复现、防偏离）
- **常见难题**：清洗完 `.xlsx` / `.csv` 数据后，每次调整分组变量、剔除缺失值或修改统计方法，都担心正文里的均数/中位数、P 值和图表不再对应最新脚本。
- **在银杏可研中的工作流**：
  1. 直接拖拽或导入 `.csv` / `.tsv` / `.txt` 等数据文件，预览字段结构并选择统计方法、配置分组与指标；
  2. 生成 R 脚本后经预检与人工批准，在**本机 R 环境**真实执行并输出表格与图表（如 `baseline_table.csv`、箱线图等）；
  3. 在结果页首屏直接浏览主表与图表（支持“展宽查看”与窄窗阅读），系统独立标示**运行来源（本次运行 / 历史运行）**、**执行结局**与**配置/脚本偏离原因**，支持一键按原始快照与原脚本重新审批复现；
  4. 支持一键带入论文写作并保留产物来源与数值溯源，可定位回 R 输出 CSV 具体单元格；即使未连接 AI 模型，也可按本机规则生成产物说明与图注模板（明确标注“本地规则整理 · 待人工核对”）。

### 场景 2：开题调研、文献筛选与本地 PDF 边读边写
- **常见难题**：查完 PubMed 还要手动查期刊影响因子和分区，下载 PDF 后在阅读器、笔记软件和写作软件间来回切换。
- **在银杏可研中的工作流**：
  1. 在工作台内检索 PubMed 与 Semantic Scholar，查看题录、摘要与可用全文线索，并结合 EasyScholar 在线期刊指标（JIF / JCR / SJR，查询结果缓存在本机）辅助筛选；
  2. 将重点文献收藏归入对应课题项目，在应用中间主区直接阅读本地 PDF 并并排记录笔记；
  3. 无论在研究对话主页还是论文写作右侧通用对话栏，都可以结合当前文献、选中片段或项目材料开展讨论、提炼研究方法与局限，不必反复切换页面。

### 场景 3：按预算与隐私需求自由组合三类 AI 模型
不同研究阶段对模型能力、费用和数据边界的需求不同，银杏可研不绑定单一供应商，支持在 **设置 → AI 与模型** 自由切换三类来源：

| 模型接入路径 | 典型适用场景 | 费用与数据边界 |
| --- | --- | --- |
| **第三方云端 API（BYOK）**<br/>OpenAI、DeepSeek、Anthropic、千问（含阿里云百炼 Token Plan）、智谱 GLM、Kimi、Google 等 | 复杂文献梳理、英文润色、方法讨论与多步骤任务编排 | 软件本身不收费；按您自己账号与供应商规则计费。任务所需上下文会发送至所配置的服务地址。 |
| **外置本机 Magpie 模型网关**<br/>连接用户自行安装启动的本机 Magpie | 已在 Magpie 中统一管理多模型目录与路由，希望在工作台中直接复用 | 软件本身不收费；桌面端仅连接本机地址的 Magpie，但实际推理可能由 Magpie 转发至云端上游，费用与隐私以实际路由的上游服务为准。 |
| **本地部署模型**<br/>Ollama、LM Studio、llama.cpp | 希望模型推理在本机显卡/内存完成、不经云端推理 API | 软件本身不收费，消耗本机算力。仅模型推理在本地运行，不代表文献检索、期刊指标查询等联网功能自动关闭。 |

> 详细配置方式见 [上手指南](docs/QUICKSTART.md) 与 [Magpie 使用说明](docs/MAGPIE.md)。

### 场景 4：论文辅助写作、多格式导出与可控权限边界
- 围绕具体课题组织多会话、文献、阅读笔记、R 分析结果与论文草稿；
- 在写作区按需勾选参与本次写作的文献、笔记与统计产物，避免无关材料污染上下文，支持导出 **Markdown、Word（.docx）与 PDF**；
- 保留**文件访问、R 脚本执行、R 包安装与外部连接器（MCP / 飞书等）**的明确操作审批机制，支持全量本机目录备份与独立恢复副本。

---

## 三、下载与安装（v0.1.8）

请从本资料库的 **[GitHub Releases (v0.1.8)](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/tag/v0.1.8)** 下载最新安装包。

> **注意**：GitHub 自动生成的 `Source code (zip / tar.gz)` 只包含本资料库的说明文档，**不是**银杏可研桌面安装包。当前 **`v0.1.8`** 已先行发布 **macOS Apple Silicon（`arm64`）** 正式安装包；Windows `x64` `v0.1.8` 安装包将随后补充上传（Windows 用户暂可继续使用 [v0.1.7](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/tag/v0.1.7) 中的 `ginkgo-0.1.7-win-x64.exe`）；Intel 芯片 Mac（`x64`）用户可继续使用 [v0.1.3](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/tag/v0.1.3) 中的 `qinghe-0.1.3-mac-x64.dmg`。
>
> **数据目录提醒（自 `v0.1.6` 起）**：本机应用数据目录统一为 `ginkgo`（macOS：`~/Library/Application Support/ginkgo`；Windows：`%APPDATA%\ginkgo`），从 `v0.1.5` 及更早版本升级前请先在旧版 **设置 → 数据管理** 完成备份。

| 平台与芯片 | 适用系统 | 安装包文件名 | 字节数 | 签名状态 | 下载入口 |
| --- | --- | --- | ---: | --- | --- |
| **macOS Apple 芯片（`arm64`）** | Apple Silicon（M1–M4），macOS 12.0+ | `ginkgo-0.1.8-mac-arm64.dmg` | `235,857,277` | Developer ID 签名 + Apple 公证与装订 | [GitHub 下载](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/download/v0.1.8/ginkgo-0.1.8-mac-arm64.dmg) |
| **Windows 64 位（`x64`）** | Windows 10 / 11（64 位） | `ginkgo-0.1.7-win-x64.exe`（`v0.1.8` 待补充） | `213,453,313` | 未做 Windows 代码签名（见下方说明） | [GitHub 下载 (v0.1.7)](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/download/v0.1.7/ginkgo-0.1.7-win-x64.exe)｜[飞书云盘](https://my.feishu.cn/file/OGDAbOddfocyBex5dixcbTlknmn?from=from_copylink) |

### 文件校验（SHA-256）

Releases 附件同时提供 `.sha256` 校验文件，安装前建议核对完整性：

```text
b7ccf75eba5c7964dc73cc213e660d8e921b49f9a1fc1ac0173aafd4d7cbfa3d  ginkgo-0.1.8-mac-arm64.dmg
6c93d46b68d9abb56170125484d22ccf096c54d8a30add5ff6e320e9edf259f4  ginkgo-0.1.7-win-x64.exe
```

> **Windows 安装提醒**：当前 `ginkgo-0.1.7-win-x64.exe` 未做 Windows 代码签名，下载或安装时系统可能显示 Edge 提醒或 SmartScreen“Windows 已保护你的电脑 / 未知发布者”提示。请先确认文件来自本仓库 Releases 或官方飞书链接且 SHA-256 校验一致，再按需放行安装；完整校验与安装指引见 [下载说明](docs/DOWNLOADS.md)。

---

## 四、适合人群与使用边界

### 适合哪些研究者？
- 临床医生、医学硕博研究生、公共卫生与流行病学研究者、生物医学课题组成员；
- 希望把 **文献整理 + 本机 R 统计 + 论文写作 + AI 辅助** 放进同一套本地可控工作台的用户；
- 已有第三方模型 API Key、本机 Magpie 或 Ollama / LM Studio 等本地模型环境的用户。

### 我们坚持坦诚说明的能力边界
- **软件本体免费 ≠ 外部模型免费**：桌面软件免费使用、无需平台账号，也无积分充值入口；第三方云端模型与外部服务按各自服务商规则计费。
- **本机优先 ≠ 全软件断网离线**：项目、对话、草稿与分析产物主要保存在本机，不提供云端科研资料同步；但文献检索、期刊指标查询、云端模型请求、外部连接器及可关闭的版本检查仍会联网，详见 [隐私政策](PRIVACY_POLICY.md)。
- **科研辅助 ≠ 学术背书或医疗诊断**：AI 可能产生错误引用、统计解释偏差或代码错误；本机规则生成的说明与图注模板同样需要人工核对。研究设计、数据质量、统计结论、论文定稿及任何临床决策均须由具备相应资格的研究者或专业人员依法独立判断。

---

## 五、常见问题快览（FAQ）

<details>
<summary><strong>1. 银杏可研（ScholarClue）是做工程可研报告的吗？它和“清禾可研”是什么关系？</strong></summary>

不是。**银杏可研**（原名：清禾可研）是医学科研桌面软件的中文品牌名，英文名为 **ScholarClue**（官网 [scholarclue.com](https://scholarclue.com/)），服务于医学文献阅读、课题资料管理、本机 R 统计分析与学术论文辅助写作，不提供工程可行性研究报告编制或投资立项咨询服务。老用户升级至 `v0.1.4` 后，本机研究资料与配置保持兼容。
</details>

<details>
<summary><strong>2. 桌面软件免费吗？开源吗？需要登录账号吗？</strong></summary>

桌面软件本体**免费使用、源码闭源、免注册登录**。您无需购买积分或订阅套餐；使用 AI 对话时自行配置第三方 API、本机 Magpie 或本地部署模型即可。详见 [使用与版权说明](COPYRIGHT.md) 与 [用户协议](USER_AGREEMENT.md)。
</details>

<details>
<summary><strong>3. 本地 R 分析需要预先安装什么？</strong></summary>

R 分析调用您电脑上安装的本机 R 环境执行脚本（可在应用内 **设置 → 本地环境** 检测 R 与依赖包）。执行脚本与安装 R 包前会经过预检和明确审批，不会静默执行。
</details>

<details>
<summary><strong>4. 使用本地模型（如 Ollama）或本机 Magpie 后，数据完全不出本机吗？</strong></summary>

需区分两部分：一是模型推理本身，只有请求指向本机运行的本地模型服务时推理才在本机完成，而本机 Magpie 只是本机网关，可能按配置将请求转发至云端上游；二是软件内其他功能，如 PubMed/Semantic Scholar 文献检索、EasyScholar 期刊指标查询、外部连接器与可关闭的版本检查仍可能联网。
</details>

<details>
<summary><strong>5. 如何从旧版（0.1.3 / 0.1.4）平滑升级到最新版？</strong></summary>

请先在旧版应用内 **设置 → 数据管理** 备份现有工作区，再直接从 [GitHub Releases](https://github.com/Mellowing-Potato/ginkgo-research-agent/releases/latest) 下载对应系统安装包覆盖安装。macOS 用户拖入 `Applications` 后可删除旧的“清禾可研.app”图标，本机研究资料与项目记录会自动继承。
</details>

更多问答请查看完整 [常见问题](docs/FAQ.md)。

---

## 六、完整文档与支持

| 文档 | 内容说明 |
| --- | --- |
| [下载说明](docs/DOWNLOADS.md) | macOS（arm64）与 Windows x64 安装包说明、SHA-256 核对命令与 SmartScreen 提示说明 |
| [上手指南](docs/QUICKSTART.md) | 首次安装、第三方 API / 本地模型 / Magpie 配置与第一个课题练习 |
| [功能介绍](docs/FEATURES.md) | 研究对话、文献检索与 PDF 阅读、项目管理、论文写作、本地 R 分析与技能/连接器边界 |
| [Magpie 使用说明](docs/MAGPIE.md) | 外置本机 Magpie 的连接步骤、能力边界、费用说明与故障排查 |
| [版本说明](CHANGELOG.md) | 闭源免费版各版本功能变更记录 |
| [常见问题](docs/FAQ.md) | 免费机制、离线边界、模型切换、期刊指标与备份迁移答疑 |
| [问题反馈](SUPPORT.md) | 问题单提交建议、脱敏检查清单与客服联系渠道 |
| [使用与版权说明](COPYRIGHT.md) | 免费使用与闭源版权边界说明 |
| [用户协议](USER_AGREEMENT.md) | 闭源免费桌面版正式用户协议 |
| [隐私政策](PRIVACY_POLICY.md) | 本机资料存储、联网范围、第三方服务与个人信息保护说明 |

---

银杏可研（ScholarClue）定位为医学科研辅助工具；研究设计、数据质量、统计结论、文献引用与最终稿件仍需由研究者亲自核对。
