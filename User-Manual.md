# User Manual

*Audience: platform users — retail traders, professional/institutional clients, and sub-account managers · Platform: fiat FX only (spot, forwards, swaps, NDFs, options) — no cryptocurrency*

This section is the operator-facing guide to using the exchange: creating and
securing an account, funding it, placing and managing orders, and reading your
reports. It describes **what the platform does for you and what it expects from
you** — for internal architecture see [Architecture](Architecture).

## Pages

| Page | Covers |
|---|---|
| [Getting Started](User-Manual-Getting-Started) | Registration, KYC tiers & document upload, trading access |
| [Account Security](User-Manual-Security) | Passwords, 2FA, passkeys, anti-phishing code, devices, emergency freeze |
| [Funding Your Account](User-Manual-Funding) | Deposits, withdrawals, allowlists, banking rails, cut-offs |
| [Trading](User-Manual-Trading) | The trading UI, order types, time-in-force, positions, margin |
| [Advanced Trading](User-Manual-Advanced-Trading) | Algo orders, brackets, grid bots, copy trading, FIX/API access |
| [Reports & Support](User-Manual-Reports) | Statements, confirmations, tax reports, tickets & complaints |

## Reading the platform's behavior

The exchange is **fail-closed**: when something is wrong it stops rather than
guesses. As a user you will occasionally see this as a rejection with a
machine-readable error code (e.g. `MARGIN_CALL_EXCEEDED`, `MARKET_CLOSED`).
Every rejection is atomic — a rejected order never partially executes, and a
rejected withdrawal never moves funds.

### Trading hours

FX trades **24/5**: from Sydney open **21:00 UTC Sunday** to New York close
**22:00 UTC Friday**. Outside this window new orders are rejected with
`MARKET_CLOSED`. A short pre-open auction phase runs before the weekly open.

### Degradation modes you may observe

| Mode banner | What it means for you |
|---|---|
| `ReadOnly` | You can view everything; orders and withdrawals are temporarily rejected (503 `DEGRADED_MODE`) |
| `MarketDataOnly` | Prices stream normally; trading is paused |
| `SpotOnly` | Derivatives (forwards/options) are paused; spot still trades |
| `Throttled` | Rate limits are tightened; normal-sized order flow is unaffected |
| `Maintenance` | The venue is down for maintenance; nothing is accepted |

These modes protect your balance — the platform never trades correctness for
availability. Your funds and positions are unaffected by mode changes.

### Settlement

Spot FX settles **T+1** for most pairs, **T+2** for some exotic pairs, and
**same-day** for USD/CAD and USD/MXN. Open spot positions are rolled
automatically each day at 17:00 New York time (Tom-Next) — you see this as a
swap/points adjustment, not a close and reopen.

## Demo environment

A **demo (paper trading) environment** with simulated funds is available —
mandatory for retail onboarding per ESMA/FCA/ASIC expectations and recommended
before first live trading. Demo accounts carry a `DEMO` label, expire after a
configurable period, and can never touch real banking rails.
