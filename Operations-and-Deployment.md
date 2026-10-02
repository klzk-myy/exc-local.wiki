# Operations and Deployment

*Owner: Phase-09 (deploy, DR, IaC, on-call, runbooks, DORA) · Phase-13.5 (secrets)*

## Topology

- **Region A (primary):** bare-metal C++ shards 0–3 (NUMA-pinned) + K8s Go services + PG primary + CH + Redis primary
- **Region B (DR):** standby shards + standby services + async replicas promoted on failover; S3 WAL CRR; Anycast DNS edge failover — site DR RTO ≤5min / RPO ≤15s
- **Quarterly DR drill program**

## Local single-host boot — dockerized full stack (2026-10-02)

Bare metal stays canonical for production p99 evidence, but the entire
Stages 1–5 application tier plus the trader UI now runs containerized for
dev/ops parity (spec §27 *prod docker redesign* + *full-project
dockerization*; owned by Phase-09 Tasks 9.3.1/9.3.2, no count changes).

| Piece | Location |
|---|---|
| Engine image (`matching_engine` target) | `deploy/docker/Dockerfile.engine` → `exc-matching-engine:local` |
| Go image (all `./cmd/...` daemons) | `deploy/docker/Dockerfile.go` → `exc-go-service:local` |
| Aeron driver image (vendored `aeronmd`) | `deploy/docker/Dockerfile.aeron` → `exc-aeronmd:local` |
| Trader UI image (Vite build + nginx `:3000`) | `deploy/docker/Dockerfile.frontend` → `exc-frontend:local` |
| App tier (16 services, §19.13.2 stage order) | `docker-compose.app.yml` (same `exc-dev` project as infra compose) |
| Driver | `deploy/scripts/dev_stack.sh` (`EXC_APP_MODE=docker`) |

Cold boot from the repo root:

```bash
docker build -f deploy/docker/Dockerfile.engine -t exc-matching-engine:local .
docker build -f deploy/docker/Dockerfile.go -t exc-go-service:local .
docker build -f deploy/docker/Dockerfile.aeron -t exc-aeronmd:local .
docker build -f deploy/docker/Dockerfile.frontend -t exc-frontend:local .
cp deploy/dev.env.example deploy/dev.env   # first time only
EXC_APP_MODE=docker deploy/scripts/dev_stack.sh start all
scripts/ci/apply_migrations.sh            # start all does NOT migrate
EXC_APP_MODE=docker deploy/scripts/dev_stack.sh status
```

Key properties (all verified live 2026-10-02):

- **Host networking + host IPC** for the app tier — `127.0.0.1` inside a
  container is the host, so every host-mapped address behaves exactly like
  bare-metal host mode (this fixed the first-boot failure where binaries
  dialed container-local localhost). Single-Linux-host scope only.
- **Canonical Aeron dir** `/dev/shm/aeron-exchange` pinned on driver
  (`-Daeron.dir`) and all clients — a dir mismatch strands every Aeron
  client with `aeron: init: (-1000)`.
- **Compose supervises each daemon** (`restart` + `/health*` checks), so
  **supervisord is required for nothing** in docker mode. Only PTP
  (`ptp4l`/`phc2sys`) stays on the host (hardware clock; software-clock
  fallback per §19.13.4).
- **Never start app services with bare `docker compose`** — it bypasses
  `dev.env`, so the gateway boots without its JWT key and every login
  fails `AUTH_INTERNAL` (*no active signing key configured*).
  `dev_stack.sh` warns when the key is absent.
- `dev_stack.sh` itself is a **host** orchestrator: inside a container only
  full-docker mode is allowed (needs bash, docker CLI + socket, repo
  mount); host-mode supervision there is refused, not misreported.
- UI on `:3000` (docker-only), gateway `:8080`, marketdata `:8081`.
  Containers add latency jitter — docker numbers are **not** p99 evidence.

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
