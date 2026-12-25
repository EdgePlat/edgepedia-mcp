# Installing the Edgepedia MCP server

Edgepedia's MCP server is hosted. Nothing installs or runs locally, and it needs no key or account. It serves Edgepedia Encyclopedia (521,000+ cited articles across 31 languages), Edgepedia Science Genes (19,302 human protein-coding genes with downloadable sequence, variant, expression, and literature files), and Edgepedia Dictionary (645,000+ monolingual entries and 20 bilingual pairs across English, Simplified Chinese, Arabic, Hindi, and Spanish).

- Address: `https://www.edgepedia.org/mcp`
- Transport: Streamable HTTP

## Cline

Add this to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "edgepedia": {
      "type": "streamableHttp",
      "url": "https://www.edgepedia.org/mcp",
      "disabled": false
    }
  }
}
```

## Check it works

- **Encyclopedia:** Call `search` with `{"query": "Mount Fuji"}`. The first result has the id `mount-fuji`. Then call `fetch` with `{"id": "mount-fuji"}`: it returns the article as Markdown, with a `credit` line to show with any text you quote.
- **Dictionary:** Call `dictionary_define` with `{"term": "怀璧其罪", "source_lang": "zh", "target_lang": "en"}` (or `{"term": "ephemeral", "mode": "simple"}`): it returns structured definitions or bilingual equivalents, a canonical `https://dictionary.edgepedia.org/...` link, and a `credit` line.
- **Human genes:** Call `science_gene_search` with `{"query": "BRCA1"}` to retrieve key facts, links, and available files, then call `science_gene_fetch` to read sequence, ClinVar, expression, or literature tables (see `https://science.edgepedia.org/credits` for sources, licenses, and credits info).

## Offline corpus and local-LLM harness

To run local models (llama.cpp, Ollama, LM Studio, vLLM, or MLX) against Edgepedia online or completely offline:

- Harness repository: `https://github.com/EdgePlat/edgepedia-harness`
- Downloadable English corpus (four sizes, gzipped JSONL and Parquet): `https://huggingface.co/datasets/EdgePlat/edgepedia` and `https://www.edgepedia.org/downloads`
