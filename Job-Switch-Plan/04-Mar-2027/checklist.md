# March 2027 — AWS, Terraform, Security

> Checked = explicitly confirmed complete by learner. Never auto-marked.
>
> Template (14 hr/wk): Mon–Fri 90 min (45 DSA + 45 topic) · Sat 210 min (90 learn + 120 build) · Sun 180 min (90 DSA + 90 review).
> Missed a day? Do it in the Sunday catch-up slot. Do not skip DSA; do drop extra reading first.

## Month goals
- [ ] VPC + RDS + ECS Fargate deploy behind ALB
- [ ] Terraform for the whole stack, destroyed after use
- [ ] OWASP Top 10 reviewed against project
- [ ] Portfolio README: diagram, cost, metrics
- [ ] Work: write 1 ADR / RFC or lead 1 design review at current job this month
- [ ] Work: take 1 ownership item (on-call, incident follow-up, design decision) this month

## End-of-month milestone
- [ ] LeetCode solved ≥ 88 total (planned cumulative at end of Week 18)

## Weeks
- [Week 14](#week-14) — AWS (01 Mar – 07 Mar)
- [Week 15](#week-15) — AWS (08 Mar – 14 Mar)
- [Week 16](#week-16) — AWS (15 Mar – 21 Mar)
- [Week 17](#week-17) — Terraform (22 Mar – 28 Mar)
- [Week 18](#week-18) — Architecture + Security (29 Mar – 04 Apr)

## Week 14
**AWS · 01 Mar – 07 Mar 2027 · DSA: Graphs BFS/DFS**

Course/resource: Maarek — Ultimate AWS SAA 2026 (sections only; enrol by Mon)

### Day 89 · Mon 01 Mar 2027 · 90 min
- [ ] **DSA · 45 min** — Number of Islands
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **AWS · 45 min** — AWS foundations and IAM
  - [ ] Regions / AZs / edge
  - [ ] Users, groups, roles, policies
  - [ ] Least privilege, MFA, root hygiene
  - [ ] SET A BILLING ALARM / BUDGET TODAY

### Day 90 · Tue 02 Mar 2027 · 90 min
- [ ] **DSA · 45 min** — Max Area of Island
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **AWS · 45 min** — EC2
  - [ ] Instance types and pricing (on-demand / reserved / spot)
  - [ ] AMIs, EBS vs instance store
  - [ ] Security groups
  - [ ] User data

### Day 91 · Wed 03 Mar 2027 · 90 min
- [ ] **DSA · 45 min** — Clone Graph
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **AWS · 45 min** — VPC
  - [ ] CIDR and subnets (public / private)
  - [ ] IGW, NAT, route tables
  - [ ] SG vs NACL
  - [ ] VPC endpoints

### Day 92 · Thu 04 Mar 2027 · 90 min
- [ ] **DSA · 45 min** — Pacific Atlantic Water Flow
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **AWS · 45 min** — Load balancing and scaling
  - [ ] ALB vs NLB
  - [ ] Target groups, health checks
  - [ ] Auto Scaling policies
  - [ ] Multi-AZ HA

### Day 93 · Fri 05 Mar 2027 · 90 min
- [ ] **DSA · 45 min** — Rotting Oranges
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **AWS · 45 min** — S3
  - [ ] Storage classes and lifecycle
  - [ ] Versioning, replication
  - [ ] Bucket policies, Block Public Access
  - [ ] Pre-signed URLs

### Day 94 · Sat 06 Mar 2027 · 210 min
- [ ] **Learn · 90 min** — DNS and CDN
  - [ ] Route 53 routing policies
  - [ ] CloudFront distributions + OAC
  - [ ] ACM certificates
  - [ ] Latency / failover patterns
- [ ] **Build · 120 min** — VPC from scratch
  - [ ] VPC with public + private subnets (2 AZs)
  - [ ] NAT + route tables
  - [ ] Diagram in README
  - [ ] Teardown notes (cost control)

### Day 95 · Sun 07 Mar 2027 · 180 min
- [ ] **DSA · 90 min**
  - [ ] Redo hardest problem #1 from scratch, no notes (30 min)
  - [ ] Redo hardest problem #2 from scratch, no notes (30 min)
  - [ ] Add to pattern cheat-sheet: Graphs BFS/DFS (20 min)
  - [ ] Update [dsa-tracker](../dsa-tracker.md) (10 min)
- [ ] **Weekly review · 90 min**
  - [ ] Retro: be honest, untick anything not really done (10 min)
  - [ ] Write 5 interview-style Q&A from this week → [interview-qa](../interview-qa.md) (30 min)
  - [ ] Teach-back: explain the week's hardest concept aloud for 10 min, no notes (15 min)
  - [ ] Catch-up slot: finish anything unchecked; if none, extra DSA / revision (35 min)

## Week 15
**AWS · 08 Mar – 14 Mar 2027 · DSA: Graphs: topo sort, union-find**

Course/resource: Maarek — continue (sections only)

### Day 96 · Mon 08 Mar 2027 · 90 min
- [ ] **DSA · 45 min** — Course Schedule
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **AWS · 45 min** — RDS / Aurora
  - [ ] Multi-AZ vs read replicas
  - [ ] Backups and PITR
  - [ ] Parameter groups
  - [ ] Aurora vs RDS

### Day 97 · Tue 09 Mar 2027 · 90 min
- [ ] **DSA · 45 min** — Course Schedule II
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **AWS · 45 min** — DynamoDB
  - [ ] Partition / sort key design
  - [ ] GSI / LSI
  - [ ] Capacity modes
  - [ ] Single-table design intro

### Day 98 · Wed 10 Mar 2027 · 90 min
- [ ] **DSA · 45 min** — Redundant Connection
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **AWS · 45 min** — ElastiCache
  - [ ] Redis vs Memcached
  - [ ] Cluster mode
  - [ ] Eviction and persistence
  - [ ] Use cases

### Day 99 · Thu 11 Mar 2027 · 90 min
- [ ] **DSA · 45 min** — Surrounded Regions
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **AWS · 45 min** — Messaging
  - [ ] SQS standard / FIFO, DLQ
  - [ ] SNS fan-out
  - [ ] EventBridge
  - [ ] Choosing among them

### Day 100 · Fri 12 Mar 2027 · 90 min
- [ ] **DSA · 45 min** — Word Ladder
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **AWS · 45 min** — Serverless
  - [ ] Lambda model (cold starts, limits)
  - [ ] API Gateway
  - [ ] Step Functions overview
  - [ ] When serverless fits

### Day 101 · Sat 13 Mar 2027 · 210 min
- [ ] **Learn · 90 min** — Monitoring
  - [ ] CloudWatch metrics / logs / alarms
  - [ ] CloudTrail
  - [ ] X-Ray overview
  - [ ] Cost of logging
- [ ] **Build · 120 min** — App + RDS in private subnet
  - [ ] Launch RDS (free tier) in private subnet
  - [ ] Reach it via SSM Session Manager / bastion
  - [ ] SG rules (app → db only)
  - [ ] Snapshot + restore test, then delete

### Day 102 · Sun 14 Mar 2027 · 180 min
- [ ] **DSA · 90 min**
  - [ ] Redo hardest problem #1 from scratch, no notes (30 min)
  - [ ] Redo hardest problem #2 from scratch, no notes (30 min)
  - [ ] Add to pattern cheat-sheet: Graphs: topo sort, union-find (20 min)
  - [ ] Update [dsa-tracker](../dsa-tracker.md) (10 min)
- [ ] **Weekly review · 90 min**
  - [ ] Retro: be honest, untick anything not really done (10 min)
  - [ ] Write 5 interview-style Q&A from this week → [interview-qa](../interview-qa.md) (30 min)
  - [ ] Teach-back: explain the week's hardest concept aloud for 10 min, no notes (15 min)
  - [ ] Catch-up slot: finish anything unchecked; if none, extra DSA / revision (35 min)

## Week 16
**AWS · 15 Mar – 21 Mar 2027 · DSA: Graphs: shortest path, MST**

Course/resource: Maarek — continue (sections only)

### Day 103 · Mon 15 Mar 2027 · 90 min
- [ ] **DSA · 45 min** — Network Delay Time
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **AWS · 45 min** — ECR
  - [ ] Repositories, lifecycle policies
  - [ ] Image scanning
  - [ ] Auth from CI
  - [ ] Tagging

### Day 104 · Tue 16 Mar 2027 · 90 min
- [ ] **DSA · 45 min** — Cheapest Flights Within K Stops
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **AWS · 45 min** — ECS / Fargate
  - [ ] Task definitions
  - [ ] Services and desired count
  - [ ] Fargate vs EC2 launch type
  - [ ] ECS vs EKS trade-offs

### Day 105 · Wed 17 Mar 2027 · 90 min
- [ ] **DSA · 45 min** — Min Cost to Connect All Points
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **AWS · 45 min** — ALB + ECS
  - [ ] Target groups
  - [ ] Health checks
  - [ ] Path-based routing
  - [ ] Blue-green with CodeDeploy overview

### Day 106 · Thu 18 Mar 2027 · 90 min
- [ ] **DSA · 45 min** — Path With Minimum Effort
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **AWS · 45 min** — Config and secrets
  - [ ] Secrets Manager vs SSM Parameter Store
  - [ ] Task role vs execution role
  - [ ] Env injection
  - [ ] Rotation

### Day 107 · Fri 19 Mar 2027 · 90 min
- [ ] **DSA · 45 min** — Is Graph Bipartite?
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **AWS · 45 min** — CI/CD to AWS
  - [ ] GitHub Actions OIDC → AWS role
  - [ ] Push to ECR, update service
  - [ ] Rollback
  - [ ] Pipeline permissions

### Day 108 · Sat 20 Mar 2027 · 210 min
- [ ] **Learn · 90 min** — Cost basics
  - [ ] Cost Explorer and Budgets
  - [ ] Tagging strategy
  - [ ] NAT gateway and data-transfer traps
  - [ ] Free-tier limits
- [ ] **Build · 120 min** — API on ECS Fargate behind ALB
  - [ ] Push image to ECR via Actions
  - [ ] Task def + service + ALB
  - [ ] Secrets from SSM
  - [ ] Smoke test URL, then scale to 0 / destroy

### Day 109 · Sun 21 Mar 2027 · 180 min
- [ ] **DSA · 90 min**
  - [ ] Redo hardest problem #1 from scratch, no notes (30 min)
  - [ ] Redo hardest problem #2 from scratch, no notes (30 min)
  - [ ] Add to pattern cheat-sheet: Graphs: shortest path, MST (20 min)
  - [ ] Update [dsa-tracker](../dsa-tracker.md) (10 min)
- [ ] **Weekly review · 90 min**
  - [ ] Retro: be honest, untick anything not really done (10 min)
  - [ ] Write 5 interview-style Q&A from this week → [interview-qa](../interview-qa.md) (30 min)
  - [ ] Teach-back: explain the week's hardest concept aloud for 10 min, no notes (15 min)
  - [ ] Catch-up slot: finish anything unchecked; if none, extra DSA / revision (35 min)

## Week 17
**Terraform · 22 Mar – 28 Mar 2027 · DSA: Backtracking**

Course/resource: Terraform docs (course not verified — search Udemy if wanted)

### Day 110 · Mon 22 Mar 2027 · 90 min
- [ ] **DSA · 45 min** — Subsets
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Terraform · 45 min** — Basics
  - [ ] Providers / resources / data
  - [ ] init / plan / apply
  - [ ] State file purpose
  - [ ] HCL syntax

### Day 111 · Tue 23 Mar 2027 · 90 min
- [ ] **DSA · 45 min** — Combination Sum
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Terraform · 45 min** — Reusability
  - [ ] Variables, locals, outputs
  - [ ] Modules (own + registry)
  - [ ] for_each / count
  - [ ] tfvars per environment

### Day 112 · Wed 24 Mar 2027 · 90 min
- [ ] **DSA · 45 min** — Permutations
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Terraform · 45 min** — State
  - [ ] Remote state in S3 + locking
  - [ ] Drift and refresh
  - [ ] Import
  - [ ] Never commit state

### Day 113 · Thu 25 Mar 2027 · 90 min
- [ ] **DSA · 45 min** — Subsets II
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Terraform · 45 min** — Environments
  - [ ] Workspaces vs directories
  - [ ] dev / prod layout
  - [ ] Provider version pinning
  - [ ] fmt / validate / tflint

### Day 114 · Fri 26 Mar 2027 · 90 min
- [ ] **DSA · 45 min** — Letter Combinations of a Phone Number
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Terraform · 45 min** — Safe changes
  - [ ] Reading plans
  - [ ] Lifecycle (prevent_destroy)
  - [ ] Blast radius
  - [ ] Policy-as-code overview

### Day 115 · Sat 27 Mar 2027 · 210 min
- [ ] **Learn · 90 min** — Security
  - [ ] IAM least-privilege policies
  - [ ] KMS, encryption at rest / in transit
  - [ ] WAF and Shield overview
  - [ ] Secrets in Terraform (avoid plaintext)
- [ ] **Build · 120 min** — Terraform the stack
  - [ ] Module: VPC
  - [ ] Module: ECS service + ALB
  - [ ] Remote state (S3 + lock)
  - [ ] apply → verify → destroy

### Day 116 · Sun 28 Mar 2027 · 180 min
- [ ] **DSA · 90 min**
  - [ ] Redo hardest problem #1 from scratch, no notes (30 min)
  - [ ] Redo hardest problem #2 from scratch, no notes (30 min)
  - [ ] Add to pattern cheat-sheet: Backtracking (20 min)
  - [ ] Update [dsa-tracker](../dsa-tracker.md) (10 min)
- [ ] **Weekly review · 90 min**
  - [ ] Retro: be honest, untick anything not really done (10 min)
  - [ ] Write 5 interview-style Q&A from this week → [interview-qa](../interview-qa.md) (30 min)
  - [ ] Teach-back: explain the week's hardest concept aloud for 10 min, no notes (15 min)
  - [ ] Catch-up slot: finish anything unchecked; if none, extra DSA / revision (35 min)

## Week 18
**Architecture + Security · 29 Mar – 04 Apr 2027 · DSA: Backtracking (adv)**

Course/resource: Maarek — remaining sections; OWASP docs

### Day 117 · Mon 29 Mar 2027 · 90 min
- [ ] **DSA · 45 min** — Word Search
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Architecture + Security · 45 min** — Well-Architected
  - [ ] 6 pillars
  - [ ] Review your project against them
  - [ ] Trade-off table
  - [ ] Interview talking points

### Day 118 · Tue 30 Mar 2027 · 90 min
- [ ] **DSA · 45 min** — Palindrome Partitioning
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Architecture + Security · 45 min** — HA and DR
  - [ ] RTO / RPO
  - [ ] Multi-AZ vs multi-region
  - [ ] Backup / restore, pilot light, warm standby
  - [ ] Failure-testing ideas

### Day 119 · Wed 31 Mar 2027 · 90 min
- [ ] **DSA · 45 min** — N-Queens
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Architecture + Security · 45 min** — Serverless vs containers vs VMs
  - [ ] Cost model
  - [ ] Ops burden
  - [ ] Scaling and cold starts
  - [ ] Decision matrix

### Day 120 · Thu 01 Apr 2027 · 90 min
- [ ] **DSA · 45 min** — Generate Parentheses
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Architecture + Security · 45 min** — OWASP Top 10 (1/2)
  - [ ] Broken access control
  - [ ] Cryptographic failures
  - [ ] Injection
  - [ ] Insecure design

### Day 121 · Fri 02 Apr 2027 · 90 min
- [ ] **DSA · 45 min** — Combination Sum II
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Architecture + Security · 45 min** — OWASP Top 10 (2/2)
  - [ ] Misconfiguration
  - [ ] Vulnerable components
  - [ ] Auth failures
  - [ ] SSRF, logging failures

### Day 122 · Sat 03 Apr 2027 · 210 min
- [ ] **Learn · 90 min** — Cost optimisation
  - [ ] Right-sizing, spot, savings plans
  - [ ] Storage tiering
  - [ ] Idle-resource cleanup
  - [ ] FinOps basics
- [ ] **Build · 120 min** — Portfolio write-up of the deployed project
  - [ ] README: architecture diagram
  - [ ] Cost estimate + teardown script
  - [ ] Screenshots / metrics (cache, dashboard)
  - [ ] Pin repo on GitHub profile

### Day 123 · Sun 04 Apr 2027 · 180 min
- [ ] **DSA · 90 min**
  - [ ] Redo hardest problem #1 from scratch, no notes (30 min)
  - [ ] Redo hardest problem #2 from scratch, no notes (30 min)
  - [ ] Add to pattern cheat-sheet: Backtracking (adv) (20 min)
  - [ ] Update [dsa-tracker](../dsa-tracker.md) (10 min)
- [ ] **Weekly review · 90 min**
  - [ ] Retro: be honest, untick anything not really done (10 min)
  - [ ] Write 5 interview-style Q&A from this week → [interview-qa](../interview-qa.md) (30 min)
  - [ ] Teach-back: explain the week's hardest concept aloud for 10 min, no notes (15 min)
  - [ ] Catch-up slot: finish anything unchecked; if none, extra DSA / revision (35 min)
  - [ ] March retro; decide: sit AWS SAA exam after May? (optional, not in plan)
