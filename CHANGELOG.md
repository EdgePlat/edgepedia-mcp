# Changelog

## 1.3.0 (2026-12-25)
- Bumped `ai.edgechat/edgepedia` to `1.3.0` across `server.json`, `plugin.json`, and `gemini-extension.json`, and republished to the Official MCP Registry with `ai.edgechat/tools-sha256: c7cb6351a02998a97ea8495e3b1679ac5bd3a1a3d3dc7a99f8426da49b46b801` covering all nine live read-only tools across Encyclopedia, Edgepedia Dictionary (`v1.0.0`), and Edgepedia Science Genes (`v1.0.0`).
- Added `dictionary_define` and `dictionary_search` read-only MCP tools plus the `edgepedia://dictionary/{pair}/{slug}` resource template (with context-aware `{pair}` and `{slug}` completion) and matching `/api/v1/dictionary*` REST endpoints (`source_lang` and `target_lang` parameters with Simplified Chinese, Arabic, and Hindi script auto-detection, plain-language `mode: "simple"` filtering both explicit and hate-speech senses, and canonical `https://dictionary.edgepedia.org/...` links and credit).
- Documented `science_gene_search` and `science_gene_fetch` read-only MCP tools and `/api/v1/genes*` REST endpoints covering 19,302 human protein-coding genes on Edgepedia Science (`v1.0.0`).
- Updated `README.md`, `README.ar.md`, `README.zh-CN.md`, `README.hi.md`, `README.es.md`, `skills/edgepedia/SKILL.md` (expanding `## Security Note` to cover encyclopedia articles, human gene records/files, and dictionary definitions, examples, and entries), `llms-install.md`, `plugin.json`, `gemini-extension.json`, `examples/curl.sh`, `examples/client.mjs`, `examples/client.py`, `examples/google_adk.py`, and `server.json`.

## Edgepedia 2.3.0 docs sync — 2026-12-20
- Updated `README.md`, `README.ar.md`, `README.zh-CN.md`, `README.hi.md`, and `skills/edgepedia/SKILL.md` for Edgepedia 2.3.0 (the complete Spanish edition covering all 521,111 articles with over 3.2 million in-text links, full Spanish topic and geography trees, localized Spanish URLs, and localized previews: all 521,111 articles in Simplified Chinese, Arabic, Hindi, and Spanish, and over 2.0 million stored translations across 31 languages), and added `README.es.md`. MCP server version (`1.2.4`) and `ai.edgechat/tools-sha256` are unchanged.

## Documentation update — 2026-12-14
- Documentation only. The DOI badge in all four READMEs now points at the all-versions (concept) DOI `10.5281/zenodo.23121635`. The Google ADK example in `README.md` and `examples/google_adk.py` uses the model id `gemini-flash-latest`. The `search` row in `README.md` counts all 521,111 Simplified Chinese, Arabic, and Hindi titles, and its Links section adds the About page. The Claude (web and desktop), ChatGPT, and VS Code (GitHub Copilot, `mcpServers`) connection steps follow the vendors' current pages. `README.ar.md`, `README.zh-CN.md`, and `README.hi.md` are brought level with `README.md`. MCP server version (`1.2.4`) and `ai.edgechat/tools-sha256` are unchanged.

## Edgepedia 2.2.0 docs sync — 2026-12-13
- Updated `README.md`, `README.ar.md`, `README.zh-CN.md`, and `skills/edgepedia/SKILL.md` for Edgepedia 2.2.0 (the full encyclopedia in Hindi, 2,047 new articles requested by readers, and updates to 1,968 more: all 521,111 articles in Simplified Chinese, Arabic, and Hindi, and over 1.6 million stored translations across 31 languages), added `README.hi.md`, and updated the descriptions in `plugin.json` and `gemini-extension.json`. MCP server version (`1.2.4`) and `ai.edgechat/tools-sha256` are unchanged.

## 1.2.4 (2026-12-12)
- Bumped `ai.edgechat/edgepedia` to `1.2.4` across `server.json`, `plugin.json`, and `gemini-extension.json`, and republished to the Official MCP Registry with `ai.edgechat/tools-sha256: 430cc00e278b0bc111efd5410363769d2509ef5ae3378a8f7296ef4d33fc344f` for the multilingual MCP, API, and search parity update below.

## Multilingual MCP, API, and search parity — 2026-12-12
- Added optional `lang` support across all five MCP tools (`search`, `fetch` including `topic:` listings, `related`, `connect`, and `resolve`), all core REST `/api/v1/*` routes, and A2A search.
- Upgraded non-English `fetch` slicing across all 31 languages: unspaced-script (Chinese, Japanese, Korean, and Thai) passage matching (`query`), Devanagari combining-mark preservation, Arabic definite-article `الـ` matching, and script-aware `max_tokens` budgeting.
- Rebuilt the live search index (`search_index_v3_full`) to index all 519,064 Simplified Chinese and 519,064 Arabic preview titles alongside English and alternate names (with Arabic `الـ` fallback).
- Updated `README.md` (removing the stale "Optional (English)" restriction), `README.ar.md`, `README.zh-CN.md`, `skills/edgepedia/SKILL.md`, and `server.json` (`ai.edgechat/tools-sha256: 430cc00e278b0bc111efd5410363769d2509ef5ae3378a8f7296ef4d33fc344f`; package version initially remained `1.2.3` pending the `1.2.4` registry publish).

## README — 2026-12-07
- The README names Edgepedia 2.1.2 (December 7, 2026) as the current release: «Edgepedia 2.1.2 fixed 19,982 articles based on user-reported bugs.» The server itself is unchanged.

## Edgepedia 2.1.1 docs sync — 2026-12-04
- Updated `README.md` and `skills/edgepedia/SKILL.md` for Edgepedia 2.1.1 (full Arabic coverage of all 519,064 articles with over 2.8 million in-text links, full Arabic trees, and localized Arabic previews, targeted fixes across 2,223 Simplified Chinese articles, and over 1.12 million stored translations across 31 languages). MCP server version (`1.2.3`) and `ai.edgechat/tools-sha256` are unchanged.

## 1.2.3 (2026-11-28)
- Republished `ai.edgechat/edgepedia` 1.2.3 to the Official MCP Registry with the live `lang`-enabled `fetch` tool digest (`ai.edgechat/tools-sha256: 6e3f5de63d12070b74829511828b50dd6bd3f64ef806a8f38eee567dc3d4bb86`) across `server.json`, `plugin.json`, and `gemini-extension.json`.
- Added explicit untrusted-data security guidance to `skills/edgepedia/SKILL.md` and `glama.json` maintainer verification.

## Edgepedia 2.1 docs & tools digest sync — 2026-11-28
- Updated `README.md` and `skills/edgepedia/SKILL.md` for Edgepedia 2.1.0 (full Simplified Chinese coverage of all 519,064 articles with over 2.8 million in-text links, and over 719,000 stored translations across 31 languages).
- Synced `server.json` `ai.edgechat/tools-sha256` to match the live `lang`-enabled `fetch` tool listing served by `https://www.edgepedia.org/mcp`.

## Google ADK example — 2026-11-28
- Added [`examples/google_adk.py`](examples/google_adk.py) and a Google ADK `McpToolset` (`StreamableHTTPConnectionParams`) quick-start snippet in `README.md`, verified live against `https://www.edgepedia.org/mcp`.

## Antigravity plugin & Edgepedia 2.0 docs — 2026-11-28
- Added native Google Antigravity plugin bundle (`plugin.json`, `mcp_config.json`, and `assets/logo.svg` using the official Edgepedia mark) for `agy plugin install https://github.com/EdgePlat/edgepedia-mcp` and Antigravity Marketplace readiness.
- Updated `README.md`, `skills/edgepedia/SKILL.md`, and `gemini-extension.json` for Edgepedia 2.0 (31 languages, 243,000+ translated articles, and `lang` parameter support on `fetch` and `/api/v1/articles/{slug}`).

## 1.2.2 (2026-11-22)
- The server's address is `https://www.edgepedia.org/mcp`, and the registry entry now names it (the earlier address, `https://www.edgechat.ai/mcp`, answers a redirect to it). Tools and behavior are unchanged; the registry entry, `server.json` (with the current tools digest), and the Gemini extension are at 1.2.2.

## README — 2026-11-11
- The README names Edgepedia 1.9.2 (November 11, 2026) as the current release: references corrected, Simplified Chinese applied uniformly, and mention counts for search ranking. The server itself is unchanged.

## README — 2026-11-01
- The README names Edgepedia 1.9.1 (November 1, 2026) as the current release: plots back behind the Spoilers section in 24,257 film and series articles. The server itself is unchanged.

## 1.2.1 (2026-10-31)
- The server's instructions and its two search descriptions say "more than 500,000 articles" (Edgepedia 1.9.0 holds 519,064). Tools and behavior are unchanged; the registry entry, `server.json` (with its new tools digest), and the Gemini extension are at 1.2.1.

## README — 2026-10-31
- The README names Edgepedia 1.9.0 (October 31, 2026) as the current release and points to the updates page for earlier ones; the README and the skill say "more than 500,000 articles".

## README — 2026-10-21
- The README names Edgepedia 1.8.0 (October 21, 2026) as the current release and points to the updates page for earlier ones. The server itself is unchanged.

## 1.2.0 (2026-10-07)
- Three new tools: `related` (an article's topic-mates, neighboring topics, and geography neighbors), `connect` (the shortest chain of in-text links between two articles, with the sentence behind each hop), and `resolve` (which article a name means, with a confidence and the alternatives).
- `search` reaches further results with `limit` and `page`, can stay under one topic, and falls back to article text when no title matches. `fetch` takes up to 10 ids at once, one section, a token budget, or only the passages that match a query.
- Results pass their own output schemas, so strict clients accept them. The server also offers prompts, resource templates, and completion.
- Registry entry and this repository at 1.2.0.

## 1.0.2 — 2026-10-03
- Gemini CLI extension (`gemini-extension.json`). The server itself is unchanged.

## 1.0.1 — 2026-10-02
- Registry entry links this repository and the Edgepedia icon. The server itself is unchanged.

## 1.0.0 — 2026-09-20
- `search` and `fetch`, read-only, at `https://www.edgechat.ai/mcp`. Listed in the official MCP Registry as `ai.edgechat/edgepedia`.
