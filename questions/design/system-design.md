# System / Infrastructure Design

## DevOps Engineer

#### Q: How would you design a basic highly available web service?

**Answer:**
- Multiple instances across AZs behind a load balancer.
- Stateless app; state in managed DB/cache; health checks and autoscaling.
- Observability (metrics/logs/traces) and backups; IaC for reproducibility.

**Follow-ups:**
- Where do you store sessions if the app is stateless?

#### Q: What’s your approach to rolling out configuration changes safely?

**Answer:**
- Treat config like code (reviewed), validate schema, and roll out progressively.
- Prefer dynamic reload where possible; otherwise do canary + restart.
- Add guardrails: feature flags, safe defaults, and fast rollback.

**Follow-ups:**
- What config changes should always be staged first?

## Senior DevOps Engineer

#### Q: Design a multi-region architecture for a critical API (tradeoffs required).

**Answer:**
- Choose active-active vs active-passive based on RTO/RPO and complexity.
- Data layer is key: multi-region DB (or async replication) and conflict strategy.
- Global traffic management (DNS/anycast/L7) with health checks and failover.
- Plan operationally: runbooks, testing, consistency expectations, and cost.

**Follow-ups:**
- How do you handle regional failover without causing a thundering herd?

#### Q: How do you build a “platform” that internal teams actually adopt?

**Answer:**
- Start with paved paths (templates, CI pipelines, observability, golden base images).
- Provide self-service with guardrails (policy-as-code) and great docs.
- Measure adoption via lead time, deploy frequency, and incident rates; iterate.

**Follow-ups:**
- What’s your approach to platform governance and roadmap prioritization?

#### Q: How do you manage dependencies and shared infrastructure safely?

**Answer:**
- Define ownership and SLOs for shared services.
- Separate stacks, reduce blast radius, and standardize change management.
- Provide “escape hatches” (local mocks, fallback modes) for dependent teams.

**Follow-ups:**
- What patterns reduce cascading failures across services?


