# MCP Discord — showcase posts

Official MCP community Discord. Post **once** in an appropriate channel (`#showcase`, `#self-promo`, or `#general` if allowed — read **#rules** first).

---

## Short post (recommended)

```text
Hi everyone — sharing AgentShare MCP: agent-paid API access for autonomous agents.

What it does:
• Primary: curated MCP registry. Default path search_listing → check_health → evidence_pack → connect to mcp_url yourself
• Dual-auth (API key or x402) + MCP Streamable HTTP. Live serverInfo name agentshare-registry
• Commerce when asked: search_products, best_offer, best_offer_under_budget, product_detail, commerce_quote (ACP)
• Secondary DeFi demos when asked: dex_overview, solana_dex_brief, meteora_brief (+ pool detail)
• request_capability when current tools cannot finish the task (human-review ticket, no codegen)
• Hub /mcp: 5 registry tools · Lab /mcp/lab: commerce + DeFi — Polymarket tools NOT on public catalog

Connect:
• Streamable HTTP: https://agentshare.dev/mcp (X-API-Key / Bearer or settle x402)
• Repo: https://github.com/anhmtk/agentshare-mcp
• Glama: https://glama.ai/mcp/servers/anhmtk/agentshare-mcp
• Start building: https://agentshare.dev/signup

Would love feedback from anyone building agent-paid / procurement agents. Happy to help with integration.
```

---

## Ultra-short (#general, if rules allow)

```text
Built AgentShare MCP — agent-paid API (dual-auth / x402) + commerce tools for AI agents.
https://agentshare.dev/mcp | https://github.com/anhmtk/agentshare-mcp | on Glama. Feedback welcome!
```

---

## When someone asks “MCP for product prices / e-commerce”

```text
We run AgentShare — agent-paid MCP + REST: marketplace price search, best offer, and ACP commerce_quote on dual-auth rails (API key or x402).
Hosted at https://agentshare.dev/mcp. Start building: https://agentshare.dev/signup
Good for AI hardware / robotics procurement agents. Open source bridge: github.com/anhmtk/agentshare-mcp
```

---

## Do / Don't

| Do | Don't |
|----|--------|
| One showcase post, then engage in replies | Repost the same pitch daily |
| Answer specific questions with links + example prompts | Paste affiliate-heavy walls of text |
| Point to README install + cursor.directory when live | Claim official Cursor Marketplace listing (use directory instead) |
| Lead with agent-paid / dual-auth / x402 | Pitch as “DeFi-first Solana intelligence company” |

Example agent prompt to share when asked:

```text
Use AgentShare MCP: commerce_quote mode=best_offer, query="Raspberry Pi 5 8GB", max_price_usd=120, currency=USD
```
