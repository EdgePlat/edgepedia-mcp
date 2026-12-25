<p align="center"><img src="assets/logo.svg" width="96" alt="Edgepedia"></p>

<p align="center"><strong>English</strong> · <a href="README.ar.md">العربية</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.es.md">Español</a></p>

# Edgepedia MCP server

The official MCP server for [Edgepedia](https://www.edgepedia.org), [Edgepedia Dictionary](https://dictionary.edgepedia.org), and [Edgepedia Science](https://science.edgepedia.org/genes), free knowledge resources by EdgePlat ([Biostate AI](https://www.biostate.ai/)): more than 521,000 cited encyclopedia articles across 31 languages, 19,302 human protein-coding gene pages with up to 12 downloadable data files per gene, plus 645,000+ monolingual dictionary entries and 2,580,000+ bilingual entries across 20 directed language pairs. It lets an AI assistant search Edgepedia, read whole articles, inspect human gene records and files, and look up word definitions, idioms, synonyms, antonyms, and bilingual translations.

**Address:** `https://www.edgepedia.org/mcp` (Streamable HTTP). No key, no sign-up, read-only.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23121635.svg)](https://doi.org/10.5281/zenodo.23121635)

Listed in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=ai.edgechat/edgepedia) as `ai.edgechat/edgepedia` and in the [Gemini CLI Extension Gallery](https://geminicli.com/extensions).

## Edgepedia Dictionary v1.0.0 and Edgepedia Science Genes v1.0.0 (MCP 1.3.0)

[Edgepedia Dictionary](https://dictionary.edgepedia.org) (December 24, 2026) joins this same hosted MCP server and keyless JSON API (`https://www.edgepedia.org/api/v1/dictionary*`) with 645,724 active monolingual entries (1,087,119 active senses) and 2,582,896 cross-language entries across 20 directed bilingual pairs covering English (`en`), Simplified Chinese (`zh`), Arabic (`ar`), Hindi (`hi`), and Spanish (`es`). Two read-only tools (`dictionary_define` and `dictionary_search`) plus the `edgepedia://dictionary/{pair}/{slug}` resource template provide full definitions, plain-language `mode: "simple"` definitions (omitting explicit and hate-speech senses), usage examples, synonyms, antonyms, and bilingual translations using explicit `source_lang` and `target_lang` parameters (leaving `lang` dedicated to 31-language encyclopedia localization).

[Edgepedia Science Genes](https://science.edgepedia.org/genes) (December 24, 2026, data release `v1.0.0`) adds 19,302 human protein-coding gene pages and up to 12 data files per gene (GRCh38 genomic sequence, MANE and GENCODE transcripts/proteins, exons, ClinVar variants, GTEx tissue expression, PubMed papers, and AlphaFold DB structure) on `/api/v1/genes*` and via two read-only MCP tools (`science_gene_search` and `science_gene_fetch`). See `https://science.edgepedia.org/credits` for sources, licenses, and credits info.

## Edgepedia 2.3.0

[Edgepedia 2.3.0](https://www.edgepedia.org/edgepedia/updates#2.3.0) (December 20, 2026) adds the complete Spanish edition covering all 521,111 articles with over 3.2 million in-text links, full Spanish topic and geography trees, localized Spanish URLs, and localized previews. All 521,111 articles are now available in Simplified Chinese, Arabic, Hindi, and Spanish, each with over 2.5 million in-text links, full topic and geography trees, localized URLs, and localized titles and summaries; over 2.0 million translations are stored across 31 languages. Pass `lang` on any encyclopedia MCP tool (`search`, `fetch`, `related`, `connect`, or `resolve`) or `?lang=` on encyclopedia `/api/v1/*` routes to retrieve localized titles, summaries, topics, and stored translations; search indexes all 521,111 Simplified Chinese, Arabic, Hindi, and Spanish titles alongside English and alternate names.

[Edgepedia 2.2.0](https://www.edgepedia.org/edgepedia/updates#2.2.0) (December 13, 2026) adds the full encyclopedia in Hindi, 2,047 new articles requested by readers, and updates to 1,968 more.

[Edgepedia 2.1.2](https://www.edgepedia.org/edgepedia/updates#2.1.2) (December 7, 2026) fixed 19,982 articles based on user-reported bugs.

[Edgepedia 2.1.1](https://www.edgepedia.org/edgepedia/updates#2.1.1) (December 4, 2026) expanded Arabic coverage to all 519,064 articles across all 7 topics (alongside full Simplified Chinese coverage from [Edgepedia 2.1.0](https://www.edgepedia.org/edgepedia/updates#2.1.0)), with over 2.8 million in-text links in each language, full Arabic topic and geography trees, localized Arabic previews, targeted quality and link fixes across 2,223 Simplified Chinese articles, and over 1.12 million stored translations across 31 languages (full corpora for additional languages are arriving over the coming weeks). Pass `lang` on any encyclopedia MCP tool (`search`, `fetch`, `related`, `connect`, or `resolve`) or `?lang=` on encyclopedia `/api/v1/*` routes to retrieve localized titles, summaries, topics, and stored translations; `fetch` options (`ids`, `section`, `max_tokens`, `query`, and `citations: false`) work across all 31 languages, and search indexes all 519,064 Simplified Chinese and 519,064 Arabic titles alongside English and alternate names.

The English corpus is Edgepedia 2.2.0, holding 521,111 articles; the API root and the MCP initialization report `corpus_version` 2.2.0.

Earlier releases: [Edgepedia updates](https://www.edgepedia.org/edgepedia/updates).

Inspect [the API root](https://www.edgepedia.org/api/v1) for current `corpus_version`, `corpus_updated`, and `release_notes` metadata. The MCP initialization instructions include the same metadata. Corpus releases and MCP package versions are independent: corpus 1.9 does not mean MCP package version 1.9.

## Connect

[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Edgepedia-0098FF?logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=edgepedia&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fwww.edgepedia.org%2Fmcp%22%7D) [![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=edgepedia&config=eyJ1cmwiOiJodHRwczovL3d3dy5lZGdlcGVkaWEub3JnL21jcCJ9)

**Claude Code**
```bash
claude mcp add --transport http edgepedia https://www.edgepedia.org/mcp
```

**Claude (web and desktop):** Customize → Connectors → + Add → Add custom connector → `https://www.edgepedia.org/mcp` (on Team and Enterprise plans, an Owner adds it in Organization settings → Connectors)

**ChatGPT** (web): open [ChatGPT Plugins](https://chatgpt.com/plugins), select + → Add custom MCP server, enter the name Edgepedia and the Server URL `https://www.edgepedia.org/mcp`, set Authentication to No authentication, then select Create as a plugin and install it. In a chat, type `@Edgepedia`.

**Cursor** (`~/.cursor/mcp.json`)
```json
{ "mcpServers": { "edgepedia": { "url": "https://www.edgepedia.org/mcp" } } }
```

**VS Code** (GitHub Copilot: `~/.copilot/mcp-config.json`, or `.mcp.json` at the workspace root)
```json
{ "mcpServers": { "edgepedia": { "type": "http", "url": "https://www.edgepedia.org/mcp", "tools": ["*"] } } }
```

**Google Antigravity** (App, CLI, or IDE extensions)
```bash
agy plugin install https://github.com/EdgePlat/edgepedia-mcp
```
Or add to `~/.gemini/config/mcp_config.json` (or `<workspace>/.agents/mcp_config.json`):
```json
{ "mcpServers": { "edgepedia": { "url": "https://www.edgepedia.org/mcp" } } }
```

**Gemini CLI** (listed in the [Gemini CLI Extension Gallery](https://geminicli.com/extensions))
```bash
gemini extensions install https://github.com/EdgePlat/edgepedia-mcp
```

**Google ADK** (Python, see [`examples/google_adk.py`](examples/google_adk.py))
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

**Any other client:** add `https://www.edgepedia.org/mcp` as a Streamable HTTP server.

## Tools

| Tool | Input | Returns |
|---|---|---|
| `search` | `query`: a subject's name (English or native script), not a question; `lang` (optional) | Matching articles: id, title, link, and the published summary, falling back to the article opening when no summary is available. Native-script titles (including all 521,111 Simplified Chinese, Arabic, Hindi, and Spanish articles, with Arabic definite-article `الـ` handling), alternate names, and misspellings work ("Zhu Yuanzhang" finds the Hongwu Emperor). Pass `lang` to return localized titles, summaries, links, and topic names. Words that name a topic ("science fiction writers") also return that topic. |
| `fetch` | `id` (or `ids`, up to 10): an article's or topic's id; `lang`, `section`, `max_tokens`, `query`, `citations` (all optional) | One article (or up to 10 articles) as Markdown, with its link, date, topic, license, and credit line. Pass `lang` for a stored translation in any of 31 languages (falls back to English if not yet translated). `section`, `max_tokens` (script-aware token budgeting), `query` (BM25 passage matching, including unspaced scripts such as Chinese, Japanese, Korean, and Thai), multi-id batching (`ids`), and `citations: false` work across all 31 languages. A topic's id lists its articles (localized when `lang` is set). |
| `related` | `id`: an article's id; `lang` (optional) | Articles related to it: its topic-mates, a few from each neighboring topic, and its geography neighbors, with localized titles, links, and topic names when `lang` is set. |
| `connect` | `from`, `to`: two article ids; `lang` (optional) | The shortest chain of in-text links from one article to the other (at most 6 hops), with the sentence that makes each hop and localized titles and links when `lang` is set. |
| `resolve` | `name`, `context` (optional), `lang` (optional) | Which article a name means (English or native script), with a confidence and the alternatives ("Jaguar" beside "British car maker" is Jaguar Land Rover; beside "big cat" it is the animal), localized when `lang` is set. |
| `dictionary_define` | `term`, `source_lang` (optional), `target_lang` (optional), `mode` (`"full"` or `"simple"`), `include_source` (optional) | **Call first** for known words, phrases, idioms, slang, synonyms, antonyms, plain-language (`mode: "simple"`) definitions, or bilingual translations across English, Simplified Chinese, Arabic, Hindi, and Spanish. Auto-detects Simplified Chinese, Arabic, and Hindi scripts when `source_lang` is omitted, resolves Traditional-to-Simplified Chinese, Arabic diacritics, aliases, and Pinyin/Hinglish/Arabizi in one call, and returns canonical `https://dictionary.edgepedia.org/...` links with a `credit` line. |
| `dictionary_search` | `query`, `source_lang` (optional), `target_lang` (optional), `limit` (1–20, default 10) | Prefix, alias, and romanization autocomplete for discovering headwords when you do not yet know the exact spelling. |
| `science_gene_search` | `query`, `fields` (optional), `include_text` (optional) | Find any of 19,302 human protein-coding genes by symbol (`BRCA1`), alias (`MEK1`), database ID (`HGNC`, `Ensembl`, `NCBI Gene`, `UniProt`), or name words. Returns sourced key facts, `https://science.edgepedia.org/genes/...` page URL, available data files, and release/credits metadata. |
| `science_gene_fetch` | `gene`, `file`, `match` (optional), `columns` (optional), `transcript` (optional), `rows`, `row_offset`, `limit`, `offset` | Read one of a gene's data files (`record.json`, `genomic.fa.gz`, `mane.cdna.fa`, `mane.cds.fa`, `mane.protein.fa`, `transcripts.fa.gz`, `proteins.fa.gz`, `exons.tsv`, `clinvar.tsv.gz`, `expression.tsv`, `papers.tsv`, `structure.pdb.gz`) paged by rows or characters with SHA-256 and credits metadata. |

All nine tools are annotated read-only (plus the `edgepedia://dictionary/{pair}/{slug}` resource template with `{pair}` and `{slug}` completion). Try asking:

- *When did Mount Fuji last erupt? Use Edgepedia.*
- *Define the Simplified Chinese idiom "怀璧其罪" in English using Edgepedia Dictionary.*
- *Give me a simple plain-language definition and synonyms for "ephemeral" on Edgepedia Dictionary.*
- *Look up the human gene BRCA1 on Edgepedia Science and show its top expressed tissues.*
- *What is Mwindo Fossae on Pluto? Use Edgepedia.*
- *Who was Zhu Yuanzhang? Use Edgepedia.*
- *How is Marie Curie connected to Mount Fuji? Use Edgepedia.*
- *Give me the credit line for Edgepedia's Marie Curie article.*

## Reference cards

Use the [reference-card builder](https://www.edgepedia.org/developers#reference-cards) to find an article, choose automatic, light, or dark appearance, and copy its embed code. Each card shows the title, complete published summary, Edgepedia credit, and a link to the full article. The optional sizing script adjusts the iframe height; without it, the card remains readable and scrollable.

The standalone [HTML example](examples/reference-card.html) embeds [Cantor's diagonal argument](https://www.edgepedia.org/embed/ep9kcz7eym?theme=auto), using canonical article ID `ep9kcz7eym`:

```html
<iframe data-edgepedia-card src="https://www.edgepedia.org/embed/ep9kcz7eym?theme=auto"
  title="Edgepedia: Cantor&#39;s diagonal argument" loading="lazy" referrerpolicy="no-referrer"
  sandbox="allow-scripts allow-same-origin allow-popups allow-popups-to-escape-sandbox"
  style="width:100%;height:360px;border:0"></iframe>
<script async src="https://www.edgepedia.org/assets/edgepedia-embed.js" referrerpolicy="no-referrer"></script>
```

## No MCP client?

- **Plain JSON API**, same reads: [www.edgepedia.org/developers](https://www.edgepedia.org/developers) ([OpenAPI](https://www.edgepedia.org/openapi.json)). Every article is also Markdown at its own address: [www.edgepedia.org/koala.md](https://www.edgepedia.org/koala.md).
- **Agent Skill:** [`skills/edgepedia/SKILL.md`](skills/edgepedia/SKILL.md) teaches an agent to use that API.
- **Examples** in [`examples/`](examples): `curl`, Python, JavaScript, and Google ADK (`McpToolset`).

## Open corpus and local-LLM harness

- **Downloadable English corpus (Edgepedia 2.2.0, four sizes — 50,000, 100,000, 200,000, or all 521,111 articles, as gzipped JSONL and Parquet):** [Hugging Face (`EdgePlat/edgepedia`)](https://huggingface.co/datasets/EdgePlat/edgepedia) · [www.edgepedia.org/downloads](https://www.edgepedia.org/downloads)
- **Local-LLM harness:** [github.com/EdgePlat/edgepedia-harness](https://github.com/EdgePlat/edgepedia-harness) — a Python 3.9+ standard-library-only harness that lets local and hosted chat models (llama.cpp, Ollama, LM Studio, vLLM, MLX, and OpenRouter) look facts up in Edgepedia online or offline over a downloaded corpus size.

## Limits

600 calls a minute and 100,000 a day per IP address, for the API and the MCP server alike. Please cache.

## License

Articles are under the [Edgepedia Community License 1.1](https://www.edgepedia.org/edgepedia/license) and Dictionary entries are under the [Edgepedia Community License 1.1](https://dictionary.edgepedia.org/license) (for Dictionary Entries): free with credit, commercial use included, and AI training is open to everyone. For other uses, organizations over USD 100 million in revenue or 100 million monthly users license separately. Show each article's or dictionary entry's `credit` line, with its link, wherever you show its text.

Edgepedia Science human gene pages and data files are **not** under the Edgepedia Community License 1.1. They aggregate upstream public bioinformatics databases under their respective licenses and attributions: See https://science.edgepedia.org/credits for sources, licenses, and credits info.

This repository's own files (documentation, configuration, and examples) are under the [MIT License](LICENSE).

## Links

- Read Edgepedia: [English](https://www.edgepedia.org/) · [Arabic (العربية)](https://www.edgepedia.org/ar/) · [Simplified Chinese (简体中文)](https://www.edgepedia.org/zh/) · [Hindi (हिन्दी)](https://www.edgepedia.org/hi/) · [Spanish (Español)](https://www.edgepedia.org/es/)
- Edgepedia Dictionary: [dictionary.edgepedia.org](https://dictionary.edgepedia.org/) (645,000+ entries, 20 bilingual pairs across English, Simplified Chinese, Arabic, Hindi, and Spanish)
- Edgepedia Science (Human Genes): [science.edgepedia.org/genes](https://science.edgepedia.org/genes) (19,302 human protein-coding genes, up to 12 data files per gene; [sources, licenses, and credits](https://science.edgepedia.org/credits))
- Download the English corpus: [Hugging Face (`EdgePlat/edgepedia`)](https://huggingface.co/datasets/EdgePlat/edgepedia) · [www.edgepedia.org/downloads](https://www.edgepedia.org/downloads)
- Local-LLM harness: [github.com/EdgePlat/edgepedia-harness](https://github.com/EdgePlat/edgepedia-harness)
- Edgepedia Books: [English](https://www.edgepedia.org/books) · [Arabic](https://www.edgepedia.org/ar/books) · [Simplified Chinese](https://www.edgepedia.org/zh/books) · [Hindi](https://www.edgepedia.org/hi/books) · [Spanish](https://www.edgepedia.org/es/books)
- Visual Retellings (sibling platform): [retellings.ai](https://retellings.ai/)
- What's new: [www.edgepedia.org/edgepedia/updates](https://www.edgepedia.org/edgepedia/updates)
- About Edgepedia: [www.edgepedia.org/edgepedia/about](https://www.edgepedia.org/edgepedia/about)
- Edgepedia offline, in EdgeChat: [www.edgechat.ai/download](https://www.edgechat.ai/download)
- Something broken? [Report it](https://www.edgechat.ai/bugreport), or open an issue here.
- Privacy: [www.edgepedia.org/edgepedia/privacy](https://www.edgepedia.org/edgepedia/privacy)
