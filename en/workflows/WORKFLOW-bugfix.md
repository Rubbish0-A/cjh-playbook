# WORKFLOW-bugfix — Bug Fix

> General bug fix workflow. Use this process regardless of project type.

---

## Process

### 1. Problem Input Audit

Audit before attempting to reproduce:
- **Is the attribution reliable?**: Does the symptom the user describes actually map to the assumed cause, or could another module be responsible?
- **Is the symptom real?**: Could this be normal behavior that was misreported? Could it be a user operation error?
- **Is information sufficient?**: Reproduction steps, environment, version, error stack — what is missing? P0 gaps (e.g., data needed to reproduce) must be gathered first.

### 2. Read Context

- Read related code, error logs, and config files
- Review recent changes (`git log --oneline -10`, `git diff`)
- Understand what the affected module is doing

### 3. Reproduce the Problem

- **Do not fix what you cannot reproduce** — this is a hard rule
- Find the minimum reproduction steps
- Record: what input → what was expected → what actually happened

### 4. Systematic Debugging

- Read the error message — do not only look at the last line
- Check assumptions: is the cause what you think it is?
- Attempt focused fixes: narrow the scope, isolate variables
- Switch approach when stuck — do not repeat the same operation
- Reference Skill: `/systematic-debugging` (superpowers plugin)

### 5. Fix

- **Minimum change principle** — only change what must be changed
- Do not refactor unrelated code while you are at it
- Do not introduce new dependencies (unless the fix genuinely requires them)

### 6. Verify

- After fixing, verify at least two things:
  1. **The problem is gone** — the original reproduction steps no longer trigger the bug
  2. **The related main path is not broken** — run a happy path through the affected feature
- Add tests for core logic to prevent regression (optional but recommended)
- Execute the applicable verification steps — cover at least one key verification method

### 7. Wrap Up

- Commit and record changes as needed
- If the bug exposed a systemic issue, document it in the memory file or playbook

---

## Key Principles

1. **Reproduce before fixing** → do not blindly modify code for a bug you cannot reproduce
2. **Read before changing** → review related code and recent changes
3. **Minimum change** → only change what must be changed
4. **Prevent regression** → verify the fix works and has not broken anything else

---

## References

- Core Principles: [constraints/core-principles.md](../constraints/core-principles.md)
- Debugging Skill: `/systematic-debugging` (superpowers plugin)
- Verification Skill: `/verification-before-completion` (superpowers plugin)
