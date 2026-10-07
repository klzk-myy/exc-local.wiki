# FOREX Exchange System Suite — Wiki

A **Tier-1 institutional Foreign Exchange (FX) exchange**: spot, forwards, swaps, NDFs, and options across fiat currency pairs. Central Limit Order Book with **firm liquidity only** — no RFQ/RFS/last-look (FX Global Code Principle 17).

**Repository:** [klzk-myy/exc-local](https://github.com/klzk-myy/exc-local)

## Status at a glance (2026-10-07)

| Dimension | State |
|---|---|
| Phases | 31 planned (24 core + 7 buffer) — **all implemented** |
| Code | C++17/20 core · Go 1.23 services · React 18 frontend |
| Spec checkpoints | 569 checkpoints across 506 tasks — **all bound** (0 pending stubs) |
| §24 acceptance criteria | 419 criteria, 100% mapped in traceability matrix |
| Migrations | 216 PostgreSQL migration pairs |
| CI | Fully green hosted pipeline (12/12 CI + 5/5 security jobs) |
| Open items | 4 env-bound gates: 72h soak @50k/s (needs benchmark host), 75k/s×4h staging (needs staging cluster) |

## Navigation

**New here? → [FAQ: Deploying in Every Environment](FAQ)** — dev Docker, host mode, staging, production bare-metal+K8s, DR.

**Fundamentals**
- [Project Overview](Project-Overview) — domain, scope, non-goals
- [Current Status](Current-Status) — implementation state and open gates
- [Architecture](Architecture) — topology, components, deployment
- [Technology Stack](Technology-Stack) — choices and rationale
- [Canonical Values](Canonical-Values) — do-not-drift constants

**User Manual** (for platform users)
- [User Manual](User-Manual) — manual home, trading hours, degradation modes, settlement
- [Getting Started](User-Manual-Getting-Started) — registration, KYC tiers, first steps
- [Account Security](User-Manual-Security) — 2FA, passkeys, anti-phishing, emergency freeze
- [Funding Your Account](User-Manual-Funding) — deposits, withdrawals, rails, allowlists
- [Trading](User-Manual-Trading) — UI, order types, positions, margin
- [Advanced Trading](User-Manual-Advanced-Trading) — algos, brackets, grid bots, copy trading, API/FIX
- [Reports & Support](User-Manual-Reports) — statements, tax, solvency proof, tickets

**Operations Manual** (for DevOps / SRE)
- [Ops Manual](Ops-Manual) — manual home, golden rules, asset map
- [Operating Model](Ops-Manual-Operating-Model) — 24 daemons, 6-stage bootstrap, watchdog tiers, degradation modes
- [Deployments](Ops-Manual-Deployments) — blue-green + canary, rollback, shard swap, migrations
- [Monitoring & Alerts](Ops-Manual-Monitoring) — dual alert paths, SLOs/burn rates, runbook contract
- [Incident Response](Ops-Manual-Incidents) — P0–P3, escalation matrix, war room, post-mortems
- [Disaster Recovery](Ops-Manual-DR) — multi-region, RPO/RTO, failover, drill program
- [Scheduled Operations](Ops-Manual-Scheduled-Ops) — crons, backups, secret rotation, retention, capacity

**Systems**
- [Matching Engine](Matching-Engine) — C++ core, order book, WAL, recovery
- [IPC and Data Flow](IPC-and-Data-Flow) — Aeron, JetStream, order lifecycle
- [API Gateway](API-Gateway) — REST/WS, auth, idempotency, rate limits
- [Market Data](Market-Data) — L2/L3, OHLCV, SBE multicast
- [Risk and Liquidation](Risk-and-Liquidation) — margin, auction, ADL
- [Price Oracle](Price-Oracle) — mark/index price, staleness gates
- [Funding and Settlement](Funding-and-Settlement) — banking rails, CLS PvP
- [Derivatives](Derivatives) — forwards, swaps, NDFs, options
- [FIX Gateway](FIX-Gateway) — FIX 4.4/5.0 SP2, FIXS, SBE, drop copy

**Operations**
- [Degradation and Resilience](Degradation-and-Resilience) — modes, circuit breaker, L0–L3 errors
- [Database and Persistence](Database-and-Persistence) — PG/CH/Redis/S3, retention
- [Security](Security) — auth, RBAC, encryption, audit chain
- [Compliance](Compliance) — MiFID II, EMIR, Dodd-Frank, FinCEN, GDPR
- [Operations and Deployment](Operations-and-Deployment) — bare metal, K8s, DR, incidents

**Process**
- [Testing and Validation](Testing-and-Validation) — spec harness, soak, chaos, gates
- [Implementation Phases](Implementation-Phases) — the 31-phase plan
- [Glossary](Glossary) — FX and platform terminology
