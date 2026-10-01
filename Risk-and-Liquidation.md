# Risk and Liquidation

*Owner: Phase-19 (margin, ADL, insurance fund, PB credit) · Source: `services/internal/risk`*

## Margin modes

| Mode | Behavior |
|---|---|
| CROSS | Entire balance as margin; liquidate when equity < maintenance |
| ISOLATED | Only the position's assigned margin at risk |
| PORTFOLIO | Netting across positions; margin = f(net exposure, correlation) — 90-day correlation matrix, 20% floor |

- **Cross-currency USD numeraire normalization:** `required_margin_quote × rate_to_usd` before summing `used_margin`; mark prices batch-loaded O(N), no N+1 (invariant #5).
- **Tiered leverage by notional** — dynamic reduction per exposure band.
- Margin level % display with ESMA warning/stop-out thresholds (120/100/50%).
- Netting vs hedging mode toggle (ESMA retail netting; institutional hedging).
- Margin model stress-testing/backtesting harness.
- **Retail negative-balance protection:** fund absorbs residuals, never debited (`NEGATIVE_BALANCE_PROTECTED`); insurance-fund debit + GL posting.

## Leverage (retail)

ESMA **30:1 major / 20:1 minor / 10:1 exotic** · CFTC 50:1/20:1 · professional/institutional negotiable.

## Prime brokerage credit

- Pre-trade **NOP/DSL** limits; mutual bilateral credit screening — clients only see credit-eligible liquidity.
- Position transfers (give-ups/allocations/admin adjustments) atomically rebalance `balances.locked` within one `SERIALIZABLE` tx.
- PB credit restitution on settlement failure (Task 24.3.14).

## Margin call → liquidation pipeline

1. `margin_level_pct ≤ 111.1%` → `MarginCallNotified` + **15-min deposit window**; position-increasing orders rejected `MARGIN_CALL_EXCEEDED` (reduce-only bypass).
2. Unrestored → queued for liquidation (not immediate close).
3. **2s scanner** sweeps CROSS/PORTFOLIO; event-driven dispatch sub-ms on mark ticks.
4. ≤1% OI → direct close; **>1% → auction**; >5% ADV → tranche-sliced ≤10% ADV, 2s inter-slice delay.
5. Auction: CALL **5s** → FILL within floor ×0.98/×1.02 of `liquidation_price` → EXTEND ≤60s (5s steps, floor −0.5%/step) → FORCE_CASH at mark ×0.95/×1.05; deficiency → insurance fund; LP filler earns **0.05% rebate from fund**.
6. Fund depleted → **ADL** by profit/leverage ranking.
7. Stale oracle ⇒ fallback policy + flash-crash breaker — **never liquidate off a stale mark**.
8. Worker resilience: mutex contention releases back to queue w/ exponential backoff, dedup-key clearing, `LIQUIDATION_WORKER_LOCK_TIMEOUT` on exhaustion — fail-closed anti-stranding.

## Circuit breaker (5 tiers, Phase-13)

INSTRUMENT ±5%/60s · ACCOUNT 3 rapid losses >5% equity/5min · VOLUME_SPIKE z≥4.0σ · OPTIONS_VOLATILITY IV +200% vs 30d avg · MARKET_WIDE >20% on >2 instruments. States `CLOSED→OPEN→HALF_OPEN→CLOSED`; 10/10 probes in 30s recover; ACCOUNT/MARKET_WIDE need manual dual-control reset.
