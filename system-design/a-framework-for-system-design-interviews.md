---
title: "A Framework for System Design Interviews"
description: "The 4-step interview framework: understand the problem and scope, propose a high-level design and get buy-in, deep dive, wrap up — plus the dos and don'ts."
tags: ["system-design", "interview"]
date: "2026-12-05"
---

> **TL;DR**: A system design interview is a **collaboration**, not an exam. Follow 4 steps: **(1) understand the problem and scope it → (2) propose a high-level design and get buy-in → (3) deep dive → (4) wrap up.** Never jump to a solution before step 1 is done.

Source: Alex Xu, *System Design Interview – An Insider's Guide* (Vol. 1), chapter 3. The [Design Problem Template](/system-design/design-problem-template) expands these 4 steps into 7.

## What the interviewer is really checking

Not a perfect design: there is no single right answer. They want to see whether you can:
- **collaborate** and take feedback,
- work under **ambiguity** and ask the right questions,
- reason about **trade-offs** instead of reciting buzzwords.

**Red flags**: over-engineering, narrow-mindedness, stubbornness, and designing without asking anything.

## The 4 steps (45-minute interview)

<figure class="diagram">
<svg viewBox="0 0 780 110" role="img" aria-label="45-minute timeline: step 1 scope 3 to 10 minutes, step 2 high-level design 10 to 15 minutes, step 3 deep dive 10 to 25 minutes, step 4 wrap up 3 to 5 minutes.">
  <text x="10" y="20" class="small">0 min</text><text x="770" y="20" text-anchor="end" class="small">45 min</text>
  <rect class="box" x="10" y="28" width="118" height="48" rx="4"/>
  <text x="69" y="50" text-anchor="middle" class="title">1 · Scope</text><text x="69" y="66" text-anchor="middle" class="small">3–10 min</text>
  <rect class="box accent" x="128" y="28" width="220" height="48" rx="4"/>
  <text x="238" y="50" text-anchor="middle" class="title">2 · High-level design</text><text x="238" y="66" text-anchor="middle" class="small">10–15 min</text>
  <rect class="box ok" x="348" y="28" width="338" height="48" rx="4"/>
  <text x="517" y="50" text-anchor="middle" class="title">3 · Deep dive</text><text x="517" y="66" text-anchor="middle" class="small">10–25 min</text>
  <rect class="box muted" x="686" y="28" width="84" height="48" rx="4"/>
  <text x="728" y="50" text-anchor="middle" class="title">4 · Wrap</text><text x="728" y="66" text-anchor="middle" class="small">3–5 min</text>
  <text x="390" y="98" text-anchor="middle" class="small">Times are a guide; the interviewer decides where depth goes.</text>
</svg>
<figcaption>Roughly how a 45-minute session is spent.</figcaption>
</figure>

### Step 1 — Understand the problem and establish design scope

Answering fast without understanding is the most common mistake. Slow down, ask, and **write down assumptions**.

Questions to ask:
- What **features** are we building? Which are most important?
- How many **users**? DAU?
- How fast does the company plan to **scale** (3 months, 6 months, a year)?
- What does the **tech stack** look like? Existing services we can reuse?
- Mobile, web, or both? Read-heavy or write-heavy?

Example — *"Design a news feed"*:

```text
Q: Mobile, web, or both?          → Both
Q: Most important features?       → Post, see friends' posts in the feed
Q: Feed order?                    → Reverse chronological (keep it simple)
Q: Friends per user?              → Up to 5,000
Q: Traffic?                       → 10M DAU
Q: Media in posts?                → Images and videos
```

### Step 2 — Propose high-level design and get buy-in

Draw a **blueprint**, then treat the interviewer as a teammate.

- Sketch the key boxes: clients, APIs, web servers, data stores, cache, CDN, message queue.
- Do **back-of-the-envelope** math if it matters (does this fit the scale constraints?). Ask before diving into it.
- Walk through a few **concrete use cases** end to end — it often reveals edge cases.
- Include **API endpoints** and **DB schema** only if the problem is small enough; for "design Google search" that is too low-level.

<figure class="diagram">
<svg viewBox="0 0 780 120" role="img" aria-label="Collaboration loop: propose a design, check it with the interviewer, adjust it, and repeat.">
  <defs><marker id="arr-fw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="arrowhead" d="M0,0 L10,5 L0,10z"/></marker></defs>
  <rect class="box accent" x="60" y="25" width="160" height="50" rx="8"/><text x="140" y="55" text-anchor="middle" class="title">Propose</text>
  <rect class="box" x="310" y="25" width="160" height="50" rx="8"/><text x="390" y="55" text-anchor="middle" class="title">Check with interviewer</text>
  <rect class="box ok" x="560" y="25" width="160" height="50" rx="8"/><text x="640" y="55" text-anchor="middle" class="title">Adjust</text>
  <path class="line" d="M220 50 H308 M470 50 H558" marker-end="url(#arr-fw)"/>
  <path class="line dashed" d="M640 75 V105 H140 V77" marker-end="url(#arr-fw)"/>
</svg>
<figcaption>Get buy-in before going deep. A great deep dive on the wrong design scores nothing.</figcaption>
</figure>

News feed high-level design splits into two flows:
- **Feed publishing**: user posts → write to cache + DB → fan out the post to friends' feeds.
- **Feed building**: the feed is built by merging friends' posts in reverse chronological order.

### Step 3 — Design deep dive

By now you and the interviewer agree on the goals, scope and blueprint. Now go deep where it matters:
- Let the interviewer **pick** the areas, or propose the ones you see as bottlenecks.
- Senior candidates are expected to discuss **performance and bottlenecks**; others may get component details (e.g. URL shortener hash function, chat system latency and online status).
- **Manage time**: don't spend 10 minutes on a detail (like Facebook's EdgeRank algorithm) that doesn't prove scalability.

News feed deep dive: fanout on write vs. read, the celebrity problem, feed cache layout.

### Step 4 — Wrap up

The interviewer may ask follow-ups or leave it open. Good things to bring up:
- **Bottlenecks** and how to improve them — there is always something; "it's perfect" is a bad answer.
- A short **recap** of the design, especially if you proposed several options.
- **Error cases**: server failure, network loss.
- **Operations**: monitoring, metrics, logs, rollout.
- **Next scale curve**: what breaks at 10× users?
- Other refinements you would add with more time.

## Dos and don'ts

| Do | Don't |
|---|---|
| Ask for clarification; never assume your assumption is correct | Show up without studying typical interview questions |
| Understand the requirements | Jump into a solution before clarifying |
| Know there is no "best" answer — it depends on requirements | Go deep into one component before the high-level design |
| Think out loud | Sit silently when stuck — ask for hints |
| Suggest multiple approaches | Think you're done when you finish the design — ask for feedback |
| Design the most critical components first, after agreeing on the blueprint | |
| Bounce ideas off the interviewer; treat them as a teammate | |
| Never give up | |
