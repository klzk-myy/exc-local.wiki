# Reports & Support

*Statements, confirmations, tax, costs disclosure, solvency proofs — and how to get help.*

## Statements & trade confirmations

**Reports → Statements**:

- **Trade confirmations** — a per-fill confirmation is generated after each
  execution and delivered per your preference (portal download, email, or
  FIX `35=AK`/MT515 routing for institutional accounts), per MiFID II Art. 25.
  If a trade is ever **busted or price-adjusted** by market ops (obvious-error
  policy, dual-controlled), a corrected confirmation v2 is issued automatically.
- **Account statements** — daily and monthly, PDF (AES-encrypted; your PIN is
  shown once at first download) and CSV. Every line ties to the double-entry
  general ledger.
- **Fee invoices** — itemized commission/fee invoices per period.

## Costs & charges disclosure (MiFID II)

- **Ex-ante cost preview**: `Reports → Cost preview` estimates all-in costs
  (spread, commission, financing/Tom-Next, conversion) for a hypothetical
  trade before you place it.
- **Ex-post annual statement**: aggregated actual costs per year, reconciling
  to your income ledger.
- **10% depreciation notices**: retail leveraged positions that drop ≥10% from
  entry trigger a notification; each further 10% notch re-notifies. These are
  regulatory obligations, not marketing — they cannot be disabled.

## Tax

- **Reports → Tax**: realized P&L, fees, and swap/financing lines per year
  (or explicit `from`/`to` window), exportable as CSV (Koinly-compatible) or
  PDF.
- FIFO is the book-of-record method. A built-in **tax calculator** lets you
  model scenarios without exporting.
- Up to 5 tax reports per account per UTC day.
- CRS/FATCA: jurisdictional reporting happens annually from your tax
  self-certification (W-8/W-9) data — keep it current in Settings.

## Solvency proof (proof of reserves)

**Reports → Solvency** shows the daily Merkle-tree proof-of-reserves:

1. Download **your leaf** (salted hash of your balances at snapshot time).
2. Verify inclusion against the published Merkle root — the UI has a one-click
   verifier; the procedure is also scriptable from the public data.
3. The tree is built daily at 22:00 UTC; negative-balance accounts abort the
  build rather than being hidden.

## Performance & history

- **Reports → Performance**: equity curve, P&L attribution, win/loss, drawdown.
- **Reports → History**: full order/trade/funding history with filters; export
  CSV/JSON (Parquet for large ranges). Exports over 1M rows run as background
  jobs with an expiring download link (`EXPORT_LIMIT_EXCEEDED` tells you to
  narrow the window).

## Support tickets

**Support → Tickets**:

1. Create a ticket with category + description; attach files if relevant.
2. Track status in the same screen; replies notify you in-app and by email.
3. **Complaints** are a distinct category with regulated handling: acknowledged
   promptly, investigated, and answered with a final response letter. If you
   disagree with the outcome, the final response includes the route to the
   applicable **ADR (alternative dispute resolution)** body.

Response-time targets by severity are published on the status page.

## Status page & incident comms

The public **status page** shows live component health, degradation-mode
banners, and incident/postmortem history. During incidents, updates post at
the cadence of the severity level (P0 fastest). Subscribing to status updates
is recommended for API operators.

## Getting help — quick map

| Need | Where |
|---|---|
| "My order was rejected" | Code lookup in [Trading](User-Manual-Trading#order-rejections) |
| "Deposit missing" | [Funding → deposit issues](User-Manual-Funding#deposit-issues), then ticket with bank reference |
| "I'm locked out / hacked" | [Emergency freeze](User-Manual-Security#emergency-account-freeze) immediately, then ticket |
| "I disagree with a decision" | Complaint ticket → final response → ADR route |
| "Platform looks broken" | Status page first; degradation banners are protective, not bugs |
