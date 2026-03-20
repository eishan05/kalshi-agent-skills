# Kalshi Market Data API Reference

## Markets

| Method | Path | Description |
|---|---|---|
| `GET` | `/markets` | List markets with filters. Max 1000/page. |
| `GET` | `/markets/{ticker}` | Single market detail (58+ fields). |
| `GET` | `/markets/{ticker}/orderbook` | Orderbook -- YES and NO bids. Optional `depth` param (0-100). |
| `GET` | `/markets/trades` | Public trades. Filter by ticker, timestamps. Max 1000/page. |
| `GET` | `/series/{series_ticker}/markets/{ticker}/candlesticks` | OHLC candles. Periods: 1, 60, 1440 min. |
| `GET` | `/markets/candlesticks` | Batch candlesticks (up to 10,000 total). |

### Filter Parameters for GET /markets

| Parameter | Type | Description |
|---|---|---|
| `status` | string | Filter by market status (`active`, `closed`, `settled`, `unopened`, `open`, `paused`) |
| `series_ticker` | string | Filter by series |
| `event_ticker` | string | Filter by parent event |
| `tickers` | string | Comma-separated list of specific market tickers |
| `min_close_ts` / `max_close_ts` | integer | Filter by close timestamp range (compatible with `closed` or empty status) |
| `min_created_ts` / `max_created_ts` | integer | Filter by creation timestamp (compatible with `unopened`, `open`, or empty status) |
| `min_settled_ts` / `max_settled_ts` | integer | Filter by settlement timestamp (compatible with `settled` or empty status) |
| `min_updated_ts` | integer | Markets updated after this timestamp (incompatible with most other filters) |
| `mve_filter` | string | `"only"` (MVE markets only) or `"exclude"` (no MVE markets) |
| `cursor` | string | Pagination cursor |
| `limit` | integer | Page size (max 1000) |

**Timestamp filter rules:** Timestamp range filters are only compatible with specific status values. If status is empty, any timestamp filter works. If status is set, only its matching timestamp filter can be used (e.g., `status=closed` with `min_close_ts`). `min_updated_ts` is incompatible with most other filters.

### Key Market Object Fields

| Field | Type | Description |
|---|---|---|
| `ticker` | string | Unique market ticker (e.g. `KXBTC-25MAR21-T100000`) |
| `event_ticker` | string | Parent event ticker |
| `market_type` | string | `binary` or `scalar` |
| `status` | string | `initialized`, `inactive`, `active`, `closed`, `determined`, `disputed`, `amended`, `finalized` |
| `result` | string | `yes`, `no`, scalar value, or `""` (unresolved) |
| `yes_bid_dollars` | string | Best YES bid in dollars |
| `yes_ask_dollars` | string | Best YES ask in dollars |
| `no_bid_dollars` | string | Best NO bid in dollars |
| `no_ask_dollars` | string | Best NO ask in dollars |
| `yes_bid_size_fp` | string | Size at best YES bid (fixed-point) |
| `yes_ask_size_fp` | string | Size at best YES ask (fixed-point) |
| `last_price_dollars` | string | Last trade price in dollars |
| `previous_yes_bid_dollars` | string | Previous YES bid |
| `previous_yes_ask_dollars` | string | Previous YES ask |
| `previous_price_dollars` | string | Previous last price |
| `volume_fp` | string | Total volume (fractional precision) |
| `volume_24h_fp` | string | 24-hour volume |
| `open_interest_fp` | string | Open interest |
| `settlement_value_dollars` | string | Settlement value after resolution |
| `settlement_ts` | string | Settlement timestamp |
| `notional_value_dollars` | string | Notional value |
| `fractional_trading_enabled` | bool | Whether fractional contracts are supported |
| `tick_size` | string | Minimum price increment |
| `price_level_structure` | string | `linear_cent`, `deci_cent`, or `tapered_deci_cent` |
| `price_ranges` | array | List of `{start, end, step}` objects defining valid price levels |
| `floor_strike` | number | Lower strike bound |
| `cap_strike` | number | Upper strike bound |
| `strike_type` | string | `greater`, `greater_or_equal`, `less`, `less_or_equal`, `between`, `functional`, `custom`, `structured` |
| `functional_strike` | string | Functional strike description |
| `custom_strike` | string | Custom strike description |
| `rules_primary` | string | Primary resolution rules |
| `rules_secondary` | string | Secondary resolution rules |
| `can_close_early` | bool | Whether early close is possible |
| `early_close_condition` | string | Condition for early close |
| `settlement_timer_seconds` | integer | Seconds until settlement after close |
| `fee_waiver_expiration_time` | string | Fee waiver expiry timestamp |
| `expected_expiration_time` | string | Expected market expiration |
| `latest_expiration_time` | string | Latest possible expiration |
| `is_provisional` | bool | Whether market is provisional |
| `mve_collection_ticker` | string | MVE collection ticker (if MVE market) |
| `created_time` | string | Market creation timestamp |
| `open_time` | string | Market open timestamp |
| `close_time` | string | Market close timestamp |
| `updated_time` | string | Last update timestamp |

---

## Orderbook

`GET /markets/{ticker}/orderbook` returns the `orderbook_fp` object with `yes_dollars[]` and `no_dollars[]`.

### Orderbook Structure

- Each entry is `[price_dollars_string, count_fp_string]`
- Only **bids** are shown -- for binary markets, a YES bid at $X implies a NO ask at $(1 - X)
- Arrays are sorted **ascending** by price; the best bid is the **last** element
- Best YES ask = $1.00 - best NO bid (last element of `no_dollars`)
- Best NO ask = $1.00 - best YES bid (last element of `yes_dollars`)

### Python Example: Fetch Orderbook, Compute Bid/Ask/Spread

```python
import os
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


def fetch_orderbook(ticker: str, depth: int | None = None) -> dict:
    """
    Fetch the orderbook for a market and compute best bid/ask/spread.

    Args:
        ticker: Market ticker (e.g. "KXBTC-25MAR21-T100000").
        depth: Optional depth limit (0-100). None returns full book.

    Returns:
        Dict with yes_bids, no_bids, best_yes_bid, best_yes_ask, spread.
    """
    path = f"/trade-api/v2/markets/{ticker}/orderbook"
    headers = get_auth_headers(private_key, KEY_ID, "GET", path)

    params = {}
    if depth is not None:
        params["depth"] = depth

    resp = requests.get(
        f"{BASE_URL}/markets/{ticker}/orderbook",
        headers=headers,
        params=params,
    )
    resp.raise_for_status()
    book = resp.json()

    yes_bids = book["orderbook_fp"]["yes_dollars"]  # [[price, count], ...]
    no_bids = book["orderbook_fp"]["no_dollars"]

    result = {
        "yes_bids": yes_bids,
        "no_bids": no_bids,
        "best_yes_bid": None,
        "best_yes_ask": None,
        "spread": None,
    }

    # Best YES bid = last element of yes_dollars (ascending sort)
    if yes_bids:
        result["best_yes_bid"] = float(yes_bids[-1][0])

    # Best YES ask = $1.00 - best NO bid (last element of no_dollars)
    if no_bids:
        result["best_yes_ask"] = round(1.00 - float(no_bids[-1][0]), 6)

    # Spread = best ask - best bid
    if result["best_yes_bid"] is not None and result["best_yes_ask"] is not None:
        result["spread"] = round(result["best_yes_ask"] - result["best_yes_bid"], 6)

    return result


# --- Usage ---
ob = fetch_orderbook("KXBTC-25MAR21-T100000", depth=10)
print(f"Best YES bid:  ${ob['best_yes_bid']}")
print(f"Best YES ask:  ${ob['best_yes_ask']}")
print(f"Spread:        ${ob['spread']}")
print(f"YES bid levels: {len(ob['yes_bids'])}")
print(f"NO bid levels:  {len(ob['no_bids'])}")
```

---

## Events

| Method | Path | Description |
|---|---|---|
| `GET` | `/events` | List events. Excludes multivariate by default. |
| `GET` | `/events/{event_ticker}` | Single event detail. |
| `GET` | `/events/{event_ticker}/metadata` | Event metadata only. |
| `GET` | `/events/multivariate` | Multivariate events specifically. |
| `GET` | `/series/{series_ticker}/events/{ticker}/candlesticks` | Event-level OHLC candles. |
| `GET` | `/series/{series_ticker}/events/{ticker}/forecast_percentile_history` | Forecast percentile history. |

### Filter Parameters for GET /events

| Parameter | Description |
|---|---|
| `with_nested_markets` | Include child markets in response |
| `with_milestones` | Include milestone data |
| `status` | Filter by event status |
| `series_ticker` | Filter by parent series |
| `min_close_ts` | Events closing after this timestamp |
| `min_updated_ts` | Events updated after this timestamp |
| `cursor` | Pagination cursor |
| `limit` | Page size |

### Key Event Object Fields

| Field | Type | Description |
|---|---|---|
| `event_ticker` | string | Unique event ticker |
| `series_ticker` | string | Parent series ticker |
| `title` | string | Human-readable event title |
| `sub_title` | string | Event subtitle |
| `mutually_exclusive` | bool | If true, only one child market can resolve "yes" |
| `category` | string | Event category (e.g. `economics`, `sports`) |
| `strike_date` | string | Resolution date |
| `strike_period` | string | Resolution period |
| `markets` | array | Child markets (only present when `with_nested_markets=true`) |

---

## Series

| Method | Path | Description |
|---|---|---|
| `GET` | `/series/{ticker}` | Series metadata. |
| `GET` | `/series` | List all series. Supports `include_volume` parameter. |

---

## Exchange Status

| Method | Path | Description |
|---|---|---|
| `GET` | `/exchange/status` | Exchange active / trading active + estimated resume time. |
| `GET` | `/exchange/schedule` | Trading hours (ET) + maintenance windows. |
| `GET` | `/exchange/announcements` | Exchange announcements. |
| `GET` | `/exchange/user_data_timestamp` | Last user data validation timestamp. |
| `GET` | `/series/fee_changes` | Upcoming fee structure changes. |

---

## Search and Discovery

| Method | Path | Description |
|---|---|---|
| `GET` | `/search/filters_by_sport` | Available sports filters. |
| `GET` | `/search/tags_by_categories` | Series category tags. |

---

## Live Data

| Method | Path | Description |
|---|---|---|
| `GET` | `/live_data/{type}/milestone/{milestone_id}` | Live data for a milestone. |
| `GET` | `/live_data/batch` | Batch live data for multiple items. |

---

## Milestones

| Method | Path | Description |
|---|---|---|
| `GET` | `/milestones` | List milestones (limit 1-500). |
| `GET` | `/milestones/{id}` | Single milestone by ID. |

---

## Structured Targets

| Method | Path | Description |
|---|---|---|
| `GET` | `/structured_targets` | List structured targets. |
| `GET` | `/structured_targets/{target_id}` | Single structured target. |

---

## Pagination

All list endpoints use **cursor-based pagination**:

1. **First request:** omit the `cursor` parameter.
2. **Response** includes a `cursor` field. If non-empty, pass it as `cursor` in the next request.
3. **Stop** when `cursor` is empty or `null`.
4. `limit` controls page size (default 100-200, max varies by endpoint: 200-1000).

### Python Example: Paginate Through All Active Markets

```python
import os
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


def get_all_active_markets(limit: int = 200) -> list[dict]:
    """
    Paginate through all active markets on the exchange.

    Args:
        limit: Page size per request (max 1000).

    Returns:
        List of all active market objects.
    """
    all_markets = []
    cursor = None

    while True:
        path = "/trade-api/v2/markets"
        headers = get_auth_headers(private_key, KEY_ID, "GET", path)

        params = {"status": "active", "limit": limit}
        if cursor:
            params["cursor"] = cursor

        resp = requests.get(
            f"{BASE_URL}/markets",
            headers=headers,
            params=params,
        )
        resp.raise_for_status()
        data = resp.json()

        markets = data.get("markets", [])
        all_markets.extend(markets)

        cursor = data.get("cursor")
        if not cursor:
            break

    return all_markets


# --- Usage ---
markets = get_all_active_markets()
print(f"Total active markets: {len(markets)}")

for m in markets[:5]:
    print(f"  {m['ticker']}: {m.get('yes_bid_dollars', 'N/A')} / "
          f"{m.get('yes_ask_dollars', 'N/A')} "
          f"(vol: {m.get('volume_24h_fp', '0')})")
```

---

## Key Concepts

- **Market:** A single binary or scalar contract on a specific outcome. The atomic tradeable unit.
- **Event:** A collection of related markets. This is the primary unit users interact with on the Kalshi platform (e.g. "Will BTC exceed $100,000 by March 21?" is an event containing markets at various strike prices).
- **Series:** A grouping of related events that share the same ticker prefix (e.g. all BTC price events form the `KXBTC` series).
- **Mutually exclusive events:** When `mutually_exclusive` is true, exactly one market in the event can resolve "yes". Prices across the event's markets should sum to approximately $1.00.
