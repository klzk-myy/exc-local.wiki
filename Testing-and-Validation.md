# Testing and Validation

*Harness owner: Phase-01.5 · traceability owner: Phase-08 · Source: `tests/`*

## Spec-checkpoint harness (`tests/spec`)

Every phase task's SDD `Spec checkpoint:` line is extracted into a deterministic corpus — **569 checkpoints across 506 tasks**, sharded by `fnv1a32(id) % 4`. Each checkpoint gets a registered Go checker; CI runs 4 shards under a 20-min cap.

**Status semantics:**

| Status | Meaning | Fails CI |
|---|---|---|
| `pass` | implemented; assertions held | no |
| `fail`/`timeout`/`error` | implemented; assertion failed | **yes** |
| `skip` | dependency absent (env-gated) | no (unless `--fail-on-skip`) |
| `pending` | `[ ]` in docs w/o impl, or env-bound impl reports pending | no |
| `missing` | `[x]` but no impl registered | **yes** |
| `vanished` | checked checkpoint removed from docs | **yes** |

**Artifact-gated checkpoints** validate recorded run evidence instead of running wall-clock gates in CI — e.g. the 72h soak checker validates `tests/soak/artifacts/<run>/soak-report.json`, the 75k staging gate validates `tests/load/results/<run>/staging-report.json` (schema: `tests/load/staging-report.example.json`). Unmeasured criteria → `pending`; measured violations → `fail`.

## §24 acceptance traceability

All **419 acceptance criteria** carry unique Stable Test Contract IDs and map to executable tests in `tests/spec/traceability.json` — CI-gated, zero unmapped rows allowed. The production gate requires **419/419 passing**.

## Hard gates (hard stops between phases)

| Gate | Requirement |
|---|---|
| Phase-02.5 → 3+ | **72h soak** @50k/s sustained (floor 45k >1min dips), p99≤50µs, memory <75% of 16GB, zero WAL lag, recovery <10s zero dup/miss |
| Phase-04.5 → 8 | **Chaos 6 scenarios × 3 runs** — crash mid-fsync, IPC timeout, stale snapshot, trimmed WAL→PITR, PID conflict, warm-leader recovery |
| Phase-08.5 → 9 | **Staging 75k/s × 4h** — replica lag <2s, ≥10,000 WS zero drops, L3 delta exact, mid-run drill <10s, zero PD alerts |
| Phase-13.5 → 14+ | Pen test 0 Critical/<3 High; PII audit 0 leaks; 47+ runbooks; 4 tabletops < SLA |
| Phase-24 → prod | 419/419 §24 criteria passing; legal/venue/CLS/bank attestations |

## Test substrates

| Suite | Location | Purpose |
|---|---|---|
| `tests/soak` | Go loadgen + `monitor.sh` | 72h soak orchestration: crash injection, 120% bursts, hourly WAL audit, artifact archive |
| `tests/load` | `run.sh` + wsprobe/restprobe/bookpump/errblast | Phase-08 AC matrix vs real processes; unmeasured = BLOCKED never PASS |
| `tests/chaos` | chaos scenarios | Phase-04.5 validation |
| `tests/spec` | checkpoint harness | corpus + runners + golden cases |
| `tests/integration` | error-scenario suites | CI-executed against ephemeral stack |
| C++ `core/tests` | gtest | engine unit/property tests |
| Go `*_test.go` | go test -race | service tests incl. live-infra legs |
| `frontend/e2e` | Playwright | UI end-to-end; vitest unit |

## Evidence so far

- 8h soak @15k/s: 303.7M WAL entries, 0 seq gaps, 0 dup trades, peak RSS 6.9GB; found+fixed 2 real defects
- Failover bench: 116ms max recovery, 100% book parity, dup=0
- errblast live: 6k invalid orders vs real gateway+oracle — 0 5xx, 0 timeouts
- PD egress drill: real Alertmanager + recording mock — full route verified
- Grafana live drill: 5 dashboards provisioned + live scrape verified
- Restart-safety hardening (2026-10-07): engine per-boot counters (trade_id, emit_seq, pub_seq) now seed from the recovered WAL tail; settlement dedup verifies stored raw_frame content and fails closed on divergent collisions (TRADE_ID_COLLISION). Surfaced by the headed e2e suite — fills post-restart settled silently-incomplete; now verified end-to-end (fill commits trade_id ≥ wal_tail, ledger leg posts)
- Headed Playwright e2e (2026-10-07): 11/11 green incl. admin/ops console traversal (admin.spec.ts covers all 19 role-gated routes; session-credential 403s on venue-side `admin` scope are asserted as designed defence-in-depth)
