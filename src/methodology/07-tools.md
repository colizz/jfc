## 7. 工具和范式

### 7.1 首选工具

| 能力 | 工具 | 备注 |
|-----------|------|-------|
| ROOT 文件 I/O | uproot | Pythonic，无需 ROOT 安装。`uproot.open()` 探索，`arrays()` 加载。 |
| 数组 | awkward-array, numpy | 列式——无事件循环。awkward 用于参差不齐，numpy 用于平坦。 |
| 直方图 | hist, boost-histogram | ND 轴用于系统变化——存储为轴维度，而非单独直方图。 |
| 统计模型 | pyhf, cabinetry | HistFactory JSON 工作空间。cabinetry 用于排名/拉动。 |
| Unbinned 拟合 | zfit | 当 binned HistFactory 不足时。 |
| MVA | xgboost, scikit-learn | 通过 xgboost 的 BDT。sklearn 用于预处理、指标。 |
| 绘图 | matplotlib, mplhep | 见 `appendix-plotting.md` 了解所有图形标准。 |
| 列式模型 | coffea | `NanoEvents` 用于模式驱动访问，`PackedSelection` 用于切割流。可选。 |
| 喷注聚类 | fastjet | e+e-: Durham (`ee_genkt_algorithm`, p=1)。pp: anti-kt。 |
| b 标签 | 分层（见下文） | 智能体在阶段 2 构建标签器。 |
| 日志记录 | logging + rich | 不要用裸 `print()`。见 §11。 |
| 文档 | pandoc (>=3.0) + pdflatex | Markdown → PDF。永远不要用 LLM 转换。 |
| 依赖 | pixi | `pixi.toml` 是环境的唯一真实来源。 |
| 实验知识 | RAG (SciTreeRAG) | 见 §2.2。 |

**分层标签：** (1) 基于切割作为交叉检查——始终存在。
(2) BDT 作为默认主要。 (3) 仅当输入空间合理时才用 NN。

### 7.2 范式

- **在切片上原型（约 1000 事件），然后扩展。** 完整数据集用于生产，不是调试。
- **使用 API 前先阅读。** 检查 docstrings/docs 然后再写 workaround。
  将惯用语添加到 `appendix-heuristics.md`。
- **列式分析。** 数组 + 布尔掩码，而非事件循环。
- **不可变切割。** 命名布尔掩码，永不修改数组。
- **工作空间作为工件。** pyhf JSON 写入磁盘，提交。
- **拟合可重现性。** 每个拟合有一个 pixi 任务。人工可以重新运行。
- **图形是证据。** 每个声明都有图形或表。
- **固定随机种子。** 记录软件版本。
- **MC 归一化：** weight = sigma * L / sum(w_generated)（NLO 的代数和）。
- **数据驱动归一化。** 当 MC 归一化在适当横截面/亮度缩放和校准后
  与数据不匹配时，在拟合模型中包含带浮动归一化参数的控制区域。
  拟合从数据约束整体产量，吸收校准无法解决的残余归一化不匹配。
  这对搜索（CR→SR 传递因子）是标准的，对测量同样适用
  （约束背景归一化的 sideband 或反信号区域）。
  不要手动缩放 MC 以匹配数据——让拟合使用约束或非约束归一化参数执行。
- **系统命名：** `{source}Up` / `{source}Down`（pyhf/cabinetry 惯例）。
- **Binning：** 没有 < ~5 预期事件的 bin。有动机时使用可变 binning。

### 7.3 扩展

运行前估计：输入大小、1000 事件切片的每事件成本、峰值内存。

| 估计时间 | 模式 |
|----------------|------|
| < 2 分钟 | 单核本地 |
| 2–15 分钟 | `ProcessPoolExecutor` 或多核 |
| > 15 分钟 | SLURM: `sbatch --wait`（单个）或 `--array`（按文件） |

喜欢最简单的模式。如需 SLURM 存在则不要在登录节点上等待 >15 分钟。
见 `appendix-automation.md` 了解 SLURM 作业模板。

### 7.4 多处理安全

当使用 `ProcessPoolExecutor` 与使用 OpenMP 或其他线程的库时
（fastjet、ROOT、numpy 与 MKL），始终将 start 方法设置为 `forkserver` 或 `spawn`：

```python
import multiprocessing
multiprocessing.set_start_method("forkserver", force=True)
```

默认的 `fork` 方法将父进程的线程状态复制到子进程。
具有活动线程池的库（fastjet 中的 OpenMP、numpy 中的 Intel MKL）
可能产生静默错误的结果——子进程可能返回来自父进程的缓存数据
而非计算新鲜结果。此 bug 很隐蔽，因为输出看起来合理
（类型正确、数量级合理）但数值错误。

**验证规则：** 在产生 N 个独立输出的任何并行处理步骤之后，
验证它们不是 trivial 相同的。如果 N 个输入产生 N 个逐位相同的输出，
这是多处理 bug，不是物理结果。

### 7.5 校准验证

**每个校准都必须有前/后比较。** 当对量应用任何修正时
（d0 的束斑修正、jet pT 的能量标度、追踪效率比例因子、MC 重新加权），
生成一张图显示修正前后的分布。修正必须显著改善相关分布——
更窄的残差、更好的数据/MC 一致性或减少的偏置。
如果修正*加宽*分布或*恶化*数据/MC 一致性，修正是错误的
（例如，量在重建级别已被修正）。不要应用修正而不验证其效果。

这对于处理链未完全记录的归档数据尤为重要。
跟踪参数（d0、z0）可能在重建级别已被修正为束斑或原始顶点位置。
再次应用修正（双重修正）产生非物理结果。验证图立即捕获这一点。

---
