# API Gateway

*Owner: Phase-05 (routes, error registry, auth, rate limits) · Source: `services/cmd/gateway`, `services/internal/`*

## Surface

- **REST** — `/api/v1/…`, JSON default, versioned SBE negotiation; API versioning middleware
- **Interactive WebSocket** — order submit/cancel in-band, session-resume protocol (sequence-based ring-buffer replay), auth upgrade + token renewal
- **FIX** — see [FIX Gateway](FIX-Gateway)

All endpoints registered centrally (Task 5.3.7) — even those implemented by later phases. All error codes live in the Phase-05 registry (Task 5.3.21): **235 emitted codes**, every emitted token owner-resolvable.

## Auth

| Scheme | Use |
|---|---|
| JWT (15-min access / 7-day refresh) | sessions |
| OAuth2 client credentials | programmatic |
| HMAC + Ed25519/RSA public-key | API keys |
| TOTP 2FA / WebAuthn passkeys | human sessions — non-destructive re-enrollment (`2fa:pending:{uid}`), passkey assertion elevates `two_factor_verified` + AMR `fido2` |
| Withdrawal submit & key-create | `RequireTwoFactor` |

API keys: IP allowlists (IPv4/IPv6/CIDR), concurrent session limits, scoped permissions.

Login (`POST /api/v1/auth/login`) returns a `roles` hint with the caller's
live §8.2 bindings (e.g. `["Super Admin"]`) — the admin console reads it to
unlock navigation. Sessions minted before 2026-10-02 carry no hint and must
re-login. Server-side authorization always re-checks live bindings, so the
hint is UX-only. If every login fails `AUTH_INTERNAL` (*no active signing key
configured*), the gateway booted without `EXC_JWT_HS256_KEY_B64` — start it
through `dev_stack.sh` (which sources `dev.env`), never bare compose.

## Idempotency

Account-scoped keys — `idem:{account_id}:{key}` in Redis, composite `(account_id, idempotency_key)` unique in PostgreSQL. A `23505` conflict **replays the cached response**, never HTTP 500. HMAC-signed requests + 30s replay window at the edge.

## Rate limits

Weighted multi-interval tiers (Basic→…→Demo 2×), queryable introspection; standard **RFC 6585 headers** (`Retry-After`); OTR throttling (MiFID II RTS 9) at 500:1 default/60s orthogonally; progressive IP-ban escalation (HTTP 418) on repeat offenders.

## Order entry features

Single · batch (`/orders/batch`) · cancel-replace · keep-priority amendments · quote-quantity · dry-run preview · scoped mass cancel (account/instrument/side/type) · internal sub-account transfers (GL-routed) · instruments endpoint.

## Load balancing edge

HAProxy L7 in front — health checks, blue-green routing, WAF/DDoS challenge mode at the edge (L3/L4 mitigation is upstream-provider playbook).
