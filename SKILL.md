---
name: kalshi-trading
description: Invoke immediately when the user mentions Kalshi, kalshi-python, kalshi-python-sync, kalshi-python-async, kalshi-typescript, KXBTC, or any Kalshi market ticker. Also invoke for Kalshi-related tasks: RSA-PSS authentication issues (401 errors, signing), Kalshi order placement (batch or single), Kalshi WebSocket streaming, Kalshi FIX protocol, Kalshi candlestick/historical data, or Kalshi portfolio tracking. Covers the full Kalshi prediction market API — REST, WebSocket, and FIX. Do NOT use for other exchanges (Binance, Polymarket, etc.) or general API/WebSocket work unrelated to Kalshi.
---

# Kalshi Prediction Market Trading API

Kalshi is a CFTC-regulated prediction market (event contracts exchange). This skill covers authentication, trading, market data, streaming, and portfolio management. Code examples in reference files use Python — adapt to the user's language.

## API Configuration

| Environment | REST API | WebSocket |
|---|---|---|
| Production | `https://api.elections.kalshi.com/trade-api/v2` | `wss://api.elections.kalshi.com/trade-api/ws/v2` |
| Demo | `https://demo-api.kalshi.co/trade-api/v2` | `wss://demo-api.kalshi.co/trade-api/ws/v2` |

The production hostname contains "elections" for historical reasons — it serves **all** Kalshi markets (sports, economics, weather, etc.), not just elections.

**Always default to demo** unless the user explicitly requests production.

**Machine-readable specs:** OpenAPI at `https://docs.kalshi.com/openapi.yaml`, AsyncAPI at `https://docs.kalshi.com/asyncapi.yaml`.

## Authentication

RSA-PSS with SHA-256. Three headers on every request:

| Header | Value |
|---|---|
| `KALSHI-ACCESS-KEY` | API key ID (UUID from dashboard) |
| `KALSHI-ACCESS-TIMESTAMP` | Milliseconds since epoch |
| `KALSHI-ACCESS-SIGNATURE` | Base64 RSA-PSS signature of `{timestamp}{METHOD}{path}` |

Sign the path **without** query params. See `authentication.md` for full signing implementation.

## Rate Limits

| Tier | Read/sec | Write/sec |
|---|---|---|
| Basic | 20 | 10 |
| Advanced | 30 | 30 |
| Premier | 100 | 100 |
| Prime | 400 | 400 |

Exceeding limits returns HTTP 429. Check tier: `GET /account/limits`. Write-counted operations: CreateOrder, CancelOrder, AmendOrder, DecreaseOrder, BatchCreateOrders, BatchCancelOrders (each cancel = 0.2 writes).

## Setup

**Environment variables:** `KALSHI_ENV` ("demo"/"prod"), `KALSHI_API_KEY_ID`, `KALSHI_PRIVATE_KEY_PATH`.

**SDKs (optional):**

| Language | Package | Install |
|---|---|---|
| Python (sync) | `kalshi-python-sync` | `pip install kalshi-python-sync` |
| Python (async) | `kalshi-python-async` | `pip install kalshi-python-async` |
| TypeScript | `kalshi-typescript` | `npm install kalshi-typescript` |

Or use raw HTTP with RSA-PSS signing — see `authentication.md`.

> **Warning:** The Python `kalshi-python` package is deprecated. Use `kalshi-python-sync` or `kalshi-python-async`.

## Fixed-Point Pricing and Fractional Contracts

Kalshi uses fixed-point string fields for precision:

- **`*_dollars` fields** — dollar amounts as strings, up to 6 decimal places (e.g., `"0.650001"`)
- **`*_fp` fields** — contract counts as strings with 2 decimal places (e.g., `"10.50"`)
- **Legacy `yes_price`/`no_price`** — integer cents (1-99). Prefer `_dollars` variants for new code.

### Price Level Structures

Each market has a `price_level_structure` and `price_ranges` defining valid price increments:

| Structure | Behavior |
|---|---|
| `linear_cent` | $0.01 tick across $0-$1.00 |
| `deci_cent` | $0.001 tick across $0-$1.00 |
| `tapered_deci_cent` | $0.001 below $0.10 and above $0.90; $0.01 between |

Check the market's `tick_size` and `price_ranges[].step` to determine valid price levels.

## Core Pattern: Place an Order

```
POST /portfolio/orders
```

```json
{
  "ticker": "PRES-2028-R",
  "side": "yes",
  "action": "buy",
  "count": 10,
  "yes_price_dollars": "0.65",
  "client_order_id": "my-unique-id-001"
}
```

Response: `{ "order": { "order_id": "...", "status": "resting", ... } }`

Only **limit orders** are supported (market order type was removed Feb 2026).

## Core Pattern: Read Orderbook

```
GET /markets/{ticker}/orderbook
```

Response:

```json
{
  "orderbook_fp": {
    "yes_dollars": [["0.40", "100.00"], ["0.45", "50.00"]],
    "no_dollars": [["0.50", "80.00"], ["0.55", "30.00"]]
  }
}
```

Each entry is `[price_dollars_string, count_fp_string]`. Arrays are ascending — best bid is the **last** element. YES best bid + NO best bid = $1.00 (reciprocal relationship).

## Core Pattern: Balance & Positions

```
GET /portfolio/balance
```

Response: `{ "balance": 10000, "portfolio_value": 5000 }` — values in **cents** (divide by 100 for dollars).

```
GET /portfolio/positions
```

Response: `{ "market_positions": [{ "ticker": "...", "position_fp": "10.00", ... }] }` — positive = YES, negative = NO.

## Fees

- **Trade fee:** rounded **up** to nearest $0.0001 (centicent)
- **Rounding fee:** sub-cent adjustment ($0.0000-$0.0099) to restore cent alignment
- **Rebate:** refunded accumulated rounding overpayment (whole-cent multiples)
- **Net fee:** trade fee + rounding fee - rebate (always >= $0.00)
- **Settlement:** payouts round **down** to nearest cent; fractional remainders become fees

## Common Mistakes

- Sign path **without** query params (`/trade-api/v2/portfolio/orders`, not `...?limit=5`)
- Provide exactly **one** of `count`/`count_fp` and exactly **one** of `yes_price_dollars`/`no_price_dollars`
- `balance` is in **cents** — divide by 100 for dollars
- Orderbook arrays are ascending — best bid is `[-1]`, not `[0]`
- Only limit orders exist — no market orders
- Check `price_level_structure` and `tick_size` before placing orders on subpenny markets

## Order Fields

`ticker`, `side` ("yes"/"no"), `action` ("buy"/"sell"), `count`/`count_fp` (one), `yes_price_dollars`/`no_price_dollars` (one, up to 6 decimals), `time_in_force` ("good_till_canceled"/"fill_or_kill"/"immediate_or_cancel"), `expiration_ts` (Unix ms), `client_order_id`, `post_only`, `reduce_only`, `self_trade_prevention_type`, `order_group_id`, `cancel_order_on_pause`, `buy_max_cost`, `subaccount` (0-32). Details: `order-patterns.md`.

## Market Statuses

`initialized` -> `inactive` -> `active` -> `closed` -> `determined` -> `finalized`

With possible intermediate steps: `determined` -> `disputed` -> `amended` -> `finalized`

## WebSocket

Channels: `ticker`, `trade`, `orderbook_delta`, `market_lifecycle_v2`, `multivariate` (public); `fill`, `user_orders`, `market_positions`, `communications`, `order_group_updates` (private). Commands: `subscribe`, `unsubscribe`, `update_subscription`, `list_subscriptions`. See `websocket.md` for connection auth, field schemas, and examples.

## Reference Files (load on demand)

- **authentication.md** — Signing code, key management, WebSocket auth, rate limits
- **order-patterns.md** — Order CRUD, batch, amend, cancel, pricing, self-trade prevention
- **market-data.md** — Markets, events, series, orderbook, pagination, search
- **websocket.md** — Channels, delta handling, reconnection, error codes
- **portfolio.md** — Positions, balance, fills, settlements, subaccounts
- **advanced-trading.md** — Order groups, RFQ/quotes
- **multivariate.md** — Multivariate event collections
- **historical-data.md** — Live/historical data boundary and cutoff routing
- **fix-protocol.md** — FIX protocol (institutional, FIXT.1.1/FIX50SP2)
