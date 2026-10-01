# Operations and Deployment

*Owner: Phase-09 (deploy, DR, IaC, on-call, runbooks, DORA) · Phase-13.5 (secrets)*

## Topology

- **Region A (primary):** bare-metal C++ shards 0–3 (NUMA-pinned) + K8s Go services + PG primary + CH + Redis primary
- **Region B (DR):** standby shards + standby services + async replicas promoted on failover; S3 WAL CRR; Anycast DNS edge failover — site DR RTO ≤5min / RPO ≤15s
- **Quarterly DR drill program**

## Deployments

- **Go services:** Helm blue-green → `/ready` gate → traffic switch → monitored soak → rollback on SLO breach; canary 1%→10%→100%
- **C++ engine binary upgrade (8 steps):** pre-flight (SHA256/hugepages/affinity/config hash) → `Maintenance` + drain ≤5s → WAL flush + `wal_tail_seq==book_seq` + sync snapshot → release leader lock + close Aeron → versioned symlink swap on pinned cores → snapshot load + WAL tail + book CRC → reacquire leadership → synthetic probes → resume. Shards sequential ≥60s apart; rollback = revert symlink.

## Daemon supervision (spec §19.13)

24-process inventory, 5 tiers: systemd `WatchdogSec=1s` · Tier-1 BMC `/dev/watchdog` · Tier-2 matching-loop `WatchdogThread` (<2ms L0 fail-closed trip) · Tier-3 `exchange-watchdogd` platform supervisor.

## Observability

Prometheus metrics · Grafana dashboards (shard health, queue depth, latency, degradation mode — live drill verified) · PagerDuty P1/P2/P3 (egress drill verified) · OTel tracing · structured JSON logs · `/health` + `/ready` + `X-Degradation-Mode`.

**47+ alert rules, each linked to a named runbook.**

## Incidents (P0–P3)

P0 (L0): 15-min ack / 1-h mitigation, CTO + DORA regulator reports. P1: 30min/4h. P2: 2h/24h. P3: next business day. P0/P1 → status page ≤30min, client email ≤1h, **post-mortem ≤48h**. Material incidents can't close until DORA evidence complete.

## Clock discipline

PTP IEEE 1588v2 hardware sync ≤100µs of UTC (MiFID II RTS 25): `ptp4l`/`phc2sys`, `clock_offset_nanoseconds` metric, drift >100µs → P1.

## Capacity & resilience ops

- Capacity planning models at 50k TPS; 5× burst test as gate input
- Load shedding: queue >500 → lowest tiers first → `503 CAPACITY_EXCEEDED`; recovers <250
- Graceful shutdown across Go services; unified data-retention enforcer
- Edge: HAProxy L7, WAF/DDoS, SLOs + error budgets
