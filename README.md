# CJH-Playbook — 个性化 AI 辅助工作规范

> 陈俊濠的售前+开发工作流规范，基于 cc-playbook 思路定制。

## 快速分流

| 你要做什么 | 看哪个文件 |
|-----------|-----------|
| 写 PPT / 标书 / 合作方案 | [workflows/WORKFLOW-presales-doc.md](workflows/WORKFLOW-presales-doc.md) |
| 做客户 Demo / POC | [workflows/WORKFLOW-demo-dev.md](workflows/WORKFLOW-demo-dev.md) |
| 写代码 / 脚本 / 插件 / MCP | [workflows/WORKFLOW-solo-dev.md](workflows/WORKFLOW-solo-dev.md) |
| 修 Bug | [workflows/WORKFLOW-bugfix.md](workflows/WORKFLOW-bugfix.md) |
| 新项目怎么启动 | [guides/GUIDE-how-to-use.md](guides/GUIDE-how-to-use.md) |
| 品牌名怎么写 | [guides/GUIDE-brand-rules.md](guides/GUIDE-brand-rules.md) |
| Skill 怎么调 | [guides/GUIDE-skill-chain.md](guides/GUIDE-skill-chain.md) |
| Windows 环境注意事项 | [guides/GUIDE-windows-notes.md](guides/GUIDE-windows-notes.md) |

## 什么时候不该用这套 playbook

- 纯聊天 / 问答（不涉及文档或代码产出）
- 一句话就能搞定的小事
- 已有项目级 CLAUDE.md 覆盖了全部规范的项目

## 文件结构

```
cjh-playbook/
├── README.md                             ← 唯一入口（你正在看的这个文件）
├── CLAUDE.md                             ← 本仓库的开发规则
│
├── workflows/                            ← 4 个核心 Workflow
│   ├── WORKFLOW-presales-doc.md              售前文档制作
│   ├── WORKFLOW-demo-dev.md                  客户 Demo / POC 快速开发
│   ├── WORKFLOW-solo-dev.md                  通用中小项目开发
│   └── WORKFLOW-bugfix.md                    Bug 修复
│
├── templates/                            ← 3 个 CLAUDE.md 项目模板
│   ├── CLAUDE-TEMPLATE-presales.md           售前项目启动卡
│   ├── CLAUDE-TEMPLATE-demo.md               Demo / POC 项目启动卡
│   └── CLAUDE-TEMPLATE-dev.md                开发项目启动卡
│
├── guides/                               ← 4 个关键指南
│   ├── GUIDE-brand-rules.md                  睿动品牌规范
│   ├── GUIDE-how-to-use.md                   日常使用教程
│   ├── GUIDE-windows-notes.md                Windows 环境注意事项
│   └── GUIDE-skill-chain.md                  Skill / 能力链速查表
│
└── constraints/                          ← 精选原则
    └── core-principles.md                    12-15 条跨场景原则
```

**总计：14 个文件**

## 与现有体系的关系

| 体系 | 作用 | 加载方式 | 变不变 |
|------|------|----------|--------|
| `~/.claude/rules/` | 自动加载的编码规范 | 每次会话自动生效 | 不动 |
| `~/.claude/projects/*/memory/` | 跨会话记忆 | 按项目目录自动加载 | 不动 |
| `cjh-playbook/`（本仓库） | 按需查阅的流程指南 + 项目模板 | 手动引用或 CLAUDE.md 引用 | **新增** |

## 日常怎么用

三种调用方式：

1. **项目 CLAUDE.md 中引用** — 在项目的 CLAUDE.md 写 `Workflow: workflows/WORKFLOW-xxx.md`，自动生效
2. **对话中直接说** — "按我的 playbook 的售前流程来做"
3. **新项目启动** — 从 `templates/` 复制对应模板到项目根目录，填写槽位后开始工作

完整教程详见 [guides/GUIDE-how-to-use.md](guides/GUIDE-how-to-use.md)

## 分享给别人

如果同事想用这套规范：

1. **推到 GitLab/GitHub 后 clone**，或直接把文件夹压缩发过去
2. 改 3 个地方：品牌规范（换成自己的）、Windows 工具路径（换成自己的）、模板默认字段
3. `core-principles.md` 里的 15 条原则是通用的，不需要改
