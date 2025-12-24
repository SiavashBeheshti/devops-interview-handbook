# CI/CD

## DevOps Engineer

#### Q: What’s the difference between CI and CD?

**Answer:**
- CI: integrate frequently; build + test on every change; produce artifacts.
- CD (delivery/deployment): automatically deliver to environments; deployment may be automated or require approval.

**Follow-ups:**
- What’s the minimum CI pipeline you’d require for a backend service?

#### Q: What should a good pipeline include?

**Answer:**
- Fast feedback: lint/unit tests early, integration tests later.
- Artifact build once, deploy many; immutable artifacts.
- Security checks: dependency scanning, SAST, image scanning, IaC scanning.
- Clear approvals for prod; audit trail; least privilege credentials.

**Follow-ups:**
- How do you keep pipelines fast as the repo grows?

#### Q: Blue/Green vs Canary vs Rolling deployments.

**Answer:**
- Rolling: replace gradually; simplest; risk if bad version spreads.
- Blue/Green: switch traffic between two environments; fast rollback, higher cost.
- Canary: route small % to new version; monitor; reduce blast radius.

**Follow-ups:**
- What metrics decide whether a canary is “good”?

#### Q: What is GitOps?

**Answer:**
- Desired state stored in Git; automated reconcilers apply changes to environments.
- Benefits: auditability, reproducibility, drift detection; consistent promotion model.

**Follow-ups:**
- How do you handle secrets in GitOps workflows?

#### Q: How do you manage secrets in CI/CD?

**Answer:**
- Prefer OIDC/workload identity to mint short-lived credentials.
- Store secrets in a vault/KMS-backed store; avoid long-lived tokens.
- Don’t print secrets; restrict access by repo/environment; rotate regularly.

**Follow-ups:**
- What’s your response plan if a secret leaks in logs?

## Senior DevOps Engineer

#### Q: How do you design a deployment pipeline for safe production changes?

**Answer:**
- Progressive delivery (canary), automated verification, and fast rollback.
- Policy gates: required tests, vulnerability thresholds, approvals, change windows if needed.
- Separate deploy from release (feature flags); support “stop the line” controls.

**Follow-ups:**
- How do you avoid pipeline gates becoming a bottleneck?

#### Q: How do you structure CI/CD for monorepos vs polyrepos?

**Answer:**
- Monorepo: targeted builds/tests (change detection), shared tooling, consistent standards.
- Polyrepo: standardized templates, reusable pipeline components, central guardrails.
- In both: cache aggressively, build artifacts once, and enforce ownership boundaries.

**Follow-ups:**
- What’s your approach to shared libraries and versioning?

#### Q: How do you ensure supply-chain security in builds?

**Answer:**
- Pin dependencies, verify checksums, use trusted base images, generate SBOMs.
- Sign artifacts/images and verify on deploy; restrict who can publish.
- Harden runners: ephemeral, least privilege, restricted network, secret isolation.

**Follow-ups:**
- How would you implement provenance verification in Kubernetes?


