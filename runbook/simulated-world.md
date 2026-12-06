# Simulated clock and the simulated world

Pharmacy Core can run on a **simulated clock** that moves forward on command. On that clock, the
separate **`pharmacy-world`** workspace plays a whole market through the real API: about 50
Tanzanian pharmacies trading through a business quarter in an afternoon. Every night it checks the
books against what the world actually did. Use it for QA and regression, and to test anything that
depends on dates: trials, grace periods, ageing, expiry and month ends.

Why it is built this way: [ADR 0011](../architecture/decisions/0011-application-clock-and-simulated-clock.md).

> **Never enable the `sim` profile where real pharmacies trade.** The simulated clock moves *every*
> pharmacy's time forward for good, and the profile relaxes sessions, sign-in limits and payments.
> The API refuses to start under `sim` unless the `local` profile is also active, or
> `PHARMACY_SIM_ALLOWED=true` marks a dedicated demo service.

## How time works in the API

| Where the API runs | Clock | What is different |
|---|---|---|
| Normal deployment (Railway, production) | The system clock, in UTC | Nothing |
| Under the `sim` profile | A `SimulatedClock`: runs at real speed from a chosen start and moves forward on command | See *The `sim` profile* below |

All code reads the time from one application clock: services take the injected `Clock`, and
entities and static helpers use `Clocks.now()`. An architecture test
(`CodeRulesTest.timeComesFromTheClock`) fails the build if anything calls `Instant.now()`,
`LocalDate.now()` and the like directly. Three things deliberately stay on wall time:

- uid generation (ordering);
- TOTP checks (codes come from the user's phone);
- the edge rate limits (they measure real traffic).

Audit entries are partitioned by month. The nightly job creates partitions from the clock's day
(audit migration V3), so a simulated month always has its own partition.

## The `sim` profile

Turn it on beside `local`: `--spring.profiles.active=local,sim` (or
`SPRING_PROFILES_ACTIVE=local,sim`).

| Setting | Value under `sim` | Why |
|---|---|---|
| Clock | `SimulatedClock`, starting at `pharmacy.sim.start` (ISO instant) or now | The world chooses its dates |
| `pharmacy.sim.clock-file` | `target/sim-clock.txt` by default | A restart resumes where the world was |
| Session lifetime | 2400 hours | Simulated staff do not sign in again every simulated day |
| Sign-in rate limit | 100,000 a minute | One machine plays hundreds of staff |
| Demo seed (Afya) | off | The world seeds its own pharmacies |
| Exchange-rate refresh | off | Nothing fetches from outside |
| Payment simulator | answers by phone number (table below) | Push payments can fail as in real life |

### Moving the clock

Root administrator only. The route exists only under `sim`.

```http
GET  /api/v1/platform/sim/clock                                  → { "now": "2027-01-15T05:00:00Z" }
POST /api/v1/platform/sim/clock  { "advance": "P1D" }            → moves forward one day (ISO duration)
POST /api/v1/platform/sim/clock  { "to": "2027-02-01T05:00:00Z" } → moves forward to that instant
```

The clock only moves forward. Asking for an earlier moment returns `422 clock_backwards`, because
data written at a simulated moment must never appear to come from the future. Each move also makes
sure the audit partitions exist for the new month.

### Payment simulator outcomes

The `SIMULATOR` payment method is switched off on the platform by default; the world switches it on.
Under `sim` (`pharmacy.integrations.payments.simulator-outcomes=by-phone`), the last two digits of
the customer's phone decide what happens:

| Phone ends in | Outcome |
|---|---|
| `01` | The customer declines (`FAILED`) |
| `02` | Insufficient funds (`FAILED`) |
| `03` | No answer; the request stays `PENDING` and expires as simulated time passes |
| anything else | Approved (`CONFIRMED`) |

Outside `sim`, the simulator approves every request. The real M-Pesa, Mixx, Airtel, Selcom and
AzamPay adapters are not built yet. Cashiers enter the provider's confirmation code by hand, and
the world does the same.

## Running the local world

The world lives in its own workspace, `pharmacy-world`, next to the three repositories. It needs
Node 22+, Java 21, Maven, Docker Desktop and an API jar built from a branch that has the simulated
clock:

```bash
cd pharmacy-core-api
mvn -Dpharmacy.build.dir=target-mvn package -DskipTests

cd ../pharmacy-world
npm install
npm run up                       # Mailpit + the API (local,sim) on the world's own database and clock
npm run world -- run             # plays the quarter (1 Dec 2026 – 28 Feb 2027); resumes after a stop
npm run world -- report          # .data/report.html from the API and the run's history
npm run world -- watch           # the web app on http://localhost:4390 against the world
npm run down                     # stops the API (database first), Mailpit and the web app
```

**On main (since 29 Nov 2026).** The API bundles PostgreSQL 18 and refuses another major's data
directory that it would have to start itself (QA-OPS-4). The world's `.data/postgres` is PostgreSQL
17, so `npm run up` (and `chaos`, for its copies) starts it first with the PostgreSQL 17 `pg_ctl`
that the embedded server unpacked under `%TEMP%\embedded-pg`, and the API then uses the running
server. Mail reaches Mailpit on `localhost:1025` without TLS: the launcher sets
`PHARMACY_NOTIFICATIONS_SMTP_ALLOWEDHOSTS` and `PHARMACY_NOTIFICATIONS_SMTP_PLAINTEXTHOSTS`, which
the API honours in the local and sim profiles only.

| Command | What it does |
|---|---|
| `check [--only UZIMA,NEEMA]` | Runs every nightly check now, deep (default: the focal pharmacies); exits 1 on a red check |
| `run --days 7 --only UZIMA,NEEMA` | A week, two pharmacies |
| `run --traffic 0.5` | Half the customers (faster) |
| `run --days 1 --pace 10 --only UZIMA` | One day, ten real seconds per simulated hour, for watching in the web app |
| `touch .data/stop` | Stops cleanly after the day under way |
| `clock` / `clock P1D` | Shows or advances the simulated time |
| `reset --yes` | Deletes the world (database, files, clock, history) |
| `up -- --no-mail` | Starts the API alone, without Docker (Mailpit); no email is sent |
| `PHARMACY_WORLD_CONFIG=<file>` | Names an overrides file (`data`, `apiJar`, `apiPort`, `dbPort`…), so a second world runs beside the usual one |

The world never shares a port or a database with the demo run (8080/54330) or the QA copy:

| What | Where |
|---|---|
| API | `http://localhost:8090/api/v1` |
| Database | embedded PostgreSQL on port 54340, data in `pharmacy-world/.data/postgres` |
| Every email the world sends | Mailpit, `http://localhost:8025`. SMS and WhatsApp use the `log` provider. |
| Web app (watch mode) | `http://localhost:4390` |
| Root administrator | `root@pharmacy.local` / `Root#2026` |
| Every staff member | password `World#2026pass`; `watch` lists the focal pharmacies' owners and cashiers |

A full quarter of 50 pharmacies takes about 1.5 hours on a laptop. Every decision draws from a
seeded random stream (seed `tz-2026`), so the same seed plays the same market.

### What the world contains

- **Pharmacies.** 5 focal pharmacies, simulated in full detail:
  - a 6-branch Dar es Salaam chain on Pro;
  - a 3-branch Arusha/Moshi pharmacy on Standard;
  - a busy Mwanza shop on Starter;
  - an insurance-heavy hospital pharmacy in Dodoma;
  - a Tanga shop that never pays its subscription.

  45 background pharmacies across 15 regions join over the first five weeks.
- **A simulated day.**
  - 07:00 EAT: new pharmacies join and transfers arrive.
  - 08:00: everyone at a till opens a shift with a float (a new pharmacy requires one to sell).
  - Every hour until 20:00: customers buy. They pay by cash, M-Pesa, Mixx or Airtel (by reference),
    push payment, card, insurance or on account. Prescription and controlled medicines are sold at
    the pharmacist's till (`sales.dispense_rx`; a cashier may not dispense) against a whole
    prescription: prescriber and registration, reference, patient and a date within six months.
  - 10:00: a few returns. A refund is a manager's (`sales.refund`: the branch manager, else the
    owner), from their own shift, opened for it with a float when they have none. Only an
    over-the-counter line goes back to the shelf.
  - 20:00: tills close with a cash count.
  - 21:00, the back office: deliveries (some late or short), expiries, transfers, reorders, supplier
    payments, expenses, collections, claim batches, adjudication and remittances, month-end counts
    and period locks.
  - 23:00: the platform runs its subscription lifecycle, and pharmacies pay their invoices, pay
    late, or never pay.
- **Demand.** Each region has its own weight. The lake and coast regions buy more antimalarials in
  the December rains, Sundays are quiet, and paydays are busy. Wholesale prices rise 4% on 15 Jan.

### What the nightly checks prove

Every night for the focal pharmacies, and every Sunday and month end for all of them:

| Check | Compares |
|---|---|
| Ledger balanced | Debits with credits (`/accounts`) |
| Stock matches the world | Every shelf in the API with the world's own record of what it moved |
| Stock never negative | Every shelf |
| Inventory matches stock | Ledger account 1200 with the stock at cost (`/stock`) |
| Receivables | Ledger 1100 with what customers owe (`/receivables/totals`) |
| Payables | Ledger 2000 with what is owed to suppliers (`/suppliers/balances`) |
| Insurance | Ledger 1110 with the open claims |
| Sales report | `/reports/sales` for the day with the sales made, net of the day's returns |

Other checks run inline as the world works:

- **At each till close:** the API's expected cash equals the cash the till took, and the variance
  equals counted minus expected.
- **The day after each period lock:** a back-dated expense is refused.
- **Every night:** a pharmacy is suspended only after its grace period runs out unpaid, and
  paying what it owes brings it back.
- **Approvals:** when the API answers 403 `approval_required` (a refund, an expiry write-off, a
  count loss or a till difference above the pharmacy's limit; any controlled write-off), a second
  person approves on the same screen (`POST /approvals` with their sign-in and password, then the
  request again with `X-Approval`). The approver is an owner or a branch manager of that branch,
  never the requester, except a shop's owner when the API offers self-approval (nobody else
  there could approve; recorded as a self-approval). The first approval in each pharmacy also
  proves the API refuses self-approval where someone else could approve. Every focal pharmacy
  keeps a TZS 2,000 limit, so approvals and self-approvals happen every day.

A failure is written to `pharmacy-world/.data/findings.jsonl` and shown in the report. When a check
fails, find the root cause before trusting the count. One bug can fail hundreds of nightly checks.

### Bugs the world has found

| Found | Bug | Fixed in |
|---|---|---|
| Quarter 1 (Jan 2027 sim) | Receiving more of a batch at a new cost kept the old cost; the ledger's inventory drifted above stock at cost | `pharmacy-core-api` PR #6: weighted-average batch cost |
| Quarter 1 (Dec 2026 sim) | Simultaneous sign-ins of one person returned 409 `stale_version` | `pharmacy-core-api` PR #6: the sign-in update skips the version check |
| Chaos on main, 30 Nov 2026 | Erasing the biggest pharmacy (UZIMA, about 1.58 million rows) is refused after 30.2 s: `422 erase_refused: ERROR: canceling statement due to statement timeout`. The erasure runs in the ordinary 30 s statement limit, and the refusal carries the database's error text | Open: `pharmacy-core-api` #92 |
| QA run of 29 Nov 2026, traced 30 Nov | Every pharmacy's ledger Inventory sat above its stock at cost from 19–24 Jan 2027 (UZIMA TZS 1,243,100 by 27 Feb; 467 nightly failures, all `inventory-matches-stock`). The quarter was played on 19 Nov code, before PR #6: from 17 Jan the world re-received January lots at new supplier prices and the batch kept its old cost (the world's own `batch-cost-on-rereceipt` finding of 17 Jan). Every sale, receipt and return posts exactly its lines (checked: 72 UZIMA receipts, the sales of the jump days); the gap is units revalued at the old cost. It stopped growing once the API had PR #6 and never moved on main | Not a new bug: PR #6. Historical data, not corrected: the check records each pharmacy's gap once as a known baseline and then fails if it moves by a cent (QA-WORLD-4) |
| Batch 10 run (28 Dec 2026 sim) | Two claim rejections charged to one new patient at once both create the patient's receivable account; the second fails on `accounts_tenant_uid_customer_uid_key` and waits for the event's redelivery, so until then ledger 1100 is above what customers owe (TZS 500 in TUMAINI) | Batch 10: opening the account takes the customer's credit lock and reads again (ReceivableAccountRaceTest) |
| Stakeholder run (Apr 2027 sim, 6 Dec 2026) | A ledger posting claimed for resubmission and then lost is never delivered again: sale INV-HQ-055370 (TZS 500) never reached the journal and `/actuator/health` stays DOWN (QA-EVT-1) | Open: `pharmacy-core-api` #143 |
| Stakeholder run (Jun 2027 sim, 6 Dec 2026) | A cash refund larger than the drawer is accepted; expected cash goes negative and the till cannot be closed truthfully (QA-SALES-6) | Open, owner decision: `pharmacy-core-api` #144 |
| Stakeholder run (Jun 2027 sim, 6 Dec 2026) | Gap: no way to bank takings or move money between cash (1000), bank (1010) and mobile money (1020); payments overdraw bank and wallet silently (QA-FIN-10) | Open, owner decision: `pharmacy-core-api` #145 |

### The nightly checks (exact, since 30 Nov 2026)

Every comparison is to the cent; a red check makes `run` exit 1.

| Check | What must hold |
|---|---|
| `ledger-balanced` | debits = credits |
| `accounts-on-their-side` | cash, mobile money and inventory never in credit; payables, tax and vouchers never in debit (the bank may be overdrawn: the world never banks its cash) |
| `stock-matches-world`, `stock-never-negative` | every shelf holds what the world put there and took away |
| `inventory-matches-stock` | 1200 = stock at batch cost + stock in transit at batch cost, less the pharmacy's known baseline |
| `receivables-match-ledger` | 1100 = what customers owe − their unallocated credit |
| `payables-match-ledger` | 2000 = what is owed to suppliers |
| `insurance-matches-ledger` (deep) | 1110 = claims not yet paid |
| `sales-report-matches-world` | the day's sales report = the sales the world made, less refunds |
| `vouchers-match-ledger` | 2300 = the balances on active vouchers (focal pharmacies sell a gift voucher a day, so it is never 0 = 0) |
| `daily-balances-match-journal` | the daily balances read model = the journal (last 2 days) |
| `every-document-posted` (deep) | every document of the last 2 days has its journal entry |
| `vat-matches-ledger` (deep) | 2100 = the tax on every sale since the world began, net of returns (the sales, not the VAT report, which reads the same balances as the ledger) |
| `till-cash-at-close` | each shift closed today expects float + cash − change − cash refunds + voucher cash, and its variance is counted − expected |
| `controlled-register-matches-stock` (deep) | each controlled register's in − out = what is on hand at that branch |
| `billing-matches-subscription` (deep) | an invoice past due leaves the subscription PAST_DUE, past the grace SUSPENDED; with none, neither |

### Gotchas

- **Plan-gated reports.** The trial balance, stock valuation and balance sheet are Pro-only. The
  checks use `/accounts` and `/stock`, which every plan can read.
- **Scheduled jobs.** The subscription lifecycle, audit partitions and digests still fire on
  real-time cron. The world triggers the daily work itself (`POST /platform/subscriptions/run`
  with `asOf`).
- **Batches.** A batch number has one expiry date, so the world names manufacturer lots by month.
- **Phones.** The API keeps every phone in E.164 (`+255…`), turning a local number into it with the
  pharmacy's country code.
- **Roles.** Pharmacists sell and dispense but do not refund or adjust stock; store keepers and
  managers adjust; managers refund and approve. A shop whose owner is its only manager approves
  its own requests (`approval-self`).
- **List size.** List pages hold at most 100 items.
- **The web app's date.** "Today" is the browser's real date. Move the date pickers into the
  simulated quarter.
- **Posting lag.** Ledger postings run on the async reactions pool, so on a busy day the journal
  trails the sales by seconds to minutes. Before the 22:00 checks the world waits until every
  event publication of the last two days is complete ("books settled in Ns" on the day line;
  finding `events-unsettled` after 300 s).
- **Retention under the sim clock.** The retention job clamps its cutoff to `least(p_now, now())`
  (platform V7), so with the clock in 2027 it deletes nothing that is younger in real time. The
  retention checks pass without exercising deletion.
- **Transfers.** The sender cannot receive its own transfer (`receiver_is_sender`), and a
  pharmacist has no `inventory.transfer`. The world has a manager, store keeper or owner receive.
- **Restarting mid-day.** A day interrupted mid-way is replayed. That day's sales-report check is
  skipped, because the report also holds the first attempt's sales.

## A dedicated demo service (optional)

To fast-forward a pre-filled pharmacy in front of a client, run a **separate** service with its own
database:

```bash
SPRING_PROFILES_ACTIVE=sim
PHARMACY_SIM_ALLOWED=true          # without it the API refuses to start under sim
PHARMACY_SIM_START=2027-01-01T05:00:00Z
PHARMACY_SIM_CLOCKFILE=/data/sim-clock.txt
```

Root moves the clock (for example through month end, a trial running out, or claims ageing), and
everyone on that service sees the new date. Never point it at a database with real pharmacies, and
never set `PHARMACY_SIM_ALLOWED` on the main service.
