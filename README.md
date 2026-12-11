<p align="center">
  <strong>简体中文</strong> · <a href="README.en.md">English</a>
</p>

# Yunoc 公开 MCP 服务（`com.yunoc/site`）

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.yunoc%2Fsite-2B53C4)](https://registry.modelcontextprotocol.io/v0.1/servers/com.yunoc%2Fsite/versions/latest)
[![MCP Protocol](https://img.shields.io/badge/MCP-2025--11--25-1F7A8C)](https://www.yunoc.com/mcp/server-card)
[![Transport](https://img.shields.io/badge/Transport-Streamable%20HTTP-2E7D32)](https://www.yunoc.com/mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[Yunoc](https://www.yunoc.com/)（企业级跨境安全连接服务）公开只读远程 **Model Context Protocol (MCP)** 服务接入与文档仓库。

本仓库提供远程 MCP 端点配置片段、官方注册表清单（`server.json`）以及官网全部公开安装指南与排障文档索引。连接本服务**无需账号登录、无需 API 密钥、无需本地安装运行环境**，支持 AI 助手与开发者直接读取最新在售套餐及公开页面的 Markdown 正文。

---

## 远程服务端点

| 项目 | 配置值 |
| --- | --- |
| **官方 Registry 标识** | `com.yunoc/site` |
| **远程接入地址** | `https://www.yunoc.com/mcp` |
| **传输协议** | Streamable HTTP（无状态 `POST`，JSON-RPC 2.0） |
| **支持协议版本** | `2025-11-25`、`2025-06-18`、`2025-03-26` |
| **鉴权方式** | 无需鉴权（仅返回官网公开只读信息） |
| **Server Card（SEP-2127）** | `https://www.yunoc.com/mcp/server-card` |
| **Well-Known Server Card** | `https://www.yunoc.com/.well-known/mcp/server-card.json` |
| **官方网站** | `https://www.yunoc.com/` |

---

## 快速接入

### Claude Code

```bash
claude mcp add --transport http yunoc https://www.yunoc.com/mcp
```

### VS Code（`.vscode/mcp.json`）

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

### Cursor / Windsurf / 通用 Streamable HTTP 客户端

```json
{
  "mcpServers": {
    "yunoc": {
      "url": "https://www.yunoc.com/mcp"
    }
  }
}
```

### 命令行快速验证（`curl`）

```bash
# 1. 初始化握手
curl -s -X POST https://www.yunoc.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}'

# 2. 查看可用工具列表
curl -s -X POST https://www.yunoc.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'

# 3. 查询在售套餐（默认返回中文，传入 "en" 返回英文）
curl -s -X POST https://www.yunoc.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"list_plans","arguments":{"lang":"zh"}}}'
```

---

## 可用工具一览

全部工具均为严格只读（`readOnlyHint: true`、`openWorldHint: false`），仅返回官网已公开发布的信息。

| 工具名称 | 功能说明 | 参数 |
| --- | --- | --- |
| `list_plans` | 查询当前在售套餐列表：套餐 ID、名称、计费方式（月付 / 流量包）、人民币标价、流量额度、重置周期与同时在线设备规则。 | `lang`（`"zh"` \| `"en"`，可选，默认 `"zh"`） |
| `list_pages` | 列出官网全部 30 个公开页面的规范路径、标题与链接（涵盖套餐说明、分平台配置指南、连接模式、常见排障、FAQ、下载与条款）。 | `lang`（`"zh"` \| `"en"`，可选，默认 `"zh"`） |
| `get_page` | 将 `list_pages` 返回的任意公开页面以干净的 Markdown 格式返回，与官网实时内容保持同源。 | `path`（必填，如 `"/plans"`、`"/guide/windows"`、`"/help/connect"`），`lang`（`"zh"` \| `"en"`，可选，默认 `"zh"`） |

---

## 配套开放发现与智能体接入端点

除 MCP 外，`www.yunoc.com` 同时支持以下面向 AI 智能体与搜索引擎的开放标准：

- **Official MCP Registry**：https://registry.modelcontextprotocol.io/v0.1/servers/com.yunoc%2Fsite/versions/latest
- **Glama MCP Connector**：https://glama.ai/mcp/connectors/com.yunoc/site
- **Markdown 内容协商**：向 `llms.txt` 中的任意公开页面发送 `Accept: text/markdown` 请求头即可直接获取 Markdown 正文。
- **Agent Skills 发现索引**：https://www.yunoc.com/.well-known/agent-skills/index.json （含 `choose-plan`、`buy-plan`、`setup-guide`、`troubleshoot-connection`）
- **公开 OpenAPI 3.1 与 API 目录**：https://www.yunoc.com/.well-known/api-catalog · https://www.yunoc.com/api/v1/site/public/openapi.json
- **智能体接入说明（`auth.md`）**：https://www.yunoc.com/auth.md
- **LLM 站点索引**：https://www.yunoc.com/llms.txt · https://www.yunoc.com/llms-full.txt （英文版：`https://www.yunoc.com/llms-full.txt?lang=en`）
- **DNS-AID（已通过 DNSSEC 校验）**：`_mcp._agents.www.yunoc.com` 与 `_mcp._agents.yunoc.com` 的 `SVCB` 记录

---

## 公开指南与排障文档索引

查看 [docs/guides-and-troubleshooting.md](docs/guides-and-troubleshooting.md) 获取官网全部 30 个中英文公开页面（套餐选型、各平台安装指南、连接模式对比与常见排障）的结构化目录（[English index](docs/guides-and-troubleshooting.en.md)）。

---

## 安全与隐私边界

- 本 MCP 端点**仅提供官网已公开发布的页面与套餐目录信息**。
- **不涉及**用户账号、订单记录、账单数据或任何个人连接凭据。
- 调用本服务的 AI 助手不得向用户索要网站登录密码、支付信息或个人连接配置。
- 隐私政策：https://www.yunoc.com/privacy · 服务条款：https://www.yunoc.com/terms

## 开源许可

本仓库中的文档与清单文件基于 [MIT License](LICENSE) 协议发布。
