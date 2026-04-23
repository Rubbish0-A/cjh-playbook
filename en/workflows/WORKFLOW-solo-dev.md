# WORKFLOW-solo-dev — Solo Dev (General Small-to-Mid Project)

> Applicable to: writing code, scripts, plugins, MCP Servers, and other small-to-mid-scale development tasks.

---

## Phase 0 — Requirements + Context

1. **Problem Input Audit** (mandatory before planning)
   - **Is the problem valid?**: Is the user's attribution reliable? Do the underlying assumptions need verification first? Could the symptom be normal behavior?
   - **Is information sufficient?**: Mark missing items as `P0 required` / `P1 preferred` / `P2 nice-to-have`. Do not proceed with assumptions if `P0` items are not filled in.
   - **Hidden problems**: Are there related issues or a deeper root cause that the user has overlooked?
   - If you find "there is a problem the user hasn't noticed" → give feedback first, then plan. Do not jump straight to implementation.

2. **Clarify Goals**
   - Goal: what to build and why
   - Success criteria: what "done" looks like
   - Non-goals: explicitly state what is out of scope to prevent scope creep

3. **Read the Existing Repo**
   - Directory structure, entry files
   - Related implementations, existing patterns
   - Dependencies, configuration approach

4. **Scale + Risk dual assessment**

   | Assessment result | Action |
   |-------------------|--------|
   | Small and low-risk | Write a micro-plan (3 lines) then jump to Phase 2 |
   | Medium or high-risk | Enter Phase 1 |

   **High-risk examples**:
   - Involves authentication / permissions
   - Involves config or data mutations
   - Involves external interfaces or production environment

5. Produce a brief requirements description

---

## Phase 1 — Lightweight Plan (Medium / High-Risk)

1. **Look locally first** — read the repo's existing implementation and patterns, identify reusable parts
2. **Then search externally** — GitHub / npm / PyPI, find existing solutions or reference implementations
3. **Choose the simplest maintainable solution** — do not over-engineer
4. **Break into 3-7 executable steps** — each step has a clear deliverable
5. **Define a verification strategy** — how to prove it is done and correct
6. **Plan confirmation**
   - If requirements are unclear, the change is large, or it involves architectural adjustments → **Gate** (requires user confirmation)
   - Otherwise → self-check point (confirm yourself, then continue)

---

## Phase 2 — Implementation

1. **Implement incrementally by step** — do not write all code at once

2. **Follow priority order**
   - First priority: existing repo patterns (match how the repo is written)
   - Second priority: global rules (`~/.claude/rules/`)

3. **Risk-driven verification strategy** (not one-size-fits-all)

   | Change type | Verification method |
   |-------------|---------------------|
   | Core logic | Add unit tests |
   | External interfaces | Key-path verification |
   | Service / plugin / script | Must run a real smoke test once |

   Do not enforce a uniform coverage target — let risk determine test depth.

4. **Debug systematically when stuck**
   - Read the error message → check assumptions → attempt focused fix
   - Do not retry blindly — do not repeat the same operation
   - Switch approach if stuck more than 3 times

---

## Phase 3 — Verification + Delivery

1. **Execute the applicable verification steps**
   - Tests / smoke test / manual verification — cover at least one key verification method
   - Ensure the main path works

2. **Self-review checklist**
   - [ ] Clear naming, good readability
   - [ ] No hardcoded values (use constants or config)
   - [ ] No hardcoded secrets (use environment variables)
   - [ ] Complete error handling
   - [ ] No obvious security issues

3. **Update documentation** (if needed)
   - README / usage notes / example config

4. **Commit and record changes as needed**

---

## Key Principles

1. **Read before searching** — check local implementations before looking externally
2. **Risk-driven verification** — do not chase coverage numbers; let risk determine test depth
3. **Follow existing patterns** — match how the repo is written; do not introduce new conventions
4. **Even small tasks need a micro-plan** — even 3 lines, to prevent drift
5. **Commit as needed** — no mandatory one-commit-per-feature discipline

---

## References

- General principles: [core-principles.md](../constraints/core-principles.md)
