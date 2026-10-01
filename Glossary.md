# Glossary

## FX domain

| Term | Meaning |
|---|---|
| **CLOB** | Central Limit Order Book — firm quotes matched price-time |
| **Spot FX** | T+1 standard settlement; T+2 exotics; same-day USD/CAD, USD/MXN |
| **Forward / Swap** | Dated exchange at forward points off yield curves |
| **NDF** | Non-Deliverable Forward — cash-settled at a fixing rate |
| **Tom-Next (T/N)** | Tomorrow-next rollover of spot value dates; EOD 21:00 UTC, Wednesday 3× |
| **PvP** | Payment-versus-payment — both legs settle simultaneously (CLS) |
| **CLS** | Continuous Linked Settlement — eliminates Herstatt (principal) risk |
| **Herstatt risk** | One leg settles, counterparty fails before paying the other |
| **Nostro / Vostro** | "Ours at them" / "theirs at us" correspondent accounts |
| **SSI** | Standard Settlement Instructions — default per-counterparty settlement details |
| **NOP / DSL** | Net Open Position / Daily Settlement Limit — PB credit metrics |
| **Give-up** | Executing broker hands the trade to a prime broker for clearing |
| **STP (order)** | Self-Trade Prevention — `CANCEL_NEWEST`/`CANCEL_OLDEST`/`DECREMENT_AND_CANCEL`/`TRANSFER`/`NONE` |
| **ADL** | Auto-Deleveraging — profitable positions deleveraged when insurance fund is depleted |
| **NBP** | Negative Balance Protection — retail accounts floored at zero |
| **KYC T0/T1/T2** | Client verification tiers (+ institutional manual review) |
| **TIF** | Time-In-Force — GTC (90-day max), DAY, GTD, IOC, FOK |
| **MOO/MOC** | Market-On-Open/Close — auction orders |
| **Iceberg** | Order showing only a visible slice, hidden remainder |
| **Pegged** | Peg-to-Mid / Peg-to-Primary / Peg-to-Market order |
| **OCO/OTO/bracket** | One-Cancels-Other / One-Triggers-Other / parent+SL+TP composites |
| **PAMM/MAM** | Percentage/Multi Account Management — pooled investor capital |
| **OTR** | Order-To-Trade Ratio (MiFID II RTS 9 throttle) |
| **MMP** | Market-Maker Protection — auto mass-cancel on fill burst |
| **SOR** | Smart Order Router |

## Platform internals

| Term | Meaning |
|---|---|
| **WAL** | Write-Ahead Log — custom binary journal, the system of record for book events |
| **Aeron** | Kernel-bypass messaging (IPC/UDP) for the hot path |
| **JetStream** | NATS persistence layer — the cold-path event backbone |
| **ModeManager** | C++ component owning the 6 degradation modes |
| **book_seq** | Monotonic per-book sequence — replay cursor; must equal WAL tail |
| **TIME_TICK** | Deterministic WAL event driving GTD/DAY expiry on replay |
| **Fail-closed** | Any ambiguity ⇒ halt/reject, never guess |
| **Recovery ladder** | WAL repair → snapshot rebase → fail-closed halt (`recovery_reports`) |
| **`pending` (spec suite)** | Env-bound checkpoint honestly awaiting evidence |
| **Golden corpus** | Spec-derived canonical test cases (`GOLDEN-*` IDs) |

## Compliance acronyms

| Term | Regime |
|---|---|
| MiFID II RTS 22 / RTS 1-2 / RTS 27-28 / RTS 25 / RTS 9 / RTS 6 | Transaction reporting / transparency / best execution / clock sync / OTR / record-keeping |
| EMIR REFIT | EU derivative reporting |
| CFTC Parts 43/45 | US swap reporting |
| DORA | EU ICT operational resilience |
| SAR / CTR | Suspicious Activity / Currency Transaction reports (FinCEN) |
| CSDR | EU settlement discipline (fails/penalties/buy-in) |
| APA / ARM | Approved Publication / Reporting Mechanism (MiFID II) |
| EDD / CDD | Enhanced / Customer Due Diligence |
| PEP | Politically Exposed Person |
| UMR | Uncleared Margin Rules (ISDA-SIMM IM) |
