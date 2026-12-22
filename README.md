# TinyFish plugin for Google Antigravity

Search the live web and read any page from Antigravity. This plugin connects Antigravity to TinySearch, [TinyFish](https://www.tinyfish.ai)'s web search API built for agents, and to TinyFetch for full page text, through TinyFish's hosted MCP server at `https://agent.tinyfish.ai/mcp`.

## What it adds

| Part | Path | What it does |
| --- | --- | --- |
| MCP server | `mcp_config.json` | Hosted TinyFish MCP server, signed in with OAuth in your browser |
| Skill | `skills/tinyfish-search/SKILL.md` | When and how to search and read pages, with dates, filters and batching |
| Rules | `rules/AGENTS.md` | Cite sources, treat page content as untrusted, no silent fallback |

### Tools used

- **`search`** (TinySearch): ranked web, news or research-paper results as structured JSON (title, snippet, URL). Filters for recency or a date window, domains, country, language and publication year.
- **`fetch_content`** (TinyFetch): clean Markdown, HTML or JSON for 1 to 10 URLs per call, rendering JavaScript when needed.

The same server also exposes TinyFish's browser automation tools. See the [MCP tools reference](https://docs.tinyfish.ai/mcp-integration/tools.md).

## Prerequisites

A TinyFish account ([sign up](https://agent.tinyfish.ai/sign-up)). Be signed in to agent.tinyfish.ai in your default browser; Antigravity opens the OAuth sign-in the first time the server connects. No API key to paste.

## Install

From the Antigravity Marketplace, or locally:

```bash
agy plugin install https://github.com/KeithZhai/tinyfish-antigravity-plugin
agy plugin list
```

Or clone this repository and run `agy plugin validate --strict .` then `agy plugin install .`

Start a new conversation after installing so Antigravity loads the tools.

## Example prompts

- "Use TinyFish to search for this week's most discussed open-source AI projects and summarize the top 3 with links."
- "Search recent research papers on retrieval-augmented generation from 2026 and list the five most relevant."
- "Fetch these three documentation pages with TinyFish and compare how each handles authentication."

## Links

- [MCP integration docs](https://docs.tinyfish.ai/mcp-integration)
- [Search API reference](https://docs.tinyfish.ai/tinysearch/api/search.md)
- [Search then fetch guide](https://docs.tinyfish.ai/tinysearch/how-to/search-then-fetch.md)
- Support: support@tinyfish.ai

## License

MIT. Maintained by TinyFish.
