# Account Security

*Passwords · two-factor authentication · passkeys · anti-phishing · sessions & devices · emergency freeze · self-exclusion*

The security center lives at **Settings → Security**. This page covers every
control and what it does.

## Passwords

- Minimum-strength rules are enforced at registration and change.
- Changing your password requires your current password and, when 2FA is
  enabled, a 2FA code. All other sessions are revoked on a password change.
- Password reset uses an emailed single-use link with a short expiry.

## Two-factor authentication (TOTP)

TOTP (RFC 6238 authenticator apps — Google Authenticator, Authy, 1Password, …)
is **required** for withdrawal submission and API-key creation, and strongly
recommended for all accounts.

**Enroll:**

1. **Settings → Security → Two-factor authentication → Enable.**
2. Scan the QR code / copy the secret into your authenticator app.
3. Enter the 6-digit code to confirm. Until you confirm, your existing 2FA (if
   any) keeps working — enrollment is **non-destructive** (the candidate secret
   lives in a 10-minute pending slot; a botched scan never locks you out).
4. Save the **10 single-use backup codes** shown once. Each works exactly once
   in place of a TOTP code.

**Re-enrollment** (new phone): the same flow — the pending secret never
displaces the active one until confirmed.

**Login lockout:** 5 failed password/2FA attempts in 5 minutes lock the account
for 15 minutes (HTTP 423). This is deliberate and cannot be bypassed by
support — wait it out.

## Passkeys (WebAuthn / FIDO2)

Platform authenticators (Touch ID, Windows Hello) and roaming keys (YubiKey)
are supported:

1. **Settings → Security → Passkeys → Register** and follow the browser prompt.
2. At login, choose **Sign in with a passkey**. A passkey assertion counts as a
   full second factor — the session is issued with `fido2` in its
   authentication methods.
3. **Clone detection:** authenticator sign-counters are verified. A cloned key
   trips an automatic security freeze of the account (you are notified
   immediately).

## Anti-phishing code

Set a personal phrase (4–32 characters) at **Settings → Security →
Anti-phishing code**. Every genuine email from the exchange includes it in the
banner. An email without your code is phishing — do not click, report it via a
support ticket.

## Sessions & devices

- **Settings → Security → Login history** lists every login: time, IP, device,
  geo. Review it regularly.
- **Device management** shows all active sessions; revoke any you don't
  recognize. Revoking is immediate (the session's tokens stop working).
- Concurrent session limits apply per account.

## API keys

Programmatic access uses scoped API keys (HMAC-SHA256, Ed25519, or RSA
signing):

- **Scopes:** read / trade / transfer — grant the minimum needed.
- **IP allowlists** (IPv4/IPv6/CIDR) are strongly recommended. Keys **without**
  an IP allowlist **auto-expire after 90 days**; allowlisted keys do not. You
  are warned 7 days before expiry; extending expiry is possible.
- Creating a key requires 2FA.
- Keys are shown **once** at creation — store them in a secrets manager.

## Emergency account freeze

If you suspect compromise: **Settings → Security → Freeze account** (also
reachable from the login page's "I lost access" flow with email verification).

Freezing, in order:

1. **Mass-cancels all open orders** (retried; order IDs are recorded).
2. Revokes all sessions and API keys.
3. Blocks logins, trading, deposits, and withdrawals.

Unfreezing is deliberately **not** self-service: an unfreeze request goes to
manual compliance review (SUBMITTED → reviewed) so an attacker who controls
your email cannot quietly undo the freeze.

## Responsible trading: cooling-off & self-exclusion

**Settings → Security → Self-exclusion** offers cooling-off periods of
**24 hours, 7 days, 30 days, or permanent**. While active:

- Logins and trading are rejected (`COOLING_OFF_ACTIVE`).
- The choice is **irrevocable for its duration** — support cannot lift it
  early. Permanent self-exclusion is final.

## Withdrawal protections that look like security features

- **Withdrawal address allowlist** ("whitelist-only mode"): withdrawals only to
  pre-registered beneficiary accounts. Disabling the mode locks withdrawals for
  **24 hours** — an attacker who briefly gains access cannot both turn it off
  and cash out.
- Changing the allowlist has its own confirmation lock window.
- See [Funding Your Account](User-Manual-Funding) for the full withdrawal flow.
