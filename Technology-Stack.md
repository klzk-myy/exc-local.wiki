# Technology Stack

| Layer | Technology | Why | Alternatives considered |
|---|---|---|---|
| Matching core | **C++17/20, bare metal** | Sub-µs match latency, deterministic memory, no GC | Java (LMAX), Rust |
| Services | **Go 1.23+, Kubernetes** | Fast dev for I/O-bound work, single binaries | Java, Python |
| Hot-path IPC | **Aeron** (C media driver) | Kernel-bypass, sub-µs — used by CME | Chronicle Queue, raw shm |
| Fallback IPC | Shared-memory SPSC ring | Dev/single-host, ~1µs | — |
| Wire format | FlatBuffers / custom binary | Zero-copy, no serialization overhead | Protobuf, JSON |
| OLTP | **PostgreSQL 16** | MVCC, SERIALIZABLE, logical replication | MySQL InnoDB |
| Analytics | **ClickHouse** | Columnar, ~100× PG on time-series | kdb+ (cost), TimescaleDB |
| Cache/coordination | **Redis 7 + Sentinel** | Sessions, rate limits, locks, leader election | etcd |
| Event backbone | **NATS JetStream** (3-node) | Committed decision — supersedes "NATS or Kafka" | Kafka |
| WAL | Custom binary, mmap + O_DIRECT | 10× faster than Redis Streams; no broker in critical path | Redis Streams, Kafka |
| Frontend | **React 18 + TypeScript** | TradingView Lightweight Charts | Vue, Angular |
| FIX | QuickFIX-Go, FIX 4.4/5.0 SP2, FIXS | Standard institutional protocol | — |
| Deployment | K8s + Helm (services), bare metal + Ansible (core) | No container jitter on the matching thread | K8s w/ CPU pinning (insufficient) |
| Observability | Prometheus + Grafana + PagerDuty + OTel | 47+ alert runbooks | — |
| Secrets | Vault/KMS | Never inline | — |

## Hard constraints

- **One matching thread per shard** — total-order matching, zero locks on the book
- **Zero heap allocation after warmup** — object pools + intrusive containers
- **Never HTTP/gRPC on the order path** — Aeron/shm only
- **Never floating point for money or prices** — fixed-point integers in tick/lot units (`DECIMAL(28,8)` in DB)
- **SERIALIZABLE for every balance mutation** — no exceptions
- **Redis never holds the book or the WAL** — sessions/coordination only
- **UTC nanoseconds at the core**; business-day math via ISDA Modified Following across base/quote/settlement calendars

## Toolchain (verified versions)

g++ 11.4 · CMake 3.31.8 · Go 1.23.12 · Node 24.21.0/npm 11.19.0 · Docker 29.8.1 · flatc 1.12.0 · PostgreSQL 16.15 · Redis 7.2 · NATS 2.11 · ClickHouse 25.8 · Trino 483
