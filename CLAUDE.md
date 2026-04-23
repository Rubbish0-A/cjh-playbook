# CJH-Playbook — Repo Development Rules

## Purpose

Pure Markdown repository holding a personal AI-assisted work playbook. No executable code, no build, no tests. The repo has two parallel language trees (`en/` and `zh/`) that should stay structurally aligned.

## Editing Rules

1. **Languages**: each file lives in its language subtree. `en/` is the default; `zh/` is the Chinese mirror. Don't mix languages inside a single file.
2. **Parallel structure**: `en/` and `zh/` must have the same set of files under the same paths. When you add/rename/delete a file in one tree, update the other.
3. **Relative links**: use repo-relative paths inside a single language subtree (e.g., `../constraints/core-principles.md`). Don't cross-link between `en/` and `zh/` in body content; only the README at each level does that.
4. **File cap**: soft limit of 15 files per language subtree. Evaluate merging before adding new files.
5. **File length**: soft limit of 300 lines per file. Split or prune when exceeded.
6. **No sensitive data**: no company/brand secrets, no pricing, no internal emails, no competitive strategy. This repo is share-ready.

## Git Rules

Commit message format:

```
<type>: <description>
```

Types: `feat` / `fix` / `refactor` / `docs` / `chore`

Examples:
- `docs: add Problem Input Audit to Phase 0 of all workflows`
- `refactor: restructure into bilingual en/ + zh/ trees`
- `fix: correct relative link in presales workflow`

## Translation Discipline

When editing one language tree, update the matching file in the other tree in the same commit when feasible. If not feasible, leave a `TODO(lang-sync)` comment in the lagging file and resolve it in the next commit.

---

# CJH-Playbook — 仓库开发规则（中文）

## 仓库用途

纯 Markdown 文档仓库，存放个性化的 AI 辅助工作流规范。不含可执行代码、构建、测试。分 `en/`（默认）和 `zh/`（中文镜像）两套平行结构，需保持同步。

## 编辑规则

1. **语言**：每个文件属于自己的语言子树，不在单个文件内混合语言。
2. **平行结构**：`en/` 和 `zh/` 必须有相同路径下的相同文件集合。任一子树新增/重命名/删除文件时，同步另一子树。
3. **相对链接**：子树内用相对路径（如 `../constraints/core-principles.md`），正文不跨语言子树引用，只有每层 README 做跨语言跳转。
4. **文件上限**：每个语言子树软上限 15 个文件，新增前先看能否合并。
5. **文件长度**：单文件软上限 300 行，超出拆分或精简。
6. **无敏感数据**：不含公司/品牌机密、定价、内部邮箱、竞争策略。本仓库可分享。

## Git 规范

提交信息格式：

```
<type>: <描述>
```

type 取值：`feat` / `fix` / `refactor` / `docs` / `chore`

## 翻译纪律

编辑一侧语言时，同一次 commit 内同步另一侧；若不方便，则在落后侧留 `TODO(lang-sync)` 注释，下一次提交补上。
