# Incident Response

*Severity classification → escalation → war room → comms → post-mortem. Authority: spec §19.8 (canonical SLAs), §2.7 (error tiers), §19.5 (DORA clocks). Runbook: `docs/runbooks/incident-escalation.md`.*

## Severity classification

| Severity | Definition | SLA (canonical) | Error tier | Examples |
|---|---|---|---|---|
| **P0 Critical** | Trading halted, data corruption/loss, security breach, halt >2min | 15m ack / 1h mitigate | L0 | `L0ErrorObserved`, split-brain, `LEDGER_IMBALANCE_ABORT`, engine halt, `WAL_RECOVERY_HALT` with shard down |
| **P1 Major** | Shard down w/ failover pending, market-data degraded, gateway p99 >50ms, rail down | 30m ack / 4h mitigate | L1 | `L1ErrorsSustained`, `AeronDriverDown`, `Bridge*`, `ReconciliationMismatch`, `TIME_SYNC_LOSS_HALT` |
| **P2 Moderate** | Non-critical degradation, elevated errors, monitoring gap, `ReadOnly`/`Throttled` | 2h ack / 24h resolve | L2 (+watch L1) | `L2RejectionSpike`, `DegradationModeActive`, `CircuitBreakerOpen`, `SECRET_ROTATION_OVERDUE` |
| **P3 Minor** | Cosmetic, docs, non-customer-facing | next business day | L3 noise | `DLQEntriesAccumulating`, IP-ban escalations |

Tier↔severity is a *mapping*, not identity: L2 rejections are healthy
per-request behavior until they spike (>5%/min); L3 edge rejections are
routine unless they form an anomaly pattern.

## Escalation matrix (automated)

| Severity | First page | If unacked | Comms clock |
|---|---|---|---|
| P0 | On-call SRE + Core Eng Lead + VP Eng + CTO (simultaneous, 15m repeat) | 5m → secondary eng leadership | status page ≤30m, client email ≤1h, post-mortem ≤48h, DORA clocks |
| P1 | On-call SRE + Component Lead (1h repeat) | 15m → on-call manager | status page ≤30m if client-visible, post-mortem ≤48h |
| P2 | Ticket + `#exchange-ops` (4h repeat) | team-lead queue review | none required |
| P3 | Slack only (12h repeat) | ticket queue | none |

## War-room protocol (P0/P1)

1. Create `#inc-YYYYMMDD-id` (bot; manually if the bot is down).
2. Spin up the conference bridge; name the **incident commander** (on-call SRE;
   Core Eng Lead for engine-domain P0s).
3. Stakeholder updates every **30 minutes** for P0 — impact / scope / current
   mode (`X-Degradation-Mode`) / mitigation / next update time.
4. **Narrate before executing** in-channel. Dual-control actions need the
   second operator present in-channel.

## DORA & regulator clocks (P0 + material P1)

Tracked in the incident record (`docs/ops/ict-incident-template.md`):
material-incident reporting deadlines per DORA ICT (initial notification,
intermediate, final report) — the closure gate
(`operations/dora`, `INCIDENT_CLOSURE_BLOCKED`) prevents closing an incident
with unfilled regulatory fields. Third-party impact: cross-reference
`docs/ops/dora-third-party-register.md`.

## Post-mortems

- Template: `docs/ops/postmortem-template.md`; public archive via
  `cmd/postmortem-archive` (sanitized by `ops.Sanitize`).
- Due ≤48h for P0/P1. Blameless, timeline-driven, with action items tracked to
  tickets.
- **4 tabletop drills** (halt, security, reconciliation mismatch, DR failover)
  are exercised per the drill program and must complete within SLA — results
  in `docs/security/tabletop-report.md`.

## The five things you actually do most

| Situation | First move |
|---|---|
| Engine watchdog trip (STALL/halt) | `journalctl -u matching-engine@<shard> -n 500`; do **not** restart — `docs/runbooks/engine-halt-failover.md`, `l0-error-observed.md` |
| Degradation mode active | identify which flag is set (`redis-cli GET system:degradation:mode`), follow `degradation-mode-active.md`; clear deliberately, log who/why |
| WAL lag / recovery halt | `wal-lag-growing.md` → if halted, the graduated ladder owns recovery (CRC repair → snapshot rebase → fail-closed halt) — never hand-edit WAL |
| Reconciliation mismatch | `reconciliation-mismatch.md` — trading may already be halted in-scope by the recon engine; verify before touching anything |
| Bridge/NATS lag | `bridge-buffer-depth-high.md` / `nats-consumer-pending-high.md` — check consumer lag, DLQ depth, bridge heartbeat |

## On-call hygiene

- Ack fast, investigate in the open, hand off with a written summary.
- If you add a Prometheus rule, you add its runbook in the same PR (CI gate).
- If a runbook step was wrong, fixing the runbook is part of the incident.
