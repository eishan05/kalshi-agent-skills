# Advanced Trading Reference

Deep reference for Kalshi order groups and RFQ/quote endpoints. Code examples use Python for illustration; adapt to your language.

> **REQUIRED BACKGROUND:** Examples reference a `kalshi_request(method, path, ...)` helper that signs and sends HTTP requests. See `authentication.md` for signing implementation.

---

## Order Groups

Order groups enforce a **maximum matched contracts** limit over a **rolling 15-second window**. When the limit is hit, all orders in the group are automatically cancelled.

### Endpoints

| Method | Path | Description |
|---|---|---|
| `POST` | `/portfolio/order_groups/create` | Create group with `contracts_limit` or `contracts_limit_fp` |
| `GET` | `/portfolio/order_groups` | List all order groups |
| `GET` | `/portfolio/order_groups/{id}` | Get a single order group |
| `DELETE` | `/portfolio/order_groups/{id}` | Delete an order group (cancels all orders in it) |
| `PUT` | `/portfolio/order_groups/{id}/reset` | Reset group (re-enable after limit was hit) |
| `PUT` | `/portfolio/order_groups/{id}/trigger` | Manually trigger the group (cancel all orders) |
| `PUT` | `/portfolio/order_groups/{id}/limit` | Update the contracts limit |

### Python Example: Create Order Group, Place Orders, Handle Trigger

```python
import uuid

# Create an order group with a 100-contract rolling limit
group = kalshi_request("POST", "/portfolio/order_groups/create", json={
    "contracts_limit": 100,
})
group_id = group["order_group"]["id"]
print(f"Created order group: {group_id}")

# Place orders associated with the group
for price in ["0.55", "0.60", "0.65"]:
    order = kalshi_request("POST", "/portfolio/orders", json={
        "ticker": "PRES-2028-R",
        "side": "yes",
        "action": "buy",
        "count": 25,
        "yes_price_dollars": price,
        "time_in_force": "good_till_canceled",
        "client_order_id": str(uuid.uuid4()),
        "order_group_id": group_id,
    })
    print(f"  Order at ${price}: {order['order']['order_id']} "
          f"({order['order']['status']})")

# Check current group status
group_info = kalshi_request("GET", f"/portfolio/order_groups/{group_id}")
print(f"Group status: {group_info['order_group']['status']}")
print(f"Matched so far: {group_info['order_group'].get('matched_count', 0)}")

# Manually trigger the group (cancels all orders in it)
kalshi_request("PUT", f"/portfolio/order_groups/{group_id}/trigger")
print("Group triggered -- all orders cancelled")

# Reset the group to re-enable it after a trigger
kalshi_request("PUT", f"/portfolio/order_groups/{group_id}/reset")
print("Group reset -- accepting orders again")

# Update the limit
kalshi_request("PUT", f"/portfolio/order_groups/{group_id}/limit", json={
    "contracts_limit": 200,
})
print("Updated group limit to 200 contracts")

# List all order groups
groups = kalshi_request("GET", "/portfolio/order_groups")
for g in groups.get("order_groups", []):
    print(f"  Group {g['id']}: limit={g.get('contracts_limit', 'N/A')}, "
          f"status={g['status']}")
```

---

## RFQ / Quotes (Communications)

Request for Quote (RFQ) and Quote endpoints enable negotiated block trades between participants.

### RFQ Endpoints

| Method | Path | Description |
|---|---|---|
| `POST` | `/communications/rfqs` | Create RFQ (supports `target_cost_dollars`) |
| `GET` | `/communications/rfqs` | List RFQs |
| `GET` | `/communications/rfqs/{id}` | Get a single RFQ |
| `DELETE` | `/communications/rfqs/{id}` | Delete an RFQ |

### Quote Endpoints

| Method | Path | Description |
|---|---|---|
| `POST` | `/communications/quotes` | Create a quote in response to an RFQ |
| `GET` | `/communications/quotes` | List quotes |
| `GET` | `/communications/quotes/{id}` | Get a single quote |
| `DELETE` | `/communications/quotes/{id}` | Delete a quote |
| `PUT` | `/communications/quotes/{id}/accept` | Accept a quote |
| `PUT` | `/communications/quotes/{id}/confirm` | Confirm a quote (30-second deadline after accept) |

### Communications ID

| Method | Path | Description |
|---|---|---|
| `GET` | `/communications/id` | Get your communications ID |

### Key Behaviors

- **RFQ creator IDs are anonymized** while the RFQ is open.
- **Maker RFQ client order IDs** follow the format: `quote:<hash>:<quote_id>`.
- **Quotes must be confirmed within 30 seconds** of acceptance or they expire.

### Python Example: Create RFQ, Respond with Quote

```python
import uuid

# --- RFQ Creator Side ---

# Create an RFQ for 500 YES contracts on PRES-2028-R
rfq = kalshi_request("POST", "/communications/rfqs", json={
    "ticker": "PRES-2028-R",
    "side": "yes",
    "action": "buy",
    "count": 500,
    "target_cost_dollars": "325.00",  # willing to pay up to $325
    "client_rfq_id": str(uuid.uuid4()),
})
rfq_id = rfq["rfq"]["id"]
print(f"Created RFQ: {rfq_id}")

# List open RFQs
rfqs = kalshi_request("GET", "/communications/rfqs")
for r in rfqs.get("rfqs", []):
    print(f"  RFQ {r['id']}: {r['ticker']} {r['side']} {r['count']} contracts")

# --- Quote Responder Side ---

# Get the RFQ details
rfq_detail = kalshi_request("GET", f"/communications/rfqs/{rfq_id}")
print(f"RFQ wants: {rfq_detail['rfq']['count']} {rfq_detail['rfq']['side']} "
      f"on {rfq_detail['rfq']['ticker']}")

# Respond with a quote
quote = kalshi_request("POST", "/communications/quotes", json={
    "rfq_id": rfq_id,
    "ticker": "PRES-2028-R",
    "side": "no",
    "action": "sell",
    "count": 500,
    "yes_price_dollars": "0.65",
    "client_quote_id": str(uuid.uuid4()),
})
quote_id = quote["quote"]["id"]
print(f"Created quote: {quote_id}")

# --- Back to RFQ Creator: Accept the Quote ---

# List quotes for our RFQ
quotes = kalshi_request("GET", "/communications/quotes", params={
    "rfq_id": rfq_id,
})
for q in quotes.get("quotes", []):
    print(f"  Quote {q['id']}: price={q.get('yes_price_dollars', 'N/A')}")

# Accept the quote
kalshi_request("PUT", f"/communications/quotes/{quote_id}/accept")
print(f"Accepted quote {quote_id}")

# Confirm the quote within 30 seconds (finalizes the trade)
kalshi_request("PUT", f"/communications/quotes/{quote_id}/confirm")
print(f"Confirmed quote {quote_id} -- trade executed")
```
