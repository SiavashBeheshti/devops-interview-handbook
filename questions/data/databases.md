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

#### Q: Why is Elasticsearch often faster than traditional databases for search? What’s the main reason?

**Answer:**
- **Main reason: an inverted index.** It pre-builds a “term → list of matching documents” structure, so searches can jump straight to the right documents instead of scanning lots of rows.
- It’s optimized for **search/read workloads**, not transactions (constraints, strict ACID behavior, etc.).
- It usually avoids expensive **joins** by storing data denormalized for query-time speed.
- It scales search by splitting data into **shards** and running the query in parallel across them.

**Follow-ups:**
- When would you prefer a relational database over Elasticsearch (and why)?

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

#### Q: What is Index Lifecycle Management (ILM) in Elasticsearch and how does it affect performance and costs?

**Answer:**
- **ILM (Index Lifecycle Management)** automates the management of indices as they age, moving them through phases (Hot, Warm, Cold, Frozen, Delete).
- **Performance:** It keeps "hot" nodes lean by offloading older data to slower tiers, ensuring fresh data has access to high-performance CPU/SSD resources. It can also shrink or force-merge old indices to optimize them for search.
- **Costs:** It enables a tiered storage strategy where older, less-frequently accessed data is moved to cheaper hardware (HDDs) or object storage (S3), and eventually deleted automatically.

**Follow-ups:**
- Describe the typical phases in a "Hot-Warm-Cold" architecture.
- What happens if a shard relocation fails during an ILM transition?


