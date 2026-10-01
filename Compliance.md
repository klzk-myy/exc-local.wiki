# Compliance

*Owner: Phase-21 (enforcement/reporting) · signals: Phase-17 (surveillance) · KYC: Phase-14 · pre-trade hook inside C++*

## Sanctions & AML

- Screening on **registration, deposit, withdrawal, trade** (in-core `SanctionsHook`, Task 21.3.10) against OFAC SDN / EU / UN / UK HMT — daily list updates, fail-closed on timeout (scoped degradation, not full ReadOnly)
- Ongoing monitoring: structuring, velocity, dormant reactivation; PEP/adverse-media → EDD routing
- **SAR** drafting → Compliance Officer review → dual-control filing
- **CTR** auto-filed ≥ $10,000
- **Travel rule (FATF):** originator/beneficiary in MT103 fields 50K/59 for ≥$1,000
- FinCEN: MSB registration (Form 107), CDD/EDD, annual AML training

## Market-abuse surveillance

Phase-17 computes signals off the L3 stream — **wash, layering, spoofing, front-running, insider dealing, marking-the-close, momentum ignition** → Phase-21 enforcement ladder: warn → throttle → restrict → suspend, with case-management workflow.

## Regulatory reporting

| Regime | Content |
|---|---|
| MiFID II | RTS 22 transaction reporting to ARM by T+1 23:59 UTC (ISO 20022 auth.016); APA RTS 1/2 post-trade <1min; **RTS 27/28** best-execution; RTS 25 PTP clock sync ≤100µs; RTS 9 OTR; comms taping (WORM); Art.25 confirmations |
| EMIR REFIT | Derivative lifecycle reporting (UTI/USI, valuation/margin/termination) to DTCC/REGIS-TR; NACK → repair queue, immutable resubmission |
| CFTC / Dodd-Frank | Parts 43/45 reporting to SDR, position limits, large-trader |
| GDPR | Access/erasure/portability, per-purpose consent, financial-retention carve-outs |
| Geo-block | Restricted jurisdictions blocked via IP geo-detection |
| Data residency | `jurisdiction_code` enforcer — EU/UK data stays in-region, DR respects SCCs, regional HSMs |
| Venue governance | Member/DEA admission + annual review, rulebook approvals, CCO annual report |
| FX Global Code | 55-principle self-assessment + public Statement of Commitment |
| DORA | ICT resilience evidence; material incidents can't close until DORA evidence complete (4h/72h/1-month regulator reports) |

Submissions tracked in `regulatory_submissions`.
