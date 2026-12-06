# Pharmacy Core: QA loop round 2 (retest of round-1 fixes, plus a fresh adversarial pass), 5 Dec 2026

**Verdict: NO-GO for the round-1 fix branches (api `r1-vouchers` `8d3b097`, PR #119; web `r1-web` `305d064`, PR #81) until four High items are fixed.**

The round-1 fixes themselves hold:
- api #114: fixed;
- api #115: fixed;
- api #117: fixed;
- web #79: fixed except Finance → Statements at 390 px.

Round 2 found four ways to move money or stock with no second person involved or with books that no longer agree:
- fake customer payments;
- stock increases with no approval, including morphine;
- 1-shilling price lists;
- a double-click in the web that issues two vouchers.

## Fix status (keep current)

| ID | Issue | Severity | Status |
|---|---|---|---|
| QA-FIN-9 | [api #120](https://github.com/godfreydesidery/pharmacy-core-api/issues/120) | High (overpayment part: needs owner decision) | open |
| QA-STOCK-1 | [api #121](https://github.com/godfreydesidery/pharmacy-core-api/issues/121) | High | open |
| QA-PRICE-1 | [api #122](https://github.com/godfreydesidery/pharmacy-core-api/issues/122) | High, rule needs owner decision | open |
| QA-UI-3 | [web #82](https://github.com/godfreydesidery/pharmacy-core-web/issues/82) | High | open |
| QA-PRICE-2 | [api #123](https://github.com/godfreydesidery/pharmacy-core-api/issues/123) | Medium, needs owner decision | open |
| QA-AUTH-10 | [api #124](https://github.com/godfreydesidery/pharmacy-core-api/issues/124) | Low, needs owner decision | open |
| QA-UI-4 | [web #83](https://github.com/godfreydesidery/pharmacy-core-web/issues/83) | Low | open |
| Round 1: QA-SALES-5, QA-PRIV-3, QA-API-3 | api #114, #115, #117 | High, Medium, Low | fixed on PR #119 (retested; left open until merge) |
| Round 1: QA-UI-2 | web #79 | Low | mostly fixed on PR #81; Statements 60 px left |

| | Critical | High | Medium | Low | Total |
|---|---|---|---|---|---|
| pharmacy-core-api | 0 | 3 | 1 | 1 | 5 |
| pharmacy-core-web | 0 | 1 | 0 | 1 | 2 |
| **All** | **0** | **4** | **1** | **2** | **7** |

Tracking issues (label `qa-2026-12-05-r3`): [api #125](https://github.com/godfreydesidery/pharmacy-core-api/issues/125) and [web #84](https://github.com/godfreydesidery/pharmacy-core-web/issues/84). Evidence is in `D:\My_Works\PHARM\.claude\agent-memory\zakaria\runs\2026-12-05\r3\`.

## 0. What was tested, where

- **Code:**
  - API from the worktree `wt-r1-vouchers` (`8d3b097`), packaged into its own build dir `target-r2`.
  - Web from `wt-r1-web` (`305d064`), production build in a scratch folder (Node 26), served on 4300.
  - Neither worktree was committed to or switched.
- **Data:** a fresh copy of the QA database (`target-qa1205c/local-postgres-r3`, PostgreSQL 18.7 on 54521), with the SEED pharmacies DAWAQ and OTHERQ.
- **Instances:** two API instances on one database (8086 and 8097, `-Xmx768m` each), 1 PostgreSQL and 1 headed Chromium.
- **Railway and AWS:** nothing ran against either.

## 1. Retest of the round-1 fixes

| Issue | Result | Evidence |
|---|---|---|
| api #114 voucher codes | **Fixed.** 403 on `GET /vouchers` for cashiers, the pharmacist and the accountant; managers and owner see `••••` + the last 4. A crawl of 580 GET calls as the KKO cashier, the Arusha cashier and the owner found the full code nowhere. The masked code and a `%` wildcard do not spend it (422). The digest, audit, sale views and refunds hold only the masked code. | `r3.jsonl` T3-0..T3-4; comment on #114 |
| api #115 export | **Fixed.** No `idempotency_keys` in the ZIP; none of the pharmacy's voucher codes appears in it. | T3-5; comment on #115 |
| api #117 error mapping | **Fixed.** 406 (anonymous stream), 415 x3 (imports), 422 (NUL name), 422 (voucher 0.001); no ERROR lines. | T3-6; comment on #117 |
| web #79 phone overflow | **Mostly fixed.** Vouchers, Account, Pricing, Stock counts and Repack are clean at 390/768/1366. Finance → Statements still scrolls 60 px at 390. | `ui-r3/`, W3-3; comment on #79 |
| web voucher flows (PR #81) | **Hold.** Sell → one-time code dialog → Copy puts exactly the code on the clipboard; the list is masked and the code is gone after a reload. Void needs a reason, then an approval, then succeeds. A cashier has no Vouchers menu and `/sales/vouchers` redirects. | W3-1, W3-2 |

Observation, not a defect: the full code still exists in the database, in 2 audit rows and 1 idempotency row (the POST answer). It is not exposed by any route.

## 2. Round 2 findings (fix order; all independent)

1. **QA-FIN-9 (High), api #120.** `POST /receivables/payments` takes any word as the method:
   - CREDIT and ACCOUNT_CREDIT post Dr 1100 / Cr 1100 but give the customer real account credit. A customer with a 0 limit got 5,000 of credit and bought goods at the till with it.
   - VOUCHER cuts the voucher liability, and INSURANCE books an insurer debt with no claim.
   - Unknown words post as cash.
   - The receivables subledger and GL 1100 now differ by exactly 2,000.
   - A 9,000,000 payment on a 5,000 debt was accepted, leaving a 8,995,000 credit to spend.
   - Fix: allow only money-in methods, as supplier payments already do.
2. **QA-STOCK-1 (High), api #121.** Stock adjustments ask for a note and an approval only when stock goes down:
   - +50 morphine (controlled) and +1,000,000 amoxicillin (Dr Inventory / Cr 5100, TZS 1.5 billion of profit) were accepted with no approval and no note;
   - +5 "THEFT_LOSS" was also accepted.
   - Reversing them needed approvals; we reversed both with the owner's approval.
3. **QA-PRICE-1 (High), api #122.** A manager made a price list with the 60,000 insulin pen at TZS 1 for one customer, with no approval. A cashier then sold 3 pens for TZS 3. A branch price of TZS 1 is also accepted. A promotion of 90% or 100% does need an approval, so price lists and branch prices bypass the same rule. The exact threshold rule needs the owner.
4. **QA-UI-3 (High), web #82.** A double-click on Sell voucher in the back office issues two vouchers (two POSTs, each with its own idempotency key). Both are booked as cash (1,400 for a 700 voucher) and only one code is shown. This is the same class as #63 on the till.
5. **QA-PRICE-2 (Medium), api #123.** The Arusha-only manager created an active promotion for Kariakoo (201), although the same user is refused a Kariakoo branch price (403). Whether branch-limited managers may save tenant-wide pricing is an owner decision.
6. **QA-AUTH-10 (Low), api #124.** Unauthenticated rate limits work per address, but the address comes from `X-Real-IP` whenever the peer is private. Rotating the header defeats the limit. Railway's edge overwrites the header, so it is safe today. An AWS ALB does not, so this matters before AWS.
7. **QA-UI-4 (Low), web #83.** The one-time code dialog closes on Escape with no warning, and the code is then lost for good.

## 3. What held (round 2)

- **Returns across branches and currencies:**
  - the Arusha manager, and the owner working at Arusha, cannot return a Kariakoo sale (422 `sale_other_branch`);
  - the Arusha return list holds no Kariakoo return;
  - a refund in a currency the sale was not paid in is refused (422 `refund_currency_not_tendered`, USD and XXX).
- **Stock adjustments, downward:**
  - below zero is refused;
  - a zero change is refused;
  - another product's batch is refused;
  - another branch (403) and the cashier (403) are refused;
  - a controlled reduction needs an approval.
- **Stock-take:**
  - a negative count is refused;
  - the Arusha manager cannot see a Kariakoo count (404);
  - posting a loss above the limit needs an approval;
  - with four approvals, four parallel posts posted once (200, then 409 x3);
  - uncounted lines stay uncounted.
- **Supplier payments:**
  - an overpayment beyond the open amount is refused;
  - a negative amount, a 2099 date, another supplier's or another pharmacy's receipt, an unaccepted currency and an unknown method are refused;
  - three parallel payments of the full open amount of one receipt gave 201 once and 422 twice; 3,718 was allocated, equal to the receipt.
- **Receivables:**
  - a write-off above the open amount is refused;
  - another pharmacy's customer gives 404;
  - write-offs need `finance.write_off`.
- **Reports:**
  - the Arusha manager gets only Arusha in sales, payments, cashiers and stock valuation, with no branch header and with `?branchUid=<Kariakoo>`;
  - the owner's Arusha + Kariakoo = all (3,889.84 + 566,392.43 = 570,282.27);
  - the trial balance balances (18,726,767.20 each side).
- **Promotions:** deep promotions (90%, 100%) need an approval; negative prices and -100% adjustments are refused.
- **Shifts:**
  - a second open shift is refused (409);
  - a negative float is refused;
  - closing twice is refused;
  - a short of 70,000 (above the 50,000 limit) needs an approval and closes with one.
- **Webhooks (SSRF):**
  - plain http, file and gopher are refused;
  - userinfo tricks are refused;
  - loopback, metadata, private, CGNAT, IPv6 loopback, IPv4-mapped, ULA, hex and decimal IP forms, and names that resolve to 127.0.0.1 (localtest.me, nip.io) are all refused;
  - deliveries are pinned to the addresses that passed the check (`WebhookTargets`, `PinnedPost`).
  - One oddity: `https://0177.0.0.1/` was accepted, because Java reads it as decimal 177.0.0.1, a public address, and the delivery is pinned to that address. No SSRF results; noted only.
- **File uploads:**
  - SVG and HTML are refused (415);
  - HTML bytes declared as PNG are refused at complete (415 `content_mismatch`);
  - more than 10 MB is refused at the PUT (413);
  - a path in the name is stripped (`../../../etc/passwd.png` is stored as `passwd.png`);
  - another pharmacy gets 404 on url and download;
  - blob URLs sign the content type and disposition.
  - The declared size is not binding (a 3 MB PNG on a 64-byte declaration completes), but the stored size is the real one and the 10 MB cap holds.
- **Unauthenticated limits per address:**
  - password reset gives 429 after 20;
  - phone reset, phone-code guessing and passkey options give 429.
- **Web vouchers:** a whitespace-only void reason is refused with the API's message shown in the field.

Observation: the PRD (§ till close) says "the manager approves", while the contract says an approval is needed only above the limit (`SHIFT_VARIANCE`). The code follows the contract, so a cashier can close up to 49,999 short with no approval. The owner may want to align the two documents.

## 4. Not tested, and why

- **Multi-currency returns of a sale paid in foreign currency:** DAWAQ accepts only TZS. Enabling USD would change a global setting mid-run, so it was left for a later round.
- **Notifications other than webhooks** (email/SMS templates and provider failover): not covered in this round's time box.
- **World and chaos suites:** not run; local probing only, within the memory limits.
- **The 390 px check of `platform/payment-methods`:** a root page; not signed in as root this round.

## 5. Cleanup

- Test data was created only in the QA copy, as SEED customers ("SEED R3 Credit", "SEED R3 Methods", "SEED R3 Friend"), plus vouchers, sales and shifts.
- The +1,000,000 amoxicillin and +50 morphine were reversed with an owner approval.
- The price list, branch price and promotions created were removed or switched off.
- Unpacked export ZIPs were deleted.
- All processes started for the run were stopped: both API jars, PostgreSQL (`pg_ctl stop -m fast`), the web server and the browser.
- Build dirs left: `wt-r1-vouchers/application/pharmacy-core/target-r2` and the scratch web build.
- DB copies left: `target-qa1205c/local-postgres-r2` and `-r3`.
- Nothing was committed.
