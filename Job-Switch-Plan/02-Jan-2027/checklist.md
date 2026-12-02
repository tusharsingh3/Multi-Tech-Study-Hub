# January 2027 — System Design Practice — Design Docs

> Checked = explicitly confirmed complete by learner. Never auto-marked.
>
> Template (14 hr/wk): Mon–Fri 90 min (45 DSA + 45 topic) · Sat 210 min (90 learn + 120 build) · Sun 180 min (90 DSA + 90 review).
> Missed a day? Do it in the Sunday catch-up slot. Do not skip DSA; do drop extra reading first.

## Month goals
- [ ] 4 design docs: URL shortener, rate limiter, notification service, chat
- [ ] BullMQ worker with retry + DLQ
- [ ] WebSocket chat prototype
- [ ] Finish Saha — Rocking System Design
- [ ] Work: write 1 ADR / RFC or lead 1 design review at current job this month
- [ ] Work: take 1 ownership item (on-call, incident follow-up, design decision) this month

## End-of-month milestone
- [ ] LeetCode solved ≥ 43 total (planned cumulative at end of Week 9)

## Weeks
- [Week 6](#week-6) — Design: URL shortener (04 Jan – 10 Jan)
- [Week 7](#week-7) — Design: Rate limiter (11 Jan – 17 Jan)
- [Week 8](#week-8) — Design: Notification service (18 Jan – 24 Jan)
- [Week 9](#week-9) — Design: Chat system (25 Jan – 31 Jan)

## Week 6
**Design: URL shortener · 04 Jan – 10 Jan 2027 · DSA: Linked lists**

Course/resource: Saha — Rocking System Design (enrol by Mon of this week)

### Day 33 · Mon 04 Jan 2027 · 90 min
- [ ] **DSA · 45 min** — Reverse Linked List
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Design: URL shortener · 45 min** — URL shortener: requirements and estimation
  - [ ] Enrol in Saha course + watch intro
  - [ ] Functional / non-functional
  - [ ] Read-heavy ratio
  - [ ] 5-year storage estimate

### Day 34 · Tue 05 Jan 2027 · 90 min
- [ ] **DSA · 45 min** — Merge Two Sorted Lists
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Design: URL shortener · 45 min** — API and data model
  - [ ] POST /shorten, GET /{code} (301 vs 302)
  - [ ] Schema
  - [ ] SQL vs KV choice
  - [ ] Custom aliases and expiry

### Day 35 · Wed 06 Jan 2027 · 90 min
- [ ] **DSA · 45 min** — Linked List Cycle
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Design: URL shortener · 45 min** — ID generation
  - [ ] Base62 encoding
  - [ ] Hash + collision handling
  - [ ] Counter / range allocation, Snowflake
  - [ ] Predictability and security

### Day 36 · Thu 07 Jan 2027 · 90 min
- [ ] **DSA · 45 min** — Remove Nth Node From End of List
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Design: URL shortener · 45 min** — Scaling reads
  - [ ] Cache hot URLs
  - [ ] Read replicas
  - [ ] CDN / edge redirects
  - [ ] Shard-key choice

### Day 37 · Fri 08 Jan 2027 · 90 min
- [ ] **DSA · 45 min** — Reorder List
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Design: URL shortener · 45 min** — Analytics, abuse, expiry
  - [ ] Async click analytics via queue
  - [ ] Rate limit, spam / malware checks
  - [ ] TTL cleanup jobs
  - [ ] Failure modes

### Day 38 · Sat 09 Jan 2027 · 210 min
- [ ] **Learn · 90 min** — Design doc template + doc #1 draft
  - [ ] Context, goals, non-goals
  - [ ] Architecture diagram
  - [ ] Trade-offs and alternatives
  - [ ] Open questions and risks
- [ ] **Build · 120 min** — Doc #1 + ID generator prototype
  - [ ] Draw diagram (Excalidraw / Mermaid)
  - [ ] Finish doc in lab repo docs/ (≤3 pages)
  - [ ] Implement base62 + counter ID generator with tests
  - [ ] Present doc aloud in 35 min, timed

### Day 39 · Sun 10 Jan 2027 · 180 min
- [ ] **DSA · 90 min**
  - [ ] Redo hardest problem #1 from scratch, no notes (30 min)
  - [ ] Redo hardest problem #2 from scratch, no notes (30 min)
  - [ ] Add to pattern cheat-sheet: Linked lists (20 min)
  - [ ] Update [dsa-tracker](../dsa-tracker.md) (10 min)
- [ ] **Weekly review · 90 min**
  - [ ] Retro: be honest, untick anything not really done (10 min)
  - [ ] Write 5 interview-style Q&A from this week → [interview-qa](../interview-qa.md) (30 min)
  - [ ] Teach-back: explain the week's hardest concept aloud for 10 min, no notes (15 min)
  - [ ] Catch-up slot: finish anything unchecked; if none, extra DSA / revision (35 min)

## Week 7
**Design: Rate limiter · 11 Jan – 17 Jan 2027 · DSA: Linked lists + stacks**

Course/resource: Saha — Rocking System Design (continue)

### Day 40 · Mon 11 Jan 2027 · 90 min
- [ ] **DSA · 45 min** — Add Two Numbers
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Design: Rate limiter · 45 min** — Requirements and placement
  - [ ] Client vs gateway vs service-level
  - [ ] Rules engine / config
  - [ ] Accuracy vs latency
  - [ ] Estimation

### Day 41 · Tue 12 Jan 2027 · 90 min
- [ ] **DSA · 45 min** — Copy List with Random Pointer
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Design: Rate limiter · 45 min** — Algorithms compared
  - [ ] Token vs leaky vs sliding window
  - [ ] Memory cost per key
  - [ ] Burst handling
  - [ ] Pick for a given SLA

### Day 42 · Wed 13 Jan 2027 · 90 min
- [ ] **DSA · 45 min** — LRU Cache
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Design: Rate limiter · 45 min** — Distributed limiting
  - [ ] Central Redis vs local + sync
  - [ ] Atomicity with Lua
  - [ ] Race conditions
  - [ ] Clock skew

### Day 43 · Thu 14 Jan 2027 · 90 min
- [ ] **DSA · 45 min** — Valid Parentheses
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Design: Rate limiter · 45 min** — Scale and multi-region
  - [ ] Sharded Redis, hot keys
  - [ ] Eventual sync across regions
  - [ ] Cost of strictness
  - [ ] Dynamic limits

### Day 44 · Fri 15 Jan 2027 · 90 min
- [ ] **DSA · 45 min** — Min Stack
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Design: Rate limiter · 45 min** — Failure modes
  - [ ] Fail-open vs fail-closed
  - [ ] Redis down
  - [ ] Metrics on rejects
  - [ ] Abuse bypass

### Day 45 · Sat 16 Jan 2027 · 210 min
- [ ] **Learn · 90 min** — Write design doc #2 (rate limiter)
  - [ ] Reuse template
  - [ ] Compare 3 designs
  - [ ] Decision record
  - [ ] Capacity numbers
- [ ] **Build · 120 min** — Lua limiter + doc #2
  - [ ] Port Dec limiter to atomic Lua script
  - [ ] Concurrency test (parallel burst)
  - [ ] Finalise doc #2
  - [ ] Self-mock 35 min, record

### Day 46 · Sun 17 Jan 2027 · 180 min
- [ ] **DSA · 90 min**
  - [ ] Redo hardest problem #1 from scratch, no notes (30 min)
  - [ ] Redo hardest problem #2 from scratch, no notes (30 min)
  - [ ] Add to pattern cheat-sheet: Linked lists + stacks (20 min)
  - [ ] Update [dsa-tracker](../dsa-tracker.md) (10 min)
- [ ] **Weekly review · 90 min**
  - [ ] Retro: be honest, untick anything not really done (10 min)
  - [ ] Write 5 interview-style Q&A from this week → [interview-qa](../interview-qa.md) (30 min)
  - [ ] Teach-back: explain the week's hardest concept aloud for 10 min, no notes (15 min)
  - [ ] Catch-up slot: finish anything unchecked; if none, extra DSA / revision (35 min)

## Week 8
**Design: Notification service · 18 Jan – 24 Jan 2027 · DSA: Stacks + binary trees**

Course/resource: Saha — Rocking System Design (continue)

### Day 47 · Mon 18 Jan 2027 · 90 min
- [ ] **DSA · 45 min** — Daily Temperatures
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Design: Notification service · 45 min** — Requirements and flows
  - [ ] Channels (push / email / SMS / in-app)
  - [ ] Triggered vs scheduled vs bulk
  - [ ] Priority
  - [ ] Estimation

### Day 48 · Tue 19 Jan 2027 · 90 min
- [ ] **DSA · 45 min** — Evaluate Reverse Polish Notation
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Design: Notification service · 45 min** — Queue choice
  - [ ] SQS vs RabbitMQ vs Kafka
  - [ ] Delivery semantics
  - [ ] Partitioning and ordering
  - [ ] Pick for notifications

### Day 49 · Wed 20 Jan 2027 · 90 min
- [ ] **DSA · 45 min** — Invert Binary Tree
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Design: Notification service · 45 min** — Reliability
  - [ ] Retries with backoff + jitter
  - [ ] Dead-letter queues
  - [ ] Idempotency keys and dedupe
  - [ ] Poison messages

### Day 50 · Thu 21 Jan 2027 · 90 min
- [ ] **DSA · 45 min** — Maximum Depth of Binary Tree
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Design: Notification service · 45 min** — Providers and preferences
  - [ ] Provider limits and fallback
  - [ ] Templates and localisation
  - [ ] User prefs, opt-out, quiet hours
  - [ ] Compliance (unsubscribe)

### Day 51 · Fri 22 Jan 2027 · 90 min
- [ ] **DSA · 45 min** — Same Tree
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Design: Notification service · 45 min** — Scale
  - [ ] Fan-out for bulk
  - [ ] Per-provider rate limits
  - [ ] Backpressure
  - [ ] Monitoring: lag, failure rate

### Day 52 · Sat 23 Jan 2027 · 210 min
- [ ] **Learn · 90 min** — Write design doc #3 (notification service)
  - [ ] Reuse template
  - [ ] Queue comparison table
  - [ ] Retry / DLQ flow diagram
  - [ ] Capacity numbers
- [ ] **Build · 120 min** — BullMQ worker with retry + DLQ
  - [ ] Add BullMQ queue (Redis) to lab
  - [ ] Worker with exponential backoff + max attempts
  - [ ] Failed jobs → DLQ and inspect
  - [ ] Idempotency-key test

### Day 53 · Sun 24 Jan 2027 · 180 min
- [ ] **DSA · 90 min**
  - [ ] Redo hardest problem #1 from scratch, no notes (30 min)
  - [ ] Redo hardest problem #2 from scratch, no notes (30 min)
  - [ ] Add to pattern cheat-sheet: Stacks + binary trees (20 min)
  - [ ] Update [dsa-tracker](../dsa-tracker.md) (10 min)
- [ ] **Weekly review · 90 min**
  - [ ] Retro: be honest, untick anything not really done (10 min)
  - [ ] Write 5 interview-style Q&A from this week → [interview-qa](../interview-qa.md) (30 min)
  - [ ] Teach-back: explain the week's hardest concept aloud for 10 min, no notes (15 min)
  - [ ] Catch-up slot: finish anything unchecked; if none, extra DSA / revision (35 min)

## Week 9
**Design: Chat system · 25 Jan – 31 Jan 2027 · DSA: Binary trees / BST**

Course/resource: Saha — Rocking System Design (finish)

### Day 54 · Mon 25 Jan 2027 · 90 min
- [ ] **DSA · 45 min** — Binary Tree Level Order Traversal
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Design: Chat system · 45 min** — Transport
  - [ ] WebSocket vs long-poll vs SSE
  - [ ] Connection management and heartbeats
  - [ ] LB for WebSockets, sticky sessions
  - [ ] Reconnect logic

### Day 55 · Tue 26 Jan 2027 · 90 min
- [ ] **DSA · 45 min** — Validate Binary Search Tree
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Design: Chat system · 45 min** — Message model
  - [ ] 1:1 vs group
  - [ ] Storage (wide-column / KV), per-chat ordering
  - [ ] History pagination
  - [ ] Message IDs

### Day 56 · Wed 27 Jan 2027 · 90 min
- [ ] **DSA · 45 min** — Lowest Common Ancestor of a Binary Search Tree
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Design: Chat system · 45 min** — Fan-out and presence
  - [ ] Group fan-out
  - [ ] Presence / last-seen at scale
  - [ ] Pub/sub across servers
  - [ ] Typing indicators

### Day 57 · Thu 28 Jan 2027 · 90 min
- [ ] **DSA · 45 min** — Kth Smallest Element in a BST
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Design: Chat system · 45 min** — Delivery guarantees
  - [ ] Sent / delivered / read receipts
  - [ ] Offline queue + push
  - [ ] At-least-once + dedupe
  - [ ] Multi-device sync

### Day 58 · Fri 29 Jan 2027 · 90 min
- [ ] **DSA · 45 min** — Binary Tree Right Side View
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Design: Chat system · 45 min** — Scale and extras
  - [ ] Media upload (pre-signed URLs, CDN)
  - [ ] Sharding by chat / user
  - [ ] Hot groups
  - [ ] E2E encryption overview

### Day 59 · Sat 30 Jan 2027 · 210 min
- [ ] **Learn · 90 min** — Write design doc #4 (chat)
  - [ ] Reuse template
  - [ ] Transport decision
  - [ ] Fan-out strategy
  - [ ] Failure modes
- [ ] **Build · 120 min** — Mini WebSocket chat prototype
  - [ ] Node ws server + simple React client
  - [ ] Rooms + message ack
  - [ ] Persist last N messages
  - [ ] Self-mock chat design 45 min, record

### Day 60 · Sun 31 Jan 2027 · 180 min
- [ ] **DSA · 90 min**
  - [ ] Redo hardest problem #1 from scratch, no notes (30 min)
  - [ ] Redo hardest problem #2 from scratch, no notes (30 min)
  - [ ] Add to pattern cheat-sheet: Binary trees / BST (20 min)
  - [ ] Update [dsa-tracker](../dsa-tracker.md) (10 min)
- [ ] **Weekly review · 90 min**
  - [ ] Retro: be honest, untick anything not really done (10 min)
  - [ ] Write 5 interview-style Q&A from this week → [interview-qa](../interview-qa.md) (30 min)
  - [ ] Teach-back: explain the week's hardest concept aloud for 10 min, no notes (15 min)
  - [ ] Catch-up slot: finish anything unchecked; if none, extra DSA / revision (35 min)
  - [ ] January retro: 4 design docs done? course finished? note slips
