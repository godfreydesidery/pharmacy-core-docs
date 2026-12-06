# Pharmacy Core: adversarial end-to-end test, 5 Dec 2026

**Verdict: NO-GO for main as it stands.** Main (api `0ee3ea7`, web `af5cd3a`) holds tenant and branch isolation, idempotency, the last-unit and voucher races, refunds by the original method and the Rx/controlled rules, and every 29 Nov High that was re-checked is fixed. But one Critical (seen once, not yet reproduced) and two High defects are open:

- **QA-FIN-7 (Critical, unconfirmed):** two quick changes of the standard VAT rate (18 -> 100 -> 18) left every STANDARD product at 100% while settings said 18%. Eight sales then booked TZS 63,000 of VAT instead of about 11,340.
- **QA-FIN-4 (High):** a manager of one branch can add debit notes to another branch's sales and goods receipts.
- **QA-AUTH-7 (High):** with a two-factor manager, every approval costs a failed attempt (the web sends the request without the code first). The till is locked after two approvals and the manager after five.

CI has also been red on api main since 30 Nov (QA-TEST-2, a timing-dependent job test).

## Fix status (keep current)

| ID | Issue | Severity | Status |
|---|---|---|---|
| QA-FIN-7 | [api #111](https://github.com/godfreydesidery/pharmacy-core-api/issues/111) | Critical (unconfirmed) | fixed on branch `fix-qa-2026-12-05` (69a3f42), retested 5 Dec evening; pending merge of api #113 |
| QA-FIN-4 | [api #100](https://github.com/godfreydesidery/pharmacy-core-api/issues/100) | High | fixed on branch `fix-qa-2026-12-05` (69a3f42), retested 5 Dec evening; pending merge of api #113 |
| QA-AUTH-7 | [api #101](https://github.com/godfreydesidery/pharmacy-core-api/issues/101) | High | fixed on branch `fix-qa-2026-12-05` (69a3f42), retested 5 Dec evening; pending merge of api #113 |
| QA-AUTH-8 | [api #102](https://github.com/godfreydesidery/pharmacy-core-api/issues/102) | Medium | open |
| QA-FIN-5 | [api #103](https://github.com/godfreydesidery/pharmacy-core-api/issues/103) | Medium | open |
| QA-FX-1 | [api #104](https://github.com/godfreydesidery/pharmacy-core-api/issues/104) | Medium | open |
| QA-SALES-3 | [api #105](https://github.com/godfreydesidery/pharmacy-core-api/issues/105) | Medium | open |
| QA-TEST-2 | [api #109](https://github.com/godfreydesidery/pharmacy-core-api/issues/109) | Medium | fix in api #112/#113, not retested by QA |
| QA-WEB-1 | [web #76](https://github.com/godfreydesidery/pharmacy-core-web/issues/76) | Medium | open |
| QA-AUTH-9 | [api #106](https://github.com/godfreydesidery/pharmacy-core-api/issues/106) | Low | open |
| QA-SALES-4 | [api #107](https://github.com/godfreydesidery/pharmacy-core-api/issues/107) | Low | open |
| QA-FIN-6 | [api #108](https://github.com/godfreydesidery/pharmacy-core-api/issues/108) | Low | open |
| QA-WEB-2 | [web #77](https://github.com/godfreydesidery/pharmacy-core-web/issues/77) | Low | open |

| | Critical | High | Medium | Low | Total |
|---|---|---|---|---|---|
| pharmacy-core-api | 1 | 2 | 5 | 3 | 11 |
| pharmacy-core-web | 0 | 0 | 1 | 1 | 2 |
| pharmacy-core-docs (world, infra) | 0 | 0 | 0 | 0 | 0 |
| **All** | **1** | **2** | **6** | **4** | **13** |

Tracking issues (label `qa-2026-12-05`): [api #110](https://github.com/godfreydesidery/pharmacy-core-api/issues/110) and [web #78](https://github.com/godfreydesidery/pharmacy-core-web/issues/78). No docs issue was filed because world and chaos were not run and no infra finding arose. QA-WEB-1 and QA-WEB-2 had been in the QA register since Batch 10 and are now filed. Evidence is in `D:\My_Works\PHARM\.claude\agent-memory\zakaria\runs\2026-12-05\`: probes.jsonl (176 probe records), the `p*.out` files, the `issue-*.md` files, and the `ui/` screenshots and log.

## 0. What was tested, where

- **Code:** main of api `0ee3ea7` (merge of #93) and web `af5cd3a` (merge of #74). Docs were at `ac9a4b4` locally and `2f45fb8` on origin. Nothing was modified, so no worktree was needed.
- **Database: a fresh local QA database built from empty.** Neither the demo DB `target/local-postgres` nor the usual QA copy `target/local-postgres-qa` was on disk.
  - Location: `pharmacy-core-api/application/pharmacy-core/target-qa1205/local-postgres-qa1205`.
  - Engine: embedded PostgreSQL 18.7 on port 54521.
  - Migrations: all 186 applied from empty in 21.5 s, then "Started".
  - Seed data: the local profile's root and AFYA demo tenant, plus two SEED pharmacies built by script through the API:
    - DAWAQ: TZS, branches Kariakoo and Arusha, owner, manager, pharmacist, cashier, and products including Rx, controlled and VAT-exempt ones.
    - OTHERQ: a second tenant for the isolation tests.
- **API:** the packaged `-exec` jar from our own build dir (`target-qa1205`), run with PropertiesLauncher and `loader.path` pointing at the embedded-postgres, commons and xz jars. Port 8086, profile `local`.
- **Web:** the production build served on 4300 (`serve:prod`), not the dev server. Node 26 portable. Headed Chromium with slowMo, the till at 1366x768.
- **Probes:** about 176 scripted API probes in Node, recorded in probes.jsonl:
  - 132 held.
  - 21 broke. Six of those were early or mis-sequenced runs, later redone and superseded; the rest became the findings above or the observations in §4.
  - 23 were information only.
  - Time-boxed waits: idle timeout (6.2 min) and step-up expiry (10.7 min).
- **Nothing ran against Railway or AWS.** No code was changed, nothing was committed, merged or deployed, and no real email or SMS was sent.

## 1. Results per area

| Area | Result | Notes |
|---|---|---|
| Money: sale, double-submit, idempotency | HOLD, with 1 Low | 8 parallel requests with one key create 1 sale; a different body gives 422; double click on Complete sale in the headed UI makes 1 sale (QA-POS-1 fixed). The same key replayed by another cashier at another branch returns that sale (QA-SALES-4). |
| Returns and refunds | HOLD | Over-return 422 `return_exceeds_sold`; 6 parallel full returns: 1 x 201, 5 x 409 `stale_version`; refund only by the original method; Rx and controlled lines quarantined, never back on the shelf. |
| Vouchers | HOLD, with 1 Medium | The double-spend race holds. A manager can choose code `AAAA`, and wrong codes at the till are never throttled (QA-SALES-3). |
| Currency (USD at the till) | HOLD, with 1 Medium | Client-sent rates must match the rate on record; change is given in TZS. A rate 400x the last one is accepted and applies at once (QA-FX-1). |
| Credit | HOLD | Credit-limit race: parallel credit sales do not exceed the limit. |
| VAT | **Critical (unconfirmed)** | QA-FIN-7: the reaction to a rate change applies the rate carried in the event, asynchronously and unordered. Seen once, with the order inversion visible in the outbox rows. 25 retries on OTHERQ (with and without concurrent sales) did not reproduce it. |
| Approvals | HOLD, with 1 High | Binding to action, reference, branch, requester and amount holds (QA-APPR-1 fixed). 3 wrong guesses give 423 (QA-AUTH-3 fixed). A 2FA approver's code is required (QA-AUTH-1 fixed), but each no-code first try counts as a strike (QA-AUTH-7). |
| Step-up | HOLD, with 1 Medium | Settings and webhooks need step-up after 10.7 min (QA-AUTH-2 fixed). The M-Pesa collection account does not (QA-AUTH-8). |
| Tenant and branch isolation | HOLD, with 1 High | 18 cross-tenant and cross-branch probes (I1-I18) gave no leak. Debit notes are tenant-scoped, not branch-scoped (QA-FIN-4). |
| Auth | HOLD, with 1 Low | Lockout is per address (QA-AUTH-4 fixed). 40 activity pings, then sign-in still 201 (QA-AUTH-6 fixed). Idle timeout gives 401 `session_idle`. TOTP enable, verify, replay protection and lock work. The 8-character rule applies with 2FA, and turning 2FA off with a short password is refused 409. The blocklist misses common long passwords (QA-AUTH-9). |
| Batch 10 | HOLD, with 1 High, 1 Medium, 1 Low and 2 web gaps | Shared-PC mode: the session is in sessionStorage and a second tab must sign in. Write-down bands and apportionment settings are validated; 4 parallel apportionment runs agree. The VAT report carries the apportionment fields. Supplier credit-note race and duplicate are refused. The till customer keeps only ticked consents (headed UI). Debit-note findings: QA-FIN-4, QA-FIN-5, QA-FIN-6. No web form for debit notes (QA-WEB-1); no 'No sale' button (QA-WEB-2). |
| Input abuse | HOLD | CSV exports escape `= + - @` with `'`; XLSX uses shared strings; oversize upload gives 413 (QA-FILES-1 fixed); HTML bytes declared as PNG give 415 `content_mismatch` and the upload link is single-use, 409 (QA-FILES-2 fixed); odd bodies give 4xx, no 5xx; 1.5 quantity gives 400 (QA-SALES-1 fixed); payment precision gives 422 (QA-SALES-2 fixed). |
| Concurrency | HOLD | Last unit with 6 tills: 1 sale; voucher, credit-limit, return and credit-note races all hold. |
| UI drive (headed, production build) | HOLD | Shared-PC settings, the till at 1366x768, double click, new customer at the till with consent. No console errors, no API 5xx. |
| API log | HOLD | No ERROR lines over the whole run. |
| CI on main | **FAIL** | api main red since 30 Nov on `JobRunsTest.scheduledJobsRecord` (QA-TEST-2); web CI green on `af5cd3a`. |

## 2. Re-verified as fixed (29 Nov findings)

QA-APPR-1, QA-AUTH-1, QA-AUTH-2 (settings and webhooks), QA-AUTH-3, QA-AUTH-4, QA-AUTH-6, QA-POS-1, QA-SALES-1, QA-SALES-2 (payments), QA-FILES-1 and QA-FILES-2 all hold on main. All four 29 Nov Highs that are product defects (QA-APPR-1, QA-AUTH-3, QA-AUTH-6, QA-POS-1) are fixed.

## 3. Not tested, and why

- **World quarter and chaos suite:** outside the time box (about 10-minute soaks). They must run before a release that touches money, stock or concurrency.
- **Full `mvn -B verify` and the web unit, axe and e2e gates locally:** CI results were used instead. api CI is red (QA-TEST-2) and web CI is green.
- **Not re-checked:**
  - The tenant export, so QA-PRIV-1 (masked voucher codes).
  - Erasure of a large pharmacy (QA-PRIV-2).
  - The CLS re-measure (QA-PERF-1).
  - Phone and tablet sizes.
  - Multi-instance behaviour.
- **Railway:** not touched; it was not needed for this run.

## 4. Observations, not filed

- A standard VAT rate of 100% is accepted (mentioned in api #111).
- A till event value with 3 decimals is accepted (same family as QA-FIN-6).
- A duplicate customer phone at the till is allowed.
- A 12 MB JSON body is accepted.
- Approval strikes count per requester, not per target approver.
- **Not defects:** a voucher with no `paidBy` defaults to CASH, and a controlled-drug sale needs no approval (the contract asks approval only for controlled write-offs).

## 5. Left behind

- The fresh QA DB at `pharmacy-core-api/application/pharmacy-core/target-qa1205/local-postgres-qa1205`. It holds the SEED tenants DAWAQ and OTHERQ. DAWAQ's VAT rate is restored to 18% on settings and products.
- The build dir `target-qa1205`.
- The API and web processes started for the run were stopped. No worktrees were created.
