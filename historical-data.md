# Kalshi Historical Data API Reference

## Overview

Kalshi partitions data into two tiers:

| Tier | Coverage | Endpoints |
|---|---|---|
| **Live** | Approximately the last 3 months | Standard endpoints (`/markets`, `/markets/trades`, `/portfolio/orders`, etc.) |
| **Historical** | Data older than the live window | Dedicated `/historical/*` endpoints |

After roughly 3 months, settled markets, archived trades, and old orders migrate from the live tier to the historical tier. The exact boundary is determined by the cutoff timestamps.

---

## Cutoff Endpoint

`GET /historical/cutoff` returns the timestamps that define the boundary between live and historical data:

| Field | Description |
|---|---|
| `market_settled_ts` | Markets settled before this timestamp require `/historical/markets` |
| `trades_created_ts` | Trades created before this timestamp require `/historical/trades` |
| `orders_updated_ts` | Orders updated before this timestamp require `/historical/orders` |

---

## Historical Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/historical/cutoff` | Get cutoff timestamps for live/historical boundary. |
| `GET` | `/historical/markets` | Settled markets older than cutoff. |
| `GET` | `/historical/markets/{ticker}` | Single historical market by ticker. |
| `GET` | `/historical/markets/{ticker}/candlesticks` | Historical OHLC candlesticks for a market. |
| `GET` | `/historical/trades` | Archived public trades older than cutoff. |
| `GET` | `/historical/fills` | User fills older than cutoff (authenticated). |
| `GET` | `/historical/orders` | Canceled/executed orders older than cutoff (authenticated). |

These endpoints accept the same filter and pagination parameters as their live counterparts.

---

## Pattern: Check Cutoff Then Route

When you need data that may span both tiers, first check the cutoff timestamps and route to the appropriate endpoint.

```python
import os
from datetime import datetime, timezone

import requests

# --- Configuration (env-driven) ---
# Uses sign_request() and get_auth_headers() from authentication.md
ENV = os.getenv("KALSHI_ENV", "demo")
BASE_URL = {
    "prod": "https://api.elections.kalshi.com/trade-api/v2",
    "demo": "https://demo-api.kalshi.co/trade-api/v2",
}[ENV]
KEY_ID = os.getenv("KALSHI_API_KEY_ID")
private_key = load_private_key(os.getenv("KALSHI_PRIVATE_KEY_PATH"))


def get_cutoff_timestamps() -> dict:
    """
    Fetch the cutoff timestamps that define the live/historical boundary.

    Returns:
        Dict with market_settled_ts, trades_created_ts, orders_updated_ts
        as datetime objects (UTC).
    """
    path = "/trade-api/v2/historical/cutoff"
    headers = get_auth_headers(private_key, KEY_ID, "GET", path)

    resp = requests.get(f"{BASE_URL}/historical/cutoff", headers=headers)
    resp.raise_for_status()
    data = resp.json()

    return {
        "market_settled_ts": data["market_settled_ts"],
        "trades_created_ts": data["trades_created_ts"],
        "orders_updated_ts": data["orders_updated_ts"],
    }


def fetch_trades_for_ticker(ticker: str, since_ts: int | None = None) -> list[dict]:
    """
    Fetch all trades for a ticker, automatically routing between
    live and historical endpoints based on the cutoff.

    Args:
        ticker: Market ticker.
        since_ts: Optional start timestamp (epoch seconds). If None,
                  fetches from the beginning of available data.

    Returns:
        Combined list of trades from both tiers, oldest first.
    """
    cutoff = get_cutoff_timestamps()
    trades_cutoff_ts = cutoff["trades_created_ts"]
    all_trades = []

    # --- Fetch from historical tier if needed ---
    if since_ts is None or since_ts < trades_cutoff_ts:
        cursor = None
        while True:
            path = "/trade-api/v2/historical/trades"
            headers = get_auth_headers(private_key, KEY_ID, "GET", path)

            params = {"ticker": ticker, "limit": 1000}
            if since_ts is not None:
                params["min_ts"] = since_ts
            if cursor:
                params["cursor"] = cursor

            resp = requests.get(
                f"{BASE_URL}/historical/trades",
                headers=headers,
                params=params,
            )
            resp.raise_for_status()
            data = resp.json()

            all_trades.extend(data.get("trades", []))
            cursor = data.get("cursor")
            if not cursor:
                break

    # --- Fetch from live tier ---
    cursor = None
    while True:
        path = "/trade-api/v2/markets/trades"
        headers = get_auth_headers(private_key, KEY_ID, "GET", path)

        params = {"ticker": ticker, "limit": 1000}
        if since_ts is not None:
            params["min_ts"] = max(since_ts, trades_cutoff_ts)
        if cursor:
            params["cursor"] = cursor

        resp = requests.get(
            f"{BASE_URL}/markets/trades",
            headers=headers,
            params=params,
        )
        resp.raise_for_status()
        data = resp.json()

        all_trades.extend(data.get("trades", []))
        cursor = data.get("cursor")
        if not cursor:
            break

    return all_trades


def get_market_data(ticker: str) -> dict:
    """
    Fetch market data, checking historical tier if the live endpoint
    returns 404 (market may have been settled and archived).

    Args:
        ticker: Market ticker.

    Returns:
        Market object from either the live or historical tier.
    """
    # Try live endpoint first
    path = f"/trade-api/v2/markets/{ticker}"
    headers = get_auth_headers(private_key, KEY_ID, "GET", path)

    resp = requests.get(f"{BASE_URL}/markets/{ticker}", headers=headers)

    if resp.status_code == 200:
        return resp.json()["market"]

    # Fall back to historical endpoint
    path = f"/trade-api/v2/historical/markets/{ticker}"
    headers = get_auth_headers(private_key, KEY_ID, "GET", path)

    resp = requests.get(
        f"{BASE_URL}/historical/markets/{ticker}",
        headers=headers,
    )
    resp.raise_for_status()
    return resp.json()["market"]


# --- Usage ---
# Fetch all trades for a ticker across both tiers
trades = fetch_trades_for_ticker("KXBTC-25MAR21-T100000")
print(f"Total trades found: {len(trades)}")

# Fetch a market that might be archived
market = get_market_data("KXBTC-24DEC25-T100000")
print(f"Market: {market['ticker']} | Status: {market['status']}")
if market.get("result"):
    print(f"Result: {market['result']}")
```

---

## Live Data Window

The live tier covers approximately the last 3 months of data. The exact boundary shifts over time as data is archived. Always use `GET /historical/cutoff` to determine the current boundary rather than hardcoding a date offset.

**Key points:**
- Markets that have been settled and finalized for longer than the live window are only available via `/historical/markets`.
- Trades older than the cutoff are only available via `/historical/trades`.
- User orders (canceled/executed) older than the cutoff are only available via `/historical/orders`.
- User fills older than the cutoff are only available via `/historical/fills`.
- Candlestick data for historical markets uses `/historical/markets/{ticker}/candlesticks`.
