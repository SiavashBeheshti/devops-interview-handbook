# Cloud Fundamentals (Vendor-Neutral)

## DevOps Engineer

#### Q: What’s the difference between IaaS, PaaS, and SaaS?

**Answer:**
- IaaS: you manage OS/runtime; provider manages hardware (VMs, networks).
- PaaS: provider manages runtime/platform (managed DBs, app platforms); you manage app/config.
- SaaS: you consume a finished product; you mainly manage users/config.

**Follow-ups:**
- What security responsibilities remain yours in each model?

#### Q: Explain regions, availability zones, and fault domains.

**Answer:**
- Region: geographic area with independent control plane capacity.
- AZ/fault domain: physically separated data centers within a region.
- Design for AZ failure (not just instance failure) using multi-AZ services and redundancy.

**Follow-ups:**
- When would you go multi-region instead of multi-AZ?

#### Q: What is “shared responsibility” in cloud security?

**Answer:**
- Provider: security **of** the cloud (data centers, base infrastructure).
- Customer: security **in** the cloud (identity, network policy, data protection, configs).
- Managed services shift some responsibilities but never remove identity/data ownership.

**Follow-ups:**
- Give examples of common customer-caused breaches.

#### Q: What are IAM users, groups, roles, and policies?

**Answer:**
- Users: identities for humans/services (avoid long-lived keys when possible).
- Groups: user collections (humans).
- Roles: assumed identities with temporary credentials (preferred for workloads).
- Policies: allow/deny statements; least privilege and explicit deny patterns.

**Follow-ups:**
- Why are role-based temporary credentials safer than access keys?

#### Q: What is a VPC/VNet and what are subnets?

**Answer:**
- A virtual network boundary with IP ranges, routing, and security controls.
- Subnets partition IP ranges; typically mark “public” (route to internet) vs “private”.

**Follow-ups:**
- What makes a subnet “public” vs “private” in practice?

#### Q: What is autoscaling and what signals do you scale on?

**Answer:**
- Adjusting capacity based on demand; can be horizontal or vertical.
- Signals: CPU, RPS, latency, queue depth, custom SLO-based indicators.
- Scaling needs safe limits, warmup time, and well-defined “scale in” policy.

**Follow-ups:**
- Why is scaling on CPU alone often insufficient?

#### Q: What’s the difference between object, block, and file storage?

**Answer:**
- Object: API-based, immutable-ish objects, great for blobs/backups/static assets.
- Block: low-latency volumes attached to compute, used for databases.
- File: shared POSIX-like, good for shared app state but often costlier/slower at scale.

**Follow-ups:**
- How do you choose storage for a database?

## Senior DevOps Engineer

#### Q: How do you design for high availability vs disaster recovery?

**Answer:**
- HA: tolerate common failures (instance/AZ) with low RTO/RPO, often active-active within a region.
- DR: recover from region-wide disasters; requires data replication + runbooks; may be warm standby or active-active multi-region.
- Choose based on business impact, cost, and operational maturity.

**Follow-ups:**
- What’s a reasonable process to set RTO/RPO with stakeholders?

#### Q: How do you approach cloud cost optimization without hurting reliability?

**Answer:**
- Measure unit economics (cost per request/tenant) and allocate costs (tags/labels).
- Reduce waste: rightsize, turn off idle, optimize storage tiers, managed services.
- Commitments: savings plans/reserved instances where predictable; spot/preemptible for tolerant workloads.
- Guardrails: budgets/alerts, anomaly detection, and performance SLOs.

**Follow-ups:**
- What workloads are safe for spot/preemptible? What mitigations do you need?

#### Q: What’s your strategy for multi-account / multi-project isolation?

**Answer:**
- Separate environments and sensitive workloads into distinct accounts/projects.
- Centralize identity, logging, security tooling; enforce org policies and IaC guardrails.
- Standardize network connectivity and shared services via hubs.

**Follow-ups:**
- How do you prevent “snowflake accounts”?


