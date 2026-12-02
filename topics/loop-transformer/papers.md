# loop-transformer 论文目录

- 快照日期：2026-12-01
- 年份：首次公开的年份（arXiv v1 或正式发表，取较早者）。
- 会议/期刊：取自 arXiv comment 或 journal-ref 字段、OpenReview 记录、PMLR / ACL Anthology / ECVA 等论文集页面，或 PDF 页眉；"预印本"表示未找到发表处。工作坊论文写明工作坊名。
- 标 † 的条目有未核实的元数据或内容（发表处未在一手页面确认、仓库未打开、身份不明），见根目录 `issues.md` → ISSUE-012。
- 2026 年的条目很多只读到摘要；只读摘要的条目，[survey.md](survey.md) 只引用摘要中的结论。
- 代码链接是论文、arXiv 页面或模型卡给出的官方仓库，均在 2026-12-01 打开确认，例外标 †。
- 分节对应 [survey.md](survey.md) 的分支；一篇论文只列在主归属的一节。

## 1. 起源：深度循环、自适应计算与隐式模型（P§1）

### 1.1 Transformer 之前的深度循环与自适应计算

- **Neural GPU** · 2015 · ICLR 2016 · [arXiv](https://arxiv.org/abs/1511.08228) · [代码](https://github.com/tensorflow/models/tree/archive/research/neural_gpu)
  - Neural GPUs Learn Algorithms
  - 卷积 GRU 在固定大小的状态上迭代输入长度那么多步，学会多位二进制加法与乘法并外推到更长输入；训练依赖参数共享松弛与课程
- **ACT** · 2016 · 预印本 · [arXiv](https://arxiv.org/abs/1603.08983)
  - Adaptive Computation Time for Recurrent Neural Networks
  - sigmoid 停止单元累计到 1−ε 即停，输出取各步的 mean-field 加权，ponder cost 惩罚计算步数
- **PonderNet** · 2021 · ICML 2021 Workshop on Automated Machine Learning · [arXiv](https://arxiv.org/abs/2107.05407)
  - PonderNet: Learning to Ponder
  - 停止步服从几何分布，loss 为各步损失的期望加对几何先验的 KL，测试时按 Bernoulli 采样停止

### 1.2 残差网络即展开的迭代估计

- **Liao-Poggio Shared ResNet** · 2016 · 预印本 · [arXiv](https://arxiv.org/abs/1604.03640)
  - Bridging the Gaps Between Residual Learning, Recurrent Neural Networks and Visual Cortex
  - 权重共享的 ResNet 等价于浅层 RNN，参数少几个数量级、性能接近；每个时间步用独立的 BN 统计量
- **Unrolled Iterative Estimation** · 2016 · ICLR 2017 · [arXiv](https://arxiv.org/abs/1612.07771)
  - Highway and Residual Networks learn Unrolled Iterative Estimation
  - 同一 stage 内的连续层在迭代细化同一组特征，而不是逐层计算新表示
- **Iterative Inference ResNet** · 2017 · ICLR 2018 · [arXiv](https://arxiv.org/abs/1710.04773)
  - Residual Connections Encourage Iterative Inference
  - 残差块沿损失负梯度方向细化特征；直接共享上层块导致表示爆炸与过拟合，解开 BN 统计量的共享最关键

### 1.3 DEQ 与隐式深度

- **TrellisNet** · 2018 · ICLR 2019 · [arXiv](https://arxiv.org/abs/1810.06682) · [代码](https://github.com/locuslab/trellisnet)
  - Trellis Networks for Sequence Modeling
  - 权重跨深度共享、每层直接注入输入的时间卷积网络，DEQ 的直接前身
- **DEQ** · 2019 · NeurIPS 2019 · [arXiv](https://arxiv.org/abs/1909.01377) · [代码](https://github.com/locuslab/deq)
  - Deep Equilibrium Models
  - 把无限深权重共享网络的不动点当作输出：Broyden 求根，隐式函数定理反传，训练显存与深度无关
- **MDEQ** · 2020 · NeurIPS 2020 · [arXiv](https://arxiv.org/abs/2006.08656) · [代码](https://github.com/locuslab/mdeq)
  - Multiscale Deep Equilibrium Models
  - 多个分辨率同时求平衡，把 DEQ 推到 ImageNet 分类与 Cityscapes 分割
- **DEQ Jacobian Reg** · 2021 · ICML 2021 · [arXiv](https://arxiv.org/abs/2106.14342) · [代码](https://github.com/locuslab/deq)
  - Stabilizing Equilibrium Models by Jacobian Regularization
  - 用 Hutchinson 估计正则不动点映射 Jacobian 的 Frobenius 范数，稳定前向与反向求解
- **JFB**† · 2021 · AAAI 2022 · [arXiv](https://arxiv.org/abs/2103.12803) · [代码](https://github.com/typal-research/jacobian_free_backprop)
  - JFB: Jacobian-Free Backpropagation for Implicit Networks
  - 反传时用单位阵代替逆 Jacobian（Neumann 级数零阶截断），训练更快、精度不降
- **Phantom Gradient** · 2021 · NeurIPS 2021 · [arXiv](https://arxiv.org/abs/2111.05177) · [代码](https://github.com/Gsunshine/phantom_grad)
  - On Training Implicit Models
  - 用阻尼展开或截断 Neumann 级数近似隐式梯度，反向约快 1.7 倍

### 1.4 Deep Thinking：从易到难的外推

- **Uncanny Similarity** · 2021 · ICLR 2022 · [arXiv](https://arxiv.org/abs/2102.11011) · [代码](https://github.com/Arjung27/DeepThinking)
  - The Uncanny Similarity of Recurrence and Depth
  - 权重共享的循环网络表现出与等效深度前馈网络相同的分层特征和深度收益
- **Deep Thinking** · 2021 · NeurIPS 2021 · [arXiv](https://arxiv.org/abs/2106.04537) · [代码](https://github.com/aks2203/easy-to-hard)
  - Can You Learn an Algorithm? Generalizing from Easy to Hard Problems with Recurrent Networks
  - 小问题上少迭代训练，大问题上多迭代推理（prefix sum、迷宫、国际象棋）
- **Easy-to-Hard Data** · 2021 · 预印本 · [arXiv](https://arxiv.org/abs/2108.06011) · [代码](https://github.com/aks2203/easy-to-hard-data)
  - Datasets for Studying Generalization from Easy to Hard Examples
  - Deep Thinking 系列使用的难度可调数据集
- **DT-Recall** · 2022 · NeurIPS 2022 · [arXiv](https://arxiv.org/abs/2202.05826) · [代码](https://github.com/aks2203/deep-thinking)
  - End-to-end Algorithm Synthesis with Recurrent Networks: Logical Extrapolation Without Overthinking
  - recall（每次迭代拼接原始输入）加 progressive loss（随机起点截断反传）消除 overthinking，9×9 迷宫训练外推到 201×201
- **Path Independence** · 2022 · NeurIPS 2022 · [arXiv](https://arxiv.org/abs/2211.09961)
  - Path Independent Equilibrium Models Can Better Exploit Test-Time Computation
  - 收敛状态与初始化无关的程度和"多迭代解更难样本"的能力强相关；input injection 提升路径无关性

### 1.5 视觉中的权重共享迭代

- **DRCN** · 2015 · CVPR 2016 · [arXiv](https://arxiv.org/abs/1511.04491)
  - Deeply-Recursive Convolutional Network for Image Super-Resolution
  - 单个卷积层递归最多 16 次，每次递归的输出都受监督
- **RAFT** · 2020 · ECCV 2020 · [arXiv](https://arxiv.org/abs/2003.12039) · [代码](https://github.com/princeton-vl/RAFT)
  - RAFT: Recurrent All-Pairs Field Transforms for Optical Flow
  - 权重共享的 ConvGRU 更新算子，训练 12 次、推理可更多，对全部中间输出做指数加权监督

## 2. Universal Transformer 与跨层参数共享（P§2）

### 2.1 UT 及其停止机制的后续

- **UT** · 2018 · ICLR 2019 · [arXiv](https://arxiv.org/abs/1807.03819) · [代码](https://github.com/tensorflow/tensor2tensor) · [精读](notes/2018-universal-transformer.md)
  - Universal Transformers
  - 整个编码器 / 解码器块在深度上循环，逐位置 ACT 停止，加步数嵌入；在一定假设下计算通用
- **SUT** · 2023 · EMNLP 2023 · [arXiv](https://arxiv.org/abs/2310.07096) · [代码](https://github.com/shawntan/SUT)
  - Sparse Universal Transformer
  - 用稀疏 MoE 降低 UT 扩参数的计算量，停止改写成 stick-breaking 形式
- **CoTFormer** · 2023 · ICLR 2025 · [arXiv](https://arxiv.org/abs/2310.10845) · [代码](https://github.com/epfml/CoTFormer)
  - CoTFormer: A Chain-of-Thought Driven Architecture with Budget-Adaptive Computation Cost at Inference
  - 块重复时让后面的重复能 attend 前面各次的 token，用 Mixture of Repeats 路由实现推理时可调预算

### 2.2 跨层参数共享

- **RS-NMT**† · 2018 · AAAI 2019 · [arXiv](https://arxiv.org/abs/1807.05353)
  - Recurrent Stacking of Layers for Compact Neural Machine Translation Models
  - 单个编码层与解码层各循环堆叠 6 次，翻译质量与 6 个独立层相当
- **ALBERT** · 2019 · ICLR 2020 · [arXiv](https://arxiv.org/abs/1909.11942) · [代码](https://github.com/google-research/ALBERT)
  - ALBERT: A Lite BERT for Self-supervised Learning of Language Representations
  - 嵌入分解加跨层全共享；全共享掉点，损失主要来自共享 FFN
- **Subformer** · 2021 · Findings of EMNLP 2021 · [arXiv](https://arxiv.org/abs/2101.00234) · [代码](https://github.com/machelreid/subformer)
  - Subformer: Exploring Weight Sharing for Parameter Efficiency in Generative Transformers
  - 首尾层独立、中间一个更宽的共享层（sandwich 式共享）
- **Takase-Kiyono Sharing** · 2021 · SustaiNLP 2023 · [arXiv](https://arxiv.org/abs/2104.06022) · [代码](https://github.com/takase/share_layer_params)
  - Lessons on Parameter Sharing across Layers in Transformers
  - M 组参数分给 N 层，比较 SEQUENCE、CYCLE、CYCLE(REV)；CYCLE 即 M 层块循环 N/M 次

### 2.3 UT 在组合泛化上的分析

- **Devil in the Detail** · 2021 · EMNLP 2021 · [arXiv](https://arxiv.org/abs/2108.12284) · [代码](https://github.com/robertcsordas/transformer_generalization)
  - The Devil is in the Detail: Simple Tricks Improve Systematic Generalization of Transformers
  - 在 SCAN、CFQ、PCFG、COGS、Math 上，相对位置编码的 UT 在多个数据集上最好
- **Compositional Transformers** · 2021 · ACL 2022 · [arXiv](https://arxiv.org/abs/2108.04378) · [代码](https://github.com/google-research/google-research/tree/master/compositional_transformers)
  - Making Transformers Solve Compositional Tasks
  - 权重共享显著提升多数组合任务，但损害 COGS
- **NDR** · 2021 · ICLR 2022 · [arXiv](https://arxiv.org/abs/2110.07732) · [代码](https://github.com/robertcsordas/ndr)
  - The Neural Data Router: Adaptive Control Flow in Transformers Improves Systematic Generalization
  - 权重共享加 copy gate 与 geometric attention，CTL 长度泛化 100%

## 3. 表达能力、算法学习与泛化（P§3）

### 3.1 可编程性与模拟

- **Looped Programmable Computer** · 2023 · ICML 2023 · [arXiv](https://arxiv.org/abs/2301.13196) · [代码](https://github.com/jysohn1108/Looped-Transformer)
  - Looped Transformers as Programmable Computers
  - 13 层 transformer 放进外部循环、每圈执行一条指令，即可模拟单指令集计算机；权重手工设定
- **Looped Graph Algorithms** · 2024 · ICML 2024 · [arXiv](https://arxiv.org/abs/2402.01107)
  - Simulation of Graph Algorithms with Looped Transformers
  - 参数量与图规模无关的 looped transformer 可模拟 Dijkstra、BFS、DFS、Kosaraju；有限精度限制图规模
- **Looped ReLU MLP** · 2024 · AISTATS 2025 · [arXiv](https://arxiv.org/abs/2410.09375)
  - Looped ReLU MLPs May Be All You Need as Practical Programmable Computers
  - 23 层 ReLU-MLP 循环即可完成可编程计算机的基本操作
- **Looped Hypergraph** · 2025 · 预印本 · [arXiv](https://arxiv.org/abs/2501.10688)
  - Neural Algorithmic Reasoning for Hypergraphs with Looped Transformers
  - 把图算法模拟推广到超图（Dijkstra、Helly）
- **Loop-Internalized CoT** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2610.25998)
  - Internalizing Chain-of-thought into Looped Transformers
  - 循环 L 次时，模拟图灵机所需的上下文窗口和生成 token 数都按 L 倍缩减
- **Residual Attention Interpolation** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2610.01981) · [代码](https://github.com/sibyllema/attention_universality)
  - Universal interpolation for deep residual self-attention networks
  - 两个冻结的随机单头残差注意力块，按任务安排施加顺序与时长，即可实现任意序列到序列的插值

### 3.2 In-context learning 与优化算法

- **Looped ICL** · 2023 · ICLR 2024 · [arXiv](https://arxiv.org/abs/2311.12424) · [代码](https://github.com/Leiay/looped_transformer)
  - Looped Transformers are Better at Learning Learning Algorithms
  - 1 层块循环 20 次、loss 只算最后 15 次迭代的窗口加 input injection，参数不到 10% 达到 12 层模型的 ICL 性能
- **Looped Multi-step GD** · 2024 · ICML 2024 · [arXiv](https://arxiv.org/abs/2410.08292)
  - Can Looped Transformers Learn to Implement Multi-step Gradient Descent for In-context Learning?
  - 线性 looped transformer 总体损失的全局极小点实现 L 步预条件 GD，gradient flow 可收敛
- **Looped GD Bypass** · 2024 · AISTATS 2025 · [arXiv](https://arxiv.org/abs/2410.11268)
  - Bypassing the Exponential Dependency: Looped Transformers Efficiently Learn In-context by Multi-step Gradient Descent
  - 把 ICL 示例数对循环数的指数依赖降到 O(d)
- **Depth vs Looping ICL** · 2024 · 预印本 · [arXiv](https://arxiv.org/abs/2410.21698)
  - On the Role of Depth and Looping for In-Context Learning with Task Diversity
  - looped 模型对分布偏移可证鲁棒，且只有 looped 模型的损失随深度单调下降
- **AlgoFormer** · 2024 · TMLR · [arXiv](https://arxiv.org/abs/2402.13572)
  - AlgoFormer: An Efficient Transformer Framework with Algorithmic Structures
  - 预处理段、循环段、后处理段三段结构
- **Looped Power Method** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2606.00605)
  - Looped Transformers with Layer Normalization Provably Learn the Power Method
  - 带 LN 的 looped 线性 transformer 经 GD 收敛到幂法，不带 LN 时学不到
- **Looped Estimation** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2609.25778)
  - Statistical Gains from Looped Estimation under Parameter Budgets
  - 固定参数预算下 looped 估计器的最坏风险可趋于 0，最优 untied 估计器有正下界

### 3.3 表达能力、电路复杂度与 CoT

- **Latent Thoughts** · 2025 · ICLR 2025 · [arXiv](https://arxiv.org/abs/2502.17416)
  - Reasoning with Latent Thoughts: On the Power of Looped Transformers
  - k 层块循环 L 次在推理任务上接近 kL 层模型；m 次循环可模拟 m 步 CoT
- **Log-Depth Transformers** · 2025 · NeurIPS 2025 · [arXiv](https://arxiv.org/abs/2503.03961) · [代码](https://github.com/jopetty/word-problem)
  - A Little Depth Goes a Long Way: The Expressive Power of Log-Depth Transformers
  - 中间块重复 Θ(log n) 次即可识别正则语言、判定图连通性
- **Padded Looped TC** · 2025 · NeurIPS 2025 · [arXiv](https://arxiv.org/abs/2505.18948)
  - Exact Expressive Power of Transformers with Padding
  - 多项式 padding 加 O(log^d n) 次循环恰好等于 FO-uniform TC^d
- **Padded Expressivity Revisited** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2605.30523)
  - Revisiting Padded Transformer Expressivity: Which Architectural Choices Matter and Which Don't
  - 决定表达力的是数值精度和循环深度，不是注意力类型或宽度
- **Looped CFL Recognition** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2601.01754)
  - Context-Free Recognition with Transformers
  - O(log N) 个循环层加 O(N⁶) padding 识别全部上下文无关语言
- **TMLT** · 2024 · ICML 2025 · [arXiv](https://arxiv.org/abs/2410.01405) · [代码](https://github.com/kevin671/tmlt)
  - On Expressive Power of Looped Transformers: Theoretical Analysis and Enhancement via Timestep Encoding
  - 第一个 looped 逼近率结果；完全权重共享有局限，用步数编码调制每步的 RMSNorm 增益
- **CoT vs Latent Thought** · 2025 · ICML 2026 · [arXiv](https://arxiv.org/abs/2509.25239) · [代码](https://github.com/kevin671/cot-vs-loop)
  - A Formal Comparison Between Chain of Thought and Latent Thought
  - 迭代 log^k n 次的 latent thought 恰好刻画 TC^k；随机解码的 CoT 能做近似计数与采样
- **Loop Memory-Budget Separation** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2605.30757)
  - Chain-of-Thought and Compressed Looped Transformers: A Memory-Budget Separation
  - 循环状态小的压缩 loop 判定不了 P-完全问题，多项式长度 CoT 可以
- **CoT2** · 2025 · ICLR 2026 · [arXiv](https://arxiv.org/abs/2505.23648) · [代码](https://github.com/alperengozeten/CoT2)
  - Continuous Chain of Thought Enables Parallel Exploration and Reasoning
  - 序列方向的连续 CoT，作为"连续状态并行探索"的对照，不是深度循环
- **Looped Landscape** · 2025 · 预印本 · [arXiv](https://arxiv.org/abs/2510.10089)
  - What Makes Looped Transformers Perform Better Than Non-Recursive Ones
  - 从损失景观解释循环的优势，SHIFT 先训单次注意力再切换到循环
- **LOTUS** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2606.31779) · [代码](https://github.com/yingfan-bot/lotus)
  - Bridging the Gap Between Latent and Explicit Reasoning with Looped Transformers
  - looped padded transformer，每个 latent 位置用对应 CoT 步监督；3B 规模追平显式 CoT
- **RELAY** · 2025 · EACL 2026 · [arXiv](https://arxiv.org/abs/2502.08482) · [代码](https://github.com/qifanyu/RELAY)
  - Enhancing Auto-regressive Chain-of-Thought through Loop-Aligned Reasoning
  - 每次迭代对齐一个 CoT 步监督，再用 looped 模型生成的推理链微调自回归模型
- **DiscoLoop** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2607.00341)
  - DiscoLoop: Looping Discrete Embeddings and Continuous Hidden States for Multi-hop Reasoning
  - 两跳推理中循环后隐状态与 token 嵌入不对齐，双通道递归修复

### 3.4 长度泛化与算法外推

- **Looped Length Generalization** · 2024 · ICLR 2025 · [arXiv](https://arxiv.org/abs/2409.15647) · [代码](https://github.com/UW-Madison-Lee-Lab/looped-tf)
  - Looped Transformers for Length Generalization
  - 循环次数随长度变化、只在第 T(n) 步算 loss、input injection；parity 训练到 20 位泛化到 40 位以上
- **Abacus** · 2024 · NeurIPS 2024 · [arXiv](https://arxiv.org/abs/2405.17399) · [代码](https://github.com/mcleish7/arithmetic)
  - Transformers Can Do Arithmetic with the Right Embeddings
  - Abacus 位置嵌入加 looped、input injection、progressive loss，20 位训练、100 位加法最高 99%
- **Hyper-UT** · 2023 · 预印本 · [arXiv](https://arxiv.org/abs/2310.08866)
  - Adaptivity and Modularity for Efficient Generalization Over Task Complexity
  - UT 自适应深度加 hypernetwork 生成每步权重
- **Recurrent Dynamic Halt** · 2024 · 预印本 · [arXiv](https://arxiv.org/abs/2402.00976) · [代码](https://github.com/JRC1995/InvestigatingRecurrentTransformers)
  - Investigating Recurrent Transformers with Dynamic Halt
  - 比较深度递归（UT 式）与块级时间递归的归纳偏置
- **Recursive Latent OOD** · 2025 · 预印本 · [arXiv](https://arxiv.org/abs/2510.14095) · [代码](https://github.com/Awni00/algorithmic-generalization-transformer-architectures)
  - Unlocking Out-of-Distribution Generalization in Transformers via Recursive Latent Space Reasoning
  - 每次迭代监督"深度不超过 t 的节点值"，加离散瓶颈与纠错，N≤32 训练、N=128 测试
- **Loop-Think-Generalize** · 2026 · COLM 2026 · [arXiv](https://arxiv.org/abs/2604.07822) · [代码](https://github.com/OSU-NLP-Group/Loop-Think-Generalize)
  - Loop, Think, & Generalize: Implicit Reasoning in Recurrent-Depth Transformers
  - 系统泛化分阶段 grokking 出现；推理迭代超过 15 次后 OOD 不再提升
- **Learned Stochastic Stopping** · 2026 · NeurIPS 2026 · [arXiv](https://arxiv.org/abs/2606.29983) · [代码](https://github.com/Hsun-Yu/looped_stopping)
  - Stabilizing Extrapolation in Looped Transformers via Learned Stochastic Stopping
  - "循环次数 = 输入长度"形成伪相关，随机化循环次数与 RL 学习的停止分布稳定外推
- **Beyond the Training Horizon** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2609.33144)
  - Beyond the Training Horizon: Mechanisms and Limits of Length Generalization in Looped Transformers
  - 每步注入与只嵌入一次两种配置分别形成"读出位置 + 进度线索"和"向前推进的计算前沿"
- **PAR** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2610.27628)
  - PAR: Progress-Aligned Recurrence for Length Generalization in State Tracking
  - 第 k 次迭代对齐前 k 步操作后的状态，并把状态缩放回第一次迭代的范数；32 步训练、512 步 95.5%
- **Looped Depth Extrapolation** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2610.14456)
  - Learning to Extrapolate in Depth with Looped Transformers
  - 证明外推窗口有限：循环太少传播不够，太多产生假连通
- **UT Circuit Computation** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2608.31067)
  - Universal Transformers for Circuit Computations: Perfect Length Generalization in Tiny Transformers
  - 每次迭代把电路深度减 1，只在深度 1–2 的样本上训练即完美外推
- **Thinking Deeper Not Longer** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2603.21676) · [代码](https://github.com/hhchen1105/Depth-Recurrent-Transformer)
  - Thinking Deeper, Not Longer: Memory-Efficient Latent Chain-of-Thought with Depth-Recurrent Transformers for Compositional Generalization
  - 只监督最后一步比每步都用最终答案监督好（10 跳 OOD 84% 对 51%）；LayerScale 与身份偏置门
- **UT Needs Memory** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2604.21999) · [代码](https://github.com/che-shr-cat/utm-jax)
  - Universal Transformers Need Memory: Depth-State Trade-offs in Adaptive Recursive Reasoning
  - 默认 ACT 初始化陷入浅停平衡，停止偏置初始化为 −3 并对惩罚做 warmup

### 3.5 机制分析：不动点、overthinking 与停止

- **Looped Stability** · 2026 · NeurIPS 2026 · [arXiv](https://arxiv.org/abs/2604.15259) · [代码](https://github.com/ashlab11/generalization)
  - Stability and Generalization in Looped Transformers
  - 没有 recall 时不动点不能强依赖输入；recall 加外层归一化给出稳定、可外推的区间
- **Convergence Selection** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2607.20594)
  - When Does Recurrence Become an Algorithm? Convergence Selection in Weight-Tied Looped Transformers
  - 每圈处理的位置数 ≈ n_train/T_train，学到的算法由训练长度与循环数的关系决定
- **Inside the Loop** · 2026 · NeurIPS 2026 · [arXiv](https://arxiv.org/abs/2610.24135) · [代码](https://github.com/magnus-sesodia/insidetheloop)
  - Inside the Loop: A Mechanistic Study of Looped Transformers on Permutation Traversal
  - 同设置下 looped 模型每个 seed 都解出任务，等效深度的 untied 模型都解不出
- **Compute Not Retain** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2610.19768)
  - Learning to Compute Is Not Learning to Retain or Reuse in Looped Transformers
  - overthinking 拆成计算、保留、复用三种失败；sampled-prefix 目标解决保留，截断梯度无帮助
- **Per-Token Fixed Point** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2607.14427) · [代码](https://github.com/jlognn/depth-recurrent-convergence)
  - Per-Token Fixed-Point Convergence in Depth-Recurrent Transformers
  - 随机深度训练自然产生逐 token 不动点，免训练的"输出稳定即停"少用 38% 循环
- **Halting Gate Diagnosis** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2607.20519)
  - Adaptive Depth in Looped Transformers: Diagnosing Learned Halting Gates and Trajectory Readouts
  - 学习式停止门的失败来自联合训练扭曲的轨迹；固定先验深度监督加事后读出常常不差
- **Dynamical Phase Selection** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2608.26556)
  - Dynamical phase selection controls compute scaling in looped transformers
  - 只改初始化就会落到不同动力学相，测试时计算的标度律随之改变
- **Stored Facts Availability** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2611.28808)
  - When do stored facts become available in looped transformers?
  - 只监督最终圈时事实逐圈变得可读，每圈监督后第一圈即可读
- **Spectral Margins** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2607.10681) · [代码](https://github.com/clojure-finance/mythjure)
  - Spectral Margins and Memory Routing in Looped Transformers
  - 不动点稳定来自循环 Jacobian 谱半径小于 1；深度采样训练需要非零 carry

### 3.6 训练机制

- **Sparrow** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2611.31513) · [代码](https://github.com/tmpethick/sparrow)
  - How to build and train your recurrent-depth model: A fixed-point perspective
  - input injection 恰好是 Halpern 迭代，Lipschitz 约束下反传窗口只需深度的 polylog
- **Lost Gradient** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2610.28871) · [代码](https://github.com/Aur-Shalev-Merin/lost-gradient-looped-transformers)
  - How Much Gradient Does Truncated Backprop Lose in Looped Transformers?
  - Ouro 4 圈只回传 2 圈时仍丢失最终输出梯度的 81%
- **Loop-Count Schedules** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2611.29704) · [代码](https://github.com/kvoyager/gatedloop-transformer)
  - Loop-Count Schedules in Looped Transformers: An Empirical Study
  - 采样循环次数时包含 R=1 会让后续循环退化成小修正；R~U{2,3,4} 最好
- **Readout Blind Spot** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2606.24898) · [代码](https://github.com/Rituraj003/readout-blind-spot)
  - Dense Supervision Is Not Enough: The Readout Blind Spot in Looped Language Models
  - 尺度不变的读出让逐圈 CE 看不到状态范数，圈间不归一化时范数涨到数千以上

## 4. LLM 规模的循环语言模型（P§4）

### 4.1 从零预训练

- **MoEUT** · 2024 · NeurIPS 2024 · [arXiv](https://arxiv.org/abs/2405.16039) · [代码](https://github.com/RobertCsordas/moeut)
  - MoEUT: Mixture-of-Experts Universal Transformers
  - 每 G 层一组循环共享，σ-MoE 加 SwitchHead，peri-layernorm；第一个在语言建模上略胜等参数稠密模型的共享层 UT
- **Huginn** · 2025 · NeurIPS 2025 · [arXiv](https://arxiv.org/abs/2502.05171) · [代码](https://github.com/seal-rg/recurrent-pretraining) · [权重](https://huggingface.co/tomg-group-umd/huginn-0125) · [精读](notes/2025-huginn.md)
  - Scaling up Test-Time Compute with Latent Reasoning: A Recurrent Depth Approach
  - prelude / 循环块 / coda，拼接注入，随机循环次数（均值 32）加截断反传，3.5B、800B token
- **PonderLM** · 2025 · ICLR 2026 · [arXiv](https://arxiv.org/abs/2505.20674) · [代码](https://github.com/LUMIA-Group/PonderingLM)
  - PonderLM: Pretraining Language Models to Ponder in Continuous Space
  - 用输出分布对 top-100 token 嵌入加权、加回输入嵌入，整个模型重跑 3 步
- **Ouro** · 2025 · 预印本 · [arXiv](https://arxiv.org/abs/2510.25741) · [项目页](http://ouro-llm.github.io) · [权重](https://huggingface.co/ByteDance/Ouro-1.4B) · [精读](notes/2025-ouro.md)
  - Scaling Latent Reasoning via Looped Language Models
  - 整栈循环 4 次、每步出 logits，熵正则退出门两阶段训练，7.7T token
- **Dreamer** · 2026 · NeurIPS 2026 · [arXiv](https://arxiv.org/abs/2601.21582)
  - Depth-Recurrent Attention Mixture (Dreamer): Giving Latent Reasoning the Attention it Deserves
  - 序列注意力、深度注意力与稀疏专家注意力结合
- **Parcae** · 2026 · COLM 2026 · [arXiv](https://arxiv.org/abs/2604.12946)
  - Parcae: Scaling Laws For Stable Looped Language Models
  - 注入写成负特征值的离散线性系统以约束谱半径；最优循环次数与数据随计算一起增长
- **Hyperloop** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2604.21254)
  - Hyperloop Transformers
  - 三个块只循环中间一个，每次循环后加 hyper-connections
- **Loopie** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2607.16051) · [权重](https://huggingface.co/zitian-gao/Loopie-20B-A2B-preview)
  - Loop the Loopies!
  - 每个存储层连续施加两次的 MoE 模型，20B-A2B、约 3.5T token
- **Nanbeige4.2-3B** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2607.22083)
  - Nanbeige4.2-3B: Unlocking Agentic Capabilities in a Compact Model
  - 整个层栈跑两遍，28T token 从零训练
- **Mimir** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2608.13517)
  - Mimir: A Sub-2B Hierarchical Reasoning Model Trained on Permissible Data Punches Above Its Weight Class
  - 基于 HRM-Text 的 1.78B 循环深度语言模型，L、H 两组层交替循环，从零在许可数据上训练
- **IQuest-Coder-V1**† · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2603.16733)
  - IQuest-Coder-V1 Technical Report
  - 40B 代码模型的 Loop 变体：共享块迭代两次，第二次同时对第一次的 KV 做全局注意力
- **OrbitLM** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2610.00673) · [代码](https://github.com/ai-forever/OrbitLM)
  - Closing the Loop: Practical Training Recipes for Looped Language Models
  - Ouro 式结构的低成本复现与 Qwen3-1.7B 改造；退出门要 warmup 并加大 β
- **LOOM** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2610.01153) · [代码](https://github.com/hed-ucas/LOOM)
  - Looping Beyond Twice: A Scalable Recipe for Looped Mixture-of-Experts
  - 残差缩放、重注入输入嵌入、每个 loop 独立 router，循环 MoE 稳定到 9–12 次
- **ELR** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2610.12582)
  - One Model to Loop Them All: Elastic Latent Recurrence for Language Models
  - 同一 checkpoint 在 1 次循环时与同尺寸基线持平、多次循环时加分
- **Looped Done Right I** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2610.23036) · [代码](https://github.com/ifm-ai/xllm-loop)
  - Towards Looped Models Done Right, Part I: Topology, Input Injection, Recurrent-State Design
  - 控制变量下 prelude / 循环块 / coda 结构优于整栈循环
- **Dory1.0-4B** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2611.03998) · [权重](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory1.0-4B-BF16)
  - Dory1.0-4B: A Looped Normalized-GPT
  - nGPT 骨干，中间 40 层循环 1–4 次，先不循环训练 4.5T token 再随机循环；按难度分配循环的后训练
- **ARLoop** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2611.05234)
  - ARLoop: Fully-Open Pre-trained Looped Transformers with Attention Residuals
  - 每层输入经沿深度方向的注意力聚合；1.2B 在所有评测任务上胜过 Huginn-3.5B
- **SenseNova-Loop-9B** · 2026 · 模型卡 · [权重](https://huggingface.co/sensenova/SenseNova-Loop-9B)
  - SenseNova-Loop-9B（Hugging Face 模型卡，无论文）
  - 第 4–27 层组成的共享块跑两次，线性注意力与全注意力 3:1 混合

### 4.2 从预训练模型改造

- **Relaxed Recursive** · 2024 · ICLR 2025 · [arXiv](https://arxiv.org/abs/2410.20672)
  - Relaxed Recursive Transformers: Effective Parameter Sharing with Layer-wise LoRA
  - 把预训练模型折成循环块，每次循环配截断 SVD 初始化的 LoRA；Continuous Depth-wise Batching
- **ETD** · 2025 · ICLR 2026 LIT Workshop · [arXiv](https://arxiv.org/abs/2510.07358)
  - Encode, Think, Decode: Scaling test-time reasoning with recursive latent thoughts
  - 按层间角距离在 OLMo-2 1B 中切出 4 层 think 块，只在 mid-training 改造
- **Retrofitted Recurrence** · 2025 · COLM 2026 · [arXiv](https://arxiv.org/abs/2511.07384) · [代码](https://github.com/mcleish7/retrofitting-recurrence) · [权重](https://huggingface.co/collections/tomg-group-umd/retrofitting-recurrence)
  - Teaching Pretrained Language Models to Think Deeper with Retrofitted Recurrence
  - 删去预训练模型中段若干层，接上 Huginn 式循环块，循环均值按课程上升，用 Muon 训练
- **UpLoop Gated** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2610.25004)
  - UpLoop: Upcycling Large Language Models with Gated Loop
  - 选定层就地循环，残差分支加 hidden-wise 门
- **UpLoop Upcycling** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2610.41720)
  - UpLoop: Training Looped Transformers via Upcycling at No Extra Pretraining Compute
  - 先训浅模型、复制层加深、再共享中段循环，不增加预训练计算

### 4.3 token 级自适应与测试时深度

- **MoR** · 2025 · NeurIPS 2025 · [arXiv](https://arxiv.org/abs/2507.10524) · [代码](https://github.com/raymin0223/mixture_of_recursions)
  - Mixture-of-Recursions: Learning Dynamic Recursive Depths for Adaptive Token-Level Computation
  - 首尾层独立、中段循环，router 为每个 token 选递归深度，配逐深度 KV 缓存
- **ITT** · 2025 · ACL 2025 · [arXiv](https://arxiv.org/abs/2502.13842)
  - Inner Thinking Transformer: Leveraging Dynamic Depth Scaling to Foster Adaptive Internal Thinking
  - 线性 router 按分位数选 token 进入额外的思考步
- **CoLa**† · 2025 · 预印本 · [arXiv](https://arxiv.org/abs/2507.07996)
  - Skip a Layer or Loop it? Test-Time Depth Adaptation of Pretrained LLMs
  - 冻结模型的层可跳过、重复或重排，MCTS 为每个样本搜层链
- **Dr.LLM** · 2025 · ICLR 2026 · [arXiv](https://arxiv.org/abs/2510.12773) · [代码](https://github.com/parameterlab/dr-llm)
  - Dr.LLM: Dynamic Layer Routing in LLMs
  - 冻结 LLM 每层加小 router 决定跳过、执行或重复，用 MCTS 标签监督
- **TaH** · 2025 · ICML 2026 · [arXiv](https://arxiv.org/abs/2511.08577) · [代码](https://github.com/thu-nics/TaH)
  - Think-at-Hard: Dynamic Looped Transformers for Improved Reasoning
  - 只对 decider 判为难的 token 做额外迭代
- **LoopFormer** · 2026 · ICLR 2026 · [arXiv](https://arxiv.org/abs/2602.11451)
  - LoopFormer: Elastic-Depth Looped Transformers for Latent Reasoning via Shortcut Modulation
  - 用当前时间与步长条件化每次循环，一个模型服务多个计算预算

### 4.4 省参数与循环 MoE

- **MobileLLM-LS** · 2024 · ICML 2024 · [arXiv](https://arxiv.org/abs/2402.14905) · [代码](https://github.com/facebookresearch/MobileLLM)
  - MobileLLM: Optimizing Sub-billion Parameter Language Models for On-Device Use Cases
  - 相邻两个 block 共享权重、每个连算两次，延迟只增加 2.6%
- **RINS** · 2025 · NeurIPS 2025 · [arXiv](https://arxiv.org/abs/2502.07503)
  - Recursive Inference Scaling: A Winning Path to Scalable Inference in Language and Multimodal Systems
  - 在 59 种递归变体中，递归模型的前半段最好
- **Sparse Looped Layers** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2605.09165)
  - Sparse Layers are Critical to Scaling Looped Language Models
  - MoE 让每次循环路由到不同专家，比稠密循环模型 scale 得更好
- **SMELT** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2609.01343)
  - SMELT: Scaling Laws for Compute-Matched MoE Looped Transformers
  - FLOPs、非嵌入参数和 KV 都匹配时，在计算最优前沿上省 6.8–18.0% 训练 FLOPs
- **Looped MoE Scaling** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2609.40316)
  - Scaling Laws for Looped Mixture of Experts
  - 稀疏约带来 3 倍激活参数效率，递归约带来 2 倍总参数效率

### 4.5 scaling law、训练动力学与机制分析

- **Huginn Latent CoT** · 2025 · COLM 2025 Workshop XLLM-Reason-Plan · [arXiv](https://arxiv.org/abs/2507.02199) · [代码](https://github.com/wenquanlu/huginn-latent-cot)
  - Latent Chain-of-Thought? Decoding the Depth-Recurrent Transformer
  - 用 Logit Lens 与 Coda Lens 分析 Huginn，潜在 CoT 的证据有限
- **Two-Scale Dynamics** · 2025 · UniReps 2025（NeurIPS 2025 工作坊） · [arXiv](https://arxiv.org/abs/2509.23314)
  - Two-Scale Latent Dynamics for Recurrent-Depth Transformers
  - 循环步长迅速衰减、相邻步趋于正交；基于步长二阶差分的早退优于 KL 早退
- **Looped Mechanistic Analysis** · 2026 · NeurIPS 2026 · [arXiv](https://arxiv.org/abs/2604.11791)
  - A Mechanistic Analysis of Looped Reasoning Language Models
  - 循环块内每层各自收敛到不动点，潜状态形成周期轨迹
- **Iso-Depth** · 2026 · NeurIPS 2026 · [arXiv](https://arxiv.org/abs/2604.21106) · [代码](https://github.com/kschwethelm/looped-lm-scaling)
  - How Much Is One Recurrence Worth? Iso-Depth Scaling Laws for Looped Language Models
  - 一次循环约值 0.46 个独立块；截断反传把 φ 降到 0.38，hyperconnections 升到 0.65
- **STARS** · 2026 · ICML 2026 · [arXiv](https://arxiv.org/abs/2605.26733)
  - Stabilizing Recurrent Dynamics for Test-Time Scalable Latent Reasoning in Looped Language Models
  - Jacobian 谱半径正则加随机循环次数，深度外推退化更少
- **Loop-μP** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2606.18524)
  - Loop-μP: Residual Scaling and Hyperparameter Transfer in Looped Transformers
  - 残差分支乘 1/N 再乘 Depth-μP 系数，学习率可在不同循环数间迁移
- **Truncate or Not** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2610.26030)
  - Truncate or Not? A Scaling Study of Looped Transformers with Truncated Backpropagation
  - 约 600 次训练：等计算下少循环加完整 BPTT 一致优于截断
- **Halting Heads Compute** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2610.32246)
  - Do Halting Heads Really Save Compute in Looped Language Models?
  - 批量生成时停止头报告的计算节省可能被高估
- **Backprop Depth vs Updates** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2610.38422)
  - Deeper Backpropagation or More Updates? Training Looped Language Models Across Budgets
  - 短反传窗口的优势随预算增大而消失
- **How to Loop** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2610.40325)
  - How to Loop Your Transformer: Loop Scaling, Specialization, and Parallel Inference
  - 参数预算固定时整模型循环最好，训练 FLOPs 受限时中段循环更划算

### 4.6 循环模型的后训练

- **RLTT** · 2026 · ICML 2026 · [arXiv](https://arxiv.org/abs/2602.10520) · [代码](https://github.com/jonwill8/RLTT)
  - Prioritize the Process, Not Just the Outcome: Rewarding Latent Thought Trajectories Improves Reasoning in Looped Language Models
  - 对 Ouro-Thinking 做 RL，奖励分配到整条潜轨迹，比 GRPO 高 5.8% / 10.9%
- **LoopRPT** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2603.19714)
  - LoopRPT: Reinforcement Pre-Training for Looped Language Models
  - 在潜迭代步上做强化预训练

### 4.7 推理效率

- **Recurrent-Depth Parallel Sampler** · 2025 · ICML 2026 · [arXiv](https://arxiv.org/abs/2510.14961) · [代码](https://github.com/seal-rg/recurrent-pretraining)
  - Efficient Parallel Samplers for Recurrent-Depth Models and Their Connection to Diffusion Language Models
  - diffusion-forcing 采样器在解码新 token 的同时并行精炼已有 token，免训练最多 5 倍加速
- **PLT** · 2025 · 预印本 · [arXiv](https://arxiv.org/abs/2510.24824)
  - Parallel Loop Transformer for Efficient Test-Time Computation Scaling
  - 跨 loop 并行加共享首 loop 的 KV，延迟接近不循环模型
- **MELT** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2605.07721)
  - Memory-Efficient Looped Transformer: Decoupling Compute from Memory in Looped Language Models
  - 各循环共用每层一个 KV cache，用可学的门更新
- **Continuous Depth Batching** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2608.09444)
  - Depth-adaptive Inference of Looped Language Models via Continuous Depth Batching
  - 在循环步之间重组 batch，把早退的计算节省变成吞吐
- **Looped KV-Cache Error** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2610.41825)
  - Where KV-Cache Error Lives in Looped Language Models: A Diagnostic Study of Ouro and Huginn
  - KV 量化误差主要经 key 影响输出
- **Late Entry** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2611.24576)
  - Late Entry in Looped Language Models
  - 新 token 只参加最后 K 遍循环，greedy 结果不变时 Ouro 加速 5.2 倍、Huginn 8.4 倍

## 5. 递归推理模型与不动点模型（P§5）

### 5.1 HRM、TRM 与后续

- **HRM** · 2025 · 预印本 · [arXiv](https://arxiv.org/abs/2506.21734) · [代码](https://github.com/sapientinc/HRM)
  - Hierarchical Reasoning Model
  - 高低两个 4 层模块按两个时间尺度递归，1-step 梯度，deep supervision，Q-learning 停止；27M 参数
- **TRM** · 2025 · 预印本 · [arXiv](https://arxiv.org/abs/2510.04871) · [代码](https://github.com/SamsungSAILMontreal/TinyRecursiveModels)
  - Less is More: Recursive Reasoning with Tiny Networks
  - 单个 2 层网络，前 T−1 次递归不回传、最后一次完整回传，EMA；7M 参数 ARC-AGI-1 44.6%
- **URM** · 2025 · 预印本 · [arXiv](https://arxiv.org/abs/2512.14693) · [代码](https://github.com/UbiquantAI/URM)
  - Universal Reasoning Model
  - UT 式共享块加 ConvSwiGLU，内循环前 2 步不回传
- **CGAR** · 2025 · 预印本 · [arXiv](https://arxiv.org/abs/2511.08653) · [代码](https://github.com/Kaleemullahqasim/CGAR)
  - Accelerating Training Speed of Tiny Recursive Models with Curriculum Guided Adaptive Recursion
  - 递归深度课程加 supervision step 权重指数衰减，训练提速 1.71 倍
- **TRM Test-Time Adaptation** · 2025 · 预印本 · [arXiv](https://arxiv.org/abs/2511.02886)
  - Test-time Adaptation of Tiny Recursive Models
  - 竞赛算力限制内对 TRM 做全参数测试时适应
- **TRM Policy Improvement** · 2025 · 预印本 · [arXiv](https://arxiv.org/abs/2511.16886)
  - Latent Reasoning in TRMs is Secretly a Policy Improvement Operator
  - 把递归解释为策略改进算子，前向次数减少 18 倍
- **TRM Mamba-2 Hybrid** · 2026 · ICLR 2026 LIT Workshop · [arXiv](https://arxiv.org/abs/2602.12078)
  - Tiny Recursive Reasoning with Mamba-2 Attention Hybrid
  - 递归算子换成 Mamba-2 与注意力混合
- **SE-RRM** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2603.02193) · [代码](https://github.com/ml-jku/SE-RRM)
  - Symbol-Equivariant Recurrent Reasoning Models
  - 符号置换等变层，9×9 训练外推到 25×25
- **RIM** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2603.05234)
  - Recursive Inference Machines for Neural Reasoning
  - 把 TRM 作为特例的递归推理框架
- **Tiny AR Recursive** · 2026 · ICLR 2026 Workshop RSI · [arXiv](https://arxiv.org/abs/2603.08082)
  - Tiny Autoregressive Recursive Models
  - 自回归版 TRM 没有稳定收益
- **DRM** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2604.18839) · [代码](https://github.com/wwwwwwwwz/DenoisingRecursionModels)
  - One Step Forward and K Steps Back: Better Reasoning with Denoising Recursion Models
  - 用离散加噪课程代替 deep supervision
- **PTRM** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2605.19943)
  - Probabilistic Tiny Recursive Model
  - 每步加噪声、跑多条轨迹并用 Q-head 选择
- **Recursive Finish Computing** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2609.26487)
  - When Recursive Models Finish Computing
  - 把 TRM 的步数从 16 延长到 512，Sudoku 准确率继续上升
- **What Limits RRMs** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2609.39967)
  - What Limits Recursive Reasoning Models: Optimization, Architecture and Test-Time Scaling
  - 中等梯度视界、大物理 batch、受控的状态更新即可稳定训练，不需要显式层级
- **InfiLoop** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2610.11570) · [代码](https://github.com/pixeli99/InfiLoop)
  - Scaling to Tens of Thousands of Test-Time Iterations with Loop-Native Attention Residuals
  - 对历史状态做内容加权的循环原生残差，测试时可跑 2 万步以上
- **GAR** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2610.16427) · [代码](https://github.com/MaximeILL/GAR)
  - Resample the Answer: Where to Spend Test-Time Compute in Recursive Reasoning
  - 对停止头拒绝的题重采样答案状态
- **Nested Shared-Operator** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2610.26666)
  - Nested Shared-Operator Recursion on ARC-AGI-1: An Empirical Study of HRM, TRM and URM
  - 嵌套中间状态没有一致优势
- **STRM** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2611.23677)
  - Simpler Tiny Recursive Models
  - 两个状态换成一个多速率 EMA 更新的单状态

### 5.2 复现与机制分析

- **ARC Prize HRM Analysis** · 2025 · 博客 · [页面](https://arcprize.org/blog/hrm-analysis)
  - The Hidden Drivers of HRM's Performance on ARC-AGI
  - 换成同尺寸 Transformer 差距约 5 个百分点以内，外循环 1→2 提升 13 个百分点
- **HRM Misconceptions** · 2025 · 预印本 · [arXiv](https://arxiv.org/abs/2510.00355)
  - Hierarchical Reasoning Models: Perspectives and Misconceptions
  - 去掉高层模块效果相近；v2 撤回了部分结果
- **TRM on ARC-AGI-1** · 2025 · 预印本 · [arXiv](https://arxiv.org/abs/2512.11847)
  - Tiny Recursive Models on ARC-AGI-1: Inductive Biases, Identity Conditioning, and Test-Time Compute
  - puzzle ID 换成空白或随机后准确率为 0，精度主要在第一次递归获得
- **HRM Reasoning or Guessing** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2601.10679) · [代码](https://github.com/renrua52/hrm-mechanistic-analysis)
  - Are Your Reasoning Models Reasoning or Guessing? A Mechanistic Analysis of Hierarchical Reasoning Models
  - HRM 会落入错误的不动点，不动点假设被违反
- **ARC Prize 2025 Report** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2601.10904)
  - ARC Prize 2025: Technical Report
  - TRM 获 Paper Award 第一名
- **Dissecting HRM** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2609.22197)
  - Dissecting Hierarchical Reasoning Models: A Mechanistic Study
  - 单状态循环 Transformer 与 HRM 相当

### 5.3 隐式与不动点模型

- **Implicit LM** · 2025 · ICML 2025 · [arXiv](https://arxiv.org/abs/2502.07827) · [代码](https://github.com/microsoft/implicit_languagemodels)
  - Implicit Language Models are RNNs: Balancing Parallelization and Expressivity
  - 隐式 Mamba2 / Llama 沿深度迭代到不动点，phantom gradient 训练，1.3B、207B token
- **CMM** · 2026 · Neurocomputing 2027 · [arXiv](https://arxiv.org/abs/2603.22871)
  - Dynamical Systems Theory Behind a Hierarchical Reasoning Model
  - 神经 ODE / SDE 加收缩约束，保证收敛到平衡点
- **Attractor Models** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2605.12466)
  - Solve the Loop: Attractor Models for Language and Reasoning
  - backbone 提出输出，attractor 模块求不动点，隐式微分训练
- **FPRM** · 2026 · NeurIPS 2026 · [arXiv](https://arxiv.org/abs/2606.18206) · [代码](https://github.com/nilskiKonjIzDunava/fprm)
  - Fixed-Point Reasoners: Stable and Adaptive Deep Looped Transformers
  - 残差与注入用耦合标量保证有界与收缩，加阻尼，残差收敛即停
- **SFPRM** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2610.25646)
  - Spherical Fixed-Point Reasoners: Adaptive Loop Halting on the Hypersphere
  - 在 nGPT 超球面上做不动点推理，状态天然有界

## 6. 语言以外：视觉、扩散、具身与组合优化（P§6）

### 6.1 视觉与扩散

- **FPDM**† · 2024 · 预印本 · [arXiv](https://arxiv.org/abs/2401.08741) · [代码](https://github.com/lukemelas/fixed-point-diffusion-models)
  - Fixed Point Diffusion Models
  - DiT 中间放一个隐式层，随机 JFB 训练，跨去噪步复用上一步的解
- **LoopViT** · 2026 · Findings of EMNLP 2026 · [arXiv](https://arxiv.org/abs/2602.02156) · [代码](https://github.com/WenjieShu/LoopViT)
  - LoopViT: Scaling Visual ARC with Looped Transformers
  - 注意力加 ConvGLU 的循环块，只监督最终输出，推理时熵低于阈值即停
- **ViTRM** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2603.19503)
  - Vision Tiny Recursion Model (ViTRM): Parameter-Efficient Image Classification via Recursive State Refinement
  - 3 层块递归用于图像分类
- **R-Qwen** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2608.01534)
  - Recursive Vision Language Models for General Symbolic Reasoning
  - Qwen 视觉语言模型自递归加 deep supervision
- **PaTh** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2610.09876)
  - Think Before You Paint: Recursive Latent Reasoning for Diffusion Models
  - 递归 Thinker 经 ControlNet 驱动冻结的扩散模型
- **Solv3R**† · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2611.02857)
  - Solv3R: 3D Looped Transformer as a Multi-view Solver
  - 与迭代次数无关的更新算子用于多视图三维重建
- **LoopMR** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2611.14947) · [代码](https://github.com/hym97/LoopMR)
  - One Block Is Enough: LoopMR for Accelerated MRI Reconstruction
  - 单个 Restormer 块循环，10.3M 参数超过 92.9M 的 PromptMR+
- **LoopSight** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2611.28575) · [代码](https://github.com/feufhd/LoopSight)
  - LoopSight: Looped Vision Transformers with Gated Prediction Memory
  - 预测状态与计算状态分离，循环次数从截断高斯采样
- **Dooop** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2611.31977)
  - Distill to Loop: Turning Pretrained Diffusion Transformers into Looped Models with Adjustable Depth
  - 用教师块初始化共享块，每个 loop 对齐教师，把预训练 DiT 改造成循环模型

### 6.2 具身、强化学习与控制

- **HRM-Agent** · 2025 · 预印本 · [arXiv](https://arxiv.org/abs/2510.22832)
  - HRM-Agent: Training a recurrent reasoning model in dynamic environments using reinforcement learning
  - 用 RL 在动态迷宫中训练 HRM，复用前一时间步的计算
- **TRC** · 2025 · 预印本 · [arXiv](https://arxiv.org/abs/2512.16824)
  - Tiny Recursive Control: Iterative Reasoning for Efficient Optimal Control
  - 1.5M 参数两级潜状态递归用于最优控制
- **RD-VLA** · 2026 · ICLR 2026 Workshop on Latent & Implicit Thinking · [arXiv](https://arxiv.org/abs/2602.07845) · [代码](https://github.com/rd-vla/rd-vla)
  - Recurrent-Depth VLA: Implicit Test-Time Compute Scaling of Vision-Language-Action Models via Latent Iterative Reasoning
  - Huginn 式权重共享动作头接在 Qwen2.5-0.5B VLM 后，截断反传训练，LIBERO 上 1 次迭代 8.4%、8 次 92.6%
- **Looped Actor** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2609.37432) · [代码](https://github.com/camail-official/LoopedActor)
  - Looped Actor: Depth-Recurrent Reasoning Models for Reinforcement Learning
  - FPRM 核心用于 RL 策略，按策略 KL 停止
- **TRP** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2610.33288)
  - Tiny Recursive Policy: Recursive Latent Refinement for Visuomotor Control
  - TRM 式递归用于行为克隆策略，跨控制步保留潜状态
- **LoopedWAM** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2611.25595)
  - LoopedWAM: Looped World Action Models for Elastic Inference
  - 6 块共享核心的世界动作模型，弹性自蒸馏，LIBERO 96.1

### 6.3 图与组合优化

- **Recursive CO** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2609.34585)
  - Compute Time Scaling with Recursive Models for Combinatorial Optimization
  - graph-aware TRM 用于 TSP，深度乘宽度的测试时计算扩展
- **TRMP** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2610.18649)
  - Tiny Recursive Message Passing
  - TRM 训练流程用于消息传递网络，可迁移到更大实例

## 7. 综述（P§7）

- **Latent Reasoning Survey** · 2025 · 预印本 · [arXiv](https://arxiv.org/abs/2507.06203)
  - A Survey on Latent Reasoning
  - 把潜空间推理分成 activation-based recurrence（深度方向循环）、hidden state propagation（序列方向传递）与压缩显式推理的微调三类
- **Looped Transformers Survey** · 2026 · 预印本 · [arXiv](https://arxiv.org/abs/2611.35712)
  - Looped Transformers: Architecture, Training, and Inference
  - 按结构、训练、推理三轴整理语言建模中的循环 Transformer，并给出按部署约束选型的框架
