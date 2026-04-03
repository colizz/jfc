# 阶段 5：文档

> 有关完整 AN 规范，请阅读 `methodology/analysis-note.md`。
> 有关阶段要求，请阅读 `methodology/03-phases.md` → "Phase 5"。
> 有关图形标准，请阅读 `methodology/appendix-plotting.md`。
> 有关审阅检查清单，请阅读 `methodology/appendix-checklist.md`。

你正在为一个 **{{analysis_type}}** 分析制作最终分析备忘录。

## 阶段 5 有三个独立的子任务

这些应该由**独立子智能体**顺序处理：

### 子任务 1：图形（代码编写子智能体）

生成阶段 2-4 中尚未产生的任何 AN 特定图形。
读取 data/MC 文件，编写绘图脚本，保存到
`phase5_documentation/outputs/figures/`。还符号链接现有阶段图形：

```bash
ln -sf ../../../phase2_exploration/outputs/figures/*.pdf phase5_documentation/outputs/figures/
ln -sf ../../../phase3_selection/outputs/figures/*.pdf phase5_documentation/outputs/figures/
ln -sf ../../../phase4_inference/4a_expected/outputs/figures/*.pdf phase5_documentation/outputs/figures/
ln -sf ../../../phase4_inference/4b_partial/outputs/figures/*.pdf phase5_documentation/outputs/figures/
ln -sf ../../../phase4_inference/4c_observed/outputs/figures/*.pdf phase5_documentation/outputs/figures/
```

AN 通常需要 ~30+ 张图。阶段 2-4 产生一些，但 AN 通常需要额外的逐变量分布图、逐剪前后比较和逐系统影响图。

**图形路径验证（强制）。** 聚合图形后，运行：
```bash
# Verify every figure reference in the AN resolves to a file
grep -oP 'figures/[^)]+\.pdf' outputs/ANALYSIS_NOTE_5_v*.md | sort -u | while read f; do
  [ -f "outputs/$f" ] || echo "MISSING: $f"
done
```
任何缺失的图形是 A 类问题。在继续 AN 写作子智能体之前修复。

### 子任务 2：AN 润色（正文写作子智能体）

完整的 AN 已从阶段 4a 存在（用 4b/4c 中的观测结果更新）。**此子智能体不从头重写 AN。** 它阅读：
- 现有的 `ANALYSIS_NOTE_4c_v*.md`（阶段 4c 的最新版本）
- 所有阶段工件（STRATEGY.md、EXPLORATION.md、SELECTION.md、INFERENCE_EXPECTED.md、INFERENCE_OBSERVED.md）
- 图形目录（验证图形引用）
- 约定文件（完整性检查）
- 实验日志

并通过润色现有 AN 生成 `outputs/ANALYSIS_NOTE_5_v1.md`。

**此子智能体不读取数据文件或编写代码。** 其任务：
- 对照 `methodology/appendix-checklist.md` 中的检查清单审查现有 AN 的完整性
- 为阶段 5 生成的图形添加任何缺失的图形引用
- 确保所有诊断图（MVA、逐剪、逐系统、拟合诊断、交叉检查）在相关章节中被引用
- 润色正文质量——修复不清楚的段落，确保自然流畅，验证每个章节有充分的原文
- 验证完整性测试： unfamiliar with the analysis 的物理学家能够仅从 AN 重现每个数字

**黄金标准：** 从未见过该分析的物理学家应该能够仅从 AN 重现每个数字。渲染页数少于 30 是 A 类问题。

**解释质量标准（笔记撰写者强制自检）：**

1. **方程计数。** 每个分析必须包含定义以下内容的方程：可观测量（测量什么）、修正/展开程序（原始数据如何变成物理结果）、系统评估公式（如何计算不确定性）、拟合/提取模型（如何确定参数）。最少 4 个方程。零方程的 AN 是 A 类问题——这意味着读者无法独立验证数学。

2. **解释段落。** 每个结果表、关键图或系统评估后，包含 2-3 句解释数字的物理意义。不要只是报告——要解释。结果与参考一致吗？符合预期还是令人惊讶？这告诉我们什么？没有物理解释的系统值表是电子表格，不是物理分析。

3. **验证汇总表。** 包含一个部分（或附录），列出执行的每个验证测试、其结果（chi2/ndf、p 值、PASS/FAIL）及其证明。这是读者信任分析的证据。格式：
   ```
   | Test | Phase | chi2/ndf | p-value | Verdict | What it validates |
   ```

4. **分辨率陈述。** 最终结果后，明确说明测量能检测到什么偏差。例如："总不确定性 3.8% → 能在 2-sigma 显著性下区分差异超过 ~8% 的预测。"没有分辨率陈述的测量让读者无法判断其物理影响。

5. **与已发布结果的比较图。** 至少一张图必须在同一轴上叠加测量值与参考分析的已发布值，并带 chi2 或 pull 注释。这张图是核心物理结果——它显示测量为现有知识增加了什么。如果没有精确可观测量的已发布测量，与最接近的可用已发布结果比较并解释差异。

6. **图形滚动测试。** 不读任何文本，在 AN 中滚动图形序列。能遵循完整的物理故事吗？序列应涵盖：
   - 数据质量/样本表征（阶段 2 图形）
   - 事件选择/剪分布（阶段 3 图形）
   - 修正/响应/闭包（阶段 3-4 图形）
   - 系统影响（阶段 4 图形）
   - 带不确定性带的结果（阶段 4 图形）
   - 与已发布结果的比较（阶段 4-5 图形）
   如果任何步骤没有图，添加一个或注明缺口。如果图形序列从"选择"跳到"结果"而中间没有修正或验证图形，AN 缺少关键视觉。

7. **系统分解图。** 验证系统不确定性章节包含视觉分解（瀑布、条形图或堆叠条）显示每个源对总量的贡献。单独的汇总表是不够的——视觉使相对幅度立即明显。

**数字一致性门（PDF 编译前强制）。** 笔记撰写者（或排版者）必须验证 AN 正文和表中的所有数值与 `results/*.json` 中最新的机器可读输出匹配。具体来说：
- 表中每个系统不确定性值必须与 JSON 匹配
- 摘要和摘要中的中心值必须与 JSON 匹配
- 事件计数、选择效率和派生量必须与推理工件匹配
任何 > 1% 相对差异是 A 类问题。此门存在是因为早期迭代的陈旧数字已传播到最终 AN——人类门捕获了通过所有智能体审阅的 9.3% vs 1.7% 差异。

**无本地文件系统路径。** AN 不得包含集群路径、绝对文件系统路径或特定机器的位置（例如 `/n/holystore01/LABS/.../ALEPH/`）。这些对读者毫无意义并暴露基础设施细节。替换为通用描述（"ALEPH 开放数据存档"）或完全省略。数据路径属于实验日志和 `.analysis_config`，不属于 AN。

**附录编号。** 补充材料（逐期稳定性细节、效率比估算、限制索引、设计决策表）应使用附录式标题，而不是主章节编号的延续。在 markdown 中，在注释 `<!-- Appendices -->` 后放置这些，排版者智能体将它们转换为 `\appendix` 章节（附录 A、B、C、...）。

**无空章节规则。** 每个章节标题（`##`、`###`）在任何图或表之前必须有至少一段（最少 2-3 句）正文。裸标题后直接跟图形引用在渲染的 PDF 中产生空外观的章节，是 A 类问题。

**自动内容门（排版前强制）。** 在 markdown 源上运行这些检查。全部通过后才能进入子任务 3：

```bash
MD=$(ls -t outputs/ANALYSIS_NOTE_5_v*.md | head -1)
FAIL=0
# 1. No $\pm$ standalone math (causes visible dollar signs in PDF)
if grep -Pn '\$\\pm\$|\$<\$|\$>\$|\$\\sim\$' "$MD"; then
  echo "FAIL: Use Unicode ±/</>/~ not standalone \$math\$"; FAIL=1
fi
# 2. Luminosity stated somewhere in the note
if ! grep -qi 'luminosity\|pb.*-1\|fb.*-1\|nb.*-1' "$MD"; then
  echo "FAIL: No luminosity found in AN"; FAIL=1
fi
# 3. Reference count >= 15
REFS=$(grep -oP '\[@[^\]]+\]' "$MD" | sort -u | wc -l)
echo "Unique citation keys: $REFS"
[ "$REFS" -lt 15 ] && echo "FAIL: Fewer than 15 unique references (Category A)" && FAIL=1
# 4. No local filesystem paths in body text
if grep -Pn '/n/home|/n/holy|/tmp/|/scratch/' "$MD"; then
  echo "FAIL: Local filesystem paths found in AN"; FAIL=1
fi
# 5. No internal phase labels in body (after Change Log)
BODY=$(sed -n '/^# Introduction/,$ p' "$MD")
if echo "$BODY" | grep -Pn '\(4[abc]\)|Phase [1-5][^.]' | head -5; then
  echo "WARN: Internal phase labels found in body text — review and remove"
fi
# 6. Configuration label consistency
PRIMARY=$(echo "$BODY" | grep -oi 'primary.*kappa\|primary.*working.point\|primary.*configuration' | sort -u)
echo "Primary configuration labels found: $PRIMARY"
echo "Verify these are consistent throughout."
[ "$FAIL" -eq 0 ] && echo "ALL CONTENT GATES PASSED" || echo "FIX FAILURES BEFORE TYPESETTING"
```

**从计划模式开始。** 在编写任何正文更改之前，产生一个计划：当前 AN 中存在哪些缺口、哪些图需要添加引用、哪些章节需要正文改进。计划设定后执行。

**图形组合注释（强制）。** 引用相关图形组时，注释分组以便排版者无需重新发现关系即可合并：

```markdown
<!-- COMPOSE: 2x3 grid -->
![Multiplicity...](figures/datamc_nch.pdf){#fig:datamc-a}
![Energy...](figures/datamc_evis.pdf){#fig:datamc-b}
...
```

对网格使用 `<!-- COMPOSE: NxM grid -->`，对 pairs（标称 + 不确定性）使用 `<!-- COMPOSE: side-by-side -->`，对行使用 `<!-- COMPOSE: 1xN row -->`，对独立 money 图使用 `<!-- FLAGSHIP -->`。你有物理上下文来决定什么应该组合在一起——这是物理分组决策，不是排版决策。见 `methodology/03-phases.md` → Phase 5 "Figure composition annotations" 了解完整规范。

### 子任务 3：排版（LaTeX 专家子智能体）

**此子智能体在 AN 写作子智能体之后运行。** 生成排版者智能体（阅读 `agents/typesetter.md` 了解完整提示）。提供带阶段时间戳的文件名（例如 `ANALYSIS_NOTE_5_v1.md`）。

**传递给排版者的阶段 5 特定上下文：**
- 图形路径：`phase5_documentation/outputs/`（子任务 1 符号链接了所有阶段图形到这里）
- 目标：通过组合减少 30-50% 的图形数量。65 页 AN 与 35 张独立图形应该变成 ~45-50 页与 ~15-20 张组合图加少数独立旗舰图。
- 旗舰图形（来自阶段 1 战略）获得全页处理。
- 如果排版 PDF 的独立图形多于组合图，组合不够激进。
- **首先阅读笔记撰写者组合注释。** 在 markdown 源中搜索 `<!-- COMPOSE: ... -->` 和 `<!-- FLAGSHIP -->` 注释。这些告诉你合并哪些图形以及如何合并。将每个注释组转换为带有 `\hspace{0.01-0.02\linewidth}` 间隙的单一 `\begin{figure}` 环境中的并排 `\includegraphics` 调用。不要使用 `\subfloat`——使用带统一 caption 包含 (a)/(b)/(c) 标签的 `\includegraphics` + `\hspace` 模式。这是你的主要分组输入——下面的合并扫描是安全网，用于笔记撰写者遗漏的任何内容。
- **强制合并扫描（安全网）。** 处理注释后，扫描剩余未分组的图形并识别：
  **(a)** 3+ 个连续图形共享相同轴/布局且仅在标签或参数上不同（例如，逐角度范围 EEC 光谱、逐变量数据/MC、逐系统移动）。
  **(b)** 标称 + 不确定性对——任何 2D 图（迁移、响应、修正、效率）立即跟随其不确定性或相对不确定性图。这些共享相同的 binning 轴，必须作为 (a)/(b) 面板并排放置在单个 `figure` 环境中。寻找文件名或 caption 中包含"uncertainty"、"error"、"sigma"、"stat_unc"、"rel_unc"的内容。将任一模式保留为独立图形是 A 类问题。
- **不确定性理智门。** 审阅渲染图形时，标记任何误差线明显大于信号或跨越整个 y 轴范围的图形。这通常表示派生量上缺少显式 `yerr`。这样的图形是 A 类问题——在继续之前将它们返回给图形子智能体更正。
- **迭代直到看起来正确。** 排版者必须编译 PDF、阅读它并修复任何视觉问题——然后重新编译和重新阅读。重复直到输出通过视觉检查（最多 3 次迭代）。单次编译和发货是不可接受的。检查：组合面板大小一致、无溢出、文本在渲染大小下可读、分页合理。

**验证（排版者完成后）：**
- 所有图形渲染（无破碎占位符）
- 无内容溢出页面边界
- 交叉引用解析（无"??"）—— `grep '??' ANALYSIS_NOTE.log` = 0
- 引用解析（无"[?]"）
- **TOC 页码与实际 PDF 匹配**——抽查第一个附录条目和正文中的两个章节与渲染 PDF 页码对比
- 页数在 50-100 范围内
- 图形 caption >= 2 句
- 表格适合边距
- 无重复表头
- 正文无本地文件系统路径
- 摘要在 TOC 之前，不编号
- 引用章节不编号
- 附录章节使用字母编号（A、B、C）
- **.tex 中无 `\subfloat`**——使用 `\includegraphics` 组合
- 组合图形多于独立图形（不包括旗舰）
- 无 3+ 个同类型连续独立图形
- 无误差线明显大于信号的图形（yerr 理智）
- **无带可见美元符号的 `$\pm$`**——在 .tex 中 grep `\$\pm\$`
- **所有组合图形保留两个原始标签**——每个合并图形的 `\label{fig:...}` 出现在 .tex 中（作为 `\phantomsection\label`）
- **标题正确渲染数学**——检查第 1 页是否有字面 "sqrt(s)" 或带可见美元符号的 "$\sqrt{s}$"
- **变更日志 ≤ 1 页**——如果更长，压缩或移到附录
- **参考文献中 >= 15 个唯一引用**

## 输出工件

- `outputs/ANALYSIS_NOTE_5_v1.md` — pandoc 兼容的 markdown（来自子任务 2）
- `outputs/ANALYSIS_NOTE_5_v1.tex` — 排版 LaTeX（来自子任务 3）
- `outputs/ANALYSIS_NOTE_5_v1.pdf` — 最终编译 PDF（来自子任务 3）

## 方法论参考

- AN 规范：`methodology/analysis-note.md`
- 审阅协议：`methodology/06-review.md` → §6.2 (5-bot), §6.4
- 绘图/caption：`methodology/appendix-plotting.md`
- 检查清单：`methodology/appendix-checklist.md`

## 审阅前门

提交审阅前，这些必须成功：
1. `pixi run all` — 完整分析链从头重现
2. PDF 编译所有图形渲染（排版者智能体作为子任务 3 的一部分处理）

任一失败，在请求审阅前修复。

## 分析备忘录结构

AN 必须是**pandoc 兼容的 markdown**（见 root CLAUDE.md 了解语法）。
见 `methodology/analysis-note.md` 了解包括所有 12 个必需章节、深度校准、完整性测试和参考要求。

**交叉引用和引用（快速参考）：**
- 图形：`![Caption](figures/name.pdf){#fig:name}` → `@fig:name`
- 句首：`Figure @fig:name`。永远不 `[-@fig:...]`。
- 引用：`[@key]` 带 `references.bib`。BibTeX 必须包含 `doi`、`url`、`eprint` 字段。使用 `unsrt` 风格。使用 `get_paper` 获取元数据。
- 表格：`{#tbl:name}` / `@tbl:name`。方程：`{#eq:name}` / `@eq:name`。

## 关键要求

- **AN 是完整记录——不是执行摘要。** 重现分析所需的每个细节必须存在。
- **深度校准。** ~50-100 渲染页。少于 30 = A 类问题。经验法则：每个剪需要分布图、每个系统需要影响图、每个交叉检查需要比较图。
- **逐系统子章节。** 每个源获得自己的子章节，用运行正文撰写：物理起源、评估方法、数值影响和解释。不要使用粗体标签段落标题（"**Origin:**"、"**Method:**"）——写自然的正文，像分析备忘录一样阅读，而不是表格。
- **图形 caption。** 遵循 `<Plot name>. <2-5 句描述。>` 任何少于两句是 A 类问题。
- **表格格式。** 无等宽溢出。短标签、一致数值精度。用 `build-pdf` 测试。
- **派生量可行性。** 不要引用与良好测量值有 >3-sigma pull 的结果而没有定量解释（§6.8）。在适当时候记录为"无法可靠提取"。
- **完整性测试。** 不熟悉该分析的物理学家可以仅从 AN 重现每个数字。
- **机器可读结果。** 带光谱、不确定性和协方差矩阵的 CSV/JSON 的 `results/` 目录。

## 审阅

**5-bot 审阅** — 参见 `methodology/06-review.md` 了解协议。
渲染审阅者检查**排版 PDF**（来自子任务 3），不是原始 pandoc 输出。
将发现写入 `review/{role}/` 使用会话命名的文件
（见 `methodology/appendix-sessions.md` 了解命名约定）。
