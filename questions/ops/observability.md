# Observability (Metrics, Logs, Traces)

## DevOps Engineer

#### Q: What’s the difference between monitoring and observability?

**Answer:**
- Monitoring: watching known failure modes with predefined metrics/alerts.
- Observability: ability to explain unknown issues from telemetry (metrics + logs + traces + context).

**Follow-ups:**
- What telemetry do you add first when you don’t know what’s wrong?

#### Q: Describe SLIs, SLOs, and SLAs.

**Answer:**
- SLI: measured indicator (latency, error rate, availability).
- SLO: target for an SLI (e.g., 99.9% success over 30 days).
- SLA: external contractual commitment, often with penalties.

**Follow-ups:**
- Why are SLOs better alert targets than “CPU > 80%”?

#### Q: What’s a good alert?

**Answer:**
- Actionable, urgent, and tied to user impact.
- Low noise (few false positives), includes context/runbook, has clear owner.

**Follow-ups:**
- What’s the difference between paging alerts and ticket alerts?

#### Q: How do you debug a latency regression?

**Answer:**
- Start with golden signals: latency, traffic, errors, saturation.
- Identify which endpoint/tenant/region; correlate with deploys and dependencies.
- Use traces for breakdown; logs for errors; compare percentiles (p50/p95/p99).

**Follow-ups:**
- Why can averages hide real latency problems?

## Senior DevOps Engineer

#### Q: How do you design an observability strategy for a platform?

**Answer:**
- Standardize instrumentation: correlation IDs, structured logs, consistent labels.
- Define SLOs per customer-facing capability; alert on burn rate.
- Control cardinality and cost; set retention tiers and sampling strategies.
- Ensure telemetry is reliable during incidents (out-of-band access, buffering).

**Follow-ups:**
- How do you prevent “label explosion” in metrics systems?

#### Q: What’s your approach to incident response and postmortems?

**Answer:**
- Clear roles (IC, comms, ops), timelines, and decision logs.
- Blameless postmortems focused on system fixes, not individual blame.
- Track action items to completion and measure reduced recurrence.

**Follow-ups:**
- What makes a postmortem “high quality”?


