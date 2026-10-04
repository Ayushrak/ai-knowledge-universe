---
id: mcp-discovery-001
domain: [llm, mcp]
role: [ai-engineer, ai-architect, backend]
level: [beginner, production]
updated: 2026-10-04
source: [official-docs, community]
tags: [mcp, model-context-protocol, discovery, registry, servers, tools]
---

# MCP Discovery Websites — Top 5

> Single folder for MCP server discovery: official registry + 4 community marketplaces.
> Use these to find, compare, and install Model Context Protocol (MCP) servers.

## 1. What / Why

MCP servers connect LLMs to tools/data (files, DBs, APIs, browsers).
These 5 websites are the fastest way to discover production-ready servers instead of building from scratch.

## 2. The 5 Websites

### 1. Official MCP Registry
- **URL:** https://registry.modelcontextprotocol.io/
- **What:** Official centralized metadata repository for MCP servers (preview since Sept 2025).
- **Backed by:** Anthropic, GitHub, PulseMCP, Microsoft.
- **Use for:** Source of truth, `server.json` metadata, REST API for clients/aggregators, namespace verification (reverse-DNS like `io.github.user/server`).
- **Docs:** https://modelcontextprotocol.io/registry/about
- **GitHub:** https://github.com/modelcontextprotocol/registry

### 2. Smithery
- **URL:** https://smithery.ai/
- **Servers:** https://smithery.ai/servers
- **What:** Largest MCP marketplace + unified gateway with managed auth.
- **Use for:** One-click install, OAuth/credential handling, observability, `npx -y smithery setup`, publish once-run anywhere.
- **Note:** Now part of Arcade.dev.

### 3. Glama
- **URL:** https://glama.ai/mcp/servers
- **What:** Open-source MCP registry with ~95k servers (updated daily), quality/license/maintenance scores.
- **Use for:** Deep search by category/hosting, compare npm downloads, find official vs community servers, one-click hosted deployment.
- **API:** `GET /v1/servers` — https://glama.ai/mcp/servers

### 4. PulseMCP
- **URL:** https://www.pulsemcp.com/servers
- **What:** Daily-updated directory (~22k servers) with trending, categories, visitor stats.
- **Use for:** Trending discovery (Figma, Notion, GitHub, Slack, Postgres, etc.), filter by `community / official-providers / remote`, client compatibility check.
- **Submit:** Via site Submit button (currently paused during ingestion rework — check banner).

### 5. mcp.so
- **URL:** https://mcp.so/
- **What:** Community-driven MCP marketplace — discover by name, category, tag, runtime, integration.
- **Use for:** Featured picks, Top categories (Developer Tools, AI & Agents, Cloud & Infra, Memory & Knowledge), copy-paste `mcpServers` JSON config for Claude Desktop / VSCode / Goose / 5ire.
- **Submit:** https://mcp.so/ via Submit button.

## 3. Quick Comparison

| Site | Type | Count (2026) | Best for |
|------|------|--------------|----------|
| Official Registry | official source-of-truth | growing (preview) | publishing, API, verification |
| Smithery | marketplace + gateway | 1000s | auth-handled install, prod agents |
| Glama | directory + hosting | ~95k | quality scores, deep search |
| PulseMCP | directory | ~22k | trending, popularity stats |
| mcp.so | marketplace | 1000s | categories, one-click config |

## 4. How to Use (AI Engineer Workflow)

1. Start at Official Registry for verified name (`io.github.user/server`).
2. Search Smithery / Glama / PulseMCP / mcp.so for popularity, docs, and install config.
3. Install example (Claude Desktop `claude_desktop_config.json`):
```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/Users/username/Desktop"]
    }
  }
}
```
4. Smithery shortcut: `npx smithery auth login` then `npx smithery mcp add notion`

## 5. References
- https://registry.modelcontextprotocol.io/
- https://smithery.ai/
- https://glama.ai/mcp/servers
- https://www.pulsemcp.com/servers
- https://mcp.so/
