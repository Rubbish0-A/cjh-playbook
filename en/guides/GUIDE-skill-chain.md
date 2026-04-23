# Skill / Capability Chain Quick Reference

> Last updated: 2026-04-22
> Refresh rule: when plugins are added/removed or Skill names change, **update this file first**.
> Note: whether a specific Skill is available depends on your local plugin configuration. This file lists recommended invocation chains — it does not guarantee a perfect match with your current environment.

---

## I. Available Capabilities

| Capability | Recommended Skill | Source Plugin | Fallback (if unavailable) |
|-----------|------------------|---------------|--------------------------|
| PPT generation | `/pptx` | document-skills | Manually use python-pptx or pptxgenjs |
| Theme generation | `/theme-factory` | document-skills | Manual color scheme + style template |
| Word generation | `/docx` | document-skills | Manually use python-docx |
| PDF operations | `/pdf` | document-skills | Manually use PyMuPDF / reportlab |
| Visual review | `/ui-design-review` | impeccable (`critique`) | Manual screenshot review |
| System debugging | `/systematic-debugging` | superpowers | Manual investigation + log analysis |
| Completion verification | `/verification-before-completion` | superpowers | Manually execute verification checklist |
| TDD | `/test-driven-development` | superpowers | Manually write tests (RED→GREEN→REFACTOR) |
| Write plans | `/writing-plans` | superpowers | Manually break down task list |
| Execute plans | `/executing-plans` | superpowers | Execute steps manually |
| Code review | `/requesting-code-review` | superpowers | Self-review checklist + manual git diff review |
| Brainstorming | `/brainstorming` | superpowers | Whiteboard / mind map manually |
| Frontend design | `/frontend-design` | document-skills / impeccable | Manual HTML/CSS + reference templates |

---

## II. Invocation Chains by Scenario

### 1. Presales Doc Chain

Applicable: PPT / proposals / bids / partnership materials

```
/brainstorming → /writing-plans → /theme-factory → /pptx (or /docx)
    → /ui-design-review → /verification-before-completion
```

Description: brainstorm requirements → plan content → generate theme style → generate PPT/Word → visual review → completion verification.

### 2. Demo Development Chain

Applicable: Customer Demo / POC / rapid validation

```
/brainstorming → /writing-plans → /executing-plans → /test-driven-development
    → /requesting-code-review → /verification-before-completion
```

Description: brainstorm demo scenarios → draft plan → implement per plan → key-path tests → code review → completion verification.

### 3. General Dev Chain

Applicable: small-to-mid projects / scripts / MCP Server / plugins

```
/writing-plans → /test-driven-development → /executing-plans
    → /requesting-code-review → /systematic-debugging (if issues arise)
    → /verification-before-completion
```

Description: plan first → TDD-driven implementation → execute per plan → code review → debug (as needed) → completion verification.

### 4. Bug Fix Chain

Applicable: production bugs / regression defects / build failures

```
/systematic-debugging → /test-driven-development (add regression tests)
    → /requesting-code-review → /verification-before-completion
```

Description: systematically locate root cause → add tests to prevent regression → review the fix → verify the fix works and has not broken anything else.

---

## III. Notes

1. **Skill availability depends on installed plugins** — confirm the corresponding plugin is enabled before invoking (document-skills / superpowers / impeccable).
2. **Use Fallback on failure** — if a Skill is unavailable or errors out, complete the step manually using the Fallback column above.
3. **Update regularly** — when plugins are upgraded, added, or removed, immediately update the Skill names and sources in this file.
4. **Chains can be trimmed** — the chains above are full recommended flows. Trim steps based on task scope and risk tier.
5. **Unavailable Skills still require the step** — do not skip a step because a Skill is missing; use the Fallback capability instead.

---

## IV. Model Tier Selection (Opus 4.7 / Claude Code)

**Tripwire principle**: start at the default tier; escalate only after observing a concrete failure — do not preemptively raise to the highest tier "to be safe."

| Task | Recommended combo |
|------|------------------|
| Retrieval / list directories / git log | haiku + low |
| Simple edit / rename / format | haiku or sonnet + medium |
| CRUD / write tests / light refactor | sonnet + high |
| Multi-file coding / complex agent logic | opus + xhigh (default) |
| Architecture / security / payment / data migration | opus + max (only escalate after observing xhigh is insufficient) |

**Downgrade priority**: downgrading model by one tier saves ~3-5x more cost than downgrading effort by one tier. Downgrade model first, effort second.
