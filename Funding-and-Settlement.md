# Funding and Settlement

*Owners: Phase-11 (rails, deposits/withdrawals, kill-switch) · Phase-03 (GL, rollover, calendars) · Phase-24 (nostro/vostro, CLS, allocation, client money)*

## Banking rails

| Rail | Use | Messages |
|---|---|---|
| SWIFT | International wires | MT103, MT202, MT900/MT910, pacs.009 |
| SEPA | EUR | SCT, SCT Inst, ISO 20022 pain.001 |
| FedNow | Instant USD | FedNow API |
| ACH | US batch | NACHA |
| CHAPS | UK GBP same-day | CHAPS |
| TARGET2 | EU EUR real-time | TARGET2 |
| CLS | PvP settlement (eligible pairs) | ISO 20022 |

Per-rail/currency/tier **fee schedule + currency-conversion engine**; beneficiary registry + third-party deposit rules; rail cut-offs; scoped kill-switch.

## Settlement cycle

Execution → settlement instruction (T) → value date per multi-currency holiday calendar (**ISDA Modified Following** across base/quote/settlement calendars) → dispatch (SWIFT MT202/pacs.009 or CLS) → nostro debit/credit → MT900/910 confirm → `SETTLED` → daily reconciliation → `RECONCILED`. No confirmation within 2 business days → P2 alert.

- **T+1** most spot · **T+2** exotics · **same-day** USD/CAD, USD/MXN
- **CLS PvP** (Task 24.3.8): eligibility from live CLS reference data (never hard-coded); internal settlement posts **only from authenticated CLS finality notifications**; ineligible flow follows the FX Global Code waterfall (alternative PvP → enforceable netting → controlled gross with principal-risk limits)
- **CSDR settlement discipline** — fails, penalties, buy-in
- Bank statement ingestion: **MT940/MT942/camt.053** (Task 24.3.12)

## Deposits

Rail credit → idempotency → statement/reference match → sanctions screen → anti-fraud tiers `<$10K auto / $10K–$50K double-confirm / >$50K PENDING_REVIEW +4h` → dual-source bank verification → GL credit → notification.

## Withdrawals

Request → TOTP 2FA → **15-min confirmation window** → anti-fraud tiers → sanctions/velocity checks → rail cut-off queue → dispatch → MT900/910 → `SETTLED`. Guards: 30-min same-bank cooldown, 24h hold on new accounts, per-account/hourly/exchange-wide caps, whitelist-only mode + change lockouts.

## Ledger invariants

- **Double-entry GL, zero bypass** — every movement posts balanced DEBIT/CREDIT via `DoubleEntryLedgerService::postJournal()`; commits dispatch `BalanceChanged` to JetStream.
- **PAMM segregation** — `PAMM_INVEST`/`PAMM_REDEEM` internal types excluded from fiat withdrawal accumulators.
- **Nostro/vostro** per currency per correspondent; suspense routing; daily recon (tolerance $1,000 or 0.01%).
- **EOD rollover** 21:00 UTC — Tom-Next swap points from oracle yield curves, Wednesday 3×, holiday-aware.
- SSI registry + bilateral netting batches (Task 24.3.9); client-money segregation w/ daily internal+external recon and dual-control shortfall remediation.
