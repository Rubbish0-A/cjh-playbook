# CJH-Playbook — 仓库开发规则

## 仓库用途

纯 Markdown 文档仓库，存放个性化的 AI 辅助工作流规范。
不包含可执行代码，不需要构建或测试。

## 编辑规则

1. **语言**：所有文档使用中文撰写，专有名词保留英文
2. **链接**：文件间引用一律使用仓库内相对路径（如 `workflows/WORKFLOW-presales-doc.md`）
3. **同步更新**：重命名或移动文件时，必须同步更新所有引用该文件的链接
4. **文件总量**：控制在 15 个以内，新增文件前先评估是否可以合并到现有文件
5. **文件长度**：单文件不超过 300 行，超出时拆分或精简

## 文件结构

```
README.md              唯一入口
CLAUDE.md              本文件（仓库规则）
workflows/             4 个核心 Workflow
templates/             3 个 CLAUDE.md 项目模板
guides/                4 个关键指南
constraints/           精选跨场景原则
```

## Git 规范

提交信息格式：

```
<type>: <中文描述>
```

type 取值：feat / fix / refactor / docs / chore

示例：
- `docs: 新增售前文档制作 Workflow`
- `fix: 修正品牌规范中的术语拼写`
- `refactor: 合并重复的模板字段`
