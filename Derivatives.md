# Derivatives

*Owner: Phase-22 · Source: `services/internal/` derivatives packages*

## Instruments

| Product | Detail |
|---|---|
| Forwards / Swaps | Yield-curve pricing; **ACT/360 vs ACT/365 per instrument** (supersedes hardcoded d/360) |
| NDFs | Cash-settle at fixing |
| Vanilla options | Premium paid T+2 via GL; exercise cutoff **15:00 UTC** expiry day; auto-exercise ≥0.5% ITM unless do-not-exercise; random writer assignment |
| Barrier / binary | Monte Carlo pricing |
| Multi-leg | Implied matching (Task 22.3.12) |

## Margin & collateral

- Daily **variation margin**; **UMR IM** per ISDA-SIMM-consistent schedule; spread offsets.
- Legal gates: orders blocked `LEGAL_DOC_REQUIRED` without executed ISDA/CSA/give-up docs (Task 22.3.11).
- Derivative exec-param schema (Task 22.3.9); option lifecycle — premium/cutoff/auto-exercise (Task 22.3.10).

## Lifecycle events

Roll (with spread-tolerance checks) · exercise auctions · VM calls · EMIR REFIT/CFTC Parts 43/45 lifecycle reporting (UTI/USI, valuation/margin/termination — Phase-21 Task 21.3.14).

Emitted codes include `VARIATION_MARGIN_INSUFFICIENT`, `OPTION_ASSIGNMENT_FAILED`, `OPTION_EXERCISE_MARGIN_SHORTFALL`, `PREMIUM_INSUFFICIENT`, `ROLL_NOT_PERMITTED`, `IMPLIED_MATCHING_UNAVAILABLE`, `UMR_IM_EVAL_FAILED`, `LIQUIDATION_FAILED`.
