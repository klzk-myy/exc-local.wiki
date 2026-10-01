# Price Oracle

*Owner: Phase-19.5 · Source: `services/cmd/oracle`*

Single `PriceOracle` service consumed by margin, derivatives, and auto-halt — **one integration, no duplicates**.

## Feeds

| Feed | Type |
|---|---|
| Refinitiv | Real-time REST/WS |
| Bloomberg BFIX | Real-time API |
| ECB | Daily reference (14:00 CET) |
| Yield curves | Task 19.5.3.5 — feeds forward pricing + Tom-Next swap points |

## Price construction

- **Mark price:** median of ≥2 independent feeds, 1s cadence
- **Index price:** volume-weighted average
- **Staleness gate:** feed >5s stale → STALE; <2 feeds → **fail-closed** (halt trading)
- Fixing PriceSource binds to the published mark (closed seam)

## Failure handling

- Stale-price liquidation fallback + **flash-crash circuit breaker** (Task 19.5.3.6) — liquidation never executes off a stale mark.
- Circuit breaker cascades to consumers on oracle failure.
- Emitted codes: `ORACLE_FEED_STALE`, `ORACLE_DIVERGENCE_EXCEEDED`, `MARK_PRICE_STALE`, `MARK_PRICE_OUT_OF_BOUNDS`, `STALE_FORWARD_POINTS`, `PRICE_ORACLE_UNAVAILABLE`.
