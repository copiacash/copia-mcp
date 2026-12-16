<p align="center">
  <img src="assets/logo.png" alt="Copia" width="96" height="96">
</p>

# Copia MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-copiacash-copia-mcp-a11e50bd/badge.svg)](https://www.tensorblock.co/mcp/servers/github-copiacash-copia-mcp-a11e50bd)

Ask Claude, ChatGPT, Cursor, or any MCP client about your spending, and change your [Copia](https://copiacash.com) budget from the chat. Every change is shown to you as a preview first and only happens after you approve it.

Copia is a zero-based budgeting app with bank sync, receipt scanning, and bill tracking, in English and Spanish. This is a hosted, remote MCP server: there is nothing to install or run.

| | |
| --- | --- |
| Server URL | `https://api.copiacash.com/api/mcp` |
| Transport | Streamable HTTP |
| Auth | OAuth 2.1 (sign in with your Copia account) |
| Plan | A paid Copia plan ($4.99/month billed yearly, or $6.99 month to month) |

## Connect

**Claude** (claude.ai or Claude Desktop): in Settings → Connectors, add a custom connector with the server URL, then sign in to Copia.

**ChatGPT**: in Settings, turn on developer mode and add a custom connector with the server URL, then sign in to Copia.

**Cursor**: add this to `~/.cursor/mcp.json`, then sign in when Cursor asks.

```json
{
  "mcpServers": {
    "copia": { "url": "https://api.copiacash.com/api/mcp" }
  }
}
```

**VS Code**: add this to `.vscode/mcp.json` (or your user settings), then sign in when asked.

```json
{
  "servers": {
    "copia": { "type": "http", "url": "https://api.copiacash.com/api/mcp" }
  }
}
```

Full guide: [Use Copia from Claude, ChatGPT, or Cursor](https://copiacash.com/help/connect-ai-assistant).

## What you can ask

- "How much did I spend on groceries each month this year?"
- "What's left in my dining budget for December?"
- "Find that $113 Google Play charge."
- "Set my groceries budget for January to $600." (You approve a preview before anything changes.)
- "Copy December's budget to January."

## Tools

| Tool | What it does | Access |
| --- | --- | --- |
| `get_budget_summary` | Budget vs. actual spending for a month | Read |
| `recommend_subcategory_budget` | Suggests a budget amount from recent spending | Read |
| `run_metric_query` | Totals and breakdowns of transactions ("how much", "where", "when") | Read |
| `query_transactions` | Finds individual transactions that match a filter | Read |
| `add_budget` | Adds a budget for a subcategory and month | Write, previewed |
| `update_budget` | Changes a budget amount | Write, previewed |
| `remove_budget` | Removes a subcategory's budget for a month | Write, previewed |
| `apply_budget_plan` | Sets many budget amounts for a month at once | Write, previewed |
| `update_budget_sheet` | Sets a month's expected income or savings | Write, previewed |
| `copy_budget` | Copies one month's budget to another | Write, previewed |
| `set_subcategory_allocation_bucket` | Puts a subcategory in the needs, wants, or savings bucket (50/30/20) | Write, previewed |

Every write tool works in two steps: the first call returns a preview, the assistant shows it to you, and the change happens only when you approve. Write tools are marked `destructiveHint: true`, so clients also ask before running them.

## Permissions and privacy

When you connect, you choose which scopes the assistant gets:

- `budget:read`: read your budgets
- `budget:write`: change your budgets
- `transactions:read`: read and search your transactions

The assistant never sees your bank login or your Copia password, and it cannot move money, connect accounts, or change transactions. Remove the connector in your assistant's settings to revoke access; it stops within about a minute.

[Privacy policy](https://copiacash.com/privacy) · [Terms](https://copiacash.com/terms)

## Support

Email [support@copiacash.com](mailto:support@copiacash.com) or open an issue in this repository.

This repository holds the server's public listing and docs. Copia's source code is not open source.
