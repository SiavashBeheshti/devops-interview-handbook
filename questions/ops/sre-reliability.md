# SRE / Reliability

## DevOps Engineer

#### Q: What are the “golden signals”?

**Answer:**
- Latency, traffic, errors, saturation.
- They map well to user experience and capacity limits.

**Follow-ups:**
- What do you use for saturation in a message-queue-based system?

#### Q: What is an error budget?

**Answer:**
- The allowable unreliability derived from an SLO (e.g., 99.9% → ~43m/month downtime equivalent).
- Used to balance feature velocity vs reliability work.

**Follow-ups:**
- What do you do when the error budget is exhausted?

#### Q: Explain RTO and RPO.

**Answer:**
- RTO: how long you can be down.
- RPO: how much data you can lose (time since last good copy).

**Follow-ups:**
- Why is “near-zero RPO” expensive?

#### Q: What’s a runbook and what should it include?

**Answer:**
- Step-by-step guidance for responding to an alert.
- Symptoms, diagnostics, safe mitigations, rollback steps, and escalation contacts.

**Follow-ups:**
- How do you keep runbooks current?

## Senior DevOps Engineer

#### Q: How do you design for resiliency in distributed systems?

**Answer:**
- Timeouts, retries with backoff/jitter, circuit breakers, bulkheads.
- Graceful degradation and load shedding; avoid retry storms.
- Redundancy across failure domains; test failover regularly.

**Follow-ups:**
- When do retries make outages worse?

#### Q: How do you do capacity planning for a fast-growing service?

**Answer:**
- Forecast demand; model bottlenecks; track headroom and saturation.
- Use load tests and production canaries; prefer autoscaling with safe bounds.
- Plan for dependencies (DB, queues, caches) and non-linear scaling costs.

**Follow-ups:**
- What’s your approach to predicting DB growth and storage costs?

#### Q: What reliability practices do you expect from engineering teams?

**Answer:**
- SLOs and on-call ownership; postmortems with tracked action items.
- Safe deploys (canary, rollback), feature flags, and dependency hygiene.
- Testing failure modes (game days/chaos) appropriate to maturity.

**Follow-ups:**
- What’s the right time to introduce chaos engineering?


