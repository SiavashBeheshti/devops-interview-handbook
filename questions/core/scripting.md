# Scripting (Bash/Python)

## DevOps Engineer

#### Q: In Bash, what’s the difference between single quotes and double quotes?

**Answer:**
- Single quotes: no variable/escape expansion (literal).
- Double quotes: expands variables/command substitution; still prevents word splitting for most cases.
- Good habit: quote variables (`"$VAR"`) to avoid globbing and splitting bugs.

**Follow-ups:**
- What does `set -euo pipefail` do, and what are its pitfalls?

#### Q: How do you write safer Bash scripts?

**Answer:**
- Use `set -euo pipefail` (with care), quote variables, and validate inputs.
- Prefer arrays over string concatenation; handle spaces/newlines.
- Use `shellcheck`; log clearly; use temporary files safely (`mktemp`).

**Follow-ups:**
- When is `set -e` dangerous?

#### Q: What’s your approach to parsing JSON in scripts?

**Answer:**
- Don’t parse JSON with `grep/sed/awk`; use `jq` or a real language (Python).
- Validate schema and handle missing fields explicitly.

**Follow-ups:**
- How would you fail a CI step if a JSON field is missing?

#### Q: Python vs Bash for DevOps automation — how do you choose?

**Answer:**
- Bash for glueing CLI tools and short scripts close to the shell.
- Python for structured data, APIs, error handling, tests, and larger codebases.
- Prefer the language the team can maintain long-term.

**Follow-ups:**
- How do you package and distribute internal Python automation tools?

## Senior DevOps Engineer

#### Q: How do you ensure reliability and testability of automation?

**Answer:**
- Treat automation as software: code reviews, unit tests, integration tests in sandboxes.
- Idempotency and safe retries; clear rollback.
- Observability: logs/metrics for automation runs; alerting on failures.

**Follow-ups:**
- What’s your strategy for avoiding “scripts nobody owns”?


