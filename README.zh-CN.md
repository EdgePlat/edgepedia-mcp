<p align="center"><img src="assets/logo.svg" width="96" alt="Edgepedia"></p>

<p align="center"><a href="README.md">English</a> · <a href="README.ar.md">العربية</a> · <strong>简体中文</strong> · <a href="README.hi.md">हिन्दी</a></p>

# Edgepedia MCP 服务器 — 免费开放的简体中文百科全书

[Edgepedia 简体中文百科](https://www.edgepedia.org/zh/)官方 MCP（Model Context Protocol）服务器，由 [Biostate AI](https://www.biostate.ai/) 维护，收录超过 **521,000 篇带引用来源的简体中文百科条目**（以及完整的英文、阿拉伯语和印地语全库，总计 31 种语言超过 160 万篇译文），持续更新。可让各类 AI 助手直接检索并阅读完整百科条目与参考文献。

**服务器地址：** `https://www.edgepedia.org/mcp`（Streamable HTTP）。无需 API Key、无需注册、只读访问、免费使用。

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23121636.svg)](https://doi.org/10.5281/zenodo.23121636)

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
- **Edgepedia 图书（简体中文）：** [www.edgepedia.org/zh/books](https://www.edgepedia.org/zh/books)
- **Edgepedia 视觉重述（简体中文）：** [www.edgepedia.org/zh/retellings](https://www.edgepedia.org/zh/retellings)
- **开发者文档与开放 API（简体中文）：** [www.edgepedia.org/zh/developers](https://www.edgepedia.org/zh/developers)

## 当前版本与中文覆盖

- **Edgepedia 2.2.0（2026 年 12 月 13 日）：** 新增完整的印地语百科全书、2,047 篇应读者请求撰写的新文章，并更新了另外 1,968 篇文章；全部 521,111 篇条目均提供简体中文、阿拉伯语与印地语版本。
- **Edgepedia 2.1.2（2026 年 12 月 7 日）：** 根据读者反馈修复了 19,982 篇条目。
- **Edgepedia 2.1.0 & 2.1.1（2026 年 11 月 28 日 / 12 月 4 日）：** 完整上线全部 519,064 篇简体中文与阿拉伯语百科条目，覆盖全部七大分类与地理主题树，各自内置超过 280 万条站内链接。
- 调用任意 MCP 工具（`search`、`fetch`、`related`、`connect`、`resolve`）时均可传入 `lang: "zh"`（或向 `/api/v1/*` 接口传入 `?lang=zh`）以返回简体中文标题、摘要、分类、链接与正文；索引完整收录全部 521,111 篇简体中文、阿拉伯语与印地语条目标题，`fetch` 的全部高级检索选项（批量拉取最多 10 篇 `ids`、按章节 `section`、按脚本感知 Token 预算 `max_tokens`、含中文无空格分词的段落检索 `query` 以及 `citations: false`）均完整支持简体中文及全部 31 种语言。

## 接入方式

**Claude Code**
```bash
claude mcp add --transport http edgepedia https://www.edgepedia.org/mcp
```

**Cursor**（`~/.cursor/mcp.json`）
```json
{ "mcpServers": { "edgepedia": { "url": "https://www.edgepedia.org/mcp" } } }
```

**VS Code**（`.vscode/mcp.json`）
```json
{ "servers": { "edgepedia": { "type": "http", "url": "https://www.edgepedia.org/mcp" } } }
```

**Google Antigravity**
```bash
agy plugin install https://github.com/EdgePlat/edgepedia-mcp
```

**Gemini CLI**
```bash
gemini extensions install https://github.com/EdgePlat/edgepedia-mcp
```

**其他 MCP 客户端：** 将 `https://www.edgepedia.org/mcp` 添加为 Streamable HTTP 服务器即可。

## 可用工具

| 工具 | 输入参数 | 返回内容 |
|---|---|---|
| `search` | `query`：条目名称或主题关键词（支持简体中文、阿拉伯语与英文）；`lang`（可选，如 `"zh"`） | 匹配的条目列表（含 ID、标题、链接和摘要）；完整索引全部 521,111 篇简体中文标题，传入 `lang: "zh"` 返回本地化标题、摘要、链接与分类名。 |
| `fetch` | `id`（或 `ids` 最多 10 篇）；`lang`、`section`、`max_tokens`、`query`、`citations`（均可选） | 完整或按需切片的 Markdown 正文、链接、日期、分类、许可协议和署名行；支持全部 31 种语言的章节提取、中文段落检索、脚本感知 Token 预算、批量拉取与本地化主题列表。 |
| `related` | `id`：条目 ID；`lang`（可选，如 `"zh"`） | 同主题条目、相邻分类条目和地理相关条目；传入 `lang: "zh"` 返回简体中文标题、链接与主题名。 |
| `connect` | `from`、`to`：两个条目 ID；`lang`（可选，如 `"zh"`） | 两个条目之间最短的站内链接路径（最多 6 跳）及对应原文句子；传入 `lang: "zh"` 返回简体中文标题与链接。 |
| `resolve` | `name`、`context`（可选）、`lang`（可选，如 `"zh"`） | 实体消歧（支持中文与多语言名称），返回最可能对应的条目、置信度与本地化候选项。 |

## 不使用 MCP？

- **公开 JSON REST API：** [www.edgepedia.org/zh/developers](https://www.edgepedia.org/zh/developers)（[OpenAPI 文档](https://www.edgepedia.org/openapi.json)）。
- **Agent 技能说明：** [`skills/edgepedia/SKILL.md`](skills/edgepedia/SKILL.md)。
- **代码示例（`curl`、Python、JavaScript、Google ADK）：** 见 [`examples/`](examples)。

## 访问限额与许可协议

- **访问限额：** 每个 IP 每分钟 600 次、每日 100,000 次（API 与 MCP 共享，免费开放）。
- **百科内容许可：** [Edgepedia 社区许可协议 1.0](https://www.edgepedia.org/zh/edgepedia/license) — 注明来源即可免费使用，支持商业用途，且 AI 模型训练向所有人开放。对于其他用途，年收入超过 1 亿美元或月活跃用户数超过 1 亿的机构须另行取得商业许可。在任何展示条目正文的位置，均须同时展示该条目的 `credit` 署名行及其链接。
- **本仓库文件：** 采用 [MIT 许可协议](LICENSE)。

## 相关链接

- 阅读简体中文版 Edgepedia：[www.edgepedia.org/zh/](https://www.edgepedia.org/zh/)
- 关于 Edgepedia：[www.edgepedia.org/zh/edgepedia/about](https://www.edgepedia.org/zh/edgepedia/about)
- 更新日志：[www.edgepedia.org/zh/edgepedia/updates](https://www.edgepedia.org/zh/edgepedia/updates)
- 隐私政策：[www.edgepedia.org/zh/edgepedia/privacy](https://www.edgepedia.org/zh/edgepedia/privacy)
- 英文版文档：[README.md](README.md) · 阿拉伯语版文档：[README.ar.md](README.ar.md) · 印地语版文档：[README.hi.md](README.hi.md)
