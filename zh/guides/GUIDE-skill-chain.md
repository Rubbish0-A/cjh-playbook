# Skill/能力链速查表

> 最后更新：2026-04-22
> 刷新规则：当插件增删或 Skill 名变化时，**优先更新此文件**。
> 注意：具体 Skill 是否可用取决于你的本地插件启用情况；本文件列的是推荐调用链，不保证与你当前环境完全匹配。

---

## 一、可用能力清单

| 能力 | 推荐 Skill | 来源插件 | Fallback（不可用时） |
|------|-----------|----------|---------------------|
| PPT 生成 | `/pptx` | document-skills | 手动用 python-pptx 或 pptxgenjs |
| 主题生成 | `/theme-factory` | document-skills | 手动配色 + 样式模板 |
| Word 生成 | `/docx` | document-skills | 手动用 python-docx |
| PDF 操作 | `/pdf` | document-skills | 手动用 PyMuPDF / reportlab |
| 视觉审查 | `/ui-design-review` | impeccable (`critique`) | 人工截图审查 |
| 系统调试 | `/systematic-debugging` | superpowers | 手动排查 + 日志分析 |
| 完成验证 | `/verification-before-completion` | superpowers | 手动执行验证清单 |
| TDD | `/test-driven-development` | superpowers | 手动写测试（RED→GREEN→REFACTOR） |
| 计划编写 | `/writing-plans` | superpowers | 手动拆分任务列表 |
| 计划执行 | `/executing-plans` | superpowers | 按步骤手动执行 |
| 代码审查 | `/requesting-code-review` | superpowers | 自审清单 + git diff 人工复查 |
| 构思需求 | `/brainstorming` | superpowers | 白板 / 脑图手动梳理 |
| 前端设计 | `/frontend-design` | document-skills / impeccable | 手动 HTML/CSS + 参考模板 |

---

## 二、按场景的调用链

### 1. 售前文档链

适用：PPT / 方案 / 标书 / 合作材料

```
/brainstorming → /writing-plans → /theme-factory → /pptx (或 /docx)
    → /ui-design-review → /verification-before-completion
```

说明：构思需求 → 编写内容计划 → 生成主题样式 → 生成 PPT/Word → 视觉审查 → 完成验证。

### 2. Demo 开发链

适用：客户 Demo / POC / 快速验证

```
/brainstorming → /writing-plans → /executing-plans → /test-driven-development
    → /requesting-code-review → /verification-before-completion
```

说明：构思演示场景 → 制定方案 → 按计划实现 → 关键路径测试 → 代码审查 → 完成验证。

### 3. 通用开发链

适用：中小项目 / 脚本 / MCP Server / 插件

```
/writing-plans → /test-driven-development → /executing-plans
    → /requesting-code-review → /systematic-debugging (如遇问题)
    → /verification-before-completion
```

说明：先计划 → TDD 驱动实现 → 按计划推进 → 代码审查 → 调试（按需） → 完成验证。

### 4. Bug 修复链

适用：线上 Bug / 回归缺陷 / 构建失败

```
/systematic-debugging → /test-driven-development (补回归测试)
    → /requesting-code-review → /verification-before-completion
```

说明：系统性定位根因 → 补测试防回归 → 审查修复 → 验证修复有效且未破坏其他功能。

---

## 三、注意事项

1. **Skill 可用性取决于插件安装情况** — 调用前确认对应插件已启用（document-skills / superpowers / impeccable）。
2. **失败时用 Fallback** — Skill 不可用或执行异常时，按上表 Fallback 列的方式手动完成。
3. **定期更新** — 插件升级、新增或移除后，第一时间更新此文件中的 Skill 名和来源。
4. **链可裁剪** — 以上调用链是推荐完整链路，实际使用时根据任务规模和风险等级裁剪步骤。
5. **不可用 Skill 按 Fallback 能力执行** — 不因 Skill 缺失而跳过该环节。

---

## 四、模型档位选择（Opus 4.7 / Claude Code）

**Tripwire 原则**：从默认档位起步，只在观察到具体失败后升档；不为"保险"预先拉到最高档。

| 任务 | 推荐组合 |
|------|---------|
| 检索 / 列目录 / git log | haiku + low |
| 简单编辑 / rename / 格式化 | haiku 或 sonnet + medium |
| CRUD / 写测试 / 轻重构 | sonnet + high |
| 多文件 coding / 复杂 agent 逻辑 | opus + xhigh（默认） |
| 架构 / 安全 / 支付 / 数据迁移 | opus + max（观察到 xhigh 不够才升） |

**降档优先级**：模型降一档 ≈ effort 降一档成本节省的 3-5 倍；先降模型，再降 effort。
