# Current Status

*As of 2026-10-07. Ground truth: [`CHANGELOG.md`](https://github.com/klzk-myy/exc-local/blob/master/CHANGELOG.md) (append-only execution log).*

## Implementation state

All **31 phases** (24 core + 7 buffer) are implemented. The repository contains:

- **`core/`** — C++17/20 matching engine: order book, WAL, snapshots, Aeron IPC, ModeManager, leader election, recovery ladder
- **`services/`** — Go 1.23 microservices: gateway, marketdata, oracle, risk, fix, compliance, wal-recovery, tools
- **`frontend/`** — React 18 + TypeScript trading UI (Vite, Playwright e2e)
- **`services/internal/db/migrations/`** — 216 migration pairs on disk (001–285 sparse numbering)
- **`deploy/`** — K8s manifests, Helm, bare-metal provisioner, HAProxy edge, runbooks, drills — plus the 2026-10-02 docker tier: 4 images (`Dockerfile.{engine,go,aeron,frontend}`), `docker-compose.app.yml` (16 services), `dev_stack.sh` docker mode
- **`tests/`** — spec harness (`tests/spec`), soak (`tests/soak`), load (`tests/load`), chaos, integration, e2e

## Validation state

| Suite | Result |
|---|---|
| Spec checkpoints | 569 bound / 0 pending stubs — every extracted checkpoint has a registered implementation |
| §24 traceability | 419/419 criteria mapped, 0 defects |
| CI pipeline | ✅ Fully-green hosted pipeline (12/12 CI + 5/5 security jobs, verified on `3cebbc0`) |
| Checklist rows | 1,144 ticked / 4 open umbrella rows (all env-bound) + ~48 annotated open DoD rows (env-bound) |

## Recent landings

**2026-10-07 — restart-safety hardening** (zero-loss settlement path):

- Engine per-boot counters (`next_trade_id_`, `emit_seq_`, `pub_seq_`) now
  seed from the recovered WAL tail — replay-covered spans never resurface
  already-committed ids, so `processed_trades` dedup can no longer silently
  drop a post-restart fill while its orders read FILLED.
- Settlement dedup conflict path now verifies the committed `raw_frame`
  content (trade/buy/sell/price/qty; frame seq excluded — honest replay
  restamps it) and fails closed with `TRADE_ID_COLLISION` on divergent or
  missing evidence, in both the serial and set-based commit paths.
- Verified live: post-restart fill committed `trade_id = wal_tail`, ledger
  `TRADE_FILL` leg posted; headed e2e 11/11 green.

**2026-10-05 — Phase-10.5 console-surface completion landed** — 27/27
tasks: all admin/ops consoles (kill-switch, compliance desk, funding ops,
treasury, instruments, reg-reporting, content, CRM), account/funding
self-service completion, strategy marketplace, advanced order
composition, public transparency/status/security pages, auth completion;
route-coverage CI gate now fails when a mounted route lacks a UI surface.
New `frontend/e2e/admin.spec.ts` traverses all admin/ops routes with the
seeded Super Admin fixture and asserts the session/venue-side scope split
as designed defence-in-depth.

**2026-10-02 — earlier landings:**

- **Full-project dockerization, live and verified** — 4 images built, 16/16
  app services healthy, gateway REST + UI + watchdog metrics smoke-tested.
  See [Operations and Deployment](Operations-and-Deployment#local-single-host-boot--dockerized-full-stack).
- **Login now carries `roles`** — the backend attaches live §8.2 bindings
  to the login response, unlocking the admin console (re-login required
  for sessions minted before the fix).
- **Trader UI moved to a left sidebar** (section-grouped nav, status pinned
  at the bottom) — same routes, same labels.

## Open gates — all environment-bound

The remaining unchecked items cannot be discharged by code — they need infrastructure:

| Gate | Needs | Unblocks |
|---|---|---|
| **72h soak @ 50k/s** (Phase-02.5) | Dedicated benchmark host — engine ceiling ≥90.7k/s measured (the earlier ~15k/s figure was the loadgen producer loop, not the engine) | Phase-02.5 sign-off rows; Phase-08 50k×1h rows |
| **75k/s × 4h staging gate** (Phase-08.5) | Provisioned staging cluster; artifact contract `staging-report.json` defined (checker armed) | Phase-8.5 → 9 gate |
| Multi-region DR legs | Second region | Phase-09 DR rows |
| Live third-party accounts | PagerDuty, SES/Twilio/FCM, banking rails (SEPA/FedNow/CHAPS/TARGET2) | Alert-delivery, notification-channel, live-settlement rows |
| Ops windows | Sustained uptime measurement, annual BCP exercise, PTP hardware | SLA/BCP/clock rows |

## Honesty model

Open items are **annotated, not hidden**: every unchecked row carries a reason and evidence of what *is* proven (bounded-run measurements, artifact-gated checkers, drill scripts). Artifact-gated spec checkpoints return `pending` until a qualifying recorded run exists — a measured violation would `fail`, never silently pass.

## Recent milestones

- **2026-10-07** — restart-safety fix landed (counter seeding + TRADE_ID_COLLISION fail-closed dedup); ghost-order drift surfaced and reconciler-verified; headed e2e 11/11
- **2026-10-05** — Phase-10.5 landed: 27 tasks, admin console surfaces complete, route-coverage CI gate live
- **2026-10-01** — first fully-green hosted CI pipeline (verified twice); artifact-gated checker for the staging gate → 0 pending stubs
- **2026-09-30** — PD egress drill PASS vs real alertmanager; Grafana live drill PASS
- **2026-09-28** — 8h soak @15k/s: 303.7M WAL entries, 0 seq gaps, 0 dup trades; exposed & fixed two real defects (silent snapshot-serialize starvation `481d3cf`; non-repeatable `--burst-at`)
- **2026-09-27** — bootstrap: toolchain, dev infra stack, Phase-01 landed
