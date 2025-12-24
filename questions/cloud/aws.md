# AWS

## DevOps Engineer

#### Q: What’s the difference between Security Groups and NACLs?

**Answer:**
- Security Groups: stateful, instance/ENI-level; allow rules only.
- NACLs: stateless, subnet-level; allow and deny rules; must allow return traffic explicitly.
- Typical pattern: use SGs for most controls; NACLs for coarse subnet guardrails.

**Follow-ups:**
- How do ephemeral ports impact NACL rules?

#### Q: What happens when you put a subnet behind a NAT Gateway?

**Answer:**
- Instances in the private subnet can initiate outbound internet access via SNAT through the NAT Gateway.
- Inbound connections from the internet are still blocked unless you have public IP + routing/ALB/etc.
- Ensure route tables and IGW association are correct.

**Follow-ups:**
- Why do NAT Gateways cost more with cross-AZ routing?

#### Q: ALB vs NLB — when would you choose each?

**Answer:**
- ALB: L7 (HTTP/HTTPS), host/path routing, WAF integration, HTTP features.
- NLB: L4 (TCP/UDP/TLS), very high performance, static IPs, preserves client IP more directly.

**Follow-ups:**
- When do you terminate TLS at NLB vs at targets?

#### Q: What is an IAM Role for an EC2 instance / Kubernetes workload?

**Answer:**
- A role is assumed by the instance/workload to get temporary AWS credentials.
- Prefer roles over static access keys; rotate automatically and can be scoped.
- For Kubernetes on EKS, use IRSA (OIDC + service account role) for least privilege.

**Follow-ups:**
- What are common IRSA misconfigurations?

#### Q: S3 consistency, versioning, and lifecycle — what should you know?

**Answer:**
- S3 is strongly consistent for read-after-write for new objects (modern behavior).
- Versioning protects from overwrites/deletes and enables rollback.
- Lifecycle rules manage cost (transition to infrequent access / archive, expire old versions).

**Follow-ups:**
- How do you protect against accidental deletes (including ransomware scenarios)?

#### Q: How do you monitor and debug AWS outages impacting your service?

**Answer:**
- Use CloudWatch metrics/alarms, service dashboards, and health events.
- Correlate errors to specific AZ/region; fail over if designed for it.
- Build “brownout” modes: degrade non-critical features when dependencies fail.

**Follow-ups:**
- What signals tell you it’s a dependency vs your own deploy?

## Senior DevOps Engineer

#### Q: How do you design a secure AWS network baseline for an org?

**Answer:**
- Multi-account: separate prod/non-prod, shared services, security/log archive.
- Centralize egress: NAT + inspection, or proxy; restrict public endpoints, prefer private endpoints (VPC endpoints/PrivateLink).
- Organization-wide guardrails: SCPs, config rules, mandatory logging, encryption defaults.

**Follow-ups:**
- How do you enforce guardrails without blocking teams?

#### Q: Explain event-driven architectures on AWS and the operational tradeoffs.

**Answer:**
- Building blocks: SQS/SNS/EventBridge/Kinesis/Lambda.
- Benefits: decoupling, elasticity; Challenges: at-least-once delivery, ordering, retries, DLQs, poison messages.
- Requires idempotency, observability, and backpressure strategies.

**Follow-ups:**
- How do you implement exactly-once “effect” semantics?

#### Q: How do you approach EKS cluster design (multi-tenant vs per-team)?

**Answer:**
- Multi-tenant reduces cost but increases blast radius and policy complexity.
- Per-team/per-env clusters improve isolation but increase operational overhead.
- Choose based on compliance, org maturity, and platform tooling; enforce with namespaces, RBAC, network policy, quotas.

**Follow-ups:**
- What platform controls do you require before allowing multi-tenant prod?


