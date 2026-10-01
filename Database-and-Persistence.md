# Database and Persistence

## Stores and roles

| Store | Role | Constraints |
|---|---|---|
| **PostgreSQL 16** | Accounts, orders, trades, balances, audit, settlement | `SERIALIZABLE` for every balance mutation; PgBouncer (100 conns); PITR RPO≤15s/RTO≤5min; `pg_partman` daily `trades` partitions; 5-yr partition archival to S3 Parquet |
| **ClickHouse** | Ticks, OHLCV, analytics, P&L | MergeTree, daily partitions, LZ4; 90d raw / 5yr aggregate TTL; ≥50k inserts/s; own backup/DR |
| **Redis 7 + Sentinel** | Sessions, rate limits, locks, leader election, feature flags | **Never the order book, never the WAL**; RPO≤5s/RTO≤30s |
| **S3** | WAL archive (90d→Glacier, CRR), KYC docs (SSE-KMS), exports | ETag verify before WAL trim |
| **NATS JetStream** | Event backbone | 3-node, at-least-once, 7-day replay |

## Migrations

**206 committed `.up.sql`/`.down.sql` pairs**, sparse task-numbered prefixes (001–276), collision-free. Conventions:

- Baseline migrations create only baseline columns — spec-§5-annotated columns arrive via the owning phase's ALTER migration
- ENUMs created with full spec-canonical value sets; extensions via `ALTER TYPE … ADD VALUE IF NOT EXISTS`
- Round-trip verified on fresh PG16: full up-chain → full down-chain → re-up
- Serializable concurrency proven: SQLSTATE 40001 retry, no lost update

## Data tiering (hot → warm → cold)

PG hot → ClickHouse warm → S3/Parquet cold; Presto/Trino federated cold query. Retention policy (spec §19.12, enforced nightly by Phase-09 Task 9.3.22):

| Data | Retention |
|---|---|
| Order/trade/surveillance records | 5y (MiFID II RTS 6) |
| Comms recordings | 5y (Art. 16(7)) |
| CH raw ticks | 90d → aggregates 5y |
| Finance/house reports | 7y |
| KYC docs | account lifetime + 5y |
| Audit logs | 7y |

Legal-hold carve-outs (Art. 17(3)(b)); drift raises `RETENTION_POLICY_VIOLATION` (P2).
