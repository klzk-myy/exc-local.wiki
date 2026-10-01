# IPC and Data Flow

## Transports

| Path | Transport | Latency |
|---|---|---|
| Core ↔ gateway (same host) | **Aeron `aeron:ipc`** — C media driver `aeronmd`, `threadingMode=DEDICATED`, 128MB term buffers, MTU 1408, 16MB socket buffers; `BusySpinIdleStrategy` at core, `BackoffIdleStrategy` at Go | sub-µs (verified RT < 50µs) |
| Core ↔ remote nodes | Aeron `aeron:udp` multicast/unicast | multi-node distribution, institutional feeds |
| Dev fallback | Shared-memory SPSC ring (`shm_open`+`mmap`, cache-line aligned) | ~1µs |
| Go ↔ Go (cold path) | gRPC · **NATS JetStream** (committed backbone) · PG LISTEN/NOTIFY | never on hot path |

Envelope: zero-copy FlatBuffers/custom binary with explicit `seq` everywhere — consumers detect gaps and demand replay. **HTTP/gRPC never carry order flow to the core.**

## Order lifecycle

```
Client (REST / WS / FIX / UI)
  → Gateway: auth (JWT/OAuth2/FIXS mTLS) → rate limit (Redis token bucket,
    RFC 6585 headers) → validate (tick/lot, min_notional, exec flags,
    preview has no side effects)
  → idempotency: account-scoped keys — idem:{account_id}:{key} in Redis,
    composite (account_id, idempotency_key) in PG; 23505 → replay cached
  → Aeron → C++ shard PreTradeChecker (14 in-process checks):
      instrument state · trading hours 24/5 · PB NOP/DSL ·
      sanctions hook · bilateral mutual credit
  → Matcher (price-time; STP incl. TRANSFER; taker-phase reference collar)
  → WAL append (mmap + fsync batch, O_DIRECT 4KB-aligned)
  → Aeron fan-out → Settlement (SERIALIZABLE postings) · MarketData (L2/L3)
      · Analytics (ClickHouse tick) · Notifications · Compliance (APA <1min)
Rejects: typed codes from the Phase-05 registry — POST_ONLY_VIOLATION,
REDUCE_ONLY_VIOLATION, PB_NOP_LIMIT_EXCEEDED, BILATERAL_CREDIT_EXCEEDED,
DEGRADED_MODE, ORDER_REJECTED_NO_LIQUIDITY …
```

## Latency budget

| Hop | Budget |
|---|---|
| C++ tick-to-trade | p99 ≤ 50µs |
| REST API | p99 ≤ 5ms |
| WebSocket fan-out | p99 ≤ 10ms |
| Settlement (async) | seconds |

## Event backbone

**NATS JetStream** (3-node cluster `exc-jetstream`, committed backbone per spec §2.3.1): at-least-once delivery, 7-day replay. The **Aeron-to-NATS Bridge** fans core events out to the cold path (Phase-03 Task 3.3.10) — settlement, compliance, analytics, notifications consume from JetStream.

## Cross-shard coordination

- **Basket orders** — gateway 2PC: Reserve → Commit/Compensate (5s timeout, ≤10 concurrent, Task 2.3.14).
- **Portfolio margin across shards** — Risk Coordinator broadcasts synchronized margin buffers at <1ms cadence; two-phase headroom reservation over Aeron (500µs RPC budget → pessimistic floor; >10ms deadline cancels/compensates).
