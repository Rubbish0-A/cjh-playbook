# How to Use

> How to invoke cjh-playbook in daily work, and how to iterate and improve it over time.

---

## 3 Ways to Invoke

### Method 1: Reference from the project CLAUDE.md (recommended)

The most reliable method — reference playbook files in the project root's `CLAUDE.md`. Claude reads this automatically at the start of each session.

**New project launch process (5 steps)**:

1. **Choose a template** — based on task type, pick the corresponding template from `templates/`:
   - Presales doc -> `templates/CLAUDE-TEMPLATE-presales.md`
   - Customer Demo -> `templates/CLAUDE-TEMPLATE-demo.md`
   - Dev project -> `templates/CLAUDE-TEMPLATE-dev.md`
2. **Copy to the project root** — copy the template as the project's `CLAUDE.md`
3. **Fill in the slots** — enter project goal, success criteria, non-goals, deliverables, etc.
4. **Verify reference paths** — check that Workflow and Guide paths point to the playbook repo
5. **Start working** — Claude auto-loads CLAUDE.md and follows the referenced Workflow

```markdown
# Example: reference syntax in CLAUDE.md
## References
- Workflow: read D:/cjh-playbook/en/workflows/WORKFLOW-demo-dev.md and follow its process
- Core Principles: read D:/cjh-playbook/en/constraints/core-principles.md
- Windows notes: read D:/cjh-playbook/en/guides/GUIDE-windows-notes.md
```

### Method 2: Tell Claude directly in the conversation

Suitable for ad-hoc tasks or adding guidelines to an existing project.

```
Examples:
"Follow my playbook's presales doc workflow for this PPT"
"Use the process in D:/cjh-playbook/en/workflows/WORKFLOW-presales-doc.md to make the proposal"
"Fix this bug using the process in D:/cjh-playbook/en/workflows/WORKFLOW-bugfix.md"
```

### Method 3: Have Claude read a specific file

Suitable when you only need to reference a particular guide or principle — no need to run the full workflow.

```
Examples:
"Read D:/cjh-playbook/en/constraints/core-principles.md and check my code against it"
"Read D:/cjh-playbook/en/guides/GUIDE-skill-chain.md and tell me which Skill to use for PPT generation"
"Read D:/cjh-playbook/en/guides/GUIDE-windows-notes.md and help me resolve a path issue"
```

---

## Quick Reference Table

| I want to... | Use this file | Invocation method |
|-------------|--------------|-------------------|
| Write a PPT / bid / proposal | `workflows/WORKFLOW-presales-doc.md` | CLAUDE.md reference or conversation |
| Build a customer Demo / POC | `workflows/WORKFLOW-demo-dev.md` | CLAUDE.md reference or conversation |
| Write code / scripts / MCP | `workflows/WORKFLOW-solo-dev.md` | CLAUDE.md reference or conversation |
| Fix a bug | `workflows/WORKFLOW-bugfix.md` | CLAUDE.md reference or conversation |
| Look up how to invoke a Skill | `guides/GUIDE-skill-chain.md` | Have Claude read it |
| Resolve a Windows environment issue | `guides/GUIDE-windows-notes.md` | Have Claude read it |

---

## How to Iterate and Update

The playbook is not write-once-and-forget. Improve it continuously as you use it:

1. **Notice a problem** — during use, spot missing steps, wrong ordering, or a better approach
2. **Tell Claude** — e.g., "Add competitive comparison to Phase 1 of WORKFLOW-presales-doc.md"
3. **Update the playbook** — Claude edits the relevant file, keeping the playbook in sync with actual work

**Update principles**:
- Edit specific files — do not change the overall structure (unless a new file genuinely needs to be added or removed)
- Keep each change small and traceable
- Annotate frequently-changed information in guides with an update date

---

## Relationship to Other Systems

| System | Location | Loading method | Content |
|--------|---------|----------------|---------|
| Rules (coding standards) | `~/.claude/rules/` | Auto-loaded each session | Coding style, security, testing, and other general dev standards |
| Memory files | `~/.claude/projects/*/memory/` | Auto-loaded per project directory | Cross-session memory: project state, user preferences |
| Playbook (this repo) | `D:/cjh-playbook/` | Manual reference or CLAUDE.md reference | Workflows, project templates, scenario guides |

**The three are complementary — none replaces the others**:
- Rules govern "how to write code" — take effect automatically, no manual reference needed
- Memory files govern "where I left off last time" — auto-load project context
- Playbook governs "how to do this task" — look up workflows and best practices on demand
