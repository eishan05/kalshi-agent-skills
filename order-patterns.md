# Order Patterns Reference

Deep reference for Kalshi order operations. Code examples use Python for illustration; adapt to your language.

> **REQUIRED BACKGROUND:** Examples reference a `kalshi_request(method, path, ...)` helper that signs and sends HTTP requests. See `authentication.md` for signing implementation.

---

## Create Order

`POST /portfolio/orders`

Limit: 200,000 open orders per user. Only limit orders are supported (market order type was removed Feb 2026).

### Request Body Fields

| Field | Type | Required | Notes |
|---|---|---|---|
| `ticker` | string | Yes | Market ticker (e.g., `PRES-2028-R`) |
| `side` | `"yes"` / `"no"` | Yes | Which side of the contract |
| `action` | `"buy"` / `"sell"` | Yes | Buy or sell contracts |
| `client_order_id` | string | No | UUID4 for idempotent deduplication |
| `count` | integer >= 1 | No* | Whole contract count |
| `count_fp` | string | No* | Fixed-point with 2 decimal places for fractional contracts (e.g., `"10.50"`) |
| `yes_price` | integer 1-99 | No** | YES price in cents (legacy, prefer `yes_price_dollars`) |
| `no_price` | integer 1-99 | No** | NO price in cents (legacy, prefer `no_price_dollars`) |
| `yes_price_dollars` | string | No** | YES price as dollar string, up to 6 decimal places for subpenny (e.g., `"0.65"`, `"0.650001"`) |
| `no_price_dollars` | string | No** | NO price as dollar string, up to 6 decimal places (e.g., `"0.35"`) |
| `time_in_force` | string | No | `good_till_canceled` (default), `fill_or_kill`, `immediate_or_cancel` |
| `expiration_ts` | integer | No | Unix timestamp in milliseconds; order auto-cancels at this time |
| `buy_max_cost` | integer | No | Maximum total cost in cents; enables fill-or-kill behavior |
| `post_only` | boolean | No | Reject if order would immediately match (ensures maker fee) |
| `reduce_only` | boolean | No | Only reduce an existing position, never increase |
| `self_trade_prevention_type` | string | No | `taker_at_cross` or `maker` (see Self-Trade Prevention below) |
| `order_group_id` | string | No | Group ID to associate related orders |
| `cancel_order_on_pause` | boolean | No | Automatically cancel this order if the exchange pauses |
| `subaccount` | integer 0-32 | No | Subaccount index; `0` = primary account |

\* Provide `count` OR `count_fp`, not both.

\*\* Provide exactly ONE price field (`yes_price`, `no_price`, `yes_price_dollars`, or `no_price_dollars`).

### Response (201)

Full Order object:

```json
{
  "order": {
    "order_id": "abc-123",
    "status": "resting",
    "ticker": "PRES-2028-R",
    "client_order_id": "my-unique-id-001",
    "side": "yes",
    "action": "buy",
    "yes_price_dollars": "0.65",
    "no_price_dollars": "0.35",
    "place_count": 10,
    "remaining_count": 10,
    "count_fp": "10.00",
    "remaining_count_fp": "10.00",
    "initial_count_fp": "10.00",
    "fill_count_fp": "0.00",
    "taker_fill_cost_dollars": "0.00",
    "maker_fill_cost_dollars": "0.00",
    "taker_fees_dollars": "0.00",
    "maker_fees_dollars": "0.00",
    "order_group_id": "",
    "subaccount_number": 0,
    "cancel_order_on_pause": false,
    "created_time": "2026-03-20T12:00:00Z",
    "updated_time": "2026-03-20T12:00:00Z",
    "expiration_time": null
  }
}
```

Key status values: `resting` (on book), `canceled`, `executed` (fully filled).

### Error Codes

| Code | Meaning |
|---|---|
| 400 | Invalid request (bad field values, missing required fields) |
| 401 | Authentication failure |
| 409 | Duplicate `client_order_id` |
| 429 | Rate limited |
| 500 | Internal server error |

### Python Example

```python
import uuid

# Buy 10 YES contracts at $0.65
order = kalshi_request("POST", "/portfolio/orders", json={
    "ticker": "PRES-2028-R",
    "side": "yes",
    "action": "buy",
    "count": 10,
    "yes_price_dollars": "0.65",
    "time_in_force": "good_till_canceled",
    "client_order_id": str(uuid.uuid4()),
})

o = order["order"]
print(f"Order ID: {o['order_id']}")
print(f"Status:   {o['status']}")
print(f"Cost:     ${o['cost'] / 100:.2f}")
```

---

## Time-in-Force Behavior

| Type | Behavior | Use Case |
|---|---|---|
| `good_till_canceled` | Rests on the book until filled, manually cancelled, or expired via `expiration_ts` | Default for limit orders you want to leave open |
| `fill_or_kill` | Must fill the entire quantity immediately or the whole order is cancelled | All-or-nothing execution; no partial fills |
| `immediate_or_cancel` | Fills whatever quantity is available immediately, cancels the remainder | When you want best-effort partial fills without resting |

---

## Batch Create Orders

`POST /portfolio/orders/batched`

Submit up to 20 orders in a single request. Requires **Advanced** tier or higher.

Each order in the batch is processed independently -- partial success is possible. One order failing does not roll back the others.

### Python Example

```python
import uuid

orders = [
    {
        "ticker": "PRES-2028-R",
        "side": "yes",
        "action": "buy",
        "count": 5,
        "yes_price_dollars": "0.60",
        "client_order_id": str(uuid.uuid4()),
    },
    {
        "ticker": "PRES-2028-R",
        "side": "yes",
        "action": "buy",
        "count": 5,
        "yes_price_dollars": "0.55",
        "client_order_id": str(uuid.uuid4()),
    },
    {
        "ticker": "PRES-2028-R",
        "side": "no",
        "action": "buy",
        "count": 10,
        "no_price_dollars": "0.40",
        "client_order_id": str(uuid.uuid4()),
    },
]

result = kalshi_request("POST", "/portfolio/orders/batched", json={"orders": orders})

for entry in result["orders"]:
    cid = entry["client_order_id"]
    if entry.get("error"):
        print(f"FAILED  {cid}: {entry['error']}")
    else:
        o = entry["order"]
        print(f"OK      {cid}: order_id={o['order_id']} status={o['status']}")
```

---

## Get Orders

`GET /portfolio/orders`

Retrieve your orders with optional filters. Cursor-paginated, max 200 per page.

### Query Parameters

| Parameter | Type | Notes |
|---|---|---|
| `ticker` | string | Filter by market ticker |
| `event_ticker` | string | Filter by event ticker(s), comma-separated, max 10 |
| `status` | string | Filter by status (`resting`, `canceled`, `executed`) |
| `min_ts` | integer | Minimum creation timestamp (Unix seconds) |
| `max_ts` | integer | Maximum creation timestamp (Unix seconds) |
| `subaccount` | integer | Subaccount index |
| `cursor` | string | Pagination cursor from previous response |
| `limit` | integer | Page size, max 200 |

### Python Example

```python
# Get all resting orders for a specific market
params = {
    "ticker": "PRES-2028-R",
    "status": "resting",
    "limit": 200,
}
result = kalshi_request("GET", "/portfolio/orders", params=params)

for o in result["orders"]:
    print(f"{o['order_id']}: {o['action']} {o['count']} {o['side']} @ "
          f"${o.get('yes_price', 0) / 100:.2f}")

# Paginate through all results
cursor = result.get("cursor")
while cursor:
    params["cursor"] = cursor
    result = kalshi_request("GET", "/portfolio/orders", params=params)
    for o in result["orders"]:
        print(f"{o['order_id']}: {o['action']} {o['count']} {o['side']}")
    cursor = result.get("cursor")
```

---

## Get Single Order

`GET /portfolio/orders/{order_id}`

Returns the full Order object for a specific order.

```python
order_id = "abc-123"
result = kalshi_request("GET", f"/portfolio/orders/{order_id}")
o = result["order"]
print(f"Status: {o['status']} | Remaining: {o['remaining_count_fp']}")
```

---

## Get Order Queue Position

`GET /portfolio/orders/{order_id}/queue_position`

Returns the number of shares ahead of your order at the same price level. Useful for estimating fill probability on resting orders.

```python
order_id = "abc-123"
result = kalshi_request("GET", f"/portfolio/orders/{order_id}/queue_position")
print(f"Queue position: {result['queue_position_fp']} shares ahead (0-indexed)")
```

---

## Batch Queue Positions

`GET /portfolio/orders/queue_positions`

Get queue positions for multiple orders at once. Pass order IDs as query parameters.

```python
order_ids = ["order-1", "order-2", "order-3"]
result = kalshi_request("GET", "/portfolio/orders/queue_positions", params={
    "order_ids": ",".join(order_ids),
})
for pos in result.get("queue_positions", []):
    print(f"Order {pos['order_id']}: {pos['queue_position_fp']} shares ahead")
```

---

## Amend Order

`POST /portfolio/orders/{order_id}/amend`

Change the price and/or quantity of a resting order. You must include `ticker`, `side`, and `action` in the request body alongside the new values. Returns both the old order and the new replacement order.

Amending an order may change its queue position.

### Python Example

```python
order_id = "abc-123"

result = kalshi_request("POST", f"/portfolio/orders/{order_id}/amend", json={
    "ticker": "PRES-2028-R",
    "side": "yes",
    "action": "buy",
    "count": 15,                     # new quantity
    "yes_price_dollars": "0.68",     # new price
})

old = result["old_order"]
new = result["order"]
print(f"Amended: {old['order_id']} -> {new['order_id']}")
print(f"Old price: {old.get('yes_price')}c -> New price: ${new.get('yes_price_dollars', 'N/A')}")
print(f"Old count: {old['place_count']} -> New count: {new['place_count']}")
```

---

## Decrease Order

`POST /portfolio/orders/{order_id}/decrease`

Reduce the remaining quantity of a resting order without changing price or losing queue position.

Provide exactly one pair:
- `reduce_by` / `reduce_by_fp` -- reduce remaining count by this amount
- `reduce_to` / `reduce_to_fp` -- set remaining count to this value

```python
order_id = "abc-123"

# Reduce by 3 contracts
result = kalshi_request("POST", f"/portfolio/orders/{order_id}/decrease", json={
    "reduce_by": 3,
})
print(f"Reduced by: {result.get('reduced_by_fp', 'N/A')}")

# Or reduce to a specific remaining count using fixed-point
result = kalshi_request("POST", f"/portfolio/orders/{order_id}/decrease", json={
    "reduce_to_fp": "5.00",
})
```

---

## Cancel Order

`DELETE /portfolio/orders/{order_id}`

Cancels a resting order. The remaining quantity is zeroed out but fill history is preserved (partial fills are not reversed). Returns `reduced_by_fp` indicating how many contracts were removed.

```python
order_id = "abc-123"
result = kalshi_request("DELETE", f"/portfolio/orders/{order_id}")
print(f"Cancelled. Reduced by: {result['reduced_by_fp']} contracts")
```

---

## Batch Cancel Orders

`DELETE /portfolio/orders/batched`

Cancel up to 20 orders in a single request. Each cancellation counts as 0.2 write transactions toward rate limits.

```python
order_ids_to_cancel = ["order-1", "order-2", "order-3"]

result = kalshi_request("DELETE", "/portfolio/orders/batched", json={
    "orders": [{"order_id": oid} for oid in order_ids_to_cancel],
})

for entry in result["orders"]:
    oid = entry["order_id"]
    if entry.get("error"):
        print(f"FAILED  {oid}: {entry['error']}")
    else:
        print(f"OK      {oid}: cancelled, reduced_by_fp={entry.get('reduced_by_fp')}")
```

To cancel orders on a subaccount, include `subaccount` in each entry:

```python
result = kalshi_request("DELETE", "/portfolio/orders/batched", json={
    "orders": [
        {"order_id": "order-1", "subaccount": 2},
        {"order_id": "order-2", "subaccount": 2},
    ],
})
```

---

## Pricing Details

- **Dollar strings:** Prices are specified as fixed-point dollar strings (e.g., `"0.65"`, `"0.650001"`). The `yes_price_dollars` and `no_price_dollars` fields support up to 6 decimal places for subpenny pricing.
- **Fractional contracts:** Contract counts can be specified as fixed-point strings with 2 decimal places via `count_fp` (e.g., `"10.50"` for 10.5 contracts).
- **Valid price range:** Standard contracts: `$0.01` to `$0.99`. Subpenny markets can have finer granularity dictated by the market's `price_ranges[].step` field.
- **Tick size:** Check the market object's `tick_size` and `price_level_structure` fields to determine the minimum price increment for a given market.
- **Legacy cent fields:** `yes_price` and `no_price` accept integers 1-99 representing cents. Prefer the `_dollars` variants for new code.

### Price Relationship

YES and NO prices for the same contract always sum to $1.00:

```
yes_price_dollars + no_price_dollars = 1.00
```

When you buy YES at $0.65, the implied NO price is $0.35. When placing orders, specify only one side's price.

---

## Self-Trade Prevention

Prevents your own orders from matching against each other. Set via `self_trade_prevention_type`.

| Type | Behavior |
|---|---|
| `taker_at_cross` | The **incoming** (taker) order is cancelled if it would cross with your own resting order. The resting order is preserved. |
| `maker` | The **resting** (maker) order is cancelled if an incoming order from the same account would match it. The incoming order proceeds. |

If not specified, no self-trade prevention is applied and your orders can match against each other.

---

## Post-Only and Reduce-Only

### post_only

When `true`, the order is **rejected** if it would immediately match against any resting order. This guarantees the order rests on the book and the placer pays maker fees (which are typically lower than taker fees).

Use case: Market-making strategies where you always want to provide liquidity.

### reduce_only

When `true`, the order can only **reduce** an existing position, never increase it or open a new one. If the order would result in a larger position, it is rejected.

Use case: Closing or trimming a position without risk of accidentally increasing exposure.

```python
# Post-only order: guaranteed to rest on the book or be rejected
order = kalshi_request("POST", "/portfolio/orders", json={
    "ticker": "PRES-2028-R",
    "side": "yes",
    "action": "buy",
    "count": 10,
    "yes_price_dollars": "0.60",
    "post_only": True,
    "client_order_id": str(uuid.uuid4()),
})

# Reduce-only order: sell to close existing YES position
order = kalshi_request("POST", "/portfolio/orders", json={
    "ticker": "PRES-2028-R",
    "side": "yes",
    "action": "sell",
    "count": 5,
    "yes_price_dollars": "0.70",
    "reduce_only": True,
    "client_order_id": str(uuid.uuid4()),
})
```
