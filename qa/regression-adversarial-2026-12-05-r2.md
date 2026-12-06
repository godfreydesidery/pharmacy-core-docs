# Pharmacy Core: QA loop round 1 (adversarial end-to-end on main), 5 Dec 2026

**Verdict: NO-GO for main `d52caa8` until QA-SALES-5 is fixed.** Every cashier, at any branch, can list all of the pharmacy's vouchers with their full codes and spend a customer's unspent voucher at the till. This run proved it: an Arusha cashier spent a Kariakoo manager's voucher.

Everything else new held:
- two API instances on one database;
- an authorization sweep of all 379 operations;
- session and token handling;
- the erasure gates;
- injection in query parameters;
- mass assignment.

The three fixes of api #113 (QA-FIN-7, QA-FIN-4, QA-AUTH-7) were retested on the fix branch before the merge and held. Their issues are closed.

## Fix status (keep current)

| ID | Issue | Severity | Status |
|---|---|---|---|
| QA-SALES-5 | [api #114](https://github.com/godfreydesidery/pharmacy-core-api/issues/114) | High | fixed on PR #119 (retested 5 Dec r3; open until merge) |
| QA-PRIV-3 | [api #115](https://github.com/godfreydesidery/pharmacy-core-api/issues/115) | Medium | fixed on PR #119 (retested 5 Dec r3; open until merge) |
| QA-FIN-8 | [api #116](https://github.com/godfreydesidery/pharmacy-core-api/issues/116) | Medium, needs owner decision | open |
| QA-API-3 | [api #117](https://github.com/godfreydesidery/pharmacy-core-api/issues/117) | Low | fixed on PR #119 (retested 5 Dec r3; open until merge) |
| QA-UI-2 | [web #79](https://github.com/godfreydesidery/pharmacy-core-web/issues/79) | Low | mostly fixed on web PR #81; Statements 60 px at 390 left |

| | Critical | High | Medium | Low | Total |
|---|---|---|---|---|---|
| pharmacy-core-api | 0 | 1 | 2 | 1 | 4 |
| pharmacy-core-web | 0 | 0 | 0 | 1 | 1 |
| **All** | **0** | **1** | **2** | **2** | **5** |

Tracking issues (label `qa-2026-12-05-r2`): [api #118](https://github.com/godfreydesidery/pharmacy-core-api/issues/118) and [web #80](https://github.com/godfreydesidery/pharmacy-core-web/issues/80). Evidence is in `D:\My_Works\PHARM\.claude\agent-memory\zakaria\runs\2026-12-05\r2\`. The retest of #113 is in `...\runs\2026-12-05\retest\`.

## 0. What was tested, where

- **Code:** main api `d52caa8` (the merge of #113, with no new migrations), packaged into its own build dir `target-qa1205c`. Web main `af5cd3a` production build, served on 4300.
- **Data:** a copy of the QA database made this morning (`target-qa1205c/local-postgres-r2`, PostgreSQL 18.7 on 54521), holding the SEED pharmacies DAWAQ and OTHERQ.
- **Two API instances on one database:** 8086 and 8097, each with `-Xmx768m`, plus 1 PostgreSQL and 1 headed browser. At least 13.9 GB of RAM stayed free throughout.
- **Railway, AWS, world and chaos:** nothing ran against Railway or AWS. The world and chaos suites were not run (see §3).

## 1. Results per area

| Area | Result | Notes |
|---|---|---|
| Authorization sweep (BOLA/BFLA), 379 operations | HOLD, with 1 Low | Callers: anonymous; the other pharmacy's owner with its own tenant; the same owner with DAWAQ's tenant header; DAWAQ's cashier; DAWAQ's owner on platform routes. Results:<ul><li>No other tenant's data and no anonymous access to private routes.</li><li>Sub-resources of another tenant's product or sale answer `200 []`, not 404: forced RLS returns nothing, so this is an observation.</li><li>13 x 500 (QA-API-3).</li></ul> |
| Two instances on one DB | HOLD | All of these held across the two instances:<ul><li>Same idempotency key 8x across A and B gives 1 sale.</li><li>Last unit from 6 tills over A and B gives 1 sale.</li><li>Approval guessing limit shared (2 wrong on A + 1 on B, then 423 on both).</li><li>Sign-in throttle shared (first 429 at request 21 either way).</li><li>Sign-out on A gives 401 on B; step-up on A is honoured on B.</li><li>SSE: a stream on B got the low-stock message created by a sale on A.</li><li>Scheduled jobs: the second start is `SKIPPED: running on another instance`.</li></ul> |
| Sessions and tokens | HOLD | Token in the query string refused. Malformed Authorization headers give 401 (an 8 KB header gives Tomcat's 400). Another user's session cannot be revoked (404). A password change and a deactivation end other sessions at once. The stream ticket is pharmacy-bound but reusable within its 60 s (observation). |
| Privacy | HOLD, with 1 Medium | Tenant export: READY in about 2 s; voucher codes masked in `vouchers.csv`; no password, hash, token or provider-secret columns. The download link is signed (changed tenant or expiry gives 403). **But** `platform/idempotency_keys.csv` keeps full voucher codes (QA-PRIV-3). Erasure: needs two roots, refused under legal hold, a hold lift needs a second root, a tenant owner gets 403. |
| Vouchers | **High** | QA-SALES-5. Odd values: negative gives 422; already expired gives 422; a 300-character code gives 422; paid by voucher gives 422; 1e12 needs approval; 0.001 gives 409 (QA-API-3). |
| Debit notes | Medium (owner decision) | QA-FIN-8: 5,000,000 on a customer with a 1,000 limit, with no approval; a debit note is still allowed after a full return. A 20,000-character reason gives 422. |
| Write-down and VAT apportionment runs | HOLD | Odd periods and dates in the body are ignored (the runs take no such fields); no 5xx. |
| Till customer consent | HOLD | Odd shapes give 400; extra fields at the till give 422 `field_not_allowed`. |
| Fiscal documents | not testable | The TRA adapter is not built; lists are empty. |
| Injection and odd input | HOLD, with 1 Low | SQL-ish `search`, `sort`, `limit`, `offset` and `page`: no 5xx, no delay. HTML, RTL-override, formula and emoji names are stored as text (the web escapes them; CSV export escapes formulas, per this morning). NUL gives 409 (QA-API-3). Mass assignment of `uid`, `tenantUid`, `createdBy` and `version` is ignored; `creditLimit` is accepted only with `partners.credit_limit` (by design). Type confusion at the till gives 400/422; a client unit price is ignored. |
| Phone, tablet and till sizes | HOLD, with 1 Low | 14 screens x 4 sizes, headed: only the Vouchers page (297 px) and the Account page (12 px) scroll sideways at 390 px (QA-UI-2). No console or API errors. |
| Open issues from this morning | as filed | #102: code unchanged, `PUT /payment-methods` has no step-up. #103, #104, #105 (15 wrong codes give 422 `voucher_not_found`, no throttle), #106, #107, #108 reproduce as filed. Web #76 and #77 are unchanged in `af5cd3a`. |

## 2. Re-verified as fixed (retest on the fix branch 69a3f42, before the merge)

- **QA-FIN-7 (VAT race):** products agreed with settings in every trial:
  - 0/10 disagreements on 18 -> 100 -> 18;
  - 0/15 on bursts of 6 rate changes with 8 concurrent sales;
  - 0/5 on two screens changing the rate at once.

  All 112 outbox events completed.
- **QA-FIN-4 (debit notes across branches):** 404 or 403 on all four routes, with and without `X-Branch-Id`. Admin and own-branch use still work.
- **QA-AUTH-7 (two-factor approvals):** three approvals in a row in the headed web dialog, with no strike. Wrong codes and wrong passwords still count; requester and account locks hold.

The approvals regression (A1–A11) held, and sale VAT totals were exact (457.63 on 3,000 at 18%). Issues #111, #100 and #101 are closed, and #109 was closed by #112.

## 3. Not tested, and why

- **World and chaos:** the world database is about 8 GB and at older migrations. Bringing it to main does not fit a 30–45 minute round under the memory limits. It needs its own slot.
- **Large-pharmacy erasure:** not repeated. The 30 Nov chaos run on the fixed jar erased 1.7 M rows in 110 s; this round checked only the erasure gates.
- **Full `mvn verify` and the web unit/axe/e2e gates locally:** CI covers them per PR.
- **#102 with a session older than 10 minutes:** re-checked by code (no `stepUp` on the route), not by waiting.
- **Fiscal documents:** the adapter is not built.

## 4. Observations, not filed

- Another tenant's object sub-resources answer `200 []` rather than 404. There is no data leak, but the answers are inconsistent.
- `DELETE /pack-links/{uid}` on another tenant's product answers 200 "Pack link removed" (no effect under RLS).
- The SSE stream ticket can be used more than once within its 60 s.
- The per-address account lock counts failures from all addresses, and the address that makes the 5th failure is locked.
- The approval dialog shows "enter its code too" in the red error style.

## 5. Left behind

- Build dirs `target-qa1205b` (fix branch) and `target-qa1205c` (main).
- The QA DB copy `target-qa1205c/local-postgres-r2`, and the morning's `target-qa1205/local-postgres-qa1205`.
- All API instances, PostgreSQL, the web server and the browser are stopped.
- No worktrees.
- The api working copy is on `main` at `d52caa8`, clean.
