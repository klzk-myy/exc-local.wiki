# FIX Protocol Gateway

*Owner: Phase-18 · Source: `services/fix`, `services/cmd/fix`*

FIX is **FX-specific** — NoPartyIDs, SettlementType, FX tags; not equities FIX.

## Versions & transports

- FIX 4.4 / 5.0 SP2 tag-value via QuickFIX-Go
- **FIX SBE** binary encoding (negotiated)
- **FIXS mTLS** + Ed25519 + SNI + participant client certification

## Sessions

- Entitlement / CoD / per-session throttle
- Session **failover & bidirectional gap fill** (ResendRequest/SequenceReset)
- Planned-maintenance drain via repeated `News` advisories while cancels remain available

## Message surface

| Flow | Tags |
|---|---|
| Orders / cancel-replace / keep-priority / order lists | 35=D/G/F/E |
| **Mass Quote** + cancel | 35=i / 35=Z — generational per-set replace, per-entry `MassQuoteAck`; MMP sliding-window mirror cancel + lockout (`MMP_TRIGGERED`/`MMP_LOCKED_OUT`) |
| Drop copy + **Traiana affirmation** | PB flows |
| Allocations | **35=J / 35=AK** — bunched orders → average price → post-trade allocation, `ALLOCATION_SUM_MISMATCH`/`ALLOCATION_INVALID` |
| Market data | SBE + incremental refresh |

## Programs

- Market-maker program: entitlement incl. program-wide NULL, two-sided size/spread sampling, daily presence rollup, 3-breaches/7d suspension w/ rebate pause; rebate accruals → monthly balanced GL sweep.
- **Smart Order Routing** (Task 18.3.14).
- OTR (RTS 9) ratio enforcement with MM allowance — venue default only widens via MM program; scoped `risk_limits` rows win.
