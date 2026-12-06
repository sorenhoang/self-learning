---
title: "Scale From Zero to Millions of Users"
description: "How a single-server app grows into a multi-data-center system, one bottleneck at a time: load balancer, replication, cache, CDN, stateless tier, queues and sharding."
tags: ["system-design", "scalability"]
date: "2026-12-05"
---

> **TL;DR**: Scaling is not one big design. It is a series of small fixes, each removing the current bottleneck: **split web and DB → load balancer → DB replication → cache → CDN → stateless web tier → multiple data centers → message queue → sharding.** Each step adds new failure modes, so add it only when you need it.

Source: Alex Xu, *System Design Interview – An Insider's Guide* (Vol. 1), chapter 1.

## The journey at a glance

| Stage | Problem it solves | New problem it creates |
|---|---|---|
| Single server | – | Everything dies together |
| Separate web + DB | Scale each tier independently | DB is still a single point of failure |
| Load balancer + N web servers | Web tier failover, more traffic | Sessions stuck on one server |
| DB replication (primary + replicas) | Read scaling, DB failover | Replication lag, failover complexity |
| Cache | Repeated reads hit memory, not the DB | Stale data, eviction, cache SPOF |
| CDN | Static assets served near the user | Cost, TTL, invalidation |
| Stateless web tier | Any server can handle any request | Need a shared state store |
| Multiple data centers | Region outage, global latency | Data sync, GeoDNS, deployment |
| Message queue | Decouple slow work from requests | Async complexity, retries |
| Sharding | Data too big / too hot for one DB | Resharding, hotspots, no joins |

## 1. Single server → separate tiers

Start with one box running web app + database. A request goes: **DNS → IP → HTTP request → HTML/JSON response.**

As users grow, split the **web/mobile tier** from the **data tier** so each can scale on its own.

**Which database?** Default to **relational** (joins, transactions, decades of tooling). Pick **NoSQL** when you need super-low latency, the data is unstructured, you only serialize/deserialize (JSON, YAML), or you must store a massive amount of data.

## 2. Vertical vs horizontal scaling

<figure class="diagram">
<svg viewBox="0 0 780 175" role="img" aria-label="Vertical scaling replaces one server with ever bigger servers and hits a ceiling. Horizontal scaling puts a load balancer in front of many identical servers.">
  <text x="190" y="22" text-anchor="middle" class="title">Vertical (scale up)</text>
  <rect class="box muted" x="60" y="110" width="50" height="40" rx="4"/>
  <rect class="box muted" x="130" y="80" width="70" height="70" rx="4"/>
  <rect class="box" x="220" y="40" width="110" height="110" rx="4"/>
  <text x="275" y="100" text-anchor="middle" class="small">bigger box</text>
  <text x="190" y="168" text-anchor="middle" class="small">simple, but hard ceiling + single point of failure</text>
  <text x="590" y="22" text-anchor="middle" class="title">Horizontal (scale out)</text>
  <rect class="box accent" x="530" y="35" width="120" height="32" rx="4"/>
  <text x="590" y="56" text-anchor="middle" class="small">Load balancer</text>
  <path class="line" d="M590 67 L500 110 M590 67 V110 M590 67 L680 110"/>
  <rect class="box ok" x="460" y="110" width="80" height="40" rx="4"/><text x="500" y="135" text-anchor="middle" class="small">web 1</text>
  <rect class="box ok" x="550" y="110" width="80" height="40" rx="4"/><text x="590" y="135" text-anchor="middle" class="small">web 2</text>
  <rect class="box ok" x="640" y="110" width="80" height="40" rx="4"/><text x="680" y="135" text-anchor="middle" class="small">web N</text>
  <text x="590" y="168" text-anchor="middle" class="small">no ceiling, survives failures, needs a stateless tier</text>
</svg>
<figcaption>Scale up early (it's cheap and simple); scale out when you hit the ceiling or need redundancy.</figcaption>
</figure>

**Load balancer**: users hit the LB's public IP; web servers sit on private IPs. If one server dies, traffic goes to the others. If traffic grows, add servers behind the LB.

## 3. Database replication

**Primary (master)** takes all writes; **replicas (slaves)** copy from it and serve reads. Most apps read far more than they write, so you usually have many replicas.

- **Performance**: reads spread across replicas, run in parallel.
- **Reliability**: data survives a destroyed server.
- **Availability**: a replica dies → reads go to the others (or the primary). The primary dies → a replica is **promoted**. In practice the promoted replica may be behind, so missing data must be recovered (e.g. by running recovery scripts).

## 4. Cache

A cache is a fast in-memory store for expensive or frequently read results. Common pattern: **read-through** — check cache, on miss read the DB and fill the cache.

```text
data = cache.get(key)
if data is None:
    data = db.query(...)
    cache.set(key, data, ttl=3600)
```

Things to decide:
- **When**: data that is read often and changed rarely. Memory is volatile, so never use the cache as the only copy.
- **Expiration**: no TTL → memory fills forever; tiny TTL → constant DB reloads.
- **Consistency**: DB write and cache update are not one transaction, so they can drift (harder across regions).
- **No single point of failure**: run multiple cache servers across data centers; over-provision memory.
- **Eviction**: LRU is the usual default; LFU or FIFO fit some workloads.

## 5. CDN

A CDN is a network of geo-distributed servers that cache **static content** (images, CSS, JS, video). The user hits the nearest edge; on a miss, the edge fetches from origin and keeps it until the **TTL** expires.

Considerations: **cost** (don't CDN rarely used assets), **TTL** (too long = stale, too short = origin load), **fallback** if the CDN goes down, and **invalidation** (API call or versioned URLs like `app.js?v=2`).

## 6. Stateless web tier

Move session/user state **out of the web servers** into a shared store (Redis, NoSQL, relational DB). Now any server can handle any request, so **auto-scaling** (add/remove servers by load) just works. Stateful servers need sticky sessions, which make scaling and failover painful.

## 7. Multiple data centers

**GeoDNS** sends each user to the closest data center. If one DC goes down, all traffic is routed to the healthy one.

Hard parts:
- **Traffic redirection**: GeoDNS + health checks.
- **Data synchronization**: replicate data across DCs, or failover lands users on missing data.
- **Test & deploy**: test from multiple locations; automate deployment so every DC runs the same version.

## 8. Message queue

A durable buffer between **producers** (publish tasks) and **consumers** (process them). Producer and consumer scale and fail **independently** — e.g. web servers enqueue photo-processing jobs and a worker pool drains them; grow the workers when the queue gets long.

## 9. Logging, metrics, automation

At scale you need: **centralized logs**, **metrics** (host: CPU/memory/disk; aggregated: DB/cache tier health; business: DAU, retention, revenue) and **automation** (CI, automated build/test/deploy).

## 10. Database scaling: sharding

Vertical scaling of the DB hits hardware limits, a SPOF and high cost. **Sharding** = horizontal scaling: split rows across databases with the same schema, routed by a **sharding key**, e.g. `shard = user_id % 4`.

The sharding key is the most important choice: it must spread data **evenly**. Problems that follow:
- **Resharding**: a shard fills up or data is uneven → move data. **Consistent hashing** reduces how much moves.
- **Celebrity / hotspot**: one hot key overloads one shard → give big keys their own shard, or split further.
- **Joins**: cross-shard joins are hard → **denormalize** so queries hit one table.

Move non-relational, high-volume data to NoSQL to relieve the relational DB.

## Final architecture

<figure class="diagram">
<svg viewBox="0 0 780 380" role="img" aria-label="Users resolve via DNS and load static assets from a CDN. Requests go to a load balancer, then to an auto-scaled stateless web tier inside each data center. The web tier talks to a cache, a primary database with replicas, a shared session store, and a message queue drained by workers.">
  <defs><marker id="arr-scale" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="arrowhead" d="M0,0 L10,5 L0,10z"/></marker></defs>
  <rect class="box" x="60" y="20" width="120" height="40" rx="6"/><text x="120" y="45" text-anchor="middle">DNS / GeoDNS</text>
  <rect class="box" x="330" y="20" width="120" height="40" rx="6"/><text x="390" y="45" text-anchor="middle" class="title">Users</text>
  <rect class="box" x="600" y="20" width="120" height="40" rx="6"/><text x="660" y="45" text-anchor="middle">CDN</text>
  <path class="line dashed" d="M330 40 H182" marker-end="url(#arr-scale)"/>
  <path class="line dashed" d="M450 40 H598" marker-end="url(#arr-scale)"/>
  <path class="line" d="M390 60 V98" marker-end="url(#arr-scale)"/>
  <rect class="box accent" x="290" y="100" width="200" height="40" rx="6"/><text x="390" y="125" text-anchor="middle" class="title">Load balancer</text>
  <text x="30" y="158" class="small">Data center 1 … N</text>
  <rect class="box muted" x="20" y="165" width="740" height="208" rx="10"/>
  <path class="line" d="M390 140 V178" marker-end="url(#arr-scale)"/>
  <rect class="box ok" x="200" y="180" width="380" height="50" rx="6"/><text x="390" y="210" text-anchor="middle" class="title">Stateless web servers (auto-scaled)</text>
  <path class="line" d="M260 230 L115 268 M350 230 L320 268 M430 230 L515 268 M520 230 L675 268"/>
  <rect class="box" x="40" y="270" width="150" height="40" rx="6"/><text x="115" y="295" text-anchor="middle">Cache</text>
  <rect class="box" x="220" y="270" width="200" height="40" rx="6"/><text x="320" y="295" text-anchor="middle">DB primary + replicas</text>
  <rect class="box" x="450" y="270" width="130" height="40" rx="6"/><text x="515" y="295" text-anchor="middle">Session store</text>
  <rect class="box" x="610" y="270" width="130" height="40" rx="6"/><text x="675" y="295" text-anchor="middle">Message queue</text>
  <path class="line" d="M675 310 V328" marker-end="url(#arr-scale)"/>
  <rect class="box" x="610" y="330" width="130" height="34" rx="6"/><text x="675" y="352" text-anchor="middle" class="small">Workers</text>
  <text x="40" y="352" class="small">+ logging, metrics, automation · DB sharded when it outgrows one primary</text>
</svg>
<figcaption>Everything from this chapter in one picture.</figcaption>
</figure>

## Checklist for millions of users

- Keep the web tier **stateless**.
- Build **redundancy** at every tier.
- **Cache** as much as you can.
- Support **multiple data centers**.
- Host static assets on a **CDN**.
- Scale the data tier by **sharding**.
- Split tiers into **individual services**.
- **Monitor** and **automate**.
