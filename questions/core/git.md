# Git

## DevOps Engineer

#### Q: What’s the difference between `merge` and `rebase`?

**Answer:**
- Merge preserves branch history and creates a merge commit (unless fast-forward).
- Rebase rewrites commits onto a new base for linear history.
- Avoid rebasing public/shared branches; rebase local feature branches is common.

**Follow-ups:**
- Why can rebasing break other people’s branches?

#### Q: How do you undo changes in Git safely?

**Answer:**
- Unstage: `git restore --staged <file>` (or `git reset`).
- Discard local changes: `git restore <file>` (be careful).
- Revert a commit (safe for shared history): `git revert <sha>`.
- Reset (rewrites history): `git reset --hard <sha>` (avoid on shared branches).

**Follow-ups:**
- When should you choose `revert` over `reset`?

#### Q: What is the difference between fetch and pull?

**Answer:**
- `git fetch` downloads remote refs; doesn’t modify your current branch.
- `git pull` = fetch + merge (or rebase, depending on config).

**Follow-ups:**
- Why do some teams forbid `pull` in favor of explicit fetch + merge/rebase?

## Senior DevOps Engineer

#### Q: How do you design a Git workflow for many teams/services?

**Answer:**
- Standardize branching (trunk-based or short-lived branches), required reviews, and CI protections.
- Enforce quality gates (tests, scans) and ownership (CODEOWNERS).
- Optimize for deploy frequency and safe rollbacks (tags/releases, immutable artifacts).

**Follow-ups:**
- What’s your opinion on trunk-based development vs GitFlow for high-change products?


