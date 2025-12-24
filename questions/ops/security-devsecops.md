# Security / DevSecOps

## DevOps Engineer

#### Q: What’s the difference between authentication and authorization?

**Answer:**
- Authentication: who you are (identity).
- Authorization: what you can do (permissions).
- Many incidents come from weak authorization boundaries, not auth.

**Follow-ups:**
- Give an example of an authorization bug.

#### Q: What are common secrets-handling mistakes?

**Answer:**
- Committing secrets to Git, leaking in CI logs, using long-lived tokens.
- Over-broad IAM permissions and shared accounts.
- Storing secrets in plaintext config maps or environment variables without controls.

**Follow-ups:**
- What should you do immediately after a secret leak?

#### Q: Explain least privilege and how to implement it.

**Answer:**
- Grant only what’s required for the task, scoped by resource, action, and condition.
- Prefer short-lived credentials and role assumption.
- Continuously review and reduce permissions (access analyzer, audit logs).

**Follow-ups:**
- How do you balance least privilege with developer velocity?

#### Q: How do you secure a Kubernetes workload?

**Answer:**
- Run as non-root, drop capabilities, read-only root FS, set requests/limits.
- Use network policies, RBAC least privilege, and scoped service accounts.
- Scan and sign images; keep base images updated.

**Follow-ups:**
- What’s the risk of privileged pods and hostPath mounts?

## Senior DevOps Engineer

#### Q: How do you build a practical vulnerability management program?

**Answer:**
- Define SLAs by severity and exploitability; prioritize internet-facing and privileged paths.
- Automate scanning in CI and runtime; avoid blocking on low-signal findings.
- Track exceptions with expirations; verify fixes with continuous re-scan.

**Follow-ups:**
- How do you handle “vuln in base image” across hundreds of services?

#### Q: How do you think about threat modeling for DevOps platforms?

**Answer:**
- Identify assets (source code, CI runners, secrets, registries, clusters) and trust boundaries.
- Consider attacker paths: PRs, compromised dependencies, runner escape, IAM escalation.
- Mitigate with isolation, least privilege, signing, and auditability.

**Follow-ups:**
- What’s the highest-risk component in most CI systems and why?


