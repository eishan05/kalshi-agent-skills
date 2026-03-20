# Kalshi API Authentication Reference

## RSA-PSS Request Signing

Every authenticated request to the Kalshi API requires three headers:

| Header | Value |
|--------|-------|
| `KALSHI-ACCESS-KEY` | Your API Key ID (UUID format) |
| `KALSHI-ACCESS-TIMESTAMP` | Current time in milliseconds since Unix epoch |
| `KALSHI-ACCESS-SIGNATURE` | Base64-encoded RSA-PSS signature of the request |

### Signature Construction

1. **Build the message string:** `{timestamp}{HTTP_METHOD}{path}`
   - `timestamp` — milliseconds since epoch, as a string
   - `HTTP_METHOD` — uppercase (`GET`, `POST`, `PUT`, `DELETE`)
   - `path` — the API path **without** query parameters. Sign `/trade-api/v2/portfolio/orders`, **not** `/trade-api/v2/portfolio/orders?limit=5`

2. **Sign** the message using RSA-PSS with:
   - Hash algorithm: SHA-256
   - Mask generation function: MGF1 with SHA-256
   - Salt length: 32 bytes (SHA-256 digest size)

3. **Base64-encode** the raw signature bytes.

### Python Signing Implementation

```python
import base64
import time
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import padding


def load_private_key(path: str):
    """Load an RSA private key from a PEM file."""
    with open(path, "rb") as f:
        return serialization.load_pem_private_key(f.read(), password=None)


def sign_request(private_key, method: str, path: str) -> tuple[str, str]:
    """
    Sign a Kalshi API request.

    Args:
        private_key: RSA private key object (from load_private_key).
        method: HTTP method, e.g. "GET", "POST".
        path: API path WITHOUT query params, e.g. "/trade-api/v2/portfolio/balance".

    Returns:
        (timestamp, signature) — both as strings ready for headers.
    """
    timestamp = str(int(time.time() * 1000))
    message = f"{timestamp}{method}{path}"
    signature = private_key.sign(
        message.encode(),
        padding.PSS(
            mgf=padding.MGF1(hashes.SHA256()),
            salt_length=hashes.SHA256().digest_size,  # 32 bytes
        ),
        hashes.SHA256(),
    )
    return timestamp, base64.b64encode(signature).decode()
```

### Auth Headers Helper

```python
import os


def get_auth_headers(private_key, key_id: str, method: str, path: str) -> dict:
    """
    Build the full authentication headers dict for a Kalshi API request.

    Args:
        private_key: RSA private key object.
        key_id: Your KALSHI API Key ID (UUID).
        method: HTTP method, e.g. "GET", "POST".
        path: API path WITHOUT query params (must start with /trade-api/v2/).

    Returns:
        Dict with the three required auth headers.
    """
    timestamp, signature = sign_request(private_key, method, path)
    return {
        "KALSHI-ACCESS-KEY": key_id,
        "KALSHI-ACCESS-TIMESTAMP": timestamp,
        "KALSHI-ACCESS-SIGNATURE": signature,
    }
```

---

## API Key Generation

1. Log in to the Kalshi web interface:
   - **Production:** https://kalshi.com/account/profile
   - **Demo:** https://demo.kalshi.co (separate account required)
2. Navigate to **API Keys** and click **Create API Key**.
3. You receive:
   - **Key ID** — a UUID that identifies the key (stored by Kalshi, retrievable later).
   - **Private Key** — an RSA PEM file, downloaded **once** at creation time. If lost, delete the key and create a new one.
4. Each key can be assigned scopes:
   - `read` — access portfolio state, market data, account info.
   - `write` — place/cancel/amend orders, manage positions.
   - A key can have both scopes.

---

## API Key Management Endpoints

These endpoints manage API keys programmatically. All require authentication.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api_keys` | List all API keys on the account |
| `POST` | `/api_keys` | Create a new API key |
| `POST` | `/api_keys/generate` | Generate a new API key (returns private key material) |
| `DELETE` | `/api_keys/{key_id}` | Delete an API key by its UUID |

---

## Full Authenticated Request Example

Complete working example that fetches portfolio balance, with prod/demo switching via `KALSHI_ENV`:

```python
import os
import requests

# --- Configuration (env-driven) ---
ENV = os.getenv("KALSHI_ENV", "demo")  # "prod" or "demo"
BASE_URL = {
    "prod": "https://api.elections.kalshi.com/trade-api/v2",
    "demo": "https://demo-api.kalshi.co/trade-api/v2",
}[ENV]
KEY_ID = os.getenv("KALSHI_API_KEY_ID")
private_key = load_private_key(os.getenv("KALSHI_PRIVATE_KEY_PATH"))

# --- Make the request ---
# The path used for signing must include the /trade-api/v2 prefix and exclude query params.
path = "/trade-api/v2/portfolio/balance"
headers = get_auth_headers(private_key, KEY_ID, "GET", path)

resp = requests.get(f"{BASE_URL}/portfolio/balance", headers=headers)
resp.raise_for_status()
balance = resp.json()
# balance -> {"balance": 10000, "payout": 0, ...}  (values in cents)
print(f"Available balance: ${balance['balance'] / 100:.2f}")
```

### POST Example (Creating an Order)

```python
import json

path = "/trade-api/v2/portfolio/orders"
headers = get_auth_headers(private_key, KEY_ID, "POST", path)
headers["Content-Type"] = "application/json"

order_payload = {
    "ticker": "KXBTC-25MAR21-T100000",
    "action": "buy",
    "side": "yes",
    "count": 10,
    "yes_price_dollars": "0.50",
}

resp = requests.post(
    f"{BASE_URL}/portfolio/orders",
    headers=headers,
    data=json.dumps(order_payload),
)
resp.raise_for_status()
order = resp.json()["order"]
print(f"Order placed: {order['order_id']}")
```

---

## WebSocket Authentication

WebSocket connections authenticate via headers during the handshake. The message to sign is:

```
{timestamp}GET/trade-api/ws/v2
```

Note the path is `/trade-api/ws/v2` (not `/trade-api/v2/...`).

### Python WebSocket Connection

```python
import asyncio
import json
import os
import websockets

ENV = os.getenv("KALSHI_ENV", "demo")
WS_URL = {
    "prod": "wss://api.elections.kalshi.com/trade-api/ws/v2",
    "demo": "wss://demo-api.kalshi.co/trade-api/ws/v2",
}[ENV]
KEY_ID = os.getenv("KALSHI_API_KEY_ID")
private_key = load_private_key(os.getenv("KALSHI_PRIVATE_KEY_PATH"))

# Sign with the WebSocket-specific path
ws_path = "/trade-api/ws/v2"
timestamp, signature = sign_request(private_key, "GET", ws_path)

headers = {
    "KALSHI-ACCESS-KEY": KEY_ID,
    "KALSHI-ACCESS-TIMESTAMP": timestamp,
    "KALSHI-ACCESS-SIGNATURE": signature,
}


async def listen():
    async with websockets.connect(WS_URL, additional_headers=headers) as ws:
        # Subscribe to a channel after connecting
        await ws.send(json.dumps({
            "id": 1,
            "cmd": "subscribe",
            "params": {
                "channels": ["orderbook_delta"],
                "market_tickers": ["KXBTC-25MAR21-T100000"],
            },
        }))

        async for message in ws:
            data = json.loads(message)
            print(data)


asyncio.run(listen())
```

---

## Demo vs Production

| | Demo | Production |
|---|------|------------|
| **Base URL** | `https://demo-api.kalshi.co/trade-api/v2` | `https://api.elections.kalshi.com/trade-api/v2` |
| **WebSocket URL** | `wss://demo-api.kalshi.co/trade-api/ws/v2` | `wss://api.elections.kalshi.com/trade-api/ws/v2` |
| **Web UI** | `https://demo.kalshi.co` | `https://kalshi.com` |
| **Credentials** | Separate demo account + API key | Production account + API key |
| **Funds** | Simulated (free demo dollars) | Real money |
| **Signing** | Identical RSA-PSS mechanism | Identical RSA-PSS mechanism |

The production hostname contains "elections" for historical reasons. It serves **all** Kalshi markets (sports, economics, weather, etc.), not just elections.

Use the `KALSHI_ENV` environment variable to switch between environments:

```python
import os

ENV = os.getenv("KALSHI_ENV", "demo")  # default to demo for safety

BASE_URL = {
    "prod": "https://api.elections.kalshi.com/trade-api/v2",
    "demo": "https://demo-api.kalshi.co/trade-api/v2",
}[ENV]
```

---

## Rate Limit Tiers

| Tier | Read Limit | Write Limit | Qualification |
|------|-----------|-------------|---------------|
| **Basic** | 20 req/sec | 10 req/sec | Automatic for all API users |
| **Advanced** | 30 req/sec | 30 req/sec | Complete the advanced API application form |
| **Premier** | 100 req/sec | 100 req/sec | 3.75% monthly exchange volume + technical competency review |
| **Prime** | 400 req/sec | 400 req/sec | 7.5% monthly exchange volume + technical competency review |

### Write-Limited Operations

The following operations count against the **write** rate limit:

- `CreateOrder`
- `CancelOrder`
- `AmendOrder`
- `DecreaseOrder`
- `BatchCreateOrders`
- `BatchCancelOrders` — each individual cancel within a batch counts as **0.2** write transactions

All other endpoints (fetching markets, positions, balances, etc.) count against the **read** limit.

### Checking Your Current Tier

```python
path = "/trade-api/v2/account/limits"
headers = get_auth_headers(private_key, KEY_ID, "GET", path)

resp = requests.get(f"{BASE_URL}/account/limits", headers=headers)
resp.raise_for_status()
limits = resp.json()
print(limits)
# Shows your current tier and rate limit allocations
```

When rate-limited, the API returns HTTP `429 Too Many Requests`. Implement exponential backoff or throttle request frequency to stay within your tier's limits.
