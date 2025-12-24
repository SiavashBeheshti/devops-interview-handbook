# Databases

## DevOps Engineer

#### Q: What’s the difference between SQL and NoSQL databases?

**Answer:**
- SQL: relational model, strong querying (joins), typically strong consistency within a transaction.
- NoSQL: multiple models (key-value, document, wide-column); often optimized for scale/availability and specific access patterns.
- Choice depends on workload and data model, not trendiness.

**Follow-ups:**
- Give examples of workloads that fit each.

#### Q: What is a database connection pool and why does it matter?

**Answer:**
- Reuses connections instead of creating new ones per request.
- Prevents overwhelming DB with connection storms; reduces latency.
- Needs limits and timeouts aligned with DB max connections.

**Follow-ups:**
- What happens during a deploy if pools aren’t drained or limited?

#### Q: How do you design backups and verify they work?

**Answer:**
- Define RPO/RTO, use automated backups (snapshots + logical where needed).
- Encrypt, store in separate failure domain/account, and test restores regularly.
- Monitor backup success and restore drills (not just backup creation).

**Follow-ups:**
- Why are restore tests more important than backup tests?

## Senior DevOps Engineer

#### Q: Explain replication, failover, and consistency tradeoffs.

**Answer:**
- Replication can be synchronous (lower RPO, higher latency) or asynchronous (better latency, possible data loss).
- Failover must consider split-brain, leader election, and application behavior on stale reads.
- Define consistency requirements per use case (payments vs analytics).

**Follow-ups:**
- How do you prevent or detect split-brain?

#### Q: How do you approach database performance troubleshooting in production?

**Answer:**
- Start with symptoms: latency, timeouts, error rate, saturation (CPU/IO), and query volume.
  - Identify top queries (slow query logs), lock contention, and missing indexes.
- Validate connection pool behavior, timeouts, and retry storms.
- Apply fixes safely: add indexes carefully, tune queries, scale read replicas, and consider caching.

**Follow-ups:**
- What’s your strategy for schema migrations with minimal downtime?


