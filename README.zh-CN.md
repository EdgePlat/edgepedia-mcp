<p align="center"><img src="assets/logo.svg" width="96" alt="Edgepedia"></p>

<p align="center"><a href="README.md">English</a> · <a href="README.ar.md">العربية</a> · <strong>简体中文</strong></p>

# Edgepedia MCP 服务器 — 免费开放的简体中文百科全书

[Edgepedia 简体中文百科](https://www.edgepedia.org/zh/)官方 MCP（Model Context Protocol）服务器，由 [Biostate AI](https://www.biostate.ai/) 维护，收录超过 **519,000 篇带引用来源的简体中文百科条目**（以及完整的英文和阿拉伯语全库，总计 31 种语言超过 112 万篇译文），持续更新。可让各类 AI 助手直接检索并阅读完整百科条目与参考文献。

**服务器地址：** `https://www.edgepedia.org/mcp`（Streamable HTTP）。无需 API Key、无需注册、只读访问、免费使用。

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23121636.svg)](https://doi.org/10.5281/zenodo.23121636)

已收录于 [官方 MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=ai.edgechat/edgepedia)（标识 `ai.edgechat/edgepedia`）与 [Gemini CLI 扩展商店](https://geminicli.com/extensions)。

## 浏览 Edgepedia 简体中文版

- **简体中文首页：** [www.edgepedia.org/zh/](https://www.edgepedia.org/zh/)
- **七大知识分类（519,064 篇简体中文条目，超过 280 万条站内互链）：**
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

- **Edgepedia 2.1.2（2026 年 12 月 7 日）：** 根据读者反馈修复了 19,982 篇条目。
- **Edgepedia 2.1.0 & 2.1.1（2026 年 11 月 28 日 / 12 月 4 日）：** 完整上线全部 519,064 篇简体中文与阿拉伯语百科条目，覆盖全部七大分类与地理主题树，各自内置超过 280 万条站内链接。
- 调用 `fetch` 工具时传入 `lang: "zh"`（或请求 `/api/v1/articles/{slug}?lang=zh`），即可获取对应条目的完整简体中文正文。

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
| `search` | `query`：条目名称或主题关键词 | 匹配的条目列表（含 ID、标题、链接和摘要）；支持别名与主题名检索。 |
| `fetch` | `id`：条目或主题 ID；`lang`（可选，如 `"zh"`）；`citations`（可选） | 完整 Markdown 正文、链接、日期、分类、许可协议和署名行；传入 `lang: "zh"` 返回简体中文版本。 |
| `related` | `id`：条目 ID | 同主题条目、相邻分类条目和地理相关条目。 |
| `connect` | `from`、`to`：两个条目 ID | 两个条目之间最短的站内链接路径（最多 6 跳）及对应原文句子。 |
| `resolve` | `name`、`context`（可选上下文） | 实体消歧，返回最可能对应的条目、置信度与候选项。 |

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
- 英文版文档：[README.md](README.md) · 阿拉伯语版文档：[README.ar.md](README.ar.md)
