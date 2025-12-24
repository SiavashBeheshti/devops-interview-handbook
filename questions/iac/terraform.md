# Terraform

## DevOps Engineer

#### Q: What problem does Terraform solve?

**Answer:**
- Declarative infrastructure provisioning with state tracking.
- Enables repeatability, review (PRs), and automation across environments.

**Follow-ups:**
- How is Terraform different from config management tools?

#### Q: What is Terraform state, and why is it sensitive?

**Answer:**
- State maps real resources to Terraform resources and stores outputs/attributes.
- It can contain secrets (depending on providers/resources), so it must be protected.
- Use remote state with locking (e.g., S3 + DynamoDB, Terraform Cloud) and encryption.

**Follow-ups:**
- What happens if state locking is not used?

#### Q: What are modules, and how do you use them well?

**Answer:**
- Modules package reusable infrastructure patterns.
- Keep interfaces small: inputs/outputs, defaults, and versioning.
- Avoid “god modules”; design for composition.

**Follow-ups:**
- How do you version modules safely across teams?

#### Q: `count` vs `for_each` — what’s the difference?

**Answer:**
- `count` is index-based; changes can cause resource address churn.
- `for_each` keys resources by map/set keys; more stable for collections.

**Follow-ups:**
- Why can changing `count` reorder resources and cause replacements?

#### Q: How do you troubleshoot a failing `terraform apply`?

**Answer:**
- Read provider error carefully; check permissions, quotas, eventual consistency, and dependencies.
- Use `TF_LOG=INFO` (or DEBUG) selectively; ensure idempotency.
- If state drift exists, `terraform refresh` (or plan) and consider import.

**Follow-ups:**
- How do you handle manual changes made in the cloud console?

## Senior DevOps Engineer

#### Q: How do you design a Terraform workflow for multiple environments?

**Answer:**
- Separate state per env; consistent module versions; promotion strategy (dev → staging → prod).
- Use CI with plan previews; enforce policy-as-code (e.g., OPA/Sentinel).
- Manage secrets with external systems; avoid storing them in state when possible.

**Follow-ups:**
- How do you prevent “prod drift” when teams hotfix via console?

#### Q: What’s your approach to large Terraform codebases and blast radius?

**Answer:**
- Split into stacks (by domain/bounded context); keep applies small.
- Use dependency boundaries, explicit outputs, and separate pipelines.
- Prefer additive changes; avoid wide refactors; invest in testing and staging applies.

**Follow-ups:**
- How do you handle shared networking primitives across many stacks?


