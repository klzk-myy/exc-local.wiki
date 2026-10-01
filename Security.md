# Security

## Controls

| Layer | Control |
|---|---|
| Transport | **TLS 1.3 everywhere** (REST, WS, FIX, PG, Redis); FIX over FIXS + mTLS |
| Auth | JWT (15m/7d) · OAuth2 client credentials · HMAC/Ed25519/RSA API keys · TOTP 2FA · WebAuthn passkeys |
| 2FA safety | Non-destructive re-enrollment: candidate secret staged `users.two_factor_pending_secret` / Redis `2fa:pending:{uid}` (10-min TTL); active 2FA enforced until confirmed. Passkey assertion → `two_factor_verified=true` + JWT AMR `fido2` |
| API keys | IP allowlists (v4/v6/CIDR), concurrent session limits, scoped permissions |
| Lockout | Lua-atomic auth lockout: 5 fails/5min → 15min ban, HTTP 423 |
| RBAC | 6 venue roles (Super Admin · Risk Manager · Compliance Officer · Finance Ops · Support Agent · Read-Only Auditor) + separate delegated client roles w/ M-of-N approvals |
| Dual control | Four-eyes on sensitive ops (kill-switch, suspend/delist, settlement exceptions, replenishment, trade bust) — 2 approvers ≤15min |
| Audit | Tamper-evident SHA-256 hash-chained admin audit (`prev_checksum`), daily Merkle roots |
| PII | AES-256 at rest, TLS 1.3 in transit, access logging, jurisdictional residency enforcement |
| Secrets | Vault/KMS; rotation drills; `secrets_inventory` (migration 089); never inline |
| Edge | HAProxy WAF/DDoS challenge mode, progressive IP bans (418), replay window 30s |
| Supply chain | Scanning from Phase-01.5; Trivy fs+image, gitleaks, govulncheck in CI |

## Pen-test gate (Phase-13.5)

**0 Critical / <3 High** required; PII audit 0 leaks; 47+ alert runbooks; 4 tabletop exercises < SLA.

## Proof of reserves

Daily 22:00 UTC Merkle tree — leaf `SHA256(account_id|nonce|balance|currency)`, root to `audit_merkle_roots` + public signed endpoint, per-account inclusion proofs (Task 13.3.7).
