# Kalshi WebSocket API Reference

## Connection

### Endpoints

| Environment | URL |
|---|---|
| Production | `wss://api.elections.kalshi.com/trade-api/ws/v2` |
| Demo | `wss://demo-api.kalshi.co/trade-api/ws/v2` |

### Authentication

Authentication uses the same RSA signature scheme as the REST API, passed via handshake headers. Three headers are required:

- `KALSHI-ACCESS-KEY` -- your API key ID
- `KALSHI-ACCESS-TIMESTAMP` -- current timestamp in milliseconds
- `KALSHI-ACCESS-SIGNATURE` -- base64-encoded RSA-PSS signature

For the WebSocket signature, sign the string `{timestamp}GET/trade-api/ws/v2` (no query params, no body).

### Session Limits

200 concurrent WebSocket connections per user. This limit scales with account tier.

### Heartbeat

The server sends a WebSocket ping every 10 seconds with body `"heartbeat"`. The `websockets` Python library handles pong responses automatically. If pings stop arriving, the connection is dead — reconnect.

### Python Connection Example

```python
import asyncio
import json
import os
import base64
import time
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import padding
import websockets

ENV = os.getenv("KALSHI_ENV", "demo")
WS_URL = {
    "prod": "wss://api.elections.kalshi.com/trade-api/ws/v2",
    "demo": "wss://demo-api.kalshi.co/trade-api/ws/v2",
}[ENV]

def load_private_key(path):
    with open(path, "rb") as f:
        return serialization.load_pem_private_key(f.read(), password=None)

def ws_auth_headers(key_id, private_key):
    timestamp = str(int(time.time() * 1000))
    message = f"{timestamp}GET/trade-api/ws/v2"
    signature = private_key.sign(
        message.encode(),
        padding.PSS(
            mgf=padding.MGF1(hashes.SHA256()),
            salt_length=hashes.SHA256().digest_size,
        ),
        hashes.SHA256(),
    )
    return {
        "KALSHI-ACCESS-KEY": key_id,
        "KALSHI-ACCESS-TIMESTAMP": timestamp,
        "KALSHI-ACCESS-SIGNATURE": base64.b64encode(signature).decode(),
    }

async def connect():
    key_id = os.getenv("KALSHI_API_KEY_ID")
    pk = load_private_key(os.getenv("KALSHI_PRIVATE_KEY_PATH"))
    headers = ws_auth_headers(key_id, pk)
    async with websockets.connect(WS_URL, additional_headers=headers) as ws:
        # subscribe, receive, etc.
        ...
```

---

## Commands

Every command sent to the WebSocket is a JSON object with three fields:

| Field | Type | Description |
|---|---|---|
| `id` | int | Unique numeric identifier for the command. Used to correlate responses. |
| `cmd` | string | Command name. |
| `params` | object | Command-specific parameters. |

### Available Commands

| Command | Purpose |
|---|---|
| `subscribe` | Subscribe to one or more channels, optionally filtered by market tickers. |
| `unsubscribe` | Cancel a subscription by its `sid` (subscription ID returned on subscribe). |
| `list_subscriptions` | List all active subscriptions on this connection. |
| `update_subscription` | Modify an existing subscription: add or remove market tickers via `add_markets` / `delete_markets`. |

### Subscribe

```python
await ws.send(json.dumps({
    "id": 1,
    "cmd": "subscribe",
    "params": {
        "channels": ["ticker"],
        "market_tickers": ["TICKER-1", "TICKER-2"],
    },
}))
```

The server responds with a message containing `id` matching your command and a `sid` (subscription ID) you can use to unsubscribe or update later.

#### Subscribe Parameters

| Parameter | Type | Description |
|---|---|---|
| `channels` | string[] | Required. Channel names to subscribe to. |
| `market_tickers` | string[] | Filter by market ticker(s). |
| `market_ticker` | string | Filter by single market ticker. |
| `market_ids` | string[] | Filter by market UUID(s). Not supported for `orderbook_delta`. |
| `market_id` | string | Filter by single market UUID. Not supported for `orderbook_delta`. |
| `send_initial_snapshot` | boolean | Request initial snapshot on subscribe (channel-dependent). |
| `skip_ticker_ack` | boolean | Suppress per-ticker acknowledgment messages (reduces noise). |
| `shard_factor` | integer 1-100 | Sharding factor (communications channel only). |
| `shard_key` | integer 0 to shard_factor-1 | Shard key (requires shard_factor). |

### Unsubscribe

```python
await ws.send(json.dumps({
    "id": 2,
    "cmd": "unsubscribe",
    "params": {
        "sids": [1],  # subscription IDs from subscribe responses
    },
}))
```

### Update Subscription

Add or remove markets from an existing subscription without re-subscribing:

```python
await ws.send(json.dumps({
    "id": 3,
    "cmd": "update_subscription",
    "params": {
        "sids": [1],
        "add_markets": ["TICKER-3"],
        "delete_markets": ["TICKER-1"],
    },
}))
```

### List Subscriptions

```python
await ws.send(json.dumps({
    "id": 4,
    "cmd": "list_subscriptions",
    "params": {},
}))
```

---

## Public Channels

These channels carry public market data. Authentication is still required to establish the WebSocket connection.

### ticker

Real-time price and volume updates for subscribed markets.

Key fields in each message:

| Field | Description |
|---|---|
| `market_ticker` | Market identifier. |
| `market_id` | Market UUID. |
| `price_dollars` | Last trade price in dollars. |
| `yes_bid_dollars` | Best yes-side bid in dollars. |
| `yes_ask_dollars` | Best yes-side ask in dollars. |
| `yes_bid_size_fp` | Size at best yes bid (fixed-point). |
| `yes_ask_size_fp` | Size at best yes ask (fixed-point). |
| `last_trade_size_fp` | Size of last trade (fixed-point). |
| `volume_fp` | Cumulative volume (fixed-point). |
| `open_interest_fp` | Current open interest (fixed-point). |
| `dollar_volume` | Cumulative dollar volume. |
| `dollar_open_interest` | Dollar open interest. |
| `ts` | Unix timestamp (seconds). |
| `time` | RFC 3339 timestamp. |

### trade

Public trade notifications as they occur.

Key fields:

| Field | Description |
|---|---|
| `trade_id` | Unique trade identifier. |
| `market_ticker` | Market identifier. |
| `yes_price_dollars` | Yes-side price in dollars. |
| `no_price_dollars` | No-side price in dollars. |
| `count_fp` | Number of contracts (fixed-point). |
| `taker_side` | `"yes"` or `"no"`. |
| `ts` | Timestamp of the trade. |

### market_lifecycle_v2

Market state change notifications. Fires when a market transitions between lifecycle stages.

Event types: `created`, `activated`, `deactivated`, `close_date_updated`, `determined`, `settled`, `fractional_trading_updated`, `price_level_structure_updated`.

Key fields:

| Field | Description |
|---|---|
| `event_type` | One of the lifecycle event types listed above. |
| `market_ticker` | Market identifier. |
| `result` | Outcome, present on `determined` / `settled` events. |
| `settlement_value` | Settlement value, present on `settled` events. |
| `metadata` | Additional event-specific metadata. |

Note: This channel does **not** emit for MVE (KXMVE-prefixed) tickers. Use the `multivariate` channel for those.

### multivariate

Updates for multivariate events. Subscribe to receive changes across all markets within a multivariate event group.

Key fields:

| Field | Description |
|---|---|
| `collection_ticker` | Collection identifier. |
| `event_ticker` | Event identifier. |
| `market_ticker` | Market identifier. |

### orderbook_delta

Real-time orderbook feed. Upon subscribing, an initial `orderbook_snapshot` message is sent with the full book state. Subsequent `orderbook_delta` messages contain incremental changes.

**Important:** Only `market_ticker`/`market_tickers` filters are supported for this channel (not `market_id`/`market_ids`).

Snapshot fields (`orderbook_snapshot`):

| Field | Description |
|---|---|
| `yes_dollars_fp[]` | Array of [price, quantity] pairs for the yes side. |
| `no_dollars_fp[]` | Array of [price, quantity] pairs for the no side. |

Delta fields (`orderbook_delta`):

| Field | Description |
|---|---|
| `price_dollars` | Price level that changed. |
| `delta_fp` | Quantity change (positive = added, negative = removed). |
| `side` | `"yes"` or `"no"`. |
| `client_order_id` | Client order ID if applicable. |
| `subaccount` | Subaccount number if applicable. |
| `seq` | Sequence number for consistency verification. |
| `ts` | Timestamp. |

#### Maintaining a Local Orderbook

```python
import asyncio
import json

orderbooks = {}  # market_ticker -> {"yes": {price: qty}, "no": {price: qty}}

def apply_snapshot(market_ticker, snapshot):
    book = {"yes": {}, "no": {}}
    for price, qty in snapshot.get("yes_dollars_fp", []):
        book["yes"][price] = qty
    for price, qty in snapshot.get("no_dollars_fp", []):
        book["no"][price] = qty
    orderbooks[market_ticker] = book

def apply_delta(market_ticker, delta):
    book = orderbooks.get(market_ticker)
    if book is None:
        return  # missed snapshot; resubscribe
    side = delta["side"]
    price = delta["price_dollars"]
    current = float(book[side].get(price, "0"))
    new_qty = current + float(delta["delta_fp"])
    if new_qty <= 0:
        book[side].pop(price, None)
    else:
        book[side][price] = str(new_qty)

async def track_orderbook(ws):
    """Process messages and maintain local orderbook state."""
    async for raw in ws:
        msg = json.loads(raw)
        msg_type = msg.get("type")
        data = msg.get("msg", {})
        ticker = data.get("market_ticker")
        if msg_type == "orderbook_snapshot":
            apply_snapshot(ticker, data)
        elif msg_type == "orderbook_delta":
            apply_delta(ticker, data)
```

---

## Private Channels

These channels carry user-specific data. Only the authenticated user's data is delivered.

### fill

Notifications when the authenticated user's orders are filled. Supports `update_subscription` with `add_markets`/`delete_markets`.

Key fields:

| Field | Description |
|---|---|
| `trade_id` | Unique trade identifier. |
| `order_id` | The order that was filled. |
| `market_ticker` | Market identifier. |
| `side` | `"yes"` or `"no"`. |
| `action` | `"buy"` or `"sell"`. |
| `purchased_side` | Side of the purchased contract. |
| `count_fp` | Number of contracts filled (fixed-point). |
| `yes_price_dollars` | Price in dollars. |
| `fee_cost` | Fee charged for this fill. |
| `is_taker` | Whether this fill was taker-side. |
| `post_position_fp` | User's position after the fill (fixed-point). |
| `client_order_id` | Client order ID if set. |
| `subaccount` | Subaccount number. |
| `ts` | Timestamp. |

### user_orders

Order lifecycle events: creation, fills, cancellations. Delivers the full order object on each update. Supports `market_tickers` filter and `update_subscription`.

Key fields:

| Field | Description |
|---|---|
| `order_id` | Unique order identifier. |
| `user_id` | User identifier. |
| `ticker` | Market ticker. |
| `client_order_id` | Client-provided order ID. |
| `order_group_id` | Associated order group ID. |
| `status` | Current status: `resting`, `canceled`, `executed`, etc. |
| `side` | `"yes"` or `"no"`. |
| `is_yes` | Boolean indicating YES side. |
| `yes_price_dollars` | Price in dollars. |
| `initial_count_fp` | Original order quantity (fixed-point). |
| `fill_count_fp` | Total filled quantity (fixed-point). |
| `remaining_count_fp` | Remaining unfilled quantity (fixed-point). |
| `taker_fill_cost_dollars` | Taker fill cost. |
| `maker_fill_cost_dollars` | Maker fill cost. |
| `taker_fees_dollars` | Taker fees. |
| `maker_fees_dollars` | Maker fees. |
| `created_time` | Order creation time. |
| `last_update_time` | Last update time. |
| `expiration_time` | Expiration time (if set). |
| `subaccount_number` | Subaccount index. |
| `self_trade_prevention_type` | STP type if set. |

### market_positions

Position change notifications for the authenticated user.

Key fields:

| Field | Description |
|---|---|
| `user_id` | User identifier. |
| `market_ticker` | Market identifier. |
| `position_fp` | Current position size (fixed-point). |
| `position_cost_dollars` | Cost basis in dollars. |
| `realized_pnl_dollars` | Realized PnL in dollars. |
| `fees_paid_dollars` | Total fees paid in dollars. |
| `volume_fp` | Volume traded (fixed-point). |
| `subaccount` | Subaccount number. |

Note: Integer monetary fields (e.g. `position_cost`, `realized_pnl`, `fees_paid`) are in **centi-cents** (divide by 10,000 for dollars). Prefer the `_dollars` suffix fields.

### communications

RFQ (Request for Quote) and quote notifications. Supports sharding for high-throughput use cases via `shard_factor` and `shard_key` parameters in the subscribe command.

Message types: `rfqCreated`, `rfqDeleted`, `quoteCreated`, `quoteAccepted`, `quoteExecuted`.

### order_group_updates

Lifecycle events for order groups.

Event types: `created`, `triggered`, `reset`, `deleted`, `limit_updated`.

Key fields:

| Field | Description |
|---|---|
| `order_group_id` | Order group identifier. |
| `contracts_limit_fp` | Current contracts limit (fixed-point). |

---

## Error Codes

The server returns numeric error codes in error response messages:

| Code | Meaning |
|---|---|
| 1 | Unable to process message |
| 2 | Params required |
| 3 | Channels required |
| 4 | Subscription IDs required |
| 5 | Unknown command |
| 6 | Already subscribed (duplicate) |
| 7 | Unknown subscription ID |
| 8 | Unknown channel name |
| 9 | Authentication required |
| 10 | Channel error |
| 11 | Invalid parameter |
| 12 | Exactly one subscription ID required |
| 13 | Unsupported action |
| 14 | Market ticker required |
| 15 | Action required |
| 16 | Market not found |
| 17 | Internal error |
| 18 | Command timeout |
| 19 | shard_factor must be > 0 |
| 20 | shard_factor required when shard_key is set |
| 21 | shard_key out of range |
| 22 | shard_factor must be <= 100 |

---

## Reconnection Pattern

Always implement reconnection with exponential backoff. Network drops and server restarts are normal. Generate **fresh auth headers** on each reconnection attempt since the timestamp must be current.

```python
import asyncio
import random

async def connect_with_backoff(max_retries=10, base_delay=1.0, max_delay=60.0):
    key_id = os.getenv("KALSHI_API_KEY_ID")
    pk = load_private_key(os.getenv("KALSHI_PRIVATE_KEY_PATH"))
    retries = 0

    while retries < max_retries:
        try:
            headers = ws_auth_headers(key_id, pk)
            async with websockets.connect(WS_URL, additional_headers=headers) as ws:
                retries = 0  # reset on successful connection
                await handle_messages(ws)
        except (websockets.ConnectionClosed, ConnectionError, OSError) as e:
            retries += 1
            if retries >= max_retries:
                raise RuntimeError(f"Failed to reconnect after {max_retries} attempts") from e
            delay = min(base_delay * (2 ** (retries - 1)), max_delay)
            jitter = random.uniform(0, delay * 0.1)
            print(f"Connection lost: {e}. Reconnecting in {delay + jitter:.1f}s (attempt {retries}/{max_retries})")
            await asyncio.sleep(delay + jitter)
```

---

## Full Streaming Example

A complete example that connects, subscribes to `ticker` and `fill` channels, processes messages, and reconnects on failure.

```python
import asyncio
import json
import os
import base64
import time
import random
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import padding
import websockets

ENV = os.getenv("KALSHI_ENV", "demo")
WS_URL = {
    "prod": "wss://api.elections.kalshi.com/trade-api/ws/v2",
    "demo": "wss://demo-api.kalshi.co/trade-api/ws/v2",
}[ENV]

MARKET_TICKERS = ["TICKER-1", "TICKER-2"]  # replace with real tickers


def load_private_key(path):
    with open(path, "rb") as f:
        return serialization.load_pem_private_key(f.read(), password=None)


def ws_auth_headers(key_id, private_key):
    timestamp = str(int(time.time() * 1000))
    message = f"{timestamp}GET/trade-api/ws/v2"
    signature = private_key.sign(
        message.encode(),
        padding.PSS(
            mgf=padding.MGF1(hashes.SHA256()),
            salt_length=hashes.SHA256().digest_size,
        ),
        hashes.SHA256(),
    )
    return {
        "KALSHI-ACCESS-KEY": key_id,
        "KALSHI-ACCESS-TIMESTAMP": timestamp,
        "KALSHI-ACCESS-SIGNATURE": base64.b64encode(signature).decode(),
    }


def handle_ticker(data):
    print(
        f"[ticker] {data['market_ticker']}: "
        f"price={data.get('price_dollars')} "
        f"bid={data.get('yes_bid_dollars')} "
        f"ask={data.get('yes_ask_dollars')} "
        f"vol={data.get('volume_fp')}"
    )


def handle_fill(data):
    print(
        f"[fill] {data['market_ticker']}: "
        f"order={data['order_id']} "
        f"side={data['side']} action={data['action']} "
        f"count={data['count_fp']} price={data['yes_price_dollars']} "
        f"fee={data.get('fee_cost')}"
    )


async def handle_messages(ws):
    # Subscribe to public ticker channel
    await ws.send(json.dumps({
        "id": 1,
        "cmd": "subscribe",
        "params": {
            "channels": ["ticker"],
            "market_tickers": MARKET_TICKERS,
        },
    }))

    # Subscribe to private fill channel
    await ws.send(json.dumps({
        "id": 2,
        "cmd": "subscribe",
        "params": {
            "channels": ["fill"],
        },
    }))

    async for raw in ws:
        msg = json.loads(raw)
        msg_type = msg.get("type")
        data = msg.get("msg", {})

        if msg_type == "ticker":
            handle_ticker(data)
        elif msg_type == "fill":
            handle_fill(data)
        elif msg_type == "subscribed":
            sid = msg.get("sid")
            print(f"Subscribed (sid={sid})")
        elif msg_type == "error":
            code = msg.get("code")
            detail = msg.get("msg")
            print(f"Error code={code}: {detail}")
        else:
            print(f"Received: {msg}")


async def run(max_retries=10, base_delay=1.0, max_delay=60.0):
    key_id = os.getenv("KALSHI_API_KEY_ID")
    pk = load_private_key(os.getenv("KALSHI_PRIVATE_KEY_PATH"))
    retries = 0

    while retries < max_retries:
        try:
            headers = ws_auth_headers(key_id, pk)
            async with websockets.connect(WS_URL, additional_headers=headers) as ws:
                print(f"Connected to {WS_URL}")
                retries = 0
                await handle_messages(ws)
        except (websockets.ConnectionClosed, ConnectionError, OSError) as e:
            retries += 1
            if retries >= max_retries:
                raise RuntimeError(f"Failed after {max_retries} attempts") from e
            delay = min(base_delay * (2 ** (retries - 1)), max_delay)
            jitter = random.uniform(0, delay * 0.1)
            print(f"Disconnected: {e}. Retry {retries}/{max_retries} in {delay + jitter:.1f}s")
            await asyncio.sleep(delay + jitter)


if __name__ == "__main__":
    asyncio.run(run())
```

### Running the Example

Set environment variables and run:

```bash
export KALSHI_ENV=demo                          # or "prod"
export KALSHI_API_KEY_ID=your-key-id
export KALSHI_PRIVATE_KEY_PATH=/path/to/key.pem
python stream.py
```
