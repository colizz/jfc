# 阶段 4：推理

> 有关完整要求，请阅读 `methodology/03-phases.md` → "Phase 4"。
> 有关图形标准，请阅读 `methodology/appendix-plotting.md`。
> 有关盲化协议，请阅读 `methodology/04-blinding.md`。

你正在为一个 **{{analysis_type}}** 分析构建统计模型并计算结果。

**从计划模式开始。** 在编写任何代码之前，产生一个计划：将要评估什么系统、将要运行什么验证检查、工件结构将是什么。计划设定后执行。

## 输出工件和流程

**测量和搜索都遵循相同的 4a → 4b → 4c 结构：**
- **4a：** 统计分析——系统、预期结果。执行器（统计）→ 笔记撰写者（带预期结果的 AN v1）→ 排版者（编译）。审阅包括 BibTeX 验证。
- **4b：** 10% 数据验证。与预期比较。执行器（统计）→ 笔记撰写者（用 10% 结果更新 AN）→ 排版者（编译用于人类门）。审阅包括 BibTeX 验证。审阅后人类门。
- **4c：** 完整数据。与 10% 和预期比较。执行器（统计）→ 笔记撰写者（用完整结果更新 AN）。

**笔记撰写者图形组合注释。** 当笔记撰写者引用相关图形组（逐变量数据/MC、逐系统移动、标称 + 不确定性对）时，它必须在 markdown 中用 `<!-- COMPOSE: NxM grid -->`、`<!-- COMPOSE: side-by-side -->` 或 `<!-- FLAGSHIP -->` 注释标记分组。这些注释告诉排版者要合并什么，跨 AN 版本持久化，并节省排版者在每次编译时重新发现分组的工作。见 `methodology/03-phases.md` → Phase 5 "Figure composition annotations"。

**在 4a/4b/4c 排版。** 生成排版者智能体（阅读 `agents/typesetter.md` 了解完整提示）。排版者处理整个管道：pandoc → postprocess_tex.py → 阅读组合注释 → 图形组合 → 编译 → 验证。提供带阶段时间戳的文件名（例如 `ANALYSIS_NOTE_4a_v1.md`）。4a/4b/4c PDF 是审阅输入——它们必须满足与最终阶段 5 PDF 相同的格式标准。

| 子阶段 | 工件 | 审阅 |
|-----------|----------|--------|
| 4a | `outputs/INFERENCE_EXPECTED.md` + `outputs/ANALYSIS_NOTE_4a_v1.{md,tex,pdf}` | 4-bot+bib |
| 4b | `outputs/INFERENCE_PARTIAL.md` + `outputs/ANALYSIS_NOTE_4b_v1.{md,tex,pdf}` | 4-bot+bib → 人类门 |
| 4c | `outputs/INFERENCE_OBSERVED.md` + `outputs/ANALYSIS_NOTE_4c_v1.{md,tex,pdf}` | 1-bot |

## 物理正确性门（审阅前强制自检）

这些检查提升方法论规范中的关键规则。它们在审阅中是 A 类问题——提交前验证。

1. **完整协方差 chi2。** 工件和 AN 中的每个 chi2 值使用完整协方差矩阵（不仅仅是仅对角线）。如果协方差矩阵可用，将 chi2(full) 报告为主要指标。见 `methodology/analysis-note.md` → 统计方法标准。

2. **系统变化调整大小。** 每个系统变化由测量或已发布不确定性证明。没有记录动机的情况下不任意"±50%"变化。见 `methodology/03-phases.md` → 系统变化调整大小。

3. **提取方法层次。** 如果校正差分分布及其协方差矩阵可用，微分拟合是主要提取方法。均值提取是交叉检查。见 `methodology/03-phases.md` → 提取方法层次。

4. **独立闭包。** 闭包测试使用统计上独立于用于派生修正的样本。自我一致闭包（相同样本）是代数检查，不是验证。见 `conventions/extraction.md` → 要求的验证检查。

5. **逐系统影响图。** 每个系统源有一张图显示它如何逐 bin 移动结果。单独的汇总表是不够的。见 `methodology/analysis-note.md` → 系统不确定性。

6. **分辨率陈述。** 每个结果后，说明测量在 2-sigma 下能检测到什么偏差。"总不确定性 3.8% → 能在 2σ 下区分差异 ~8% 的预测。"见 `methodology/analysis-note.md` → 解释质量标准。

## 人类门（阶段 4b 审阅后）

阶段 4b 审阅小组返回 PASS 后，向人类呈现**编译的 PDF**和 unblinding 清单。在获得明确的人类批准之前，不要进入 4c。

人类可以：
- **APPROVE** — 进入 4c（完整数据）
- **ITERATE** — 在 4b 范围内修复问题，重新审阅，重新呈现
- **REGRESS(N)** — 基本问题追溯到阶段 N；遵循 `methodology/06-review.md` §6.6 中的非破坏性回归协议
- **PAUSE** — 等待外部输入

关于回归：调查者评估级联范围，执行者创建新工件版本（不覆盖），下游阶段重新评估，笔记撰写者产生具有连贯叙事的新 AN 版本。向人类重新呈现更新的 PDF。

## 方法论参考

- 阶段要求：`methodology/03-phases.md` → Phase 4
- 技术特定要求：`methodology/03-phases.md` → Phase 4 子阶段描述
- 盲化：`methodology/04-blinding.md`
- 审阅协议：`methodology/06-review.md` → §6.2 (4-bot / 1-bot), §6.4
- 拟合优度：`methodology/03-phases.md` → Phase 4 GoF 要求
- 绘图：`methodology/appendix-plotting.md`

## RAG 查询（必填）

查询实验语料库：
1. 参考分析中使用的系统评估方法
2. 用于比较的已发布测量（使用 `compare_measurements` 进行跨实验结果）
3. 可观测量的理论预测或 MC 生成器比较

在工件中引用来源。

## 适用约定

{{conventions_files}}

在最终确定系统之前重新阅读这些。

## 关键要求

这些是阶段 4 的关键项目。参见 `methodology/03-phases.md` → Phase 4 了解完整详情。

- **系统完整性表。** 将实现的源与阶段 1 的参考分析和适用的 `conventions/` 文件进行比较（见 root CLAUDE.md → Conventions 了解适用哪些文件）。格式：`| Source | Conventions | Ref 1 | Ref 2 | This | Status |`。任何没有理由的缺失源是阻塞物。特别是，阶段 1 约定枚举中列为"将实施"的任何源在此缺失是 A 类问题（推进前必须解决）。
- **统计模型构建。** 构建带所有样本的 binned 似然、Asimov 数据（仅背景或标称假设下生成的伪数据）以及作为 nuisance 参数（NP——编码拟合中系统不确定性的参数）的系统项。验证：NP pull 小、拟合收敛、结果物理上合理。
- **拟合验证。** 信号注入测试（搜索）或闭包测试（测量）确认模型恢复已知输入。
- **拟合优度。** 同时报告 **both** chi2/ndf（快速评估）**和**使用饱和模型 GoF 统计量的 toy-based p 值（饱和模型将每个 bin 视为独立参数——pyhf/HistFactory 中的标准参考）。对于没有 binned 拟合的纯计数提取，使用跨 bin 或子周期的 chi2。chi2/ndf ~ 1 是好的；>>1 表示建模错误；<<1 表示高估不确定性。
- **仅在 Asimov/MC 上的预期结果。** 阶段 4a 结果必须来自伪数据——永远不是真实数据。
- **MC 覆盖必须匹配数据。** 不要为缺乏相应 MC 模拟的数据采集时期派生 MC 相关的量（效率、修正、比例因子）。如果 MC 仅覆盖一个时期，要么将测量限制在该时期，要么用证据证明 MC 适用于其他时期。静默地将 MC 派生的修正外推到未覆盖的时期会低估不确定性。

  **一般原则：** 当任何 MC 派生的量应用于超出其派生条件（不同时期、不同探测器配置、不同运动学区域）时，结果的不确定性必须反映外推。当所有点携带相同不确定性而 MC 覆盖不同时，逐子集一致性图是红旗。
- **协方差矩阵（测量）。** 完整 bin 到 bin 协方差（统计 + 每个系统 + 总计）在工件中和作为机器可读文件。
- **理论比较（测量）。** 使用完整协方差与至少一个理论预测或 MC 生成器比较。如果不可用，证明并与已发布测量比较。

**对于提取测量：** 阅读 `conventions/extraction.md` 了解额外要求的检查（独立闭包测试、参数敏感性表、工作点稳定性、逐子期一致性、10% 诊断灵敏度）。这些是约定文件中定义的技术特定要求——不要跳过它们。

## COMMITMENTS.md（强制跟踪工件）

在阶段 4a 开始时，阅读 `COMMITMENTS.md`（阶段 1 完成时创建）。更新每行状态：
- `[x]` — 已解决（带阶段和简要描述）
- `[D]` — 正式 downscope（带记录的理由——"未尝试"不是理由）
- `[ ]` — 尚未处理

阶段 5 时任何剩余的 `[ ]` 是 A 类问题。这防止阶段 1 承诺被静默丢弃。见 `methodology/03-phases.md` 了解完整规范。

## 系统实施自检（提交前强制）

对于每个系统变化，验证并记录在工件中：
1. 变化的量实际改变（打印标称 vs 变化值）
2. 影响在至少一些 bin 中非零
3. 影响有预期的符号/方向
4. 评估水平一致（生成 vs 重建——不要混用）
5. 变化通过链传播，而不是作为平坦 % 借用

见 `methodology/03-phases.md` → Phase 4a 了解完整规范。

## 闭包测试警报带（强制）

这些适用于阶段 4a（与阶段 3 相同）：
- chi2/ndf < 0.1 → A 类（可疑）
- chi2/ndf > 3 或 pull > 5-sigma → A 类（失败）
- JSON 中 `passes: false` 但文本声称可接受 → A 类

见 `methodology/03-phases.md` 了解完整规范。

## 数字一致性门（每次 AN 编译）

在编译任何 AN 版本（4a、4b、4c）之前，验证 AN 中的所有数值与最新的机器可读输出一致。系统不确定性、中心值、事件计数——一切都必须是最新的。任何 > 1% 相对差异是 A 类问题。此门存在是因为早期迭代的陈旧数字已传播到最终 AN——人类门捕获了通过所有智能体审阅的 9.3% vs 1.7% 差异。

## 审阅前自检

提交审阅前，验证：

- [ ] 系统完整性表：每个约定源 + 每个参考分析源，逐行
- [ ] 每个系统有测量/引用的变化大小（不是任意整数——±50% 需要测量理由）
- [ ] 没有平坦借用的系统（除非记录了所有 3 个条件：确认次要 + 传播不可行 + 引用的测量）
- [ ] 信号注入或闭包测试通过
- [ ] GoF：chi2/ndf 和 toy-based p 值同时报告
- [ ] 协方差矩阵已验证（PSD、合理条件数）
- [ ] 逐系统文档：带物理起源、评估方法、数值影响、解释的运行正文
- [ ] AN 草案完整，PDF 已编译（4a、4b）
- [ ] 对于提取：`conventions/extraction.md` 的所有检查已完成
- [ ] 所有图通过绘图规则（见阶段 2 快速参考）
- [ ] 验证目标检查：结果与 PDG/参考比较，任何 pull > 3-sigma 或偏差 > 30% 触发调查（§6.8）
- [ ] 阶段 1 可追溯性：重新阅读 STRATEGY.md，验证每个承诺的系统/变化已实施或正式 downscope（[D] 标签）
- [ ] 零系统理智：没有源影响恰好为 0 而没有验证的非平凡变化输入（0 = 可能是坏的，不是可忽略的）

还要检查 `methodology/appendix-checklist.md` 了解完整工件和 AN 完整性检查清单。

**审阅者将检查**（§6.4）：系统完整 vs 约定 + 参考？变化大小有理由？信号注入/闭包通过？MC 覆盖匹配数据？验证目标（§6.8）？

## 审阅

**所有三个子阶段都强制审阅——4a、4b 和 4c。**

| 子阶段 | 审阅层级 | 小组组成 | 然后 |
|-----------|-------------|-------------------|------|
| 4a | 4-bot+bib | physics + critical + constructive + plot validator + bibtex | arbiter |
| 4b | 4-bot+bib | physics + critical + constructive + plot validator + bibtex | arbiter → 人类门 |
| 4c | 1-bot | critical + plot validator | (无 arbiter) |

4b 不是"仅人类门"——它首先获得完整 4-bot+bib 审阅小组，然后在 arbiter 返回 PASS 后人类门。4c 不是"未审阅"——它获得 1-bot（critical + plot validator）。跳过或省略这些审阅是流程失败。

见 `methodology/06-review.md` 了解协议。将发现写入 `review/{role}/` 使用会话命名的文件（见 `methodology/appendix-sessions.md` 了解命名约定）。
