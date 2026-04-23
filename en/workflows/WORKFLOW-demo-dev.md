# WORKFLOW-demo-dev — Customer Demo / POC Rapid Development

> Applicable scenarios: customer demos, proof-of-concept, capability showcases.
> Core goal: **quickly prove core value** — not deliver a product.
> Companion template: `templates/CLAUDE-TEMPLATE-demo.md`

---

## Phase 0 — Lock Requirements

1. **Confirm demo goal**: Who is watching? What are we proving?
2. **Define success criteria**: 2-3 key scenarios that must be demonstrated successfully.
   - For each, write: input / expected output / demo value
3. **Confirm Demo type**:
   - Capability validation / Process walkthrough / UI showcase / Integration verification
4. **Confirm technical boundaries**:
   - Connecting to an internal AI platform (unified Gateway / sandbox)?
   - MCP Server needed?
   - Real data or Mock?
5. **Confirm deliverables + time constraints** (specify demo date)
6. Produce a brief (as the sole context baseline for all subsequent work)

> **Gate: brief confirmed** — continue only after the user confirms the direction is correct

---

## Phase 1 — Lightweight Plan

1. Choose the **minimum viable tech stack** (Python preferred)
2. **Search for existing solutions/libraries first**, then decide whether to write from scratch
   - Prioritize GitHub / PyPI / npm search
3. Define three strategies:
   - **Main path**: the core demo flow
   - **Mock strategy**: how to substitute when real data is not ready
   - **Fallback strategy**: screen recording / screenshots / local Mock / fixed test data
4. Every key scenario must have **at least one backup demo path**
5. Output the implementation plan in a few sentences

---

## Phase 2 — Rapid Implementation

1. Prioritize getting the **happy path** working — once demonstrable, keep moving
2. **Mock first** — reserve real interface switch points
   - Mock data and real interfaces share the same interface abstraction for easy later switching
3. Only do **smoke tests** (main path runs) — do not chase coverage metrics
4. If using an internal AI platform:
   - All model calls go through the unified Gateway — do not bypass with direct connections
   - Follow sandbox/isolated environment constraints
   - Use the platform's SDK/API — do not independently pull from the public internet
5. Every milestone should be demonstrable — do not wait until everything is written to show the user
6. When stuck, debug systematically — do not retry blindly

---

## Phase 3 — Rehearsal + Delivery

1. **Run a full rehearsal at least once** under real demo conditions (including network/environment switching)
2. Prepare a **demo script**:
   - Step-by-step operations (screenshot-level detail)
   - Talking points for each step
   - Estimated duration
3. Confirm **backup plans are ready** (every Fallback has been verified)
4. List all **known limitations** (what is Mock, what comes later, what is out of scope)
5. **T-1 freeze**: freeze scope 1 day before the customer demo
   - Only fix issues that block the demo — no new features
   - No "while I'm at it" optimizations
6. Default deliverables include:
   - Code (in runnable state)
   - Run instructions (environment + startup steps)
   - Demo script (operations + talking points)
   - Limitations note (Mock items + future plan)

---

## Promoting to a Formal Project (-> WORKFLOW-solo-dev)

When Demo feedback is positive and a formal project is needed:

1. Switch to [WORKFLOW-solo-dev](./WORKFLOW-solo-dev.md)
2. Re-evaluate architecture and tech choices (Demo's Mock/shortcut approaches need gradual replacement)
3. Add tests (unit tests + key-path integration tests)
4. Add documentation (README / API docs / deployment guide)
5. Gradually replace Mock data with real data sources
6. Establish proper error handling and logging

---

## 7 Key Principles

| # | Principle | Description |
|---|-----------|-------------|
| 1 | Demo is not a product | Don't chase perfection — chase "can demonstrate core value" |
| 2 | Mock first | Real data not being ready should not block development |
| 3 | Search before writing | Find existing solutions first — don't reinvent the wheel |
| 4 | Rapid iteration | Every milestone is demonstrable |
| 5 | Document limitations | Clearly state what is Mock and what is real |
| 6 | Rehearsal is mandatory | "It runs" does not mean "it demos reliably" |
| 7 | T-1 freeze | No new features the day before the demo |

---

## References

- Cross-scenario principles → [core-principles.md](../constraints/core-principles.md)
- Formal development workflow → [WORKFLOW-solo-dev.md](./WORKFLOW-solo-dev.md)
