# 方法论规范

## 结构

规范组织为三个层次：

### 第一层：核心物理分析——"做什么"
- `03-phases.md` — 阶段 1–5 定义（需求、交付物、门）
- `04-blinding.md` — 分阶段 unblinding 协议
- `09-multichannel.md` — 多通道分析指导

### 第二层：流程和脚手架——"如何管理"
- `01-principles.md` — 范围和设计原则
- `02-inputs.md` — 物理提示、RAG 检索
- `03a-orchestration.md` — 编排器循环、子智能体管理、上下文、扩展
- `05-artifacts.md` — 工件格式和实验日志
- `06-review.md` — 审阅协议（分类、迭代、每个阶段重点）
- `12-downscoping.md` — 范围管理和可行性

### 第三层：工艺——"如何编写好的代码、笔记和图形"
- `07-tools.md` — 工具偏好、范式、扩展模式
- `11-coding.md` — Git、代码质量、测试、pixi 任务
- `appendix-plotting.md` — 图形模板、尺寸、标签、样式
- `appendix-heuristics.md` — 工具惯用语（智能体维护）

### 附录——参考资料
- `analysis-note.md` — 分析备忘录规范（必需部分、深度、参考文献）
- `appendix-dependencies.md` — 阶段依赖图
- `appendix-checklist.md` — 每阶段工件检查清单

### 附录——操作（智能体执行）
- `appendix-prompts.md` — 每个智能体角色的字面提示模板
- `appendix-automation.md` — 编排伪代码（审阅层级、管道流）
- `appendix-sessions.md` — 会话命名、目录布局、隔离模型
- `appendix-integration.md` — RAG/MCP 设置、Claude Code 团队映射（平台特定）

## 阅读指南

- **新分析：** 阅读第一层（阶段、盲化）了解每个阶段做什么
- **编排：** 阅读 §3a 了解架构，然后阅读附录 prompts/automation/sessions 了解操作细节
- **编码：** 阅读第三层了解工具选择、代码风格和绘图规则
- **模板**（`src/templates/`）是瘦入口，指向这些文件
