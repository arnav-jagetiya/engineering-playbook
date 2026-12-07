# 08 — Scalability Guidelines

---

## 1. Purpose and Scope

This module defines principles, contextual performance budgets, measurement standards, bottleneck analysis, and scaling decision rules. It enforces **Measure Before You Optimize** while preventing both under-engineered bottlenecks and premature "scale theater".

---

## 2. Core Principles

1. **Measure before optimizing.** Never introduce caching layers, read replicas, denormalization, or service splits based on intuition alone.
2. **Distinguish lab measurements from field data.** Synthetic local benchmarks reveal regressions and algorithmic costs; they do not replicate production network jitter, cold caches, real data skew, or concurrent contention.
3. **Targets are contextual, not universal.** Performance budgets exist to guide engineering judgment for a given user workflow, hardware tier, and workload—not to serve as rigid pass/fail dogma detached from context.
4. **Fix quadratic and structural waste first.** Eliminating N+1 queries, unbounded payloads, missing indexes, and layout thrashing yields orders-of-magnitude gains before horizontal scaling is ever needed.

---

## 3. Contextual Performance Budgets (Starting Recommendations)

All numeric targets below are **contextual starting points, not universal acceptance requirements**. Adjust them explicitly in project planning based on device profiles, payload complexity, and tier.

### Frontend Starting Targets

| Metric | Contextual Starting Target | Notes |
|---|---:|---|
| **LCP** (Largest Contentful Paint) | ≤ 2.5 seconds | Measure on representative network/device profiles |
| **INP** (Interaction to Next Paint) | ≤ 200 ms | Focus on input handlers, heavy renders, main-thread blocking |
| **CLS** (Cumulative Layout Shift) | ≤ 0.1 | Reserve dimensions for media, skeletons, and async banners |
| **Rendering smoothness** | Aim for 60 FPS | Especially during scroll, transitions, and canvas/WebGL updates |
| **Initial JavaScript** | Aim for ≤ 200 KB compressed | Code-split secondary routes and heavy widgets |
| **Critical CSS** | Aim for ≤ 50 KB compressed | Avoid shipping unused utility/theme bloat on initial load |

### API Latency Starting Targets

- **Simple indexed read:** ≤ 200 ms
- **Typical read:** ≤ 300 ms
- **Normal write:** ≤ 500 ms

Use percentile targets (e.g., p95 / p99) rather than averages alone, because averages hide tail-latency spikes experienced by real users.

---

## 4. Measurement & Reporting Standard

### Normative Requirement

Whenever performance or load results are reported, the report **MUST** record:

1. **Environment:** Hardware/CPU/memory, local vs. staging vs. production-like, cold vs. warm state.
2. **Workload:** Concurrency level, dataset volume/cardinality, payload size, and request mix.
3. **Measurement tool:** Profiler, browser Lighthouse/DevTools, load generator, or APM used.
4. **Sample size and percentile:** Request count / iterations and exact metrics (`p50`, `p95`, `p99`, max).
5. **Limitations:** What the measurement does *not* establish (e.g., single-node test, seeded synthetic data, excluded third-party latency).

---

## 5. Bottleneck Taxonomy and Scaling Progression

Address performance and scale problems in order of leverage:

1. **Query & Data Shape:** Add missing indexes, eliminate N+1 queries, enforce bounded pagination, select only needed projections, and shorten transaction scopes ([06 — Backend Architecture](./06-backend-architecture.md)).
2. **Payload & Rendering Efficiency:** Compress responses, paginate large tables, virtualize huge DOM lists, lazy-load heavy bundles/3D scenes, and debounce/cancel rapid client requests ([05 — Frontend Architecture](./05-frontend-architecture.md)).
3. **Pool & Concurrency Tuning:** Tune DB connection pools, enforce downstream timeouts, offload slow work to background queues, and reduce hot-row lock contention.
4. **Caching:** Cache expensive, high-read, low-churn data only after measuring cache hit potential and defining invalidation/TTL rules.
5. **Multi-Replica & Edge Coordination:**
   - A **process-local** rate limiter, in-memory cache, or lock may be adequate for a single instance.
   - Moving to **multiple replicas** breaks process-local assumptions and requires shared coordination (e.g., distributed store or edge/reverse-proxy enforcement) for rate limits, sessions, and scheduled jobs.
6. **Horizontal / Architectural Scaling:** Partition read-heavy workloads, add read replicas, or extract genuinely independent high-throughput bottlenecks only when data proves the single-system boundary is saturated.

---

## 6. Common Mistakes and Anti-Patterns

- **Scale theater:** Designing multi-region Kafka + microservices + Redis clusters for an application serving 50 users/day.
- **Unqualified benchmark claims:** Saying "API responds in 15 ms" from a single localhost request against a 10-row database.
- **In-memory single-node assumptions in multi-replica deployments:** Running process-local rate limiters or cron jobs across 3 replicas and getting 3x allowed traffic or triple-executed jobs.
- **Optimizing before profiling:** Adding complex caching around a fast endpoint while ignoring an unindexed full-table scan elsewhere.

---

## 7. Verification and Acceptance Criteria

Scalability readiness is met when:

1. Contextual performance budgets are documented during planning rather than invented ad hoc at release time.
2. Hot paths are checked for bounded pagination, N+1 queries, missing indexes, and oversized client bundles.
3. Any shared-state dependency (rate limits, sessions, locks, background schedules) matches the actual single-instance vs. multi-replica deployment topology.
4. Performance claims cite environment, workload, tool, sample size, percentiles, and limitations honestly.

---

## 8. Cross-References

- [05 — Frontend Architecture](./05-frontend-architecture.md) — Bundle splitting and client render performance.
- [06 — Backend Architecture](./06-backend-architecture.md) — Queries, indexes, pools, transactions, and queues.
- [16 — Animations](./16-animations.md) — GPU-friendly motion and 3D/WebGL performance guardrails.
- [18 — API Design Standards](./18-api-design-standards.md) — Bounded pagination and payload control.
- [22 — Security Guidelines](./22-security-guidelines.md) — Rate limiting across single vs. multi-replica deployments.
- [23 — Testing Strategy](./23-testing-strategy.md) — Performance and concurrency verification.
