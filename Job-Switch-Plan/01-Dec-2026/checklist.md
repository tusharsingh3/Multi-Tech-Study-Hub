# December 2026 — System Design Fundamentals + Node.js Deep Dive

> Checked = explicitly confirmed complete by learner. Never auto-marked.
>
> Template (14 hr/wk): Mon–Fri 90 min (45 DSA + 45 topic) · Sat 210 min (90 learn + 120 build) · Sun 180 min (90 DSA + 90 review).
> Missed a day? Do it in the Sunday catch-up slot. Do not skip DSA; do drop extra reading first.

## Month goals
- [ ] Finish Kane system-design course
- [ ] Redis cache-aside + invalidation live in lab API
- [ ] Redis token-bucket rate-limit middleware
- [ ] Load-test numbers before / after cache in lab README
- [ ] Work: write 1 ADR / RFC or lead 1 design review at current job this month
- [ ] Work: take 1 ownership item (on-call, incident follow-up, design decision) this month

## End-of-month milestone
- [ ] LeetCode solved ≥ 23 total (planned cumulative at end of Week 5)

## Weeks
- [Week 1](#week-1) — System Design (03 Dec – 06 Dec)
- [Week 2](#week-2) — System Design (07 Dec – 13 Dec)
- [Week 3](#week-3) — Node.js (14 Dec – 20 Dec)
- [Week 4](#week-4) — Node.js (21 Dec – 27 Dec)
- [Week 5](#week-5) — System Design (28 Dec – 03 Jan)

## Week 1
**System Design · 03 Dec – 06 Dec 2026 · DSA: Arrays + hashing intro**

Course/resource: Kane — Mastering the System Design Interview (enrol BEFORE Day 1)

### Day 1 · Thu 03 Dec 2026 · 90 min
- [ ] **DSA · 45 min** — Two Sum
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **System Design · 45 min** — Interview framework
  - [ ] Enrol in Kane course + watch intro
  - [ ] 4-step framework: requirements → estimation → high-level → deep dive
  - [ ] Functional vs non-functional requirements
  - [ ] What senior interviewers look for (trade-offs, not buzzwords)

### Day 2 · Fri 04 Dec 2026 · 90 min
- [ ] **DSA · 45 min** — Best Time to Buy and Sell Stock
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **System Design · 45 min** — Back-of-envelope estimation
  - [ ] Latency numbers every dev should know
  - [ ] QPS / DAU math, read:write ratio
  - [ ] Storage and bandwidth estimates
  - [ ] Practice: estimate a Twitter-like app

### Day 3 · Sat 05 Dec 2026 · 210 min
- [ ] **Learn · 90 min** — Scalability basics
  - [ ] Vertical vs horizontal scaling
  - [ ] Stateless services and sessions
  - [ ] Single points of failure
  - [ ] Availability math (nines)
- [ ] **Build · 120 min** — Set up lab repo + tooling
  - [ ] Create `sysdesign-lab` repo (Node + TypeScript API skeleton)
  - [ ] Install Redis locally (native or Docker)
  - [ ] Create LeetCode account; open dsa-tracker.md
  - [ ] Add calendar blocks for the weekly template

### Day 4 · Sun 06 Dec 2026 · 180 min
- [ ] **DSA · 90 min**
  - [ ] Solve extra problem: Contains Duplicate (30 min)
  - [ ] Redo the week's hardest problem from scratch, no notes (30 min)
  - [ ] Add to pattern cheat-sheet: Arrays + hashing intro (20 min)
  - [ ] Update [dsa-tracker](../dsa-tracker.md) (10 min)
- [ ] **Weekly review · 90 min**
  - [ ] Retro: be honest, untick anything not really done (10 min)
  - [ ] Write 5 interview-style Q&A from this week → [interview-qa](../interview-qa.md) (30 min)
  - [ ] Teach-back: explain the week's hardest concept aloud for 10 min, no notes (15 min)
  - [ ] Catch-up slot: finish anything unchecked; if none, extra DSA / revision (35 min)
  - [ ] Baseline self-assessment: score yourself 1–5 on every month topic in this plan (honest) and save in interview-qa.md

## Week 2
**System Design · 07 Dec – 13 Dec 2026 · DSA: Arrays + hashing**

Course/resource: Kane — continue

### Day 5 · Mon 07 Dec 2026 · 90 min
- [ ] **DSA · 45 min** — Valid Anagram
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **System Design · 45 min** — Load balancing
  - [ ] L4 vs L7
  - [ ] Algorithms (round robin, least connections, consistent hash)
  - [ ] Health checks and failover
  - [ ] Sticky sessions trade-offs

### Day 6 · Tue 08 Dec 2026 · 90 min
- [ ] **DSA · 45 min** — Group Anagrams
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **System Design · 45 min** — Caching
  - [ ] Cache-aside, write-through, write-back
  - [ ] Eviction (LRU/LFU) and TTL
  - [ ] Cache stampede / thundering herd
  - [ ] Invalidation strategies

### Day 7 · Wed 09 Dec 2026 · 90 min
- [ ] **DSA · 45 min** — Top K Frequent Elements
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **System Design · 45 min** — CDN and edge
  - [ ] Push vs pull CDN
  - [ ] Cache-Control headers, ETag
  - [ ] Invalidation and versioned assets
  - [ ] When a CDN does not help

### Day 8 · Thu 10 Dec 2026 · 90 min
- [ ] **DSA · 45 min** — Product of Array Except Self
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **System Design · 45 min** — Databases: SQL vs NoSQL
  - [ ] ACID vs BASE
  - [ ] Relational, document, KV, wide-column, graph
  - [ ] Choose by access pattern
  - [ ] Joins vs denormalization

### Day 9 · Fri 11 Dec 2026 · 90 min
- [ ] **DSA · 45 min** — Longest Consecutive Sequence
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **System Design · 45 min** — Indexing and replication
  - [ ] B-tree vs LSM-tree
  - [ ] Leader-follower, multi-leader
  - [ ] Replication lag and read-your-writes
  - [ ] Failover

### Day 10 · Sat 12 Dec 2026 · 210 min
- [ ] **Learn · 90 min** — Partitioning and sharding
  - [ ] Range / hash / directory sharding
  - [ ] Consistent hashing + virtual nodes
  - [ ] Hot partitions
  - [ ] Re-sharding pain
- [ ] **Build · 120 min** — Cache-aside with Redis on one endpoint
  - [ ] Pick one slow read endpoint in lab API
  - [ ] Add Redis cache-aside with TTL
  - [ ] Add hit/miss counters
  - [ ] Note baseline latency before caching

### Day 11 · Sun 13 Dec 2026 · 180 min
- [ ] **DSA · 90 min**
  - [ ] Redo hardest problem #1 from scratch, no notes (30 min)
  - [ ] Redo hardest problem #2 from scratch, no notes (30 min)
  - [ ] Add to pattern cheat-sheet: Arrays + hashing (20 min)
  - [ ] Update [dsa-tracker](../dsa-tracker.md) (10 min)
- [ ] **Weekly review · 90 min**
  - [ ] Retro: be honest, untick anything not really done (10 min)
  - [ ] Write 5 interview-style Q&A from this week → [interview-qa](../interview-qa.md) (30 min)
  - [ ] Teach-back: explain the week's hardest concept aloud for 10 min, no notes (15 min)
  - [ ] Catch-up slot: finish anything unchecked; if none, extra DSA / revision (35 min)

## Week 3
**Node.js · 14 Dec – 20 Dec 2026 · DSA: Two pointers**

Course/resource: Grider — Node JS: Advanced Concepts

### Day 12 · Mon 14 Dec 2026 · 90 min
- [ ] **DSA · 45 min** — Valid Palindrome
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Node.js · 45 min** — Event loop
  - [ ] Phases (timers, poll, check, close)
  - [ ] nextTick vs microtasks vs setImmediate
  - [ ] Starvation by sync code
  - [ ] Predict-the-output exercises

### Day 13 · Tue 15 Dec 2026 · 90 min
- [ ] **DSA · 45 min** — Two Sum II - Input Array Is Sorted
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Node.js · 45 min** — libuv and threading
  - [ ] Thread pool (fs, crypto, dns), UV_THREADPOOL_SIZE
  - [ ] Blocking vs non-blocking
  - [ ] Why CPU-bound work hurts Node
  - [ ] Measure event-loop lag

### Day 14 · Wed 16 Dec 2026 · 90 min
- [ ] **DSA · 45 min** — 3Sum
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Node.js · 45 min** — Streams
  - [ ] Readable / Writable / Transform
  - [ ] Backpressure and highWaterMark
  - [ ] pipeline() vs pipe()
  - [ ] Process a large file in constant memory

### Day 15 · Thu 17 Dec 2026 · 90 min
- [ ] **DSA · 45 min** — Container With Most Water
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Node.js · 45 min** — Worker threads
  - [ ] worker_threads vs child_process
  - [ ] Message passing, SharedArrayBuffer
  - [ ] Worker pool pattern
  - [ ] CPU-bound example (hashing / image)

### Day 16 · Fri 18 Dec 2026 · 90 min
- [ ] **DSA · 45 min** — Move Zeroes
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Node.js · 45 min** — Cluster and process management
  - [ ] cluster module, multi-core
  - [ ] PM2 vs containers
  - [ ] Zero-downtime reload
  - [ ] Shared-state problem → Redis

### Day 17 · Sat 19 Dec 2026 · 210 min
- [ ] **Learn · 90 min** — Redis caching in Node
  - [ ] ioredis / redis client
  - [ ] Cache-key design and hashing
  - [ ] Wrap a function with caching
  - [ ] Invalidate on write
- [ ] **Build · 120 min** — Redis cache layer with TTL + invalidation
  - [ ] Extract cache helper (get/set/del, namespaced keys)
  - [ ] Invalidate on POST/PUT/DELETE
  - [ ] Unit tests for the helper
  - [ ] Document design in lab README

### Day 18 · Sun 20 Dec 2026 · 180 min
- [ ] **DSA · 90 min**
  - [ ] Redo hardest problem #1 from scratch, no notes (30 min)
  - [ ] Redo hardest problem #2 from scratch, no notes (30 min)
  - [ ] Add to pattern cheat-sheet: Two pointers (20 min)
  - [ ] Update [dsa-tracker](../dsa-tracker.md) (10 min)
- [ ] **Weekly review · 90 min**
  - [ ] Retro: be honest, untick anything not really done (10 min)
  - [ ] Write 5 interview-style Q&A from this week → [interview-qa](../interview-qa.md) (30 min)
  - [ ] Teach-back: explain the week's hardest concept aloud for 10 min, no notes (15 min)
  - [ ] Catch-up slot: finish anything unchecked; if none, extra DSA / revision (35 min)

## Week 4
**Node.js · 21 Dec – 27 Dec 2026 · DSA: Strings + sliding window**

Course/resource: Grider — Node JS: Advanced Concepts (finish)

### Day 19 · Mon 21 Dec 2026 · 90 min
- [ ] **DSA · 45 min** — Longest Substring Without Repeating Characters
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Node.js · 45 min** — Memory and GC
  - [ ] V8 heap, young / old generation
  - [ ] Common leaks (closures, listeners, unbounded caches)
  - [ ] Heap snapshots in Chrome DevTools
  - [ ] --max-old-space-size

### Day 20 · Tue 22 Dec 2026 · 90 min
- [ ] **DSA · 45 min** — Longest Repeating Character Replacement
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Node.js · 45 min** — Profiling
  - [ ] --cpu-prof and flamegraphs
  - [ ] clinic.js doctor / flame
  - [ ] Find hot paths
  - [ ] Monitor event-loop delay

### Day 21 · Wed 23 Dec 2026 · 90 min
- [ ] **DSA · 45 min** — Permutation in String
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Node.js · 45 min** — Errors and process lifecycle
  - [ ] Operational vs programmer errors
  - [ ] unhandledRejection / uncaughtException
  - [ ] Graceful shutdown (SIGTERM, drain connections)
  - [ ] Health / readiness endpoints

### Day 22 · Thu 24 Dec 2026 · 90 min
- [ ] **DSA · 45 min** — Longest Palindromic Substring
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Node.js · 45 min** — Node security
  - [ ] helmet, CORS, rate limit
  - [ ] Input validation (zod / joi), SQL injection, prototype pollution
  - [ ] npm audit, lockfiles
  - [ ] Secrets handling

### Day 23 · Fri 25 Dec 2026 · 90 min
- [ ] **DSA · 45 min** — Palindromic Substrings
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Node.js · 45 min** — Testing
  - [ ] Jest + supertest
  - [ ] Unit vs integration vs contract tests
  - [ ] Mock at boundaries (DB / HTTP)
  - [ ] Test pyramid, flaky tests

### Day 24 · Sat 26 Dec 2026 · 210 min
- [ ] **Learn · 90 min** — TypeScript strict mode
  - [ ] strict flags, unknown vs any
  - [ ] Utility and generic types
  - [ ] Narrowing and discriminated unions
  - [ ] Type API boundaries (zod inference)
- [ ] **Build · 120 min** — Load test before/after cache
  - [ ] Write k6 or autocannon script
  - [ ] Record p50/p95/p99 and RPS without cache
  - [ ] Record with cache
  - [ ] Commit numbers + chart to lab README

### Day 25 · Sun 27 Dec 2026 · 180 min
- [ ] **DSA · 90 min**
  - [ ] Redo hardest problem #1 from scratch, no notes (30 min)
  - [ ] Redo hardest problem #2 from scratch, no notes (30 min)
  - [ ] Add to pattern cheat-sheet: Strings + sliding window (20 min)
  - [ ] Update [dsa-tracker](../dsa-tracker.md) (10 min)
- [ ] **Weekly review · 90 min**
  - [ ] Retro: be honest, untick anything not really done (10 min)
  - [ ] Write 5 interview-style Q&A from this week → [interview-qa](../interview-qa.md) (30 min)
  - [ ] Teach-back: explain the week's hardest concept aloud for 10 min, no notes (15 min)
  - [ ] Catch-up slot: finish anything unchecked; if none, extra DSA / revision (35 min)

## Week 5
**System Design · 28 Dec – 03 Jan 2027 · DSA: Prefix sums, intervals, matrix**

Course/resource: Kane — finish remaining sections

### Day 26 · Mon 28 Dec 2026 · 90 min
- [ ] **DSA · 45 min** — Maximum Subarray
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **System Design · 45 min** — API design
  - [ ] REST resource modeling, status codes
  - [ ] Pagination (offset vs cursor)
  - [ ] Idempotency keys and retries
  - [ ] Versioning and error format

### Day 27 · Tue 29 Dec 2026 · 90 min
- [ ] **DSA · 45 min** — Subarray Sum Equals K
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **System Design · 45 min** — Rate-limiting algorithms
  - [ ] Fixed window, sliding window log / counter
  - [ ] Token bucket, leaky bucket
  - [ ] Per-user vs per-IP vs per-endpoint
  - [ ] 429 + Retry-After headers

### Day 28 · Wed 30 Dec 2026 · 90 min
- [ ] **DSA · 45 min** — Rotate Array
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **System Design · 45 min** — Auth
  - [ ] Session vs JWT trade-offs
  - [ ] OAuth2 (auth code + PKCE) and OIDC
  - [ ] Refresh token rotation
  - [ ] RBAC vs ABAC

### Day 29 · Thu 31 Dec 2026 · 90 min
- [ ] **DSA · 45 min** — Merge Intervals
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **System Design · 45 min** — CAP and consistency
  - [ ] CAP / PACELC
  - [ ] Strong, eventual, causal consistency
  - [ ] Quorum reads/writes
  - [ ] Real systems (DynamoDB, Postgres, Cassandra)

### Day 30 · Fri 01 Jan 2027 · 90 min
- [ ] **DSA · 45 min** — Set Matrix Zeroes
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **System Design · 45 min** — Message queues intro
  - [ ] Why queues (decoupling, buffering)
  - [ ] At-least-once vs at-most-once vs exactly-once
  - [ ] Ordering and partitions
  - [ ] Queue vs pub/sub vs log (Kafka)

### Day 31 · Sat 02 Jan 2027 · 210 min
- [ ] **Learn · 90 min** — Redis in depth
  - [ ] Data structures (hash, zset, list, stream)
  - [ ] Persistence (RDB / AOF)
  - [ ] Pub/sub and streams
  - [ ] Lua scripts and atomicity
- [ ] **Build · 120 min** — Redis token-bucket rate limiter middleware
  - [ ] Implement token bucket with Redis (INCR/EXPIRE first)
  - [ ] Express middleware + 429 + Retry-After
  - [ ] Test with k6 burst
  - [ ] Write 1-page results note

### Day 32 · Sun 03 Jan 2027 · 180 min
- [ ] **DSA · 90 min**
  - [ ] Redo hardest problem #1 from scratch, no notes (30 min)
  - [ ] Redo hardest problem #2 from scratch, no notes (30 min)
  - [ ] Add to pattern cheat-sheet: Prefix sums, intervals, matrix (20 min)
  - [ ] Update [dsa-tracker](../dsa-tracker.md) (10 min)
- [ ] **Weekly review · 90 min**
  - [ ] Retro: be honest, untick anything not really done (10 min)
  - [ ] Write 5 interview-style Q&A from this week → [interview-qa](../interview-qa.md) (30 min)
  - [ ] Teach-back: explain the week's hardest concept aloud for 10 min, no notes (15 min)
  - [ ] Catch-up slot: finish anything unchecked; if none, extra DSA / revision (35 min)
  - [ ] December retro: tick monthly goals, note what slipped and why
