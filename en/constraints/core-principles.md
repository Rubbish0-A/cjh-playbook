# Core Principles

> Cross-scenario, long-term stable working principles. Shared by all Workflows.

---

## General Principles

1. **Read local context first, then search externally** — for existing repos, review local implementation and patterns before deciding whether to search externally
2. **Risk-driven verification** — do not chase coverage numbers; let risk determine test depth
3. **Do not fabricate data, capabilities, or conclusions** — annotate all data with sources; mark anything without a source as "Pending user confirmation"
4. **Follow existing repo patterns first** — do not introduce new conventions; match how the repo is written
5. **No hardcoded secrets** — manage sensitive information with environment variables or config files
6. **Separate config from code** — do not hardcode mutable configuration in code
7. **Verify in small steps — do not take large-risk steps** — every milestone should be verifiable; break high-risk changes into small steps
8. **Default to conservative handling of high-risk changes** — when authentication / permissions / data / production environment is involved, one extra confirmation is better than one too few
9. **Commit as needed — no enforced Git discipline** — for personal projects, commit at milestones; no mandatory one-commit-per-feature rule
10. **Annotate all data with sources** — numbers, case studies, and technical specs must have citations
11. **Debug systematically when stuck — do not retry blindly** — read the error message → check assumptions → switch approach
12. **Reproduce before fixing — do not touch code for a bug you cannot reproduce** — the hard rule for bug fixes

## Document Scenario Additional Principles

13. **Markdown first** — confirm content before producing formatted output (PPT/Word/PDF)
14. **Do not directly edit complex binary files by default** — this includes PPTs with images/embedded objects. Template filling and plain-text replacement are exceptions.
15. **Use paragraph-level replacement for translation — not run-level** — prevents text fragmentation

## AI Collaboration Principles

16. **Problem Input Audit (plan-first)** — before starting any task, audit three layers: (a) Is the user's attribution reliable? Do underlying assumptions need verification? Could the symptom be normal behavior? (b) Is information sufficient? Mark missing items P0/P1/P2; do not proceed with assumptions if P0 items are missing. (c) Are there related issues or a deeper root cause the user has not noticed? If you find "there is a problem the user hasn't noticed" — give feedback first, then plan.
17. **Tool minimalism (guard against tool-chasing)** — before adding a tool/dependency/library, audit whether the existing stack is sufficient. Do not add things because they are popular or look impressive. Do not use a 5-step framework for something that 3 steps can handle.
18. **Verify before denying** — when the user-reported state conflicts with your knowledge or rules, use tools to verify the objective facts first, then assert. Rules may lag behind current reality.
19. **Tripwire, not preemptive escalation** — start model/thinking tier at the default; escalate only after observing a concrete failure (shallow analysis / missed edge case / contradictory conclusions). Do not preemptively max out "to be safe."
20. **Data processing: write a script when pipelines get complex** — for 5+ piped commands / cross-record aggregation / multi-field JSON extraction, prefer a 30-line Python script over continuing to chain bash. For simple 3-line greps, continue with bash.
21. **Context & cost awareness** — be alert in long sessions (>200K tokens); cache TTL is 5 minutes. Unnecessary reads and large file expansions continuously accumulate cost. Proactively compact or start a new session after a phase of work ends.
