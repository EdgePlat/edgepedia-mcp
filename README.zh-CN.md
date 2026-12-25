<p align="center"><img src="assets/logo.svg" width="96" alt="Edgepedia"></p>

<p align="center"><a href="README.md">English</a> · <a href="README.ar.md">العربية</a> · <strong>简体中文</strong> · <a href="README.hi.md">हिन्दी</a> · <a href="README.es.md">Español</a></p>

# Edgepedia MCP 服务器 — 免费开放的简体中文百科全书

[Edgepedia 简体中文百科](https://www.edgepedia.org/zh/)、[Edgepedia 词典](https://dictionary.edgepedia.org/)和 [Edgepedia 科学（人类基因）](https://science.edgepedia.org/genes)官方 MCP（Model Context Protocol）服务器，由 EdgePlat（[Biostate AI](https://www.biostate.ai/)）维护，收录超过 **521,000 篇带引用来源的简体中文百科条目**（以及完整的英文、阿拉伯语、印地语和西班牙语全库，总计 31 种语言超过 200 万篇译文）、**19,302 个人类蛋白质编码基因页面**（每个基因最多 12 个可下载数据文件），以及覆盖 5 种语言的 **645,000+ 单语词条和 2,580,000+ 双语词条**（20 个定向语言对）。可让各类 AI 助手直接检索并阅读百科条目与参考文献、查询人类基因数据文件，以及查找词语释义、成语、近反义词和双语翻译。

**服务器地址：** `https://www.edgepedia.org/mcp`（Streamable HTTP）。无需 API Key、无需注册、只读访问、免费使用。

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23121635.svg)](https://doi.org/10.5281/zenodo.23121635)

已收录于 [官方 MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=ai.edgechat/edgepedia)（标识 `ai.edgechat/edgepedia`）与 [Gemini CLI 扩展商店](https://geminicli.com/extensions)。

## 浏览 Edgepedia 简体中文版

- **简体中文首页：** [www.edgepedia.org/zh/](https://www.edgepedia.org/zh/)
- **七大知识分类（521,111 篇简体中文条目，超过 280 万条站内互链）：**
  - [物质世界与数学](https://www.edgepedia.org/zh/edgepedia/topic/physical)
  - [生命与健康](https://www.edgepedia.org/zh/edgepedia/topic/life)
  - [地点与地理](https://www.edgepedia.org/zh/edgepedia/topic/places)
  - [技术与人造世界](https://www.edgepedia.org/zh/edgepedia/topic/technology)
  - [社会与历史](https://www.edgepedia.org/zh/edgepedia/topic/society)
  - [艺术与文化](https://www.edgepedia.org/zh/edgepedia/topic/culture)
  - [体育、游戏与休闲](https://www.edgepedia.org/zh/edgepedia/topic/play)
- **Edgepedia 词典（多语言与双语释义）：** [dictionary.edgepedia.org](https://dictionary.edgepedia.org/)
- **Edgepedia 科学（人类基因）：** [science.edgepedia.org/genes](https://science.edgepedia.org/genes)（[来源、许可与署名说明](https://science.edgepedia.org/credits)）
- **Edgepedia 图书（简体中文）：** [www.edgepedia.org/zh/books](https://www.edgepedia.org/zh/books)
- **视觉重述（姊妹平台）：** [retellings.ai](https://retellings.ai/)
- **开发者文档与开放 API（简体中文）：** [www.edgepedia.org/zh/developers](https://www.edgepedia.org/zh/developers)

## Edgepedia 词典 v1.0.0 与 Edgepedia 科学基因 v1.0.0（MCP 1.3.0）

- **Edgepedia 词典 v1.0.0（2026 年 12 月 24 日）：** 接入同一托管 MCP 服务器和免密钥 JSON API（`https://www.edgepedia.org/api/v1/dictionary*`），收录 645,724 条单语词条（1,087,119 条有效义项）与 2,582,896 条跨语言词条，覆盖英语（`en`）、简体中文（`zh`）、阿拉伯语（`ar`）、印地语（`hi`）和西班牙语（`es`）共 20 个定向双语语言对。新增 `dictionary_define` 和 `dictionary_search` 两个只读工具及 `edgepedia://dictionary/{pair}/{slug}` 资源模板，支持完整释义、简明模式（`mode: "simple"`，过滤露骨和仇恨言论义项）、例句、近反义词和双语查询，使用独立的 `source_lang` 和 `target_lang` 参数（`lang` 仍专用于 31 种语言的百科本地化）。
- **Edgepedia 科学人类基因 v1.0.0（2026 年 12 月 24 日）：** 涵盖 19,302 个人类蛋白质编码基因页面及每个基因最多 12 个数据文件（GRCh38 基因组序列、MANE 与 GENCODE 转录本和蛋白质、外显子、ClinVar 变异、GTEx 组织表达、PubMed 文献和 AlphaFold DB 结构），通过 `/api/v1/genes*` 及两个只读 MCP 工具（`science_gene_search` 和 `science_gene_fetch`）提供查询。数据来源、许可与署名说明见 `https://science.edgepedia.org/credits`（See https://science.edgepedia.org/credits for sources, licenses, and credits info.）。

## 当前版本与中文覆盖

- **Edgepedia 2.3.0（2026 年 12 月 20 日）：** 新增完整的西班牙语版本，涵盖全部 521,111 篇文章，包含超过 320 万条正文内链接、完整的西班牙语主题树和地理树、本地化的西班牙语 URL 以及本地化预览；全部 521,111 篇条目现均提供简体中文、阿拉伯语、印地语和西班牙语版本，31 种语言累计存储超过 200 万篇译文。
- **Edgepedia 2.2.0（2026 年 12 月 13 日）：** 新增完整的印地语百科全书、2,047 篇应读者请求撰写的新文章，并更新了另外 1,968 篇文章。
- **Edgepedia 2.1.2（2026 年 12 月 7 日）：** 根据读者反馈修复了 19,982 篇条目。
- **Edgepedia 2.1.0 & 2.1.1（2026 年 11 月 28 日 / 12 月 4 日）：** 完整上线全部 519,064 篇简体中文与阿拉伯语百科条目，覆盖全部七大分类与地理主题树，各自内置超过 280 万条站内链接。
- 调用任意百科 MCP 工具（`search`、`fetch`、`related`、`connect`、`resolve`）时均可传入 `lang: "zh"`（或向百科 `/api/v1/*` 接口传入 `?lang=zh`）以返回简体中文标题、摘要、分类、链接与正文；索引完整收录全部 521,111 篇简体中文、阿拉伯语、印地语与西班牙语条目标题，`fetch` 的全部高级检索选项（批量拉取最多 10 篇 `ids`、按章节 `section`、按脚本感知 Token 预算 `max_tokens`、含中文无空格分词的段落检索 `query` 以及 `citations: false`）均完整支持简体中文及全部 31 种语言。

英文语料为 Edgepedia 2.2.0，共 521,111 篇条目；API 根地址与 MCP 初始化信息均报告 `corpus_version` 2.2.0。

可在 [API 根地址](https://www.edgepedia.org/api/v1) 查看当前的 `corpus_version`、`corpus_updated` 与 `release_notes` 元数据，MCP 初始化说明中也包含相同元数据。语料版本与 MCP 软件包版本相互独立：语料 1.9 并不代表 MCP 软件包版本 1.9。

## 接入方式

[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Edgepedia-0098FF?logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=edgepedia&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fwww.edgepedia.org%2Fmcp%22%7D) [![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=edgepedia&config=eyJ1cmwiOiJodHRwczovL3d3dy5lZGdlcGVkaWEub3JnL21jcCJ9)

**Claude Code**
```bash
claude mcp add --transport http edgepedia https://www.edgepedia.org/mcp
```

**Claude（网页版与桌面版）：** Customize → Connectors → + Add → Add custom connector → `https://www.edgepedia.org/mcp`（Team 与 Enterprise 方案由所有者在 Organization settings → Connectors 中添加）

**ChatGPT**（网页版）：打开 [ChatGPT Plugins](https://chatgpt.com/plugins)，点击 + → Add custom MCP server，名称填写 Edgepedia，Server URL 填写 `https://www.edgepedia.org/mcp`，Authentication 选择 No authentication，然后选择 Create as a plugin 并安装。在对话中输入 `@Edgepedia` 即可调用。

**Cursor**（`~/.cursor/mcp.json`）
```json
{ "mcpServers": { "edgepedia": { "url": "https://www.edgepedia.org/mcp" } } }
```

**VS Code**（GitHub Copilot：`~/.copilot/mcp-config.json`，或工作区根目录下的 `.mcp.json`）
```json
{ "mcpServers": { "edgepedia": { "type": "http", "url": "https://www.edgepedia.org/mcp", "tools": ["*"] } } }
```

**Google Antigravity**（应用、CLI 或 IDE 扩展）
```bash
agy plugin install https://github.com/EdgePlat/edgepedia-mcp
```
或在 `~/.gemini/config/mcp_config.json`（或 `<workspace>/.agents/mcp_config.json`）中添加：
```json
{ "mcpServers": { "edgepedia": { "url": "https://www.edgepedia.org/mcp" } } }
```

**Gemini CLI**（已收录于 [Gemini CLI 扩展商店](https://geminicli.com/extensions)）
```bash
gemini extensions install https://github.com/EdgePlat/edgepedia-mcp
```

**Google ADK**（Python，见 [`examples/google_adk.py`](examples/google_adk.py)）
```python
from google.adk.agents import LlmAgent
from google.adk.tools.mcp_tool import McpToolset, StreamableHTTPConnectionParams

agent = LlmAgent(
    model="gemini-flash-latest",
    name="edgepedia_assistant",
    tools=[
        McpToolset(
            connection_params=StreamableHTTPConnectionParams(
                url="https://www.edgepedia.org/mcp"
            )
        )
    ],
)
```

**其他 MCP 客户端：** 将 `https://www.edgepedia.org/mcp` 添加为 Streamable HTTP 服务器即可。

## 可用工具

| 工具 | 输入参数 | 返回内容 |
|---|---|---|
| `search` | `query`：条目名称（简体中文、阿拉伯语、印地语、西班牙语、英文或其他原文书写均可），不要输入问句；`lang`（可选，如 `"zh"`） | 匹配的条目列表（含 ID、标题、链接和摘要，无摘要时回退为条目开头）；完整索引全部 521,111 篇简体中文标题，别名与错别字同样有效（如“Zhu Yuanzhang”可找到洪武帝），表示主题的词语（如“科幻作家”）还会返回该主题；传入 `lang: "zh"` 返回本地化标题、摘要、链接与分类名。 |
| `fetch` | `id`（或 `ids` 最多 10 篇）；`lang`、`section`、`max_tokens`、`query`、`citations`（均可选） | 完整或按需切片的 Markdown 正文、链接、日期、分类、许可协议和署名行；支持全部 31 种语言的章节提取、中文段落检索、脚本感知 Token 预算、批量拉取与本地化主题列表。尚未翻译的条目回退为英文。 |
| `related` | `id`：条目 ID；`lang`（可选，如 `"zh"`） | 同主题条目、相邻分类条目和地理相关条目；传入 `lang: "zh"` 返回简体中文标题、链接与主题名。 |
| `connect` | `from`、`to`：两个条目 ID；`lang`（可选，如 `"zh"`） | 两个条目之间最短的站内链接路径（最多 6 跳）及对应原文句子；传入 `lang: "zh"` 返回简体中文标题与链接。 |
| `resolve` | `name`、`context`（可选）、`lang`（可选，如 `"zh"`） | 实体消歧（支持中文与多语言名称），返回最可能对应的条目、置信度与本地化候选项。 |
| `dictionary_define` | `term`、`source_lang`（可选）、`target_lang`（可选）、`mode`（`"full"` 或 `"simple"`）、`include_source`（可选） | **词义与翻译优先调用**：查询词语、短语、成语、俚语、近反义词、简明释义（`mode: "simple"`）或英、简中、阿、印、西五语双语翻译；省略 `source_lang` 时自动识别中文、阿拉伯语和印地语文字，自动处理繁转简、阿拉伯语变音符号及拼音/拉丁转写，并返回规范 `https://dictionary.edgepedia.org/...` 链接与 `credit` 署名行。 |
| `dictionary_search` | `query`、`source_lang`（可选）、`target_lang`（可选）、`limit`（1–20，默认 10） | 按前缀、别名与拼音/转写自动补全词条，用于不确定准确拼写时发现词头。 |
| `science_gene_search` | `query`、`fields`（可选）、`include_text`（可选） | 按基因符号（`BRCA1`）、别名（`MEK1`）、数据库编号（`HGNC`、`Ensembl`、`NCBI Gene`、`UniProt`）或名称关键词检索 19,302 个人类蛋白质编码基因，返回带来源的关键事实、`https://science.edgepedia.org/genes/...` 页面链接、可用数据文件列表及发布与署名元数据。 |
| `science_gene_fetch` | `gene`、`file`、`match`（可选）、`columns`（可选）、`transcript`（可选）、`rows`、`row_offset`、`limit`、`offset` | 读取基因的数据文件（`record.json`、`genomic.fa.gz`、`mane.cdna.fa`、`mane.cds.fa`、`mane.protein.fa`、`transcripts.fa.gz`、`proteins.fa.gz`、`exons.tsv`、`clinvar.tsv.gz`、`expression.tsv`、`papers.tsv`、`structure.pdb.gz`），支持按行或按字符分页，并返回 SHA-256 与署名元数据。 |

全部九个工具均标注为只读（另提供支持 `{pair}` 和 `{slug}` 自动补全的 `edgepedia://dictionary/{pair}/{slug}` 资源模板）。可以这样提问：

- *富士山最近一次喷发是什么时候？请使用 Edgepedia。*
- *用 Edgepedia 词典查询成语“怀璧其罪”的英文释义和用法。*
- *用 Edgepedia 词典以简明模式解释英文单词“ephemeral”并给出近义词。*
- *在 Edgepedia 科学中查询人类基因 BRCA1，并查看其表达量最高的组织。*
- *冥王星上的 Mwindo Fossae 是什么？请使用 Edgepedia。*
- *朱元璋是谁？请使用 Edgepedia。*
- *玛丽·居里与富士山之间有什么联系？请使用 Edgepedia。*
- *给我 Edgepedia 玛丽·居里条目的署名行。*

## 参考卡片

使用[参考卡片生成器](https://www.edgepedia.org/zh/developers#reference-cards)查找条目，选择自动、浅色或深色外观，并复制嵌入代码。每张卡片显示标题、完整的已发布摘要、Edgepedia 署名以及指向完整条目的链接。可选的尺寸脚本会自动调整 iframe 高度；不使用该脚本时，卡片仍可阅读并可滚动。

独立的 [HTML 示例](examples/reference-card.html)嵌入了[康托尔对角线论证](https://www.edgepedia.org/embed/ep9kcz7eym?theme=auto)，使用规范条目 ID `ep9kcz7eym`：

```html
<iframe data-edgepedia-card src="https://www.edgepedia.org/embed/ep9kcz7eym?theme=auto"
  title="Edgepedia: Cantor&#39;s diagonal argument" loading="lazy" referrerpolicy="no-referrer"
  sandbox="allow-scripts allow-same-origin allow-popups allow-popups-to-escape-sandbox"
  style="width:100%;height:360px;border:0"></iframe>
<script async src="https://www.edgepedia.org/assets/edgepedia-embed.js" referrerpolicy="no-referrer"></script>
```

## 不使用 MCP？

- **公开 JSON REST API：** [www.edgepedia.org/zh/developers](https://www.edgepedia.org/zh/developers)（[OpenAPI 文档](https://www.edgepedia.org/openapi.json)）。每篇条目也有独立的 Markdown 地址，例如 [www.edgepedia.org/koala.md](https://www.edgepedia.org/koala.md)。
- **Agent 技能说明：** [`skills/edgepedia/SKILL.md`](skills/edgepedia/SKILL.md)。
- **代码示例（`curl`、Python、JavaScript、Google ADK）：** 见 [`examples/`](examples)。

## 开放语料库与本地大模型工具（Harness）

- **可下载英文语料库（Edgepedia 2.2.0，四种规模：50,000、100,000、200,000 或全部 521,111 篇，提供 gzip 压缩 JSONL 和 Parquet 格式）：** [Hugging Face（`EdgePlat/edgepedia`）](https://huggingface.co/datasets/EdgePlat/edgepedia) · [www.edgepedia.org/downloads](https://www.edgepedia.org/downloads)
- **本地大模型查询工具：** [github.com/EdgePlat/edgepedia-harness](https://github.com/EdgePlat/edgepedia-harness) — 仅依赖 Python 3.9+ 标准库，支持 llama.cpp、Ollama、LM Studio、vLLM、MLX 和 OpenRouter，可在线调用 API 或基于已下载语料库完全离线查询。

## 访问限额与许可协议

- **访问限额：** 每个 IP 每分钟 600 次、每日 100,000 次（API 与 MCP 共享，免费开放）。请缓存结果。
- **百科与词典内容许可：** 百科条目采用 [Edgepedia 社区许可协议 1.1](https://www.edgepedia.org/zh/edgepedia/license)，词典词条采用 [Edgepedia 社区许可协议 1.1（词典词条）](https://dictionary.edgepedia.org/license)：注明来源即可免费使用，支持商业用途，且 AI 模型训练向所有人开放。对于其他用途，年收入超过 1 亿美元或月活跃用户数超过 1 亿的机构须另行取得商业许可。在任何展示条目或词条正文的位置，均须同时展示对应的 `credit` 署名行及其链接。
- **人类基因数据许可：** Edgepedia 科学（人类基因）页面与数据文件**不适用** Edgepedia 社区许可协议 1.1，其整合的上游生物信息学公共数据库各自遵循原许可与署名要求。完整说明见 [science.edgepedia.org/credits](https://science.edgepedia.org/credits)（See https://science.edgepedia.org/credits for sources, licenses, and credits info.）。
- **本仓库文件：** 采用 [MIT 许可协议](LICENSE)。

## 相关链接

- 阅读简体中文版 Edgepedia：[www.edgepedia.org/zh/](https://www.edgepedia.org/zh/)
- Edgepedia 词典：[dictionary.edgepedia.org](https://dictionary.edgepedia.org/)（645,000+ 单语词条，英、简中、阿、印、西 20 个双语语言对）
- Edgepedia 科学（人类基因）：[science.edgepedia.org/genes](https://science.edgepedia.org/genes)（19,302 个人类蛋白质编码基因，[来源、许可与署名说明](https://science.edgepedia.org/credits)）
- 下载英文开放语料库：[Hugging Face（`EdgePlat/edgepedia`）](https://huggingface.co/datasets/EdgePlat/edgepedia) · [www.edgepedia.org/downloads](https://www.edgepedia.org/downloads)
- 本地大模型查询工具：[github.com/EdgePlat/edgepedia-harness](https://github.com/EdgePlat/edgepedia-harness)
- 关于 Edgepedia：[www.edgepedia.org/zh/edgepedia/about](https://www.edgepedia.org/zh/edgepedia/about)
- 更新日志：[www.edgepedia.org/zh/edgepedia/updates](https://www.edgepedia.org/zh/edgepedia/updates)
- 离线使用 Edgepedia（EdgeChat 应用）：[www.edgechat.ai/download](https://www.edgechat.ai/download)
- 发现问题？[提交报告](https://www.edgechat.ai/bugreport)，或在本仓库提交 issue。
- 隐私政策：[www.edgepedia.org/zh/edgepedia/privacy](https://www.edgepedia.org/zh/edgepedia/privacy)
- 英文版文档：[README.md](README.md) · 阿拉伯语版文档：[README.ar.md](README.ar.md) · 印地语版文档：[README.hi.md](README.hi.md) · 西班牙语版文档：[README.es.md](README.es.md)
