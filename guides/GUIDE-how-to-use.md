# 日常使用教程

> 如何在实际工作中调用 cjh-playbook，以及如何持续迭代改进。

---

## 3 种调用方式

### 方式 1：项目 CLAUDE.md 中引用（推荐）

最可靠的方式 -- 在项目根目录的 `CLAUDE.md` 中引用 playbook 文件，Claude 每次启动会话时自动读取。

**新项目启动流程（5 步）**：

1. **选模板** -- 根据任务类型，从 `templates/` 中选择对应模板：
   - 售前文档 -> `templates/CLAUDE-TEMPLATE-presales.md`
   - 客户 Demo -> `templates/CLAUDE-TEMPLATE-demo.md`
   - 开发项目 -> `templates/CLAUDE-TEMPLATE-dev.md`
2. **复制到项目根目录** -- 将模板复制为项目的 `CLAUDE.md`
3. **填写槽位** -- 填入项目目标、成功标准、非目标、交付物等信息
4. **确认引用路径** -- 检查 Workflow 和 Guide 的引用路径指向 playbook 仓库
5. **开始工作** -- Claude 会话自动加载 CLAUDE.md，按引用的 Workflow 执行

```markdown
# 示例：CLAUDE.md 中的引用写法
## 引用规范
- Workflow: 读取 D:/cjh-playbook/workflows/WORKFLOW-demo-dev.md 并遵循其流程
- 品牌规范: 读取 D:/cjh-playbook/guides/GUIDE-brand-rules.md
- Windows 注意事项: 读取 D:/cjh-playbook/guides/GUIDE-windows-notes.md
```

### 方式 2：对话中直接告诉 Claude

适合临时任务或已有项目中追加规范。

```
示例：
"按我的 playbook 的售前文档流程来做这个 PPT"
"参考 D:/cjh-playbook/workflows/WORKFLOW-presales-doc.md 的流程来制作方案"
"这个 Bug 按 D:/cjh-playbook/workflows/WORKFLOW-bugfix.md 的流程来修"
```

### 方式 3：让 Claude 读取特定文件

适合只需要参考某个指南或原则，不需要走完整流程的场景。

```
示例：
"读一下 D:/cjh-playbook/guides/GUIDE-brand-rules.md，然后检查这份 PPT 的品牌名是否正确"
"读一下 D:/cjh-playbook/constraints/core-principles.md，对照检查我这段代码"
"读一下 D:/cjh-playbook/guides/GUIDE-skill-chain.md，告诉我生成 PPT 该用哪个 Skill"
```

---

## 常见场景速查表

| 我要做什么 | 用哪个文件 | 调用方式 |
|-----------|-----------|---------|
| 写 PPT / 标书 / 方案 | `workflows/WORKFLOW-presales-doc.md` | CLAUDE.md 引用 或 对话指定 |
| 做客户 Demo / POC | `workflows/WORKFLOW-demo-dev.md` | CLAUDE.md 引用 或 对话指定 |
| 写代码 / 脚本 / MCP | `workflows/WORKFLOW-solo-dev.md` | CLAUDE.md 引用 或 对话指定 |
| 修 Bug | `workflows/WORKFLOW-bugfix.md` | CLAUDE.md 引用 或 对话指定 |
| 检查品牌名写法 | `guides/GUIDE-brand-rules.md` | 让 Claude 读取 |
| 查 Skill 怎么调 | `guides/GUIDE-skill-chain.md` | 让 Claude 读取 |
| Windows 环境问题 | `guides/GUIDE-windows-notes.md` | 让 Claude 读取 |

---

## 迭代更新方法

Playbook 不是写完就不动的，应随使用不断改进：

1. **发现问题** -- 使用过程中发现流程缺失、顺序不对、或有更好的做法
2. **告诉 Claude** -- 例如"帮我把竞品对比加到 WORKFLOW-presales-doc.md 的 Phase 1"
3. **更新 playbook** -- Claude 修改对应文件，保持 playbook 与实际工作同步

**更新原则**：
- 改具体文件，不改整体结构（除非确实需要新增/删除文件）
- 每次改动尽量小，保持可追溯
- Guide 中的易变信息标注更新日期

---

## 与其他体系的关系

| 体系 | 存放位置 | 加载方式 | 内容 |
|------|---------|---------|------|
| Rules（编码规范） | `~/.claude/rules/` | 每次会话自动加载 | 编码风格、安全、测试等通用开发规范 |
| 记忆文件 | `~/.claude/projects/*/memory/` | 按项目目录自动加载 | 跨会话记忆，项目状态、用户偏好 |
| Playbook（本仓库） | `D:/cjh-playbook/` | 手动引用或 CLAUDE.md 引用 | 工作流程、项目模板、场景指南 |

**三者互补，互不替代**：
- Rules 管"代码怎么写" -- 自动生效，无需手动引用
- 记忆文件管"上次做到哪了" -- 自动加载项目上下文
- Playbook 管"这件事怎么做" -- 按需查阅工作流程和最佳实践
