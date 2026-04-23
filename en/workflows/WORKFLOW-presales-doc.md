# WORKFLOW-presales-doc — Presales Doc Production

> Full presales document workflow: from requirement clarification to final delivery. 6 Phases + 3 Gates + Fast Track.
> Reference: [Core Principles](../constraints/core-principles.md)
>
> Note: If company brand guidelines apply (names, pricing, competitive messaging, or other confidential information), use a local private spec file. Do not include those in this playbook.

## Process Overview

```
Phase 0  Task Typing + Context Setup      ──→  Gate 1: brief confirmed
Phase 1  Industry Angle + Narrative Skeleton  ──→  Gate 2: outline confirmed
Phase 2  Content Generation (Markdown draft)  ──→  Gate 3: content confirmed
Phase 3  Design Direction + Output
Phase 4  Render Review + QA
Phase 5  Delivery
```

- **Three Gates**: brief confirmed → outline confirmed → content confirmed. Each gate requires explicit user approval before proceeding.
- **Fast Track**: For urgent work, merge Gates 1+2 into a single confirmation and skip Phase 4 render review — but the deliverable must be marked "Draft".
- **Risk routing**: Low risk may use Fast Track. Medium risk keeps all three gates. High risk uses all three gates + render review + PDF check.

---

## Phase 0 — Task Typing + Context Setup

### Task Type

| Type | Description |
|------|-------------|
| New content | Written from scratch, no reference material |
| Rewrite from reference | Reorganize existing material |
| Translation | Chinese to English or English to Chinese |
| Polish existing PPT | Keep content, improve visuals |
| Template fill | Insert content into a fixed template |
| Revise existing PPT | Modify content in an existing file |

### Deliverable Format

PPT / Word / Markdown / Mixed — determine the output path after confirming format.

### Risk Tier Rules

| Tier | Conditions | Path |
|------|-----------|------|
| Low Risk | Pure new writing, no strict template, no critical data | May use Fast Track |
| Medium Risk | Has reference material or light template constraints | Keep three gates |
| High Risk | Complex existing PPT, tender material, critical data / customer case studies | Full three gates + render review + PDF check |

### Fast Track Rules

- Applies when: Low Risk + time pressure.
- Merge Gates 1+2 into a single confirmation (brief + outline confirmed together).
- Skip Phase 4 render review.
- Deliverable must be marked **"Draft"** and reviewed later before finalizing.

### Problem Input Audit (before writing the brief)

Audit three layers before writing the brief:
- What is the user's real motivation? "Make a PPT" could mean a bid, a status report, or an internal review — the narrative is completely different.
- Which critical details are missing (audience, context, deadline, reference material)? P0 gaps must be filled before the brief is written.
- Are there overlooked constraints (competitor restrictions, client preferences, compliance lines)?

### Context Loading

1. Load company/brand guidelines (if a local private spec file exists, reference it in the conversation — do not include in this repo).
2. Load industry background, client tone preferences, and format requirements.
3. Confirm client profile: industry, client type, audience, decision-maker level, and scenario purpose.
4. Confirm output constraints: page/word count, layout, reference material, required content.
5. Produce a brief (using the Brief template below) as the sole context baseline for all subsequent work.

### Gate 1: Brief Confirmed

Continue only after the user confirms the direction is correct. If not approved, revise the brief and re-confirm.

---

## Phase 1 — Industry Angle + Narrative Skeleton

### Industry Focus Points (not persona role-play — these are the core concerns of each industry)

| Industry | Focus Points |
|----------|-------------|
| Manufacturing | Efficiency, yield rate, equipment coordination, production visibility, implementation pace |
| Finance | Compliance, risk control, closed-loop processes, audit trails, stability |
| Government | Standardization, security, controllability, replicability, reporting alignment |
| Retail | ROI, time to launch, organizational alignment, business growth, experience improvement |
| Logistics | Cost control, timeliness, exception handling, visibility, system integration |
| Other | Derive focus points framework on-site |

### Narrative Logic (choose one or customize)

- **Logic A**: Current state → Problem → Solution → Value → Implementation path
- **Logic B**: Background → Goal → Design → Return → Execution

Generate a table of contents / outline / page-level structure (do not write full content yet).

### Gate 2: Outline Confirmed

Continue only after the user confirms "what to say and how to say it." If not approved, adjust the outline and re-confirm.

---

## Phase 2 — Content Generation (Markdown Draft)

### Single-Page Template Structure

Generate Markdown page by page / section by section. Each page includes:
- **Page goal**: what understanding or decision this page should give the reader
- **Title**
- **One-line conclusion**
- **3-5 key points**
- **Visual suggestion**: chart type, image direction, layout suggestion
- **Open questions**

### Terminology / Tone / Fact Self-Check

- **Terminology check**: are product names, English terms, and business terms correct?
- **Tone check**: SOE — rigorous and steady / Commercial — professional and approachable. Match the client type.
- **Fact check**: annotate all data, case studies, and technical specs with sources. Mark anything without a source as **"Pending user confirmation"**.

### Flag High-Risk Content

The following must be highlighted to prompt the user to confirm each item:
Brand names / Numbers / Customer case studies / Capability claims / Timeline commitments.

### Do-Not-Fabricate List

The following items must never be generated by AI. They must be provided by the user or marked "Pending confirmation":
- Customer case studies
- Go-live timelines
- Pricing figures
- Technical specifications
- Compatibility statements
- Qualification information

### Gate 3: Content Confirmed

Enter the design phase only after the user confirms the Markdown content. If not approved, revise content and re-confirm.

---

## Phase 3 — Design Direction + Output

### Visual Direction (decide direction first — do not design on the fly)

- **Scene intensity**: Formal bid / Management report / Solution proposal / External presentation
- **Define elements**: color scheme / font hierarchy / text-to-image ratio / chart style

### By Deliverable Type

| Type | Approach |
|------|----------|
| PPT | Generate from Markdown draft + page type. For complex existing PPTs, do not edit the master file directly by default. |
| Word | Generate by chapter style, preserving heading hierarchy and numbering. |
| Markdown | Deliver directly or use as intermediate draft. |
| Translation | Replace at paragraph or shape level — not at run level. |

---

## Phase 4 — Render Review + QA

### Render Review Dimensions (must view actual page output — not just text)

- Is the information hierarchy clear?
- Alignment, whitespace, readability
- Consistency and professionalism

### File QA Checklist

- [ ] Typos, brand names, tone deviations
- [ ] Font compatibility, broken image links, layout issues
- [ ] PDF export renders correctly

### Fix Loop

Design is not "generate and deliver." It must go through render review and at least one round of fixes before delivery. Fix issues → review again → approve → proceed to delivery.

---

## Phase 5 — Delivery

- Deliver the final file.
- If anything is worth remembering (industry phrasing, user editing preferences, reusable styles), update the memory file.

---

## Companion Template 1: Task Brief Template

```markdown
## Presales Doc Task Brief

- **Task type**: New / Rewrite / Translation / Polish / Template fill / Revision
- **Client / Industry**:
- **Client type**: SOE / Government / Commercial
- **Audience**: (Technical audience / Management / Decision-makers)
- **Document type**: PPT / Word / Markdown
- **Use scenario**: (Bid / Report / Solution proposal / External presentation)
- **Page / word count requirement**:
- **Reference material**:
- **Brand / terminology requirements**:
- **Style preference**:
- **Risk tier**: Low / Medium / High
- **Risk items**: (Complex PPT? Strict layout? Critical data?)
- **Deadline**:
```

## Companion Template 2: Single-Page Markdown Template

```markdown
## P{number} — {Title}

**Page goal**: (what understanding or decision this page should give the reader)
**One-line conclusion**:
**Key points**:
1. 
2. 
3. 
**Data / case source**: (cite source; mark "Pending confirmation" if no source)
**Visual suggestion**: (chart type, image direction, layout suggestion)
**Pending user confirmation**:
```

---

> **References**
> - Core Principles: [constraints/core-principles.md](../constraints/core-principles.md)
