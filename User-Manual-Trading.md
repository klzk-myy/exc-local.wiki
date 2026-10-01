# Trading

*The trading UI, order entry, order types, positions, and margin — the everyday workflow.*

## The trading screen

The main screen (**Trade**) combines:

- **Order book** (L2 depth, configurable 5/10/20 levels) and **depth chart**.
- **Chart** — TradingView-style candles across 12 intervals (1s → 1d) with
  indicators; chart trading (drag orders on the chart) in Pro mode.
- **Order entry** (ticket on the right).
- **Positions & orders panel** — open orders, positions, order/trade history.
- **BBO ticker** and recent trades tape.

**Pro / Lite toggle** (top bar): Lite shows a simplified ticket and read-mostly
layout; Pro exposes the full workspace (customizable panels, saved workspaces).
Your layout persists per account.

## Placing an order

1. Pick the instrument (e.g. `EUR/USD`). Instrument metadata — tick size, lot
   size, min notional, trading state — is shown in the ticket header.
2. Choose **Buy** or **Sell**.
3. Choose the **order type** and fill in the fields (validation is live —
   invalid tickets show the exact reason before submit).
4. Use **Preview** to see estimated cost/proceeds, fees, margin impact, and a
   `risk_level` indicator before committing.
5. **Confirm** (high-severity actions show a confirm modal). The order appears
   in Open Orders with live status.

**Quick quantity:** percentage sliders set size as % of available balance;
the **position/margin calculator** computes size from risk.

### Time-in-force

| TIF | Meaning |
|---|---|
| `GTC` | Good-til-cancelled — rests until filled/cancelled (max lifetime 90 days) |
| `DAY` | Expires at end of the trading day |
| `GTD` | Good-til-date — you pick the expiry |
| `IOC` | Immediate-or-cancel — fills what it can now, remainder cancelled |
| `FOK` | Fill-or-kill — entire quantity now, or nothing |

### Order types (core ticket)

| Type | Use |
|---|---|
| `LIMIT` | Resting order at your price or better |
| `MARKET` | Immediate fill at best available; **slippage protection** — set `max_slippage_bps` to cap how far through the book it may walk (converted to a synthetic limit) |
| `STOP` | Triggers a market order when price hits `stop_price` |
| `STOP_LIMIT` | Triggers a limit order at `stop_price` |
| `ICEBERG` | Shows only `display_qty` of the real size on the book |
| `PEGGED` | Auto-reprices with the market: peg-to-mid, peg-to-primary (join best), peg-to-market (cross spread), with optional offset and a hard limit collar |
| `MOO` / `MOC` | Market-on-open / market-on-close — participate in the daily open/close auctions |
| `OCO` | One-cancels-other: two linked orders (typically TP + SL) — when one fills, the sibling cancels atomically |

Conditional orders support **dual trigger sources**: `LAST_PRICE`,
`MARK_PRICE`, or `INDEX_PRICE` — the mark/index triggers use the venue's
oracle price, so a wick on last trade alone can't stop you out.

**Execution flags:** `post_only` (maker-only — rejected if it would cross),
`reduce_only` (can only shrink a position, never grow/flip it).

## Positions & margin

The **Portfolio** screen shows positions, equity, used/free margin, and
**margin level %** with the ESMA thresholds:

| Level | Meaning |
|---|---|
| > 120% | Healthy |
| ≤ 120% | **Margin-call warning** — notifications; reduce or add collateral |
| ≤ 100% | **Margin call** — new margin-increasing orders are rejected (`MARGIN_CALL_EXCEEDED`) |
| ≤ 50% | **Stop-out** — positions are liquidated, largest-loss first |

- **Leverage** (retail ESMA): 30:1 majors, 20:1 minors, 10:1 exotics. CFTC
  (US retail): 50:1 majors, 20:1 minors. Professional/institutional: negotiated.
  Leverage also **reduces by notional band** as your exposure grows (tiered
  leverage).
- **Netting vs hedging** account mode: netting merges same-pair exposure (ESMA
  retail default); hedging allows simultaneous long/short (institutional).
- Retail accounts have **negative balance protection**: your balance cannot go
  below zero; a deficit is absorbed by the venue's insurance fund.
- **Liquidation process** is an auction, not a market dump: a 5s CALL phase
  (extendable ≤60s) invites bids near the liquidation price; only residual
  size force-cashes. LP participants get a rebate from the insurance fund.
  Large positions are sliced (ADV-proportional tranches) to limit impact.
- Your **ADL priority indicator** (on the position) shows how close a position
  is to auto-deleveraging assignment if the insurance fund is ever depleted.

## Quick actions

One-click buttons on any position: **reverse**, **close**, **close-all /
flatten** (account-wide). These skip the ticket but still go through full risk
checks.

## Order management

- **Amend:** quantity-down preserves your queue priority; price change or
  quantity-up loses it (standard price-time rules). Atomic cancel-replace is
  available (`keep-priority` flag shown when eligible).
- **Mass cancel:** by instrument, side, type, or the whole account.
- **Dead-man switch / countdown cancel-all:** a dead-man countdown (REST/WS/FIX)
  cancels everything if your client stops heart-beating — essential for API
  trading.

## Order rejections

Rejections are atomic and carry a code. Common ones:

| Code | Meaning / fix |
|---|---|
| `MARKET_CLOSED` | Outside the 24/5 session (Sun 21:00 UTC → Fri 22:00 UTC) |
| `INSUFFICIENT_BALANCE` / `MARGIN_CALL_EXCEEDED` | Not enough free margin — reduce size or add collateral |
| `PRICE_ORACLE_UNAVAILABLE` | External price feeds stale — trading fails closed, retry shortly |
| `SLIPPAGE_EXCEEDED` | Market order moved past your `max_slippage_bps` |
| `RATE_LIMIT_TIER_EXCEEDED` | Too many requests — back off; `Retry-After` tells you when |
| `DEGRADED_MODE` | Venue in a protective mode (see [modes](User-Manual#degradation-modes-you-may-observe)) |
| `STP_*` | Self-trade prevention: your order would match your own — see STP modes in [Advanced Trading](User-Manual-Advanced-Trading) |

## Notifications

Fills, margin warnings, liquidations, deposits, withdrawals, and security
alerts arrive in-app (private WS channel), by email, and by push when
configured (**Settings → Notifications**, with quiet hours).
