---
name: extra-inbox-guard
description: Prompt-Injection Firewall & Email/Web Sanitizer MCP Server for AI Agents (x402 pay-per-call)
homepage: https://extra-inbox-guard.extra-toolforge-4fba.workers.dev
mcp_url: https://extra-inbox-guard.extra-toolforge-4fba.workers.dev/mcp
registry_id: io.github.bgdnkor/extra-inbox-guard
---

# Extra Inbox Guard Skill

Connect via MCP Streamable HTTP at `https://extra-inbox-guard.extra-toolforge-4fba.workers.dev/mcp` or discover REST x402 routes at `https://extra-inbox-guard.extra-toolforge-4fba.workers.dev/.well-known/x402`.

| Tool | Price | Description |
|---|---|---|
| `inbox_guard_demo` | Free | Sample prompt-injection verdict & sanitized output |
| `inbox_guard_scan` | `$0.03` USDC (Base/Solana) | Full threat verdict, risk score, detected injection patterns (hidden HTML, fake system prompts, wallet-swap & exfiltration attempts) |
| `inbox_guard_sanitize` | `$0.05` USDC (Base/Solana) | Threat verdict + stripped safe text ready to pass to an LLM |

`initialize`, `tools/list`, and `inbox_guard_demo` (`GET /v1/demo`) are free. Paid calls return x402 v2 payment requirements ($0.03–$0.05 USDC on Base or Solana; retry with `PAYMENT-SIGNATURE` or MCP `_meta["x402/payment"]`).
