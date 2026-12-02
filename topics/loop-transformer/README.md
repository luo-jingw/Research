# loop-transformer

深度方向循环的 Transformer：同一组层（权重共享）在深度上反复作用于隐状态，参数量由物理层决定，计算量由循环次数决定。覆盖这一谱系的起源、Universal Transformer、理论、LLM 规模的循环语言模型、递归推理模型、语言以外的应用，以及怎样训练这类模型。

- 状态：第一轮综述完成（快照 2026-12-01）
- 最后更新：2026-12-01

## 范围

包含：
- 起源：ACT、PonderNet、Neural GPU、权重共享 ResNet、DEQ 与隐式模型、Deep Thinking；
- Universal Transformer 与跨层参数共享（ALBERT、Subformer、SUT、MoEUT 等）；
- 表达能力、ICL 与优化算法、电路复杂度、长度泛化与机制分析；
- LLM 规模的循环语言模型：从零预训练（Huginn、Ouro、工业模型）、从预训练模型改造、token 级自适应深度、scaling law、后训练、推理效率；
- 递归推理模型（HRM、TRM 及后续）与不动点模型；
- 视觉、扩散、具身策略、组合优化中的循环深度；
- 训练方法：结构、输入注入、循环次数、梯度截断、监督位置、停止、稳定性。

不包含：
- 序列方向的循环（RNN、SSM、Block-Recurrent Transformer、Recurrent Memory Transformer），只在区分时提及；
- 不循环深度的潜空间推理（Coconut 等连续 CoT），只作为对照；
- 跳层、早退但不重复使用权重的动态深度方法；
- VLA 推理加速的其他路线，见 [vla-fast-control](../vla-fast-control/README.md)。

## 关键词

looped transformer, Universal Transformer, recurrent depth, depth recurrence, weight tying, parameter sharing, adaptive computation time, PonderNet, deep equilibrium model, implicit model, input injection, truncated backpropagation through time, test-time compute, latent reasoning, LoopLM, mixture of recursions, recursive reasoning model, HRM, TRM, fixed point

## 文件

| 文件 | 内容 |
|---|---|
| [survey.md](survey.md) | 六轴分类、各分支脉络、最初建模思路与当前做法的差异、训练方法、代码与权重、趋势、开放问题、阅读顺序 |
| [papers.md](papers.md) | 论文目录，181 篇，按起源 / UT 与共享 / 理论 / LLM / 递归推理 / 语言以外 / 综述分节 |
| [notes/2018-universal-transformer.md](notes/2018-universal-transformer.md) | Universal Transformer 精读 |
| [notes/2025-huginn.md](notes/2025-huginn.md) | Huginn（recurrent depth）精读 |
| [notes/2025-ouro.md](notes/2025-ouro.md) | Ouro（LoopLM）精读 |
| `reports/` | 对外汇报材料（尚无） |

## 相关记录

- 待核实的元数据与文献间相互矛盾的结论：根目录 `issues.md` → ISSUE-012
- 候选研究方向：根目录 `opportunities.md`，`Area: loop-transformer`
