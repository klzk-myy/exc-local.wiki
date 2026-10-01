# Monitoring & Alerts

*Two independent alert paths · SLOs and error budgets · dashboards · the runbook contract.*

## Alert dispatch — two paths, both must work

| Path | Source | Transport | Routing |
|---|---|---|---|
| **Prometheus-side** | `deploy/prometheus/rules/exchange-alerts.yml` + `deploy/prometheus/alerts.yml` + `deploy/monitoring/{capacity,redis-sentinel}-alerts.yml` (eval 15s / scrape 15s) | Alertmanager `deploy/prometheus/alertmanager.yml` | `p0`→PagerDuty (group_wait 0s, repeat 15m) · `p1`→PagerDuty (repeat 1h) · `p2`→PD ticket + `#exchange-ops` · `p3`→info ticket + Slack |
| **In-process fail-safe** | `services/internal/observability/rules.go` evaluator | NATS `ops.alerts.{monitoring,settlement,recovery,support}` | ops alerting bridge; inspectable via `natsctl` + admin metrics |

**Inhibit rules:** a firing P0 suppresses p1–p3 on the same
`service`+`shard`; P1 suppresses P3. Never silence an inhibited alert —
silence the root cause only.

PagerDuty/Slack credentials come from Vault/KMS env at container start
(`PAGERDUTY_P{0..3}_SERVICE_KEY`, `SLACK_OPS_WEBHOOK_URL`) — never committed.

**PagerDuty outage fallback:** SMS/phone tree — primary SRE → secondary SRE →
Core Eng Lead → VP Eng → CTO (numbers in the on-call record). Activating the
fallback is itself a P2 (monitoring redundancy lost).

## The runbook contract

Every deployed alert rule has a runbook in `docs/runbooks/`, enforced by CI
(`scripts/ci/check_alert_rules.py` — the `runbook:` annotation must resolve).
Every runbook follows the same structure: **Symptom → Diagnosis → Mitigation →
Escalation**, with each mitigation naming the exact mechanism (binary,
endpoint, Redis key, table, config path). If a mechanism doesn't exist yet the
runbook says `— pending <phase/task>` rather than improvising.

The full alert→runbook matrix lives in `docs/runbooks/README.md`. Most-paged
families:

| Family | Runbook | Severity |
|---|---|---|
| `L0ErrorObserved` / engine halt | `l0-error-observed.md`, `engine-halt-failover.md` | P0 |
| `WALLagGrowing` / `WAL_RECOVERY_HALT` | `wal-lag-growing.md`, `wal-recovery-halt.md` | P1/P0 |
| `Bridge*` ×3 (lag/heartbeat/disconnect) | `bridge-*.md` | P1 |
| `ReconciliationMismatch` / sweep stalled | `reconciliation-*.md` | P1 |
| `DegradationModeActive` / `CircuitBreakerOpen` | `degradation-mode-active.md`, `circuit-breaker-open.md` | P2 |
| `AvailabilityBurnFast/Slow` | `availability-slo-burn.md` | P0/P2 |
| `TIME_SYNC_LOSS_HALT` | `time-sync-loss-halt.md` | P1 |

## SLOs & error budgets (spec §19.3)

All windows are **30-day rolling**. Only L0/L1/L2 error tiers count against
availability — L3 edge rejections (bad HMAC, malformed frames, rate limits)
are correct behavior, and declared `Maintenance` windows are excluded.

| SLO | Target | Surface |
|---|---|---|
| Availability (order API + matching) | **99.99%** | gateway :8080 + engine ingress |
| REST p99 | ≤ 5ms | gateway REST |
| Tick-to-trade p99 | **≤ 50µs** | engine `LatencyHistogram` |
| WS delivery | ≤ 100ms | marketdata :8081 |
| Settlement ingest | ≥ 5,000 fills/s | settlement :8083 |

**Burn-rate alerting** (Google SRE multiwindow): `AvailabilityBurnFast`
(14.4×) pages P0; slow burn (6×/1×) tickets P2. Degradation-mode rejections
(`DEGRADED_MODE`) and load-shed (`CAPACITY_EXCEEDED`) **count against**
availability — the venue declined service.

Policy detail: `docs/ops/slo-policy.md`. Recording rules:
`deploy/prometheus/rules/sli-recording.yml` (`exchange_sli:*` series).
Monthly SLO review feeds the reliability backlog + post-mortems.

## Dashboards & telemetry

- **Grafana:** `deploy/grafana/dashboards/` — SLO board (`slo.json`), plus
  per-domain boards; provisioning verified by
  `deploy/scripts/grafana_live_drill.sh`.
- **Prometheus:** scrape config `deploy/prometheus/prometheus.yml`; the
  sentinel exporter (`cmd/sentinel_exporter`) emits
  `sentinel_up/quorum_ok/failover_in_progress` + Redis replication series.
- **Tracing:** OTel-shaped spans across gateway→IPC→engine
  (`docs/ops/observability-contract.md`); Aeron frames carry an `EXCTRACE`
  trace block end-to-end.
- **Capacity:** quarterly capacity report generator (migration 274
  `capacity_reports`); model in `docs/ops/capacity-planning.md`.

## Status page & public comms

`status-exporter` feeds the public status page (~1s freshness target, 3s
bound). Degradation-mode changes, incidents, and postmortems publish there —
client-visible P0/P1 updates are on the clock (see
[Incident Response](Ops-Manual-Incidents)).

## Routine health checks (between alerts)

```sh
# sentinel quorum + master agreement
deploy/sentinel/health-probe.sh
# daemon heartbeats / loop latency / clock drift
curl -s :9110/metrics | grep -E 'daemon_up|loop_latency|clock_offset'
# JetStream consumer lag + DLQ
natsctl dlq    # ops-dlq should be empty
```
