# Operating Model

*The daemon inventory, the deterministic bootstrap order, the three watchdog tiers, and the degradation modes you will operate.*

## Daemon inventory (spec §19.13.1 — 24 processes, 5 tiers)

| Tier | Processes | Supervision |
|---|---|---|
| **Tier 0 — Storage** | PostgreSQL 16 (primary + semi-sync replica), Redis 7 (primary + 2 replicas + 3 sentinels), ClickHouse, NATS JetStream ×3 | cluster-native HA (Patroni/Sentinel/keeper/raft) |
| **Tier 1 — IPC & supervision** | `aeronmd` (C media driver, shm rings in `/dev/shm`), `ptp4l`/`phc2sys` (clock), `exchange-watchdogd` | systemd `WatchdogSec` + hardware watchdog |
| **Tier 2 — Core engines** | `matching-engine@0..N` (one per shard, bare metal) | in-process WatchdogThread + sd_notify + Tier-3 probes |
| **Tier 3 — Bridges & feeds** | `aeron-nats-bridge`, `oracle-service`, market data daemons | K8s Deployments + HPA |
| **Tier 4 — Business logic** | `risk-coordinator`, `settlement-service`, `liquidation-scanner`, `compliance-worker`, `regulatory-reporter`, `banking-rails-worker`, `analytics-spooler` | K8s Deployments |
| **Tier 5 — Client edge** | `order-gateway` (blue+green), `fix-gateway`, `status-exporter`, `admin` | K8s Deployments behind HAProxy |

Full per-daemon table: `docs/ops/daemon-inventory.md`. systemd unit templates:
`deploy/systemd/`. K8s manifests: `deploy/k8s/services/` + `deploy/k8s/cronjobs/`.

## Deterministic bootstrap (spec §19.13.2)

Startup is a strict topological sequence. A stage that cannot reach healthy
**blocks every later stage** — this is the fail-closed ordering guarantee.

| Stage | Contents | Healthy when |
|---|---|---|
| **0 — Storage & clock** | PG quorum, Sentinel quorum (mymaster + 2 peers), CH up, NATS cluster formed; PTP drift <100µs | compose/healthchecks + `compose_stage_validate.sh` (dev) |
| **1 — IPC & supervisors** | `/dev/watchdog` armed, `aeronmd` rings initialized, `exchange-watchdogd` probing | ring headers present, watchdogd metrics live |
| **2 — Core shards** | `matching-engine@N` loads snapshot + replays WAL tail, acquires `engine:leader:{shard}` Redis token | engine enters `Normal` mode |
| **3 — Bridges, oracles, feeds** | bridge consumes shm→NATS; oracle validates ≥2 external feeds fresh <5s | publish lag ~0, `oracle:health` OK |
| **4 — Risk/settlement/compliance** | consumers subscribe JetStream streams (`trades`, `settlements`, `compliance`, `funding`, `margin-events`, …) | consumer lag ~0 |
| **5 — Client edge** | gateways open 8080/8443/9800, advertise readiness | `/health/ready` 200 per R9 schema |

**Dev profile:** `docker-compose.dev.yml` (Stage 0) + `deploy/supervisord.conf`
(Stages 1–5, priorities 10→60). See the
[README §Deployment](https://github.com/klzk-myy/exc-local#deployment).

## Watchdog tiers (spec §19.13.3)

| Tier | Mechanism | Trip |
|---|---|---|
| **T1 — Hardware/OS** | BMC `/dev/watchdog` + systemd `RuntimeWatchdogSec=10s`, per-unit `WatchdogSec=1s` | process hang → systemd kill + restart storm control |
| **T2 — In-process** | matching-loop WatchdogThread: 100µs sampling | >500µs cycle → `MATCHING_LOOP_STALLED` warn; >2ms → **L0 halt** (SIGABRT, dirty WAL flush, leader-lease release) |
| **T3 — Node supervisor** | `exchange-watchdogd` (`WatchdogSec=500ms`): shm ring-header validation, synthetic-order probe, leader progression | synthetic probe failure → leader demotion + P1 |

Key metrics: `daemon_up{name}`, `watchdog_heartbeat_timestamp_seconds{daemon}`,
`loop_latency_microseconds{shard}` (>500µs warn / >2ms halt),
`clock_offset_nanoseconds` (>100µs = P1, MiFID II RTS 25).

## Degradation modes (you will set and clear these)

`Normal | ReadOnly | MarketDataOnly | SpotOnly | Throttled | Maintenance` —
owner: Phase-02 ModeManager; flag lives in Redis `system:degradation:mode`.

| Mode | Effect | Typical use |
|---|---|---|
| `ReadOnly` | writes 503 `DEGRADED_MODE`, reads pass | core slow / infra lag |
| `MarketDataOnly` | market data flows, trading paused | risk-path fault |
| `SpotOnly` | derivatives paused, spot trades | oracle/margin fault |
| `Throttled` | tightened rate limits | capacity pressure |
| `Maintenance` | everything 503, pods pulled from LB | **shard drain**, planned work |

Runbook: `docs/runbooks/degradation-mode-active.md`. Modes are sticky —
clear them deliberately and record who/why in the ops log.

## Health contract (R9 schema — every service)

- `GET /health/live` — process alive; **never** gates traffic.
- `GET /health/ready` — dependency-checked (PG + Redis + engine IPC rings
  required ⇒ 503; NATS optional ⇒ degraded 200; `Maintenance` ⇒ 503 pulls the
  pod from rotation).

## Environment & fleet model

Environments: **dev** (single host), **staging** (mini-mirror), **production**
(fleet). Promotion is direction-enforced dev→staging→prod with gates (spec
§19.16); the ops board and fleet management UI are under the admin console
(Phase-15 Task 15.3.12, Phase-10 Task 10.3.20).
