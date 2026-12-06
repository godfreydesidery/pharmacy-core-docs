# Pharmacy Core: QA loop round 4, final (retest of round-3 fixes, plus a last adversarial pass), 5-6 Dec 2026

**Verdict (closing round, 6 Dec 2026): GO to merge api #140 (`01a2a7d`) and web #88 (`0d3f530`) together.** See "Closing round" at the end.

**Verdict (round 4):**
- **api PR #133 (`r3-api` `ac3aa50`): GO with conditions.** All four round-3 fixes pass.
- **web PR #88 (`r3-web` `6ca776b`): NO-GO for now.** Hold it until api #134 is fixed, then deploy them together.

Round 4 found one new High, api #134. An import is approved once per action, at the **first row's** amount and reference. The rest of the file rides on that approval:
- a two-row import moved **Morphine from CONTROLLED to OTC** under an approval that named only Paracetamol;
- the web dialog named no medicine at all;
- an opening-stock import put in 1,000 morphine (TZS 3,000,000) on an approval of **1.00**.

The hole is already on main through the raw API. Web #88 would make it the normal path for every manager.

## Fix status (keep current)

| ID | Issue | Severity | Kind | Status |
|---|---|---|---|---|
| QA-IMP-2 | [api #134](https://github.com/godfreydesidery/pharmacy-core-api/issues/134) | High | defect | fixed on api PR #140, retested 6 Dec (PASS); open until merge |
| QA-PRICE-5 | [api #135](https://github.com/godfreydesidery/pharmacy-core-api/issues/135) | Medium | defect (race) | fixed on api PR #140, retested 6 Dec (PASS); gap #142 |
| QA-PRICE-6 | [api #136](https://github.com/godfreydesidery/pharmacy-core-api/issues/136) | Medium | defect (selling at 0: owner decision) | fixed on api PR #140, retested 6 Dec (PASS) |
| QA-STOCK-4 | [api #137](https://github.com/godfreydesidery/pharmacy-core-api/issues/137) | Medium | defect, needs owner decision | open |
| QA-STOCK-5 | [api #138](https://github.com/godfreydesidery/pharmacy-core-api/issues/138) | Medium | defect (ledger part: known FRD-11) | approval part fixed on api PR #140, retested 6 Dec (PASS); ledger part open |
| QA-UI-5 | [web #89](https://github.com/godfreydesidery/pharmacy-core-web/issues/89) | Medium | defect | fixed on web PR #88, retested 6 Dec in the browser (PASS) |
| QA-PRICE-8 | [api #141](https://github.com/godfreydesidery/pharmacy-core-api/issues/141) | Medium | defect (already on main) | open (closing round) |
| QA-PRICE-7 | [api #142](https://github.com/godfreydesidery/pharmacy-core-api/issues/142) | Low | defect | open (closing round) |
| QA-I18N-2 | [web #91](https://github.com/godfreydesidery/pharmacy-core-web/issues/91) | Low | defect | open (closing round) |
| Round 3: QA-PRICE-3, QA-STOCK-3, QA-STOCK-2, QA-IMP-1 | api #127, #128, #129, web #86 | High, High, Medium, Medium | | fixed on PR #133 and #88, retested (pass); left open until merge |
| Round 3: QA-PRICE-4, QA-APPR-2 | api #130, #131 | Medium, Low | owner decision | open |

| | Critical | High | Medium | Low | Total |
|---|---|---|---|---|---|
| pharmacy-core-api | 0 | 1 | 4 | 0 | 5 |
| pharmacy-core-web | 0 | 0 | 1 | 0 | 1 |
| **All** | **0** | **1** | **5** | **0** | **6** |

Tracking issues (label `qa-2026-12-05-r5`): [api #139](https://github.com/godfreydesidery/pharmacy-core-api/issues/139) and [web #90](https://github.com/godfreydesidery/pharmacy-core-web/issues/90). Evidence: `D:\My_Works\PHARM\.claude\agent-memory\zakaria\runs\2026-12-05\r5\` (`r5.jsonl`, `*.out`, `ui\`, scripts).

## 0. What was tested, where

- **Code:**
  - API from the worktree `wt-r3-pricing` (`ac3aa50`), packaged into `target-zak` (the jar checked for `DeepPrices`, `CostShare`, `ImportApproval`, `StockControls`);
  - web from `wt-r3-web` (`6ca776b`), production build (Node 26) served on 4300.
  - Neither worktree was changed.
- **Data:** a fresh copy of the QA database (`target-qa1205c/local-postgres-r5`, PostgreSQL 18.7 on 54521), with SEED pharmacies DAWAQ (Kariakoo, Arusha) and OTHERQ.
  - No migrations are in #133: every schema logged "up to date". Started in 20-22 s.
- **Instances:** two API instances (8086 and 8097, `-Xmx768m`), 1 PostgreSQL, 1 headed Chromium (1366x768).
  - The laptop rebooted for an update after the probes; the evidence was already on disk.
  - After crash recovery a final database check was run, then PostgreSQL was stopped. Nothing of this round is still running.
- **CI:** api #133 verify, dependencies and image pass; web #88 verify and image pass.
- **Railway and AWS:** nothing ran against either.

## 1. Retest of the round-3 fixes

| Item | Result | Evidence |
|---|---|---|
| 1. api #127 QA-PRICE-3 | **Pass.** Details below. | A1a-A1d, A4c-A4d, W3 |
| 2. api #128 QA-STOCK-3 | **Pass.** Details below. | A2a-A2e, A2books, B2race |
| 3. api #129 QA-STOCK-2 | **Pass** on the paths named. Way round it: #137. | A3a-A3d |
| 4. web #86 QA-IMP-1 + API | **Pass** as a flow. Details below. Hole: #134, #89. | A4a-A4d, W1-W3 |
| 5. Break-bulk refusal words | **Pass.** Details below. | W4, W5 |

Item 1, api #127:
- **The round-3 two-step:** a raise to 60,000 is now 403 DEEP_PROMOTION 100.00, reference `SEED Insulin Pen (P00006): Normal Sale 60000.00`. The same on the grid.
- **Binding:** the approval is refused for 70,000 and for re-use.
- **Bulk +50%:** one approval at 40.00, "… and 1 more".
- **Product import:** asks for the same approval and saves with it.
- **Other ways round, all held:**
  - an inactive plan at 1 asks when it is switched on;
  - a quantity break at 1 asks;
  - a -5% rule plan does not ask;
  - a branch price set after the raise asks at both branches;
  - a pack or unit change does not ask.

Item 2, api #128:
- 1 pen into 8,000,000 units: 422 output_cost_below_minor_unit. 1 pack into 300,000: 422.
- 1,500 into 7: 4 @ 214.29 + 3 @ 214.28 (`-R`), with no journal entry. Exactly 0.01 is allowed.
- An inexact merge into a held named batch: 422 output_cost_not_exact, and nothing moves.
- Repack, break again, sale and return of -R units, transfer to Arusha: no gain or loss.
- Merges from two branches at the same moment always serialised (18 tries).

Item 3, api #129:
- Cost-0 receipt batch: +100,000 asks 150,000,000; +30 passes; +40 asks.
- Stock-take +100 asks 150,000.
- 0.01 unit batch: ±5,000 is valued at Normal 20 (100,000) and asks.
- Late opening stock is not covered: #138.

Item 4, web #86 and the API:
- **In the browser:** "Ask a manager" is shown, Cancel sends nothing, and one approval and one re-send save the file. Deep price-list, class-change and Normal-raise imports all worked.
- **API refusals:** a smaller amount, another reference, a tenant-wide approval on a branch import, another requester's approval and a used token are all refused, and nothing is saved.
- **Tenant-wide import:** works by API.
- **Mixed file:** a class change plus a Normal raise needs two rounds. It saves with both tokens.

Item 5, break-bulk words:
- **EN:** the API's own sentence, by design for English.
- **SW:** "Hii ingefanya kila kipande kiwe na thamani chini ya sarafu ndogo kabisa…" and "Bechi hiyo tayari ina akiba kwa gharama nyingine…".
- The import dialog in Swahili reads "Muombe meneja".

Some early records in `r5.jsonl` (A1 at 20:52-20:53, the first A2c, A2d, A4c and B2race) came from broken first versions of the scripts: leftover state, wrong expiry or class design, or the one-pack-per-unit rule. They are superseded by the later records of the same id.

## 2. Round 4 findings (fix order)

1. **QA-IMP-2 (High), api #134.**
   - `ImportReport.approvals` keeps the first approval of each action.
   - `approveOnce` (catalogue) and `requireOnce` (inventory) approve the first row and skip the rest.
   - A Paracetamol approval moved Morphine CONTROLLED → OTC: twice by API, and once in the browser, where the dialog named no medicine.
   - A 1.00 LATE_OPENING_STOCK approval brought in 1,000 morphine worth 3,000,000.
   - Fix: approve the file at the max (or sum) with "first row and N more", as `DeepPrices.together()` already does. Never bundle changes to or from CONTROLLED.
2. **QA-UI-5 (Medium), web #89.** The approval dialog and the import's approval rows never show the reference. Fix with #134 before #88 ships.
3. **QA-PRICE-5 (Medium), api #135.** A Normal raise and a TZS 2 branch price, sent 3-7 ms apart on two instances, both passed in 16 of 30 tries. The till then charged TZS 2 for the 60,000 pen. Fix: lock the product row in every deep-price check and every Normal change.
4. **QA-PRICE-6 (Medium), api #136.** Bulk +10% with the default rounding (to 50, nearest) turned a TZS 20 tablet into 0. The till sold 10 for TZS 0 (`INV-KKO-000040`, `-41`). Selling at 0 or below cost is an owner policy question.
5. **QA-STOCK-4 (Medium, owner decision), api #137.** A cost-0 bonus batch is valued at the Normal price. The manager lowers Normal to 0.01, adds 1,000,000 units with no approval, and restores Normal to 400. Reproduced twice.
6. **QA-STOCK-5 (Medium), api #138.** Late opening stock at cost 0 asks LATE_OPENING_STOCK with amount 0 under the reference "Opening stock OPENING". Opening stock still posts no journal entry (FRD-11, ledger part).

All six are independent of each other, except that #89 should ship with #134.

## 3. What held (round 4)

- **Approvals:**
  - bound to action, reference, amount (≥), branch and requester; single use; refused across instances when used;
  - a refused import leaves its tokens unused;
  - a cashier cannot approve; the owner's own request needs another approver.
- **Concurrency:** break bulks into one held batch from two branches on two instances serialise (the transformation number lock).
- **Books, measured after each block during the run:**
  - debits = credits;
  - GL 1200 = stock at cost (1,229,200.00 at the start, then 1,263,274.14, 1,303,789.24, 1,409,629.44);
  - AR subledger = GL 1100 (5,584.99);
  - the daily-balances read model equals the journal (difference 0.00);
  - no transformation journal.
- **After the last probes:** debits = credits and the read model still match. But GL 1200 is 3,000,001.00 below stock. That is the B4 opening-stock import (posted no journal, FRD-11) followed by its write-off (posted). This is test data on a scratch copy, and it is evidence for #134 and #138.
- **Logs:** 0 ERROR lines in either API log.

## 4. Observations (not filed)

- In English the UI shows the API's own sentence for the two new refusals. The English dictionary texts added in #88 are used only if the reason is added to the "friendly in every language" list.
- A file with a class change and a Normal raise names only the first approval in its check. The second appears after the first is given (two rounds). The web handles up to 4 rounds; this was tested by API only.
- The raise check counts plans that are switched on but whose dates have passed. This is conservative: an extra approval, not a hole.
- A Normal price of 0 can be set on the product form (owner decision on lowering).

## 5. Stability after the four rounds of 5-6 Dec

**Solid now (tested repeatedly, held in every round):**
- tenant isolation (BOLA sweep of 379 operations, cross-tenant tokens and objects 404);
- sessions and step-up;
- idempotency and multi-instance behaviour (single-runner jobs, shared limiters, SSE fan-out);
- voucher privacy and the double-sell fixes;
- payment methods on customer payments;
- refunds by the original method, returns across branches;
- transfers;
- approval binding (QA-APPR-1) and the guess limits;
- exact costing of break bulk, repack and compound;
- ledger integrity: every entry balances, AR = GL 1100, read model = journal.

**Still risky:**
- **What an approval covers.** Binding is strong. Coverage is not:
  - bundles approved at the first row (#134);
  - checks that race without a lock (#135);
  - valuations that follow a price the requester can change on the spot (#137, #138).
- **Pricing policy:** selling at 0 or below cost, stacking (#130), tenant-wide approvers (#131, #123), the Normal-price lowering rule.
- **Opening stock and the ledger (FRD-11).**
- Earlier Mediums still open per the register:
  - api #102 step-up on M-Pesa account, #103 debit-note VAT, #104 FX rate cap, #105 voucher codes, #116 sales debit notes, #124 client IP trust;
  - web #76 debit-note form, #77 no-sale button.

## 6. Not tested

- The world replay and the chaos suite on these changes. Skipped for time; the last world and chaos runs were on 30 Nov.
- A full local `mvn verify` and the web unit and lint gates. CI passed on both exact heads.
- A tenant-wide import from the browser (the session always had a branch; tested by API).
- The mixed (two-round) import in the browser.
- COMPOUND transformations with a formula. They share the output costing code tested here.

## Closing round (6 Dec 2026): retest of api #140 and web #88

**Verdict: GO to merge api #140 (`r4-pricing` `01a2a7d`) and web #88 (`r3-web` `0d3f530`) together.** Every item passed. There are three new issues, none Critical or High.

**Where:**
- a fresh QA copy (`target-qa1205c/local-postgres-r6`, PostgreSQL 18.7 on 54521);
- APIs 8086 and 8097 (`-Xmx768m`) from `wt-r4-pricing` built into `target-zak`; the jar was checked for `LateOpenings`, `ScheduleChanges`, `PriceRounding`, `ApprovalReference`;
- web production build on 4300, headed Chromium at 1366x768.

No migration: every schema was "up to date", and both instances started in about 18.5 s. CI is green on both heads. Nothing ran against Railway or AWS. Everything was stopped at the end. Evidence: `D:\My_Works\PHARM\.claude\agent-memory\zakaria\runs\2026-12-06-close\` (`r6.jsonl`, `c1`-`c7`, `ui/`, API logs).

| Item | Result | Evidence |
|---|---|---|
| 1. api #134 QA-IMP-2 | **PASS** | C1a-d, C2a-d, C3a-c |
| 2. api #138, approval part | **PASS** (the ledger part, FRD-11, is still open) | C2e |
| 3. api #135 QA-PRICE-5 | **PASS** (gap #142) | C4race, C4raceB, C6a-d |
| 4. api #136 QA-PRICE-6 | **PASS** | C5, C5b |
| 5. web #89 QA-UI-5 (browser, EN and SW) | **PASS** (gap #141 on single saves) | UI-U1 to U5 |
| 6. Regression | **PASS** | UI-R1 to R5, books |

Item 1, api #134:
- **The replay is refused.** Paracetamol OTC→RX plus Morphine CONTROLLED→OTC asks for two approvals: `1 controlled: SEED Morphine 10mg (P00003): CONTROLLED → OTC #…` and `SEED Paracetamol 500mg (P00001): OTC → PRESCRIPTION #…`. Each has items and itemCount, amount 0. These are all refused with nothing saved:
  - the Paracetamol approval alone;
  - a PUT-style reference;
  - the controlled approval alone.
- **The opening stock asks the right amount.** Paracetamol 1 @ 1 plus Morphine 1,000 @ 3,000 asks one LATE_OPENING_STOCK of **3,000,600.00**; the 1.00 line is valued at the latest receipt cost. A 1.00 approval and a first-row approval are refused.
- **The approval is bound to the file's content.** These are all refused:
  - the same first rows plus one more row;
  - a cheaper file (Morphine 10);
  - the Morphine half of a split file (each half asks its own total);
  - opening rows reversed;
  - a used token;
  - another requester's token, a tenant-wide token, a Kariakoo token, or an Arusha token on the wrong import.

  Class-change rows reordered give the same reference and are accepted, because the content is the same.
- **Every approval is listed at once.**
  - 55 changes give one approval: items 50, itemCount 55, a 188-character reference that ends in the digest even with a 150-character name.
  - A file with 2 deep raises, 1 other and 2 controlled class changes lists all 3 approvals in one round.
  - More than 4 approvals in one file cannot happen: at most 3 in a product import, 1 in opening stock or a price list.

Item 2, api #138:
- Late opening at cost 0 by `POST /stock/opening`: 100,000 Amoxicillin asks **150,000,000.00**, reference `Opening stock SEED Amoxicillin 250mg (P00002) <batch> × 100000`.
- A 0.01 approval is refused.

Item 3, api #135:
- **The race:** 68 tries of a Normal raise and a TZS 2 branch price, 0-7 ms apart, both orders, on two instances. **0 both saved**, 0 neither saved; each order won some.
- **On 3,061 products:**
  - two whole-catalogue bulks at once both finished (3.6 s and 9.4 s);
  - **240/240 till sales were 201** during a bulk on the other instance (median 24 ms, max 72 ms);
  - no lost update.
- **The gap:** a second import over the same 1,500 products, or a product edit or branch price made during a 22 s import, waits 5 s and fails. That is api #142.

Item 4, api #136:
- +10% default on TZS 20 gives **22.00** `NOT_ROUNDED_ZERO`; the till sold 10 for 220.
- In 5 cases (including DOWN and UP steps and -99.99%), nothing went to 0 and no price moved against the change.
- Preview equalled apply.
- Plan rules at -99.99% and -50% never quoted 0 for a positive price.

Item 5, web #89:
- The dialog shows "What is approved": the items, then the reference with its digest. For 55 changes it shows 10, then "and 45 more", in a scrolling box.
- Import rows name the medicines (3, then "and 52 more").
- Two SCHEDULE_CHANGE approvals were asked for and saved, in EN and in SW ("Kinachoidhinishwa", "Kumbukumbu", "na 45 zaidi").
- The #86 flows still work: deep price-list import and Normal-raise import, each with one DEEP_PROMOTION listing the medicines.

Item 6, regression:
- product form class change;
- pricing-grid deep cell;
- deep price added by hand;
- stock increase of +50 (75,000, reference shown);
- till sale.

No console errors and no 5xx. **Books at the end:** debits = credits, GL 1200 = stock = read model (1,686,100.00), AR = GL 1100 (5,584.99), 0 ERROR lines in either API log.

**New issues (label `qa-2026-12-06-close`), in fix order:**
1. **QA-PRICE-8 (Medium, defect, already on main), [api #141](https://github.com/godfreydesidery/pharmacy-core-api/issues/141).**
   - A deep plan price saved one at a time (grid cell or by hand) is approved under the plan's name only, so the dialog does not name the medicine.
   - An approval asked for ORS at 60% was accepted for the Insulin Pen at 50% (2 of 2).
   - Where: `PricingServiceImpl.java:856` and `:688`. Fix: name the medicine and add a digest, as #134 did for imports.
2. **QA-PRICE-7 (Low, defect), [api #142](https://github.com/godfreydesidery/pharmacy-core-api/issues/142).**
   - A second import over the medicines a long import holds fails after the 5 s lock timeout with "This row could not be saved; try again or contact support."
   - A product edit or branch price gets `409 busy_try_again`, worded about tills and stock.
   - No deadlock and no data harm.
3. **QA-I18N-2 (Low, defect), [web #91](https://github.com/godfreydesidery/pharmacy-core-web/issues/91).** In the Swahili dialog, the items and references are API texts in English.

**Observations, not filed:**
- With a 150-character name, the reference cuts the class it changes to; the items show it in full.
- The digest covers the changes, not the plan or branch. Those are bound by the reference head (the plan name) and the approval's branch.
- A -99.99% bulk on Normal needs no approval. This is the known owner decision on lowering.
- A 1,500-row product import takes about 22 s.

**Not tested:**
- the full local `mvn verify` and the web gates (CI passed on both exact heads);
- the world replay and the chaos suite (next step, briefed separately);
- the Railway row counts (not needed: no migration).
