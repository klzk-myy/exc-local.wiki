# Matching Engine (C++ Core)

*Source: `core/` · Owners: Phase-01 (scaffold/WAL/IPC), Phase-02 (engine, modes, expiry)*

## Process model

- One C++ process per shard on dedicated bare metal — **exactly one matching thread per shard**: total-order matching, zero locks on the book.
- NUMA-pinned cores/memory, `isolcpus`, hugepages for WAL, optional SR-IOV/DPDK NIC path. **No containers in the hot path.**
- All inbound work reaches the matching thread through a **lock-free SPSC ring**; emitted fills/deltas go out on SPSC rings to IPC publishers. The matching thread never blocks on I/O.
- **Zero dynamic allocation after warmup** — pre-sized order pools, intrusive containers only. Deterministic memory ⇒ deterministic latency.

## Order book

- **Flat array of price levels** (`PriceLevel bids_[MAX_LEVELS]`, `asks_[MAX_LEVELS]`), 64-byte cache-line aligned; binary search for insertion. Dense FX tick grids make flat arrays beat trees on cache behavior.
- **Intrusive doubly-linked order list per level**, oldest first — FIFO within a price = price-time priority, O(1) enqueue/cancel.
- `book_seq_` is the monotonic per-book sequence — the replay cursor.
- **Sparse-book protection** (Task 2.3.13): market orders rejected when spread > `max_spread_pips`; MARKET/IOC/FOK fail-closed on an empty side; L2/L3 never padded with phantom levels.

## Matching loop

- Walks opposite side best-price inward, FIFO per level; remainder rests unless IOC/FOK. FOK rolls back atomically.
- Stop/stop-limit parked off-book, promoted by trigger evaluation; selectable `trigger_source` (`LAST_PRICE`/`MARK_PRICE`/`INDEX_PRICE`).
- Self-trade prevention applies the taker's `stp_mode` (`CANCEL_NEWEST`/`CANCEL_OLDEST`/`DECREMENT_AND_CANCEL`/`TRANSFER`); NONE is Professional/ECP-only.
- Reference-price execution collars snapshot at taker-phase entry; matching stops before out-of-range makers.
- Cross-shard baskets: **never** atomic across shards — gateway-coordinated 2PC.
- Market-order slippage protection: `max_slippage_bps` → synthetic limit conversion (Task 2.3.15).

## Pre-trade risk — in-process

All **14 checks** inside the matching process before the book is touched: account status, instrument status, balance, position limit, order rate, price band, max order qty, margin utilization, circuit breaker, KYC tier, tick/lot validation, min notional, exec flags (`post_only`/`reduce_only`), STP — including `SanctionsHook` (Phase-21) and PB NOP/DSL + bilateral credit screens (Phase-19). Rejections use the Phase-05 error-code registry.

## WAL & deterministic replay

- **Custom binary WAL**, `mmap(MAP_SHARED)`; frame `{magic 0x57414C00, version, shard_id}` + entries `{seq u64, ts_ns u64, event_type u8, payload_len u32, FlatBuffers payload, crc32}`.
- **O_DIRECT 4KB `posix_memalign`-aligned block flushing** — no torn writes; fsync batch: 1ms or 100 events, whichever first.
- **Deterministic `TIME_TICK` WAL events** drive GTD/DAY expiry — replayed state evolves identically; replay is a pure function of the WAL stream.
- Trim only after PostgreSQL persistence confirmed + S3 archived (ETag-verified).
- Snapshots every 100k trades or 5 min (FlatBuffers, `snapshot_seq`).

## Recovery

1. Load latest snapshot → 2. replay WAL from `snapshot_seq+1` → 3. verify `book_seq == WAL tail` — on mismatch, the **graduated recovery ladder**: WAL repair → snapshot rebase → fail-closed halt with `recovery_reports` row → 4. skip applied seqs (idempotent) → 5. leader lock acquire.

**Gate:** < 10s, zero dup/miss. *Measured: boot-to-ready 1,328ms on a 15GB/308M-entry journal with 1M-order snapshot; failover bench 116ms max, 100% parity.*

Leader election: Redis `SETNX engine:leader:{shard}` (10s TTL, 3s heartbeat); split-brain ⇒ both candidates stop matching, P1, degrade `ReadOnly`.

## ModeManager — 6 degradation modes

`Normal · ReadOnly · MarketDataOnly · SpotOnly · Throttled · Maintenance` — see [Degradation and Resilience](Degradation-and-Resilience).
