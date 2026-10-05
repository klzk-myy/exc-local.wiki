# FAQ — Deploying the Exchange in Every Environment

*Deployment-focused frequently asked questions. Detailed procedures live in the
[Ops Manual](Ops-Manual) pages and in `docs/ops/`; this page answers the
"how do I stand it up here?" questions in one place.*

---

## Local development

### Q: What's the fastest way to get the whole stack running locally?

Full-Docker mode — one command after a one-time image build:

```bash
# One-time: build the 4 application images (~2 min)
docker build -f deploy/docker/Dockerfile.aeron    -t exc-aeronmd:local .
docker build -f deploy/docker/Dockerfile.engine  -t exc-matching-engine:local .
docker build -f deploy/docker/Dockerfile.go      -t exc-go-service:local .
docker build -f deploy/docker/Dockerfile.frontend -t exc-frontend:local .

# Env (first time only — gitignored, never commit real secrets)
cp deploy/dev.env.example deploy/dev.env

# Boot everything
EXC_APP_MODE=docker deploy/scripts/dev_stack.sh start all
scripts/ci/apply_migrations.sh        # DB migrations — `start all` does NOT do this
```

That yields **38 containers**: 13 Stage-0 infrastructure (PostgreSQL 16,
Redis 1p+2r+3sentinels+cache, NATS JetStream ×3, ClickHouse, Trino) + 25
application daemons. UI lands on `:3000`, gateway `:8080`, marketdata `:8081`.

### Q: Docker mode vs host-binary mode — which do I use?

| | Mode A — host binaries | Mode B — full Docker |
|---|---|---|
| Command | `dev_stack.sh start all` | `EXC_APP_MODE=docker dev_stack.sh start all` |
| p99 numbers | valid only with isolcpus/NUMA host tuning | **never** p99 evidence (container jitter) |
| Use for | latency work, engine debugging | general dev, audits, e2e |

Bare metal stays canonical per spec §19.1/§27. Inside a container only
full-docker mode works — host-mode supervision is refused there.

### Q: What's the correct boot order — and do I need to manage it?

No — `dev_stack.sh start all` enforces the spec §19.13.2 tier order for you:
Tier 0 storage → Tier 1 IPC (aeronmd) → Tier 2 watchdog → Tier 3 engines →
Tier 4 services → Tier 5 gateways. A later stage never starts before the prior
stage is healthy (fail-closed). Validate the Stage-0 sub-DAG alone with
`deploy/scripts/compose_stage_validate.sh`.

### Q: Service won't start — where do I look first?

1. `deploy/scripts/dev_stack.sh status` — per-daemon state + health probes.
2. Check it's not the known gotchas: migrations not applied
   (`scripts/ci/apply_migrations.sh` must complete < 60s), `deploy/dev.env`
   missing, or PID/log dir mismatch — on multi-user hosts `status`/`start`
   must share the same `EXC_DEV_RUN_DIR` (default `/tmp/exc-dev-stack`).
3. `deploy/supervisord.conf` is **legacy** — several entries name binaries
   that no longer exist. Use `dev_stack.sh`.

### Q: How do I restart quickly?

`stop app` / `start app` restarts the application layer while keeping Stage-0
infra warm. `restart` is a full stop+start; on restart the engine replays its
WAL tail automatically (`recovery: level=1 … covered_gap_seqs=0` in the log =
clean). `stop all` tears everything down but **keeps volumes** — data survives.

---

## Staging

### Q: How do I deploy to staging?

Same K8s path as production (below), against the staging cluster/namespace.
Staging exists to satisfy the **75k/s × 4h staging gate**: run the soak,
publish `staging-report.json` (the artifact contract `ckP085StagingGate`
asserts against). A cluster with schedulable capacity is the only
prerequisite — there is no separate staging tooling.

### Q: Can I use docker-compose numbers as performance evidence?

No. Compose/container numbers are functional evidence only. p99 ≤ 50µs claims
require the bare-metal profile (isolcpus, NUMA pinning, PTP) — spec §19.1.
The measured engine ceiling is ≥90.7k/s on bare metal.

---

## Production

### Q: What's the production topology?

Hybrid by design — **containers never touch the hot path**:

- **Tier-0 storage clusters** (outside K8s): PostgreSQL 16 semi-sync pair,
  Redis Sentinel 3-node, ClickHouse, NATS JetStream 3-node.
- **Bare-metal matching hosts** — one host per shard (spec §19.9: ≥4 isolated
  physical cores, 16 GB ECC DDR5, dual 25GbE, NVMe >500k random-write IOPS).
- **Kubernetes** — all Go services (Stages 3–5 daemons) + cronjobs.
- **HAProxy L7** in front of the gateways for zero-drop blue-green flips.

### Q: Production deploy steps, in order?

1. **Bare-metal shards**: `deploy/baremetal/provision-matching-host.sh
   --apply --shard N --nic <iface>` (idempotent: hugepages, NUMA, sysctl,
   IRQ/RSS pinning; prints required isolcpus GRUB fragment — never edits the
   bootloader). Install the hardware-watchdog drop-in. Full procedure:
   `docs/ops/baremetal-provisioning.md`.
2. **Tier-0 clusters** + migrations.
3. **K8s foundation**:
   `kubectl apply -f deploy/k8s/00-namespace.yaml -f 01-configmap.yaml
   -f 02-externalsecret.yaml -f 03-rbac.yaml`, then `deploy/k8s/services/`
   and `deploy/k8s/cronjobs/`.
4. **Per-shard core bring-up**: `ptp4l`/`phc2sys` (clock lock <100µs —
   MiFID II RTS 25) → `aeronmd` → `exchange-watchdogd` →
   `systemctl start matching-engine@N` (snapshot load + WAL tail replay →
   Redis leader token → `Normal`).
5. **Blue-green the Go services**: `deploy/scripts/bluegreen.sh deploy
   --image-tag v1.2.3`.

### Q: Where do secrets come from?

**Vault/KMS via ExternalSecrets** (`exchange-db`, `exchange-secrets`,
`exchange-s3`). No ESO? Create same-named Secrets out-of-band **before**
applying `services/` — pods fail closed without them. `EXC_SECRETS_SOURCE`
must resolve to Vault/KMS; **zero inline secrets** is a hard rule.

### Q: How do I update the C++ matching engine safely?

**Never blue-green it.** Use the per-shard 8-step drain/snapshot/swap/replay
procedure (`docs/ops/shard-binary-swap.md`), ≥60s between shards, and never
combine a color flip and a shard swap in one window.

### Q: How does blue-green cutover work — can it drop orders?

`bluegreen.sh deploy` enforces every gate (none skippable): deploy idle color
→ `rollout status` → per-pod `/health/ready` (R9 schema — a pod failing
PG/Redis/engine-IPC probes returns 503 and is pulled from rotation) → 300s
canary window (Prometheus 5xx ≤1% + **mandatory synthetic order probe**) →
zero-drop HAProxy map flip → old color held warm 30 min → scale to 0.
**No synthetic-order pass ⇒ no map flip, ever.** Rollback:
`deploy/scripts/rollback.sh --color green`. Verify with `bluegreen.sh status`
and `canary-check.sh --color green --watch --window 900`.

### Q: Why can't I just `docker run` the matching engine in production?

Spec §19.1 makes bare metal canonical for the hot path: containers add
scheduler/network jitter that invalidates the p99 ≤ 50µs contract and the
MiFID II RTS 25 clock-discipline assumptions. Docker is an opt-in dev/profile
convenience per spec §27, not the production reference.

---

## Disaster recovery / multi-region

### Q: How do I stand up the DR region?

`deploy/dr/` ships the primitives: `postgres-standby.conf.sample` (streaming
standby), `redis-secondary.conf.sample`, `s3-crr-wal-archive.json`
(cross-region WAL archive replication), `failover-runbook.sh`. Targets per
spec: Redis RPO ≤5s / RTO ≤30s; PostgreSQL RPO ≤15s / RTO ≤5min. Replays use
`exchange:replay-from-archive` against the S3 WAL archive.

### Q: Are DR drills automated?

Yes — `scripts/ops/dr_drill_runner.sh` plus per-component drills in
`deploy/scripts/` (`pg_failover_drill.sh`, `redis_failover_drill.sh`,
`ch_restore_drill.sh`, `ch_replication_drill.sh`, `secret_rotation_drill.sh`,
`pagerduty_egress_drill.sh`, `grafana_live_drill.sh`, `kind_hpa_drill.sh`).
Quarterly drill program: Phase-09 Task 9.3.21; evidence format is committed.
The D1 live-region failover leg is the remaining environment-gated item.

---

## General

### Q: Which ports does the stack expose?

Gateway REST+WS `:8080` · marketdata WS `:8081` · oracle health `:8090` ·
risk health `:8091` · frontend UI `:3000` (docker mode). Stage-0: PostgreSQL
`:5433` (dev), Redis `:16379`, NATS `:4222–4224`, ClickHouse `:8123`, Trino
`:8080`-adjacent per compose file.

### Q: `apply_migrations.sh` timed out or failed — what now?

It must complete in under 60s on a healthy cluster. If it fails, check PG is
actually the primary (Sentinel topology), then rerun — migrations are
idempotent up/down pairs (216 pairs, sparse-numbered). Never hand-edit
applied migrations; append a new pair.

### Q: Is there anything I should NOT copy from the repo into prod?

`deploy/dev.env.example` values (dev credentials), the dev compose port
offsets, and `deploy/supervisord.conf` (legacy — stale binary names). Prod
secrets come from Vault/KMS only.
