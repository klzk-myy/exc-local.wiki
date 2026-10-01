# Degradation and Resilience

## Strict Fail-Closed Zero-Loss Pessimism (spec §2.7)

The overarching invariant: any ambiguous, corrupt, or invariant-violating state triggers immediate deterministic fail-closed behavior, structured audit emission, and graceful degradation. **Never** lost client funds, corrupted balances, unhedged positions, or non-deterministic execution.

## Error severity hierarchy

| Tier | Class | Triggers | Handling |
|---|---|---|---|
| **L0** | Critical/Fatal (P0) | WAL CRC failure, zero-sum ledger imbalance, PTP skew >100µs, matching panic, memory corruption | Immediate core halt (`SIGTERM`), crash diagnostics + WAL offset dump, warm-standby failover via WAL replay ladder, P0 page |
| **L1** | Systemic (P1) | Sentinel failover, IPC ring >80%, PG replica lag >5s, oracle staleness >5s, CH ingestion lag | Automated mode transition, circuit breaker, load shedding, 30s hysteresis recovery |
| **L2** | Transaction (P2) | Margin shortfall, negative balance, credit exhaustion, STP self-match, 2PC timeout >10ms, CLS mismatch | Atomic rejection, zero side-effects, rollback of reservations, DLQ spool, break queue |
| **L3** | Edge/Protocol (P3) | Malformed JSON/FIX/SBE, HMAC mismatch, replay >30s, rate breach, unauthorized IP | Fast reject at gateway edge before IPC, standardized envelope, security metric, progressive IP ban (HTTP 418) |

## Degradation modes — 6, exact casing (Phase-02 ModeManager)

| Mode | Trigger | Behavior | Recovery |
|---|---|---|---|
| `Normal` | default | all systems | — |
| `ReadOnly` | matching-loop p50 self-probe > 500µs; shard unhealthy | orders rejected `DEGRADED_MODE`; reads/WS continue | auto when p50 < 100µs for 60s |
| `MarketDataOnly` | PG down / WAL corrupted | trading blocked; market data from memory snapshot | PG failover + WAL verified |
| `SpotOnly` | derivatives engine unhealthy | spot continues; forwards/swaps/options blocked | derivatives shard recovered |
| `Throttled` | capacity > 80% (queue >250 for 30s) | rate limits 50%; priority queue tier order | auto < 60% for 5min |
| `Maintenance` | planned deploy | new orders blocked; cancels stay available | admin re-enables |

Visibility: `X-Degradation-Mode` header, WS `system.status`, P2 ReadOnly/Throttled, P1 MarketDataOnly/SpotOnly. Transitions trip <500ms; restoring `Normal` needs **30s consecutive healthy telemetry** (hysteresis).

Scoped degradation: sanctions-feed loss blocks affected flows instead of full `ReadOnly` (Phase-21 AC #43).

## Recovery architecture

- **Core recovery:** snapshot → WAL replay → `book_seq == tail` assert → graduated ladder (WAL repair → snapshot rebase → fail-closed halt + `recovery_reports`) — <10s, zero dup/miss
- **WAL archive:** segment → S3 (ETag verify) → trim → 90d → Glacier → CRR to DR region; `exchange:replay-from-archive`
- **PostgreSQL PITR:** `wal_level=replica`, S3 archive, nightly base backup — RPO ≤15s / RTO ≤5min, monthly drill
- **Redis DR:** replica promotion RPO ≤5s / RTO ≤30s
- **5-phase recovery state machine** (Task 4.3.10): `NORMAL→CRASH_DETECTED→FENCED_INGRESS_CLAMP→STANDBY_PROMOTION→WAL_REPLAY_LADDER→DATA_INTEGRITY_AUDIT→CANCEL_ONLY_GRACE→REOPENING_AUCTION→NORMAL` — 64-bit monotonic lease epoch fencing, mandatory pre-open 6-stage integrity audit, 60s CANCEL_ONLY grace, FIX `TradingSessionStatus` + WS resume, 5s call-auction uncross
- **Chaos gate (Phase-04.5):** 6 scenarios × 3 runs — crash mid-fsync, IPC timeout/requeue, stale snapshot full replay, trimmed WAL→PITR, PID conflict fail-closed, warm recovery after leader crash
