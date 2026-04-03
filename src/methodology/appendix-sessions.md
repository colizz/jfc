## 会话日志

每个智能体会话产生一个 `session.log`。不被其他智能体读取（工件是接口），但作为调试和可重现性的审计跟踪。

## RAG 集成

SciTreeRAG 语料库（slopcorpus）通过 MCP 可用于所有智能体会话。服务器在第一次工具调用时延迟加载其索引；同一会话内的后续调用很快。参见 `.mcp.json` 了解具体服务器定义。

**使用预期：**
- 所有会话都有 MCP 工具可用——不需要每会话设置
- 智能体根据需要查询并在工件中引用来源（论文 ID + 章节）
- 失败的检索记录在每个阶段的 `retrieval_log.md` 中（见方法论 §2.2）
- 对大多数查询首选 `search_lep_corpus` 和 `mode="hybrid"`（默认）
- 当分析需要交叉检查 ALEPH vs DELPHI 对同一可观测量的结果时使用 `compare_measurements`
- 使用 `get_paper` 深入了解通过搜索找到的特定参考

## 映射到 Claude Code 智能体团队

### 团队结构

**主导智能体**是编排者——生成队友、管理依赖、处理门。它不做分析工作。

每阶段（4-bot 示例）：
```
Lead (orchestrator)
  ├── Executor
  ├── Critical Rev
  ├── Constructive Rev
  └── Arbiter
```

对于 1-bot 阶段，lead 只生成 Executor + Critical Rev。
对于自审阅阶段，只有 Executor。

### 隔离保证

- 每个队友有自己**独立的上下文窗口**
- 仅通过**共享文件**通信
- Critical 和 constructive 审阅者看不到彼此的工作
- 实验日志是阶段内唯一共享的可变状态

### 配置

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  },
  "mcpServers": {
    "lep-corpus": {
      "type": "stdio",
      "command": "pixi",
      "args": ["run", "--manifest-path", "/path/to/slopcorpus/pixi.toml",
               "python", "mcp_servers/rag_server.py"],
      "cwd": "/path/to/slopcorpus",
      "env": { "RAG_MODEL": "small" }
    }
  }
}
```

`lep-corpus` MCP 服务器暴露四个工具：

| Tool | Purpose |
|------|---------|
| `search_lep_corpus(query, top_k, experiment, mode)` | Hybrid (dense + BM25) retrieval over ~2,400 ALEPH/DELPHI papers; returns ranked passages with metadata |
| `get_paper(paper_id)` | Look up a specific paper by arXiv, INSPIRE, or CDS ID |
| `list_corpus_papers(experiment, category, limit)` | Browse corpus with optional experiment/category filters |
| `compare_measurements(topic, top_k_per_experiment)` | Side-by-side ALEPH vs DELPHI retrieval for cross-checking |

Agents should prefer `search_lep_corpus` for general queries and
`compare_measurements` when cross-checking results between experiments.
Use `get_paper` to drill into a specific reference. All retrieved passages
include source paper ID and similarity score — cite these in artifacts.

## 适配其他智能体系统

Requirements:
- Isolated agent sessions with file read/write and code execution
- RAG corpus accessible as a tool
- Parallel execution support
- Mechanism to pause for human review
- Git integration

The methodology spec is portable; this appendix is the Claude Code adapter.

---

# 编排指南

> 有关架构原理，请参见 `03a-orchestration.md`。
> 有关填充此布局的智能体提示模板，请参见 `appendix-prompts.md`。

如何使用 Claude Code 或任何多会话 LLM 智能体系统执行方法论规范。

## 核心原则：会话隔离

每次智能体调用——执行、审阅、仲裁——都是**独立的、
隔离的会话**，具有明确定义的输入和输出。没有共享
对话历史、没有共享内存、没有隐式状态。每个会话
读取文件、写入文件然后退出。文件就是接口。

```
┌─────────────┐     ┌──────────┐     ┌──────────────┐
│   inputs/   │────►│  agent   │────►│   outputs/   │
│  (read-only)│     │ session  │     │  (new files) │
└─────────────┘     └──────────┘     └──────────────┘
                         │
                         ▼
                    logs/{role}_{name}_{timestamp}.md
                (full conversation transcript via cc /export)
```

**例外：实验日志。** 每个阶段有一个跨该阶段内执行者会话持久化的 `experiment_log.md`。每个执行者会话读取现有日志并追加到其中。这是阶段内唯一共享的可变状态——防止智能体重复尝试失败的方法，并让人类了解决策过程。

**并发注意：** 并行轨道（阶段 3 中按通道、并行校准）每个都在自己的目录中有自己的实验日志。实验日志仅在同一轨道内的*顺序*会话之间共享——从不跨并行智能体。如果子智能体在同一会话中需要追加到同一日志，它们必须顺序执行。

## 智能体会话标识

每个智能体会话被分配一个**会话名称**——从池中随机抽取的人类名字。
编排者在分析运行内从不重复使用名称。这有两个目的：

1. **可追溯性。** 每个会话产生的文件包含会话名称和时间戳。阅读工件时，智能体和人类可以追溯谁在什么时候产生了什么。

2. **不覆盖。** 迭代产生新文件而不是覆盖先前版本。第二次执行者运行创建新工件与第一个并排。智能体总是读取最新的工件（按时间戳）；人类可以比较版本。

**名字池**（88 个名字——来自 `orchestrator/names.py`）：
Ada, Agnes, Albert, Alfred, Amara, Andrzej, Anselm, Basil, Boris,
Brigitte, Casimir, Celeste, Claude, Cosima, Dagmar, Dmitri, Dolores,
Dorothea, Edmund, Eloise, Emeric, Eric, Estelle, Fabian, Fabiola,
Felix, Fiona, Florence, Gerald, Gertrude, Greta, Gunnar, Hana, Hedwig,
Hiroshi, Hugo, Ingrid, Isolde, Ivan, Jasper, Joe, Johanna, Jules,
Katya, Kenji, Klaus, Lena, Leopold, Ludmila, Magnus, Marcel, Margaret,
Mireille, Nadia, Nikolai, Nora, Odette, Oscar, Otto, Pavel, Peter,
Petra, Phil, Philippa, Quentin, Rainer, Renata, Rosa, Sabine, Sally,
Sam, Sigrid, Sven, Theo, Tomas, Tomoko, Ulrich, Ursula, Valentina,
Vera, Viktor, Wanda, Wolfgang, Xena, Yuki, Yvette, Zelda, Zoran.

**交接文件的命名约定：**
```
{ARTIFACT}_{session_name}_{YYYY-MM-DD}_{HH-MM}.md
```

示例：
- `STRATEGY_fabiola_2026-03-13_14-30.md`
- `STRATEGY_CRITICAL_REVIEW_phil_2026-03-13_15-00.md`
- `STRATEGY_ARBITER_albert_2026-03-13_15-30.md`
- `inputs_dolores_2026-03-13_15-45.md`

编排者在输入提示中告诉每个智能体其分配的会话名称。智能体在命名其输出文件时使用此名称。下游智能体通过找到匹配工件类型模式的最 recent 文件（按时间戳排序）来发现当前工件（例如 `STRATEGY_*_*.md`）。这消除了覆盖文件的需要——每个会话的工作被保留，历史是自记录的。

## 智能体会话日志

每个阶段有一个 `logs/` 目录，集中所有智能体会话记录。每个智能体维护一个**增量会话日志**——一个在智能体工作时逐步写入的每会话文件，而不仅仅在会话结束时。这是防崩溃的实验室笔记本：如果智能体在任务中途崩溃，日志到那一点的内容仍然存活。

**文件命名：**
```
logs/{role}_{session_name}_{YYYY-MM-DD}_{HH-MM}.md
```

示例：
- `logs/executor_sam_2026-03-13_14-30.md`
- `logs/critical_andrzej_2026-03-13_15-00.md`
- `logs/arbiter_sally_2026-03-13_15-30.md`

**何时追加。** 智能体在自然里程碑时写入会话日志，而不是每行想法后。典型里程碑：

| 里程碑 | 记录什么 |
|-----------|-------------|
| Session start | Role, assigned task, key inputs received |
| Plan produced | Summary of plan (not the full plan — that's in `plan.md`) |
| Code written | What script was written, what it does, key design choices |
| Test/validation run | What was run, result (pass/fail/numbers), interpretation |
| Figure generated | Which figure, what it shows, any issues |
| Decision point | What alternatives were considered, what was chosen, why |
| Error/retry | What failed, what was tried next |
| Artifact produced | What was written, summary of content |
| Session end | What was accomplished, what remains, any open issues |

**格式。** 每个条目是一个带时间戳的 markdown 块。保持条目简洁——每条 2-5 句。日志是实验室笔记本，不是转录本。

```markdown
### 14:32 — Session start
Executor for Phase 3 selection. Inputs: STRATEGY.md, EXPLORATION.md,
experiment_log.md. Task: implement BDT-based signal selection per strategy.

### 14:35 — Plan produced
Plan: (1) preselection cuts, (2) BDT training with XGBoost, (3) alternative
NN architecture, (4) optimize working point, (5) closure tests. See plan.md.

### 14:48 — Preselection implemented
Wrote preselection.py: 4 cuts (ncharged>=5, thrust<0.9, Evis>0.5*sqrt(s), |cos(theta)|<0.9).
Cutflow: 847k→612k→589k→571k→498k. All cuts motivated by EXPLORATION.md distributions.

### 15:12 — BDT training complete
XGBoost with 12 features, 500 rounds. AUC=0.94 on test set. Train/test score
distributions overlap well (no overtraining). Saved ROC, scores, feature importance
to figures/.
```

**补充：`/export`。** 在会话结束时，智能体仍应运行 `cc /export` 以将会话完整转录本与
会话日志一起保存。转录本是完整记录；会话日志是防崩溃的摘要。如果智能体在 `/export` 前崩溃，
会话日志仍然可用。

一个阶段的所有会话日志位于一个可审计位置（`logs/`），取代了之前将日志分散在 `outputs/` 和
`review/` 子目录的模式。

---

## 目录布局

```
analysis_name/
  prompt.md
  regression_log.md              # Tracks any phase regressions (if triggered)

  calibrations/                  # Shared sub-analyses (may scale to near-full
    calibration_1/               #   sub-analysis structure if complexity warrants)
      experiment_log.md          #   e.g., btag, jet_corrections, trigger_eff
      retrieval_log.md
      CALIBRATION_1.md
      src/
      outputs/
        figures/
    calibration_2/
      experiment_log.md
      retrieval_log.md
      CALIBRATION_2.md
      src/
      outputs/
        figures/

  phase1_strategy/
    experiment_log.md            # Lab notebook for this phase
    retrieval_log.md
    UPSTREAM_FEEDBACK.md         # Feedback from downstream phases (if any)
    REGRESSION_TICKET.md         # Regression investigation output (if triggered)
    src/                         # Phase-level codebase (can grow to thousands of lines)
    outputs/                     # All produced artifacts
      figures/                   # Plots
      inputs_fabiola_2026-03-13_14-30.md       # Session-named inputs
      plan_fabiola_2026-03-13_14-30.md
      STRATEGY_fabiola_2026-03-13_14-30.md     # Session-named artifact
      # On iteration, new files appear alongside (no overwrites):
      # inputs_peter_2026-03-13_16-00.md
      # STRATEGY_peter_2026-03-13_16-00.md
    review/
      critical/
        inputs_andrzej_2026-03-13_15-00.md
        STRATEGY_CRITICAL_REVIEW_andrzej_2026-03-13_15-00.md
      constructive/
        inputs_dolores_2026-03-13_15-00.md
        STRATEGY_CONSTRUCTIVE_REVIEW_dolores_2026-03-13_15-00.md
      validation/                  # Plot validator (programmatic checks)
        STRATEGY_PLOT_VALIDATION_joe_2026-03-13_15-00.md
      arbiter/
        inputs_albert_2026-03-13_15-30.md
        STRATEGY_ARBITER_albert_2026-03-13_15-30.md
    logs/                        # Agent session logs (incremental + /export)
      executor_fabiola_2026-03-13_14-30.md
      critical_andrzej_2026-03-13_15-00.md
      constructive_dolores_2026-03-13_15-00.md
      arbiter_albert_2026-03-13_15-30.md

  phase2_exploration/
    experiment_log.md
    retrieval_log.md
    UPSTREAM_FEEDBACK.md
    REGRESSION_TICKET.md
    src/
    outputs/
      figures/
      ...
    logs/
    # Self-review only — no review/ directory

  phase3_selection/              # Per-channel if multi-channel
    channel_a/                   # Replace with analysis-specific names
      experiment_log.md
      retrieval_log.md
      sensitivity_log.md         # Tracks optimization attempts
      UPSTREAM_FEEDBACK.md
      REGRESSION_TICKET.md
      src/                       # Per-channel codebase
      outputs/
        figures/
        ...
        SELECTION_CHANNEL_A.md
      review/
        critical/                # 1-bot review per channel
          ...
      logs/
    channel_b/
      experiment_log.md
      retrieval_log.md
      sensitivity_log.md
      UPSTREAM_FEEDBACK.md
      REGRESSION_TICKET.md
      src/
      outputs/
        figures/
        ...
        SELECTION_CHANNEL_B.md
      review/
        critical/
          ...
      logs/
    SELECTION_COMBINED.md        # Consolidation artifact

  phase4_inference/
    4a_expected/
      experiment_log.md
      retrieval_log.md
      UPSTREAM_FEEDBACK.md
      REGRESSION_TICKET.md
      src/
      outputs/
        figures/
        ...
        INFERENCE_EXPECTED.md
        ANALYSIS_NOTE_4a_v1.md
        ANALYSIS_NOTE_4a_v1.tex
        ANALYSIS_NOTE_4a_v1.pdf
      review/
        physics/                # 4-bot+bib review (agent gate)
          ...
        critical/
          ...
        constructive/
          ...
        arbiter/
          ...
      logs/
    4b_partial/
      experiment_log.md
      retrieval_log.md
      UPSTREAM_FEEDBACK.md
      REGRESSION_TICKET.md
      src/
      outputs/
        figures/
        ...
        INFERENCE_PARTIAL.md
        ANALYSIS_NOTE_4b_v1.md
        ANALYSIS_NOTE_4b_v1.tex
        ANALYSIS_NOTE_4b_v1.pdf
        UNBLINDING_CHECKLIST.md
      review/
        physics/                # 4-bot review before human
          ...
        critical/
          ...
        constructive/
          ...
        arbiter/
          ...
      logs/
    4c_observed/                 # Created after human approval
      experiment_log.md
      retrieval_log.md
      UPSTREAM_FEEDBACK.md
      REGRESSION_TICKET.md
      src/
      outputs/
        figures/
        ...
        INFERENCE_OBSERVED.md
        ANALYSIS_NOTE_4c_v1.md
        ANALYSIS_NOTE_4c_v1.tex
        ANALYSIS_NOTE_4c_v1.pdf
      review/
        critical/               # 1-bot review
          ...
      logs/

  phase5_documentation/
    retrieval_log.md
    UPSTREAM_FEEDBACK.md
    REGRESSION_TICKET.md
    outputs/
      figures/
      ...
      ANALYSIS_NOTE_5_v1.md
      ANALYSIS_NOTE_5_v1.tex
      ANALYSIS_NOTE_5_v1.pdf
    review/
      physics/                  # 5-bot review
        ...
      critical/
        ...
      constructive/
        ...
      rendering/
        ...
      arbiter/
        ...
    logs/
```
