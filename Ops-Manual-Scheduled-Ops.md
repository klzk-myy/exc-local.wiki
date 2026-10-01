# Scheduled Operations

*Cron jobs, backups, secret rotation, data retention, and capacity cadence — the things that run on a clock and must not silently stop.*

## Job calendar (deploy/crons/, deploy/k8s/cronjobs/)

| Job | Schedule (UTC) | What it does | Failure signal |
|---|---|---|---|
| `solvency-tree.sh` | `0 22 * * *` | Daily Merkle proof-of-reserves build + hash-chain link | P1 if missing/aborted (negative balance aborts, never hidden) |
| `pg-partition-archive.sh` | `0 2 * * *` | PG partition archival to cold tier (5-year retention) | `ARCHIVE_JOB_FAILED` log marker + P2 |
| `pg-base-backup.sh` | daily | PG base backup for PITR | backup-age alert |
| `verify-worm-integrity.sh` | daily | WORM archive integrity proof | P1 |
| `sbom-scan.sh` | nightly | CycloneDX SBOM regeneration + rescan | supply-chain gate |
| `api-key-expiry.sh` | hourly | 90-day non-allowlisted API-key sweep (T-7d warning → revoke) | sweep-lag alert |
| `redis-failover-drill.sh` | staging canary + quarterly prod | graceful Sentinel promotion + timing JSON | drill report diff |
| Tom-Next rollover (CronJob) | `0 21 * * *` | 17:00 ET spot roll (T/N swap points, triple-swap Wed) | rollover-gap alert |
| Proof-of-reserves (CronJob) | `0 22 * * *` | same as solvency-tree, K8s leg | — |
| Partition archival (CronJob) | `0 2 * * *` | same as pg-partition-archive, K8s leg | — |

**If a cron stops:** the alert is the absence of its success marker, not its
error output. Check the job's last-run timestamp before anything else.

## Secret rotation (Vault/KMS)

Operator entry point: `deploy/scripts/rotate-secrets.sh` (dry-run by default,
`--apply` to execute; never prints secret values).

```sh
rotate-secrets.sh status          # inventory + Vault reachability
rotate-secrets.sh due             # secrets past/approaching SLA
rotate-secrets.sh rotate jwt --apply     # one class: jwt|db|redis|tls|aeron|banking|datakey
```

- Inventory + SLAs: `docs/ops/secrets-inventory.md` (DB `secrets_inventory`,
  migration 089). Classes have individual rotation periods (e.g. JWT **90d**
  with 24h dual-key overlap via `JWTKeyring` atomic swap).
- **`SECRET_ROTATION_OVERDUE`** (P2): a secret passed SLA — rotate that class
  immediately; the hourly evaluator re-checks.
- **Emergency rotation** (compromise): `deploy/scripts/secret_rotation_drill.sh`
  is the rehearsed path — overdue evaluation → admin 503 view → emergency
  mark with incident ref → audit rows.
- Bare-metal delivery: vault-agent (AppRole, one-shot `secret_id` bootstrap,
  tmpfs sink) — see `deploy/ansible/roles/vault-agent/`.

## Data lifecycle

- **Hot → warm → cold tiering:** PG (hot) → ClickHouse (warm) → S3 Parquet
  (cold, Trino/Presto federated query). Policy: `docs/ops/data-tiering-policy.md`.
- **Retention:** unified matrix in `deploy/policies` / spec §19.12 — per data
  type × period × tier × regulatory basis, with GDPR Art. 17(3)(b) legal-hold
  carve-outs. The retention enforcer runs scheduled; violations raise
  `RETENTION_POLICY_VIOLATION`.
- **Cold archives:** Parquet+ZSTD with manifests under `_manifests/`; restore
  verified by the CH/PG restore drills.

## Capacity & performance cadence

| Cadence | Activity |
|---|---|
| Continuous | `loop_latency_microseconds`, ring depth, consumer lag, burn rates |
| Weekly | ops review of P2/P3 queue, SLO trajectory |
| Monthly | SLO review → reliability backlog; PITR restore drill (`pitr-monthly-drill.md`) |
| Quarterly | **DR drill program** ([Disaster Recovery](Ops-Manual-DR)) · capacity report (`capacity_reports`) · Redis failover drill (prod) |
| Annually | BCP exercise (test of record — `docs/policies/business-continuity-plan.md`), external pen test, client-money audit |

Thresholds that trigger provisioning action live in
`docs/ops/capacity-planning.md` (sizing model + hardware triggers).

## Environment hygiene

- **Fresh-ephemeral proof:** `docker compose down -v && up --wait` → 206/206
  migrations → full spec corpus — must stay green (CI runs it).
- **Dev stack:** `docker-compose.dev.yml` is the dev Stage-0; keep it
  topological with `deploy/scripts/compose_stage_validate.sh` after edits.
- **Config drift:** any change to `deploy/` scripts/manifests should be
  accompanied by its drill or validation run — the repo treats untested ops
  code as broken.
