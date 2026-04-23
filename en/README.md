# CJH-Playbook — Personal AI-Assisted Work Playbook (English)

> Personal workflow playbook for presales + development (AI-assisted). Adapted from the cc-playbook pattern.
>
> 中文版：[../zh/README.md](../zh/README.md)

## Quick Triage

| What you want to do | File to read |
|---------------------|--------------|
| Write a PPT / bid / partnership proposal | [workflows/WORKFLOW-presales-doc.md](workflows/WORKFLOW-presales-doc.md) |
| Build a customer Demo / POC | [workflows/WORKFLOW-demo-dev.md](workflows/WORKFLOW-demo-dev.md) |
| Write code / scripts / plugins / MCP | [workflows/WORKFLOW-solo-dev.md](workflows/WORKFLOW-solo-dev.md) |
| Fix a bug | [workflows/WORKFLOW-bugfix.md](workflows/WORKFLOW-bugfix.md) |
| How to start a new project | [guides/GUIDE-how-to-use.md](guides/GUIDE-how-to-use.md) |
| How to invoke Skills | [guides/GUIDE-skill-chain.md](guides/GUIDE-skill-chain.md) |
| Windows environment notes | [guides/GUIDE-windows-notes.md](guides/GUIDE-windows-notes.md) |

## When NOT to use this playbook

- Pure chat / Q&A (no document or code output)
- Tasks small enough to finish in one sentence
- Projects whose project-level CLAUDE.md already covers the full ruleset

## File Structure (this language subtree)

```
en/
├── README.md                             ← you are here
│
├── workflows/                            ← 4 core workflows
│   ├── WORKFLOW-presales-doc.md              Presales doc production
│   ├── WORKFLOW-demo-dev.md                  Customer Demo / POC fast build
│   ├── WORKFLOW-solo-dev.md                  Solo dev (small-to-mid project)
│   └── WORKFLOW-bugfix.md                    Bug fix
│
├── templates/                            ← 3 CLAUDE.md project templates
│   ├── CLAUDE-TEMPLATE-presales.md           Presales project starter
│   ├── CLAUDE-TEMPLATE-demo.md               Demo / POC project starter
│   └── CLAUDE-TEMPLATE-dev.md                Dev project starter
│
├── guides/                               ← 3 key guides
│   ├── GUIDE-how-to-use.md                   Daily usage tutorial
│   ├── GUIDE-windows-notes.md                Windows environment notes
│   └── GUIDE-skill-chain.md                  Skill / capability chain cheatsheet
│
└── constraints/                          ← curated principles
    └── core-principles.md                    21 cross-scenario principles
```

## Relationship to Other Systems

| System | Purpose | Loading |
|--------|---------|---------|
| `~/.claude/rules/` | Auto-loaded coding standards | Each session, automatically |
| `~/.claude/projects/*/memory/` | Cross-session memory | Auto-loaded per project dir |
| `cjh-playbook/` (this repo) | On-demand workflow guides + project templates | Manual or CLAUDE.md reference |

## Daily Usage

Three invocation methods:

1. **Reference from project CLAUDE.md** — write `Workflow: cjh-playbook/en/workflows/WORKFLOW-xxx.md` in the project's CLAUDE.md; Claude auto-loads it at session start
2. **Tell Claude directly** — "Follow my playbook's presales workflow for this"
3. **New project startup** — copy a template from `templates/` into the project root, fill in the slots, start working

Full tutorial: [guides/GUIDE-how-to-use.md](guides/GUIDE-how-to-use.md)

## Sharing With Others

1. **Clone or zip the repo** and hand it over
2. Adapt 3 areas to your context: company/brand rules (keep those in a local private file, not committed), Windows tool paths, and template default fields
3. The 21 principles in `core-principles.md` are generic — no adjustment needed
