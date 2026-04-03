## 附录 A：阶段依赖图

### 统一流程（测量和搜索）

```
                         Experiment Corpus
                              (RAG)
                                │
                                │  queried throughout
                                ▼
Physics Prompt ──────► Phase 1: Strategy ◄──────────────────────┐
                                │                               │
                                ▼                               │
                       Phase 2: Exploration ◄───────────────┐   │
                                │                           │   │
                     ┌──────────┼──────────┐                │   │
                     │     (per channel)   │                │   │
                     ▼                     ▼                │   │
                  Phase 3a            Phase 3b ...          │   │
                  Channel A           Channel B             │   │
                     │                     │                │   │
                     └──────────┬──────────┘         phase regression
                                │                    (if fundamental
                                ▼                     issue found)
                       Phase 4a: Expected Results           │   │
                                │                           │   │
                        ★ AGENT GATE ★ (4-bot) ─────────────┘   │
                                │                               │
                       Phase 4b: 10% Data Validation            │
                                │                               │
                        ★ 4-BOT REVIEW ★ ──────────────────────┘
                                │
                        ★ HUMAN GATE ★
                        (draft note + 10% results → human)
                                │
                       Phase 4c: Full Data
                                │
                                ▼
                       Phase 5: Documentation
```

测量和搜索都遵循相同的阶段结构。对于搜索，阶段 4b 是部分 unblinding（信号区数据的 10%）。对于测量，阶段 4b 是一致性验证（与预期结果比较的 10% 数据）。人类门在 4b 和 4c 之间两种情况都存在。详见 §3（阶段 4）。

---
