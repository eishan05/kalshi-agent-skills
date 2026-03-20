# FIX Protocol Reference

Reference for Kalshi FIX protocol connectivity. This is for institutional, low-latency use cases.

> **Note:** Most agent builders should use the REST API + WebSocket. FIX is for specialized institutional use cases requiring ultra-low latency.

---

## Overview

Kalshi supports the FIX (Financial Information eXchange) protocol for institutional connectivity. The implementation uses **FIXT.1.1 / FIX50SP2** (not FIX 4.4).

---

## Connection Details

### Hosts

| Environment | Host |
|---|---|
| Production | `fix.elections.kalshi.com` |
| Demo | `fix.demo.kalshi.co` |

### Ports and Sessions

| Port | TargetCompID | Purpose |
|---|---|---|
| 8228 | `KalshiNR` | Order entry (no retransmission) |
| 8230 | `KalshiRT` | Order entry (with retransmission) |
| 8229 | `KalshiDC` | Drop copy (execution reports) |
| 8231 | `KalshiPT` | Post trade (settlement notifications) |
| 8232 | `KalshiRFQ` | Request for quote flow |

### Connection Rules

- **TLS required** -- no plain TCP connections
- **One connection per API key** per session type
- **2048-bit RSA PKCS#8** key pair required
- **Maintenance window:** Thursdays 3-5 AM ET (sequence numbers reset to 1)

---

## Session Management (Logon 35=A)

### Required Logon Tags

| Tag | Name | Value |
|---|---|---|
| 98 | EncryptMethod | `0` (None) |
| 96 | RawData | Base64 RSA-PSS signature (see below) |
| 108 | HeartBtInt | Must be > 3 seconds |
| 1137 | DefaultApplVerID | FIX50SP2 |
| 141 | ResetSeqNumFlag | `Y` (required for KalshiNR, KalshiDC, KalshiPT) |

### Optional Logon Tags

| Tag | Name | Description |
|---|---|---|
| 8013 | CancelOrdersOnDisconnect | Auto-cancel all orders when session disconnects |
| 21011 | SkipPendingExecReports | Skip pending execution reports on reconnect |
| 21005 | UseDollars | Enable subpenny dollar pricing (up to 4 decimal places) |

### FIX Signature Construction

Sign the following string with RSA-PSS:

```
SendingTime + SOH + MsgType + SOH + MsgSeqNum + SOH + SenderCompID + SOH + TargetCompID
```

Where SOH is the FIX field delimiter (ASCII 0x01). Base64-encode the result into tag 96 (RawData).

---

## Order Entry (35=D NewOrderSingle)

### Key Tags

| Tag | Name | Description |
|---|---|---|
| 11 | ClOrdID | Client order ID |
| 38 | OrderQty | Quantity (decimal for fractional) |
| 40 | OrdType | `2` = Limit (only type supported) |
| 44 | Price | Price in cents or dollars (if UseDollars enabled) |
| 54 | Side | `1` = Buy YES, `2` = Sell NO |
| 55 | Symbol | Market ticker |
| 59 | TimeInForce | `0`=Day, `1`=GTC, `3`=IOC, `4`=FOK, `6`=GTD |
| 18 | ExecInst | `6` = Post Only |
| 79 | AllocAccount | Subaccount (0-32) |
| 526 | SecondaryClOrdID | Order group ID |
| 2964 | SelfTradePreventionType | STP type |
| 21006 | CancelOrderOnPause | Auto-cancel on exchange pause |
| 21009 | MaxExecutionCost | Maximum total cost |

### Cancel (35=F) and Cancel/Replace (35=G)

Standard FIX cancel and cancel/replace messages. Cancel/Replace can modify price and quantity.

### Mass Cancel (35=q)

Cancel multiple orders in a single message.

---

## Execution Report (35=8)

### OrdStatus Values

| Value | Status |
|---|---|
| 0 | New |
| 1 | Partially Filled |
| 2 | Filled |
| 4 | Canceled |
| 6 | Pending Cancel |
| 8 | Rejected |
| A | Pending New |
| C | Expired |
| E | Pending Replace |

---

## Order Groups (35=UOG request, 35=UOH response)

| Action Code | Action |
|---|---|
| 1 | Create order group |
| 2 | Reset group |
| 3 | Delete group |
| 4 | Trigger group (cancel all) |
| 5 | Update limit |

---

## RFQ Messages

| MsgType | Name | Purpose |
|---|---|---|
| 35=R | QuoteRequest | Request a quote |
| 35=S | Quote | Provide a quote |
| 35=AI | QuoteStatusReport | Quote status update |
| 35=Z | QuoteCancel | Cancel a quote |
| 35=U9 | QuoteCancelStatus | Cancel status |
| 35=U7 | QuoteConfirm | Confirm a quote |
| 35=U8 | QuoteConfirmStatus | Confirm status |

Quotes have a **30-second confirmation deadline** after acceptance.

---

## Drop Copy (Port 8229)

Provides execution reports for all fills and order state changes. Useful for reconciliation.

| MsgType | Name | Purpose |
|---|---|---|
| 35=U1 | EventResendRequest | Request resend of events |
| 35=U2 | EventResendComplete | Resend completed |
| 35=U3 | EventResendReject | Resend rejected |

**Lookback window:** last 3 hours only.

---

## Market Settlement (35=UMS)

Settlement notifications delivered via KalshiPT and KalshiRT sessions. Includes market result and settlement value.

---

## Subpenny Pricing

Enable with tag 21005 (UseDollars) = "Y" in Logon. Prices are then in dollar format with up to 4 decimal places instead of integer cents.

---

## Error Handling

### Session-Level Reject (35=3)

Standard FIX session reject codes 0-11 (invalid tag, required field missing, etc.).

### Business Message Reject (35=j)

Application-level reject codes 0-5.

### Order Reject Reasons (Tag 103)

Specific order rejection codes 1-99 covering insufficient funds, invalid price, market closed, etc.

### Cancel Reject Reasons (Tag 102)

| Code | Meaning |
|---|---|
| 0 | Too late to cancel |
| 1 | Unknown order |
| 99 | Other |

---

## When to Use FIX vs REST/WebSocket

| Criteria | FIX | REST + WebSocket |
|---|---|---|
| Latency requirements | Ultra-low latency | Adequate for most use cases |
| Infrastructure | Existing FIX engine | Standard HTTP client |
| Integration effort | Higher (session management) | Lower (simpler protocol) |
| Documentation | Provided to approved participants | Publicly available |
| Self-serve access | No -- requires Kalshi approval | Yes |
| Best for | Institutional market makers, HFT | API bots, agents, analytics |

---

## Getting Started

FIX connectivity is **not available via self-serve**. To get started:

1. Contact Kalshi to request FIX access.
2. Kalshi evaluates your use case and trading volume.
3. Approved participants receive detailed FIX specification documents and connectivity credentials.
