---
title: "Design a URL Shortener"
description: "Design a Bitly-like service: shorten a long URL, optional custom alias and expiration, and fast redirects at 1B URLs and 100M DAU."
tags: ["system-design", "interview"]
date: "2026-12-06"
---

> **TL;DR**: Users submit a long URL and get a short one; anyone opening the short URL is redirected to the original. The system is **very read-heavy**, needs **unique short codes**, **< 100 ms p99 redirects**, and favors **availability over consistency** at **1B URLs / 100M DAU**.

<figure class="diagram">
<svg viewBox="0 0 780 150" role="img" aria-label="Core flow: a user submits a long URL and gets back a short URL. Anyone who opens the short URL is redirected to the original long URL.">
  <defs><marker id="arr-url" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="arrowhead" d="M0,0 L10,5 L0,10z"/></marker></defs>
  <rect class="box" x="20" y="20" width="150" height="44" rx="6"/><text x="95" y="47" text-anchor="middle" class="title">Creator</text>
  <rect class="box accent" x="315" y="45" width="150" height="60" rx="8"/><text x="390" y="72" text-anchor="middle" class="title">URL Shortener</text><text x="390" y="91" text-anchor="middle" class="small">short code ↔ long URL</text>
  <rect class="box" x="20" y="86" width="150" height="44" rx="6"/><text x="95" y="113" text-anchor="middle" class="title">Anyone</text>
  <rect class="box ok" x="610" y="86" width="150" height="44" rx="6"/><text x="685" y="113" text-anchor="middle" class="small">original long URL</text>
  <path class="line" d="M170 36 H240 L313 62" marker-end="url(#arr-url)"/>
  <text x="240" y="28" text-anchor="middle" class="small">long URL → short URL</text>
  <path class="line" d="M170 108 H240 L313 88" marker-end="url(#arr-url)"/>
  <text x="240" y="128" text-anchor="middle" class="small">GET /abc123</text>
  <path class="line dashed" d="M465 88 L540 108 H608" marker-end="url(#arr-url)"/>
  <text x="540" y="128" text-anchor="middle" class="small">redirect</text>
</svg>
<figcaption>Two flows: shorten (write, rare) and redirect (read, very frequent).</figcaption>
</figure>

## 1. Requirements

### Clarifying questions

| Candidate asks | Interviewer answers |
|---|---|
| Core flow: submit a long URL, get a short one, opening it redirects to the original? | Yes |
| Custom alias? Expiration? | Both, as **optional** features |
| Analytics? Editing or deleting links? | No, leave those out |
| What scale? | **1B URLs**, **100M DAU** |
| *Assumption*: very read-heavy, redirects < 100 ms p99, availability over consistency. OK? | Yes |

> The last row is the key move: **state assumptions and ask for a yes** instead of waiting to be told the non-functional requirements.

### Functional

- Users can **shorten** a long URL.
- Users can optionally set a **custom alias** and an **expiration**.
- Users can be **redirected** from the short URL to the original.

### Non-functional

- Short codes are **unique**.
- Redirect latency **< 100 ms at p99**.
- **99.99% availability**, favoring **availability over consistency**.
- Scale to **1B URLs** and **100M DAU**, with **reads far exceeding writes**.

### Out of scope

Analytics, auth, spam detection, editing or deleting links.

## 2. Estimation

Only the numbers that change a decision.

```text
Read QPS   1 click/user/day → 100M ÷ 86,400 ≈ 1,200 QPS avg
           × 3 peak                         ≈ 3,500 QPS
Storage    1B rows × ~500 B                 ≈ 500 GB
Code len   base62: 62⁶ ≈ 56.8 B, 62⁷ ≈ 3.5 T
```

| Number | Decision it drives |
|---|---|
| ~3,500 peak read QPS | Add a **cache** and a **separate read path** |
| ~500 GB storage | Fits on **one DB node**, so **no sharding yet**. This is where many candidates over-engineer. |
| 62⁶ ≈ 56.8 B codes | **6 chars** is enough for 1B URLs; **7** leaves headroom |

## 3. Core Entities

| Entity | Fields | Notes |
|---|---|---|
| **Url** | `shortCode`, `longUrl`, `expiredAt`, `creatorId`, `createdAt` | `shortCode` is the unique key; `expiredAt` is optional |
| **User** | `id`, … | Links a URL to who created it |

## 4. API

One endpoint per functional requirement.

**Shorten a URL**

```http
POST /urls
{
  "longUrl": "https://example.com/very/long/path",
  "customAlias": "my-link",        // optional
  "expiredAt": "2027-01-01T00:00:00Z" // optional
}

→ 201 Created
{ "shortUrl": "https://short.ly/abc123" }
```

`userId` comes from the auth token, never from the request body.

**Redirect**

```http
GET /{shortCode}

→ 302 Found
Location: https://example.com/very/long/path

→ 404 Not Found   // unknown short code
→ 410 Gone        // expired
```

> **301 vs 302**: a `301` (permanent) is cached by the browser, so repeat visits skip our servers: less load, but we lose control (can't expire or change the link). A `302` (temporary) sends every visit through us, which is what expiration needs. State the trade-off and pick **302**.

## 5. High-Level Design

<figure class="diagram">
<svg viewBox="0 0 780 340" role="img" aria-label="Client talks to an API gateway, which routes to a Read Service and a Write Service. The Read Service reads through a Redis LRU cache keyed by short code, falling back to the database. The Write Service gets a unique ID from a global counter using INCR and writes to the database.">
  <defs><marker id="arr-hld" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="arrowhead" d="M0,0 L10,5 L0,10z"/></marker></defs>
  <rect class="box" x="20" y="140" width="110" height="44" rx="8"/><text x="75" y="167" text-anchor="middle" class="title">Client</text>
  <text x="75" y="204" text-anchor="middle" class="small">follows 302 redirect</text>
  <rect class="box" x="170" y="70" width="80" height="190" rx="10"/><text x="210" y="160" text-anchor="middle" class="title">API</text><text x="210" y="177" text-anchor="middle" class="title">gateway</text>
  <rect class="box accent" x="300" y="60" width="170" height="50" rx="8"/><text x="385" y="90" text-anchor="middle" class="title">Read Service</text>
  <rect class="box ok" x="300" y="210" width="170" height="50" rx="8"/><text x="385" y="240" text-anchor="middle" class="title">Write Service</text>
  <circle class="box" cx="560" cy="40" r="30"/><text x="560" y="45" text-anchor="middle" class="title">Redis</text>
  <text x="605" y="28" class="small">read-through, LRU</text>
  <text x="605" y="44" class="small">key: shortCode → longUrl</text>
  <circle class="box" cx="690" cy="165" r="60"/><text x="690" y="170" text-anchor="middle" class="title">Database</text>
  <circle class="box" cx="560" cy="295" r="32"/><text x="560" y="292" text-anchor="middle" class="small">Global</text><text x="560" y="306" text-anchor="middle" class="small">Counter</text>
  <text x="605" y="300" class="small">INCR → unique ID</text>
  <path class="line" d="M132 162 H168" marker-start="url(#arr-hld)" marker-end="url(#arr-hld)"/>
  <path class="line" d="M252 118 L298 92" marker-start="url(#arr-hld)" marker-end="url(#arr-hld)"/>
  <path class="line" d="M252 210 L298 234" marker-start="url(#arr-hld)" marker-end="url(#arr-hld)"/>
  <path class="line" d="M472 72 L532 52" marker-start="url(#arr-hld)" marker-end="url(#arr-hld)"/>
  <path class="line" d="M472 96 L634 140" marker-start="url(#arr-hld)" marker-end="url(#arr-hld)"/>
  <path class="line" d="M472 230 L636 192" marker-start="url(#arr-hld)" marker-end="url(#arr-hld)"/>
  <path class="line" d="M472 258 L530 282" marker-start="url(#arr-hld)" marker-end="url(#arr-hld)"/>
</svg>
<figcaption>Reads and writes are split into separate services so each scales on its own.</figcaption>
</figure>

| Component | Role |
|---|---|
| **API gateway** | Single entry point; routes `GET /{shortCode}` to Read, `POST /urls` to Write |
| **Read Service** | Resolves a short code and returns `302` with the long URL |
| **Redis** | Read-through **LRU** cache, `shortCode → longUrl` |
| **Write Service** | Creates short codes and stores the mapping |
| **Global Counter** | Redis `INCR` gives a unique, ever-increasing ID per new URL |
| **Database** | Source of truth for `Url` rows |

### Shorten flow (write)

1. `POST /urls` → gateway → **Write Service**.
2. Custom alias given → use it (reject if it already exists). Otherwise `INCR` the **global counter** and **base62-encode** the ID into the short code.
3. Insert `Url(shortCode, longUrl, expiredAt, creatorId, createdAt)` into the DB.
4. Return `201 { shortUrl }`.

### Redirect flow (read)

1. `GET /{shortCode}` → gateway → **Read Service**.
2. Look up Redis; on a **miss**, read the DB and fill the cache.
3. Not found → `404`; expired → `410`; otherwise `302 Location: longUrl`.

### Why split read and write?

```text
average   10⁸ clicks/day ÷ 10⁵ s/day = 10³ ≈ 1,000 rps
spikes    a viral link can push reads to 10k – 100k rps
```

Reads dwarf writes and spike unpredictably, so the **Read Service + cache** scale out independently of the **Write Service**.

## 6. Deep Dives *(not covered)*

Skipped for now. The wrap-up below lists the topics worth going deep on.

## 7. Wrap-up

**Recap**: split read and write services; reads go through a Redis read-through LRU cache; writes get a unique ID from a global counter (`INCR`) and base62-encode it; `302` redirects keep expiration under our control.

**Trade-offs and bottlenecks to raise:**

| Concern | What could go wrong | Improvement |
|---|---|---|
| Global counter | Single point of failure; one network hop per write | Each Write Service grabs a **batch of IDs** (e.g. 1,000) and hands them out locally |
| Predictable codes | Sequential IDs let anyone enumerate all links | Shuffle/obfuscate the ID before encoding |
| Custom alias vs generated code | An alias like `abc123` can collide with a future counter code | Check uniqueness on insert; or reserve a separate namespace for aliases |
| Expiration | Cache keeps serving an expired link | Set cache **TTL ≤ `expiredAt`**; check `expiredAt` on every read |
| Hot links | A viral link hammers one cache key | Replicate the cache; add read replicas behind it |
| Database | Single node is a SPOF | Primary + replicas now; shard by `shortCode` only when storage or writes demand it |

**Next steps with more time**: analytics (async click events via a queue), rate limiting on `POST /urls`, abuse/spam detection, multi-region deployment.

## Common mistakes

- **Sharding too early.** 1B rows × 500 B ≈ 500 GB fits on one node. Say so instead of drawing 20 shards.
- **Hashing the long URL** (MD5/SHA → first 7 chars) without handling **collisions**. A counter + base62 avoids them by construction.
- **Picking 301 without thinking.** Browsers cache it, so expiration and future analytics break.
- **Forgetting the custom alias uniqueness check**, or letting it clash with generated codes.
- **Ignoring expiration in the cache**, so expired links keep redirecting.
- **Not separating the read path.** Reads are orders of magnitude higher than writes; the design should show it.
