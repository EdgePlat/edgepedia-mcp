# Installing the Edgepedia MCP server

Edgepedia's MCP server is hosted. Nothing installs or runs locally, and it needs no key or account.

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

Call `search` with `{"query": "Mount Fuji"}`. The first result has the id `mount-fuji`. Then call `fetch` with `{"id": "mount-fuji"}`: it returns the article as Markdown, with a `credit` line to show with any text you quote.

## Offline corpus and local-LLM harness

To run local models (llama.cpp, Ollama, LM Studio, vLLM, or MLX) against Edgepedia online or completely offline:

- Harness repository: `https://github.com/EdgePlat/edgepedia-harness`
- Downloadable English corpus (four sizes, gzipped JSONL and Parquet): `https://huggingface.co/datasets/EdgePlat/edgepedia` and `https://www.edgepedia.org/downloads`
