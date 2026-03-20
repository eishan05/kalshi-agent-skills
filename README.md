# Kalshi Trading Skill for Claude Code

Gives Claude Code deep knowledge of the Kalshi prediction market API — authentication, trading, market data, streaming, portfolio management, and institutional FIX protocol. Claude writes code for you in Python, TypeScript, or any language.

## Install

Ask Claude Code:

> Install the Kalshi trading skill from https://github.com/eishan05/kalshi-agent-skills

Or manually:

```bash
git clone https://github.com/eishan05/kalshi-agent-skills.git ~/.claude/skills/kalshi-trading
```

## Setup

Set your Kalshi API credentials:

```bash
export KALSHI_ENV=demo                        # "demo" (default) or "prod"
export KALSHI_API_KEY_ID=your-api-key-id      # from kalshi.com/account/profile
export KALSHI_PRIVATE_KEY_PATH=/path/to/key.pem
```

Get API keys from [kalshi.com/account/profile](https://kalshi.com/account/profile) (production) or [demo.kalshi.co](https://demo.kalshi.co) (demo).

## What's Inside

`SKILL.md` loads first with auth, core patterns, pricing, fees, and quick reference. Detailed reference files load on demand:

- **authentication.md** — RSA-PSS signing, key management, WebSocket auth
- **order-patterns.md** — Order CRUD, batch, amend, cancel, pricing, self-trade prevention
- **market-data.md** — Markets, events, series, orderbook, pagination, search
- **websocket.md** — WebSocket protocol, channels, reconnection, error codes
- **portfolio.md** — Positions, balance, fills, settlements, subaccounts
- **advanced-trading.md** — Order groups, RFQ/quotes
- **multivariate.md** — Multivariate event collections
- **historical-data.md** — Live/historical data boundary and cutoff routing
- **fix-protocol.md** — FIX protocol (institutional, FIXT.1.1/FIX50SP2)

## API Specs

- **OpenAPI:** https://docs.kalshi.com/openapi.yaml
- **AsyncAPI:** https://docs.kalshi.com/asyncapi.yaml
- **Docs:** https://docs.kalshi.com/welcome
