# MonetaLab: a QA automation portfolio for mobile monetization

MonetaLab is a deliberately small product built to be **tested thoroughly**. It is a SwiftUI iOS app with a Node.js/TypeScript API on PostgreSQL that sells credits: consumable packs, weekly subscriptions with a free trial, and rewarded ads. It is verified at every layer:
- unit, integration and API tests;
- database invariants;
- iOS unit and UI tests;
- Xcode StoreKit tests;
- real-device runs against **Apple Sandbox**, the **App Store Server API**, **App Store Server Notifications V2** and **TestFlight**.

The aim is to show how money-like state can be tested so that it stays correct when Apple, the network or the user behaves unexpectedly: credits granted once, never early, never lost, and always auditable.

| | |
|---|---|
| **Milestones** | M1 (credits, wallet, mock purchases) and M2 (mock subscriptions, trial, rewarded ads) are merged. M3 (StoreKit 2, real Apple integration, TestFlight) is in Draft PR #4 |
| **CI** | GitHub Actions `api-db-regression` on every PR: typecheck, migrations on a fresh database, unit, integration and API tests |
| **Docs** | [`docs/development-guide.md`](docs/development-guide.md) (API, environments, run details) · [`docs/m1-verification.md`](docs/m1-verification.md) · [`docs/m2-verification.md`](docs/m2-verification.md) · [`docs/m3-verification.md`](docs/m3-verification.md) |
| **Decisions** | [`docs/decisions.md`](docs/decisions.md): approved decisions are kept separate from **proposed** ones that still need the owner's approval |

---

## What this project demonstrates
- **Risk-based test design** for financial state:
  - credits are granted exactly once;
  - an operation either spends across buckets atomically or not at all;
  - subscription credits expire on time and are never granted before their period starts.
- **Layered automation:** pure-logic unit tests, PostgreSQL integration tests on disposable databases, Playwright HTTP tests against real server processes, XCTest/StoreKitTest, and XCUITest against a real backend.
- **Oracles outside the code under test:** API tests assert against the database (ledger, balances, constraints), not just HTTP responses, and expected amounts come from the product requirements.
- **Idempotency, concurrency and ordering:** replays, concurrent deliveries, duplicate and out-of-order Apple notifications, early renewals, and restore are all tested.
- **Security testing:** forged, tampered and wrong-environment Apple signatures, ownership of purchases across accounts, route surfaces with no mock or admin backdoors, rate limiting, and forwarded-header spoofing.
- **Real external-system validation** with clearly labelled evidence: what ran against Apple versus what ran against test fixtures.
- **Defect investigation to the root cause**, including a reproduced Xcode signing defect and six follow-ups (F-M3-01..06) found with real Apple data.

---

## Testing architecture
```mermaid
flowchart LR
  subgraph Device["iPhone / Simulator"]
    App["SwiftUI app<br/>StoreKit 2"]
  end
  subgraph Apple["Apple (Sandbox / TestFlight)"]
    SK["App Store<br/>signed transactions"]
    ASN["Server Notifications V2"]
    API2["App Store Server API"]
  end
  subgraph Backend["Backend (Node.js + TypeScript)"]
    REST["REST API<br/>(mock or Apple billing)"]
    GW["Notification gateway<br/>(POST /apple/notifications only)"]
    SW["Scheduled-renewal sweeper"]
  end
  DB[("PostgreSQL<br/>ledger, balances, Apple records")]
  App -- "purchase (appAccountToken)" --> SK
  SK -- "signed JWS" --> App
  App -- "JWS over HTTPS" --> REST
  ASN -- "signed notifications over HTTPS" --> GW
  REST -- "reconciliation" --> API2
  REST --> DB
  GW --> DB
  SW --> DB

  U["Unit tests<br/>node:test"] -.-> REST
  I["Integration tests<br/>disposable databases"] -.-> DB
  P["Playwright API tests<br/>harness-owned servers"] -.-> REST
  X["XCTest / StoreKitTest / XCUITest"] -.-> App
  M["Manual real-device runs<br/>Sandbox + TestFlight"] -.-> Apple
```

**Verification layers** (counts from the latest local run of the M3 branch):

| Layer | Tooling | What it proves | Count |
|---|---|---|---|
| Backend unit | `node:test` | credit allocation, password hashing, tokens, subscription and Apple lifecycle decisions, Apple status mapping, JWS verification, rate limiting, the test-notification check | 162 |
| Backend integration | `node:test` + PostgreSQL (one throwaway database per run) | migrations, DB constraints and immutability triggers, ledger integrity (balance = SUM(ledger)), concurrency, purchase-ownership binding, reconciliation, notification gateway, scheduled renewals, the TestFlight exposure profile | 136 |
| API | Playwright (HTTP only) against real server processes started by the harness: mock billing, a controlled business clock, and Apple mode trusting a test CA generated per run | the PRD acceptance rules over HTTP, with database oracles; forged, tampered and replayed Apple data; route surfaces | 171 |
| iOS unit | XCTest with scripted fakes, plus StoreKitTest sessions on a local `.storekit` file | finish-after-server-acceptance, deferral and retry, restore, product loading, paywall and Plan-tab behaviour, purchase messages | 70 (69 passed, 1 skipped: Ask to Buy, documented) |
| iOS UI | XCUITest on the simulator against a real backend on a disposable database | register → paywall → purchase/ad → explicit confirmation → sign out | 3 |
| CI | GitHub Actions (`api-db-regression`) | typecheck, migrations on a fresh database, unit, integration and API tests; JUnit and an HTML report as artifacts | every PR |
| Manual, real Apple | physical iPhone, Apple Sandbox, App Store Server API, Notifications V2, TestFlight | the system works with Apple's real signed data and delivery behaviour | see below |

Test names carry a category (`[BR]` business rule, `[INT]` integration, `[NEG]` negative/edge case) and the PRD acceptance ID. Key rules were also **mutation-checked**: a deliberate defect was injected to confirm a test fails, then reverted. Examples are listed in `docs/m3-verification.md`.

---

## Real Apple and device evidence (manual, separate from automation)
These runs used real Apple-signed data on a physical iPhone. Every item has database and log evidence in `docs/m3-verification.md`. Raw evidence stays outside the repository.

| Area | Result |
|---|---|
| Sandbox purchases | consumable packs, Basic free trial → paid conversion → expiry; plan changes Basic → Premium → Ultra (immediate upgrades) and Ultra → Premium → Basic (at renewal); cancellation; Restore Purchases |
| App Store Server API reconciliation | 10 missed renewals imported, with nothing granted for periods that had already ended; a second run changed nothing; fetches once per Apple account (F-M3-01) |
| Notifications V2 | real `SUBSCRIBED`, `DID_CHANGE_RENEWAL_PREF` (upgrade/downgrade), `DID_CHANGE_RENEWAL_STATUS`, `DID_RENEW`, `EXPIRED`, `ONE_TIME_CHARGE` and TEST notifications, all signed version 2.0 and verified, through an isolated HTTPS gateway |
| Early renewals (F-M3-04) | with the app closed: 11 real renewals, 10 of them signed **before** their period began. Each was scheduled, then granted exactly once 7–8 seconds after the start by the background sweeper. 12 periods, 0 double grants, 0 early credits |
| TestFlight build 0.1.0 (1) | signed, validated, uploaded and installed through an internal group. **Passed:** install and sign-in over HTTPS, Release paywall (App Store prices, no test controls), Sandbox consumable purchase, free-trial subscription, security checks through the public tunnels, ledger integrity baseline. **Pending:** trial conversion with the app closed, cancellation/expiry, Restore, final integrity |

---

## Defects found and fixed during M3
| ID | Found by | Defect | Root cause | Status |
|---|---|---|---|---|
| F-M3-01 | real reconciliation | each transaction was processed once per purchase chain (60 times for 15 transactions) | Apple's history covers the whole customer, not one chain | fixed, verified on Sandbox |
| F-M3-02 / 03 | real reconciliation | the subscription stayed `ACTIVE` after Apple reported it expired; Apple's renewal intent was dropped | Apple's status and renewal intent weren't applied for ended periods | fixed (four separate state facts, D-049), verified on Sandbox |
| F-M3-04 | real notifications | every `DID_RENEW` was refused with 409 because it arrived **before** its period | the assumption "renewals arrive at or after their start" was wrong | fixed (scheduled renewals + sweeper, no clock tolerance), verified with 11 real renewals |
| F-M3-05 | real Restore | app-submission audit rows couldn't be traced to transactions | only a hash was stored | fixed (verified transaction IDs stored), seen in TestFlight |
| F-M3-06 | TestFlight | the first purchase said "Already added." | Apple's notification fulfilled the purchase before the app; the message ignored that context | fixed in code with tests; needs a future build |
| Xcode signing | TestFlight validation | "Code failed to satisfy specified code requirement(s)" | Xcode's cloud-signing path passes a requirement through `NSTask`, which converts the certificate name with non-ASCII letters to a different Unicode form | reproduced; avoided with a local distribution certificate; report to Apple drafted |

---

## How it works (business rules under test)
- **The backend is the system of record.** The app never computes or grants credits.
- **Four credit buckets** are spent in a fixed order: SUBSCRIPTION → CONSUMABLE → REWARD → PROMOTIONAL. Insufficient total credit rejects the whole operation (`402`) without debiting anything.
- **Integrity in the database:** an append-only ledger whose balance always equals the sum of its entries, non-negative balances, immutable purchases and operations, and one funded trial per user.
- **Idempotency:** every mutation carries an idempotency key; Apple transactions are keyed by environment and transaction ID; notifications by `notificationUUID`.
- **Apple mode** (`BILLING_PROVIDER=apple`):
  - Apple-signed JWS is verified with Apple's library (certificate chain, bundle, environment).
  - Each purchase chain is permanently bound to one account through `appAccountToken`.
  - The app finishes a transaction only after the server accepts it.
  - Notifications are verified before any write.
  - A renewal delivered early is scheduled and granted only when its period starts.
- **Business time comes from the server clock**, never the device.

---

## Run it
**Prerequisites:**
- Node.js 24 (`.nvmrc`) and Docker (for PostgreSQL 16).
- For iOS, a recent Xcode. Verified with Xcode 27.2, iPhone 17 simulator on iOS 27.2. iOS 18.3 was run for M2 but not re-run for M3.

```bash
cd backend
npm ci
npm run db:up         # PostgreSQL in Docker, bound to localhost
npm run db:migrate    # migrations 001-006 (additive)
npm start             # API on http://127.0.0.1:3000, mock billing by default
```

**Backend tests.** None need Apple credentials: the Apple-mode tests generate their own test certificate authority.

| Command (in `backend/`) | Runs |
|---|---|
| `npm run typecheck` | strict TypeScript |
| `npm run test:unit` | unit tests |
| `npm run test:integration` | PostgreSQL integration tests (needs `npm run db:up`); each run uses a throwaway database |
| `npm run test:api` | Playwright API tests. The harness starts its own servers on free ports and disposable databases |
| `npm run test:*:ci` | the same, plus JUnit XML and the Playwright HTML report in `test-results/` |

Tests never modify the development database or the Docker volume.

**iOS tests:**
```bash
# Unit + StoreKitTest (no backend needed)
xcodebuild -project ios/MonetaLab.xcodeproj -scheme MonetaLab \
  -destination 'platform=iOS Simulator,name=iPhone 17' -only-testing:MonetaLabTests test

# UI journeys against a real backend on a disposable database
cd backend && npm run e2e:server            # prints E2E_API_BASE_URL; Ctrl-C cleans up
TEST_RUNNER_MONETALAB_API_BASE_URL=<that URL> xcodebuild -project ios/MonetaLab.xcodeproj \
  -scheme MonetaLab -destination 'platform=iOS Simulator,name=iPhone 17' test
```
On iOS 26 and later, each UI journey also dismisses the system "Save Password?" prompt, which adds up to 90 s per journey (`docs/m2-verification.md` §4).

**Real Apple runs** (owner-controlled; need an Apple Developer account, App Store Connect products, a Sandbox tester and a temporary HTTPS tunnel):
- [`docs/m3-apple-setup.md`](docs/m3-apple-setup.md) covers App Store Connect setup, the isolated notification gateway (`npm run notifications:start`), the test-notification check (`npm run apple:test-notification`), reconciliation (`npm run apple:reconcile`), the TestFlight-only API profile (`API_EXPOSURE=tunnel`: Apple billing only, no mock or ad routes, rate-limited), the TestFlight preflight (`ios/scripts/testflight-preflight.sh`), and lessons learned.
- Credentials and certificates are read from paths outside the repository and are never committed.

---

## How this project was built (AI-assisted, human-directed)
MonetaLab was built with **Claude Code** (Anthropic) as the implementation assistant, under the working rules in [`CLAUDE.md`](CLAUDE.md).

| The project owner (QA engineer) | The AI assistant |
|---|---|
| Wrote the product requirements and acceptance criteria ([`product-requirements.md`](product-requirements.md)) and decided the milestone scope | Proposed designs and wrote most of the application, test and documentation code |
| Approved each step that touched real systems: database migrations, App Store Connect, certificates, tunnels, uploads, commits | Ran the automated suites and reported actual results, including failures |
| Set up App Store Connect, the Sandbox tester and TestFlight, and ran every real-device test on the iPhone | Collected backend evidence during real-device runs and diagnosed failures down to their root cause |
| Reviewed evidence, chose which defects to fix and which product questions stay open | Recorded decisions as **proposed** until the owner approved them |

**Working rules** enforced in `CLAUDE.md`:
- no test is claimed as passing without being run;
- unverified items are labelled `NOT VERIFIED` or `BLOCKED`;
- mock behaviour is never presented as real Apple behaviour;
- no secrets go in Git.

MonetaLab uses an AI-assisted implementation workflow with human-directed QA engineering. AI tools supported implementation, test generation, debugging, and documentation, while the project owner defined acceptance criteria, directed test strategy, evaluated failures, verified real-device behavior, and made release decisions based on independent evidence.

---

## Known limitations and open questions
- **Local QA fixture, not a production service.**
  - The temporary HTTPS tunnels and the TestFlight API profile exist for QA sessions only.
  - Rate limiting is in-memory and per process.
  - The main development API has no login rate limiting and serves plain HTTP on localhost or the LAN.
- **Not verified:**
  - iOS 18.3 for M3;
  - a simulator UI journey through StoreKit's purchase sheet;
  - Ask to Buy in StoreKitTest (the sheet can't be suppressed).
- **Open product decisions** (documented, not assumed):
  - clawback for consumable refunds (PRD #2);
  - grace period and billing retry (PRD #6);
  - claiming purchases across accounts (PRD #7);
  - Sandbox purchases during App Review (D-048);
  - `REFUND_REVERSED`.
- The app icon is a placeholder.
- Rewarded ads remain a mock provider. There is no ad network, external analytics SDK or AI processing in the app.

---

## Repository layout
```
backend/   src/ (auth, credits, billing incl. billing/apple, subscriptions, ads, analytics, db, http),
           migrations/ (001-006), tests/ (unit, integration, api, support)
ios/       MonetaLab/ (app; Billing/ = StoreKit 2), MonetaLabTests/ (incl. MonetaLab.storekit), MonetaLabUITests/,
           Config/ (Info.plist, Debug/Release xcconfig + git-ignored local overrides), scripts/ (TestFlight preflight)
docs/      verification reports (m1, m2, m3), decision log, Apple setup checklist, plans
.github/   workflows/api-regression.yml
```
