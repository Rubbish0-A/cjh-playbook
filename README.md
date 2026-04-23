# CJH-Playbook

> Personal AI-assisted workflow playbook for presales + development.
> 个人售前 + 开发 AI 辅助工作流规范。

**Language**: **English (default)** · [中文](zh/README.md)

---

## What's Inside

Four workflows, three starter templates, three guides, and a set of cross-scenario principles — everything organized as plain Markdown so Claude Code can load any piece on demand.

- **Workflows** — step-by-step processes for presales docs, customer demos/POCs, solo dev work, and bug fixes
- **Templates** — drop-in `CLAUDE.md` starters for new projects
- **Guides** — how to use the playbook, Windows-environment notes, Skill/capability chain cheatsheet
- **Constraints** — 21 cross-scenario principles that every workflow shares

## Directory Layout

```
cjh-playbook/
├── README.md              ← you are here (EN landing)
├── CLAUDE.md              ← repo rules for anyone editing the playbook
├── en/                    ← English version
│   ├── README.md
│   ├── workflows/
│   ├── templates/
│   ├── guides/
│   └── constraints/
└── zh/                    ← Chinese version
    ├── README.md
    ├── workflows/
    ├── templates/
    ├── guides/
    └── constraints/
```

## Getting Started

- **English users** → read [en/README.md](en/README.md)
- **中文读者** → 读 [zh/README.md](zh/README.md)

## When NOT to Use

Skip the playbook for pure chat/Q&A, one-sentence tasks, or projects whose `CLAUDE.md` already covers the full ruleset.

## How It Fits With Other Claude Code Systems

| System | Role | Loading |
|--------|------|---------|
| `~/.claude/rules/` | Auto-loaded coding standards | Every session |
| `~/.claude/projects/*/memory/` | Cross-session memory | Per project dir |
| `cjh-playbook/` (this repo) | On-demand workflows + templates | Manual / CLAUDE.md reference |

## License & Attribution

Adapted from the cc-playbook idea. Personal use, freely forkable. No warranty — these are working notes, not production software.
