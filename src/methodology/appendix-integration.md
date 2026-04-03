## 智能体提示模板

完整的智能体定义——角色、输入/输出、方法论参考和提示模板——位于 `../agents/*.md`。参见 `../agents/README.md` 了解索引和阶段激活矩阵。

本附录提供角色和上下文汇编规则的摘要。

上下文汇编遵循 §3a.4（三层：鸟瞰框架、相关方法论章节、上游工件）。阶段 CLAUDE.md 文件（来自 `../templates/`）是智能体在运行时读取的；`../agents/` 中的智能体定义指定了*编排者*如何启动将读取这些文件的智能体。

### 智能体摘要

**执行者智能体：**

| 角色 | 定义 | 上下文 | 写入 |
|------|-----------|---------|--------|
| Executor | `agents/executor.md` | 完整方法论 + RAG | `outputs/` 工件、`../src/` 代码、`outputs/figures/`、`logs/` 会话日志 |
| Note writer | `agents/note_writer.md` | 阶段工件 + 约定 | `outputs/ANALYSIS_NOTE_{phase}_v{N}.md`、`logs/` 会话日志 |
| Fixer | `agents/fixer.md` | 仲裁者裁决或回归工单 + 现有代码 | 更新的工件 + 代码、`logs/` 会话日志 |

**审阅者智能体：**

| 角色 | 定义 | 上下文 | 写入 |
|------|-----------|---------|--------|
| Physics reviewer | `agents/physics_reviewer.md` | 物理提示 + 工件 | `review/physics/`、`logs/` 会话日志 |
| Critical reviewer | `agents/critical_reviewer.md` | 完整方法论 + RAG | `review/critical/`、`logs/` 会话日志 |
| Constructive reviewer | `agents/constructive_reviewer.md` | 完整方法论 + RAG | `review/constructive/`、`logs/` 会话日志 |
| Plot validator | `agents/plot_validator.md` | 绘图脚本 + 直方图数据 | `review/validation/`、`logs/` 会话日志 |
| BibTeX validator | `agents/bibtex_validator.md` | references.bib + 网络访问 | `review/validation/`、`logs/` 会话日志 |
| Rendering reviewer | `agents/rendering_reviewer.md` | 仅编译的 PDF | `review/rendering/`、`logs/` 会话日志 |

**裁决和专家智能体：**

| 角色 | 定义 | 上下文 | 写入 |
|------|-----------|---------|--------|
| Arbiter | `agents/arbiter.md` | 所有审阅 + 工件 + 约定 | `review/arbiter/`、`logs/` 会话日志 |
| Investigator | `agents/investigator.md` | 审阅输出 + 起源阶段 | `REGRESSION_TICKET.md`、`logs/` 会话日志 |
| Typesetter | `agents/typesetter.md` | 仅 LaTeX + 图 | `outputs/ANALYSIS_NOTE_{phase}_v{N}.{tex,pdf}`、`logs/` 会话日志 |

### 按阶段的执行管道

| 阶段 | 步骤 1 | 步骤 2 | 步骤 3 |
|-------|--------|--------|--------|
| 1–3 | executor | | |
| 4a | executor (stats) | note writer (AN v1) | typesetter (compile) |
| 4b | executor (10% stats) | note writer (update AN) | typesetter (compile) |
| 4c | executor (full stats) | note writer (update AN) | |
| 5 | executor (figures) | note writer (final AN) | typesetter (final PDF) |

### 按阶段的审阅小组

| 审阅层级 | 阶段 | 并行智能体 | 然后 |
|-------------|--------|----------------|------------|
| 4-bot | 1 | physics + critical + constructive | arbiter |
| 4-bot+bib | 4a, 4b | physics + critical + constructive + plot validator + bibtex | arbiter |
| 5-bot | 5 | physics + critical + constructive + plot validator + rendering + bibtex | arbiter |
| 1-bot | 3, 4c | critical + plot validator | (no arbiter) |
| Self | 2 | executor self-check + plot validator | — |
