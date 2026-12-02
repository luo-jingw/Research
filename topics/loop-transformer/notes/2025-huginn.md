# Huginn 精读

- **论文**：Scaling up Test-Time Compute with Latent Reasoning: A Recurrent Depth Approach
- **作者**：Jonas Geiping, Sean McLeish, Neel Jain, John Kirchenbauer, Siddharth Singh, Brian R. Bartoldson, Bhavya Kailkhura, Abhinav Bhatele, Tom Goldstein（ELLIS Institute Tübingen / MPI-IS、University of Maryland、LLNL）
- **链接**：[arXiv 2502.05171](https://arxiv.org/abs/2502.05171)
- **版本**：v1 2025-02-07；本笔记依据 v2（2025-02-17）。
- **发表处**：arXiv comment 字段没有写发表处，见 [papers.md](../papers.md) 中的对应条目。
- **代码与权重**：[seal-rg/recurrent-pretraining](https://github.com/seal-rg/recurrent-pretraining)（训练代码与数据配方）、[tomg-group-umd/huginn-0125](https://huggingface.co/tomg-group-umd/huginn-0125)（权重）
- **在本方向的位置**：第一个从零预训练到 3.5B 参数、800B token 的深度循环语言模型，把"循环"的目的从 UT 的算法归纳偏置转成测试时计算扩展：训练时随机循环次数，测试时多循环就多算。它的 prelude / recurrent block / coda 结构、input injection、随机步数加截断反传，是之后多数 LLM 规模工作的参照。

## 1. 问题

作者把循环深度当作 chain-of-thought 之外的另一种测试时计算扩展（§2）：

- 不需要专门构造的推理示范数据，用普通预训练数据、可变的计算预算训练；
- 训练和推理的显存都低于长 CoT 所需的长上下文；
- 每个参数做更多 FLOPs，加速器之间的通信更少；
- 计算多、参数少的结构，作者希望它给"thinking"而不是"memorizing"一个先验，引的是 deep thinking 系列（Schwarzschild 2021、Bansal 2022）。

## 2. 结构

- **三段**（§3.1）：
  - prelude P：若干层，把输入 token 嵌入到潜空间，e = P(x)；
  - recurrent block R：中心循环单元，s_i = R(e, s_{i−1})，i = 1…r；
  - coda C：若干层，把最后的状态 s_r 解码成下一个 token 的概率。
  - 初始状态 s_0 ~ N(0, σ²I) 随机采样。
- **为什么分三段**：引用对定深 Transformer 的分析，开头与结尾的层明显不同，中间层可交换、可置换（§3.1）。
- **input injection**：每一步都把 e 送进 R。作者用梯度下降作类比：每一步都要用到数据 y，"If e was provided only at the start, e.g. via s_0 = e, then the iterative process would not be stable"（§3.2）。随机初始状态加每步注入，目的是收敛到与初始化无关的稳态（path independence，引 Anil et al. 2022）。
- **注入方式**：R 的第一层是 adapter A: R^{2h} → R^h，把 s 与 e 拼接后线性映射。小模型上相加与拼接一样好，"concatenation works best at scale"（§3.2）。
- **层内**：因果自注意力（RoPE，base 50000）、gated SiLU MLP、RMSNorm，只有 query 和 key 有偏置。
- **sandwich 归一化**：x̂_l = n2(x_{l−1} + Attn(n1(x_{l−1})))，x_l = n4(x̂_l + MLP(n3(x̂_l)))。小规模下各种归一化差不多，作者称这种归一化"is required to train the recurrence at scale"（§3.2）。
- **试过但没用的**（Remark 3.1）：
  - 每步加噪声、更像扩散模型的迭代：初步实验没有帮助；
  - 把当前步数作为 R 的输入：与 path independence 冲突，"leading to models that cannot extrapolate"。
- **规模**（§4.1）：结构 (l_P, l_R, l_C) = (2, 4, 2)，h = 5280，55 个头，MLP 内维 17920。非循环的 prelude 与 coda 约 1.5B 参数，循环块约 1.5B，共享的输入嵌入约 0.5B。循环 32 次时等效深度 2 + 4·32 + 2 = 132 层。

## 3. 训练

- **目标**（式 1）：L(θ) = E_x E_{r~Λ} L(m_θ(x, r), x′)，每个输入序列随机分一个循环次数 r，只在最后一步的输出上算 next-token loss。
- **步数分布 Λ**（式 2）：log-normal Poisson，τ ~ N(log r̄ − σ²/2, σ)，r ~ P(e^τ) + 1。主模型 r̄ = 32、σ = 1/2；分布多数时候采到小于均值的值，带一条重尾（图 3：中位数 29、众数 24、均值 33）。
- **截断反传**：只对最后 k 次循环反传，主实验 k = 8；这样最大激活显存和反传计算与 r 无关。prelude 每一步都有梯度，因为它的输出 e 每步注入。小规模下固定 k 与均匀采样 k 效果一样（§3.2）。
- **locked-step 采样**：每个 micro-batch 只采一个 r 并在各 worker 间同步，否则 worker 要等 r 最大的那个反传完（§4.1）。
- **初始化**（§4.1）：
  - 按 Takase et al. 2024：方差 σ_h² = 2/(5h) 的截断正态（3σ 截断）；
  - 输出投影层方差 1/(5hl)，l = l_P + r̄·l_R + l_C = 132 为有效层数；
  - 嵌入输出乘 √h；s_0 的方差取 2/5 与之匹配。
- **优化**：AdamW（β1 = 0.9，β2 = 0.95），带 update clipping、去掉 ε；梯度裁剪 1；4096 步 warm-up 后常数学习率。学习率在原文中有两处：§4.1 的优化设置写 η = 5 × 10⁻⁴，§4.3 写最终主模型把峰值降到 4 × 10⁻⁵。
- **数据与序列**：800B token 的公开数据，偏代码与数学（通用网页 28.71%、代码 25.36%、科学文本 18.73%，数学 6.14% 等），指令数据直接混入预训练；65536 词表 BPE，序列长 4096。
- **硬件**：ORNL Frontier，AMD MI250X，4096 个 GPU 上每 GPU 52–64 TFLOP/s；因为权重共享，只用数据并行加优化器分片，按每次循环做梯度检查点（§4.2）。

## 4. 两次失败的训练（§4.3）

- **Bad Run 1**：sandwich 结构，但 RMSNorm 无参数、没有嵌入缩放 γ、adapter 是无参数的 A(s, e) = s + e，峰值学习率 4 × 10⁻⁴。训练很快停滞：token 维度上的隐状态相关性趋近 1.0，所有 token 预测同一个隐状态。作者认为这是循环引起的初始化问题："Every iteration of the recurrence block increases token correlation, mixing the sequence until collapse"。
- **Bad Run 2**：加入嵌入缩放，换回常规 pre-norm，换成可学习 adapter。前 150 步后恢复，但验证困惑度在 1 次和 32 次循环下一样，模型早早学会忽略输入状态 s，陷入局部极小。
- **Main**：回到 sandwich 结构，峰值学习率降到 4 × 10⁻⁵，此后 750B token 没有明显中断或 loss spike。
- 作者的结论是"At small scales all normalization strategies worked … The same was not true at scale"。

## 5. 关键数字

- **与同设置的定深基线**（表 4；基线是同结构只过一次循环块，训练 180B token）：
  - GSM8K CoT（strict / flexible）：基线 1.82 / 2.20；本模型 180B checkpoint、r = 32 为 9.02 / 10.24；800B、r = 32 为 34.80 / 42.08；800B、r = 1 为 0.00 / 0.00。
  - ARC-E：基线 46.42；180B、r = 32 为 53.62；800B、r = 32 为 69.91。
- **测试时扩展**：性能随循环次数上升直到相当于 50B 参数定深 Transformer 的 FLOPs（§5）；饱和点依任务而定，HellaSwag 约 8 次循环接近峰值，GSM8K 用得上更多（图 7）。
- **r = 1 不再提高**：r = 1 时 180B 与 800B checkpoint 基本相同，作者认为后续提升"encoded entirely into the iterations of the recurrent block"（§5.2）。
- **与公开模型**：大致与 OLMo-7B（第一代）相当，落后于后来的 OLMo 模型；数学上除最新 OLMo-2 外都超过（§5.1、§5.2）。作者强调学习率从未降温、数据混合未经消融。

## 6. 推理时的零样本能力（§6，均未专门训练）

- **逐 token 自适应停止**：相邻两步输出的 KL 低于 5 × 10⁻⁴ 即停止；MMLU 各类别所需步数不同，MTBench 5.63 → 5.56。
- **KV cache 共享**：缺失的 KV 用该 token 最深一步的 cache 代替，因为各步的 K、V 来自同一组投影；固定 cache 预算 k，第 i 步读写第 i mod k 个槽位，预算为 4 时 MTBench 5.86。
- **连续 CoT**：下一个 token 的 s_0 用上一个 token 的最终状态热启动，平均收敛步数少 1–2 步。
- **自投机解码**：少循环几次作草稿，多循环几次作验证，草稿的状态可复用。

## 7. 作者自述的局限与未来工作

- 只有一次大规模训练，学习率未降温，数据混合未消融（§5）。
- 未来工作（§9）：压缩循环的后训练、按难度分级的强化学习、把 CoT 内化进循环；与 DEQ 的不动点视角联系；与线性注意力等序列混合算子结合；多个循环段（引 Takase & Kiyono、Csordás et al. 2024）。
