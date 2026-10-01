# Advanced Trading

*Algorithmic orders, composite orders, grid bots, copy trading, sub-accounts, and programmatic access.*

## Algorithmic orders

**Order entry → Advanced** exposes execution algos. All algos slice a parent
order into child orders over time; all support anti-gaming randomization of
slice timing/size within your constraints.

| Algo | Behavior |
|---|---|
| **TWAP** | Equal slices evenly across the schedule |
| **VWAP** | Slices sized to the historical volume curve |
| **VP (Volume Participation)** | Targets a % of real-time traded volume |
| **Scaled** | Size scales with distance from a reference price |
| **Spread** | Works the spread passively, crossing only per your limit |

Algo orders appear under **Orders → Algo** with progress, filled/remaining, and
per-slice detail; cancel the parent to stop all children.

## Composite orders

- **Bracket / OTO** (one-triggers-other): a parent entry order that, on fill,
  spawns a linked take-profit + stop-loss OCO pair around the position.
- **OPO / OPOCO** (one-protects-other): closing legs that lock and release
  proceeds as a group.
- **OCO**: linked pair — one fills, the other cancels atomically (see
  [Trading](User-Manual-Trading#order-types-core-ticket)).
- **Trailing stop**: follows the market at a distance in **pips**, **percent**,
  or **absolute** ticks; the anchor only ratchets in your favor.
- **GSLO** (guaranteed stop-loss): pays a premium (charged at fill, booked
  separately) for a stop that executes at exactly your price regardless of
  gaps.

## Grid trading bots

**Trading → Bots** runs automated grid strategies:

- Arithmetic or geometric price grids over your range.
- Buys below / sells above the reference price; each fill flips to the counter
  order — round-trip P&L accrues on the bot.
- Take-profit / stop-loss excursion terminates the bot.
- **Maximum 5 concurrent bots per account.** Every grid child order goes through
  the same risk checks as manual orders.

## Recurring & rebalancing strategies

**Trading → Strategies**:

- **Recurring conversions** — daily/weekly/monthly standing conversions
  (e.g. EUR→USD every Friday).
- **Drift rebalancing** — keeps a target allocation; sells excess / buys
  deficit when weights drift beyond your band.
- Strategy runs are gated on market hours, spread ceilings, and your account
  state; runs that hit a closed market are skipped and rescheduled, never
  doubled.
- A **strategy marketplace** offers compliance-approved templates you can
  instantiate; template configs are fixed at instantiation (copied by value).

## Copy trading & PAMM/MAM

- **Copy trading** (Trading → Copy): follow a manager with ≥ 31 days of
  incubated track record. Copy proportional to the manager, with a HALF_RISK
  scaling option. Stop copying anytime; open positions are yours to manage
  after detaching.
- **PAMM/MAM** (money managers): investors allocate into a manager's pool
  (`PAMM_INVEST` / `PAMM_REDEEM` internal movements — they never touch your
  fiat withdrawal cap). Fees accrue on a high-water-mark basis.

## Sub-accounts

Institutional accounts manage sub-accounts from **Settings → Sub-accounts**
(tiered ceiling: 20 / 100 / 1,000 by account tier, with programmatic API-key
management). Features:

- Per-sub-account trading, balances, and API keys.
- Instant free **internal transfers** between master and subs.
- **Delegated RBAC** — grant scoped roles to team members, optionally with
  **M-of-N multi-validator** approval for sensitive actions (validators cannot
  self-approve).
- Sub-account switcher in the top bar; the WS/REST scope follows the selected
  sub-account.

## Programmatic access

| Channel | Use |
|---|---|
| **REST API** `/api/v1/…` | Full account & order management, batch orders (10 submit / 20 cancel per call) |
| **WebSocket** `/ws/v1` | Interactive trading (in-band submit/cancel), private streams (orders, fills, positions, P&L, notifications), market data |
| **FIX 4.4 / 5.0 SP2** | Institutional order entry, mass quoting, drop copy, allocations (35=J/AK) |
| **SBE binary gateway** | Lowest-latency market data + entry over Aeron/multicast |

API keys: scoped permissions, IP allowlists, 90-day auto-expiry without an
allowlist — see [Account Security](User-Manual-Security#api-keys). FIX sessions
are entitled per-account with instrument allowlists and per-session throttles;
cancel-on-disconnect is available per session.

**Self-trade prevention (STP):** orders that would match the same account (or
a configured trade group) are handled per your STP mode:
`CANCEL_NEWEST` (default), `CANCEL_OLDEST`, `CANCEL_BOTH`, `DECREMENT`, or
`TRANSFER` (internalized with a prevented-match audit event). `NONE` is
available to professional/ECP accounts only.

## Market data & analytics for decision support

- **Open interest, long/short ratio, taker flow, positioning** analytics per
  instrument (5-min delayed, cohort-protected — small cohorts show
  "insufficient data" rather than leaking other traders).
- **Sentiment stream** (30s cadence) in the analytics panel.
- **Block tape** — large prints with correction/bust lineage, published on a
  delay to protect counterparties.
- **Backtesting** workspace for algo parameters against historical data.

## Performance

- **Latency:** the venue targets p99 ≤ 50µs order-to-ack inside the core.
  REST/WS round-trips depend on your network; colocated FIX/SBE is fastest.
- **Rate limits** are tier-aware; every response carries `X-RateLimit-*`
  headers. A 429 (`RATE_LIMIT_TIER_EXCEEDED`) includes `Retry-After`.
  Repeated abuse escalates to a progressive IP ban (418).
