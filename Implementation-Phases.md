# Implementation Phases

31 phases = **24 core + 7 buffer** (buffer phases are non-negotiable hard gates). Phase docs: [`docs/Phase-*.md`](https://github.com/klzk-myy/exc-local/tree/master/docs). Every task ends tied to `## N.7` acceptance-criteria rows; every phase gate is a hard stop.

## Core phases

| Phase | Title | Scope |
|---|---|---|
| 01 | Project Foundation | C++ scaffold, Go scaffold, 21 PG baseline migrations, WAL, Aeron, NATS, audit |
| 02 | Matching Engine | Order book, price-time matching, STP, TIF expiry, ModeManager, leader election, 2PC baskets |
| 03 | Risk & Settlement | T+1/T+2, SWIFT, nostro, double-entry GL, Tom-Next rollover, holiday calendar, fees |
| 04 | Persistence & Recovery | Snapshots, WAL S3 archive, PITR, recovery orchestration |
| 05 | Order Gateway API | REST, JWT, rate limits, route registry, error-code registry, idempotency |
| 06 | Market Data Distribution | WS fan-out, L2/L3, SBE A/B multicast, OHLCV, session resume |
| 07 | Admin & Monitoring | RBAC, dual control, audit, Prometheus/Grafana, PD, LP management |
| 08 | Integration Testing | E2E validation, §24 traceability matrix |
| 09 | Deployment & Operations | Bare metal, K8s, DR, DORA, blue-green, runbooks, PTP, watchdog, capacity |
| 10 | Trader UI | React 18+TS, order book, charts, admin dashboard |
| 11 | Funding & Suspension | Banking rails, withdrawals, deposits, kill-switch, beneficiaries |
| 12 | User Self-Service | Registration, 2FA/passkeys, KYC submission, notifications |
| 13 | Production Hardening | Circuit breaker, reconciliation (9 categories), alerts, OTR, Merkle PoR |
| 14 | Extended Features | OCO, KYC lifecycle, PAMM/MAM, account closure, compliance holds |
| 15 | Market Admin Lifecycle | 7-state instrument machine, trading hours 24/5, trade bust, reopening auction |
| 16 | Advanced Order Types | TWAP/VWAP/VP, trailing/peg/bracket/spread/scaled, fixing, dark, grid bots |
| 17 | L3 Order-Level Data | Real-time per-order stream, surveillance signal emission |
| 18 | FIX Protocol Gateway | FIXS mTLS, certification, MassQuote, drop copy, SBE, allocations, SOR |
| 19 | Multi-Asset Margin | Margin modes, liquidation auction, ADL, PB NOP/DSL, bilateral credit |
| 20 | Analytics & Reporting | CH ETL, statements/confirmations/invoicing, finance P&L, client portal |
| 21 | Compliance & AML | Sanctions, SAR/CTR, MiFID/EMIR/CFTC reporting, surveillance enforcement, venue governance |
| 22 | Derivatives Foundation | Forwards/swaps/NDFs, options lifecycle, VM/UMR IM, roll, implied matching |
| 23 | Market Data Products | Historical tick API, exports, premium feeds |
| 24 | Backoffice & Settlement | Nostro/vostro, CLS ISO 20022 PvP, PB give-up recon, allocations, client money, CSDR |

## Buffer phases (hard gates)

| Phase | Title | Gate |
|---|---|---|
| 01.5 | CI/CD Validation Harness | Checkpoint corpus + CI + supply-chain scanning |
| 02.5 | Engine Soak & Benchmark | **72h @ 50k/s** sustained, p99≤50µs, zero WAL lag, recovery <10s |
| 04.5 | Recovery Chaos Validation | **6 scenarios × 3 runs**, zero dup/miss |
| 08.5 | Pre-Production Load Test | **75k/s × 4h**, 10k WS, replica lag <2s, mid-run drill |
| 13.5 | Security & Compliance Audit | Pen test 0 Critical/<3 High, PII audit, tabletops |
| 19.5 | Price Oracle & Mark Price | ≥2 feeds, 5s staleness, stale-price fallback |
| 10.5 | Console & Surface Completion | 27 tasks: all admin/ops consoles + self-service completion + route-coverage CI gate |

## Change protocol (docs-as-code)

1. Spec is the contract — divergences recorded in spec §27, never silent
2. Append-only task numbering; AC tables strictly sequential
3. Superseded values keep "(supersedes …)" notes — bare contradictions are defects
4. Meta-docs (`AGENTS/CLAUDE/CONTEXT/ARCHITECTURE/DESIGN/WORKFLOWS/MEMORY`) sync atomically with any spec/plan/schema/count change
5. Mechanical verification after bulk edits: `rg -F` term sweeps + stated-count audits
