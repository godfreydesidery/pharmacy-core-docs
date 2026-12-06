# Pharmacy Core: QA loop round 3 (retest of round-2 fixes, plus a fresh adversarial pass), 5 Dec 2026

**Verdict: GO to merge api PR #126 (`r2-api` `5f39b93`) and web PR #85 (`r2-web` `3225010`). Deploy them together.**

Every round-2 fix holds, CI is green on both heads, and I found no regression. Round 3 found two new High gaps:
- the Normal-price two-step, which gets around the deep-price approval;
- break-bulk rounding, which books inventory gains out of nothing.

Both exist on main today and neither comes from these PRs. Merging improves on main. Fix the two Highs in round 4 before the owner relies on these approvals.

## Fix status (keep current)

| ID | Issue | Severity | Kind | Status |
|---|---|---|---|---|
| QA-PRICE-3 | [api #127](https://github.com/godfreydesidery/pharmacy-core-api/issues/127) | High | defect ("below cost" part: owner decision) | open |
| QA-STOCK-3 | [api #128](https://github.com/godfreydesidery/pharmacy-core-api/issues/128) | High | defect | open |
| QA-STOCK-2 | [api #129](https://github.com/godfreydesidery/pharmacy-core-api/issues/129) | Medium | defect (cost-0 receipt line: owner decision) | open |
| QA-IMP-1 | [web #86](https://github.com/godfreydesidery/pharmacy-core-web/issues/86) | Medium | defect (web + small API change) | open |
| QA-PRICE-4 | [api #130](https://github.com/godfreydesidery/pharmacy-core-api/issues/130) | Medium | needs owner decision | open |
| QA-APPR-2 | [api #131](https://github.com/godfreydesidery/pharmacy-core-api/issues/131) | Low | needs owner decision | open |
| Round 2: QA-FIN-9, QA-STOCK-1, QA-PRICE-1, QA-PRICE-2 | api #120, #121, #122, #123 | High, High, High, Medium | | fixed on PR #126 (retested; left open until merge) |
| Round 2: QA-UI-3, QA-UI-4, QA-UI-2 | web #82, #83, #79 | High, Low, Low | | fixed on PR #85 (retested; left open until merge) |
| Round 1: QA-SALES-5, QA-PRIV-3, QA-API-3 | api #114, #115, #117 | High, Medium, Low | | verified on main and **closed** |

| | Critical | High | Medium | Low | Total |
|---|---|---|---|---|---|
| pharmacy-core-api | 0 | 2 | 2 | 1 | 5 |
| pharmacy-core-web | 0 | 0 | 1 | 0 | 1 |
| **All** | **0** | **2** | **3** | **1** | **6** |

Tracking issues (label `qa-2026-12-05-r4`): [api #132](https://github.com/godfreydesidery/pharmacy-core-api/issues/132) and [web #87](https://github.com/godfreydesidery/pharmacy-core-web/issues/87). Evidence: `D:\My_Works\PHARM\.claude\agent-memory\zakaria\runs\2026-12-05\r4\` (`r4.jsonl`, `*.out`, `ui\`).

## 0. What was tested, where

- **Code:**
  - API from the worktree `wt-r2-pricing` (`5f39b93`), packaged into `target-zak`.
  - Web from `wt-r2-web` (`3225010`), production build (Node 26) served on 4300.
  - Neither worktree was changed.
- **Data:** a fresh copy of the QA database (`target-qa1205c/local-postgres-r4`, PostgreSQL 18.7 on 54521), with the SEED pharmacies DAWAQ (Kariakoo, Arusha) and OTHERQ.
  - No migrations are in this PR: every schema logged "up to date". The jar started in about 21 s.
- **Instances:** two API instances on one database (8086 and 8097, `-Xmx768m` each), 1 PostgreSQL, 1 headed Chromium. All were stopped at the end.
- **CI:** api #126 verify, dependencies and image all pass; web #85 verify and image pass.
- **Railway and AWS:** nothing ran against either.

## 1. Retest of the round-2 fixes

| Item | Result | Evidence |
|---|---|---|
| 1. api #120 payment methods | **Pass.** CREDIT, ACCOUNT_CREDIT, VOUCHER, INSURANCE, ZZZ, MPESA and an injection string give 422 `invalid_payment_method`; a NUL byte is refused. The five money methods post to 1000, 1010 or 1020, and Cr 1100 equals the account. A missing method is CASH by design. The overpayment ceiling is still the owner's to decide. | A1 |
| 2. api #121 stock increases and stock-take gains | **Pass.** An increase needs a note and a non-loss reason. +40 (60,000) needs STOCK_WRITE_OFF. An approval does not cross between decrease and increase, or between branches, and cannot be reused. A controlled +1 needs CONTROLLED_WRITE_OFF. Stock-take gains are approved per count with no netting (loss 60,000 + gain 80,000 asks for 80,000), and an old approval after a recount gives `approval_invalid`. Transfers cannot add stock. Two other ways round it were found: #128 and #129. | A2, A2b, B5 |
| 3. api #122 deep prices | **Pass on every path named.** Price list, adjustment rule, switching a plan on, plan price, bulk, import and branch price each ask for DEEP_PROMOTION beyond 10%. Exactly 10% passes. The TZS 1 insulin list is refused, then saved with an approval. The way round it is #127. | A3 |
| 4. api #123 promotions of another branch | **Pass.** The Arusha-only manager cannot create, move, change or switch off a Kariakoo promotion. All-branch promotions are still allowed, by design; owner decision. | A4 |
| 5. Voucher 0.001 TZS | **Pass.** 422 `invalid_amount_precision`; 1000.005 is refused too. | A5, T3-6 |
| 6. web #82, #83, #79 | **Pass.** Details below. | W1, W3, W3b |
| 7. Web stock adjustments form | **Pass.** Loss reasons show only for decreases. An increase moves DAMAGE to COUNT_CORRECTION. A missing note is refused in the form with no request. +40 opens the approval dialog and is recorded with the owner's approval. | W4 |
| 8. Web approval-branch fix | **Pass.** A deep promotion for all branches: POST 403, approval 201 with no `X-Branch-Id`, POST 201. The API keeps branch and tenant-wide approvals apart. | W5, A8 |
| 9. Round 1 api #114, #115, #117 | **Pass, closed.** No full voucher code in 580 GET calls. No `idempotency_keys` or codes in the export. 406, 415 and 422 instead of 500 or 409. 0 ERROR lines. | T3-0..T3-6 |

Web details:
- **#82:**
  - a double-click on Sell is one POST and one voucher;
  - a lost answer, resent, replays the same key: still one voucher;
  - a refused 0.001 corrected in the same form: one voucher.
- **#83:** Done, ×, Escape and a click outside all ask "Close without copying the code?". "Keep it open" keeps the code. After Copy, the clipboard holds exactly the code and Done closes.
- **#79:** no page-level sideways scroll on Statements at 390, 768 or 1366 on any tab. At 390 the wide tables scroll inside their own box.

## 2. Round 3 findings (fix order; all independent)

1. **QA-PRICE-3 (High), api #127.** PR #126 checks plan and branch prices against the Normal price as it stands when they are saved. Changing the Normal price needs no approval. The two-step:
   - set the insulin pen's Normal to 1;
   - add a plan price of 1 for a customer and a Kariakoo branch price of 2;
   - set Normal back to 60,000.

   The till then charges **TZS 2 to every walk-in** and **TZS 1 to the customer**. Product import and bulk-on-Normal change Normal with no approval too. Reproduced twice.
2. **QA-STOCK-3 (High), api #128.** A break bulk keeps the output batch's cost to the cent and posts the rounding (Dr 1200 / Cr 5100) with no approval and no bound. The manager sets the units per pack.
   - One 40,000 insulin pen into 8,000,000 units (0.005 rounds to 0.01) booked **+40,000** of inventory and profit.
   - One 1,500 amoxicillin pack into 300,000 units booked +1,500.

   The books still balance, so the ledger checks stay green. Reproduced 3 times.
3. **QA-STOCK-2 (Medium), api #129.** An adjustment is valued at the batch's cost, so a batch at cost 0 needs no approval at any quantity. A cost-0 bonus receipt line needs no approval. +100,000 amoxicillin on it was accepted, and -100,000 too. Reproduced twice.
4. **QA-IMP-1 (Medium), web #86, plus a small API change.** An import that needs an approval cannot be finished in the web:
   - the report's `approval_required` problem has no action, amount or reference;
   - the dialog disables Import.

   Deep price-list imports were possible before #126 (the hole) and are now blocked in the web. The workaround is the plan grid. The API accepts the file with `X-Approval`.
5. **QA-PRICE-4 (Medium, owner decision), api #130.** A branch price 10% below, plus a 10% promotion, plus a 10% till discount gave **27.1% off Normal** with no approval (four sales). The code comment says promotions lower Normal prices only, with no stacking.
6. **QA-APPR-2 (Low, owner decision), api #131.** The Arusha-only manager approved the Kariakoo manager's tenant-wide deep price list. At a branch, approvers are branch-bound. This is the same open question as #123.

## 3. What held (round 3)

- **Transfers:**
  - receiving more than was sent, a negative quantity or an extra line is refused;
  - receiving 0 needs TRANSFER_SHORTFALL;
  - the Kariakoo manager is not an approver at Arusha.
- **Approvals:**
  - a manager cannot approve their own action (`approver_is_requester`);
  - a cashier cannot approve (`not_an_approver`);
  - another requester's approval gives `approval_invalid`;
  - a DAWAQ token is refused in OTHERQ;
  - an approval issued on 8086 is used on 8097.
- **Tenant isolation:** another pharmacy's plan, plan price, bulk preview, plan items and promotions give 404.
- **Receivables:**
  - a payment allocated to another customer's charge: 422 `charge_not_open`;
  - USD at a client rate of 1,000,000: 422 `exchange_rate_mismatch`;
  - credit write-offs of 500 and 1,000 need CREDIT_WRITE_OFF.
- **Class change:** by PUT and by product import it needs SCHEDULE_CHANGE.
- **Books after the run:**
  - debits = credits (4,501,480.42);
  - receivables subledger = GL 1100 (7,684.99);
  - stock at cost = GL 1200 (1,164,600.03);
  - 0 ERROR lines in either API log.

## 4. Observations (not filed)

- The approval text for an increase still says "stock write off" (cosmetic).
- The Sell voucher form keeps the last sale's value and holder when reopened. A typed custom code would also stay.
- Credit limits (even 50,000,000) are changed by a manager or the accountant with no approval. Owner policy.
- Split adjustments or counts, each under the limit, need no approval. That is inherent in a per-document limit.
- An approved losses-only count can be recounted into a different loss with the same total and still use the approval (bound to amount and number only).
- A voucher code of two characters ("AB") is accepted. This is the known api #105.

## 5. Not tested

- The world replay and the chaos suite.
- A full local `mvn verify` (CI verify passed on the exact head).
- Web unit and lint gates locally (CI verify passed).
- Swahili text of the new dialogs.
- The web import dialog in the browser. QA-IMP-1 rests on the API answers and on reading the code.
