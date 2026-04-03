## 附录 C：工具启发法（智能体维护）

本附录是活文档。智能体首次遇到工具时，查询工具的当前文档，提取最佳实践和常见陷阱，并在此记录简明摘要。后续智能体（或会话）首先查阅此附录，仅在内容过时或缺失时重新查询上游文档。

**目的：** 避免重复的完整文档查找。每个条目都捕获智能体学到的内容，使下一个会话从工作知识开始，而不是从头阅读完整 API 表面。这类似于受祝福的代码片段库，但用于工具级惯用语和陷阱。

**格式：** 每个工具一个子章节。每个条目应包括：
- 测试过的版本
- 关键惯用语和推荐模式
- 常见陷阱及如何避免
- 相关性能说明

**维护规则：**
- 智能体在查询任何第 7.1 节中列出工具的外部文档之前**必须**检查此附录。
- 如果条目存在且足够，使用它——不要重新查询。
- 如果条目缺失或不完整，查询当前文档并使用结果。**在分析执行期间不要修改此文件**——它存在于 spec 目录中。相反，在实验日志中注明缺失/过时的条目。此附录的更新在分析完成后进行，遵循与 `conventions/` 更新相同的过程。
- 保持条目简洁——启发法和陷阱，不是完整的 API 参考。

<!-- Agent: populate entries below as you encounter each tool. -->

### mplhep

**版本：** 1.1.0+

**关键惯用语：**
- Use `mplhep.style.use("CMS")` for the default style sheet. This sets fonts,
  tick sizes, and figure aesthetics. It does NOT add experiment labels.
- Experiment labels are added via `mplhep.label.exp_label(...)` — the generic
  function that works for any experiment. See Appendix D for the full template
  and parameter reference (`exp`, `text`, `llabel`, `rlabel`, `data`, `com`,
  `lumi`, etc.).
- **Do NOT** hack around unwanted label text by patching rcParams or removing
  matplotlib text objects after the fact. The `exp_label` function exposes all
  the controls you need as kwargs. Read `help(mplhep.label.exp_label)`.
- For ALEPH analyses using CMS style: call
  `mplhep.label.exp_label(exp='ALEPH', data=True, rlabel=r'$\sqrt{s} = 91.2$ GeV')`
  to get clean labeling without CMS branding.

**常见陷阱：**
- Using experiment-specific functions (e.g., `mplhep.cms.label`) instead of
  the generic `mplhep.label.exp_label`. The generic function works for any
  experiment; experiment-specific functions add unwanted branding.
- Forgetting `rlabel=''` and getting a default "(13 TeV)" watermark from CMS
  style. Always set `rlabel` explicitly.
- When `data=False`, mplhep auto-adds "Simulation" as text. Setting `llabel`
  on top of this causes stacking. Either use `data=False` alone, or set
  `data=True, llabel="MC Simulation"` to fully control the left side.

**性能：** 无需关注——绘图从来不是瓶颈。
