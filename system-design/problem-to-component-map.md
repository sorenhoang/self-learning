---
title: "Problem to Component Map"
description: "A mind map of which component to add for which problem: traffic and scale, reliability, data and features, security and operations."
tags: ["system-design", "interview"]
date: "2026-12-20"
---

> **TL;DR**: Never add a component because it sounds impressive. Add it **only when its problem shows up**: *"problem A appears → I consider solution B"*. Start simple, spot the bottleneck, then pick from this map.

## How to use it in an interview

Think out loud in the form **problem → component → trade-off**, and ask before adding it:

```text
"Reads are ~100× writes and the DB is the bottleneck  (problem)
 → I'd add a read-through cache in front of it        (component)
 → cost: stale data, so I'll set a TTL. OK with you?" (trade-off + check-in)
```

Example from [Design a URL Shortener](/system-design/design-a-url-shortener): *read-heavy* → cache + separate read path; *unique short codes* → global counter (ID generator); *500 GB fits on one node* → **no** sharding yet.

## The map

<figure class="diagram">
<svg viewBox="0 0 780 640" role="img" aria-label="Mind map: a problem branches into four groups (traffic and scale, reliability, data and features, security and operations); each group lists problems and the component that solves each.">
  <rect class="box" x="20" y="294" width="110" height="44" rx="10"/><text x="75" y="321" text-anchor="middle" class="title">Problem?</text>
  <path class="line" d="M130 316 C150 316 150 64 170 64"/>
  <rect class="box accent" x="170" y="46" width="150" height="36" rx="8"/><text x="245" y="69" text-anchor="middle" class="title">Traffic &amp; scale</text>
  <path class="line" d="M320 64 C335 64 335 20 348 20"/><text x="352" y="24">Read-heavy DB → <tspan font-weight="700">read replicas, CQRS</tspan></text>
  <path class="line" d="M320 64 C335 64 335 42 348 42"/><text x="352" y="46">Write volume → <tspan font-weight="700">sharding</tspan></text>
  <path class="line" d="M320 64 C335 64 335 64 348 64"/><text x="352" y="68">Hot keys / stampede → <tspan font-weight="700">coalescing, jittered TTL</tspan></text>
  <path class="line" d="M320 64 C335 64 335 86 348 86"/><text x="352" y="90">Multi-region users → <tspan font-weight="700">geo-DNS, replication</tspan></text>
  <path class="line" d="M320 64 C335 64 335 108 348 108"/><text x="352" y="112">Traffic spikes → <tspan font-weight="700">waiting room, queue levelling</tspan></text>
  <path class="line" d="M130 316 C150 316 150 199 170 199"/>
  <rect class="box bad" x="170" y="181" width="150" height="36" rx="8"/><text x="245" y="204" text-anchor="middle" class="title">Reliability</text>
  <path class="line" d="M320 199 C335 199 335 144 348 144"/><text x="352" y="148">Slow dependency → <tspan font-weight="700">circuit breaker, timeouts</tspan></text>
  <path class="line" d="M320 199 C335 199 335 166 348 166"/><text x="352" y="170">Retry duplicates → <tspan font-weight="700">idempotency keys</tspan></text>
  <path class="line" d="M320 199 C335 199 335 188 348 188"/><text x="352" y="192">DB write vs event → <tspan font-weight="700">outbox + CDC</tspan></text>
  <path class="line" d="M320 199 C335 199 335 210 348 210"/><text x="352" y="214">Cross-service txn → <tspan font-weight="700">saga / workflow engine</tspan></text>
  <path class="line" d="M320 199 C335 199 335 232 348 232"/><text x="352" y="236">Failing messages → <tspan font-weight="700">DLQ + replay</tspan></text>
  <path class="line" d="M320 199 C335 199 335 254 348 254"/><text x="352" y="258">Abuse / noisy tenant → <tspan font-weight="700">rate limiter, quotas</tspan></text>
  <path class="line" d="M130 316 C150 316 150 378 170 378"/>
  <rect class="box ok" x="170" y="360" width="150" height="36" rx="8"/><text x="245" y="383" text-anchor="middle" class="title">Data &amp; features</text>
  <path class="line" d="M320 378 C335 378 335 290 348 290"/><text x="352" y="294">Real-time updates → <tspan font-weight="700">WebSocket/SSE + pub/sub</tspan></text>
  <path class="line" d="M320 378 C335 378 335 312 348 312"/><text x="352" y="316">Delayed work → <tspan font-weight="700">scheduler, delay queue</tspan></text>
  <path class="line" d="M320 378 C335 378 335 334 348 334"/><text x="352" y="338">Large uploads → <tspan font-weight="700">pre-signed multipart</tspan></text>
  <path class="line" d="M320 378 C335 378 335 356 348 356"/><text x="352" y="360">Analytics → <tspan font-weight="700">stream processing, OLAP</tspan></text>
  <path class="line" d="M320 378 C335 378 335 378 348 378"/><text x="352" y="382">Feeds → <tspan font-weight="700">fan-out + timeline cache</tspan></text>
  <path class="line" d="M320 378 C335 378 335 400 348 400"/><text x="352" y="404">Recs / semantic search → <tspan font-weight="700">vector DB</tspan></text>
  <path class="line" d="M320 378 C335 378 335 422 348 422"/><text x="352" y="426">Unique IDs → <tspan font-weight="700">Snowflake-style IDs</tspan></text>
  <path class="line" d="M320 378 C335 378 335 444 348 444"/><text x="352" y="448">Coordination → <tspan font-weight="700">distributed lock, leader election</tspan></text>
  <path class="line" d="M320 378 C335 378 335 466 348 466"/><text x="352" y="470">Location queries → <tspan font-weight="700">geohash, PostGIS</tspan></text>
  <path class="line" d="M130 316 C150 316 150 557 170 557"/>
  <rect class="box" x="170" y="539" width="150" height="36" rx="8"/><text x="245" y="562" text-anchor="middle" class="title">Security &amp; ops</text>
  <path class="line" d="M320 557 C335 557 335 502 348 502"/><text x="352" y="506">Bots / DDoS → <tspan font-weight="700">WAF, edge bot detection</tspan></text>
  <path class="line" d="M320 557 C335 557 335 524 348 524"/><text x="352" y="528">Scattered secrets → <tspan font-weight="700">secrets manager, mTLS</tspan></text>
  <path class="line" d="M320 557 C335 557 335 546 348 546"/><text x="352" y="550">Changing addresses → <tspan font-weight="700">service discovery</tspan></text>
  <path class="line" d="M320 557 C335 557 335 568 348 568"/><text x="352" y="572">Risky releases → <tspan font-weight="700">feature flags, canary</tspan></text>
  <path class="line" d="M320 557 C335 557 335 590 348 590"/><text x="352" y="594">Compliance → <tspan font-weight="700">append-only audit log</tspan></text>
  <path class="line" d="M320 557 C335 557 335 612 348 612"/><text x="352" y="616">Payments / fraud → <tspan font-weight="700">ledger, risk engine</tspan></text>
</svg>
<figcaption>Start at the problem you actually see, follow the branch, and stop at the first component that fixes it.</figcaption>
</figure>

## Traffic and scale

| Problem | Add |
|---|---|
| Read-heavy load on the database | Read replicas, CQRS with a separate read model, materialized views |
| A single primary can't take the write volume | Sharding (consistent hashing), or a distributed SQL store |
| Hot keys or cache stampedes | Request coalescing, jittered TTLs, local in-process cache in front of Redis |
| Users in several regions | Multi-region deployment, geo-DNS, cross-region replication |
| Traffic spikes (flash sales) | Virtual waiting room, queue-based load levelling, autoscaling on queue depth |

## Reliability

| Problem | Add |
|---|---|
| A slow dependency drags everything down | Circuit breakers, timeouts, bulkheads (often via a service mesh) |
| Duplicate requests from retries | Idempotency-key store |
| DB write and event publish get out of sync | Transactional outbox plus CDC (Debezium) |
| A transaction spans several services | Saga orchestrator or workflow engine (Temporal) |
| Messages that keep failing | Dead-letter queue with a replay tool |
| Abuse or noisy tenants | Distributed rate limiter (Redis token bucket), per-tenant quotas |

## Data and features

| Problem | Add |
|---|---|
| Real-time updates (chat, live dashboards) | WebSocket/SSE gateway with a pub/sub backplane |
| Scheduled or delayed work | Distributed scheduler, delay queue |
| Large uploads, video | Pre-signed multipart upload, transcoding pipeline |
| Analytics and reporting | Stream processing (Flink, Kafka Streams), warehouse or OLAP store (ClickHouse) |
| Feeds and timelines | Fan-out service with a precomputed timeline cache |
| Recommendations or semantic search | Feature store, vector database, model-serving layer |
| Uniqueness at scale (IDs, short URLs) | Distributed ID generator (Snowflake-style) |
| Coordination between instances | Distributed lock and leader election (etcd, ZooKeeper) |
| Location queries | Geospatial index (geohash, PostGIS) |

## Security and operations

| Problem | Add |
|---|---|
| Bots and DDoS | WAF, bot detection at the edge |
| Credentials scattered in config | Secrets manager, mTLS between services |
| Many services with changing addresses | Service discovery, config service |
| Risky releases | Feature flags, canary or blue-green rollout |
| Compliance and traceability | Audit log (append-only), data retention and PII tokenization |
| Fraud or payments | Ledger service (double-entry), risk engine, reconciliation jobs |
