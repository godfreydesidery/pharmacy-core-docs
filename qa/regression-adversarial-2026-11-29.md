# Pharmacy Core: full regression, adversarial review and penetration test, 29 Nov 2026

## Fix status (kept current)

**29 Nov 2026 (evening) — 30 of the 37 findings fixed and shipped on branch `qa-fixes-2026-11-29`; QA-OPS-5 and QA-WORLD-3 partly; the world and chaos fixes (QA-WORLD-1, 2, 4, 5) and the Terraform logging (QA-INFRA-1) deferred by the owner ("wind up"). One Low finding added: QA-OPS-6 (a closed SSE stream logged as an ERROR, [api #90](https://github.com/godfreydesidery/pharmacy-core-api/issues/90)), deferred.** Pull requests: api [#PR_API](https://github.com/godfreydesidery/pharmacy-core-api/pull/PR_API), web [#PR_WEB](https://github.com/godfreydesidery/pharmacy-core-web/pull/PR_WEB), docs [#PR_DOCS](https://github.com/godfreydesidery/pharmacy-core-docs/pull/PR_DOCS) (they deploy together). Owner's decisions of 29 Nov applied: a batch is not sold on its expiry date; an approval covers only its request; cashiers do not see cost. Fails-without-fix: all 20 API regression tests and the 3 new web specs were run against main's code and failed.

| ID | Status | Fix | Guarding test (fails without the fix) |
|---|---|---|---|
| QA-APPR-1 | fixed | approval bound to action, reference, branch, requester, amount ≤ approved; DEEP_DISCOUNT bound to the sale's idempotency key | `QaRegressionTest.approvalIsBoundToItsRequest`, `ControlsSalesTest.deepDiscount` |
| QA-AUTH-3 | fixed | approver check outside the read-only transaction (failures now persist); 3 wrong tries per requester in 15 min → 423 | `QaRegressionTest.approvalGuessesAreLimited` |
| QA-AUTH-6 | fixed | `POST /auth/activity` out of the sign-in budget | `QaRegressionLimitsTest.activityPingsDoNotUseTheSignInBudget` |
| QA-POS-1 | fixed | one checkout at a time while its confirmation is open; confirm dialogs with a key are not queued twice | web `pos.page.spec` "a double click…", `confirm.spec` "answers no at once…" |
| QA-WORLD-5 | deferred | Deferred on 29 Nov 2026 (owner: wind up). Fixes written (16-character chaos password, two-root erasure, owner-approved late opening stock, retention checked against the clamped clock, exports through the job) but not run; kept as a patch in the QA register | — |
| QA-SALES-1 | fixed | `accept-float-as-int: false` | `QaRegressionTest.fractionalQuantityIsRefused` |
| QA-FIN-2 | fixed | void needs a reason and a VOUCHER_VOID approval; Dr 2300 / Cr 4200 Forfeited Vouchers | `QaRegressionTest.voucherVoidIsControlledAndBooked` |
| QA-PRIV-1 | fixed | export masks voucher codes | `QaRegressionTest.exportMasksVoucherCodes` |
| QA-AUTH-1 | fixed | approver's TOTP code required when they have one | `QaRegressionTest.approverGivesTheirSecondFactor` |
| QA-AUTH-2 | fixed | step-up on 52 admin and root writes | `QaRegressionTest.adminChangesNeedARecentSignIn` |
| QA-AUTH-4 | fixed | lock per (account, client address) + 50-failure account ceiling; unlock clears both | `QaRegressionTest.lockIsPerClientAddress` |
| QA-AUTH-5 | fixed | `inventory.cost` permission (V26 backfill), cost fields left out of every answer and export without it, hidden in the web | `QaRegressionTest.cashiersDoNotSeeCost`, web `products.cost.spec` |
| QA-PLAT-1 | fixed | TENANT_SUSPENDED/REACTIVATED/CLOSED/REOPENED/LEGAL_HOLD_* in both trails; platform reads and heartbeats no longer ROOT_REQUEST | `QaRegressionTest.rootActionsAreAudited` |
| QA-PERF-2 | fixed | root export is a background job with a link; synchronous GETs removed | `QaRegressionTest.rootExportIsABackgroundJob`, web `pharmacy-export.spec` |
| QA-PERF-3 | fixed | stock levels, message log and inbox out of the automatic audit (8 → about 3 rows per sale on the world's data) | `QaRegressionTest.aSaleWritesFewAuditRows` |
| QA-API-1 | fixed | `Allow` on 405 | `QaRegressionTest.allowHeaderAndHsts` |
| QA-FIN-3 | fixed | TIN and VRN required when VAT-registered; printed on the receipt | `QaRegressionTest.vatRegistrationNeedsTinAndVrn`, web `receipt.component.spec` |
| QA-OPS-4 | fixed | another PostgreSQL major's data directory refused with guidance; runbook and world README | `LocalDatabaseVersionTest` |
| QA-OPS-5 | partly | HSTS and no-store on API responses; removing the API's public Railway domain is the owner's (dashboard) | `QaRegressionTest.allowHeaderAndHsts` |
| QA-TEST-1 | fixed | e2e seeds its own pharmacy, picker selectors, workspace by name; layout spec added | e2e run (§ re-verification) |
| QA-BILL-1 | fixed | future `asOf` refused (test profile may opt in) | `QaRegressionLimitsTest.subscriptionRunsAndPaymentsAreChecked` |
| QA-BILL-2 | fixed | amount required, not dated after today | same |
| QA-BILL-3 | fixed | overpayment refused (`payment_over`) | same |
| QA-FILES-1 | fixed | 413 `file_too_large`; numeric overflow / too long → 422 `value_out_of_range` | `QaRegressionLimitsTest.uploadOverTheLimitIs413`, `QaRegressionTest.uploadsAreChecked` |
| QA-FILES-2 | fixed | magic bytes checked for PNG, JPEG, WebP, PDF (415 `content_mismatch`) | `QaRegressionTest.uploadsAreChecked` |
| QA-SALES-2 | fixed | payment amounts with more decimals than the currency refused | `QaRegressionTest.paymentPrecisionIsChecked` |
| QA-UI-1 | fixed | money wraps, one KPI per row under 480 px | e2e `layout.spec` |
| QA-WORLD-1 | deferred | Deferred (owner: wind up). Exact cent checks, one receivables formula, in-transit at batch cost written, not run | — |
| QA-WORLD-2 | deferred | Deferred (owner: wind up). Vouchers/2300, daily balances, unposted documents and VAT checks written, not run; till cash, controlled register, platform revenue not started | — |
| QA-API-2 | fixed | `contracts/routes.md` generated from `openapi.json` (381 operations), CI check; api-v1.md §26 | `node contracts/generate-routes.mjs --check` |
| QA-A11Y-1 | fixed | user chip collapses to the avatar under 480 px | e2e `layout.spec` |
| QA-WORLD-3 | partly | API side shipped: `pharmacy.notifications.smtp.plaintext-hosts` (local/sim only). The world launcher change is deferred | `SmtpRulesTest.plaintextCatcher` |
| QA-PERF-1 | fixed, not re-measured | stat cards and loading lists keep their height; CLS not re-measured (deferred) | — |
| QA-WORLD-4 | deferred | Deferred (owner: wind up). Baseline check and red-run exit written, not run; not traced | — |
| QA-A11Y-2 | fixed | 24 px chip and row targets | e2e `layout.spec` |
| QA-INFRA-1 | deferred | Deferred (owner: wind up). Written and validated (terraform validate x3, TFLint 0) on pharmacy-core-infra branch `qa-fixes-2026-11-29` (d779b2e), not merged | — |
| QA-I18N-1 | fixed | `pricing.priceSaved`; i18n-check fails on a key defined twice (6 more duplicates fixed) | `npm run i18n:check` |


**Verdict: NO-GO for main as it stands.** Main (api 38bec99, web d547f57, docs ac9a4b4) builds, passes every automated suite and holds tenant isolation, but four High product defects are open: one approval can be reused for another sale or branch, the approval box lets staff guess a manager's password without limit, the app's own activity pings use up the sign-in budget of tills that share an internet line, and a double click at the till can record the same sale twice. Main is already live on Railway (deployed 24 Nov), so these four should be fixed before more pharmacies are signed. The simulation's chaos suite also no longer runs against main (one High test-tooling finding).

| | Critical | High | Medium | Low | Total |
|---|---|---|---|---|---|
| pharmacy-core-api | 0 | 3 | 13 | 7 | 23 |
| pharmacy-core-web | 0 | 1 | 3 | 3 | 7 |
| pharmacy-core-docs (incl. [world], [infra]) | 0 | 1 | 4 | 2 | 7 |
| **All** | **0** | **5** | **20** | **12** | **37** |

GitHub issues: one per finding (37) plus a tracking issue per repo, label `qa-2026-11-29`: tracking issues [api #89](https://github.com/godfreydesidery/pharmacy-core-api/issues/89), [web #70](https://github.com/godfreydesidery/pharmacy-core-web/issues/70), [docs #27](https://github.com/godfreydesidery/pharmacy-core-docs/issues/27). The High ones: QA-APPR-1 [api #66](https://github.com/godfreydesidery/pharmacy-core-api/issues/66), QA-AUTH-3 [api #67](https://github.com/godfreydesidery/pharmacy-core-api/issues/67), QA-AUTH-6 [api #68](https://github.com/godfreydesidery/pharmacy-core-api/issues/68), QA-POS-1 [web #63](https://github.com/godfreydesidery/pharmacy-core-web/issues/63), QA-WORLD-5 [docs #20](https://github.com/godfreydesidery/pharmacy-core-docs/issues/20). Every finding's link: `D:\My_Works\PHARM\.claude\agent-memory\zakaria\runs\2026-11-29\issue-map.json`.

## 0. What was tested, where

- **Builds and suites:** worktrees `wt-qa-api` (38bec99) and `wt-qa-web` (d547f57), detached on main; JDK 21, Maven 3.9.11, Node 26.13.1.
- **Migrations rehearsed twice:** against the QA copy (already at main: 0 pending) and **against the simulated world's real database** (50 pharmacies, 8.2 GB, last migrated on 22 Nov): 79 migrations applied. A second time on a copy of it before the load tests.
- **Visual drive:** one headed Chromium window per section (slowMo 300–450 ms, captions, highlight, video) against the **production build** served by `serve-prod.mjs` on 4300, API on the QA copy (Dawa Bora DAWA, TZS, Kariakoo/Arusha). Videos: `C:\Users\Godfrey\AppData\Local\Temp\claude\9665deaaa9203161\a5e1e6bd-28c0-49c2-a18e-ba752f65e4ec\scratchpad\qa\E\video\` (d1-tour, d2-till, d3-platform, d3b-platform, d4-responsive, d5-attacks, d6-repro, d7-billing, world-day, world-week, world-chaos, world-report, perf, vitals). Screenshots: `…\qa\E\shots\` and `…\qa\E\responsive\`.
- **API probes and pentest:** a second QA copy (8085); billing and time edges on a third copy with the simulated clock (8095, profiles local,sim).
- **World and chaos:** the world's own database on main's jar (8090), a day played slowly for UZIMA, a week for UZIMA and NEEMA, the chaos suite, the world report.
- **Performance:** a copy of the world database (8.2 GB), API on 8092 and 8093, load generated locally. Nothing ran against Railway except about 25 unauthenticated read requests.
- **Not changed:** no product code, no commits, no pushes, no deploys. One one-line local change in pharmacy-world (`CHAOS_PASSWORD`, to rerun chaos) was reverted afterwards.

## 1. Results per layer

| Layer | Result | Counts and timings |
|---|---|---|
| API `mvn -B verify` (all modules, Spotless) | PASS | 574 tests, 0 failed, 0 skipped; 7 min 37 s |
| Architecture tests | PASS | CodeRulesTest 8, MigrationSafetyTest 9 (no new allowlist), ModuleStructureTest 3, RowLevelSecurityTest 3 |
| Web gates | PASS | format:check 16 s; i18n:check (4,065 EN = 4,065 SW keys, 406 API reasons, 0 missing); lint:dialogs; a11y:contrast; a11y:labels (0 unlinked); tsc app + spec; npm audit --omit=dev 0 vulnerabilities; vitest 60 files / 319 tests (37 s); a11y:axe 7 tests; ng build 71 s (budget warning: pos.page.scss 11.6 kB > 8 kB) |
| e2e (`e2e/`, headless, production build) | 6 pass / 8 fail | failures are stale selectors and test data (QA-TEST-1) and 3 x 429 from QA-AUTH-6; none is a new product defect by itself |
| QA harness specs (`docs/.qa/specs`, 62 specs) | NOT RUN | replaced by the scripted visual drive below; the per-address sign-in throttle (QA-AUTH-6) makes long sign-in-heavy runs from one machine unreliable |
| Infra | PASS with findings | terraform 1.13.4 fmt + validate (bootstrap, staging, prod); TFLint 1 warning; Checkov 429 passed / 47 failed; Trivy config 23 before triage (QA-INFRA-1) |
| World typecheck | PASS | `tsc --noEmit` 6 s |
| CI on main | PASS | api `ci` success on 38bec99; web `ci` success on d547f57 (deploy jobs skipped: AWS not set) |
| Migration rehearsal | PASS | see §2 |
| Visual drive (tenant) | PASS with defects | 68 tenant routes load without console or API errors as the owner; till, returns with approval, attacks: §5 |
| Visual drive (platform) | PASS with defects | 12 platform routes; SEED pharmacy created; 4 suspension kinds; legal hold; closure; export; two-root hold lift; erase refused |
| Responsive | FAIL (2 defects) | 7 sizes x 10 screens; reflow at 320 px fails; phone report KPIs truncated |
| Authorization matrix | PASS | 378 of 381 operations x anonymous / other pharmacy's admin / cashier without the permission / cashier at another branch / tenant admin on platform routes: **0 violations, 0 5xx** (3 sign-out style routes left out) |
| Business-logic probes | FAIL (defects) | about 70 cases: §4 and the edge-case matrix (§6) |
| Penetration test | FAIL (2 High) | §9 |
| Billing lifecycle (sim clock) | PASS with defects | API: invoice at day −7, reminders −3/−1, past due +1, suspended +8 (not +7), read-only, reactivated on payment; 3 defects. On screen (d7-billing, a new SEED Starter pharmacy): invoice SUB-000004 at day −7 in the root panel, the owner's "Your subscription is unpaid. Pay by …" banner at +1, suspension at +8, root records M-Pesa payment → ACTIVE. The "Overdue" seen on the owner's dashboard at day −7 is the customer-receivables card (TZS 0.00), not the subscription: not a defect. |
| World | PASS except one old drift | 98 days, 994 nightly checks: 7 of 8 checks never failed; inventory-matches-stock fails since 19 Jan (QA-WORLD-4) and did not grow on main |
| Chaos | 7 held, 8 broke (harness) | §8 |
| Performance | PASS | SLOs met at peak and at 683 req/s; no breaking point found within the generator's budget: §7 |

## 2. Migration rehearsal

**Rehearsed against the QA copy:** main's jar on `qa-main` validated 186 migrations in 17 schemas, applied none (the copy was already at main), started in 19.0 s.

**Rehearsed against the world's database (real multi-tenant data, 50 pharmacies, 8.2 GB, last on 22 Nov code):** 79 migrations applied in about 23 s, then "Started PharmacyApplication in 38.95 seconds". Per schema (count, new version, time): platform 7 → v12 0.07 s; audit 3 → v8 2.31 s; tenancy 5 → v18 0.03 s; access 11 → v24 0.11 s; catalogue 7 → v16 0.06 s; partners 4 → v10 0.04 s; inventory 7 → v14 1.59 s; purchasing 5 → v11 0.02 s; **sales 14 → v24 9.69 s**; **finance 6 → v12 6.09 s**; reporting 2 → v4 0.23 s; integrations 2 → v6 0.00 s; notifications 2 → v6 0.22 s; files 2 → v4 0.01 s; receivables 1 → v3 0.06 s; insurance 1 → v3 0.70 s. A second run on the copy took sales 14.2 s, finance 8.9 s, start 60 s. After the backfill, the daily-balances read model equals the journal for every pharmacy and account (0 differing rows, SQL on the copy). Version gaps (platform 10, access 22, partners 9, purchasing 10, sales 20/22, finance 10) are numbers never used, not failures.

Railway: main is already deployed there, so there were no new migrations to count. Railway's `/livez` and `/readyz` answered 200 (29 Nov 14:03 UTC).

## 3. Findings

Run ids in brackets; full records in `runs/2026-11-29/findings.jsonl`. Severity per the QA lead's definitions. "Prev." is the 23 Nov review id.

### High

| ID | Finding | Where | Prev. |
|---|---|---|---|
| QA-APPR-1 | A manager's approval is not tied to the sale or branch it was given for: a REFUND approval for sale A refunded sale B, and an approval asked at Arusha was used at Kariakoo (both 201) [S2-1] | `platform/.../approval/Approvals.java:113-126` | new |
| QA-AUTH-3 | The approval box lets any signed-in staff member guess a manager's password without limit: 120 wrong owner passwords in 4.5 s, all 422, never 423/429; the right one still worked after the owner's sign-in was locked [S1-3] | `modules/access/.../ApproversImpl.java:56-75` | new |
| QA-AUTH-6 | The app's activity pings (every tab, every 30 s and each page load) count against the 20-per-minute per-address sign-in budget: two tabs behind one address got 22 x 429, and a third person's sign-in was refused. It also broke this run's phone pass and 3 e2e tests [S4-6] | `delivery/.../edge/EdgeFilter.java:400-421`; web `core/session/idle.ts:21` | new |
| QA-POS-1 | Double-clicking Complete sale queues a second confirm; accepting it after the receipt records the same cart again as a new sale (DAWA-KKO-000044/45 and 47/48, reproduced twice) [E-2] | web `features/pos/pos.page.ts:1938-2034` | partial WEB-2 |
| QA-WORLD-5 | [world] The chaos suite does not run against main: 12 of 15 scenarios stop at setup (15-character password rule), erasure needs two roots, retention clamps to the DB clock [W-5] | `pharmacy-world/src/chaos/*` | new |

### Medium

| ID | Finding | Prev. |
|---|---|---|
| QA-SALES-1 | Quantity 1.5 accepted at checkout and truncated to 1 (Jackson float→int) | new |
| QA-FIN-2 | Voiding a voucher posts nothing (2300 unchanged), needs no approval or reason, has no branch filter | new |
| QA-PRIV-1 | The tenant export ZIP holds full voucher codes (bearer value) | partial ISO-3 |
| QA-AUTH-1 | The approver proves only a password, never their second factor (likely) | new |
| QA-AUTH-2 | High-impact admin and root actions need no re-authentication; step-up covers only 9 personal routes | partial AUTH-1 |
| QA-AUTH-4 | 5 wrong passwords from any address lock a staff account for 15 min, even from another address; owners cannot unlock personal accounts | still-open AUTH-14 |
| QA-AUTH-5 | Cashiers read cost prices and stock cost value | new |
| QA-BILL-1 | The lifecycle run takes any `asOf` date in production (2031 made a trial PAST_DUE) | new |
| QA-BILL-2 | A subscription payment with no amount, or dated 2099, settles the invoice | new |
| QA-BILL-3 | Overpaying an invoice 10x is accepted; the excess is not recorded | new |
| QA-PLAT-1 | Suspend/close/hold have no audit event of their own; the platform audit is flooded by heartbeat ROOT_REQUEST rows | partial FRD-19 |
| QA-UI-1 | Phone 390 px: report KPIs truncated ("TZS 40...") | new |
| QA-A11Y-1 | 320 px: every page scrolls sideways (top-bar user chip), WCAG 1.4.10 | new |
| QA-PERF-1 | CLS 0.586 on the phone product list; 0.12–0.20 on desktop lists and dashboard | new |
| QA-PERF-2 | Root's pharmacy export is synchronous: 271 s before the first byte for the largest pharmacy (likely) | partial INT-7 |
| QA-PERF-3 | 14 audit rows per sale: 6.2 M rows, 4.3 GB of an 8 GB world database | still-open PERF-7 |
| QA-WORLD-1 | [world] Invariant checks too lenient (TZS 1 tolerance, tautological ledger check) (likely) | new |
| QA-WORLD-2 | [world] No checks for vouchers, VAT, daily balances, till cash, controlled drugs, billing (likely) | new |
| QA-WORLD-3 | [world] `npm run up` fails on main: Mailpit port 1025 and no STARTTLS | new |
| QA-WORLD-4 | [world] Unexplained inventory gap since 19 Jan (UZIMA TZS 1,243,100); 467 failed checks not triaged | new |

### Low

| ID | Finding | Prev. |
|---|---|---|
| QA-API-1 | 405 without an `Allow` header (RFC 9110) | new |
| QA-FIN-3 | VAT-registered without TIN/VRN; receipts print none | partial STD-1 |
| QA-OPS-4 | Local PG 17 data dirs vs bundled PG 18.7 binaries (likely) | new |
| QA-OPS-5 | Railway API public domain still exposed, no HSTS on it | still-open OPS-12 |
| QA-TEST-1 | e2e suite stale (selectors, multi-pharmacy demo logins) | new |
| QA-FILES-1 | Oversize upload → 500 instead of 413; huge amounts → 409 | new |
| QA-FILES-2 | Upload content not checked against the declared type | new |
| QA-SALES-2 | 3-decimal TZS amounts rounded silently | partial STD-17 |
| QA-API-2 | Contract document omits about 160 of 381 routes (likely) | partial STD-9 |
| QA-A11Y-2 | 16x12 px "Remove USD" button; 19–20 px row links (WCAG 2.5.8) | partial A11Y-1 |
| QA-INFRA-1 | [infra] No VPC flow logs, ALB/WAF logging; internal HTTP hop | new |
| QA-I18N-1 | Recording a subscription payment toasts "Price saved": key `plans.saved` defined twice | new |

## 4. What held (evidence, not opinion)

- **Isolation:** 378 operations x 5 identities, 0 violations; pasting another branch's or pharmacy's sale URL → "No such sale"; signed file links refuse a changed tenant, expiry or type (403); chaos isolation probes all refused.
- **Money and stock:** server prices (client price ignored); discounts (cashier refused, >max needs DEEP_DISCOUNT, <0 and >100 refused); FX rate cap (±2%: 100,000 TZS/USD refused), foreign voucher refused; non-cash without channel declined, non-cash overpay refused; refunds only by the original method; return > sold refused; return window day 7 → REFUND, day 8 → LATE_RETURN; approval threshold exactly at the limit needs none, 0.01 over needs one; credit limit exact allowed, +0.01 refused; 3 parallel credit sales with room for 1 → 1; 4 tills buying the last 33 units → 1 sale, stock 0; idempotency (same key same body → same sale, other body → 422, 4 parallel → 1 sale; vouchers too); period lock refuses a dated expense; prescriptions 6 months ok, 6 months + 1 day, tomorrow and 1900 refused; expired batch receipt refused; uncertain checkout + "Check again" → exactly one sale.
- **Approvals:** self-approval refused (approver_is_requester), cashier and another pharmacy's admin refused, token replay refused.
- **Platform:** DISPUTE suspension sets a legal hold; UNPAID is read-only (read 200, write 403) and the owner can still reach the subscription page; erase refused under hold or alone; root cannot approve its own request; a root cannot deactivate itself.
- **Inputs:** SQL/LIKE/HTML in search harmless (≤5 ms), limit capped 1–100, sort ignored, 3,000-deep JSON 400, CSV formulas neutralised with `'`, XXE and billion laughs refused, 13 SSRF address forms refused for webhooks, CORS refused for foreign origins, clickjacking and CSRF pages could not act, no source maps, no repo files served.
- **Static analysis:** gitleaks over the full history of all five repos (156 + 150 + 28 + 5 + 21 commits): 1 test-fixture false positive. Semgrep: no true positives. npm audit 0. CI pinned by SHA, least privilege, no `pull_request_target`. AUTH-15 (grant only what you hold) fixed.

## 5. Visual drive and responsive

- Tenant tour: 68 routes, no console or API errors (a logo 404 in the first pass was the QA copy's empty file store, fixed and re-run).
- Till at 1366x768 as the cashier: quantity −5 removes the line; 99,999 clamped to 176 with a note; discount hidden from the cashier; admin URLs redirect to the dashboard; double click without the second OK → one sale; return wizard with approval, self-approval refused, wrong password refused, owner approves → SRN-KKO-000006; Swahili walk: only "Cash" left in English on the till. Leaving mid-sale, session expiry mid-sale and branch switch with a cart did not complete in the drive (selector timeouts in the script, not product failures); the "uncertain checkout" network drop was completed in the attack section.
- Responsive (no horizontal scroll at 1920, 1366, 1024, 768, 390): drawer menu works on phones; picker drops down inside the viewport; rotation keeps the cart. Fails: 320 px reflow (QA-A11Y-1), report KPIs at 390 (QA-UI-1), small targets (QA-A11Y-2). Phone 360 px could not sign in (QA-AUTH-6) and was not measured.

## 6. Edge-case matrix

| Case | How | Result |
|---|---|---|
| Sale 23:59:58 vs 00:00:01 EAT | sim clock 20:59:58Z / 21:00:01Z, sales report and journal by day | correct day each (2027-01-30 / 01-31) |
| Return day 7 vs 8 (window 7) | sim clock | REFUND / LATE_RETURN — correct |
| Grace day 7 vs 8 | sim clock + lifecycle | active / suspended UNPAID — correct |
| Invoice exactly 7 days before renewal | sim clock | issued on day −7, not −8 — correct |
| Prescription 6 months, +1 day, future, 1900 | API | ok / refused / refused / refused |
| Batch expiring yesterday / today / tomorrow | receipt + sale | refused / sellable on its expiry day (owner to confirm) / sellable |
| Idle limit 4 / 5 / 60 / 61 | settings form | 4 and 61 refused with messages; 5 and 60 saved |
| Split 499.99 + 500 / 500 + 500.01 / 0.005 + 999.995 | API | short refused / accepted with 0.01 change / rounded silently (QA-SALES-2) |
| Pay 0.001 TZS | API | refused |
| Voucher spent exactly to 0, then 0.01 | API | ok / voucher_not_active |
| Credit at limit / +0.01 | API | allowed / refused |
| Approval at limit / limit − 0.01 | API | none needed / approval_required |
| Quantity 0, −3, 1.5, 2^31−1, "1e9" | API | refused, refused, **accepted as 1 (QA-SALES-1)**, insufficient_stock, 400 |
| Discount −50, 150, 100 (cashier), 60 (pharmacist) | API | refused / refused / not allowed / approval |
| Amount 1e400, 1e15, 1e20 | API | approval_required with a 400-digit echo / approval / 409 overflow (QA-FILES-1) |
| Name blank, 201 chars, emoji/RTL/HTML/O'Brien | UI + API | refused / refused / stored and shown as text |
| Phone 07…, 255…, 0712, +44…, 17 digits | UI | normalised / normalised / refused / accepted / refused |
| Search 1 char, %, _, ' | till picker | asks for 2; no wildcard behaviour |
| Upload 0 bytes / 30 MB / SVG / HTML as PNG | API | 422 / **500** / 415 / **accepted** |
| Two tills, last units | API, 4 parallel | 1 sale, stock 0 |
| Same idempotency key x4 parallel | API | one sale |
| Network drops after the server records the sale | UI (route abort) | uncertain message; "Check again" → one sale |
| Double click + second confirm | UI | **two sales (QA-POS-1)** |
| Orientation change mid-sale | UI tablet | cart kept |
| Browser clock wrong, role removed mid-session, tenant suspended mid-sale, file import variants (BOM, semicolons, 10,000 rows), username@CODE collisions, invitation twice/expired | — | **not tested** (time; owner asked to save time) |

## 7. Performance (local only, world copy)

Targets: reads/search p95 < 300 ms, checkout p95 < 800 ms, p99 < 2 s, 0 5xx, < 0.1 % errors at peak, export of the largest pharmacy completes without hurting others' p95 more than 2x. Generator: Node fetch on the same laptop (32 logical CPUs); its own CPU stayed under 60 % of one core.

| Profile | Load | Result |
|---|---|---|
| Baseline | 1 till, 2 min | search p50 25 / p95 52 ms; checkout p50 70 ms; dashboard 244 ms |
| Expected peak | 300 tills on 49 pharmacies, 1 sale/min + 10 searches, 5 min (16,128 requests, 44 req/s) | search p95 12 ms; checkout p50 16 / p95 38 / p99 63 ms; 0 5xx |
| Morning spike | 300 sign-ins in 60 s from branch addresses | p95 49 ms, all 201 |
| Stress | ramp 2→12 sales/min per till (to 683 req/s), 6 min, 138,020 requests | p95 13–19 ms throughout; checkout p95 ≤ 29 ms; 0 5xx; **no breaking point reached** (generator-limited) |
| Noisy neighbour | UZIMA 18 tills at 30 sales/min + 20 searches, 282 others at 1/min, 3 min | others' p95 7–21 ms; no 429 for anyone (the fair-share limit was never reached) |
| Two instances | peak split over 8092 + 8093, with UZIMA's export running | 0 5xx; checkout p95 31 ms; shared sign-in limiter confirmed across instances (423 after 20 failures in total) |
| Export | UZIMA async export during the two-instance peak | READY in 271 s, 95 MB, download 0.4 s |
| Endurance | 10-minute run at peak on two instances, **cut short at the owner's request to save time** | p95 15.7 → 15.3 ms; 0 5xx; old gen 92.4 → 93.2 %, no full GC; DB connections 48 → 48; event_publication +9,790, audit +13,726 rows |

A 10-minute endurance run cannot rule out slow leaks over hours or days; the world quarter and Railway's monitoring are the longer-term signal. Slow SQL during load: none over 300 ms except the export's audit pages (3–14 s each) and migrations at start. Front end (production build, CDP throttling): LCP desktop 4G 0.5–0.9 s (sign-in cold 1.8 s), phone 3G 2.2–3.0 s; CLS see QA-PERF-1; picker results 53 ms desktop / 167 ms phone; first load 229 KB transferred.

## 8. World and chaos

- **Day (UZIMA, paced 10 s per hour, watched):** 2027-03-01, 609 sales, TZS 3,890,808.
- **Week (UZIMA + NEEMA):** 2027-03-02 → 03-08, 4,767 sales; ledger balanced, stock = world, never negative, receivables, payables and sales report all clean every night; only inventory-matches-stock failed, at its old gap (QA-WORLD-4).
- **Quarter report:** 98 days, 50 pharmacies, 994 nightly checks; platform MRR TZS 6.55 M, 51 active, 39 trials, 1 past due, 1 suspended, invoiced 16.81 M, collected 14.90 M.
- **Chaos (second pass after the local password fix):** held — isolation; duplicates (20 identical sales → 1); last unit round 1 (15 tills → 1); noisy neighbour (neighbour p95 12/26 ms); API kill -9 (320/320 sales, no doubles, books balance); DB kill -9 (same, no events left open); webhook outage (20/20 delivered later); non-paying (PAST_DUE → SUSPENDED/UNPAID → read-only → export → paid → ACTIVE). Broke for harness reasons — last unit round 2 (late opening stock needs approval), provider outage and hang (SMTP port rules), dispute and both erasures (two-root approval), retention (DB clock vs simulated clock). Broke unexplained — export under load (legacy synchronous export, QA-PERF-2). Pages: `…\qa\W\chaos-pass2.html`.
- **The world as a QA tool:** seeded named random streams (repeatable); the payment simulator's outcomes are seeded; checks are lenient and incomplete (QA-WORLD-1/2); email is not exercised on main (QA-WORLD-3); its web watch runs the dev server from the main checkout (this run served the production build instead). Not done: a deliberate one-row corruption on a world copy to prove each check catches a break.

## 9. Penetration test

**Scope:** the owner's own system, locally on QA copies; Railway passive only (about 25 unauthenticated requests and one TLS handshake). **Tools:** own Node probes (`…\qa\P\*.mjs`), Playwright 1.65 / Chromium 1248, gitleaks 8.24.3, Semgrep 1.140.0, Trivy, Checkov 3.2.470, Terraform 1.13.4, TFLint 0.59.1, npm audit. **Not used:** OWASP ZAP (not installed; replaced by the route matrix and targeted payloads), sqlmap (no parameter showed SQL behaviour), ffuf (matrix covered it), Trivy on the Maven tree (Maven Central 429; CI's Trivy is green). CWE/CVSS 4.0 per security finding are in its GitHub issue body standard line; the two High security findings: QA-APPR-1 CWE-639, QA-AUTH-3 CWE-307.

**Threat model (STRIDE):** outsider (credential stuffing, lockout DoS, path tricks, files) → QA-AUTH-4, QA-AUTH-6; cashier (escalation, tampering, approval guessing, cost data) → QA-AUTH-3, QA-AUTH-5, QA-SALES-1; pharmacist/manager (approval reuse, voucher void) → QA-APPR-1, QA-FIN-2; owner (export secrets, no step-up) → QA-PRIV-1, QA-AUTH-2; other pharmacy → no path found; root and a stolen root session (no step-up, lifecycle date, payments, weak audit) → QA-AUTH-2, QA-BILL-1/2/3, QA-PLAT-1; CI/supply chain → pinned, no injection; AWS (planned) → QA-INFRA-1.

**WSTG v4.2:** INFO, CONF (02/04/05/06/07/08/12), IDNT 01–05, ATHN 01–10 (07/10 partly: TOTP brute-force not measured, no 2FA user on the copies), ATHZ 01–04, SESS 01–09 (bearer tokens: CSRF and fixation n/a), INPV 01/02/05/07/11/12/15/17/19, ERRH 01/02, CRYP 01–04 partly (TLS on Railway only by handshake; key rotation not re-tested), BUSL 01–09, CLNT 01–13 — done unless noted. APIT GraphQL n/a. Not done: DNS-rebinding race, HTTP smuggling beyond one CL+TE probe (Node fetch refused to send it), SSE cross-instance fan-out.

**Dismissed scanner results:** gitleaks 1 (test fixture in NotificationProvidersTest.java, d7ff204); Semgrep `formatted-sql-string` ModuleMigrations.java:176 and SingleRunner.java:251 (constants), `unencrypted-socket` PinnedPost.java:73 (TLS after the pinned connect), `angular-bypasssecuritytrust` notifications.page.ts:645 (sandboxed iframe), `dependabot-missing-cooldown` (hardening note); Checkov/Trivy: public ALB and port 80 (by design, redirect), HTTPS egress 0.0.0.0/0 (providers), CMK/replication/event-notification/EC2 checks (cost or n/a), backups bucket public-access block and versioning (present; counted resources confuse the check).

**Residual risks:** the High findings above; Railway still in US-East (owner decision, move pending); one root admin on Railway (QA-OPS-1 in the register).

## 10. Not tested, and why

- QA harness specs (62) — replaced by the visual drive; QA-AUTH-6 makes long sign-in-heavy runs unreliable.
- Edge cases marked "not tested" in §6 — the owner asked to save time.
- Endurance beyond 10 minutes — owner's decision.
- ZAP active scan — not installed; equivalent route-by-route checks done by hand.
- Railway authenticated checks and SQL counts — not needed (no new migrations since the 24 Nov deploy); kept passive.
- The world watcher's day/week videos are partial (the windows were closed when their runs ended early).

## 11. Owner decisions needed

1. **Expiry day:** may a batch be sold on its expiry date (today it is)? Recommendation: refuse sales on the expiry date for medicines.
2. **Approval binding:** confirm an approval should cover only the document it was given for (recommendation: yes; QA-APPR-1).
3. **Cost visibility:** should cashiers see cost prices (recommendation: no; QA-AUTH-5)?
4. **World upkeep:** who fixes the world and chaos for main (QA-WORLD-3/5) before the next release gate relies on them?

## Appendix A. Coverage

- Web routes: all 68 tenant routes and 12 platform routes opened as the right role at 1920x1080 (tour) — every one exercised visually; sign-in and workspace at all sizes; forgot/reset/confirm/revert/cancel/accept/choose-password pages not opened (no mail flow in this run). Responsive (desktop 1920, 1366, tablet 1024/768, phone 390, 320): dashboard, POS, sales, stock, products, product form, pricing plans, settings, reports, subscription; phone 360 not measured.
- API: every one of the 381 OpenAPI operations is in the authorization matrix except sign-out, revoke-others and session delete; 69 are also called functionally by the probe scripts, and the visual drive calls the rest of the read routes behind the 80 pages. The per-operation table is `runs/2026-11-29/coverage-api.md`.
