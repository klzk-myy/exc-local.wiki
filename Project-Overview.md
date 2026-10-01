# Project Overview

## What this is

A Tier-1 institutional **Foreign Exchange (FX) exchange** implementing a Central Limit Order Book (CLOB) for:

- **Spot** FX — T+1 standard, T+2 exotics, same-day USD/CAD & USD/MXN
- **Forwards / Swaps** — yield-curve pricing, ACT/360 vs ACT/365 per instrument
- **NDFs** — cash-settled at fixing
- **Options** — vanilla, barrier, binary; premium T+2, auto-exercise ≥0.5% ITM

**Trading schedule:** 24/5 — Sydney open 21:00 UTC Sunday → New York close 22:00 UTC Friday.

## Hard boundaries

| In scope | Out of scope |
|---|---|
| Fiat currencies only (USD, EUR, GBP, JPY, AUD, CAD, CHF, MXN, BRL, …) | Cryptocurrency, blockchain, crypto custody — **zero** |
| Firm CLOB liquidity | RFQ, RFS, indicative quoting, last-look (spec §6.4) |
| Banking rails: SWIFT, SEPA, FedNow, ACH, CHAPS, TARGET2, CLS PvP | Retail MT4/MT5 bridge plugins |
| Institutional: PB give-ups, bilateral credit screening, delegated roles | Multi-tier affiliate/referral programs (deferred) |
| Web UI (React 18, responsive) | Native mobile apps (deferred to v2, ruling R14) |
| Fiat cash collateral | Non-cash collateral (T-bills, gold — deferred, R16) |

## Design goals (ordered)

1. **Financial correctness above all** — double-entry GL, `Assets = Liabilities` zero-sum invariant, idempotent replay, fail-closed on any inconsistency.
2. **Deterministic low latency in the matching core only** — p99 ≤ 50µs tick-to-trade, 50k orders/sec per shard. Everything off the hot path may be slower, easier, and written in Go.
3. **Auditable by construction** — every state change derivable from WAL events; tamper-evident SHA-256 audit hash chain; every alert has a runbook.
4. **Graceful degradation, never silent corruption** — six explicitly modeled degradation modes; unknown state ⇒ halt, not guess.

## The governing contract

[`docs/Specification - Complete Exchange System Suite.md`](https://github.com/klzk-myy/exc-local/blob/master/docs/Specification%20-%20Complete%20Exchange%20System%20Suite.md) (v7.0) is the contract — 27 sections, **419 acceptance criteria** (§24), decision log (§27). All phase plans and code conform to it; deliberate improvements are recorded in §27, never silently diverged.

## Scale targets

| Metric | Target |
|---|---|
| Tick-to-trade p99 | ≤ 50µs |
| Sustained throughput | 50,000 orders/sec per shard |
| Staging gate | 75,000 orders/sec × 4h |
| Crash recovery | < 10s, zero duplicate/missing trades |
| Uptime | 99.99% (49min/year budget) |
| PostgreSQL | RPO ≤ 15s · RTO ≤ 5min |
