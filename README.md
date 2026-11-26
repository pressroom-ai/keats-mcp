# Keats MCP server

[![mcptry](https://mcptry.com/badge/com.getkeats/keats)](https://mcptry.com/servers/com.getkeats/keats)
[![Keats MCP connector](https://glama.ai/mcp/connectors/com.getkeats/keats/badges/score.svg)](https://glama.ai/mcp/connectors/com.getkeats/keats)

<img src="logo.png" alt="Keats" width="96" align="right">

**Get your brand named when buyers ask AI what to buy, and let your AI agent do the work.**

Your buyers now ask ChatGPT, Gemini, Perplexity and the other major AI assistants which product to choose. [Keats](https://getkeats.com) asks them the same buying questions every week and shows where they name a rival instead of you, and which pages they read before they answered. Every gap comes with its fix written out. Then Keats proves whether the fix worked, against the questions you didn't touch.

Connect your agent (Claude, Cursor, or any MCP client) and it can read the week, pick the top fix, draft the page, file the ticket and report what moved. Nothing goes live without a person.

This repository holds the connection details and a Claude Code plugin. The server is hosted by Keats at `https://getkeats.com/mcp`; its code is not here.

## What your agent can do

- **See where you're left out:** each week's numbers for a brand or an offering, beside your rivals, with the change against the question's normal swing (`get_brand_read`, `get_weekly_read`).
- **Know what to fix first:** a ranked list of action cards, each with a brief: the target questions, what each assistant says now, the pages it cites, and the acceptance criteria (`list_brand_actions`, `get_brief`).
- **Get the fix drafted:** a ready-to-edit page, page update or fact fix from the brief (`draft_from_brief`).
- **Prove it worked:** report a change live and Keats reads it at about three and five weeks against the questions you didn't touch (`complete_action`, `list_evaluations`).
- **Close the week:** file each card once in your tracker and write the week's summary (`link_ticket`, `get_summary`).
- **Read the evidence:** every answer word for word, the pages cited, and how the assistants describe you (`list_answers`, `list_citations`, `get_perception`).

100+ tools in all: every operation in the Keats app, the same as the [REST API](https://getkeats.com/docs/api). The server's instructions teach the method, and four prompts run the workflows agents use most: `weekly_cycle`, `weekly_review`, `work_action` and `tune_prompts`.

## Connect

1. Start a Keats workspace at [getkeats.com](https://getkeats.com): 14-day free trial, no card required. Every plan includes the MCP server and the API.
2. In the app, create a key under **Settings → API keys** (read, or read-write, for one workspace).
3. Add the server to your client:

**Claude Code**

```sh
claude mcp add --transport http keats https://getkeats.com/mcp --header "Authorization: Bearer $KEATS_API_KEY"
```

Or install it as a plugin, which reads the key from `KEATS_API_KEY`:

```sh
claude plugin marketplace add pressroom-ai/keats-mcp
claude plugin install keats@keats
```

**Cursor, Claude Desktop, Windsurf and other MCP clients**

```json
{
  "mcpServers": {
    "keats": {
      "type": "http",
      "url": "https://getkeats.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEATS_API_KEY" }
    }
  }
}
```

Then ask: *"Run this week's Keats cycle for our brand and file a ticket for every card."*

## Details

- Transport: Streamable HTTP, remote, at `https://getkeats.com/mcp`.
- Auth: `Authorization: Bearer <key>`, a workspace API key. A read key can't change anything; a read-write key's changes are rate-limited and written to the workspace's audit log.
- Official MCP Registry: [`com.getkeats/keats`](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.getkeats/keats).
- Setup guide: [getkeats.com/docs/agents](https://getkeats.com/docs/agents). API reference: [getkeats.com/docs/api](https://getkeats.com/docs/api). For agents: [getkeats.com/llms.txt](https://getkeats.com/llms.txt).
- Security: [getkeats.com/security](https://getkeats.com/security).
- Support: support@getkeats.com

Keats is a product of [PressRoom](https://pressroom.ai), Inc. The files in this repository are MIT-licensed; the service is covered by the [Keats terms](https://getkeats.com/terms).
