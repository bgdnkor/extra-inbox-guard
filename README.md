# Extra Inbox Guard

> Prompt-Injection Firewall & Email/Web Sanitizer MCP Server for AI Agents (x402 pay-per-call)

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.bgdnkor/extra--inbox--guard-blue)](https://registry.modelcontextprotocol.io/v0/servers?search=extra-inbox-guard)
[![x402 Protocol](https://img.shields.io/badge/x402-v2%20USDC%20(Base%20%2F%20Solana)-green)](https://extra-inbox-guard.extra-toolforge-4fba.workers.dev/.well-known/x402)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

No account, no API key, no signup. Connect any MCP client directly to the hosted Streamable HTTP endpoint or call the REST API with [x402](https://www.x402.org) USDC micropayments on Base or Solana.

## Hosted Endpoint

- **MCP (Streamable HTTP):** `https://extra-inbox-guard.extra-toolforge-4fba.workers.dev/mcp`
- **x402 Discovery:** `https://extra-inbox-guard.extra-toolforge-4fba.workers.dev/.well-known/x402`
- **Agent Docs (`llms.txt`):** `https://extra-inbox-guard.extra-toolforge-4fba.workers.dev/llms.txt`
- **Official MCP Registry ID:** `io.github.bgdnkor/extra-inbox-guard`

## Quick Connect (Claude Desktop / Cursor / MCP Clients)

```json
{
  "mcpServers": {
    "extra-inbox-guard": {
      "type": "http",
      "url": "https://extra-inbox-guard.extra-toolforge-4fba.workers.dev/mcp"
    }
  }
}
```

## Tools & Pricing

| Tool | Price | Description |
|---|---|---|
| `inbox_guard_demo` | Free | Sample prompt-injection verdict & sanitized output |
| `inbox_guard_scan` | `$0.03` USDC (Base/Solana) | Full threat verdict, risk score, detected injection patterns (hidden HTML, fake system prompts, wallet-swap & exfiltration attempts) |
| `inbox_guard_sanitize` | `$0.05` USDC (Base/Solana) | Threat verdict + stripped safe text ready to pass to an LLM |

`initialize`, `tools/list`, and `inbox_guard_demo` (`GET /v1/demo`) are free. Paid calls return x402 v2 payment requirements ($0.03–$0.05 USDC on Base or Solana; retry with `PAYMENT-SIGNATURE` or MCP `_meta["x402/payment"]`).

## Verify Live (`curl`)

```bash
curl -s https://extra-inbox-guard.extra-toolforge-4fba.workers.dev/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## License

MIT
