# Manifeste agent skills

Agent skills for AI assistants (Claude Code, Claude, Codex, Cursor and other tools that read `SKILL.md`) from [Manifeste](https://getmanifeste.com/), the free "3 numbers, 1 verdict" margin calculator for online sellers.

| Skill | What it does |
|---|---|
| [ecommerce-profit-margin](skills/ecommerce-profit-margin/SKILL.md) | What a seller really keeps per sale on TikTok Shop, Amazon, Etsy, eBay or Shopify, after VAT, fees, creator commission and returns, with a GO / RISKY / NO-GO verdict |

## Install
```bash
npx skills add doubleveilecom/manifeste-skills
```
Or copy `skills/ecommerce-profit-margin/` into your skills folder (for Claude Code: `~/.claude/skills/`).

## Live calculator for AI assistants (MCP)
`https://getmanifeste.com/mcp` — no sign-in, read-only tools `calculate_margin` and `compare_channels`. Listed in the official MCP registry as `com.getmanifeste/manifeste`. Setup guide: https://getmanifeste.com/en/connector/

Manifeste estimates; it promises no sales or earnings. Default fees are starting assumptions: the platform's official fee page is the reference.

License: MIT
