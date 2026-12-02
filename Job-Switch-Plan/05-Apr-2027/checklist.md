# April 2027 — Microservices, Databases, Design Sprint

> Checked = explicitly confirmed complete by learner. Never auto-marked.
>
> Template (14 hr/wk): Mon–Fri 90 min (45 DSA + 45 topic) · Sat 210 min (90 learn + 120 build) · Sun 180 min (90 DSA + 90 review).
> Missed a day? Do it in the Sunday catch-up slot. Do not skip DSA; do drop extra reading first.

## Month goals
- [ ] Saga + outbox implemented
- [ ] Design docs #5–#7 (e-commerce saga, news feed, +1)
- [ ] Query-tuning case study (sanitised, with numbers)
- [ ] Finish Lavi microservices course
- [ ] Work: write 1 ADR / RFC or lead 1 design review at current job this month
- [ ] Work: take 1 ownership item (on-call, incident follow-up, design decision) this month

## End-of-month milestone
- [ ] LeetCode solved ≥ 112 total (planned cumulative at end of Week 22)

## Weeks
- [Week 19](#week-19) — Microservices (05 Apr – 11 Apr)
- [Week 20](#week-20) — Microservices (12 Apr – 18 Apr)
- [Week 21](#week-21) — Databases (19 Apr – 25 Apr)
- [Week 22](#week-22) — Design sprint (26 Apr – 02 May)

## Week 19
**Microservices · 05 Apr – 11 Apr 2027 · DSA: 1-D DP**

Course/resource: Lavi — Microservices Architecture: The Complete Guide (enrol by Mon)

### Day 124 · Mon 05 Apr 2027 · 90 min
- [ ] **DSA · 45 min** — Climbing Stairs
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Microservices · 45 min** — Monolith vs microservices
  - [ ] When NOT to split
  - [ ] Modular monolith
  - [ ] Costs (ops, latency, data)
  - [ ] Enrol + watch intro

### Day 125 · Tue 06 Apr 2027 · 90 min
- [ ] **DSA · 45 min** — House Robber
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Microservices · 45 min** — Service boundaries
  - [ ] DDD bounded contexts
  - [ ] Aggregates
  - [ ] Conway's law
  - [ ] Split by capability

### Day 126 · Wed 07 Apr 2027 · 90 min
- [ ] **DSA · 45 min** — House Robber II
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Microservices · 45 min** — Sync communication
  - [ ] REST vs gRPC
  - [ ] API gateway / BFF
  - [ ] Timeouts and retries
  - [ ] Versioning

### Day 127 · Thu 08 Apr 2027 · 90 min
- [ ] **DSA · 45 min** — Longest Increasing Subsequence
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Microservices · 45 min** — Async communication
  - [ ] Events vs commands
  - [ ] Pub/sub
  - [ ] Kafka vs RabbitMQ basics
  - [ ] Event schema evolution

### Day 128 · Fri 09 Apr 2027 · 90 min
- [ ] **DSA · 45 min** — Coin Change
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Microservices · 45 min** — Data
  - [ ] Database-per-service
  - [ ] Shared-DB anti-pattern
  - [ ] Eventual consistency
  - [ ] Reporting across services

### Day 129 · Sat 10 Apr 2027 · 210 min
- [ ] **Learn · 90 min** — Resilience
  - [ ] Circuit breaker
  - [ ] Retry + jitter
  - [ ] Bulkhead
  - [ ] Timeouts and fallbacks
- [ ] **Build · 120 min** — Split lab app into 2 services
  - [ ] Extract 'orders' and 'inventory'
  - [ ] Sync call with timeout + circuit breaker
  - [ ] Async event via queue
  - [ ] Run both in compose / K8s

### Day 130 · Sun 11 Apr 2027 · 180 min
- [ ] **DSA · 90 min**
  - [ ] Solve extra problem: Perfect Squares (30 min)
  - [ ] Redo the week's hardest problem from scratch, no notes (30 min)
  - [ ] Add to pattern cheat-sheet: 1-D DP (20 min)
  - [ ] Update [dsa-tracker](../dsa-tracker.md) (10 min)
- [ ] **Weekly review · 90 min**
  - [ ] Retro: be honest, untick anything not really done (10 min)
  - [ ] Write 5 interview-style Q&A from this week → [interview-qa](../interview-qa.md) (30 min)
  - [ ] Teach-back: explain the week's hardest concept aloud for 10 min, no notes (15 min)
  - [ ] Catch-up slot: finish anything unchecked; if none, extra DSA / revision (35 min)

## Week 20
**Microservices · 12 Apr – 18 Apr 2027 · DSA: DP**

Course/resource: Lavi — continue / finish

### Day 131 · Mon 12 Apr 2027 · 90 min
- [ ] **DSA · 45 min** — Word Break
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Microservices · 45 min** — Service discovery and config
  - [ ] DNS / K8s discovery
  - [ ] Config management
  - [ ] Feature flags
  - [ ] Gateway routing

### Day 132 · Tue 13 Apr 2027 · 90 min
- [ ] **DSA · 45 min** — Decode Ways
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Microservices · 45 min** — CQRS and event sourcing
  - [ ] Command / query split
  - [ ] Event store
  - [ ] Projections
  - [ ] When it is overkill

### Day 133 · Wed 14 Apr 2027 · 90 min
- [ ] **DSA · 45 min** — Maximum Product Subarray
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Microservices · 45 min** — Distributed transactions
  - [ ] 2PC drawbacks
  - [ ] Saga choreography vs orchestration
  - [ ] Compensations
  - [ ] Timeouts

### Day 134 · Thu 15 Apr 2027 · 90 min
- [ ] **DSA · 45 min** — Partition Equal Subset Sum
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Microservices · 45 min** — Idempotency and delivery
  - [ ] Idempotent consumers
  - [ ] Outbox pattern
  - [ ] Dedup keys
  - [ ] The 'exactly-once' myth

### Day 135 · Fri 16 Apr 2027 · 90 min
- [ ] **DSA · 45 min** — Min Cost Climbing Stairs
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Microservices · 45 min** — Observability across services
  - [ ] Trace propagation
  - [ ] Correlation IDs
  - [ ] Dependency maps
  - [ ] Service-level dashboards

### Day 136 · Sat 17 Apr 2027 · 210 min
- [ ] **Learn · 90 min** — Evolution
  - [ ] Backward-compatible changes
  - [ ] Consumer-driven contract tests (Pact)
  - [ ] Strangler-fig migration
  - [ ] Versioning policy
- [ ] **Build · 120 min** — Saga + outbox + design doc #5
  - [ ] Implement order → inventory saga with compensation
  - [ ] Outbox table + relay worker
  - [ ] Failure test (kill service mid-saga)
  - [ ] Design doc #5: e-commerce order flow

### Day 137 · Sun 18 Apr 2027 · 180 min
- [ ] **DSA · 90 min**
  - [ ] Solve extra problem: Triangle (30 min)
  - [ ] Redo the week's hardest problem from scratch, no notes (30 min)
  - [ ] Add to pattern cheat-sheet: DP (20 min)
  - [ ] Update [dsa-tracker](../dsa-tracker.md) (10 min)
- [ ] **Weekly review · 90 min**
  - [ ] Retro: be honest, untick anything not really done (10 min)
  - [ ] Write 5 interview-style Q&A from this week → [interview-qa](../interview-qa.md) (30 min)
  - [ ] Teach-back: explain the week's hardest concept aloud for 10 min, no notes (15 min)
  - [ ] Catch-up slot: finish anything unchecked; if none, extra DSA / revision (35 min)

## Week 21
**Databases · 19 Apr – 25 Apr 2027 · DSA: 2-D DP**

Course/resource: No verified course — MSSQL / Postgres docs, Use The Index Luke, Mongo / DynamoDB docs

### Day 138 · Mon 19 Apr 2027 · 90 min
- [ ] **DSA · 45 min** — Unique Paths
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Databases · 45 min** — Execution plans
  - [ ] Read plans (seek / scan / lookup)
  - [ ] Estimated vs actual rows
  - [ ] Parameter sniffing (MSSQL)
  - [ ] SSMS plans + EXPLAIN ANALYZE

### Day 139 · Tue 20 Apr 2027 · 90 min
- [ ] **DSA · 45 min** — Longest Common Subsequence
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Databases · 45 min** — Index design
  - [ ] Composite order and selectivity
  - [ ] Covering / included columns
  - [ ] Filtered indexes
  - [ ] Index cost on writes

### Day 140 · Wed 21 Apr 2027 · 90 min
- [ ] **DSA · 45 min** — Edit Distance
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Databases · 45 min** — Transactions and locking
  - [ ] Isolation levels
  - [ ] Locking vs MVCC (RCSI / snapshot)
  - [ ] Deadlocks: detect and prevent
  - [ ] Optimistic vs pessimistic

### Day 141 · Thu 22 Apr 2027 · 90 min
- [ ] **DSA · 45 min** — Coin Change II
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Databases · 45 min** — Postgres essentials
  - [ ] MVCC and VACUUM
  - [ ] JSONB, CTEs, window functions
  - [ ] MSSQL ↔ Postgres differences
  - [ ] Extensions overview

### Day 142 · Fri 23 Apr 2027 · 90 min
- [ ] **DSA · 45 min** — Target Sum
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Databases · 45 min** — Scaling databases
  - [ ] Partitioning
  - [ ] Replication and pooling (PgBouncer, pool sizing)
  - [ ] Read / write splitting
  - [ ] Archival

### Day 143 · Sat 24 Apr 2027 · 210 min
- [ ] **Learn · 90 min** — NoSQL modeling
  - [ ] Mongo: embed vs reference
  - [ ] DynamoDB access-pattern-first
  - [ ] Denormalisation trade-offs
  - [ ] When NOT to use NoSQL
- [ ] **Build · 120 min** — Query-tuning case study
  - [ ] Pick a slow query from work (SANITISE: no company data / schema names)
  - [ ] Capture before plan + timing
  - [ ] Tune index / query, capture after
  - [ ] Write 1-page case study (resume bullet with numbers)

### Day 144 · Sun 25 Apr 2027 · 180 min
- [ ] **DSA · 90 min**
  - [ ] Solve extra problem: Interleaving String (30 min)
  - [ ] Redo the week's hardest problem from scratch, no notes (30 min)
  - [ ] Add to pattern cheat-sheet: 2-D DP (20 min)
  - [ ] Update [dsa-tracker](../dsa-tracker.md) (10 min)
- [ ] **Weekly review · 90 min**
  - [ ] Retro: be honest, untick anything not really done (10 min)
  - [ ] Write 5 interview-style Q&A from this week → [interview-qa](../interview-qa.md) (30 min)
  - [ ] Teach-back: explain the week's hardest concept aloud for 10 min, no notes (15 min)
  - [ ] Catch-up slot: finish anything unchecked; if none, extra DSA / revision (35 min)

## Week 22
**Design sprint · 26 Apr – 02 May 2027 · DSA: Greedy + bits**

Course/resource: Saha / Kane notes for reference

### Day 145 · Mon 26 Apr 2027 · 90 min
- [ ] **DSA · 45 min** — Jump Game
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Design sprint · 45 min** — News feed
  - [ ] Fan-out on write vs read
  - [ ] Ranking basics
  - [ ] Celebrity problem
  - [ ] Cache layers

### Day 146 · Tue 27 Apr 2027 · 90 min
- [ ] **DSA · 45 min** — Jump Game II
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Design sprint · 45 min** — Video streaming
  - [ ] Upload and transcoding pipeline
  - [ ] Adaptive bitrate + CDN
  - [ ] Metadata vs blob storage
  - [ ] Cost drivers

### Day 147 · Wed 28 Apr 2027 · 90 min
- [ ] **DSA · 45 min** — Gas Station
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Design sprint · 45 min** — Search autocomplete
  - [ ] Trie vs inverted index
  - [ ] Top-K ranking
  - [ ] Caching and prefix sharding
  - [ ] Freshness

### Day 148 · Thu 29 Apr 2027 · 90 min
- [ ] **DSA · 45 min** — Single Number
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Design sprint · 45 min** — Geo / ride-hailing
  - [ ] Geohash / quadtree
  - [ ] Matching and location updates
  - [ ] Surge-pricing idea
  - [ ] Real-time channel

### Day 149 · Fri 30 Apr 2027 · 90 min
- [ ] **DSA · 45 min** — Number of 1 Bits
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Design sprint · 45 min** — File storage (Dropbox)
  - [ ] Chunking and dedup
  - [ ] Sync and conflict resolution
  - [ ] Metadata DB
  - [ ] Sharing / permissions

### Day 150 · Sat 01 May 2027 · 210 min
- [ ] **Learn · 90 min** — Write design doc #6 (news feed)
  - [ ] Reuse template
  - [ ] Fan-out decision
  - [ ] Ranking + cache layers
  - [ ] Capacity numbers
- [ ] **Build · 120 min** — Doc #7 + timed self-mock
  - [ ] Doc #7 (pick video streaming OR file storage)
  - [ ] Self-mock one design in 45 min, record
  - [ ] Review recording: structure, filler words
  - [ ] Fix top 3 issues

### Day 151 · Sun 02 May 2027 · 180 min
- [ ] **DSA · 90 min**
  - [ ] Solve extra problem: Counting Bits (30 min)
  - [ ] Redo the week's hardest problem from scratch, no notes (30 min)
  - [ ] Add to pattern cheat-sheet: Greedy + bits (20 min)
  - [ ] Update [dsa-tracker](../dsa-tracker.md) (10 min)
- [ ] **Weekly review · 90 min**
  - [ ] Retro: be honest, untick anything not really done (10 min)
  - [ ] Write 5 interview-style Q&A from this week → [interview-qa](../interview-qa.md) (30 min)
  - [ ] Teach-back: explain the week's hardest concept aloud for 10 min, no notes (15 min)
  - [ ] Catch-up slot: finish anything unchecked; if none, extra DSA / revision (35 min)
  - [ ] April retro: 7 design docs done? microservices course done? note slips
