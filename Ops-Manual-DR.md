# Disaster Recovery

*Multi-region topology, RPO/RTO contract, failover procedures, and the drill program. Runbook: `docs/ops/dr.md`, executable: `deploy/dr/failover-runbook.sh` + `scripts/ops/dr_drill_runner.sh`.*

## RPO / RTO targets (spec §18.3 — contractual)

| Component | RPO (max loss) | RTO (max downtime) |
|---|---|---|
| Order book (in-memory + WAL) | **0** (dual-write WAL) | 10s (warm recovery) |
| PostgreSQL (orders, trades) | 15s | 5min |
| WAL streams | **0** (dual-write + S3 archive) | 30s |
| Market data | 10s | 2min |
| ClickHouse (analytics) | 60s | 30min |
| User data | 5min | 10min |

**Accepted residual risk (spec §18.3):** site loss can drop up to 15s of
cross-region fills. This is *disclosed and remediated* through PB-restitution
(Task 24.3.14) and failed-settlement chains — never silently closed.

## Topology

| Tier | Region | Role |
|---|---|---|
| Primary | dc1 | active: C++ core + Go services + PG primary (semi-sync) + Redis Sentinel primary |
| Secondary | dc2 | warm standby: C++ replaying WAL, PG semi-sync replica, Redis replica, K8s scaled warm |
| Tertiary | dc3 | cold: PG base backups + WAL archive + Redis RDB (restore-on-declaration only) |

Data paths: PG `synchronous_standby_names = 'FIRST 1 (pg-dr-secondary)'` +
`synchronous_commit = remote_flush` (flush-ack **is** the ≤15s RPO bound) ·
Redis secondary via `replicaof` (outside the in-region Sentinel quorum — WAN
partition safety) · WAL segments → S3 **WORM** bucket with CRR to
`exchange-wal-archive-dr` (15-min rule).

## Failover (declare → promote → replay → reroute → audit → ladder)

```sh
deploy/dr/failover-runbook.sh          # guided, fail-closed at each gate
```

Sequence (spec §18.6.4):

1. **Declare** — incident commander declares site loss (dual-control).
2. **Promote storage** — PG: `pg_ctl promote` on the semi-sync replica
   (measured ~0.4s promote in drills); Redis: `REPLICAOF NO ONE` + Sentinel
   re-registration (~3s promotion in drills).
3. **WAL catch-up** — `exchange:replay-from-archive` from the S3 WORM archive
   if the replica lagged.
4. **Edge reroute** — Anycast DNS / edge failover (15–30s target; ~6.7s in
   HAProxy drills).
5. **6-stage pre-open integrity audit** (mandatory, spec §18.6.5) — zero-sum GL
   conservation, non-negative balances, book↔WAL sequence equivalence,
   monotonic execution IDs, external statement reconciliation, CLS PvP
   confirmations. Stage 1 (zero-sum) has **no fallback** — imbalance freezes
   the reopen. Stages 5–6 (nostro/CLS) may defer past 120s and reopen with
   suspense flags (§18.6.7).
6. **Resumption ladder** — `CANCEL_ONLY` 60s grace (participants purge stale
   risk) → FIX `TradingSessionStatus` broadcast + gap-fill → WS `resume`
   replay → 5s call auction → `Normal`.

## Single-shard crash (not a site event)

Local crash → standby promotion within **RTO ≤3s**, RPO=0: 4KB-aligned dirty
WAL flush on the way down, follower promotes on the same WAL+snapshot dirs,
fingerprint parity verified (`tests/chaos` scenarios s1/s6 drill this 3×).

## Drill program (quarterly, mandatory)

Runner: `scripts/ops/dr_drill_runner.sh`; evidence: `docs/incidents/drills/`.

| Drill | Scope | Latest measured |
|---|---|---|
| D1 composite | declare → promote → audit → ladder (full chain) | runner committed; live secondary region pending |
| PG semi-sync failover | kill primary → promote → verify 0 committed loss | 416ms promote, 200/200 flush-acked rows, gap 0s |
| Redis Sentinel failover | promotion + client rediscovery | 2,948ms promote, 76ms client rediscovery |
| WAL parity | replay-from-archive equivalence | ≤116ms |
| Edge failover | HAProxy map flip under load | ~6.7s, 500/500 zero-drop |
| ClickHouse replication/restore | keeper-promoted replica + S3 restore | 111ms replicate / 188–356ms restore |
| Tabletop T4 | full DR decision walkthrough | executed, PASS < SLA |

Single-failure-domain caveat: drills run on a single-host topology — treat
timings as lower bounds, not production guarantees.

## WORM & backup integrity

- WAL archive bucket is **WORM (Object Lock, COMPLIANCE mode)** — delete/
  overwrite returns 403 until retention expiry (drilled:
  `deploy/scripts/worm_lock_drill.sh`).
- `deploy/crons/verify-worm-integrity.sh` — scheduled integrity proof.
- PG base backups: `deploy/crons/pg-base-backup.sh`; PITR restore procedure
  `deploy/postgres/restore_pitr.sh` (smoke: `pitr_smoke.sh`).
