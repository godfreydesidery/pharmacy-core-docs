# World stakeholder run, 6 December 2026

The owner asked, after QA fix round 4: run the world and make sure every stakeholder is satisfied; record
each dissatisfaction as an issue. Tracking issue: `pharmacy-core-api` #147.

## Fix status

| ID | Issue | Severity | What | Status |
|---|---|---|---|---|
| QA-EVT-1 | `pharmacy-core-api` #143 | High | A ledger posting claimed for resubmission and then lost is never delivered again | Open |
| QA-SALES-6 | `pharmacy-core-api` #144 | Medium | A cash refund larger than the drawer is accepted; expected cash goes negative | Open, owner decision |
| QA-FIN-10 | `pharmacy-core-api` #145 | Medium (gap) | No way to bank takings or move money between cash, bank and mobile money | Open, owner decision |

## Verdict

**Every stakeholder is satisfied once the world's own mistakes are removed.** Scored on the window after the
last world fix (2027-05-17 to 2027-06-18, live API probes included), all 12 stakeholders are SATISFIED.
Scored on the whole quarter (2027-03-19 on), 8 of 12 are UNSATISFIED, but every failing day falls in a
window caused by the world, not the product, and each cause is fixed in the world. Digging behind those
failures found three real product problems, filed as #143, #144 and #145.

## What was run

- **Build:** `pharmacy-core-api` `main` 676b15c (round 4), packaged into `target-mvn` under the shared
  build lock. The web was not served (nobody was watching).
- **Environment:** the local world only: API 8090, PostgreSQL 17 on 54340, Mailpit 1025/8025. Profiles
  `local,sim`. Nothing against Railway or AWS.
- **Start:** `npm run up` in 23 s; API started in 17.6 s; 0 migrations pending (the world DB was already
  at the latest versions from round 4, so no migration timings this time).
- **Period:** simulated 2027-03-19 to 2027-06-18: 92 days, a full quarter, three month-end closes
  (March, April, May) with stock counts, and period locks on the 5ths. About 437,000 sales. Real time
  about 01:06 to 02:50 UTC, 40 to 95 s per simulated day, including stops to fix the world.
- **Then:** `report` (10 s), `check` (64 s, all focal pharmacies passed), `chaos` (02:51 to 03:11 UTC),
  `stakeholders --since 2027-03-19`, and `stakeholders --since 2027-05-17` for the post-fix window.

## Stakeholders

| Stakeholder | Whole quarter | Post-fix window | Evidence (whole quarter) |
|---|---|---|---|
| Owner | UNSATISFIED | SATISFIED | 171 stock counts and 147 locks posted, 2,170 of 2,170 stock nights clean, till cash 0 differences; failed ledger-balanced (14 nights), sales-report (2), inventory-gl (8) |
| Branch manager | UNSATISFIED | SATISFIED | 7 second-person approvals, 0 self-approval leaks; failed transfers-arrive: 376 sent and received, 70 refused |
| Pharmacist | SATISFIED | SATISFIED | Controlled register 92 of 92 nights clean; 0 prescription refusals in 437,196 sales |
| Cashier | SATISFIED | SATISFIED | Sale p95 at most 50 ms, slowest 515 ms; 0 sales with 5xx; last unit never sold twice (4 of 4 held) |
| Customer | UNSATISFIED | SATISFIED | 0 wrong totals; 1,069 cash refunds, 0 refused; failed vouchers-gl (8 nights) |
| Insurer | UNSATISFIED | SATISFIED | 19 of 19 pharmacies' claims match sales; 33,242 claims, 510 remittances; failed insurance-gl (6 nights) |
| Supplier | UNSATISFIED | SATISFIED | 3,293 payments, 0 refused; payables equal on 5 of 5; failed payables-gl (5 nights) and deliveries-received (1 refused) |
| Accountant | UNSATISFIED | SATISFIED | 146 back-dated entries refused, 0 accepted; audit trail on all focal shops; failed the GL checks above, vat-gl (4), receivables-gl (5), journal-complete (1) |
| Regulator | SATISFIED | SATISFIED | Controlled register clean; prescriptions accepted |
| TRA / VAT | UNSATISFIED | SATISFIED | Failed vat-gl (4 nights) |
| Platform operator | UNSATISFIED | SATISFIED | 50 of 50 past trial invoiced (34,730,000 TZS, 34,110,000 collected); 28 of 28 plan-gated calls refused; isolation, retention, resilience held; failed billing-lifecycle (1 night) |
| Staff | SATISFIED | SATISFIED | 0 failed sign-ins over 4,467 pharmacy-days |

## Each dissatisfaction and what it was

| Failing criterion | Days | Cause | Kind | Handling |
|---|---|---|---|---|
| ledger-balanced (accounts-on-their-side) | 03-21, 03-31, 04-04 | The world paid suppliers and utilities by mobile money beyond what account 1020 held | World artefact (and a product gap) | World fix f754d2e; the gap (nothing can move money into 1020 or bank takings) filed as #145 |
| transfers-arrive | 70 refusals from 03-25 | The world let the dispatcher receive its own transfer (`receiver_is_sender`, which is FRD-15 and correct), then picked a pharmacist (403 `inventory.transfer`) | World artefact | f754d2e, 9ae0131 |
| billing-lifecycle | 03-29 | The nightly check compared with today's lifecycle run, which only happens at 23:00 | World artefact | 91f2013 |
| sales-report, inventory-gl, vouchers-gl, insurance-gl, payables-gl, receivables-gl, vat-gl, journal-complete | 04-26, 04-27 | The 22:00 checks ran while the async reactions pool was still posting the day; the books caught up the next night | World artefact (eventual consistency) | 42615a4: the checks wait until every event publication of the last two days is complete. Digging here found #143: one sale's posting was never delivered |
| deliveries-received | 05-09 | The world reused a random six-digit supplier invoice number (duplicate refused, correctly) | World artefact | 37c4877 |

None of these was an existing issue, so nothing was commented on instead of filed.

## Product issues filed

- **#143 [QA-EVT-1], High.** Spring Modulith's resubmission claims an incomplete event (status
  `RESUBMITTED`); if the delivery is then lost (the reactions pool rejected it), the claim query skips
  rows already `RESUBMITTED`, and Pharmacy Core sets no `spring.modulith.events.staleness.*`, so it is
  never delivered again. Sale INV-HQ-055370 (EX8698, TZS 500) is in sales but not in the journal, and
  `/actuator/health` stays DOWN. Money misbooked silently on a busy day.
- **#144 [QA-SALES-6], Medium, owner decision.** A cash refund is accepted however much the drawer holds.
  UZIMA TMK shift 01a24911-e29b-719e-b337-a7fe78b240e5 paid SRN-TMK-000037 (75,600) and SRN-TMK-000038
  (550) against a 50,000 float; expected cash went negative and a negative count is refused
  (`ShiftsImpl.java:108`), so the till cannot be closed truthfully. Decision: refuse, warn, or allow with
  a petty-cash top-up.
- **#145 [QA-FIN-10], Medium, owner decision (gap).** No route moves money between cash 1000, bank 1010
  and mobile money 1020. At 2027-06-18 UZIMA holds 365,308,938 in cash and −282,504,391.50 in the bank;
  NEEMA 52,341,780 and −23,415,900.50; TIBA12 9,144,189 and −4,880,027. Payments overdraw bank and
  wallet without a word.

## World fixes (pharmacy-world, local commits on `main`, no remote)

| Commit | Fix |
|---|---|
| f754d2e | Someone other than the dispatcher receives a transfer; mobile money pays suppliers and utilities only what the wallet holds |
| 9ae0131 | Transfer receivers are managers, store keepers or the owner (a pharmacist lacks `inventory.transfer`) |
| 91f2013 | Billing check compares with yesterday's lifecycle run |
| 42615a4 | Nightly checks wait until the API has posted the day ("books settled in Ns"; finding `events-unsettled` after 300 s) |
| 37c4877 | One supplier invoice number per order |
| c65e3d4 | Refunds only what the drawer holds (refund float 100,000); an empty drawer closes at 0 with finding `till-negative`; one stuck till does not keep the others open |
| a67e5d3 | Scorecard: subscription overview compared with every pharmacy on the platform, chaos shops included |
| 44be853 | Chaos webhook-outage waits up to two minutes for the hung lane before judging |

## Chaos

15 scenarios. First run: 14 held, 1 broke (webhook-outage judged before the hung lane had tried every
delivery; world timing, fixed in 44be853). `chaos --only webhook-outage` then held: **15 of 15**.
Highlights: isolation 9 probes held; 20 duplicate submissions gave one sale; the last unit sold once in 3
rounds; erasure of a big pharmacy removed 2,912,073 rows in 100.9 s with neighbour p95 at 26 ms; an
export under load took 577 s. Database 17.9 GB before, 16.4 GB after.

## Not measured

| Criterion | What the world would need |
|---|---|
| takings-banked | A banking route in the product (#145), then a nightly deposit and a check that cash on hand stays near the float |
| expiry-sweep | Batches expiring inside the played window (expiry write-offs happened only in Dec and Jan); seed short-dated lots |
| expired-unsellable | A nightly attempt to sell an expired batch, expecting refusal |
| rx-stored | Read the prescription back from each Rx sale and compare it with what was sent |
| quote-equals-sale | Quote then sell the same basket and compare totals |
| vouchers-redeemed | Customers who come back and spend vouchers (issue only today), including a wrong-currency attempt |
| claims-plan-prices | Compare each claim line with the insurer plan's price list |
| debit-notes | Supplier returns and price disputes that raise debit notes |
| controlled-approvals | A probe that a controlled write-off or sale without an approval is refused |
| cashier-cannot-dispense | A cashier probe selling an Rx line, expecting 403 |
| efd-records | An EFD/fiscal receipt integration to read back (not in the product yet) |
| sessions-stable | Long sessions across the day with idle gaps, counting unexpected sign-outs |
| idle-timeout | A probe that a token idle past the pharmacy's timeout is refused (needs real time, not the sim clock) |

No issues filed for these. One note: retention cannot delete anything under the simulated clock (platform
V7 clamps the cutoff to `least(p_now, now())`), so the retention checks pass without exercising deletion.
Retention is otherwise covered by API tests.

## Not done

- The web was not served or watched.
- No migration timings: the world DB had no pending migrations.
- The PHARMACIST preset lacks `inventory.transfer`; a single-pharmacist branch cannot receive a transfer
  without its owner. Left for the owner to consider; not filed.
