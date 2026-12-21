---
title: "Design a Loan Origination System"
description: "Design the system a lender uses to take a consumer loan from application to payout: async underwriting against flaky partners, manual review, e-sign, and disbursement that never pays twice."
tags: ["system-design", "interview"]
date: "2026-12-22"
---

> **TL;DR**: Low traffic (**10k applications/day**), high stakes. One Postgres, one service with a **state machine**, everything after submit runs **async** (state change + **outbox** in one transaction → queue → workers → partners). The effort goes into two places: **never disbursing twice** (persist intent first, deterministic idempotency key, reconciliation) and **isolating flaky partners** (per-partner queue, circuit breaker, shared rate limiter).

## 1. Requirements

### Clarifying questions

| Candidate asks | Interviewer answers |
|---|---|
| Does the scope start after payout, or include underwriting and approval? | **Before** payout: application → underwriting → decision → e-sign → **disbursement**. After payout is *Loan Servicing*, out of scope |
| Fixed-term installment loans, or revolving credit too? | Consumer **fixed-term installment** only |
| Fixed or variable rate? | **Fixed**. Compute just enough for the **offer** (amount, rate, term, estimated installment) |
| Do we collect repayments? | No. But we **disburse** via a bank / payment partner |
| One lender or SaaS for many? | **Single tenant** |
| Scale? | Ask for *applications*, not active loans: **10k/day**, **×5 during promotions**, ~**30%** approved |
| *(Estimation)* Partner rate limit? | Credit bureau allows **10 req/s** |

> The first question caught the biggest trap: half the other questions were about **servicing**. Ask scope first.

**Assumptions stated, not asked**: underwriting calls slow, unreliable external services (eKYC, credit bureau, anti-fraud). Most applications are decided automatically; borderline ones go to a human. E-sign can take days, so one application lives for days.

### Functional

- Customers submit an application (data + documents) and track its status.
- The system underwrites, decides approve / reject / **manual review**, and creates an **offer**.
- Staff review borderline applications.
- Customers accept and e-sign; the system **disburses** to their account.
- Offers **expire**; customers can **cancel**.

### Non-functional

| Requirement | Target | Why |
|---|---|---|
| No double disbursement | 0 duplicate transfers, even on retry | Real money, the most expensive bug here |
| Consistent state | Never both approved and rejected; **consistency** over availability for decisions | Credit decisions are legal records |
| No lost applications | Survive crashes, deploys, partner outages | The process spans days |
| Latency | Intake p99 < 500 ms; 90% of auto decisions within 1 min | Drop-off rate |
| Peak | 50k/day in promotions without rejecting intake | ×5 normal |
| Availability | 99.9% for **intake**, even when partners are down | Accept now, process later |
| Audit | Every decision stores its inputs and rule version | Explain to customers and regulators |
| Security | PII encrypted at rest and in transit, role-based access | ID documents |

**Out of scope**: interest accrual, repayment collection, dunning, revolving credit, multi-tenancy.

> Closing line: *"10k/day is low load, so I won't optimize for throughput. The focus is multi-day workflows that never lose state, unreliable integrations, and never paying out twice. Agreed?"*

## 2. Estimation

```text
Intake      10,000 / 86,400 s        ≈ 0.12 /s
Promotion   50,000 over ~10 h        ≈ 1.4 /s,  ×10 burst after a push ≈ 15 /s
Partner     3 calls per application  → burst ≈ 45 calls/s  vs bureau limit 10 /s
Payouts     30% approved             ≈ 3,000 /day (peak 15,000), < 1 /s
Data        10 KB × 10k/day          ≈ 36 GB/year
Documents   5 × 2 MB × 10k/day       ≈ 36 TB/year
In flight   10k/day × ~3 days        ≈ 30k (peak 150k)   (Little's law: L = λ × W)
```

| Number | Decision |
|---|---|
| ≤ 15 writes/s, 36 GB/year | **One Postgres primary + replica.** No sharding, no cache |
| 36 TB documents/year | **Object storage**, client uploads with a **presigned URL**; DB keeps metadata. Lifecycle to cold storage (70% are rejected) |
| Burst 15/s vs bureau 10/s | **Queue** between intake and underwriting + **our own rate limit** |
| 150k in-flight applications | Tiny. Workflow state lives **in the DB** |

## 3. Core Entities

```text
applicant    (id, national_id, full_name)
application  (id, applicant_id, amount, term_months, status, version)
check        (id, application_id, type, provider, result, raw_response_key)
decision     (id, application_id, outcome, decided_by, rule_version, input_snapshot, reason)
offer        (id, application_id, amount, rate, installment, expires_at, accepted_at)
disbursement (id, offer_id, idempotency_key, amount, status, bank_ref)
```

- `application.version`: **optimistic locking**, so two workers can't both move one application.
- `check`: partner results are stored, so retries don't call (and pay) again. Raw payload goes to object storage.
- `decision.rule_version` + `input_snapshot`: one row answers *"why was I rejected?"*. One application can have several decisions (rule → manual → human).
- `disbursement`: **`UNIQUE(offer_id)`**, so the database, not the code, guarantees one payout per offer.

Said out loud, not drawn: a `document` metadata table, a status-history table, `created_at` everywhere, `national_id` **encrypted** with a hash column for lookup.

## 4. API

```http
# Customer
POST /applications                  { amount, term_months, applicant_info } → 201 { id, status: "DRAFT" }
POST /applications/{id}/documents   { type, file_name }                     → 200 { document_id, upload_url }
POST /applications/{id}/submit                                              → 202 { status: "SUBMITTED" }
POST /applications/{id}/cancel                                              → 200
GET  /applications/{id}                                                     → 200 { status, offer? }
POST /offers/{id}/accept                                                    → 200 { signing_url } | 410 expired

# Reviewer
GET  /review/applications?status=MANUAL_REVIEW&cursor=…   → 200 { items[], next_cursor }
POST /review/applications/{id}/claim                       → 200 | 409 already claimed
POST /review/applications/{id}/decision  { outcome, reason, version } → 200 | 409 stale version

# Partner webhooks
POST /webhooks/checks/{provider}
POST /webhooks/esign
POST /webhooks/disbursements
```

- **`Idempotency-Key`** header on create, submit and accept: a double tap or retry gives one application.
- **Webhooks**: verify the HMAC signature, dedupe on the partner's event id, store, return 200 at once, process via the queue.
- **Auth**: `applicant_id` comes from the token; `GET /applications/{id}` checks ownership (else **IDOR**); `/review/*` needs a staff role.
- **Claims are leases** (`claimed_until`): if a reviewer walks away, the application returns to the queue.
- **No endpoint creates a payout.** Disbursement is triggered only internally, after the e-sign webhook.

## 5. High-Level Design

<figure class="diagram">
<svg viewBox="0 0 780 410" role="img" aria-label="Customer app and reviewer console call an API gateway, which routes to the application service holding the state machine. The service writes state and an outbox event in one Postgres transaction. An outbox relay publishes to queues with a dead-letter queue. Workers, using a shared rate limiter and circuit breaker, call the eKYC and credit bureau, the e-sign provider and the bank. Partners call back through webhooks to the gateway. Documents go straight from clients to object storage via presigned URLs. After disbursement an event hands the loan to servicing.">
  <defs><marker id="arr-los" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="arrowhead" d="M0,0 L10,5 L0,10z"/></marker></defs>
  <rect class="box" x="20" y="110" width="120" height="40" rx="6"/><text x="80" y="135" text-anchor="middle" class="title">Customer app</text>
  <rect class="box" x="20" y="180" width="120" height="40" rx="6"/><text x="80" y="205" text-anchor="middle" class="title">Reviewer console</text>
  <rect class="box muted" x="20" y="330" width="120" height="44" rx="6"/><text x="80" y="357" text-anchor="middle" class="small">Object storage</text>
  <path class="line dashed" d="M80 220 V328" marker-end="url(#arr-los)"/><text x="88" y="280" class="small">presigned PUT</text>
  <rect class="box" x="170" y="90" width="90" height="200" rx="8"/><text x="215" y="180" text-anchor="middle" class="title">API</text><text x="215" y="197" text-anchor="middle" class="title">gateway</text><text x="215" y="216" text-anchor="middle" class="small">auth · limits</text>
  <path class="line" d="M140 130 H168 M140 200 H168" marker-end="url(#arr-los)"/>
  <rect class="box accent" x="300" y="150" width="150" height="60" rx="8"/><text x="375" y="176" text-anchor="middle" class="title">Application svc</text><text x="375" y="194" text-anchor="middle" class="small">API + state machine</text>
  <path class="line" d="M260 180 H298" marker-end="url(#arr-los)"/>
  <rect class="box" x="300" y="290" width="150" height="60" rx="8"/><text x="375" y="316" text-anchor="middle" class="title">Postgres</text><text x="375" y="334" text-anchor="middle" class="small">state + outbox (1 tx)</text>
  <path class="line" d="M375 210 V288" marker-end="url(#arr-los)"/>
  <rect class="box" x="490" y="290" width="100" height="40" rx="6"/><text x="540" y="315" text-anchor="middle" class="small">Outbox relay</text>
  <path class="line" d="M450 310 H488" marker-end="url(#arr-los)"/>
  <rect class="box" x="490" y="180" width="100" height="40" rx="6"/><text x="540" y="205" text-anchor="middle" class="small">Queues + DLQ</text>
  <path class="line" d="M540 290 V222" marker-end="url(#arr-los)"/>
  <rect class="box ok" x="490" y="70" width="100" height="60" rx="6"/><text x="540" y="96" text-anchor="middle" class="title">Workers</text><text x="540" y="114" text-anchor="middle" class="small">limiter · breaker</text>
  <path class="line" d="M540 180 V132" marker-end="url(#arr-los)"/>
  <path class="line dashed" d="M490 110 L452 158" marker-end="url(#arr-los)"/><text x="405" y="135" class="small">results</text>
  <rect class="box" x="640" y="25" width="125" height="44" rx="6"/><text x="702" y="51" text-anchor="middle" class="small">eKYC · Bureau</text>
  <rect class="box" x="640" y="95" width="125" height="44" rx="6"/><text x="702" y="121" text-anchor="middle" class="small">E-sign</text>
  <rect class="box" x="640" y="165" width="125" height="44" rx="6"/><text x="702" y="191" text-anchor="middle" class="small">Bank</text>
  <path class="line" d="M590 85 L638 50 M590 100 L638 112 M590 118 L638 180" marker-end="url(#arr-los)"/>
  <rect class="box muted" x="640" y="300" width="125" height="44" rx="6"/><text x="702" y="326" text-anchor="middle" class="small">Loan Servicing</text>
  <path class="line" d="M590 316 L638 322" marker-end="url(#arr-los)"/>
  <path class="line dashed" d="M640 60 H615 M640 130 H615 M640 200 H615 V395 H215 V292" marker-end="url(#arr-los)"/>
  <text x="420" y="390" text-anchor="middle" class="small">webhooks: HMAC, dedupe on event id</text>
</svg>
<figcaption>Intake is synchronous and cheap. Everything after submit is async, driven by outbox events.</figcaption>
</figure>

### Walk one application through

1. Customer creates a draft, uploads documents straight to object storage, presses **submit**.
2. Application service sets `SUBMITTED` **and writes an outbox event in the same transaction**, returns `202`. No "DB says submitted but the queue never heard" gap.
3. Relay publishes → worker calls eKYC and the bureau (rate limited), stores `check` rows, runs rules → **approve / reject / manual review**.
4. Approved → offer. Customer accepts and signs at the e-sign provider; its webhook moves the application to `SIGNED`.
5. `SIGNED` triggers the disbursement worker: **commit the disbursement row first**, then call the bank with the idempotency key.
6. The bank webhook moves it to `DISBURSED`; an event hands the loan to **Servicing**.

```text
DRAFT → SUBMITTED → CHECKING → APPROVED → OFFERED → SIGNED → DISBURSING → DISBURSED
                              ↘ MANUAL_REVIEW ↗      ↘ EXPIRED
                              ↘ REJECTED            (CANCELLED from any pre-SIGNED state)
```

Every transition is a **conditional update** (`WHERE status = ? AND version = ?`). Out-of-order or duplicate webhooks that don't match the current state are rejected, not applied.

## 6. Deep Dives

### 6.1 Bank call times out: did the money move?

**Timeout = unknown, not failure.** Never create a new order.

```text
disbursement.status: PENDING → SENT → UNKNOWN → SUCCEEDED | FAILED
```

1. **Persist intent first**: commit the `disbursement` row (key derived from `offer_id`, `UNIQUE(offer_id)`) before calling the bank.
2. **Retry with the same key and the same bank reference**: the bank rejects the duplicate instead of paying twice.
3. Bank has no idempotency → **query by reference**, and resend only when it confirms there is no order.
4. **Don't forget it**: a sweeper (`SELECT … FOR UPDATE SKIP LOCKED`) re-queries stuck rows, alongside webhooks; **end-of-day reconciliation** against the bank statement catches anything left.

**The follow-up: "not found", but the original request is still inside the bank.**
- Always resend with the **original reference**, never a new one.
- "Not found" is only final after the bank's **maximum processing window + margin**. If the API supports an **execution expiry** on the order, set it: after it, the original can never execute.
- No guarantee from the bank → **don't auto-resend**. Stay `UNKNOWN` until the **statement** (the final truth) confirms it, then resend automatically or with human approval.
- Bank idempotency keys usually expire (e.g. 24 h). A retry after that window must query first.
- Reconciliation mismatch → alert ops. **Never auto-fix money.**

> *"If the bank doesn't dedupe, the risk can't go to zero. I trade it for latency: the customer waits until tomorrow, the money never moves twice."*

### 6.2 Credit bureau down for 2 hours during a promotion

| Concern | Design |
|---|---|
| Customers | Intake doesn't depend on the bureau: still `202`, status "under review". Other checks keep running |
| Queue | **Separate queue per partner**, so the backlog doesn't block other steps |
| Retries | **Circuit breaker** stops consuming and probes every 30 s, so messages don't burn retries into the DLQ |
| Backlog | 1.4/s × 7,200 s ≈ **10k messages**. Small |
| "90% in 1 min" | **Not met during the outage, and we don't pretend.** Never auto-approve without a score. It's an SLO with an **error budget** |
| Reduce impact | Reuse a still-valid recent report (check regulation + consent), fallback bureau if business allows, show an estimated wait |
| Recovery | **Shared token bucket** at 10 req/s (more workers ≠ more traffic), ramp up slowly, honor `429 Retry-After`, retry with **jitter** |
| Drain time | 10k ÷ (10 − 1.4) ≈ **20 min**. Skip cancelled applications |

Trade-offs worth saying:
- **Oldest first vs newest first**: FIFO is fair; LIFO saves customers who can still hit the 1-minute target.
- **Shared limiter in Redis**: if Redis is down, **fail closed** (pause bureau calls).
- **Alert on the age of the oldest message**, not just queue length. That's what the customer feels.

## 7. Wrap-up

**Recap**: low load, high correctness, so keep it simple. One service + state machine on Postgres; async after submit via outbox; documents in object storage. Effort spent on no-double-payout and partner isolation.

**Bottlenecks today**: bureau's 10 req/s, manual review team capacity, single DB primary (lots of headroom).

**Residual risks**

| Risk | Mitigation |
|---|---|
| Bank doesn't dedupe | Trade risk for latency; reconciliation as last line |
| Applications silently stuck in a state | Monitor **time-in-state**, alert past a threshold |
| Bad rule change mis-decides in bulk | Rule versions; re-run decisions on stored snapshots |

**At 10× load** (500k/day in promotions, ~14/s)

| Breaks | Why | Fix |
|---|---|---|
| 1. Credit bureau | 14/s in, 10/s out, the queue never drains | Cheap rules first to reject early, reuse valid reports, second bureau or higher limit |
| 2. Manual review | 10× borderline cases | Raise the auto-decision rate |
| 3. Object storage | ~360 TB/year | Cold tier for old documents |
| Not yet: database | ~150 writes/s burst, 360 GB/year | Time partitioning, read replica for the console; still no sharding |

**Next with more time**: managing and rolling out rule versions (shadow mode, canary).

## Common mistakes

- **Designing servicing** (interest, collections) when the question is origination. Ask scope first.
- **Promising "exactly-once" payouts.** It's at-least-once + idempotency + reconciliation.
- **Treating a timeout as failure** and creating a new transfer.
- **Writing the state and publishing to the queue separately** instead of an outbox.
- **Calling partners synchronously in the submit request.** Intake then dies with the bureau.
- **Retrying a dead partner into the DLQ** instead of opening a circuit breaker.
- **Per-worker rate limits**: scaling workers then floods the partner.
- **Sharding or caching** at 0.12 writes/s.
