# Multivariate Events Reference

Deep reference for Kalshi multivariate event and collection endpoints. Code examples use Python for illustration; adapt to your language.

> **REQUIRED BACKGROUND:** Examples reference a `kalshi_request(method, path, ...)` helper that signs and sends HTTP requests. See `authentication.md` for signing implementation.

---

## Overview

Multivariate events have **collections** of related markets. They are excluded from the standard `GET /events` endpoint. Use the dedicated endpoints below.

---

## Endpoints

### Multivariate Events

| Method | Path | Description |
|---|---|---|
| `GET` | `/events/multivariate` | List multivariate events (use instead of `GET /events`) |

### Collections

| Method | Path | Description |
|---|---|---|
| `GET` | `/multivariate_event_collections` | List all collections |
| `GET` | `/multivariate_event_collections/{collection_ticker}` | Get a single collection |
| `POST` | `/multivariate_event_collections/{collection_ticker}` | Create a market in a collection (limit: 5,000/week) |
| `PUT` | `/multivariate_event_collections/{collection_ticker}/lookup` | Lookup tickers for markets in a collection |
| `GET` | `/multivariate_event_collections/{collection_ticker}/lookup` | Lookup history for a collection |

---

## Fetching Multivariate Events

The standard `GET /events` endpoint **excludes** multivariate events by default. You can either:
- Use `GET /events/multivariate` to fetch only multivariate events
- Pass `mve_filter=only` to `GET /markets` to get only MVE markets

---

## Python Example: List Multivariate Events, Get Collection Markets

```python
# Fetch multivariate events
mv_events = kalshi_request("GET", "/events/multivariate", params={
    "limit": 50,
})

for event in mv_events.get("events", []):
    print(f"Event: {event['event_ticker']} -- {event.get('title', '')}")
    print(f"  Category: {event.get('category', 'N/A')}")
    print(f"  Status:   {event.get('status', 'N/A')}")

# List all multivariate collections
collections = kalshi_request("GET", "/multivariate_event_collections")

for coll in collections.get("collections", []):
    coll_ticker = coll["collection_ticker"]
    print(f"\nCollection: {coll_ticker}")
    print(f"  Title: {coll.get('title', 'N/A')}")

    # Get detailed info for this collection
    detail = kalshi_request(
        "GET", f"/multivariate_event_collections/{coll_ticker}"
    )
    print(f"  Markets count: {len(detail.get('collection', {}).get('markets', []))}")

    # Lookup tickers for markets in this collection
    lookup = kalshi_request(
        "PUT", f"/multivariate_event_collections/{coll_ticker}/lookup",
        json={"selected_legs": [{"side": "yes"}]},
    )
    for ticker_info in lookup.get("tickers", []):
        print(f"    Ticker: {ticker_info}")

    # Get lookup history
    history = kalshi_request(
        "GET", f"/multivariate_event_collections/{coll_ticker}/lookup"
    )
    for entry in history.get("history", [])[:5]:
        print(f"    History: {entry}")
```
