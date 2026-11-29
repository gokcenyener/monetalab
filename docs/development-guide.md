# MonetaLab development guide

Reference material moved from the README (2026-11-29). The README is the project overview; this guide has the detailed API, environment and run instructions.

## API reference (M1/M2 mock mode)
| Method & path | Auth | Purpose |
|---|---|---|
| `POST /auth/register` | – | Create an account (email normalized, password 8–128 characters). 201, or 409 on a duplicate. |
| `POST /auth/login` | – | 200 `{ token, expiresAt, user }`. The session lasts 7 days (absolute). A wrong password and an unknown email give the identical 401. |
| `GET /me` | Bearer | Current user |
| `POST /auth/logout` | Bearer | Revoke the current session (204). A repeat logout returns 401. |
| `GET /catalog` | – | Credit packs, subscription previews (unavailable), ad preview (unavailable), operation costs |
| `GET /wallet` | Bearer | Four balances + total |
| `GET /history?limit=&before=` | Bearer | Itemized ledger, newest first |
| `GET /purchases` | Bearer | All purchase attempts, including declined/cancelled |
| `POST /purchases` | Bearer | `{ packageId, transactionId, mockOutcome: APPROVED\|DECLINED\|CANCELLED }` |
| `POST /operations` | Bearer | `{ action: BASIC\|STANDARD\|ADVANCED, requestId }`, costing 100 / 500 / 800 credits |
| `GET /subscriptions/current` | Bearer | Subscription status, entitlement, renewal/expiry date, trial eligibility. The trial message appears only when eligible. |
| `GET /subscriptions/history` | Bearer | Verified periods (granted/expired credits, revocations) and every lifecycle event |
| `POST /subscriptions/purchase` | Bearer | `{ planId: BASIC_WEEKLY\|PREMIUM_WEEKLY\|ULTRA_WEEKLY, transactionId, mockOutcome }`. Basic starts the 3-day / 1,000-credit trial if eligible. |
| `POST /subscriptions/change-plan` | Bearer | Upgrade now (new full allotment) or schedule a downgrade for the next renewal |
| `POST /subscriptions/cancel` / `resume` | Bearer | `{ requestId }`: turn auto-renew off or on. The entitlement lasts until the period end. |
| `POST /subscriptions/restore` | Bearer | Re-sync the authoritative state for this account |
| `POST /subscriptions/mock-notifications` | Bearer | **Mock provider** notifications: `{ eventId, type: RENEWED\|EXPIRED\|REFUNDED\|REVOKED, transactionId, periodStart? }` |
| `GET /ads/quota?action=` | Bearer | Today's UTC quota (10/day) and whether the ad is offered for that blocked action |
| `POST /ads/rewards` | Bearer | `{ adEventId, action, mockOutcome: COMPLETED\|INCOMPLETE\|FAILED }`. A verified completion grants +100 REWARD credits. |

Errors always have the shape `{ "error": { "code", "message" } }`.

M2 error codes:
- `ALREADY_SUBSCRIBED`, `NO_ACTIVE_SUBSCRIPTION`, `SAME_PLAN`, `AUTO_RENEW_DISABLED`
- `RENEWAL_NOT_DUE`, `PERIOD_NOT_ENDED`, `UNKNOWN_TRANSACTION`
- `TRANSACTION_CONFLICT`, `EVENT_CONFLICT`, `REQUEST_ID_CONFLICT`
- `DAILY_AD_LIMIT_REACHED` (429), `AD_NOT_ELIGIBLE` (409), `AD_EVENT_CONFLICT`

## Run the backend locally
```bash
cd backend
npm ci
npm run db:up        # PostgreSQL 16.16 on 127.0.0.1:55432 (local-only credentials, not secrets)
npm run db:migrate   # applies pending migrations (001..006; additive, existing data is kept)
npm start            # API on http://127.0.0.1:3000
```
`npm run db:down` stops the database. The data volume is kept.

Optional demo credits for the non-consumable buckets (local only, refuses production and non-local DBs; there's no HTTP route for this):
```bash
npm run db:seed:demo -- --email you@example.test --subscription 200 --reward 400 --promotional 1000
```

## Reproducing M2 time-dependent behavior
There is no HTTP endpoint for time.
- **Automated tests:** the harness gives the second server a temp file through `MONETALAB_TEST_CLOCK_FILE` and rewrites it.
- **Manual QA:**
  1. Run `E2E_TEST_CLOCK=1 npm run e2e:server`. It prints `E2E_CLOCK_FILE=<path>`.
  2. Write an ISO instant into that file, for example `echo 2031-01-08T00:00:00.000Z > <path>`, to move the server's business time. Then a renewal or expiry becomes due.
- **Safeguard:** the server refuses a clock file when `NODE_ENV=production`.

## Analytics report (local only)
```bash
npm run analytics:report -- --from 2026-11-01T00:00:00Z --to 2026-11-08T00:00:00Z
```
- Prints trial-to-paid conversion, paid churn and event counts.
- The churn formula is the PRD's **working definition** (open decision #10) and is not an approved KPI.
- The command refuses `NODE_ENV=production` and non-local databases.

## iOS app
```bash
open ios/MonetaLab.xcodeproj   # scheme MonetaLab
```
- Start the backend with `npm start` first. The simulator reaches it at `http://127.0.0.1:3000`. ATS allows local networking only (no arbitrary loads).
- Override the URL with the launch environment variable `MONETALAB_API_BASE_URL`.

### Apple Sandbox notifications (local QA, owner approval required)
`npm run notifications:start` runs a separate **notification gateway** with only `POST /apple/notifications` on `127.0.0.1:3100` (rate-limited, 64 KB cap, verified Sandbox JWS only). Expose that port, never the main API, through an HTTPS tunnel, then check delivery with `npm run apple:test-notification`. Steps: `docs/m3-apple-setup.md` §5b.

### Physical iPhone (development only)
A device can't use `127.0.0.1` (that is the iPhone itself), and the backend binds loopback by default. On the same Wi-Fi:
1. Backend, bound to all interfaces (`API_HOST` is refused with `NODE_ENV=production`):
   ```bash
   cd backend && npm run db:up && npm run db:migrate
   API_HOST=:: npm start                          # mock billing; :: = IPv4 + IPv6 (needed for .local)
   # or, App Store Sandbox prices/purchases (Apple Root CA - G3 from apple.com/certificateauthority):
   API_HOST=:: BILLING_PROVIDER=apple APPLE_ENVIRONMENT=Sandbox APPLE_BUNDLE_ID=dev.monetalab.qa.MonetaLab \
     APPLE_ROOT_CERTIFICATES=/path/to/AppleRootCA-G3.cer npm start
   ```
   Check from the Mac: `curl http://$(scutil --get LocalHostName).local:3000/health`.
2. `cp ios/Config/Local.xcconfig.example ios/Config/Local.xcconfig` (git-ignored) and set `http://<LocalHostName>.local:3000` (`scutil --get LocalHostName`). Prefer it to the Wi-Fi IP, which can change. It applies to Debug **device** builds only; the Simulator and Release keep `127.0.0.1`.
3. Run the **MonetaLab** scheme on the iPhone. Allow **Local Network** access when iOS asks (otherwise: Settings → Privacy & Security → Local Network → MonetaLab).
4. If it still can't connect: same Wi-Fi (no guest/client isolation, VPN off), macOS firewall allows incoming connections for `node`, and (if you used an IP) it hasn't changed.

The backend serves plain HTTP on the LAN with no rate limiting (D-S3-09): use a trusted network and stop it afterwards. ATS allows only local-network HTTP (`NSAllowsLocalNetworking`); there is no arbitrary-loads exception.

**Flows:**
- register, sign in and sign out; the session persists in the Keychain
- wallet (four balances + total)
- credit and purchase history
- "Get Credits" mock purchases
- **Process** tab:
  1. choose Basic, Standard or Advanced, then **Run**, then **Confirm**
  2. on insufficient credits, the paywall opens with **Subscription | Credits** tabs
     - **Subscription:** the weekly plans. The trial message appears only when the server says you're eligible. Active subscribers can upgrade here.
     - **Credits:** packs.
     - **Below both:** *Watch an Ad — Earn 100 Credits*, with today's UTC quota. It's enabled only when the server says you're eligible.
  3. when a purchase or ad makes the balance sufficient, the paywall closes and you're back on the operation screen
  4. the operation is **never run automatically**: you confirm it again
- **Plan** tab:
  - status, renewal or end date, auto-renew, and a scheduled downgrade
  - subscribe, upgrade or downgrade; cancel or resume auto-renew; restore
  - **Mock provider test controls** (simulate renewal, expiry or refund). These are labelled test-only and are not App Store events.
- **Test-only mock outcome pickers:** purchases (Approved / Declined / Cancelled) and ads (Completed / Closed early / Failed to load).

## Apple StoreKit 2 (M3)

**Environment modes** (every test and evidence item is labelled with one of these):

| Label | What it is | Who signs the data | Status here |
|---|---|---|---|
| MOCK | `BILLING_PROVIDER=mock` (default): M1/M2 deterministic providers | nobody (test-controlled outcomes) | tested |
| MOCK-SIGNED FIXTURES | `BILLING_PROVIDER=apple`, `APPLE_ENVIRONMENT=Sandbox`, trusting a throwaway test CA generated per test run | test CA (not Apple) | tested (API/DB) |
| XCODE STOREKIT | Xcode local StoreKit testing with `ios/MonetaLabTests/MonetaLab.storekit` | Xcode's local certificate | tested (iOS StoreKitTest); server path needs the pinned cert |
| APPLE SANDBOX | Sandbox account on a signed build, server with Apple Root CA - G3 | Apple | verified on a physical iPhone (`docs/m3-verification.md` §8–§14) |
| TESTFLIGHT | uploaded build | Apple | build 0.1.0 (1) installed via internal TestFlight; acceptance in progress (§15) |

**Flow:** the app gets the user's `appAccountToken` from `GET /billing/apple/account`, calls `Product.purchase(options: [.appAccountToken(token)])`, and sends the verified result's JWS to `POST /billing/apple/transactions`. The server verifies the signature chain, bundle id, environment and product, binds the purchase chain to that user, fulfills idempotently, and answers `finishTransaction`. Only then does the app call `Transaction.finish()`. Unfinished transactions are re-delivered at sign-in, on foreground and from `Transaction.updates`. App Store Server Notifications V2 arrive at the public `POST /apple/notifications` (signature-verified, idempotent). `npm run apple:reconcile -- --user <uuid>` recovers missed notifications from the App Store Server API.

**Products** (App Store Connect ids, D-039; group levels confirmed on device; credits are decided by the server, prices by the App Store):

| Product id | Type | MonetaLab |
|---|---|---|
| `dev.monetalab.qa.credits.5000` / `.7000` / `.10000` | Consumable | CREDITS_S / M / L: 5,000 / 7,000 / 10,000 CONSUMABLE |
| `dev.monetalab.qa.sub.ultra.weekly` | Auto-renewable, group "MonetaLab Weekly", level 1 | ULTRA_WEEKLY: 12,000 SUBSCRIPTION per period |
| `dev.monetalab.qa.sub.premium.weekly` | level 2 | PREMIUM_WEEKLY: 6,000 |
| `dev.monetalab.qa.sub.basic.weekly` | level 3, 3-day free introductory offer | BASIC_WEEKLY: 3,000; trial 1,000 when Apple and the backend record agree (D-042) |

**Server configuration** (environment variables only; nothing secret is in Git):
```
BILLING_PROVIDER=apple
APPLE_ENVIRONMENT=Sandbox            # or Production (one per deployment; mismatches are refused) or Xcode (local only)
APPLE_BUNDLE_ID=dev.monetalab.qa.MonetaLab
APPLE_ROOT_CERTIFICATES=/secure/path/AppleRootCA-G3.cer   # download from https://www.apple.com/certificateauthority/
APPLE_APP_APPLE_ID=<numeric app id>  # required for Production
APPLE_ONLINE_CHECKS=true             # OCSP + current-date certificate checks (default)
APPLE_XCODE_CERTIFICATE=/path/StoreKitTestCertificate.cer  # Xcode mode only: Xcode > Editor > Save Public Certificate
# reconciliation CLI only:
APPLE_API_KEY_ID=...  APPLE_API_ISSUER_ID=...  APPLE_API_PRIVATE_KEY_PATH=/secure/path/AuthKey.p8
```

**Local StoreKit in Xcode (manual):** Edit Scheme → Run → Options → StoreKit Configuration → `MonetaLabTests/MonetaLab.storekit`. The prices in that file are **local test placeholders**, not proposed prices (PRD open decision #1). Local StoreKit data is signed by Xcode, not Apple: it is never proof of a real purchase.

**Test accounts:** none are stored anywhere in this repository. Sandbox testers are created by the owner in App Store Connect.

## Security notes for the local fixture
These are accepted for local QA only (D-S3-09, D-021) and are **not acceptable for a public or production deployment**:
- the development API has no login rate limiting and serves plain HTTP on localhost/LAN; the TestFlight-only profile `API_EXPOSURE=tunnel` adds rate limits and removes mock and ad routes (D-051);
- `POST /auth/register` returns 409 for an existing email (account enumeration);
- expired and revoked sessions aren't cleaned up;
- the mock subscription notification route exists only in mock mode; in Apple mode only signed App Store Server Notifications change state.
