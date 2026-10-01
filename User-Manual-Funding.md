# Funding Your Account

*Deposits and withdrawals over fiat banking rails only — SWIFT, SEPA, FedNow, ACH, CHAPS, TARGET2. No cryptocurrency, no cash, no third-party payments.*

Funding lives at **Wallet → Funding**. All movements are double-entry booked
and appear in **Wallet → History** within seconds of state changes.

## Supported rails

| Rail | Currency | Speed | Cut-off behavior |
|---|---|---|---|
| SEPA / SEPA Instant | EUR | Instant–1 BD | Instant variant used when amount/limits allow |
| SWIFT | All major | 1–3 BD | Value-date aware |
| FedNow | USD | Instant | 24×7 |
| ACH | USD | 1–2 BD | Batch windows |
| CHAPS | GBP | Same day | UK business hours |
| TARGET2 | EUR | Same day | TARGET business days |

Requests submitted **after a rail's cut-off** roll to the next business day
automatically — the confirmation screen always shows the actual value date.
Requests that miss a cut-off are rejected with `RAIL_CUTOFF_EXCEEDED` and can
be resubmitted for the next window.

## Deposits

1. **Wallet → Funding → Deposit.** Choose currency and rail.
2. The platform shows the beneficiary account details (our nostro account) and
   your **unique payment reference**. Include the reference exactly.
3. Send the transfer **from a bank account in your own name**. The sender's
   legal name is screened against your verified KYC name.

**Third-party deposits are rejected.** An inbound transfer whose sender name
does not match your verified name (fuzzy-matched, Jaro-Winkler ≥ 0.85) is
quarantined to a suspense account and returned automatically; you see
`THIRD_PARTY_DEPOSIT_REJECTED` and a notification. Repeated mismatches require
compliance review.

**Crediting:** funds credit when the rail confirms finality (e.g. SWIFT
MT900/910, camt.053 statement entry). You receive a `deposit_confirmed`
notification. Deposits count toward anti-fraud review tiers before trading:

| Amount | Handling |
|---|---|
| < $10,000 | Credited automatically |
| $10,000–$50,000 | Standard screening |
| > $50,000 | Enhanced review (up to ~4h) before release |

## Withdrawals

Withdrawals require **2FA enabled** and follow a strict confirm-then-review
flow:

1. **Wallet → Funding → Withdraw.** Pick a **beneficiary** from your
   allowlist (register one first if needed — see below), enter amount and rail.
2. Enter your **2FA code**.
3. **Confirm within 15 minutes** via the token sent to your email / shown in
   the UI. Unconfirmed requests **auto-cancel** and the hold is released — no
   funds move.
4. Review tier by amount (per-account daily caps apply by KYC tier; hourly and
   exchange-wide velocity caps also apply):

| Amount | Path |
|---|---|
| < $10,000 | Auto-approved after confirmation |
| $10,000–$50,000 | Standard automated review |
| > $50,000 | `PENDING_REVIEW` — manual ops review, up to ~4 hours |

5. On dispatch you receive `withdrawal_completed`; the rail's own timing then
   applies (table above).

**Status tracking:** every withdrawal shows a state machine (submitted →
confirmed → review → dispatched → settled) with the bank's tracking reference
once dispatched.

## Beneficiary allowlist ("whitelist")

**Wallet → Funding → Beneficiaries** holds your verified bank accounts:

- Adding a beneficiary requires name-match against your KYC identity.
- **Whitelist-only mode** restricts withdrawals to allowlisted beneficiaries.
  Disabling the mode **locks withdrawals for 24 hours** (anti-takeover
  measure, per-account).
- Changes to the allowlist have a confirmation lock window
  (`WHITELIST_CHANGE_LOCKED` while active).

## Internal transfers

- **Sub-account transfers** (master ↔ sub) are instant and free — booked as
  internal double-entry movements (`TRANSFER`), visible on both accounts.
- **PAMM allocations** (investing in a money manager) are also internal
  movements (`PAMM_INVEST` / `PAMM_REDEEM`).
- **Internal movements never consume your daily fiat withdrawal cap** — the cap
  applies only to external bank egress.

## Deposit issues

| Symptom | Likely cause | Action |
|---|---|---|
| Deposit not credited after rail ETA | Missing/incorrect payment reference | Open a ticket with the MT103/camt reference — funds land in suspense and are matched manually |
| `THIRD_PARTY_DEPOSIT_REJECTED` | Sender name ≠ KYC name | Resend from an account in your own name |
| Return wire received | Compliance return (unknown sender) | Contact support with the return reference |

## Fees

Deposit/withdrawal fees are rail- and currency-specific and shown **before you
confirm** (funding fee schedule engine). Conversion between currencies uses the
venue's mid rate plus the disclosed markup. If the fee would exceed the amount,
the request is rejected (`FUNDING_FEE_EXCEEDS_AMOUNT`) rather than netting to
zero silently.
