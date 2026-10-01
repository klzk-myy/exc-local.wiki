# Market Data

*Owner: Phase-06 (distribution), Phase-17 (L3), Phase-23 (data products) · Source: `services/cmd/marketdata`*

## Channels

| Channel | Content | Transport |
|---|---|---|
| Interactive WS | book@/depth@/trades@/tickers, private user streams | JSON over WS |
| L3 order-level | per-order events, real-time, **no conflation** | WS |
| Institutional multicast | **SBE A/B feeds** + TCP replay/snapshot recovery | Aeron UDP |
| REST | OHLCV history, instruments, ticker snapshots | JSON |
| TradingView UDF | `/history` → pre-materialized `fx_klines` | REST |

## Guarantees

- WS **session-resume protocol**: sequence numbers + ring-buffer replay; missed events re-fetched, never silently skipped.
- WS message rate limiting + abuse protection.
- Graceful drain on deploy; `system.status` events on degradation transitions.
- L2/L3 serialization **never padded with phantom levels** — sparse books show sparse books.

## OHLCV / klines

9 timeframes aggregated into **ClickHouse `fx_klines`** (pre-materialized contract — Task 6.3.8): historical chart endpoints and TradingView query materialized tables; **runtime scans on raw trades are prohibited**.

## Data products (Phase-23)

- Historical tick REST API (ClickHouse, cursor pagination, JSON/CSV)
- Data export jobs (CSV/JSON/Parquet) with quota codes (`EXPORT_LIMIT_EXCEEDED` etc.)
- Premium feed subscriptions

## Storage

Ticks → ClickHouse MergeTree, daily partitions, LZ4, **90-day raw TTL / 5-year aggregate retention**; ≥50k inserts/s sustained. Market data SLA: p99 WS push ≤ 100ms, uptime 99.95% — measured server-side p99 36.7µs / e2e 185µs at 6k msgs/s.
