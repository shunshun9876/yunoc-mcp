<p align="center">
  <a href="README.md">简体中文</a> · <strong>English</strong>
</p>

# Yunoc Public MCP Server (`com.yunoc/site`)

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.yunoc%2Fsite-2B53C4)](https://registry.modelcontextprotocol.io/v0.1/servers/com.yunoc%2Fsite/versions/latest)
[![MCP Protocol](https://img.shields.io/badge/MCP-2025--11--25-1F7A8C)](https://www.yunoc.com/mcp/server-card)
[![Transport](https://img.shields.io/badge/Transport-Streamable%20HTTP-2E7D32)](https://www.yunoc.com/mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Public, read-only remote **Model Context Protocol (MCP)** server for [Yunoc](https://www.yunoc.com/?lang=en) — an enterprise-grade cross-border secure connection service.

This repository provides connection documentation, client configuration snippets, registry metadata (`server.json`), and an index of public setup and troubleshooting guides for AI assistants and developers. No authentication, API key, or local runtime installation is required to connect.

---

## Remote Endpoint

| Field | Value |
| --- | --- |
| **Registry Name** | `com.yunoc/site` |
| **Remote URL** | `https://www.yunoc.com/mcp` |
| **Transport** | Streamable HTTP (stateless `POST`, JSON-RPC 2.0) |
| **Protocol Versions** | `2025-11-25`, `2025-06-18`, `2025-03-26` |
| **Authentication** | None (public read-only data) |
| **Server Card (SEP-2127)** | `https://www.yunoc.com/mcp/server-card` |
| **Well-Known Server Card** | `https://www.yunoc.com/.well-known/mcp/server-card.json` |
| **Website** | `https://www.yunoc.com/?lang=en` |

---

## Quick Start

### Claude Code

```bash
claude mcp add --transport http yunoc https://www.yunoc.com/mcp
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "yunoc": {
      "type": "http",
      "url": "https://www.yunoc.com/mcp"
    }
  }
}
```

### Cursor / Windsurf / Generic Streamable HTTP Clients

```json
{
  "mcpServers": {
    "yunoc": {
      "url": "https://www.yunoc.com/mcp"
    }
  }
}
```

### Quick Verification (`curl`)

```bash
# 1. Initialize handshake
curl -s -X POST https://www.yunoc.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}'

# 2. List available tools
curl -s -X POST https://www.yunoc.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'

# 3. Query public plans in English (defaults to "zh" when omitted)
curl -s -X POST https://www.yunoc.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"list_plans","arguments":{"lang":"en"}}}'
```

---

## Available Tools

All tools are strictly read-only (`readOnlyHint: true`, `openWorldHint: false`) and return only publicly published website information.

| Tool | Description | Arguments |
| --- | --- | --- |
| `list_plans` | List currently available plans with plan ID, name, billing type (`monthly` / `one_time`), list price in CNY, data allowance, reset schedule, and simultaneous device rules. | `lang` (`"zh"` \| `"en"`, optional, defaults to `"zh"`) |
| `list_pages` | List all 30 public website pages with their canonical paths, titles, and URLs (pricing, device setup guides, routing modes, troubleshooting, FAQ, downloads, policies). | `lang` (`"zh"` \| `"en"`, optional, defaults to `"zh"`) |
| `get_page` | Fetch any public page from `list_pages` as clean Markdown converted directly from the live page content. | `path` (string, required; e.g. `"/plans"`, `"/guide/windows"`, `"/help/connect"`), `lang` (`"zh"` \| `"en"`, optional) |

---

## Complementary Discovery & Agent-Ready Endpoints

In addition to MCP, `www.yunoc.com` supports open web standards for AI agents and crawlers:

- **Official MCP Registry**: https://registry.modelcontextprotocol.io/v0.1/servers/com.yunoc%2Fsite/versions/latest
- **Glama MCP Connector**: https://glama.ai/mcp/connectors/com.yunoc/site
- **Markdown Content Negotiation**: Send `Accept: text/markdown` to any public page listed in `llms.txt` to receive Markdown directly.
- **Agent Skills Index**: https://www.yunoc.com/.well-known/agent-skills/index.json (`choose-plan`, `buy-plan`, `setup-guide`, `troubleshoot-connection`)
- **Public OpenAPI 3.1 & API Catalog**: https://www.yunoc.com/.well-known/api-catalog · https://www.yunoc.com/api/v1/site/public/openapi.json
- **Agent Policy (`auth.md`)**: https://www.yunoc.com/auth.md
- **LLM Sitemaps**: https://www.yunoc.com/llms.txt · https://www.yunoc.com/llms-full.txt (English: `https://www.yunoc.com/llms-full.txt?lang=en`)
- **DNS-AID (DNSSEC validated)**: `SVCB` records at `_mcp._agents.www.yunoc.com` and `_mcp._agents.yunoc.com`

---

## Public Guides & Troubleshooting Index

See [docs/guides-and-troubleshooting.en.md](docs/guides-and-troubleshooting.en.md) for a curated index of setup guides, routing mode comparisons, and troubleshooting references on `www.yunoc.com` ([简体中文目录](docs/guides-and-troubleshooting.md)).

---

## Security & Privacy Boundaries

- This MCP endpoint serves **only publicly published pages and plan catalog data**.
- It does **not** access user accounts, orders, billing records, or personal connection credentials.
- Agents using these tools must never ask users to paste account passwords, payment credentials, or personal connection settings into prompts.
- Privacy Policy: https://www.yunoc.com/privacy?lang=en · Terms of Service: https://www.yunoc.com/terms?lang=en

## License

Documentation and manifest files in this repository are released under the [MIT License](LICENSE).
