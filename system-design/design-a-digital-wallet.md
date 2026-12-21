---
title: "Design a Digital Wallet"
description: "Design a stored-value e-wallet (MoMo / ZaloPay style): top-up, P2P transfer and withdrawal on a double-entry ledger that never goes negative, never double-spends, and reconciles with the bank."
tags: ["system-design", "interview"]
date: "2026-12-22"
---

> **TL;DR**: A **double-entry, append-only ledger** is the source of truth; wallet balance is derived. Top-up and withdrawal are just transfers between a user wallet and a **system wallet**, so one mechanism handles all three flows. No negative balance via a **conditional atomic update**; no duplicates via **idempotency keys**; no lost money via **outbox** + an **in-transit wallet**. Start on one primary, partitioned by `wallet_id`; when forced to shard, cross-shard P2P becomes a **saga: debit first, credit later**.

## 1. Requirements

### Clarifying questions

| Candidate asks | Interviewer answers |
|---|---|
| Top-up, P2P, withdraw only, or merchant / QR / bills too? | **Top-up, P2P, withdraw.** Merchant, QR, bills out of scope |
| Stored value, or a pass-through to cards / bank accounts? | **Stored value.** All users' real money sits in one **pooled (trust) account** at a partner bank |
| Multi-currency? | **VND only** |
| Top-up / withdraw: sync or async? | Via bank / PSP. Top-up usually seconds, **final result by webhook**. Withdraw **async**, minutes to hours |
| Scale, read/write ratio? | **50M users, 10M DAU, 20M transactions/day**, mostly P2P. Peak **×10** (Tết, payday). Reads : writes ≈ **10 : 1** |
| *Assumption*: never negative, no double-spend, reject rather than be wrong. OK? | **Yes** |

**Assumptions stated**: KYC, fraud and transaction limits live in other systems (we call them before money moves). One VND wallet per user. P2P is internal and never touches the bank; only top-up and withdraw change the pooled account.

### Functional

- Top up from a bank into the wallet.
- P2P transfer between wallets, result immediately.
- Withdraw to a bank account.
- View balance and transaction history.

### Non-functional

| Requirement | Target | Why |
|---|---|---|
| Correctness | Never negative, no double-spend; strong consistency on the money path | Reject rather than be wrong |
| Conservation | Sum of wallets = pooled account, **after in-transit items, at a cut-off** | Regulation on trust accounts |
| Idempotency | Retries and duplicate webhooks never create a second transaction | Mobile networks, async partners |
| Durability | RPO = 0 for any transaction reported successful | It's users' money |
| Latency | P2P p99 < 1 s; balance read p99 < 200 ms | Feels instant |
| Availability | Reads 99.99%; writes 99.95%, **reject when unsure** | Correctness over availability on writes |
| Scale | ~230 TPS avg, ~2,300 TPS peak; reads ×10 | 20M/day, ×10 peak |
| Audit | Every balance change traces to a ledger entry; no update / delete; years of retention | Users and regulators |

**Out of scope**: merchant payments, QR, bills, FX. Wrong-recipient refunds are done with a **reversing entry**, never by editing.

## 2. Estimation

```text
Writes   20M / 86,400        ≈ 230 TPS     peak ×10 ≈ 2,300 TPS
Reads    ×10                                 peak    ≈ 23,000 QPS
Storage  1 tx + 2 entries ≈ 1.2 KB with indexes
         20M × 1.2 KB        ≈ 24 GB/day  ≈ 8.8 TB/year, 14.6 B ledger rows/year
Wallets  50M × 200 B         ≈ 10 GB   (the hot data is tiny)
```

Assumed capacity at 65% utilization (real numbers come from a load test):

| Tier | Math | Result |
|---|---|---|
| App servers (~1k RPS each) | 25,000 / 1,000 / 0.65 | ~40 stateless instances |
| Primary (~2k money TPS, sync replica) | 2,300 / 2,000 / 0.65 | **~1.8**: one primary is short at Tết peak |
| Replicas (~10k QPS each) | 23,000 / 10,000 / 0.65 | ~3.5 replicas or a cache |

**Hot spots**: system wallets (every top-up / withdraw touches the pooled account, ~460 writes/s on one row at peak) and very popular receiving wallets. Normal users are not hot: 2 transactions per user per day.

### Shard now?

Two problems were tangled together:
- **8.8 TB/year** is append-only history → **partition by month, archive**. No sharding needed.
- The **hot data is a 10 GB wallet table**. The only real pressure is 2,300 TPS at peak, **1.8×** an assumed limit.

Sharding by `wallet_id` makes **~94% of P2P cross-shard** (15/16 with 16 shards), turning cheap local transactions into distributed ones. **Decision: don't shard yet.** Scale up, queue top-up / withdraw at peak, and design every table keyed by `wallet_id` so sharding is possible later. If you do shard, use **many logical shards** (e.g. 1,024) mapped onto few physical nodes.

## 3. Core Entities

```text
wallet       (id, user_id, type, balance, status)
transaction  (id, user_id, idempotency_key, type, from_wallet_id, to_wallet_id,
              amount, status, provider, external_ref)
ledger_entry (id, transaction_id, wallet_id, direction, amount, balance_after, created_at)
```

- **Double-entry**: every transaction produces ≥ 2 entries, debits = credits. The ledger is the truth; `wallet.balance` is derived and updated **in the same DB transaction**.
- `wallet.type = USER | SYSTEM`. **System wallets**: pooled account, **in-transit**, fees, suspense. Top-up and withdraw are just transfers to / from them.
- **USER wallets**: `balance` updated atomically, `balance_after` filled (rebuild any point in time).
- **SYSTEM wallets**: no running balance (it would be a 460 writes/s hot row). `balance_after` is null; balance = snapshot + entries since.
- `UNIQUE(user_id, idempotency_key)` for API retries, `UNIQUE(provider, external_ref)` for webhook duplicates.
- `amount` is an **integer in đồng**, never float. `ledger_entry` is append-only, partitioned by month; mistakes are fixed with reversing entries.

No `version` column: the balance check *is* the update.

```sql
UPDATE wallet SET balance = balance - :x
WHERE id = :id AND balance >= :x;      -- 0 rows → INSUFFICIENT_FUNDS
```

Optimistic locking would cause **retry storms** on popular wallets; credits are just `balance = balance + :x`.

## 4. API

```http
POST /v1/topups          Idempotency-Key  { amount, source_id }        → 202 { transaction_id, status: "PENDING", payment_url }
POST /v1/transfers       Idempotency-Key  { to, amount, note }         → 200 COMPLETED | 202 PROCESSING
                                                                        | 422 INSUFFICIENT_FUNDS | 409 key reused with different body
POST /v1/withdrawals     Idempotency-Key  { amount, bank_account_id }  → 202 { transaction_id, status: "PENDING", balance }
GET  /v1/recipients?phone=…                                            → 200 { wallet_id, display_name }
GET  /v1/wallet                                                        → 200 { balance, as_of }
GET  /v1/transactions?cursor=&limit=&type=                             → 200 { items[], next_cursor }
GET  /v1/transactions/{id}                                             → 200 { type, amount, status }

POST /webhooks/{provider}/topups
POST /webhooks/{provider}/payouts                                      → 200 right after recording
```

- **Source wallet comes from the token**, never the body.
- Same key + same body → replay the first result; same key + different body → `409`.
- **When the balance changes** is the core difference:

| Flow | Balance changes | Why |
|---|---|---|
| P2P | Immediately, one local transaction | Internal, nothing external to wait for |
| Withdraw | **Debit first** (to in-transit), reverse if the bank fails | User can't spend money that's leaving |
| Top-up | **Only when the webhook confirms** | Never credit money that hasn't arrived |

> *"Never let a user spend money the system isn't sure it has."*

- The **displayed balance** reads from a replica / cache with `as_of`; the real check is the conditional `UPDATE` on the primary.
- Webhooks: HMAC signature, dedupe on `(provider, external_ref)`, conditional state updates so duplicates and out-of-order calls are harmless. A sweeper **polls the PSP** for long-`PENDING` transactions.
- Transfers and withdrawals require PIN / OTP at the gateway. `GET /recipients` shows the recipient's name before sending: the cheapest fix for wrong-recipient transfers.

## 5. High-Level Design

<figure class="diagram">
<svg viewBox="0 0 780 350" role="img" aria-label="Client app calls the API gateway, which routes to a stateless wallet service. The wallet service writes to the ledger database primary with a synchronous replica, and reads history and displayed balance from a read replica. An outbox relay publishes ledger events to a message queue consumed by a notification service and a payout worker. The payout worker calls the bank or PSP and writes results back to the ledger. The bank sends webhooks back to the gateway.">
  <defs><marker id="arr-wallet" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="arrowhead" d="M0,0 L10,5 L0,10z"/></marker></defs>
  <rect class="box" x="20" y="150" width="90" height="44" rx="6"/><text x="65" y="177" text-anchor="middle" class="title">Client</text>
  <rect class="box" x="135" y="110" width="95" height="120" rx="8"/><text x="182" y="160" text-anchor="middle" class="title">API GW</text><text x="182" y="178" text-anchor="middle" class="small">auth · PIN/OTP</text><text x="182" y="194" text-anchor="middle" class="small">webhooks</text>
  <path class="line" d="M110 172 H133" marker-end="url(#arr-wallet)"/>
  <rect class="box accent" x="255" y="140" width="115" height="60" rx="8"/><text x="312" y="166" text-anchor="middle" class="title">Wallet svc</text><text x="312" y="184" text-anchor="middle" class="small">stateless, ~40</text>
  <path class="line" d="M230 170 H253" marker-end="url(#arr-wallet)"/>
  <rect class="box" x="395" y="90" width="120" height="50" rx="8"/><text x="455" y="112" text-anchor="middle" class="title">Ledger DB</text><text x="455" y="129" text-anchor="middle" class="small">primary + sync replica</text>
  <rect class="box muted" x="395" y="220" width="120" height="50" rx="8"/><text x="455" y="242" text-anchor="middle" class="small">Read replica</text><text x="455" y="259" text-anchor="middle" class="small">history + shown balance</text>
  <path class="line" d="M370 155 L393 125 M370 185 L393 235" marker-end="url(#arr-wallet)"/>
  <rect class="box" x="540" y="90" width="90" height="50" rx="6"/><text x="585" y="120" text-anchor="middle" class="small">Outbox relay</text>
  <path class="line" d="M515 115 H538" marker-end="url(#arr-wallet)"/>
  <rect class="box" x="655" y="90" width="110" height="50" rx="6"/><text x="710" y="120" text-anchor="middle" class="small">Message Q</text>
  <path class="line" d="M630 115 H653" marker-end="url(#arr-wallet)"/>
  <rect class="box" x="655" y="15" width="110" height="40" rx="6"/><text x="710" y="40" text-anchor="middle" class="small">Notification</text>
  <path class="line" d="M710 90 V57" marker-end="url(#arr-wallet)"/>
  <rect class="box ok" x="655" y="190" width="110" height="44" rx="6"/><text x="710" y="217" text-anchor="middle" class="small">Payout worker</text>
  <path class="line" d="M710 140 V188" marker-end="url(#arr-wallet)"/>
  <path class="line dashed" d="M655 210 H470 V142" marker-end="url(#arr-wallet)"/>
  <rect class="box" x="655" y="290" width="110" height="44" rx="6"/><text x="710" y="317" text-anchor="middle" class="small">Bank / PSP</text>
  <path class="line" d="M710 234 V288" marker-end="url(#arr-wallet)"/>
  <path class="line dashed" d="M655 312 H182 V232" marker-end="url(#arr-wallet)"/>
  <text x="420" y="306" text-anchor="middle" class="small">webhooks (HMAC, dedupe on provider + external_ref)</text>
</svg>
<figcaption>One wallet service, one ledger. Every intermediate state lives in the ledger, not in a process's memory.</figcaption>
</figure>

### P2P transfer (one DB, synchronous)

One local transaction, all or nothing:
1. Insert `transaction`. Hits `UNIQUE(user_id, key)` → return the first result.
2. Conditional debit of sender; 0 rows → rollback, `422`.
3. Credit receiver. **Lock both wallets in ascending id order** (no deadlock when A→B and B→A run together).
4. Two `ledger_entry` rows with `balance_after`.
5. `status = COMPLETED` + outbox `TransferCompleted`.
6. Commit, wait for the **sync replica**, return `200` with the new balance.

### Withdrawal (async, via bank)

1. One transaction: insert `WITHDRAW/PENDING`, debit user → credit **in-transit**, entries, outbox `WithdrawalRequested`. Return `202`.
2. Payout worker sends to the bank with `transaction_id` as the idempotency key, stores `external_ref`.
3. Webhook:
   - success → in-transit → pooled, `COMPLETED`;
   - failure → reversing entry in-transit → user, `FAILED`.
4. Bank **timeout = unknown, not failure**: never create a new payout. Same handling as [Loan Origination](/system-design/design-a-loan-origination-system) §6.1.

Top-up is the mirror: `PENDING` first, credit only on a successful webhook.

## 6. Deep Dives

### 6.1 Forced to shard: P2P across two shards

A is on shard 1, B on shard 7. There is no shared ACID transaction.

| Option | Pros | Cons | Verdict |
|---|---|---|---|
| 2PC | Truly atomic | Holds locks on money rows across network round trips; coordinator dies → locks hang; applies to ~94% of traffic | Reject |
| TCC (reserve → confirm → cancel) | Fits when both sides can refuse | Three phases, more states | For limit-constrained wallets only |
| **Saga: debit first, credit later, via outbox** | Each step is a local transaction, no cross-shard locks | Not instantly atomic; money in transit briefly | **Choose** |

**Order matters: debit first, credit later.** The reverse order mints money if the debit fails.

<figure class="diagram">
<svg viewBox="0 0 780 170" role="img" aria-label="Shard 1 runs a local transaction that debits A, credits its in-transit wallet and writes a CreditRequested outbox row. A fast synchronous path and a retrying outbox relay both deliver the credit to shard 7, which dedupes on transfer id, checks limits, debits its in-transit wallet and credits B, then acknowledges completed or rejected back to shard 1.">
  <defs><marker id="arr-saga" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="arrowhead" d="M0,0 L10,5 L0,10z"/></marker></defs>
  <rect class="box accent" x="20" y="30" width="290" height="110" rx="8"/>
  <text x="165" y="55" text-anchor="middle" class="title">Shard 1 · local tx</text>
  <text x="165" y="80" text-anchor="middle" class="small">debit A (balance ≥ x)</text>
  <text x="165" y="100" text-anchor="middle" class="small">credit in-transit</text>
  <text x="165" y="120" text-anchor="middle" class="small">outbox CreditRequested</text>
  <rect class="box ok" x="470" y="30" width="290" height="110" rx="8"/>
  <text x="615" y="55" text-anchor="middle" class="title">Shard 7 · local tx</text>
  <text x="615" y="80" text-anchor="middle" class="small">insert transfer_id (UNIQUE)</text>
  <text x="615" y="100" text-anchor="middle" class="small">balance + x ≤ limit → credit B</text>
  <text x="615" y="120" text-anchor="middle" class="small">debit in-transit</text>
  <path class="line" d="M310 62 H468" marker-end="url(#arr-saga)"/><text x="390" y="55" text-anchor="middle" class="small">fast path (sync)</text>
  <path class="line dashed" d="M310 92 H468" marker-end="url(#arr-saga)"/><text x="390" y="85" text-anchor="middle" class="small">relay retry</text>
  <path class="line" d="M468 122 H312" marker-end="url(#arr-saga)"/><text x="390" y="115" text-anchor="middle" class="small">ack</text>
  <text x="390" y="160" text-anchor="middle" class="small">COMPLETED, or REJECTED → reversing entry back to A</text>
</svg>
<figcaption>Two local transactions joined by an outbox. The money is always in the ledger, even mid-flight.</figcaption>
</figure>

| Crash point | Money | Recovery |
|---|---|---|
| Before shard 1 commits | Nothing happened | Client retries with the same key |
| After debit, before credit | In shard 1's in-transit wallet | Relay redelivers from outbox |
| Credited, ack lost | Arrived | Redelivery hits `transfer_id` UNIQUE, no second credit |
| B frozen / over KYC limit | In transit | Shard 7 returns `REJECTED`; shard 1 reverses to A (idempotent on `transfer_id`) |

- **Not lost**: the debit and the outbox row commit together.
- **Not minted**: the credit dedupes on `transfer_id`.
- **Provable**: the sum of in-transit wallets across shards = the sum of unfinished transfers. Alert on `DEBITED` older than a few seconds.
- The credit **can** be refused for business reasons (KYC balance / monthly receive limits). A pre-check only reduces it; the real check is `balance + :x <= :limit` plus the monthly counter **inside shard 7's transaction**. If rejections are frequent for low-KYC wallets, use **TCC for that segment only** (reserve limit on B first).
- **Status**: wait a few hundred ms for the fast path → `200 COMPLETED`; otherwise `202 PROCESSING`, final state via push. Lifecycle: `PENDING → DEBITED (PROCESSING) → COMPLETED | REVERSED`.

> *"Taking back a 'success' costs far more than honestly showing 'processing'."*

Same-shard transfers (~6%) stay on the local ACID path. Event sourcing is the other common ledger design (Alex Xu, Vol. 2).

### 6.2 Reconciliation: 2,000,000đ off on the morning after Tết

**Three layers**, each catches a different failure:

| Layer | Checks | Catches |
|---|---|---|
| Internal | debits = credits per transaction; wallet balance = sum of entries; sum of wallets = pooled wallet in the ledger | Our bugs |
| Per transaction | each top-up / withdraw ↔ statement line by `external_ref` | Lost webhooks, double payouts |
| Balance | pooled wallet in ledger vs bank statement balance **at the same cut-off**, minus in-transit | Anything left |

**Finding the 2M:**
1. **Which equation broke?** Internal balanced → the gap is between us and the bank. Otherwise it's our bug.
2. **Which direction?** Bank has **more** → a top-up arrived but its webhook was lost. Bank has **less** → a withdrawal paid twice.
3. **List unmatched items**, drop timing-only differences; the rest is usually one or two lines summing to 2M.
4. Internal bug → **bisect by shard, then by hour**. The ledger is append-only, so any point in time can be rebuilt.

Rules:
- **Never edit balances.** Post an **adjustment entry with human approval**.
- Unmatched items go to a **suspense** system wallet while investigated, so the ledger stays balanced.
- Book **bank fees and interest** as entries; they're the most common small gap.
- Use the **same cut-off** on both sides (bank cut-off 23:00, T+1 over Tết), or every day looks wrong.
- Reconcile more often at peak and **poll the bank** for pending top-ups instead of only waiting for webhooks.

## 7. Wrap-up

**Recap**: three tables, a double-entry append-only ledger, system wallets for top-up / withdraw, conditional atomic updates, idempotency at every entry point, outbox for every event.

**Trade-offs chosen**:
- Correctness over availability on writes: when unsure, reject.
- Not sharded yet, but keyed by `wallet_id` with a clear trigger.
- When sharded: saga over 2PC, accepting in-transit money and a `PROCESSING` state.
- Displayed balance from a replica, slightly stale.

**Bottlenecks**: ledger primary at Tết peak, hot system / receiving wallets, bank / PSP limits and outages.

**Residual risks**

| Risk | Mitigation |
|---|---|
| Lost webhook, bank double payout | Only reconciliation finds it, so reconcile often |
| Cross-shard transfer stuck in `DEBITED` | Sweeper + alert on in-transit wallets |
| KYC limits reject the credit | Reversal branch; TCC for the affected segment |

**At 10× load** (23,000 TPS peak, 230,000 read QPS)

| Breaks | Fix |
|---|---|
| 1. Ledger primary: 23,000 / (2,000 × 0.65) ≈ 18 primaries | Shard by `wallet_id` (logical shards), P2P → saga |
| 2. System and hot wallets | No running balance, batch credits, sub-accounts |
| 3. Bank / PSP limits | Queues, shared rate limiter, more partners |
| 4. Reads and storage | Cache in front of replicas; monthly partitions, cold storage |

**Not covered**: hot receiving wallets in depth, fraud and limits, **zero-downtime migration when turning on sharding**.

> *"Correctness first: every đồng, including money in transit, lives in the ledger and reconciles with the bank. Scale is prepared, but switched on only when measured numbers demand it."*

## Common mistakes

- **Storing only a balance** column, no ledger. Nothing to audit or reconcile.
- **Read balance, check in code, then write**: two concurrent requests both pass. Use the conditional `UPDATE`.
- **Floats for money.**
- **Crediting a top-up when the API call returns** instead of on the confirmed webhook.
- **Treating top-up / withdraw as special cases** instead of transfers with system wallets.
- **Running balance on the pooled account row**: a hot row every top-up and withdraw fights over.
- **Sharding by reflex**, turning 94% of transfers into distributed transactions for a 1.8× problem.
- **2PC across shards** on the money path.
- **Credit first, debit later** in a saga: a failed debit mints money.
- **"Success" before the credit lands**, then a refund.
- **Editing balances to fix reconciliation** instead of adjustment entries.
