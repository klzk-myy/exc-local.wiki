# Operations Manual (DevOps / SRE)

*Audience: SRE on-call, DevOps engineers, incident commanders · Authority: spec §19 (deployment & operations), §2.7 (error tiers), §19.8 (severities) · Assets: `deploy/`, `docs/ops/`, `docs/runbooks/`, `scripts/deploy/`*

This section is the operator's manual for **running** the exchange — as
opposed to the [User Manual](User-Manual) (for traders) and
[Architecture](Architecture) (for understanding). Every procedure here names
the exact script, runbook, or config that implements it. Nothing in these
pages improvises tooling.

## Pages

| Page | Covers |
|---|---|
| [Operating Model](Ops-Manual-Operating-Model) | Daemon inventory, 6-stage bootstrap, watchdog tiers, degradation modes |
| [Deployments](Ops-Manual-Deployments) | Blue-green + canary, rollback, C++ shard swap, migrations |
| [Monitoring & Alerts](Ops-Manual-Monitoring) | Prometheus/Alertmanager/PagerDuty, SLOs & error budgets, dashboards |
| [Incident Response](Ops-Manual-Incidents) | P0–P3 severities, escalation matrix, war room, post-mortems |
| [Disaster Recovery](Ops-Manual-DR) | Multi-region DR, RPO/RTO targets, failover, drill program |
| [Scheduled Operations](Ops-Manual-Scheduled-Ops) | Cron jobs, backups, secret rotation, retention, capacity |

## The golden rules

1. **Fail-closed, always.** The platform prefers halt over incorrectness. Do
   not override a halt, bypass a gate, or disable a check to "keep trading
   up" — a halted venue with a correct ledger is recoverable; an incorrect
   ledger is a reportable event.
2. **The 6-stage bootstrap is sacred.** Nothing starts before its
   dependencies are healthy (Tier 0 storage → Tier 1 IPC → Tier 2 state →
   Tier 3 engines → Tier 4 gateways → Tier 5 aux). If a stage can't hold
   `startsecs`, later stages *must* stall.
3. **Two alert paths, both checked.** Prometheus→Alertmanager→PagerDuty **and**
   the in-process fail-safe (`ops.alerts.*` NATS subjects). A silent alert is
   itself an incident.
4. **Every alert has a runbook.** `docs/runbooks/` is indexed by alert name;
   a rule without a runbook fails CI (`check_alert_rules.py`). If you write a
   rule, you write its runbook.
5. **Dual-control for dangerous actions.** Anything that moves money, changes
   instruments, or resets risk state requires a second operator. Narrate in
   the incident channel before executing.
6. **Never mix a color flip and a shard swap.** Go services roll blue-green;
   the C++ core rolls per-shard drain/swap. Same window = rejected.

## Where things live

| What | Path |
|---|---|
| Deploy scripts | `deploy/scripts/` (bluegreen, canary-check, rollback, drills) |
| C++ host provisioning | `deploy/baremetal/`, `docs/ops/baremetal-provisioning.md` |
| K8s manifests | `deploy/k8s/` (namespace → configmap → secrets → rbac → services → cronjobs) |
| systemd units | `deploy/systemd/` |
| Prometheus rules + Alertmanager | `deploy/prometheus/`, `deploy/monitoring/` |
| Grafana dashboards | `deploy/grafana/` |
| Alert runbooks (40+) | `docs/runbooks/` |
| Ops procedures | `docs/ops/` |
| DR configs | `deploy/dr/` |
| Scheduled jobs | `deploy/crons/`, `deploy/k8s/cronjobs/` |
| Secrets policy | `deploy/security/`, `docs/ops/secrets-inventory.md` |
