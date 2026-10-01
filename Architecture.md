# Architecture

*Full detail: [`ARCHITECTURE.md`](https://github.com/klzk-myy/exc-local/blob/master/ARCHITECTURE.md)*

## Design principles

1. **Latency budget drives the split** — microseconds matter only in the matching core. C++ owns the hot path; Go owns everything else.
2. **The order book never leaves the process** — flat-array, intrusive-linked-list book in C++ memory. Redis is *not* the book.
3. **No dynamic allocation in the hot path** — pre-allocated pools, intrusive containers, mmap'd WAL.
4. **Fail closed, not open** — on any inconsistency (WAL mismatch, oracle staleness, split-brain) the system halts rather than risking loss.
5. **One owner per mechanism** — routes→Phase 5, degradation→Phase 2, circuit breaker→Phase 13, liquidation→Phase 19, oracle→Phase 19.5, KYC→Phase 14, banking rails→Phase 11, nostro/CLS→Phase 24. No duplicated logic.
6. **Banking rails, not blockchain** — SWIFT/SEPA/FedNow/ACH/CHAPS/TARGET2, nostro/vostro, T+1/T+2.

## Topology

```
┌─────────────────────────────────────────────────────────────────┐
│  CLIENTS:  REST/WS (retail) · FIX 4.4 (institutional) · Admin UI │
└──────────────┬──────────────────────────┬────────────────────────┘
   ┌───────────▼───────────┐   ┌──────────▼───────────┐
   │  React 18 + TS UI     │   │  FIX Gateway (Go)    │
   └───────────┬───────────┘   └──────────┬───────────┘
┌──────────────▼──────────────────────────▼────────────────────────┐
│                    KUBERNETES (Go Services)                       │
│  Gateway · MarketData · Settlement · Compliance · Admin ·        │
│  Notifications · Analytics · Risk · Oracle · Backoffice ·        │
│  Funding · Algo                                                   │
└─────────┼────────────────┼─────────────────────────────────────────┘
          │  Aeron / shared-memory (hot path, sub-µs)
┌─────────▼────────────────▼─────────────────────────────────────────┐
│                    BARE METAL (C++ Core)                           │
│  MatchingEngine per shard: flat-array book, price-time priority,   │
│  binary WAL (mmap + O_DIRECT fsync), NUMA-pinned single thread,    │
│  ModeManager (6 modes), leader election via Redis SETNX            │
└────────────────────────────────────────────────────────────────────┘
┌────────────────────────────────────────────────────────────────────┐
│  DATA LAYER: PostgreSQL 16 (OLTP, SERIALIZABLE) · ClickHouse       │
│  (ticks/analytics) · Redis 7 (sessions/coordination only) ·        │
│  S3 (WAL archive)                                                  │
└────────────────────────────────────────────────────────────────────┘
```

## Component inventory (abridged)

**C++ core** — `OrderBook` (flat array + intrusive lists) · `MatchingEngine` · `SelfTradeGuard` · `IcebergManager` · `StopOrderTrigger` · `PreTradeChecker` (14 in-process checks) · `WalWriter` · `SnapshotManager` (FlatBuffers, every 100k trades or 5min) · `IpcPublisher`/`IpcSubscriber` · `ModeManager` · `LeaderElection` · `HealthChecker` · `BasketCoordinator` (cross-shard 2PC).

**Go services** — Gateway (REST/WS, JWT/HMAC/Ed25519) · MarketData (L2/L3, SBE A/B multicast) · FixGateway (FIXS mTLS, MassQuote, drop copy) · Settlement (T+1/T+2, SWIFT, GL, Tom-Next rollover) · Compliance · Admin (RBAC, dual control) · Notifications · Analytics · Risk (margin, liquidation, PB NOP/DSL) · Oracle · Backoffice (nostro/CLS) · Funding · Algo (TWAP/VWAP/grid…).

## Sharding

Sharded by currency-pair group; one C++ process per shard on dedicated bare metal:

| Shard | Pairs |
|---|---|
| 0 | EUR/USD, GBP/USD, USD/CHF |
| 1 | USD/JPY, AUD/USD, NZD/USD |
| 2 | USD/CAD, USD/MXN, USD/BRL |
| 3 | EUR/GBP, EUR/JPY, EUR/CHF |
| 4+ | Exotics, derivatives (elastic) |

No cross-shard matching; basket orders coordinate via 2PC (Reserve→Commit/Compensate) from the Go gateway.

## Deployment topology

Two regions: **primary** (bare-metal shards + K8s services + PG primary + CH + Redis primary) and **DR** (standby shards, async replicas promoted on failover). C++ cores: Ansible-provisioned bare metal, sequential rolling restarts. Go services: Helm + blue-green + HPA (CPU>70%, 2–10 replicas).
