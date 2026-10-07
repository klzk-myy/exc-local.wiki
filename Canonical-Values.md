# Canonical Values — Do Not Drift

If a conflicting value appears anywhere in the repo, **these win**; the conflict is a defect (fix the old text, keep a "(supersedes …)" note). Authoritative list: [`AGENTS.md`](https://github.com/klzk-myy/exc-local/blob/master/AGENTS.md).

## Performance & limits

| Topic | Canonical value |
|---|---|
| Tick-to-trade p99 | **≤ 50µs** (supersedes ≤ 1ms) |
| Tick-to-trade p999 | ≤ 5ms |
| Sustained throughput | **50,000 orders/sec per shard**; staging gate **75k/sec × 4h** |
| Crash recovery | < 10s, zero duplicate/missing trades |
| Uptime | 99.99% |
| Load shedding | starts queue depth > 500 → `503 CAPACITY_EXCEEDED`; recovers < 250 |
| Cache warming | P0 within 30s, P1 within 5s after recovery |

## Money movement

| Topic | Canonical value |
|---|---|
| Withdrawal confirmation window | **15 min** |
| Review tiers (withdrawal & deposit anti-fraud) | `<$10K auto / $10K–$50K standard / >$50K PENDING_REVIEW + 4h` |
| Same-bank cooldown / new account hold | 30 min / 24 h |
| Dual control | 2 distinct approvers within **15 min** |

## Risk & liquidation

| Topic | Canonical value |
|---|---|
| Leverage (retail) | **ESMA 30:1 major / 20:1 minor / 10:1 exotic**; CFTC 50:1/20:1; professional negotiable |
| Liquidation scanner | **2s** cadence |
| Auction | trigger OI > 1%; **CALL 5s**; EXTEND ≤ 60s total; floors ×0.98/×1.02 of `liquidation_price`; 0.5% decay per 5s EXTEND; FORCE_CASH ×0.95/×1.05; LP rebate **0.05% from insurance fund** |
| Margin call | `margin_level_pct ≤ 111.1%`, 15-min deposit window |

## Operations

| Topic | Canonical value |
|---|---|
| Degradation modes (exact casing) | `Normal · ReadOnly · MarketDataOnly · SpotOnly · Throttled · Maintenance` |
| Error severity | **L0** Critical/P0 core halt · **L1** Systemic/P1 degradation · **L2** Transaction/P2 atomic rejection · **L3** Edge/P3 gateway reject/IP ban — invariant: **Strict Fail-Closed Zero-Loss Pessimism** |
| Mode hysteresis | trip < 500ms; restore `Normal` after **30s** consecutive healthy telemetry |
| DR targets | Redis RPO ≤ 5s / RTO ≤ 30s · PostgreSQL RPO ≤ 15s / RTO ≤ 5min |
| Circuit breaker | 5 tiers: INSTRUMENT ±5%/60s · ACCOUNT 3 rapid losses · VOLUME_SPIKE z≥4σ · OPTIONS_IV +200% · MARKET_WIDE >20% on >2 instruments |
| Incident SLA | P0: 15-min ack / 1-h mitigation · P1: 30-min/4-h · P2: 2-h/24-h · P3: next business day; post-mortem ≤48h |
| Clock sync | PTP IEEE 1588v2 within **100µs** of UTC (MiFID II RTS 25) |

## Domain

| Topic | Canonical value |
|---|---|
| Settlement | **T+1** most spot · **T+2** exotics · **same-day** USD/CAD, USD/MXN |
| Trading hours | **24/5** (Sydney open 21:00 UTC Sun → NY close 22:00 UTC Fri) |
| Price oracle | Refinitiv / Bloomberg BFIX / ECB — ≥2 sources, **5s staleness gate**, fail-closed |
| RBAC roles | Super Admin · Risk Manager · Compliance Officer · Finance Ops · Support Agent · Read-Only Auditor |
| KYC tiers | **T0 / T1 / T2** (+ institutional manual review) |
| EOD rollover | 21:00 UTC Tom-Next; **Wednesday = 3×** rollover |

## Corpus counts

| Metric | Value |
|---|---|
| §24 acceptance criteria | **419** |
| Phase tasks | **506** across 31 plans |
| Spec checkpoints | **569** extracted, all bound |
| AC rows | 1,079 (976 core + 103 buffer) |
| Emitted error codes | **295** registered (207 §23 rows + 88 local/matrix-resident) |
| Migrations | **216** `.up.sql` files |
