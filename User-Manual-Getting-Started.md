# Getting Started

*Registration → identity verification (KYC) → first login → demo or live trading*

## 1. Create your account

1. Open the exchange web app and choose **Register**.
2. Enter your email and a strong password. Passwords are stored bcrypt-hashed;
   the platform never sees or mails your password.
3. **Verify your email** via the link sent to you. Unverified accounts cannot
   log in to trade.
4. Log in. New accounts start at **KYC tier T0** (see below).

Registration can also produce a **demo account** (simulated funds, `DEMO`
label) — see [User Manual](User-Manual#demo-environment).

The app navigates via a **left sidebar** (section-grouped: Trade, Funding,
Reports, Admin …) with market status and connection state pinned at the
bottom. Staff consoles under **Admin** unlock only for sessions carrying a
§8.2 role — the role is attached at login, so after being granted access
**log out and back in**.

## 2. Verify your identity (KYC)

The exchange is a regulated venue: trading and withdrawal limits depend on your
verification tier.

| Tier | Requirements | Limits |
|---|---|---|
| **T0** | Email only (default at signup) | **No trading, no withdrawals** |
| **T1** | Basic identity document upload | Withdrawals up to **$10,000/day** |
| **T2** | Full verification (ID + proof of address) | Withdrawals up to **$100,000/day** |
| **Institutional** | Manual review by the compliance team | Negotiated limits |

To upgrade:

1. Go to **Settings → Verification (KYC)**.
2. Upload the requested documents. Uploads are scanned for file type and stored
   encrypted (SSE-KMS) — only compliance staff can view them.
3. Wait for review. You receive a notification (email + in-app) on approval or
   rejection with a reason. Rejected submissions can be corrected and
   resubmitted.

Notes:

- **Re-verification:** documents expire. Before your `reverify_due_at` date you
  are asked to refresh documents; overdue T2 accounts are automatically
  downgraded to T1 until they re-verify.
- **Appropriateness / categorization (MiFID II):** before trading leveraged or
  derivative products you complete a short appropriateness assessment. Some
  products (e.g. binary options) are restricted to professional/ECP clients.
- **Tax self-certification:** depending on jurisdiction you may be asked for a
  W-8/W-9 form with SSN/EIN/ITIN validation (CRS/FATCA reporting).

## 3. Secure the account before depositing

Do this **before** your first deposit — several funding actions require it:

1. Enable **TOTP two-factor authentication** (authenticator app) — see
   [Account Security](User-Manual-Security#two-factor-authentication-totp).
   Required for withdrawals and API key creation.
2. Optionally register a **passkey** (WebAuthn/FIDO2).
3. Set your **anti-phishing code** so genuine exchange emails are recognizable.

## 4. Fund the account

See [Funding Your Account](User-Manual-Funding). Deposits arrive over banking
rails (SWIFT/SEPA/FedNow/ACH/CHAPS/TARGET2); there are no crypto deposits.

## 5. Start trading

- **Learn safely:** use the demo environment or the
  [position/margin calculator](User-Manual-Trading#position--margin-calculator)
  before risking funds.
- **First live trades:** start with small spot market/limit orders — see
  [Trading](User-Manual-Trading).
- Retail clients are protected by **negative balance protection**: you cannot
  lose more than your account balance.

## If something goes wrong

| Situation | Where |
|---|---|
| Lost access / suspicious activity | [Emergency freeze](User-Manual-Security#emergency-account-freeze) |
| Deposit not credited | [Funding — deposit issues](User-Manual-Funding#deposit-issues) |
| Order rejected with an error code | [Trading — order rejections](User-Manual-Trading#order-rejections) |
| Anything else | [Reports & Support](User-Manual-Reports#support-tickets) |
