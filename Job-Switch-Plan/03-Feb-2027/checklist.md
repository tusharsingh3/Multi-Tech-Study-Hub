# February 2027 — Containers, CI/CD, Kubernetes, Observability

> Checked = explicitly confirmed complete by learner. Never auto-marked.
>
> Template (14 hr/wk): Mon–Fri 90 min (45 DSA + 45 topic) · Sat 210 min (90 learn + 120 build) · Sun 180 min (90 DSA + 90 review).
> Missed a day? Do it in the Sunday catch-up slot. Do not skip DSA; do drop extra reading first.

## Month goals
- [ ] Dockerized app (multi-stage, compose)
- [ ] CI/CD pipeline: lint → test → build → push
- [ ] App on local Kubernetes (kind) with rolling update
- [ ] Prometheus + Grafana dashboard + alert; 1 postmortem written
- [ ] Work: write 1 ADR / RFC or lead 1 design review at current job this month
- [ ] Work: take 1 ownership item (on-call, incident follow-up, design decision) this month

## End-of-month milestone
- [ ] LeetCode solved ≥ 63 total (planned cumulative at end of Week 13)

## Weeks
- [Week 10](#week-10) — Docker (01 Feb – 07 Feb)
- [Week 11](#week-11) — CI/CD (08 Feb – 14 Feb)
- [Week 12](#week-12) — Kubernetes (15 Feb – 21 Feb)
- [Week 13](#week-13) — Observability (22 Feb – 28 Feb)

## Week 10
**Docker · 01 Feb – 07 Feb 2027 · DSA: Binary search**

Course/resource: Fisher — Docker Mastery (skip Swarm; enrol by Mon)

### Day 61 · Mon 01 Feb 2027 · 90 min
- [ ] **DSA · 45 min** — Binary Search
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Docker · 45 min** — Containers vs VMs
  - [ ] Namespaces and cgroups (concept)
  - [ ] Image vs container vs registry
  - [ ] Core CLI (run, exec, logs, ps)
  - [ ] Enrol + watch intro

### Day 62 · Tue 02 Feb 2027 · 90 min
- [ ] **DSA · 45 min** — Search in Rotated Sorted Array
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Docker · 45 min** — Dockerfile craft
  - [ ] Layers and build cache order
  - [ ] Multi-stage builds
  - [ ] .dockerignore, ARG vs ENV
  - [ ] CMD vs ENTRYPOINT

### Day 63 · Wed 03 Feb 2027 · 90 min
- [ ] **DSA · 45 min** — Find Minimum in Rotated Sorted Array
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Docker · 45 min** — Storage
  - [ ] Volumes vs bind mounts
  - [ ] Persistence for DB containers
  - [ ] tmpfs
  - [ ] Backup / restore a volume

### Day 64 · Thu 04 Feb 2027 · 90 min
- [ ] **DSA · 45 min** — Search a 2D Matrix
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Docker · 45 min** — Networking
  - [ ] Bridge / host networks
  - [ ] Container DNS by name
  - [ ] Port publishing
  - [ ] Debug connectivity

### Day 65 · Fri 05 Feb 2027 · 90 min
- [ ] **DSA · 45 min** — Koko Eating Bananas
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Docker · 45 min** — Docker Compose
  - [ ] Services, networks, volumes
  - [ ] depends_on + healthchecks
  - [ ] Env files and overrides
  - [ ] Dev vs prod compose

### Day 66 · Sat 06 Feb 2027 · 210 min
- [ ] **Learn · 90 min** — Image security and size
  - [ ] Non-root user
  - [ ] Slim / distroless / alpine trade-offs
  - [ ] Trivy scanning
  - [ ] Secrets never in images
- [ ] **Build · 120 min** — Dockerize lab app
  - [ ] Multi-stage Dockerfile for Node API
  - [ ] Compose: api + redis + postgres
  - [ ] Healthchecks + .env
  - [ ] Note image size before / after

### Day 67 · Sun 07 Feb 2027 · 180 min
- [ ] **DSA · 90 min**
  - [ ] Redo hardest problem #1 from scratch, no notes (30 min)
  - [ ] Redo hardest problem #2 from scratch, no notes (30 min)
  - [ ] Add to pattern cheat-sheet: Binary search (20 min)
  - [ ] Update [dsa-tracker](../dsa-tracker.md) (10 min)
- [ ] **Weekly review · 90 min**
  - [ ] Retro: be honest, untick anything not really done (10 min)
  - [ ] Write 5 interview-style Q&A from this week → [interview-qa](../interview-qa.md) (30 min)
  - [ ] Teach-back: explain the week's hardest concept aloud for 10 min, no notes (15 min)
  - [ ] Catch-up slot: finish anything unchecked; if none, extra DSA / revision (35 min)

## Week 11
**CI/CD · 08 Feb – 14 Feb 2027 · DSA: Heaps / priority queue**

Course/resource: GitHub Actions docs (no course)

### Day 68 · Mon 08 Feb 2027 · 90 min
- [ ] **DSA · 45 min** — Kth Largest Element in an Array
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **CI/CD · 45 min** — GitHub Actions basics
  - [ ] Workflows / jobs / steps / runners
  - [ ] Triggers (push, PR, schedule)
  - [ ] Marketplace actions, pin versions
  - [ ] Reading logs

### Day 69 · Tue 09 Feb 2027 · 90 min
- [ ] **DSA · 45 min** — Last Stone Weight
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **CI/CD · 45 min** — Speed
  - [ ] Dependency caching
  - [ ] Matrix builds
  - [ ] Artifacts
  - [ ] Concurrency / cancel-in-progress

### Day 70 · Wed 10 Feb 2027 · 90 min
- [ ] **DSA · 45 min** — K Closest Points to Origin
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **CI/CD · 45 min** — Secrets and environments
  - [ ] Repo / environment secrets
  - [ ] Protection rules
  - [ ] OIDC to cloud (no long-lived keys)
  - [ ] Least-privilege tokens

### Day 71 · Thu 11 Feb 2027 · 90 min
- [ ] **DSA · 45 min** — Task Scheduler
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **CI/CD · 45 min** — Build and publish images
  - [ ] buildx
  - [ ] Push to GHCR / ECR
  - [ ] Tagging (sha, semver)
  - [ ] Vulnerability scan step

### Day 72 · Fri 12 Feb 2027 · 90 min
- [ ] **DSA · 45 min** — Find Median from Data Stream
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **CI/CD · 45 min** — Deployment strategies
  - [ ] Rolling, blue-green, canary
  - [ ] Rollback
  - [ ] Feature flags
  - [ ] DB migration safety (expand / contract)

### Day 73 · Sat 13 Feb 2027 · 210 min
- [ ] **Learn · 90 min** — Quality gates
  - [ ] Lint, type-check, tests, coverage
  - [ ] Branch protection + required checks
  - [ ] Conventional commits / changelog
  - [ ] Dependabot
- [ ] **Build · 120 min** — Pipeline: lint → test → build → push
  - [ ] Workflow YAML with caching
  - [ ] Required checks on main
  - [ ] Push image to GHCR on tag
  - [ ] Status badge in README

### Day 74 · Sun 14 Feb 2027 · 180 min
- [ ] **DSA · 90 min**
  - [ ] Redo hardest problem #1 from scratch, no notes (30 min)
  - [ ] Redo hardest problem #2 from scratch, no notes (30 min)
  - [ ] Add to pattern cheat-sheet: Heaps / priority queue (20 min)
  - [ ] Update [dsa-tracker](../dsa-tracker.md) (10 min)
- [ ] **Weekly review · 90 min**
  - [ ] Retro: be honest, untick anything not really done (10 min)
  - [ ] Write 5 interview-style Q&A from this week → [interview-qa](../interview-qa.md) (30 min)
  - [ ] Teach-back: explain the week's hardest concept aloud for 10 min, no notes (15 min)
  - [ ] Catch-up slot: finish anything unchecked; if none, extra DSA / revision (35 min)

## Week 12
**Kubernetes · 15 Feb – 21 Feb 2027 · DSA: Sliding window (adv) + intervals**

Course/resource: Fisher — Kubernetes Mastery (selected sections; enrol by Mon)

### Day 75 · Mon 15 Feb 2027 · 90 min
- [ ] **DSA · 45 min** — Minimum Window Substring
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Kubernetes · 45 min** — Architecture
  - [ ] Control plane (api-server, etcd, scheduler, controllers)
  - [ ] Nodes (kubelet, kube-proxy)
  - [ ] Declarative model
  - [ ] kind / minikube setup

### Day 76 · Tue 16 Feb 2027 · 90 min
- [ ] **DSA · 45 min** — Sliding Window Maximum
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Kubernetes · 45 min** — Workloads
  - [ ] Pods
  - [ ] ReplicaSet / Deployment
  - [ ] Rolling updates and rollbacks
  - [ ] Jobs / CronJobs

### Day 77 · Wed 17 Feb 2027 · 90 min
- [ ] **DSA · 45 min** — Insert Interval
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Kubernetes · 45 min** — Networking
  - [ ] Services (ClusterIP / NodePort / LB)
  - [ ] Ingress
  - [ ] DNS
  - [ ] NetworkPolicy basics

### Day 78 · Thu 18 Feb 2027 · 90 min
- [ ] **DSA · 45 min** — Non-overlapping Intervals
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Kubernetes · 45 min** — Config
  - [ ] ConfigMaps
  - [ ] Secrets (and their limits)
  - [ ] Env vs volume mounts
  - [ ] Namespaces

### Day 79 · Fri 19 Feb 2027 · 90 min
- [ ] **DSA · 45 min** — Minimum Number of Arrows to Burst Balloons
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Kubernetes · 45 min** — Reliability
  - [ ] Liveness / readiness / startup probes
  - [ ] Requests and limits
  - [ ] HPA
  - [ ] PodDisruptionBudget

### Day 80 · Sat 20 Feb 2027 · 210 min
- [ ] **Learn · 90 min** — Tooling
  - [ ] kubectl debugging (describe, logs, exec)
  - [ ] Helm basics
  - [ ] Common failures (CrashLoopBackOff, ImagePullBackOff)
  - [ ] Kustomize overview
- [ ] **Build · 120 min** — Deploy lab app on kind
  - [ ] Deployment (3 replicas) + Service + Ingress
  - [ ] ConfigMap / Secret wiring
  - [ ] Rolling update + rollback demo
  - [ ] Kill a pod, observe self-healing, write notes

### Day 81 · Sun 21 Feb 2027 · 180 min
- [ ] **DSA · 90 min**
  - [ ] Redo hardest problem #1 from scratch, no notes (30 min)
  - [ ] Redo hardest problem #2 from scratch, no notes (30 min)
  - [ ] Add to pattern cheat-sheet: Sliding window (adv) + intervals (20 min)
  - [ ] Update [dsa-tracker](../dsa-tracker.md) (10 min)
- [ ] **Weekly review · 90 min**
  - [ ] Retro: be honest, untick anything not really done (10 min)
  - [ ] Write 5 interview-style Q&A from this week → [interview-qa](../interview-qa.md) (30 min)
  - [ ] Teach-back: explain the week's hardest concept aloud for 10 min, no notes (15 min)
  - [ ] Catch-up slot: finish anything unchecked; if none, extra DSA / revision (35 min)

## Week 13
**Observability · 22 Feb – 28 Feb 2027 · DSA: Trees (adv) + tries**

Course/resource: Prometheus / Grafana / OpenTelemetry docs (no course)

### Day 82 · Mon 22 Feb 2027 · 90 min
- [ ] **DSA · 45 min** — Construct Binary Tree from Preorder and Inorder Traversal
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Observability · 45 min** — Logging
  - [ ] Structured JSON logs
  - [ ] Correlation / request IDs
  - [ ] Log levels and sampling
  - [ ] Central logging overview

### Day 83 · Tue 23 Feb 2027 · 90 min
- [ ] **DSA · 45 min** — Binary Tree Maximum Path Sum
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Observability · 45 min** — Metrics
  - [ ] RED and USE methods
  - [ ] Prometheus model (counter / gauge / histogram)
  - [ ] prom-client in Node
  - [ ] Cardinality pitfalls

### Day 84 · Wed 24 Feb 2027 · 90 min
- [ ] **DSA · 45 min** — Serialize and Deserialize Binary Tree
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Observability · 45 min** — Dashboards
  - [ ] Grafana basics
  - [ ] PromQL essentials
  - [ ] Golden-signals dashboard
  - [ ] Alert vs dashboard

### Day 85 · Thu 25 Feb 2027 · 90 min
- [ ] **DSA · 45 min** — Implement Trie (Prefix Tree)
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Observability · 45 min** — Tracing
  - [ ] Spans and context propagation
  - [ ] OpenTelemetry in Node
  - [ ] Sampling
  - [ ] Find latency in one request

### Day 86 · Fri 26 Feb 2027 · 90 min
- [ ] **DSA · 45 min** — Design Add and Search Words Data Structure
  - [ ] Attempt unaided (30 min); if stuck, stop and read the solution
  - [ ] Write pattern + time/space complexity in 3 lines (10 min)
  - [ ] Log in [dsa-tracker](../dsa-tracker.md) (5 min)
- [ ] **Observability · 45 min** — SLI / SLO / alerting
  - [ ] SLI, SLO, SLA, error budget
  - [ ] Symptom-based alerts
  - [ ] On-call hygiene
  - [ ] Runbooks

### Day 87 · Sat 27 Feb 2027 · 210 min
- [ ] **Learn · 90 min** — Incident management
  - [ ] Severity, roles, comms
  - [ ] Blameless postmortem template
  - [ ] Write a postmortem of a past incident (sanitised)
  - [ ] Lessons learned
- [ ] **Build · 120 min** — Prometheus + Grafana in compose
  - [ ] Add /metrics to API
  - [ ] Prometheus + Grafana in compose
  - [ ] One golden-signals dashboard + 1 alert rule
  - [ ] Short note on what you'd monitor in prod

### Day 88 · Sun 28 Feb 2027 · 180 min
- [ ] **DSA · 90 min**
  - [ ] Redo hardest problem #1 from scratch, no notes (30 min)
  - [ ] Redo hardest problem #2 from scratch, no notes (30 min)
  - [ ] Add to pattern cheat-sheet: Trees (adv) + tries (20 min)
  - [ ] Update [dsa-tracker](../dsa-tracker.md) (10 min)
- [ ] **Weekly review · 90 min**
  - [ ] Retro: be honest, untick anything not really done (10 min)
  - [ ] Write 5 interview-style Q&A from this week → [interview-qa](../interview-qa.md) (30 min)
  - [ ] Teach-back: explain the week's hardest concept aloud for 10 min, no notes (15 min)
  - [ ] Catch-up slot: finish anything unchecked; if none, extra DSA / revision (35 min)
  - [ ] February retro: pipeline, K8s demo, dashboard done? note slips
