# Portfolio Reference

Deep reference for Kalshi portfolio endpoints. Code examples use Python for illustration; adapt to your language.

> **REQUIRED BACKGROUND:** Examples reference a `kalshi_request(method, path, ...)` helper that signs and sends HTTP requests. See `authentication.md` for signing implementation.

---

## Balance

`GET /portfolio/balance`

Returns current account balance and portfolio value. Supports optional `subaccount` query parameter to get a specific subaccount's balance.

| Field | Type | Description |
|---|---|---|
| `balance` | integer | Available balance in cents |
| `portfolio_value` | integer | Total portfolio value in cents |
| `updated_ts` | string | Last updated timestamp |

---

## Positions

`GET /portfolio/positions`

Returns `market_positions[]` and `event_positions[]`.

### MarketPosition Fields

| Field | Type | Description |
|---|---|---|
| `ticker` | string | Market ticker |
| `position_fp` | string | Fixed-point position size. Negative = net NO, positive = net YES |
| `total_traded_dollars` | string | Total dollars traded in this market |
| `market_exposure_dollars` | string | Current dollar exposure |
| `realized_pnl_dollars` | string | Realized profit/loss in dollars |
| `fees_paid_dollars` | string | Total fees paid in dollars |
| `last_updated_ts` | string | Last updated timestamp |

### EventPosition Fields

| Field | Type | Description |
|---|---|---|
| `event_ticker` | string | Event ticker |
| `total_cost_dollars` | string | Total cost in dollars |
| `total_cost_shares_fp` | string | Total cost in shares (fixed-point) |
| `event_exposure_dollars` | string | Current event-level exposure in dollars |
| `realized_pnl_dollars` | string | Realized profit/loss in dollars |
| `fees_paid_dollars` | string | Total fees paid in dollars |

### Filter Parameters

| Parameter | Description |
|---|---|
| `ticker` | Filter by specific market ticker |
| `event_ticker` | Filter by parent event ticker |
| `count_filter` | `position` (only open positions) or `total_traded` (any traded) |
| `subaccount` | Subaccount index (0 = primary) |
| `cursor` | Pagination cursor |
| `limit` | Page size (max 1000) |

> **Note:** Settled positions no longer appear in this endpoint. Use `GET /portfolio/settlements` to retrieve them.

### Python Example: Fetch Balance and All Positions

```python
# Fetch balance
balance = kalshi_request("GET", "/portfolio/balance")
print(f"Available: ${balance['balance'] / 100:.2f}")
print(f"Portfolio: ${balance['portfolio_value'] / 100:.2f}")

# Fetch balance for a specific subaccount
sub_balance = kalshi_request("GET", "/portfolio/balance", params={"subaccount": 1})
print(f"Subaccount 1: ${sub_balance['balance'] / 100:.2f}")

# Fetch all positions with pagination
all_market_positions = []
all_event_positions = []
cursor = None

while True:
    params = {"limit": 1000}
    if cursor:
        params["cursor"] = cursor

    data = kalshi_request("GET", "/portfolio/positions", params=params)

    all_market_positions.extend(data.get("market_positions", []))
    all_event_positions.extend(data.get("event_positions", []))

    cursor = data.get("cursor")
    if not cursor:
        break

# Display market positions
for pos in all_market_positions:
    direction = "YES" if float(pos["position_fp"]) > 0 else "NO"
    size = abs(float(pos["position_fp"]))
    print(f"{pos['ticker']}: {size} {direction} contracts "
          f"(exposure: {pos['market_exposure_dollars']}, "
          f"pnl: {pos['realized_pnl_dollars']})")

# Display event-level positions
for ep in all_event_positions:
    print(f"Event {ep['event_ticker']}: "
          f"cost={ep['total_cost_dollars']}, "
          f"exposure={ep['event_exposure_dollars']}")
```

---

## Fills (User Trades)

`GET /portfolio/fills`

Returns your executed trades. Max 200 per page.

### Fill Fields

| Field | Type | Description |
|---|---|---|
| `fill_id` | string | Unique fill identifier |
| `order_id` | string | Associated order ID |
| `ticker` | string | Market ticker |
| `side` | string | `yes` or `no` |
| `action` | string | `buy` or `sell` |
| `count_fp` | string | Filled quantity (fixed-point) |
| `yes_price_dollars` | string | YES price in dollars |
| `no_price_dollars` | string | NO price in dollars |
| `is_taker` | boolean | Whether this fill was taker side |
| `fee_cost` | string | Fee charged for this fill |
| `created_time` | string | Fill timestamp |
| `subaccount_number` | integer | Subaccount that owns this fill |

### Filter Parameters

| Parameter | Description |
|---|---|
| `ticker` | Filter by market ticker |
| `order_id` | Filter by order ID |
| `min_ts` | Fills after this timestamp |
| `max_ts` | Fills before this timestamp |
| `cursor` | Pagination cursor |
| `limit` | Page size (max 200) |

### Python Example: Get Recent Fills for a Specific Market

```python
ticker = "PRES-2028-R"

fills = kalshi_request("GET", "/portfolio/fills", params={
    "ticker": ticker,
    "limit": 50,
})

for fill in fills.get("fills", []):
    taker_str = "taker" if fill["is_taker"] else "maker"
    print(f"[{fill['created_time']}] {fill['action'].upper()} "
          f"{fill['count_fp']} {fill['side'].upper()} @ "
          f"${fill['yes_price_dollars']} "
          f"({taker_str}, fee: {fill['fee_cost']})")
```

---

## Settlements

`GET /portfolio/settlements`

Returns settled positions. Max 200 per page.

### Settlement Fields

| Field | Type | Description |
|---|---|---|
| `ticker` | string | Market ticker |
| `event_ticker` | string | Parent event ticker |
| `market_result` | string | `yes`, `no`, `scalar`, or `void` |
| `yes_count_fp` | string | YES contracts held at settlement (fixed-point) |
| `no_count_fp` | string | NO contracts held at settlement (fixed-point) |
| `yes_total_cost_dollars` | string | Total cost of YES contracts in dollars |
| `no_total_cost_dollars` | string | Total cost of NO contracts in dollars |
| `revenue` | integer | Payout in cents |
| `settled_time` | string | Settlement timestamp |
| `fee_cost` | string | Settlement fees |
| `value` | integer | Single YES contract payout in cents |

### Filter Parameters

| Parameter | Description |
|---|---|
| `ticker` | Filter by market ticker |
| `event_ticker` | Filter by event ticker |
| `min_ts` | Settlements after this timestamp |
| `max_ts` | Settlements before this timestamp |
| `cursor` | Pagination cursor |
| `limit` | Page size (max 200) |

---

## Subaccounts

| Method | Path | Description |
|---|---|---|
| `POST` | `/portfolio/subaccounts` | Create subaccount (up to 32 total) |
| `GET` | `/portfolio/subaccounts/balances` | Get all subaccount balances |
| `POST` | `/portfolio/subaccounts/transfer` | Transfer funds between subaccounts |
| `GET` | `/portfolio/subaccounts/transfers` | Transfer history |
| `GET` | `/portfolio/subaccounts/netting` | Get netting settings (per-subaccount) |
| `PUT` | `/portfolio/subaccounts/netting` | Update netting settings |

### Python Example: Create Subaccount and Transfer Funds

```python
# Create a new subaccount
subaccount = kalshi_request("POST", "/portfolio/subaccounts", json={
    "name": "strategy-alpha",
})
sub_number = subaccount["subaccount"]["subaccount_number"]
print(f"Created subaccount #{sub_number}")

# Check all subaccount balances
balances = kalshi_request("GET", "/portfolio/subaccounts/balances")
for bal in balances.get("subaccount_balances", []):
    print(f"  Subaccount #{bal['subaccount_number']}: "
          f"${bal['balance'] / 100:.2f}")

# Transfer $50 from primary (0) to new subaccount
kalshi_request("POST", "/portfolio/subaccounts/transfer", json={
    "from_subaccount": 0,
    "to_subaccount": sub_number,
    "amount": 5000,  # cents
})
print(f"Transferred $50.00 to subaccount #{sub_number}")

# Check transfer history
transfers = kalshi_request("GET", "/portfolio/subaccounts/transfers")
for t in transfers.get("transfers", []):
    print(f"  [{t['created_time']}] #{t['from_subaccount']} -> "
          f"#{t['to_subaccount']}: ${t['amount'] / 100:.2f}")
```

---

## Settlement / Resolution Flow

Markets progress through these statuses:

```
initialized -> inactive -> active -> closed -> determined -> finalized
                                                    |
                                                    +-> disputed -> amended -> finalized
```

### market_result Values

| Result | Meaning |
|---|---|
| `yes` | Market resolved YES; YES holders receive $1.00 per contract |
| `no` | Market resolved NO; NO holders receive $1.00 per contract |
| `scalar` | Scalar market; payout determined by settlement value |
| `void` | Market voided; all contracts refunded at cost |

### Settlement Payout Rules

- Payouts round **down** to whole cents per contract.
- Fractional remainders become fees (always less than $0.01 per contract).

---

## Resting Order Value

| Method | Path | Description |
|---|---|---|
| `GET` | `/portfolio/summary/total_resting_order_value` | Total value of all resting orders (FCM only) |

---

## FCM Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/fcm/orders` | FCM orders (filter by `subtrader_id`) |
| `GET` | `/fcm/positions` | FCM positions (filter by `subtrader_id`) |

---

## Incentives

| Method | Path | Description |
|---|---|---|
| `GET` | `/incentive_programs` | Available incentive programs |
