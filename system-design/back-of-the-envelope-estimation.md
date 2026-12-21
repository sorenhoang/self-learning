---
title: "Back-of-the-Envelope Estimation"
description: "Quick capacity math for interviews: powers of two, latency numbers, availability nines, and a worked QPS and storage estimate."
tags: ["system-design", "estimation"]
date: "2026-12-05"
---

> **TL;DR**: Estimation is about **orders of magnitude**, not precise answers. Know three tables (**powers of two, latency numbers, availability nines**), write your assumptions down, round aggressively, and only compute numbers that change a design decision.

Source: Alex Xu, *System Design Interview – An Insider's Guide* (Vol. 1), chapter 2. Latency numbers originally from Jeff Dean (Google).

## Power of two

Data volume units. A char in ASCII is 1 byte (8 bits).

| Power | Approx. value | Name | Short |
|---|---|---|---|
| 2¹⁰ | 1 thousand | Kilobyte | KB |
| 2²⁰ | 1 million | Megabyte | MB |
| 2³⁰ | 1 billion | Gigabyte | GB |
| 2⁴⁰ | 1 trillion | Terabyte | TB |
| 2⁵⁰ | 1 quadrillion | Petabyte | PB |

## Latency numbers every programmer should know

| Operation | Time |
|---|---|
| L1 cache reference | 0.5 ns |
| Branch mispredict | 5 ns |
| L2 cache reference | 7 ns |
| Mutex lock/unlock | 100 ns |
| Main memory reference | 100 ns |
| Compress 1 KB (Zippy/Snappy) | 10 µs |
| Send 2 KB over 1 Gbps network | 20 µs |
| Read 1 MB sequentially from memory | 250 µs |
| Round trip within the same data center | 500 µs |
| Disk seek | 10 ms |
| Read 1 MB sequentially from network | 10 ms |
| Read 1 MB sequentially from disk | 30 ms |
| Packet CA → Netherlands → CA | 150 ms |

`ns = 10⁻⁹ s`, `µs = 10⁻⁶ s`, `ms = 10⁻³ s`. These are ~2010 numbers; hardware got faster (SSDs especially), but the **ratios** still hold.

<figure class="diagram">
<svg viewBox="0 0 780 140" role="img" aria-label="Log scale from 1 nanosecond to 1 second: memory read 100 ns, compress 1 KB 10 µs, same data center round trip 0.5 ms, disk seek 10 ms, California to Europe and back 150 ms.">
  <path class="line" d="M60 80 H740"/>
  <path class="line" d="M60 74 V86 M287 74 V86 M513 74 V86 M740 74 V86"/>
  <text x="60" y="102" text-anchor="middle" class="small">1 ns</text>
  <text x="287" y="102" text-anchor="middle" class="small">1 µs</text>
  <text x="513" y="102" text-anchor="middle" class="small">1 ms</text>
  <text x="740" y="102" text-anchor="end" class="small">1 s</text>
  <circle class="box accent" cx="211" cy="80" r="5"/><text x="211" y="62" text-anchor="middle">RAM read 100 ns</text>
  <circle class="box accent" cx="362" cy="80" r="5"/><text x="362" y="126" text-anchor="middle">Compress 1 KB 10 µs</text>
  <circle class="box accent" cx="491" cy="80" r="5"/><text x="491" y="62" text-anchor="middle">Same-DC round trip 0.5 ms</text>
  <circle class="box bad" cx="589" cy="80" r="5"/><text x="589" y="126" text-anchor="middle">Disk seek 10 ms</text>
  <circle class="box bad" cx="678" cy="80" r="5"/><text x="678" y="62" text-anchor="middle">CA→EU→CA 150 ms</text>
</svg>
<figcaption>Each tick is 1,000× slower than the previous one. Memory and the local network are cheap; disk seeks and cross-continent hops are not.</figcaption>
</figure>

**Takeaways:**
- Memory is fast, disk is slow → **avoid disk seeks**.
- Simple compression is fast → **compress before sending** over the network.
- Data centers are far apart → **cross-region round trips cost ~100+ ms**.

## Availability numbers

Availability = % of time the service is up. Cloud SLAs are usually **99.9% or more**.

| Availability | Downtime / day | Downtime / year |
|---|---|---|
| 99% | 14.40 min | 3.65 days |
| 99.9% | 1.44 min | 8.77 hours |
| 99.99% | 8.64 s | 52.60 min |
| 99.999% | 864 ms | 5.26 min |
| 99.9999% | 86.4 ms | 31.56 s |

## Row size numbers

Storage estimates start with "how big is one row?". Add up the columns.

**Per data type**

| Type | Size |
|---|---|
| `INT` | 4 B |
| `BIGINT`, `TIMESTAMP` | 8 B |
| `UUID` | 16 B |
| `BOOLEAN`, small enum | 1–4 B |
| Short string (name, code, status) | 20–50 B |
| Email, URL | 50–100 B |
| Short text (note, description) | 200–500 B |
| Small JSON | 0.5–2 KB |

Add **~20–30 B row header** per row, and **indexes usually ×1.5–2** the size.

**Typical rows**

| Row kind | Size | Examples |
|---|---|---|
| Narrow: numbers and IDs only | 100–200 B | ledger entry, like, event record |
| Normal business row | 300 B – 1 KB | transaction, wallet, order, user |
| Row with text or JSON | 1–10 KB | loan application with snapshot, post, long message |
| File metadata | 200–500 B | name, size, object storage key |

**In an interview, three anchors are enough:**
- Small row: **100–200 B**.
- Normal row: **500 B – 1 KB**. Unsure → take **1 KB**, it's easy to multiply.
- Row with long content: **a few KB**.

**Worked example: one `ledger_entry`** ([Digital Wallet](/system-design/design-a-digital-wallet))

```text
id 16 + transaction_id 16 + wallet_id 16 + direction 1
+ amount 8 + balance_after 8 + created_at 8   = 73 B
+ row header ~27 B                             ≈ 100 B
× ~1.5 for indexes                             ≈ 150 B
```

> **Files, images and video are not rows.** They live in object storage and are counted separately in MB; the database keeps only a few hundred bytes of metadata.

## The estimation pipeline

<figure class="diagram">
<svg viewBox="0 0 780 90" role="img" aria-label="Estimation steps: write assumptions, compute average QPS, compute peak QPS, compute storage, then sanity check.">
  <defs><marker id="arr-est" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="arrowhead" d="M0,0 L10,5 L0,10z"/></marker></defs>
  <rect class="box" x="10" y="20" width="120" height="50" rx="6"/><text x="70" y="42" text-anchor="middle" class="title">Assumptions</text><text x="70" y="60" text-anchor="middle" class="small">DAU, ratios</text>
  <rect class="box accent" x="170" y="20" width="120" height="50" rx="6"/><text x="230" y="42" text-anchor="middle" class="title">Avg QPS</text><text x="230" y="60" text-anchor="middle" class="small">÷ 86,400</text>
  <rect class="box accent" x="330" y="20" width="120" height="50" rx="6"/><text x="390" y="42" text-anchor="middle" class="title">Peak QPS</text><text x="390" y="60" text-anchor="middle" class="small">× 2–3</text>
  <rect class="box accent" x="490" y="20" width="120" height="50" rx="6"/><text x="550" y="42" text-anchor="middle" class="title">Storage</text><text x="550" y="60" text-anchor="middle" class="small">× size × days</text>
  <rect class="box ok" x="650" y="20" width="120" height="50" rx="6"/><text x="710" y="42" text-anchor="middle" class="title">Sanity check</text><text x="710" y="60" text-anchor="middle" class="small">fits? # servers?</text>
  <path class="line" d="M130 45 H168 M290 45 H328 M450 45 H488 M610 45 H648" marker-end="url(#arr-est)"/>
</svg>
<figcaption>The same five steps work for almost every problem.</figcaption>
</figure>

## Worked example: Twitter-like QPS and storage

**Assumptions** (write them down first):
- 300 M monthly active users, 50% use it daily → **150 M DAU**
- 2 tweets per user per day
- 10% of tweets contain media, avg media size **1 MB**
- Keep data for **5 years**

**QPS:**
```text
write QPS = 150M × 2 / 86,400 s ≈ 3,500
peak QPS  = 2 × 3,500           ≈ 7,000
```

**Media storage:**
```text
per day   = 150M × 2 × 10% × 1 MB = 30 TB/day
5 years   = 30 TB × 365 × 5       ≈ 55 PB
```

The answer that matters: **~55 PB of media** means blob storage + CDN, never the database. That is the decision the number drives.

## Tips

- **Round and approximate**: `99,987 / 9.1` → `100,000 / 10`. Nobody grades the third digit.
- **Write down assumptions** so you (and the interviewer) can revisit them.
- **Label units**: "5" means nothing; "5 MB" does.
- **Commonly asked**: QPS, peak QPS, storage, cache size, number of servers.
- **Handy shortcut**: 1 day ≈ 100,000 s (86,400), so `1M requests/day ≈ 12 QPS`.
