# Ansible

## DevOps Engineer

#### Q: What problem does Ansible solve?

**Answer:**
- Configuration management and orchestration: install packages, manage files, run commands consistently across servers.
- Agentless (SSH/WinRM), declarative-ish playbooks.

**Follow-ups:**
- Where does Ansible overlap with Terraform, and where doesn’t it?

#### Q: Explain inventory, playbooks, roles, and variables.

**Answer:**
- Inventory: hosts/groups to target.
- Playbook: set of plays/tasks applied to hosts.
- Role: reusable structure (tasks/handlers/templates/defaults).
- Variables: hierarchy/precedence; keep secrets separate (vault/external).

**Follow-ups:**
- How do you structure roles for reuse without over-abstracting?

#### Q: What are idempotency and handlers?

**Answer:**
- Idempotency: re-running doesn’t change anything if already correct.
- Handlers run when notified (e.g., restart service only when config changed).

**Follow-ups:**
- How do you make a `shell` task idempotent?

#### Q: How do you safely roll out changes to a fleet?

**Answer:**
- Use batches/serial, canaries, and health checks.
- Use `--check`/diff where appropriate; maintain rollback plan.
- Avoid “snowflake servers” by continuous convergence.

**Follow-ups:**
- How do you deal with partial failure mid-rollout?

## Senior DevOps Engineer

#### Q: How do you manage secrets with Ansible at scale?

**Answer:**
- Prefer external secret stores (Vault/KMS-backed) and short-lived credentials.
- If using Ansible Vault, control access, rotate keys, and keep vault files small/specific.
- Don’t template secrets into world-readable paths; manage file permissions carefully.

**Follow-ups:**
- What’s your approach to auditing who accessed which secrets?

#### Q: When should you move from config management to immutable infrastructure?

**Answer:**
- When drift and snowflakes become costly, or when scaling changes requires safer rollouts.
- Immutable patterns: bake images (Packer), deploy new instances, and replace instead of mutate.
- Still keep config management for bootstrap, edge cases, or legacy systems.

**Follow-ups:**
- What signals tell you an org is ready for immutability?


