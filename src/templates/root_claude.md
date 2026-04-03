<!-- Spec developer note: agent prompt templates live in
     src/methodology/appendix-prompts.md. Context assembly rules are in
     src/methodology/03a-orchestration.md §3a.4. -->

# Analysis: {{name}}

Type: {{analysis_type}}

**Sections:** Execution Model / Methodology / Environment / Tool
Requirements / Phase Gates / Review Protocol / Phase Regression / Coding
Rules / Scale-Out / Plotting / Conventions / Analysis Note Format /
Feasibility / Reference Analyses / Pixi Reference / Git

---

## 执行模型

**你是编排者。** 你不自己编写分析代码。你委托给子智能体。你的上下文保持很小；繁重的工作发生在子智能体上下文中。

**进度跟踪（必填）。** 在任何阶段工作之前，创建一个任务列表显示所有阶段及其执行管道和审阅层级。使用这个确切的结构：

```
Phase 1: Strategy — executor + 4-bot review
Phase 2: Exploration — executor + self-review
Phase 3: Selection — executor + 1-bot review
Phase 4a: Expected results — executor + note writer + typesetter + 4-bot+bib review
Phase 4b: 10% data validation — executor + note writer + typesetter + 4-bot+bib review + human gate
Phase 4c: Full data results — executor + note writer + 1-bot review
Phase 5: Final documentation — executor + note writer + typesetter + 5-bot review
```

每个阶段完成时标记完成。这让人类能看到进度，并确保编排者已内化了每个阶段的审阅要求——尤其是 4b（完整审阅小组，不仅仅是人类门）和 4c（1-bot 审阅，不是未审阅）。

**所有执行器子智能体从计划模式开始。** 生成执行器时，指示它首先产生一个计划：它将编写什么脚本、将产生什么图、工件结构将是什么。子智能体仅在计划设定后才执行。这防止智能体不思考就陷入代码。

**智能体定义（必填）。** 在生成任何子智能体之前，编排者必须从 `agents/{role}.md` 读取智能体的定义。每个定义包含：角色描述、读/写规范、方法论参考和提示模板。使用提示模板作为子智能体指令的基础——不要从头编写临时提示。在模板基础上添加阶段特定上下文（物理提示、数据路径、上游工件路径）。参见 `agents/README.md` 了解索引和阶段激活矩阵。

编排者仍可能为未定义角色涵盖的任务生成临时子智能体（例如，一次性数据探索、调试）。但 `agents/README.md` 中列出的每个角色必须使用其定义文件。

**每个阶段的编排循环：**

```
for each phase in [1, 2, 3, 4a, 4b, 4c, 5]:

  1. EXECUTE — read `agents/executor.md`, spawn executor with:
     - The prompt template from the agent definition
     - The physics prompt
     - The phase CLAUDE.md (read from disk, pass in prompt)
     - Paths to upstream artifacts (subagent reads from disk)
     - The experiment log path (subagent appends to it)
     - The conventions directory path (for phases that need it)
     - Instruction to write the phase artifact to disk

  2. REVIEW — read the agent definitions for each reviewer role active
     at this phase (see `agents/README.md` activation matrix). Spawn
     reviewer subagent(s) with:
     - The prompt template from the agent definition
     - Path to the phase artifact just written
     - The review criteria for this phase
     - The conventions directory path
     - Instruction to write review output per the agent's Writes spec

  3. CHECK — read the review findings (short).
     If regression trigger (physics issue from earlier phase):
       → enter Phase Regression protocol (see below).
     If Category A or B issues: spawn a fix agent to address ALL of them,
       then re-review with a fresh reviewer added to the panel.
     If only Category C or no issues: proceed.

  4. COMMIT — commit the phase's work.

  5. HUMAN GATE (after 4b for both measurements and searches):
     Present the draft AN and 10% results to the human. Pause until approved.

  6. ADVANCE — proceed to next phase.
```

**阶段 4 流程（测量和搜索）：**
所有三个子阶段（4a → 4b → 4c）对两种分析类型都是必需的。
- **4a:** 统计分析——系统、预期结果。执行器（统计）→ 笔记撰写者（AN v1 包含所有细节，仅预期结果）→ 排版者（markdown → .tex → 改进排版 → 编译 PDF）。审阅小组阅读编译后的 PDF——没有 PDF 的审阅是流程失败。PDF 编译在审阅前是强制的。
- **4b:** 10% 数据验证。与预期比较。执行器（统计）→ 笔记撰写者（将 AN 数字更新为 10% 数据）→ 排版者（重新编译 .tex + PDF）。人类门审阅编译后的 PDF，不是 markdown。
- **4c:** 完整数据。与 **both** 10% 和预期比较。执行器（统计）→ 笔记撰写者（用完整结果更新 AN）。推荐 PDF 编译；如果 4c 审阅发现 AN 文本问题则要求 PDF 编译。

**系统变化调整大小：** 每个系统变化必须由测量或已发布不确定性驱动。"±50% on the background" 是 A 类问题，除非 50% 就是测量的不确定性。使用背景估计方法的实际不确定性（sideband 拟合不确定性、MC 归一化不确定性、数据驱动闭包）。任意保守膨胀掩盖了分析的真实灵敏度。

**上下文拆分：** 阶段 4b 和阶段 5 是上下文密集型的（AN 写作与统计分析同时进行）。当上下文压力大时，拆分为单独的子智能体调用：一个用于统计分析，另一个用于 AN 写作/渲染。AN 写作子智能体从磁盘读取推理工件。

**反模式：**
- 从阶段 1 直接运行到阶段 5 而没有中间工件
- 编排者自己编写分析脚本
- 使用 LLM 进行格式转换——使用 pandoc，不是智能体
- 当有维护工具时编写 workaround——使用 `pixi add` 而不是
- 太容易接受审阅者 PASS——仲裁者应该自由地 ITERATE
- 生成子智能体时不使用 `model: "opus"`——这会静默降低质量
- 子智能体使用 `cat | sed | head` 而不是 Read 工具读取文件
- **为已定义的角色编写临时提示**——读取 `agents/{role}.md` 并使用其提示模板。临时提示会偏离规范，错过重要检查（例如，绘图验证器红旗），并且无法审计

**编排者不做什么：**
- 读取完整脚本或数据文件（子智能体做这个）
- 调试代码（子智能体做这个）
- 生成图形（子智能体做这个）
- 编写分析正文（子智能体做这个）

**编排者必须做什么：**
- **记录初始提示。** 在任何阶段工作之前，将用户的物理提示（研究问题/分析目标）写入分析根目录的 `prompt.md`。这是第一个行动——提示是分析的基础文档，必须在磁盘上用于审计、子智能体上下文汇编和可重现性。
- **健康监控。** 在生成每个子智能体之前提交。检查长时间运行的子智能体的进度每 ~5 分钟。如果后台/非阻塞子智能体生成可用，对长时间运行的子智能体使用它（阶段 3 处理、阶段 4 系统评估、阶段 5 AN 写作）以实现监控和重新生成。
- 确保审阅质量。不要通过接受弱审阅或匆忙处理问题来节省 token。如果审阅者发现问题，要正确地重新做——不是最小化修补。
- 当任何审阅发现可追溯到早期阶段的物理问题时触发阶段回归。
- **回归检查清单（每次审阅后必填）。** 阅读仲裁者的裁决后，编排者必须独立评估：
  - [ ] 任何没有 3 次记录在案的补救尝试的验证测试失败？
  - [ ] 任何单一系统 > 总不确定性的 80%？
  - [ ] 任何 GoF toy 分布与观察到的 chi2 不一致？
  - [ ] 任何平坦先验门排除 > 50% 的 bin？
  - [ ] 任何作为独立验证呈现的同义反复比较？
  - [ ] 任何看起来视觉相同但应该独立的分布？
  - [ ] 任何与良好测量的参考值偏差 > 30% 的结果（§6.8——触发校准调查）？
  - [ ] 所有来自策略的约束承诺 [D1]-[DN] 都实现了？重新阅读 STRATEGY.md 决策标签。在阶段 1 中承诺但静默替换为替代方法的决策是 A 类问题——即使替代方案是合理的，因为决策从未被正式修改。常见失败：策略承诺已发布的亮度 [D]，执行者反而从数据反算，使拟合循环。
  - [ ] 拟合 chi2 是否完全为零（或在数值精度内）？如果是这样，在接受之前调查方法论是否代数循环。chi2 = 0.000 是一个警报，不是结果。见 §3 阶段 4c"拟合平凡性门"。
  如果任何框被勾选，编排者必须触发回归或重新运行受影响的阶段——即使仲裁者说 PASS。编排者是防止流程失败的最后一道防线。

**子智能体模型选择：** 所有子智能体——执行者、审阅者、仲裁者、修复智能体——必须用 `model: "opus"` 生成。永远不要对任何分析子智能体使用 Sonnet 或 Haiku。这是不容置疑的。

**子智能体文件读取：** 指示所有子智能体使用 Read 工具完整读取文件（无行限制）。永远不要使用 `cat`、`sed`、`head` 或 `tail` 以块形式读取文件——Read 工具处理任意大小的文件并给子智能体完整内容。

---

## 方法论

根据需要阅读 `methodology/` 中的相关章节：

| Topic | File | When |
|-------|------|------|
| Phase definitions | `methodology/03-phases.md` | Before each phase |
| Orchestration | `methodology/03a-orchestration.md` | Orchestrator planning |
| Blinding | `methodology/04-blinding.md` | Phase 4 |
| Artifacts | `methodology/05-artifacts.md` | Writing phase artifacts |
| Analysis note spec | `methodology/analysis-note.md` | Phase 4b (writing AN), Phase 5 |
| Review protocol | `methodology/06-review.md` | Spawning reviewers |
| Tools & paradigms | `methodology/07-tools.md` | Coding phases |
| Coding practices | `methodology/11-coding.md` | Coding phases |
| Downscoping | `methodology/12-downscoping.md` | Hitting limitations |
| Plotting | `methodology/appendix-plotting.md` | All figure-producing phases |
| Checklist | `methodology/appendix-checklist.md` | Review, Phase 5 |

---

## 环境

此分析在 `pixi.toml` 中定义了自己的 pixi 环境。所有脚本必须通过 pixi 运行：

```bash
pixi run py path/to/script.py          # run a script
pixi run py -c "import uproot; ..."     # quick check
pixi shell                              # interactive shell with all deps
```

**永远不要使用裸 `python`、`pip install` 或 `conda`。** 如果需要包，将其添加到 `pixi.toml` 并运行 `pixi install`。永远不要使用系统调用安装包。

---

## 数值常量：永远不要凭记忆

**每个进入分析的数值必须来自可引用的来源。**
PDG 质量、宽度、耦合常数、世界平均值测量、QCD 系数、辐射修正公式——所有都必须从 RAG 语料库、网络（PDG 实时表、HEPData）或引用的论文中获取。

LLM 训练数据不是来源。引用 $M_Z = 91.1876$ GeV？引用其来源。使用 $\alpha_s = 0.1180$？获取并引用。使用 QCD 修正系数 1.405？引用该论文。

**在审阅时，任何未引用的数值常量是 A 类问题。**

参见 `methodology/02-inputs.md` §2.3 了解完整策略。

---

## 工具要求

不可协商。使用这些——不是替代品。

| Task | Use | NOT |
|------|-----|-----|
| ROOT file I/O | `uproot` | PyROOT, ROOT C++ macros |
| Array operations | `awkward-array`, `numpy` | pandas (for HEP event data) |
| Histogramming | `hist`, `boost-histogram` | ROOT TH1, numpy.histogram (for filling) |
| Plotting | `matplotlib` + `mplhep` | ROOT TCanvas, plotly |
| Statistical model | `pyhf` (binned), `zfit` (unbinned) | RooFit, RooStats, custom likelihood code |
| Jet clustering | `fastjet` (Python) | manual clustering |
| Logging | `logging` + `rich` | `print()` — never use bare print |
| Document prep | `pandoc` (>=3.0) + pdflatex | LLM-based markdown→LaTeX conversion |
| Dependency mgmt | `pixi` | pip, conda |

**可选：** `coffea`（`NanoEvents` 用于模式驱动的数组访问，`PackedSelection` 用于剪流管理）当事件结构受益时。

---

## 阶段门

每个阶段必须在下一阶段开始之前在磁盘上产生其**书面工件**。没有例外。

| Phase | Required artifact | Review type |
|-------|-------------------|-------------|
| 1 | `phase1_strategy/outputs/STRATEGY.md` | 4-bot |
| 2 | `phase2_exploration/outputs/EXPLORATION.md` | Self + plot validator |
| 3 | `phase3_selection/outputs/SELECTION.md` | 1-bot |
| 4a | `phase4_inference/4a_expected/outputs/INFERENCE_EXPECTED.md` + `ANALYSIS_NOTE_4a_v1.{md,tex,pdf}` | 4-bot+bib |
| 4b | `phase4_inference/4b_partial/outputs/INFERENCE_PARTIAL.md` + `ANALYSIS_NOTE_4b_v1.{md,tex,pdf}` | 4-bot+bib → human gate |
| 4c | `phase4_inference/4c_observed/outputs/INFERENCE_OBSERVED.md` + `ANALYSIS_NOTE_4c_v1.{md,tex,pdf}` | 1-bot |
| 5 | `phase5_documentation/outputs/ANALYSIS_NOTE_5_v{final}.{md,tex,pdf}` | 5-bot (4 + rendering) |

**在推进前审阅。** 每个工件之后，生成一个审阅者子智能体。自我审阅仅对阶段 2（探索）可接受。所有其他阶段都需要独立审阅者智能体。将发现写入 `phase*/review/{role}/` 使用会话命名的文件。

**实验日志。** 在整个过程中追加到 `experiment_log.md`。阶段结束时空的实验日志是流程失败。

**`all` 任务。** `pixi.toml` 必须有一个 `all` 任务运行完整分析链。添加脚本时更新它。

---

## 审阅协议

参见 `methodology/06-review.md` 了解完整协议。关键规则：

**分类：** **(A) 必须解决**——阻止推进。**(B) 必须在 PASS 前修复**——削弱分析。**(C) 建议**——在提交前应用，无需重新审阅。

仲裁者不能带着未解决的 A 或 B 项目 PASS。

| Phase | Review type |
|-------|-------------|
| 1: Strategy | 4-bot (physics + critical + constructive + arbiter) |
| 2: Exploration | Self-review + plot validator |
| 3: Processing | 1-bot (critical + plot validator) |
| 4a: Expected | 4-bot+bib (AN v1 has citations) |
| 4b: 10% validation | 4-bot+bib (adds BibTeX validator) → human gate |
| 4c: Full data | 1-bot |
| 5: Documentation | 5-bot (4-bot + rendering + BibTeX validator) |

**迭代限制：** 4/5-bot：3 次警告，5 次强烈警告，10 次硬上限。1-bot：2 次警告，3 次后升级。所有子智能体使用 `model: "opus"`。

**验证目标规则（§6.8）：** 任何与良好测量的参考值（PDG、已发布测量）偏差 > 3-sigma 的结果是 **A 类问题**，除非审阅者验证：(1) 偏差的定量解释，(2) 幅度匹配证明（计算/toy/拟合变体），和 (3) 没有更简单的解释（bug、符号错误）。叙述性的"可能原因"列表不满足此规则。适用于阶段 4a–5。

---

## 阶段回归

当阶段 N 的审阅者发现可追溯到阶段 M < N 的**物理问题**时，这触发回归。参见 `methodology/06-review.md` §6.7 了解完整协议。

**回归触发：** 生成调查者追踪影响 → `REGRESSION_TICKET.md` → 修复起源阶段 → 重新运行受影响的 downstream → 恢复审阅。

**具体触发器（不能被合理化）：**
- 可观测量或 MVA 输入上的数据/MC 不一致
- 闭包测试失败（p < 0.05）
- 没有成功补救的压力测试失败（需要 3+ 次尝试）
- 工作点不稳定
- 无法解释的主要系统（单一源 > 总量的 80%）
- 结果 > 良好测量参考值的 3-sigma（§6.8）
- GoF toy 分布与观察到的 chi2 不一致（在 95% 区间外）
-  wholesale bin 排除（> 50% 的 bin 被平坦先验门或类似标准排除）
- 两个应该独立的分布看起来视觉相同

**不是回归（本地修复）：** 轴标签、caption、当前阶段代码 bug → 正常的 A 类修复和重新审阅循环。

**仲裁者驳回规则：** 仲裁者不能将审阅者发现 Dismiss 为"超出范围"，如果修复需要约 1 小时的智能体时间。用不同参数重新运行阶段 4 脚本不是超出范围。当多个发现需要上游重新处理时，将它们批处理到单个回归迭代中。参见 `methodology/06-review.md` §6.5.1。

---

## 人类门协议

阶段 4b 审阅 PASS 后，向人类呈现**编译的 PDF**（不是 markdown）以及 unblinding 清单。在获得明确的人类批准之前，不要进入阶段 4c。

人类可能回复：
- **APPROVE** — 进入阶段 4c
- **ITERATE** — 修复 4b 范围内的特定问题，重新审阅，重新呈现
- **REGRESS(N)** — 基本问题追溯到阶段 N（见 `methodology/06-review.md` §6.6 了解完整的非破坏性回归协议）
- **PAUSE** — 等待外部输入

**关于 REGRESS：** 生成调查者评估级联范围。非破坏性地修复起源阶段（新工件版本，不是覆盖）。重新评估每个下游阶段。回归后，笔记撰写者必须产生一个新的 AN 版本，讲述连贯的物理故事——正文反映当前分析，变更日志记录什么改变了。向人类重新呈现更新的 PDF。

参见 `methodology/06-review.md` §6.6 了解完整协议。

---

## 编码规则

- **列式分析。** 数组，不是事件循环。选择是布尔掩码。
- **在切片上原型。** 首先 ~1000 个事件，仅在生产时处理完整数据。
- **没有裸 `print()`。** 使用 `logging` + `rich`。Ruff T201 强制执行此操作。
- **常规提交。** `<type>(phase): <description>`。
- **脚本作为 pixi 任务。** 每个脚本在 `pixi.toml` 中获得一个命名任务。`all` 任务运行完整链。
- **KISS / YAGNI。** 没有 CLI、配置系统或插件架构。编写脚本。

标准日志设置：
```python
import logging
from rich.logging import RichHandler

logging.basicConfig(
    level=logging.INFO,
    format="%(message)s",
    handlers=[RichHandler(rich_tracebacks=True)],
)
log = logging.getLogger(__name__)
```

参见 `methodology/11-coding.md` 了解完整编码实践。

---

## 扩展规则

**在运行全规模之前始终估算。** 检查输入大小、时间采样 1000 事件切片、外推。

| 估算时间 | 行动 |
|---|---|
| < 2 min | 单核本地——直接运行 |
| 2–15 min | `ProcessPoolExecutor` 或等价多核 |
| > 15 min | SLURM: `sbatch --wait` (single) 或 `--array` (per-file) |

---

## 绘图规则

参见 `methodology/appendix-plotting.md` 了解完整绘图标准。要点：

- **Style:** `import mplhep as mh; mh.style.use("CMS")` (CMS style 是默认的 mplhep 预设——干净、广泛使用)
- **实验标签：** 每个图上都有（强制）。对于开放/归档数据：
  - Data: `mh.label.exp_label(exp="<EXPERIMENT>", data=True, llabel="Open Data", rlabel=r"$\sqrt{s} = X$ GeV", loc=0)`
  - MC: `mh.label.exp_label(exp="<EXPERIMENT>", data=True, llabel="Open Simulation", rlabel=r"$\sqrt{s} = X$ GeV", loc=0)`
  - 仅在主面板上——永远不在比值面板上。
- **图形大小：** 所有单面板和比值图都是 `figsize=(10, 10)`。
- **没有 matplotlib grid 图。** 生成单独的 `(10, 10)` 图形并在 AN 中用 LaTeX 子图组合。例外：比值图和紧耦合共享轴的面板（`sharex=True`、`hspace=0`）。
- **比值图间距：** `fig.subplots_adjust(hspace=0)` 是不容置疑的。主面板和比值面板之间任何可见间隙都是 A 类问题。
- **AN 渲染：** 单面板图形以 `0.45\linewidth` 渲染（默认）。在 LaTeX 中组合的多面板图形以 `\linewidth` 渲染。
- **没有标题。** 永远不 `ax.set_title()`。Caption 在分析备忘录中。
- **没有绝对字体大小。** CMS 样式表设置大小。Legend 使用 `'x-small'`。
- **保存为 PDF + PNG。** `bbox_inches="tight"`、`dpi=200`、`transparent=True`。保存后关闭。
- **工件中的图形：** `![Detailed caption](figures/name.pdf)`。
- **提交前自 lint。** 运行 `pixi run lint-plots` 以在审阅前捕获 A 类违规。见执行者智能体提示了解检查清单。

---

## 约定

在三个强制检查点阅读 `conventions/` 中的适用文件：

1. **阶段 1（策略）：** 在编写系统计划之前阅读所有适用约定。用"将实施"或"不适用因为 [原因]"枚举每个要求的源。
2. **阶段 4a（推理）：** 在最终确定系统之前重新阅读约定。产生完整性表，将源与约定和参考分析进行比较。
3. **阶段 5（文档）：** 最终约定检查——验证分析备忘录中存在所有要求的内容。

如果约定要求你计划省略的内容，明确证明。

**哪些约定适用：**

| Analysis technique | Read these files |
|--------------------|-----------------|
| Unfolded measurement (IBU, SVD, TUnfold, OmniFold, bin-by-bin) | `conventions/unfolding.md` |
| Extraction measurement (double-tag, ratio, branching fraction, counting) | `conventions/extraction.md` |
| Search / limit-setting | `conventions/search.md` |

如果不确定，阶段 1 中的技术选择决定适用哪个文件。阅读每个候选文件的"何时适用"部分以确认。忽略 `conventions/TEMPLATE.md`——它是规范开发人员创建新约定文件的骨架。

---

## 分析备忘录格式

**黄金标准：** 从未见过该分析的物理学家应该能够仅从 AN 重现每个数字。如果他们需要阅读代码，AN 有缺口。目标 50-100 页；少于 30 页是 A 类问题。

分析备忘录（`ANALYSIS_NOTE.md`）必须是 **pandoc 兼容的 markdown**：

- **LaTeX 数学：** `$...$` 行内，`$$...$$` 显示。写 `$\alpha_s$`，不是 `alpha_s`。
  **永远不要将 `$\pm$`、`$<$`、`$>$`、`$-$`、`$\sim$` 用作独立数学符号**——使用 Unicode `±`、`<`、`>`、`−`、`~` 代替。这些会破坏 pandoc-crossref 和/或 tectonic 编译。
  永远不要在 caption 或标题中使用 `\mathrm{}`（使用普通下标）。
  永远不要在 `$...$` 数学分隔符内放置 `@ref` 交叉引用。
- **图形：** `![Caption text](figures/name.pdf)` — pandoc 转换为 `\includegraphics`。
  Caption 必须 2-5 句：`<Plot name>. <Full description.>` 任何少于两句的是 A 类问题。
- **没有原始 HTML。** 仅 pandoc markdown。
- **表格：** 管道表（`| col1 | col2 |`）。保持列窄以避免溢出。用 `build-pdf` 测试。
- **交叉引用：** pandoc-crossref 语法—— `{#fig:label}`、`@fig:label`。
  句首：`Figure @fig:name`。每个图形必须有标签。永远不要使用 `[-@fig:...]`。
- **引用：** `[@key]` 带 `references.bib` BibTeX 文件。`build-pdf` 使用 `--citeproc`。
  **BibTeX 标题必须使用纯文本，不是 LaTeX 数学。** 写
  `title = "The O(alpha-s-cubed) corrections to sigma-tot"` 而不是
  `title = "{The $O(\alpha_s^3)$ corrections to $\sigma_{\mathrm{tot}}$}"`。
  Citeproc 双转义标题字段中的数学，产生无法编译的 LaTeX。标题中数学使用纯文本近似。

必需 AN 章节——参见 `methodology/analysis-note.md` 了解包括深度校准和完整性测试的完整规范。

---

## 可行性评估

当分析遇到限制时，不要静默 downscope。参见 `methodology/12-downscoping.md` 了解完整评估协议。

---

## 参考分析

在阶段 1 期间填写。策略必须识别 2-3 个已发布的参考分析并列出其系统程序表。此表是对阶段 4 和阶段 5 审阅的约束输入。

---

## Pixi 参考

`pixi.toml` 的常见模式和陷阱：

```toml
# === Structure ===
[workspace]
name = "my-analysis"
channels = ["conda-forge"]
platforms = ["linux-64"]

# Conda packages (compiled, from conda-forge)
[dependencies]
python = ">=3.11"
pandoc = ">=3.0"

# Python packages (from PyPI)
[pypi-dependencies]
uproot = ">=5.0"
numpy = ">=1.24"

# Named tasks
[tasks]
py = "python"
select = "python phase3_selection/src/apply_selection.py"
all = "python phase3_selection/src/apply_selection.py && ..."
```

**常见陷阱：**
- PyPI 包放在 `[pypi-dependencies]`，不是 `[dependencies]`。
- 编辑 `pixi.toml` 后，运行 `pixi install` 更新环境。
- 任务值是 shell 命令字符串。用 `&&` 链接顺序执行。
- `py` 任务（`py = "python"`）让你运行任意脚本。

---

## Git

此分析有自己的 git 仓库（由脚手架初始化）。在此目录中提交工作。不要修改此目录外的文件——规范仓库是单独的。
