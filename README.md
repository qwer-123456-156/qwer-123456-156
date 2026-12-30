# 谢佳峻

**可复核的 AI 评测与验证机制｜独立研究**  
*Auditable AI evaluation & verification — preregistered multi-model audits, calibration studies, and interactive prototypes.*

把“看起来相似”“结论一致”“已经检查过”从默认信任，变成可预注册、可复算、可审计的证据。

- 研究仓库：[Isomorphism-Collapse](https://github.com/qwer-123456-156/isomorphism-collapse)
- 交互全景台：[打开演示](https://qwer-123456-156.github.io/isomorphism-public/atlas_20261226/)
- 公开站：[isomorphism-public](https://qwer-123456-156.github.io/isomorphism-public/)
- 最新工作：[强模型 gate-leak 复核边界汇总](https://github.com/qwer-123456-156/isomorphism-collapse/blob/main/gate_leak_frontier_review_20261230/SUMMARY_AND_BOUNDARIES.md)
- 开放验证工具包：[VerifyKit v0.1](https://github.com/qwer-123456-156/isomorphism-collapse/blob/main/verification_kit/README.md)

## 我在做什么

我独立做 AI 评测、验证机制与研究原型：从实验设计、预注册、多模型复核，到 Python 数据分析、可复现报告、证据边界说明和浏览器交互原型。

**开放讨论方向：** AI 评测 / 模型策略 / 验证基础设施 / 研究工程 / AI 安全与治理产品。

## 代表性工作

### 1. 多模型评测与 gate-leak 复核

面向评测中“通过 visible 测试、却失败 hidden 测试”的候选，做预注册的多模型复核；强模型轮使用 Kimi K3.1 Pro、Qwen4 Max、DeepSeek V4 Pro，三模型 × 两种顺序。

- **114/114** 个强模型回答有效，0 缺失 / 0 invalid / 0 retry。
- **15/19** 候选在三模型双顺序下均判 `violates`；**19/19** 在冻结 hidden 测试上至少失败 1 条（visible 41/41 通过）。
- 没有独立人工评审；评审是 payload-blind / context-exposed 的 agent-mediated review，不是严格盲审。边界与原始记录均已留档。

### 2. 相似度门控与真实数据验证

- 2,000 条 AG News 文本、1,999,000 对；阈值 0.685 时留出集精度 **85.37%**，但同主题召回仅 **0.2815%**。
- 跨 21 个划分 seed，阈值在 **0.58–0.73** 间变化；后续扩展到 5 个嵌入模型 × 2 个语料。
- 结论重点：**高精度可能来自几乎不覆盖，阈值与分母必须校准。**

### 3. 交互原型与纯合成安全治理

- 五页可操作设计全景台、关系判断卡，以及可点击的计算器；
- 12 个合成 action badcase、action schema、12 个对抗样例与审计清单；
- 安全治理部分明确标为**纯合成**，不是现实效果或生产系统。

### 4. VerifyKit v0.1：可复用的验证试点包

- 开源、仅标准库：盲化任务生成、严格 JSON schema、跨顺序一致性分析、任务级保守汇总与 SHA-256 清单；
- 附真实人工试点协议、CSV 评审表单、试点申请 Issue 模板；
- 兼容复跑已发布 19 条 gate-leak 复核，重现 A=15 / B=4 / C=0；
- 不调用模型、不执行候选代码、不替代独立人工评审。

## 可以一起做什么

- 评测与对照设计：预注册、盲化、顺序/判分规则、失败案例复核
- 多模型敏感性分析与误差/成本分析
- 可复算的 Python 分析、哈希清单与可追溯报告
- 把复杂结果写成非技术读者能读懂、审计者能复核的材料
- 浏览器交互原型与产品化验证流程

## 阅读路径

| 时间 | 看什么 |
|---|---|
| 30 秒 | 本页 + [研究仓库 README](https://github.com/qwer-123456-156/isomorphism-collapse#readme) |
| 3 分钟 | [最新复核边界汇总](https://github.com/qwer-123456-156/isomorphism-collapse/blob/main/gate_leak_frontier_review_20261230/SUMMARY_AND_BOUNDARIES.md) + [交互全景台](https://qwer-123456-156.github.io/isomorphism-public/atlas_20261226/) |
| 10 分钟 | [真实数据验证报告](https://github.com/qwer-123456-156/isomorphism-collapse/blob/main/REPORT_REAL.md) + [gate-leak 主报告](https://github.com/qwer-123456-156/isomorphism-collapse/blob/main/gate_leak_frontier_review_20261230/REPORT.md) |
| 技术复核 | [外部审计简报](https://github.com/qwer-123456-156/isomorphism-collapse/blob/main/gate_leak_frontier_review_20261230/EXTERNAL_AUDIT_BRIEF.md) |

**证据边界：** 这些是研究原型，不是生产系统或已验证分类器；多模型复核无独立人工评审、无严格盲审；合成安全治理为纯合成。详见[统一边界汇总](https://github.com/qwer-123456-156/isomorphism-collapse/blob/main/gate_leak_frontier_review_20261230/SUMMARY_AND_BOUNDARIES.md)。

**联系：** 通过 [isomorphism-collapse Issues](https://github.com/qwer-123456-156/isomorphism-collapse/issues) 交流。
