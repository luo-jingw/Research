# loop-transformer 综述

- 快照日期：2026-12-01
- 引用：论文用简称，元数据见 [papers.md](papers.md)；"P§x" 指 papers.md 的节号。
- 数字后括号里的位置（§、表、图、式）指原论文。2026 年的条目多数只读到摘要，这些条目只引用摘要中的结论。
- 精读笔记：[UT](notes/2018-universal-transformer.md)、[Huginn](notes/2025-huginn.md)、[Ouro](notes/2025-ouro.md)。

## 0. 这个方向讨论什么

核心对象：同一组层（权重共享）在深度方向上反复作用于隐状态的 Transformer。参数量由"物理层"决定，计算量由"物理层 × 循环次数"决定，循环次数可以在训练时随机、在推理时改变，或者按 token 自适应。

不同文献的叫法强调的侧面不同，本综述视为同一谱系：

- **Universal Transformer**：最早的名字，强调计算通用性与逐位置的动态停止（UT）；
- **looped transformer**：理论与受控实验文献的常用名，强调"把一个浅层网络放进循环里"（Looped Programmable Computer、Looped ICL）；
- **recurrent-depth / depth-recurrent**：强调循环发生在深度而不是序列上（Huginn）；
- **LoopLM、looped language model**：LLM 规模的叫法（Ouro）；
- **recursive transformer**：多见于从预训练模型改造与 token 级路由的工作（Relaxed Recursive、MoR）；
- **recursive reasoning model**：小参数、深度监督的谜题求解器（HRM、TRM）；
- **implicit / equilibrium model**：循环到不动点、用隐式微分训练（DEQ、Implicit LM）。

"loop" 有三种含义，本综述都覆盖：

- **架构意义的循环**：权重共享的块在深度上重复，这是主体；
- **外部程序循环**：把固定的 Transformer 放进外部循环，每圈执行一条指令（Looped Programmable Computer），主要出现在理论构造中；
- **循环到不动点**：循环次数趋于无穷，直接求平衡点（DEQ 一支）。

包含：

- 起源：Transformer 之前的深度循环与自适应计算、权重共享 ResNet、DEQ、Deep Thinking；
- Universal Transformer 与跨层参数共享；
- 表达能力、算法学习、长度泛化与机制分析；
- LLM 规模的循环语言模型：从零预训练、从预训练模型改造、token 级自适应深度、scaling law、后训练、推理效率；
- 递归推理模型与不动点模型；
- 语言以外的循环深度：视觉、扩散、具身策略、组合优化；
- 训练方法：结构、循环次数、梯度、监督、停止、稳定性。

不包含：

- 序列方向的循环（RNN、SSM、Block-Recurrent Transformer、Recurrent Memory Transformer），只在区分时提及；
- 不循环深度的潜空间推理（如 Coconut、CoT2 的连续 CoT），只作为对照；
- 跳层、早退但不重复使用权重的动态深度方法；
- VLA 推理加速的其他路线，见 [vla-fast-control](../vla-fast-control/README.md)。

## 1. 分类框架

六个正交的轴：

- **循环单元**：
  - 整个模型只有一个块（UT、ALBERT）；
  - 整个层栈循环，没有不循环的段（Ouro、Nanbeige4.2-3B、PonderLM）；
  - prelude + 中段循环块 + coda（Huginn、Retrofitted Recurrence、Parcae、Dory1.0-4B、MoR 的 Middle-Cycle、ETD）；
  - 逐层重复，每个物理层连算两次（MobileLLM-LS、Loopie）；
  - 小网络整体递归（TRM、HRM 的两个模块）。
- **状态与输入**：
  - 初始状态：输入嵌入（UT、Ouro）或随机噪声（Huginn、Retrofitted Recurrence）；
  - 每步是否重新注入输入：不注入（UT、Ouro、ETD、Latent Thoughts）；相加（TRM、Kuo 2026 的 Learned Stochastic Stopping）；拼接后接线性 adapter（DT-Recall、Huginn）；带谱约束的线性注入（Parcae）；相加后归一化（Dory1.0-4B）。
- **深度如何决定**：
  - 训练时：固定；与问题规模挂钩（Looped Length Generalization）；随机采样（Huginn、Dory1.0-4B、Loop-Count Schedules）；
  - 推理时：固定；按预算选择（Dory1.0-4B、LoopFormer）；学习的停止或路由（ACT、PonderNet、Ouro 的退出门、MoR）；零样本收敛判据（Huginn 的 KL 阈值、FPRM 的残差阈值）。
- **梯度与监督**：
  - 梯度：完整 BPTT；只回传最后 k 次（Huginn、Parcae、Dory1.0-4B）；1-step（HRM）；前 T−1 次无梯度、最后一次完整回传（TRM）；隐式微分（DEQ、Implicit LM）；
  - 监督：只在最后一步；最后一段窗口（Looped ICL）；每步按退出概率加权（Ouro）；deep supervision 外循环（HRM、TRM）；每步对齐中间目标（PAR、RELAY）。
- **起点**：从零训练；从预训练模型改造（Relaxed Recursive、Retrofitted Recurrence、ETD、UpLoop）；先训不循环模型再开启循环（Dory1.0-4B、UpLoop Upcycling）；从教师蒸馏（Dooop）。
- **目的**：算法归纳偏置与外推（UT、Deep Thinking、长度泛化）；省参数（ALBERT、MobileLLM-LS、Ouro 的参数效率）；测试时计算扩展（Huginn）；弹性部署（Dory1.0-4B、ELR）；推理效率（PLT、Late Entry）。

## 2. 起源：自适应计算、权重共享与隐式深度（P§1）

### 2.1 问题

前馈网络的串行计算预算由层数固定。2015–2022 年的几条线分别从三个方向放松这一点：让同一个状态转移重复可变次数（Neural GPU、ACT），把残差网络看成在迭代细化同一组特征（Unrolled Iterative Estimation），以及把无限次迭代的极限直接当作输出（DEQ）。

### 2.2 演进

- **自适应计算**：
  - Neural GPU 的步数等于输入长度，输入只写入初始状态；训练要靠"先用多组参数再逐步拉向共享"的松弛和课程才能学会乘法。
  - ACT 把步数与输入长度解耦：每个输入步内重复同一个状态转移，sigmoid 停止单元累计到 1−ε（ε = 0.01）即停，状态与输出取各步的 mean-field 加权，loss 加 ponder cost τ·Σ(N(t) + R(t))；梯度把 N(t) 当常数，只对余量 R(t) 求导（ACT §2）。
  - PonderNet 认为 ACT "notably unstable and sensitive to the choice of a hyper-parameter"，且 ponder cost 的梯度只经过最后一步、有偏（PonderNet §1）。它把停止步建模为几何分布，loss 取各步损失的期望加对几何先验的 KL，测试时采样停止，输出取停止那一步而不是加权平均。PonderNet 报告在 bAbI 上解出 20 个任务，UT 用了 10161 步、PonderNet 用了 1658 步（PonderNet §3.2）。
- **残差网络即迭代**：
  - Liao-Poggio Shared ResNet 证明权重共享的 ResNet 等价于浅层 RNN，参数少几个数量级而性能接近，并给每个时间步配独立的 BN 统计量。
  - Unrolled Iterative Estimation 与 Iterative Inference ResNet 给出"同一 stage 内的层在迭代细化"的解释；后者发现直接共享上层块导致表示爆炸和过拟合，"it is most crucial to unshare BN statistics"（§4.5）。
- **隐式深度**：
  - TrellisNet 已有"权重跨深度共享 + 每层注入输入"的结构；DEQ 追问其深度趋于无穷的极限，用 Broyden 求不动点、隐式函数定理反传，训练显存与深度无关（DEQ §3）。
  - DEQ 自述"typically slower than layer-based deep networks"，并要求映射"stable and constrained"（§3.2、§5）。后续分两条：稳定性（DEQ Jacobian Reg）与更便宜的反向（JFB 用单位阵代替逆 Jacobian，Phantom Gradient 用阻尼展开或截断 Neumann 级数）。
- **Deep Thinking**：
  - Deep Thinking 在小问题上少迭代训练、大问题上多迭代推理（prefix sum、迷宫、国际象棋）。
  - DT-Recall 发现迭代过多时性能退化（"overthinking"），给出两个修正：recall（每次迭代拼接原始输入）与 progressive loss（先无梯度跑随机 n 步，再有梯度跑随机 k 步，作者称之为截断 BPTT 的类比，目的是"discourage the network from internally counting iterations"）。修正后 9×9 迷宫训练的模型外推到 201×201。
  - Path Independence 把 DEQ 与 Deep Thinking 统一：收敛状态与初始化无关的程度和"多迭代解更难样本"的能力强相关，input injection 提升这种路径无关性。
- **视觉**：DRCN 单层递归最多 16 次并监督每次递归的输出；RAFT 的 ConvGRU 更新算子在深度上共享权重，训练 12 次、推理可更多，对全部中间输出做 γ^{N−i} 加权监督。

### 2.3 这一支留下的设计要素

- input injection（TrellisNet、DEQ、DT-Recall、RAFT），后来成为 LLM 规模模型的默认选择（§5.1）；
- 随机起点的截断反传（DT-Recall），后来演变成 Huginn 的随机循环次数加截断反传；
- 学习的停止与 ponder 正则（ACT、PonderNet），后来演变成 Ouro 的熵正则退出门；
- 不动点与隐式微分（DEQ），后来在 HRM 的 1-step 梯度和 FPRM、Implicit LM 中重新出现；
- 每次迭代独立的归一化统计量（Liao-Poggio Shared ResNet、Iterative Inference ResNet），与后来 TMLT 的按步调制归一化、Relaxed Recursive 的逐次 LoRA 属于同一类"放松完全共享"的做法。

### 2.4 局限

- ACT 对时间惩罚系数敏感，作者把自动调节精度与速度的折中列为未来方向（ACT §4）。
- DEQ 慢、对结构选择脆弱（DEQ Jacobian Reg 摘要）。
- Deep Thinking 一支只在 prefix sum、迷宫、国际象棋等少数领域验证（DT-Recall §6；Path Independence 附录 C）。

## 3. Universal Transformer 与跨层参数共享（P§2）

### 3.1 UT 的建模思路

- **为什么循环**：UT 摘要说 Transformer "fail to generalize in many simple tasks that recurrent models handle with ease, e.g. copying strings or even simple logical inference when the string or formula lengths exceed those observed at training time"；§1 说固定层数"foregoes RNNs' inductive bias towards learning iterative or recursive transformations"。
- **循环什么**："the UT does not recur over positions in the sequence, but over consecutive revisions of the vector representations of each position (i.e., over "depth")"（§2.1）。编码器只有一个块（自注意力 + Transition），循环 T 次；解码器结构相同。
- **每一步**：A^t = LayerNorm((H^{t−1} + P^t) + MHSA(H^{t−1} + P^t))，H^t = LayerNorm(A^t + Transition(A^t))（式 4、5），P^t 是位置与步数两个正弦嵌入之和；H^0 是输入嵌入，之后不再注入。
- **动态停止**：逐位置 ACT，"certain symbols … are usually more ambiguous than others. It is therefore reasonable to allocate more processing resources to these more ambiguous symbols"（§2.2）；停止的位置状态直接复制，直到全部停止或达到最大步数。
- **理论**：固定深度 Transformer 的串行步数与输入长度无关，有限精度下不能计算通用；步数随输入长度增长时 UT 没有这一限制，且与是否用 ACT 无关（附录 B）。
- **规模与数字**：base 级 seq2seq。LAMBADA（LM 设置）test 困惑度 Transformer 7321、UT 固定 6 步 319、UT 动态停止 142（表 3）；bAbI 10K 单任务平均错误率 Transformer 15.2%、UT 0.23%、UT 动态停止 0.21%（表 1）；长度 40 训练、400 测试的 Copy 序列准确率 Transformer 0.03、UT 0.35（表 4）；WMT14 En-De UT base 28.9 BLEU、Transformer base 28.0（表 7）。动态停止在机器翻译上"marginally degraded results"（§1）。

### 3.2 跨层共享：从归纳偏置到省参数

- RS-NMT 把单个编码层与解码层各循环堆叠 6 次，摘要称质量与 6 个独立层相当。
- ALBERT 在预训练中采用跨层全共享以省参数；§4.5 发现全共享掉点，损失主要来自共享 FFN。
- Subformer 让首尾层独立、中间共享（sandwich 式）；Takase-Kiyono Sharing 把 M 组参数分给 N 层，CYCLE 策略即 M 层块循环 N/M 次。这两篇是"部分共享、多层块循环"的早期形式，后来 MoEUT 的 G 层一组、Huginn 的 4 层循环块都属于这一形式。
- SUT 用稀疏 MoE 降低 UT 扩参数的计算量（摘要："scaling UT parameters is much more compute and memory intensive than scaling up a VT"），停止改写成 stick-breaking 形式。
- CoTFormer 把块级循环与"后一次重复能 attend 前面各次的 token"结合，用 Mixture of Repeats 路由让推理预算可调。

### 3.3 组合泛化分析

- Devil in the Detail：层间权重独立时每层只学到一部分操作，共享则能复用；相对位置编码的 UT 在多个组合泛化数据集上最好；同时指出"the Universal Transformer's capacity can be limited because of the weight sharing"（§3）。
- Compositional Transformers：权重共享显著提升 PCFG 和加法类任务，却损害 COGS，"weight sharing does not provide general benefits"（§4.4）。
- NDR：权重共享加 copy gate 与 geometric attention，CTL 长度泛化 100%。

### 3.4 局限

- 全共享有容量上限（Devil in the Detail §3；SUT 摘要）。
- 权重共享的收益依任务而定（Compositional Transformers §5；ALBERT §4.5）。
- 动态停止并不处处有益（UT §1）。

## 4. 理论：表达能力、算法学习与外推（P§3）

### 4.1 问题

两个问题：循环在原则上能多表达什么（相对于同参数的定深模型和 CoT），以及梯度下降能不能真正学到这些循环算法、能外推多远。

### 4.2 可编程性与模拟

- Looped Programmable Computer：13 层 Transformer 放进外部循环、每圈执行一条指令，即可模拟单指令集计算机，进而实现计算器、线性代数库与带反传的 ICL 算法；权重手工设定。
- Looped Graph Algorithms：参数量与图规模无关的 looped Transformer 可模拟 Dijkstra、BFS、DFS、Kosaraju，有限精度限制可处理的图规模。Looped ReLU MLP、Looped Hypergraph 把构造推广到 ReLU-MLP 与超图。
- Loop-Internalized CoT：循环 L 次时，模拟图灵机所需的上下文窗口和生成 token 数都按 L 倍缩减。

### 4.3 ICL 与优化算法

- Looped ICL：1 层 GPT-2 块循环 20 次，参数不到 10% 达到 12 层模型的 ICL 性能。训练配方是 loss 只算最后 15 次迭代的窗口、加 input injection；去掉 input injection 后，超过训练迭代数时性能恶化。
- 线性注意力下的学习理论：Looped Multi-step GD 证明总体损失的全局极小点实现 L 步预条件 GD 且 gradient flow 可收敛；Looped GD Bypass 把示例数对循环数的指数依赖降到 O(d)；Depth vs Looping ICL 证明 looped 模型对分布偏移可证鲁棒，且只有 looped 模型的损失随深度单调下降。
- Looped Power Method 证明带 LN 的 looped 线性 Transformer 经 GD 收敛到幂法，不带 LN 时学不到。

### 4.4 表达能力、电路复杂度与 CoT

- Latent Thoughts：k 层块循环 L 次在推理任务上接近 kL 层模型，远好于 k 层模型；32 个数相加，1 层循环 12 次 99.6%、1 层 0.0%、12 层 100%；定理：m 次循环可模拟 m 步 CoT。与同 FLOPs 的非循环模型相比，looped 模型困惑度更差，只在推理任务上接近或反超。
- Log-Depth Transformers：中间块重复 Θ(log n) 次即可识别正则语言、判定图连通性，标准猜想下固定深度做不到。
- Padded Looped TC：多项式 padding 加 O(log^d n) 次循环恰好等于 FO-uniform TC^d，polylog 次循环达到 NC；Padded Expressivity Revisited 补充数值精度的作用；Looped CFL Recognition 推广到上下文无关语言，代价是 O(N⁶) padding。
- 与 CoT 的分离：CoT vs Latent Thought 证明迭代 log^k n 次的 latent thought 恰好刻画 TC^k，而带随机解码的 CoT 能做近似计数与采样；Loop Memory-Budget Separation 证明循环状态小的压缩 loop 判定不了 P-完全问题，多项式长度 CoT 可以。
- TMLT 给出第一个 looped 逼近率结果，指出完全权重共享有特有局限，用步数编码调制每步的 RMSNorm 增益。

### 4.5 长度泛化与算法外推

- **共同配方**：循环次数与问题规模挂钩（Looped Length Generalization 的 T(n)；Recursive Latent OOD 随计算图深度增长）、input injection、合适的位置编码（Abacus 嵌入、NoPE、UT Circuit Computation 的门深度编码）。
- **代表数字**：
  - Looped Length Generalization：parity 训练到 20 位，近乎完美地泛化到 40 位以上；
  - Abacus：20 位训练，100 位加法最高 99%；
  - PAR：Qwen2.5-0.5B 上至多 32 步训练，512 步（16 倍）达 95.5%，RLT 为 55.7%，显式 CoT 为 0.8%。
- **loss 放在哪里，表面分歧与对账**：
  - PAR 让第 k 次迭代对齐前 k 步操作后的状态；换成最终答案监督后，外推从 16 倍降到至多 8 倍；去掉状态范数锚定后不到 2.2 倍（PAR 摘要）。
  - Thinking Deeper Not Longer 发现每步监督有害：图可达性 10 跳 OOD，只监督最后一步 84%，每步都用最终答案监督 51%。
  - 两者的"每步监督"目标不同：前者每步的目标是该步应有的中间状态，后者每步的目标都是最终答案。
- **循环次数的伪相关**：Learned Stochastic Stopping 指出"循环次数 = 输入长度"会形成伪相关，随机化循环次数显著降低 OOD 方差。
- **外推上限**：Looped Depth Extrapolation 证明即使在理想化的图连通任务上外推窗口也有限，循环太少传播不够、太多产生假连通；Loop-Think-Generalize 中推理迭代超过 15 次后 OOD 不再提升。

### 4.6 机制分析

- looped 模型学到的是逐圈推进的计算前沿：Inside the Loop 中同设置下 looped 模型每个 seed 都解出排列遍历，等效深度的 untied 模型都解不出；Convergence Selection 测得每圈处理的位置数约为 n_train/T_train，学到的算法由训练长度与循环数的关系决定。
- 不动点：Looped Stability 证明没有 recall 时不动点不能强依赖输入，recall 加外层归一化给出稳定、可外推的区间；Per-Token Fixed Point 中随机深度训练自然产生逐 token 不动点，免训练的"输出稳定即停"平均只需 4.94 圈，比固定 8 圈少 38%；Spectral Margins 指出 pre-LN 不保证压缩映射。
- overthinking 的拆解（Compute Not Retain）：第 32 圈训练到全对的模型，到第 64 圈只保留 22%；sampled-prefix 目标保留 99.8%，截断梯度对保留没有帮助；答案能保留不等于状态能复用。
- 学习式停止：Halting Gate Diagnosis 认为失败来自联合训练扭曲的轨迹，固定先验深度监督加事后读出常常不差；UT Needs Memory 发现默认 ACT 初始化陷入浅停平衡。

### 4.7 局限

- 构造性结果的权重手工设定，能否学到是另一回事；Padded Looped TC 明确把"transformer 能在多大程度上学会使用循环层"列为开放问题。
- 学习理论以线性注意力、高斯数据为主（Looped Multi-step GD 的开放问题）。
- 受控实验规模小，Loop-Think-Generalize 自述能否推广到现代 LLM 尚未验证。

## 5. LLM 规模的循环语言模型（P§4）

### 5.1 两个原型：Huginn 与 Ouro

- **Huginn**（2025-02，3.5B，800B token）：
  - 目的：把循环当作 CoT 之外的测试时计算扩展，"does not require any specialized training data, can work with small context windows"（摘要）。
  - 结构：prelude 2 层、循环块 4 层、coda 2 层；初始状态随机，每步把 prelude 输出 e 与状态拼接后经线性 adapter 注入；sandwich 归一化。作者称 sandwich 归一化"is required to train the recurrence at scale"，拼接注入"works best at scale"（§3.2）。
  - 训练：每个序列从 log-normal Poisson 分布采样循环次数（均值 32），只回传最后 8 次，只在最后一步算 loss（§3.2、§3.3）。
  - 失败记录：一次训练隐状态的 token 间相关趋近 1 而塌缩，另一次模型学会忽略循环状态，1 次与 32 次循环的困惑度一样；修复是回到 sandwich 归一化并降低学习率（§4.3）。
  - 数字：同设置 180B token 时，定深基线 GSM8K CoT 1.82 / 2.20，循环模型 r = 32 时 9.02 / 10.24；800B token、r = 32 时 34.80 / 42.08，r = 1 时 0 / 0（表 4）。
  - 推理：零样本的 KL 收敛早退、KV cache 共享、用上一 token 终态热启动、少循环起草多循环验证的自投机解码（§6）。
- **Ouro**（2025-10，1.4B / 2.6B，7.7T token）：
  - 目的：固定参数预算下的动态计算与参数效率，"loop depth as a third scaling axis beyond model size and data"（§1）。
  - 结构：整个层栈循环（1.4B 为 24 层、2.6B 为 48 层），没有 prelude / coda，不做 input injection，每步都出 logits。
  - 训练：T_max = 4，每步 loss 按退出分布加权，加熵正则（等价于均匀先验的 KL）防止退出概率塌缩到最后一步；第二阶段冻结 LM、只用"再循环一次 loss 改进多少"的标签训练退出门（§3.3、§3.4）。
  - 稳定性：初始 8 步循环出现 loss spike 与梯度振荡，降到 4 步；batch 从 4M 增到 8M token；β 从 0.1 降到 0.05；循环模型需要更小的学习率（§4.3）。
  - 数字：作者称 1.4B 与 2.6B 在多数基准上与 4B、8B 标准 Transformer 相当；base 模型 T = 4 时 1.4B 对 Qwen3-4B-Base 的 GSM8K 78.92 对 72.86、MATH500 82.40 对 59.60（子方向转述的表格）。训练外的 5–8 步外推时性能下降（§5.3）。
  - 机制：循环不增加知识容量（循环与不循环都约 2 bits/参数），但提升知识组合与多跳推理（§6）。
  - 后训练：DAPO、GRPO 都没有超过 SFT，原因之一是 vLLM / SGLang 的固定执行路径不支持可变深度（§4.5）。
- **控制变量对比**：Looped Done Right I 在 730M 存储参数、336B token 下比较两种原型（都是 112 个逻辑层），prelude / 循环块 / coda 结构的 MATH500 32.80、GSM8K 62.02，整栈循环为 20.80、54.97；8B-A0.8B MoE 上前者也基本全胜。How to Loop 的结论依预算而定：参数预算固定时整模型循环最好，训练 FLOPs 受限时中段循环更划算（摘要）。

### 5.2 2026 年的从零预训练与工业模型

- **工业模型**：Nanbeige4.2-3B（整栈两遍，28T token）、Dory1.0-4B（中间 40 层循环 1–4 次，6T token）、Loopie（逐层两次的 20B-A2B MoE，约 3.5T token）、IQuest-Coder-V1 的 40B Loop 变体、SenseNova-Loop-9B（模型卡）。训练时的循环次数都只有 2–4，远低于 Huginn 的均值 32。
- **Dory1.0-4B 的分阶段做法**：先不循环训练约 4.5T token，再在 k ∈ {1, 2, 3, 4} 中均匀采样训练约 1.465T token，只回传最后一次循环；后训练按题目难度把难题分到更多循环；12 个基准平均 1 / 2 / 4 次循环为 35.17 / 39.67 / 40.60，Qwen3.5-9B 为 32.21（子方向转述的全文表格）。摘要称两次及以上循环时平均超过 Qwen3.5-9B、Gemma 4 12B、Gemma 4 26B-A4B，且只缓存最后一次循环的 KV，KV 占用与不循环模型相同。
- **弹性深度**：一个 checkpoint 服务多档计算预算成为目标（Dory1.0-4B、ELR、LoopFormer）。ELR 摘要称 1 次循环与同尺寸基线持平。
- **稳定化的结构**：Parcae 把注入写成负特征值的离散线性系统以约束谱半径，1.3B、100B token 时困惑度 11.42 对 Transformer 11.95；LOOM 用残差缩放、重注入输入嵌入、每个 loop 独立 router，让循环 MoE 稳定到 9–12 次。
- **从零训练的小成本复现**：OrbitLM 以 Ouro 约 4% 的 token 得到 Ouro 式收益，报告退出门的 KL 系数要加大并 warmup，否则退出门塌缩到第一步。
- **HRM-Text 路线**：Mimir 是基于 HRM-Text 的 1.78B 循环深度语言模型，L、H 两组层交替循环，摘要称其在 20 个基准的英语、丹麦语、数学与代码平均上超过 Ouro 1.4B 与 2.6B。

### 5.3 从预训练模型改造

- Relaxed Recursive：把 Gemma 2B 的 18 层折成 9 层循环 2 次，每次循环配一个用"原权重 − 共享权重"截断 SVD 初始化的 LoRA；递归 Gemma 1B（15B token uptrain）平均 51.7%，超过 TinyLlama 1.1B 的 43.3%、Pythia 1B 的 48.8%；rank 512 的 Relaxed 版 58.4%，原 Gemma 2B 为 58.6%。论文的 2–3 倍吞吐来自 oracle 早退下的模拟。
- Retrofitted Recurrence：删去预训练模型中段若干层，接上 Huginn 式循环块，循环均值按课程升到 32，只回传最后 8 次；先用通用数据"healing"再训数学数据。OLMo train 32 / test 32 时 GSM8K 51.6，同数据后训练的非循环基线为 35.3；但只用 1 次循环时只有 10.4。AdamW 在循环模型上出现 loss spike 直至 NaN，换 Muon 后稳定。
- ETD：按层间角距离在 OLMo-2 1B 中切出 4 层 think 块，只在 50B token 的 mid-training 阶段改造，k = 5 时 GSM8K 44.05 → 56.56；MATH 在 k = 3 时最高，k = 4、5 反而低于基线。
- UpLoop Gated 在选定层就地循环并给残差分支加门；UpLoop Upcycling 先训浅模型、复制层加深、再共享中段循环，不增加预训练计算。
- 共同经验：需要 healing 或蒸馏阶段；收益集中在数学与推理，知识类任务几乎不涨（ETD；Ouro §6）。

### 5.4 token 级自适应深度

- **训练的路由**：MoR 首尾层独立、中段循环，expert-choice router 每个递归深度选 top-k token，配逐深度 KV 缓存；16.5e18 FLOPs 下 167M 的 MoR NLL 2.7511、few-shot 43.1，315M 的普通模型为 2.7824、42.3。ITT、TaH、Dr.LLM 用 router 或 decider 只让部分 token 多算。
- **学习的退出分布**：Ouro 的退出门需要熵正则加均匀先验；Ouro 报告专门训练的门比用相邻步隐状态差做阈值只好 1–2%。
- **零样本判据**：Huginn 用相邻步 KL；Two-Scale Dynamics 的二阶差分早退优于 KL 早退；Per-Token Fixed Point 发现随机深度训练本身就产生可读的收敛信号。
- **节省能否兑现**：Halting Heads Compute 指出批量生成时整批要等最慢的 token，停止头报告的节省可能被高估；Continuous Depth Batching、Relaxed Recursive 的 depth-wise batching、Late Entry 是把节省变成吞吐的系统方案。

### 5.5 循环到底值多少：scaling law 与等预算比较

- **结论依比较口径而定**：
  - Iso-Depth：等效深度固定时，一次循环约值 0.46 个独立块（φ = 0.46）；r = 4 时 410M 循环模型与 580M 不循环模型相当，但训练成本相当于 1B 不循环模型；截断反传把 φ 降到 0.38，作者认为"the loop mechanism is poorly trained under truncation, even though validation loss decreases"（摘要）。
  - Loopie 摘要："for N times the pre-training compute, adding N times the parameters usually beats looping N times"；它按实测 step 时间匹配时胜过 30B-A3B。
  - Parcae 在参数与数据都匹配时胜过 Transformer，并给出最优循环次数与数据随计算一起增长的 scaling law。
  - SMELT 在 FLOPs、非嵌入参数与 KV 都匹配时，在计算最优前沿上省 6.8–18.0% 训练 FLOPs。
  - Looped MoE Scaling 估计稀疏约带来 3 倍激活参数效率、递归约带来 2 倍总参数效率。
- **截断反传**：Truncate or Not 在约 600 次训练中发现等计算下少循环加完整 BPTT 一致优于截断，模型规模也可调时两次完整训练的循环最好，比计算最优的不循环模型少约 27% 非嵌入参数、多 8% 训练计算（摘要）；Lost Gradient 测得 Ouro 4 圈只回传 2 圈时仍丢失最终输出梯度的 81%；Backprop Depth vs Updates 发现短反传窗口的优势随预算增大而消失。
- **循环次数调度**：Loop-Count Schedules 在 46M–110M 模型上发现采样范围包含 R = 1 时残差门塌缩、后续循环退化成小修正；R ~ U{2, 3, 4} 达到 2.909 nats，参数匹配的普通模型为 2.951。
- **动力学**：STARS 用 Jacobian 谱半径正则让深度外推退化更少；Loop-μP 把残差分支乘 1/N，使学习率可在不同循环数之间迁移；Looped Mechanistic Analysis 发现循环块内每层各自收敛到不动点。

### 5.6 后训练

- Ouro 的标准 RLVR 没有超过 SFT（§4.5）。
- RLTT 把奖励分配到整条潜轨迹，在 Ouro-Thinking 上比 GRPO 高 5.8% / 10.9%（摘要）；LoopRPT 在潜迭代步上做强化预训练。
- Dory1.0-4B 的难度感知循环课程：摘要称它把难题分到更深的循环。

### 5.7 推理效率

- **KV cache**：
  - Huginn：缺失的 KV 用该 token 最深一步的 cache 代替；固定预算 k 时第 i 步写第 i mod k 个槽位（§6.2）。
  - Ouro：prefill 阶段四步各自需要 KV，复用会让 GSM8K 掉 10 分以上；decode 阶段只留最后一步的 KV 时 GSM8K 78.85（完整 78.92），只留第一步时 18.73（表 14）。
  - Dory1.0-4B 只缓存最后一次循环；MoR 有逐深度缓存与只缓存第一次递归两种；MELT 让各循环共用每层一个门控更新的 cache。
- **并行化**：PLT 的跨 loop 并行让循环模型延迟接近不循环模型；Recurrent-Depth Parallel Sampler 用 diffusion-forcing 采样，免训练最多 5 倍加速；Late Entry 让新 token 只参加最后 K 遍，Ouro 5.2 倍、Huginn 8.4 倍。
- **自投机解码**：少循环起草、多循环验证（Huginn §6.4、Dory1.0-4B、UpLoop Gated）。

### 5.8 局限

- Huginn 自述只有一次大规模训练，学习率从未降温（§5）。
- Ouro 超出训练深度后下降，RL 后训练受推理引擎限制（§5.3、§4.5）。
- 等计算下循环是否划算没有定论，结论随比较口径变化（§5.5）。
- 改造后的模型在 1 次循环时远低于原模型（Retrofitted Recurrence）。

## 6. 递归推理模型与不动点模型（P§5）

### 6.1 问题

用几百万参数的网络反复递归，解 Sudoku-Extreme、Maze-Hard、ARC-AGI 这类需要长串行计算的谜题，只用约 1000 个训练样本加大量数据增强。

### 6.2 演进

- **HRM**（2025-06，27M）：高低两个 4 层模块按两个时间尺度递归；每个 segment 只有最后一次高、低层更新带梯度（1-step 梯度，来自 DEQ 的近似）；最多 16 个 segment 的 deep supervision，状态在 segment 之间 detach，每段一次优化步；Q-learning 训练的停止头。论文报告 ARC-AGI-1 40.3%。
- **复现与拆解**：ARC Prize HRM Analysis 在 semi-private 集上测得 ARC-AGI-1 32%；把高低两级换成同尺寸 Transformer 差距约 5 个百分点以内，外循环从 1 到 2 提升 13 个百分点；HRM Misconceptions、Dissecting HRM 也发现高层模块或层级结构不必要；TRM on ARC-AGI-1 发现 puzzle ID 换成空白或随机后准确率为 0。
- **TRM**（2025-10，5M–19M）：单个 2 层网络，答案状态 y 与潜状态 z；每个 supervision step 内做 T = 3 次递归，前 2 次无梯度、最后 1 次完整回传；EMA 0.999。ARC-AGI-1 44.6%、ARC-AGI-2 7.8%（pass@2）、Sudoku-Extreme 87.4%。消融：换回 1-step 梯度降到 56.5%，去掉 EMA 79.9%，分开两个网络 82.4%。
- **2026 年的改进**：
  - 算子：URM 的 ConvSwiGLU（ARC-AGI-1 53.8%，pass@1）、TRM Mamba-2 Hybrid、SE-RRM 的符号置换等变、InfiLoop 的循环原生残差（测试时 2 万步以上）；
  - 状态：STRM 用一个多速率 EMA 状态代替两个状态；
  - 训练：What Limits RRMs 的配方是中等梯度视界（只回传最后 2 个高层循环中各自最后 2 个低层循环）、大物理 batch（梯度累积不能替代）、受控的状态更新幅度，13.6M 参数 Sudoku 98.41%、ARC-AGI-1 59.5%（pass@2）、Arithmetic OOD 71.2%（最强基线 36.2%），并称"An explicit hierarchical architecture is not needed"（摘要）；DRM 用离散加噪课程代替 deep supervision；CGAR 用递归深度课程提速；
  - 测试时：PTRM 每步加噪声跑多条轨迹，GAR 对停止头拒绝的题重采样答案状态，Recursive Finish Computing 把步数从 16 延长到 512 后 Sudoku 准确率继续上升。

### 6.3 隐式与不动点模型

- Implicit LM：隐式 Mamba2 / Llama 沿深度迭代到不动点，phantom gradient 训练，做到 1.3B、207B token，理论上隐式 SSM 能实现 RNN 的非线性状态转移。
- FPRM：残差与注入用耦合标量保证有界与收缩，加阻尼，残差收敛即停；7M 参数在 Sudoku-Extreme、Maze-Hard、ARC-AGI-1 上超过 TRM，不需要层级。作者自述已停止的样本仍留在 batch 中，计算节省还没有兑现。
- CMM、SFPRM、Attractor Models 从收缩约束、超球面状态、隐式求解器三个方向保证收敛。

### 6.4 争议与局限

- 层级是否必要：ARC Prize HRM Analysis、HRM Misconceptions、TRM 消融、Dissecting HRM、What Limits RRMs 都认为不必要；Nested Shared-Operator 在嵌套设置下也没有发现一致收益。
- 成绩的来源：ARC-AGI 成绩依赖 puzzle ID 的转导设置、数据增强与投票（ARC Prize HRM Analysis；TRM on ARC-AGI-1）。
- 深度是浅还是没跑完：TRM on ARC-AGI-1 发现精度主要在第一次递归获得，TRM Policy Improvement 称前向次数可减少 18 倍；Recursive Finish Computing 与 InfiLoop 则发现继续迭代还在提升。
- 口径不统一：URM 报 pass@1，多数报 pass@2；public eval 与 semi-private 的数字不能直接比较。

## 7. 语言以外：视觉、扩散、具身与组合优化（P§6）

- **视觉推理**：LoopViT 用注意力加 ConvGLU 的循环块解视觉化的 ARC，只监督最终输出，推理时熵低于阈值即停，18M 参数 ARC-AGI-1 65.8%（pass@2，子方向转述）；LoopSight 把预测状态与计算状态分离；ViTRM 把 TRM 用于图像分类。
- **扩散与重建**：FPDM 在 DiT 中放一个隐式层并跨去噪步复用上一步的解；Dooop 用教师块初始化共享块，把预训练 DiT 改造成循环模型；PaTh 用递归 Thinker 经 ControlNet 驱动冻结的扩散模型；LoopMR 用单个 Restormer 块循环做 MRI 重建。
- **具身与 RL**：
  - RD-VLA：Qwen2.5-0.5B VLM 后接 Huginn 式的 prelude / 权重共享核心 / coda 动作头，核心通过门控交叉注意力读 VLM 特征；训练时循环次数从 log-normal Poisson 采样，截断反传；LIBERO 平均成功率 1 / 2 / 4 / 8 / 12 次迭代为 8.4 / 40.5 / 84.1 / 92.6 / 93.0%，相邻两次迭代输出的动作块平方差低于阈值即停止时 92.5%、平均 7.93 次迭代（表格，HTML 全文）。摘要称与基于推理的 VLA 相比推理最多快 80 倍。
  - LoopedWAM 是 6 块共享核心的世界动作模型，弹性自蒸馏，摘要报告 LIBERO 96.1；TRP 把 TRM 式递归用于行为克隆策略；Looped Actor 把 FPRM 核心用于 RL 策略；HRM-Agent、TRC 用于动态迷宫与最优控制。
- **图与组合优化**：TRMP 把 TRM 训练流程用于消息传递网络，可迁移到更大实例；Recursive CO 把 graph-aware TRM 用于 TSP。

## 8. 最初的建模思路与当前做法

不变的部分：权重在深度上共享、推理时深度可变、"难的输入多算"的自适应计算思想。变化见下列各维度，"最初"指 2016–2019 年的 ACT、UT、DEQ，"当前"指 2025–2026 年的工作。

- **为什么要循环**：
  - 最初：UT 为了循环的归纳偏置、长度泛化与计算通用性（UT §1、附录 B）；ACT 为了让"思考步数"与输入长度解耦；DEQ 为了无限深度下的常数显存。ALBERT 一支把共享当作省参数手段。
  - 当前：主要目的是测试时计算扩展，作为 CoT 之外"在潜空间思考"的方式（Huginn §2）；以及固定参数下的参数效率（Ouro §1）、一个 checkpoint 的弹性部署（Dory1.0-4B、ELR）。理论上，"计算通用"被重新表述为循环次数与复杂度类的精确对应（Padded Looped TC、CoT vs Latent Thought）。
- **循环什么**：
  - 最初：UT 的编码器只有一个块，整个块循环。
  - 当前：多层块循环，并常保留不循环的首尾层（Huginn 的 2 / 4 / 2；Dory1.0-4B 的 16 / 40 / 16），理由是定深模型首尾层与中间层功能不同（Huginn §3.1）；也有整栈循环（Ouro）和逐层重复（Loopie）。哪种更好依比较口径而定（Looped Done Right I；How to Loop）。
- **输入怎样进入循环**：
  - 最初：UT 只在第一步用输入嵌入，之后每步加位置与步数嵌入。
  - 当前：每步重新注入输入成为多数做法（Huginn、Parcae、Dory1.0-4B），理论依据是没有注入时不动点不能强依赖输入（Looped Stability），以及注入恰好是 Halpern 迭代（Sparrow）。步数嵌入被 Huginn 认为妨碍外推（Remark 3.1），但 TMLT、LoopFormer 又用步数或步长去调制每次循环。Ouro 与 ETD 不注入；Looped Done Right I 发现注入主要帮助知识检索，在中段 loop 会让定量推理变差。
- **深度怎么决定**：
  - 最初：UT 逐位置 ACT，训练时由 ponder cost 推着少算。
  - 当前：训练时随机采样循环次数（Huginn、Dory1.0-4B），或固定 2–4 次（工业模型）；推理时零样本收敛判据（Huginn、FPRM）、熵正则的退出门（Ouro）、token 路由（MoR）。ACT 式停止的作用受到质疑：UT Needs Memory 的浅停陷阱、Halting Gate Diagnosis 的轨迹扭曲、ARC Prize HRM Analysis 中与固定步数只差几个点。
- **梯度怎么回传**：
  - 最初：UT 对几步循环完整 BPTT；DEQ 隐式微分。
  - 当前：截断反传为主（Huginn 回传最后 8 次、Dory1.0-4B 只回传 1 次），递归推理模型用 1-step 或"只回传最后一次递归"（HRM、TRM）。2026 年的等计算研究质疑截断（Truncate or Not、Iso-Depth、Lost Gradient），理论上则证明 polylog 的反传窗口在约束下够用（Sparrow）。
- **监督放在哪里**：
  - 最初：只在最后的输出上。
  - 当前：每步都有 loss（Ouro 按退出概率加权）；deep supervision 外循环（HRM、TRM，复现分析认为这是主要驱动因素）；每步对齐中间状态的目标（PAR、RELAY）。
- **规模与起点**：
  - 最初：base 级 seq2seq，从零训练。
  - 当前：3.5B–40B 参数、最多 28T token 的预训练（Nanbeige4.2-3B）；从预训练模型改造与 upcycling（Relaxed Recursive、Retrofitted Recurrence、ETD、UpLoop）；先不循环训练再开启循环（Dory1.0-4B）。
- **怎样比较**：
  - 最初：与同参数 Transformer 比（UT 表 7 "All base results have the same number of parameters"）。
  - 当前：同参数、同 FLOPs、同等效深度、同实测 step 时间几种口径并存，结论随口径变化（§5.5）。
- **推理系统**：
  - 最初：没有讨论。
  - 当前：KV cache 共享、depth-wise batching、跨 loop 并行、自投机解码，以及支持可变深度的推理引擎成为必要组件（§5.7；Ouro §4.5）。

## 9. 怎样训练一个循环 Transformer

本节把文献中的训练做法按决策顺序整理；每条做法后注明出处。

### 9.1 先确定起点与目标

- **起点**：
  - 小规模算法或谜题任务，从零训练：参考 Looped ICL、Looped Length Generalization、TRM、FPRM；
  - LLM 从零预训练：参考 Huginn、Ouro、Parcae、Dory1.0-4B；
  - 改造已有 LLM：参考 Relaxed Recursive、Retrofitted Recurrence、ETD、OrbitLM 的 Qwen3-1.7B 改造。
- **目标**决定后面的选择：
  - 要外推到训练外的深度或更难的问题：随机循环次数、input injection、收敛停止（§9.3、§9.2）；
  - 要一个 checkpoint 服务几档预算：在小集合中随机采样循环次数（Dory1.0-4B），不追求训练外外推；
  - 要固定预算下的最好质量：少量固定循环加完整 BPTT（Truncate or Not），并用对应口径与基线比较（§5.5）。

### 9.2 结构

- **循环单元**：
  - prelude + 中段循环块 + coda 是 LLM 规模最常见的形式（Huginn、Parcae、Dory1.0-4B、MoR），控制变量实验中优于整栈循环（Looped Done Right I）；
  - 参数预算紧时整模型循环更好（How to Loop）；
  - 改造预训练模型时，循环块取中段层（Retrofitted Recurrence 删去中段若干层再循环；ETD 按层间角距离选层）。
- **input injection**：
  - 拼接后接线性 adapter（Huginn；Retrofitted Recurrence 中相加 adapter 的评测精度相近但训练损失更高）；
  - 需要控制稳定性时，用负特征值的线性注入约束谱半径（Parcae），或相加后归一化（Dory1.0-4B）；
  - 改造时可用单个标量混合输入与上一状态，初始化接近只看输入（OrbitLM 的 w 初始化 0.99）。
- **初始状态**：随机高斯（Huginn、Retrofitted Recurrence），配合每步注入，目的是收敛到与初始化无关的稳态（Huginn §3.1，引 Path Independence）。
- **归一化**：
  - Huginn、Ouro 用 sandwich 归一化，Huginn 称它是大规模训练所必需；
  - OrbitLM 报告 post-norm 与 sandwich 都会停在 loss 约 7.4，pre-norm 与其"Ouro-norm"可稳定训练；
  - Dory1.0-4B、SFPRM 用 nGPT 的 L2 归一化保证状态有界；PAR 每次迭代把状态缩放回第一次迭代的范数；
  - 各家结论不一致，见 `issues.md` → ISSUE-012。
- **放松完全共享**：每次循环配 LoRA（Relaxed Recursive）、步数调制归一化增益（TMLT）、MoE 让每次循环用不同专家（Sparse Looped Layers；LOOM 的每 loop 独立 router）。

### 9.3 循环次数

- **随机采样**：
  - Huginn：τ ~ N(log r̄ − σ²/2, σ)，r ~ Poisson(e^τ) + 1，r̄ = 32、σ = 1/2，重尾；每个 micro-batch 采一次并在 worker 间同步（§3.3、§4.1）；
  - Dory1.0-4B：k ∈ {1, 2, 3, 4} 均匀采样，抽签在数据并行副本间同步；
  - Loop-Count Schedules：采样范围不要包含 1，R ~ U{2, 3, 4} 最好；
  - Parcae：按序列而不是按 micro-batch 采样，缓解训练后期的 loss spike。
- **课程**：改造时循环均值按课程升到目标值（Retrofitted Recurrence 的线性或 1-sqrt 课程）；Dory1.0-4B 先不循环训练再开启循环；CGAR 对递归深度做课程。
- **与问题规模挂钩**：算法任务中循环次数随长度或计算图深度增长（Looped Length Generalization、Recursive Latent OOD），但要防止循环次数与长度的伪相关，可在长度附近随机扰动（Learned Stochastic Stopping）。
- **稳定性约束**：Ouro 从 8 步降到 4 步才稳定；工业模型训练时只用 2–4 次。

### 9.4 梯度

- **截断反传**：只回传最后 k 次，显存与反传计算与采样到的循环次数无关（Huginn k = 8；Parcae ⌈μ_rec/2⌉；Dory1.0-4B k = 1）。
- **随机起点截断**：先无梯度跑随机步数，再有梯度跑随机步数（DT-Recall 的 progressive loss；Looped Stability）。
- **小模型递归**：前 T−1 次无梯度、最后一次完整回传（TRM），优于 1-step 梯度（TRM 消融 56.5% 对 87.4%）；What Limits RRMs 用中等梯度视界。
- **反对截断的证据**：等计算下少循环加完整 BPTT 一致更好（Truncate or Not）；截断降低 φ（Iso-Depth）；截断丢失的梯度比例很高（Lost Gradient）。
- **隐式微分**：DEQ 一支与 Implicit LM 用隐式微分或 phantom gradient，前提是映射收敛（DEQ §3.2）。

### 9.5 loss 放在哪些迭代上

- **只在最后一步**：Huginn、Latent Thoughts、Looped Length Generalization（每个样本在自己的 T(n) 上）。
- **最后一段窗口**：Looped ICL 只算最后 15 次迭代的窗口。
- **每步加权**：Ouro 按退出分布加权并加熵正则；不加熵正则时退出概率塌缩到最后一步（Ouro §3.3）。
- **deep supervision 外循环**：HRM、TRM 每个 supervision step 一次 loss、一次优化步，状态 detach 后传给下一步；复现分析认为这是递归推理模型成绩的主要来源（ARC Prize HRM Analysis）。
- **每步对齐中间目标**：有中间状态标签时用进度对齐目标（PAR、RELAY、Recursive Latent OOD）；不要让每一步都去拟合最终答案（Thinking Deeper Not Longer 的 84% 对 51%）。
- **状态尺度**：尺度不变的读出让逐圈 CE 看不到状态范数，需要尺度可见的读出、范数惩罚或圈间归一化（Readout Blind Spot）。

### 9.6 自适应深度

- **先用零样本判据**：随机深度训练的模型可以直接用相邻步 KL 或输出稳定性停止（Huginn §6.1；Per-Token Fixed Point），Ouro 中隐状态差阈值与专门训练的门只差 1–2%。
- **学习退出门**：熵正则加均匀先验，然后冻结 LM 单独训练门（Ouro）；KL 系数要 warmup（OrbitLM）；ACT 的停止偏置要初始化为"深"（UT Needs Memory 初始化为 −3）。
- **token 路由**：expert-choice 路由要处理训练时的因果泄漏（MoR 用辅助损失）。
- **兑现节省**：需要 depth-wise batching 或 late entry（Continuous Depth Batching；Late Entry），否则批量生成时节省可能是虚的（Halting Heads Compute）。

### 9.7 稳定性：症状与已报告的处理

- **隐状态的 token 间相关趋近 1、训练停滞**（Huginn Bad Run 1）：加可学习的归一化与嵌入缩放、用 sandwich 归一化、降低学习率（Huginn §4.3）。
- **模型忽略循环状态，多循环不提升**（Huginn Bad Run 2）：同上，回到 sandwich 归一化并把峰值学习率降到 4 × 10⁻⁵。
- **loss spike、梯度振荡**：减少训练循环次数、增大 batch（Ouro 8 → 4 步、4M → 8M token）；AdamW 换 Muon（Retrofitted Recurrence）；约束注入的谱半径（Parcae：发散的训练学到 ρ(Ā) ≥ 1）；Jacobian 谱半径正则（STARS）；残差乘 1/N（Loop-μP）。
- **退出门塌缩**：到最后一步时加熵正则（Ouro）；到第一步时加大 KL 系数并 warmup（OrbitLM）。
- **残差门塌缩、后续循环只做小修正**：采样循环次数时不要包含 1（Loop-Count Schedules）。
- **状态范数增长**：圈间归一化或范数锚定（Readout Blind Spot；PAR）。
- **种子间方差大**：大物理 batch、受控的状态更新、整条轨迹共享 dropout mask（What Limits RRMs）；EMA（TRM、Looped Length Generalization）。
- **初始化**：小初始化（Huginn 用 Takase 等人的方案，方差 2/(5h)，输出投影按有效层数缩小；Loopie 的 SmallInit）。

### 9.8 三套参考配方

- **小规模算法任务**（Looped ICL、Looped Length Generalization、DT-Recall）：
  - 1–3 层共享块，input injection；
  - 循环次数与问题规模挂钩并加随机扰动，或用 progressive loss；
  - loss 放在最后一步或最后一段窗口，有中间标签时用进度对齐目标；
  - 推理时按置信度或收敛停止。
- **LLM 从零预训练**（Huginn、Parcae、Dory1.0-4B）：
  - prelude / 中段循环块 / coda，拼接或受约束的注入，sandwich 或 L2 归一化；
  - 随机循环次数（重尾分布或小集合均匀采样），截断反传或完整 BPTT 按预算取舍（§9.4）；
  - 小初始化、较低学习率、大 batch；
  - 可以先不循环训练大部分 token，再开启循环（Dory1.0-4B）；
  - decode 阶段只缓存最后一次循环的 KV。
- **改造已有 LLM**（Retrofitted Recurrence、Relaxed Recursive、ETD）：
  - 取中段层作循环块，可删去部分中段层；
  - 共享块用平均或逐步选取的原层初始化，每次循环配截断 SVD 初始化的 LoRA；
  - 先 healing 或蒸馏，再上目标数据；循环均值按课程增加；
  - 改造后 1 次循环的质量会大幅下降，测试时要用足循环（Retrofitted Recurrence）。

### 9.9 Huginn 式训练步骤

下面是 Huginn §3 与 Retrofitted Recurrence 训练过程的伪代码，r̄、σ、k 取 Huginn 主模型的值：

```text
for batch x in data:
    r ~ LogNormalPoisson(mean=r̄=32, σ=0.5)      # 每个 micro-batch 一次，各 worker 同步
    e = prelude(x)                                 # prelude 每步都有梯度，因为 e 每步注入
    s = randn_like(e) * σ_s                        # 随机初始状态
    with no_grad:
        for i in 1 .. r-k:  s = core(adapter(concat(s, e)))
    for i in r-k+1 .. r:    s = core(adapter(concat(s, e)))   # 只回传最后 k=8 次
    loss = cross_entropy(coda(s), next_tokens(x))  # 只在最后一步
    loss.backward(); optimizer.step()
```

## 10. 代表性代码与权重

- **起源与 UT**：

  | 仓库 | 对应论文 | 内容 |
  |---|---|---|
  | [tensorflow/tensor2tensor](https://github.com/tensorflow/tensor2tensor) | UT | 原始 UT 与 ACT 实现（TensorFlow） |
  | [locuslab/deq](https://github.com/locuslab/deq) | DEQ | DEQ 与 Jacobian 正则 |
  | [aks2203/deep-thinking](https://github.com/aks2203/deep-thinking) | DT-Recall | recall 与 progressive loss |
  | [shawntan/SUT](https://github.com/shawntan/SUT) | SUT | 稀疏 UT 与 stick-breaking 停止 |
  | [RobertCsordas/moeut](https://github.com/RobertCsordas/moeut) | MoEUT | MoE 化的共享层 UT |

- **理论与受控实验**：

  | 仓库 | 对应论文 | 内容 |
  |---|---|---|
  | [Leiay/looped_transformer](https://github.com/Leiay/looped_transformer) | Looped ICL | 截断 loss 窗口加 input injection 的 ICL 训练 |
  | [UW-Madison-Lee-Lab/looped-tf](https://github.com/UW-Madison-Lee-Lab/looped-tf) | Looped Length Generalization | 循环次数随长度变化的长度泛化 |
  | [mcleish7/arithmetic](https://github.com/mcleish7/arithmetic) | Abacus | Abacus 嵌入加循环的算术 |
  | [kevin671/tmlt](https://github.com/kevin671/tmlt) | TMLT | 步数调制归一化 |
  | [Hsun-Yu/looped_stopping](https://github.com/Hsun-Yu/looped_stopping) | Learned Stochastic Stopping | 随机循环次数与 RL 停止 |

- **LLM 规模**：

  | 仓库 | 对应论文 | 内容 |
  |---|---|---|
  | [seal-rg/recurrent-pretraining](https://github.com/seal-rg/recurrent-pretraining) | Huginn | 预训练代码、数据配方与并行采样器 |
  | [tomg-group-umd/huginn-0125](https://huggingface.co/tomg-group-umd/huginn-0125) | Huginn | 3.5B 权重 |
  | [ByteDance/Ouro-1.4B](https://huggingface.co/ByteDance/Ouro-1.4B) | Ouro | 权重；项目页 ouro-llm.github.io |
  | [raymin0223/mixture_of_recursions](https://github.com/raymin0223/mixture_of_recursions) | MoR | 路由、KV 策略与 360M checkpoint |
  | [mcleish7/retrofitting-recurrence](https://github.com/mcleish7/retrofitting-recurrence) | Retrofitted Recurrence | 改造代码，权重在 HF collection |
  | [ai-forever/OrbitLM](https://github.com/ai-forever/OrbitLM) | OrbitLM | Ouro 式训练配方与改造 |
  | [kschwethelm/looped-lm-scaling](https://github.com/kschwethelm/looped-lm-scaling) | Iso-Depth | 等效深度的 scaling law 实验 |
  | [NVIDIA Dory1.0-4B](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory1.0-4B-BF16) | Dory1.0-4B | 权重（另有 NVFP4、MXFP8、GGUF） |

- **递归推理与应用**：

  | 仓库 | 对应论文 | 内容 |
  |---|---|---|
  | [sapientinc/HRM](https://github.com/sapientinc/HRM) | HRM | 官方实现 |
  | [SamsungSAILMontreal/TinyRecursiveModels](https://github.com/SamsungSAILMontreal/TinyRecursiveModels) | TRM | 官方实现（已归档） |
  | [UbiquantAI/URM](https://github.com/UbiquantAI/URM) | URM | ConvSwiGLU 递归模型 |
  | [nilskiKonjIzDunava/fprm](https://github.com/nilskiKonjIzDunava/fprm) | FPRM | 不动点循环与收敛停止 |
  | [microsoft/implicit_languagemodels](https://github.com/microsoft/implicit_languagemodels) | Implicit LM | 隐式语言模型 |
  | [WenjieShu/LoopViT](https://github.com/WenjieShu/LoopViT) | LoopViT | 循环 ViT 解视觉 ARC |
  | [rd-vla/rd-vla](https://github.com/rd-vla/rd-vla) | RD-VLA | 循环深度动作头 |

## 11. 横向趋势

- **目的从归纳偏置转向测试时计算与参数效率**：UT、Deep Thinking 以外推为目标；Huginn、Ouro、Dory1.0-4B 以测试时计算、参数效率与弹性部署为目标。
- **循环单元从单块变成多层块加不循环的首尾层**：Takase-Kiyono Sharing、MoEUT、Huginn、Dory1.0-4B、MoR；控制变量比较见 Looped Done Right I、How to Loop。
- **input injection 从可选变成默认**：TrellisNet、DT-Recall、Huginn、Parcae；理论依据来自 Looped Stability、Sparrow。
- **训练时随机循环次数，推理时按收敛或预算停止**：DT-Recall、Huginn、Dory1.0-4B、Per-Token Fixed Point、FPRM。
- **工业模型进入，但循环次数很小**：Nanbeige4.2-3B、Dory1.0-4B、Loopie、IQuest-Coder-V1、SenseNova-Loop-9B 都只循环 2–4 次。
- **"循环值多少"成为独立问题**：Iso-Depth、Parcae、SMELT、Looped MoE Scaling、Truncate or Not、Loopie 在不同口径下给出不同答案。
- **截断反传受到系统检验**：Truncate or Not、Lost Gradient、Backprop Depth vs Updates、Sparrow。
- **循环与 MoE 合流**：MoEUT、SUT、Sparse Looped Layers、SMELT、LOOM、Loopie。
- **递归推理模型去层级化**：HRM → TRM → What Limits RRMs、FPRM、STRM。
- **推理系统围绕可变深度重写**：Continuous Depth Batching、Late Entry、PLT、MELT、Recurrent-Depth Parallel Sampler。
- **扩展到视觉、扩散与具身**：LoopViT、Dooop、RD-VLA、LoopedWAM，集中出现在 2026 年。

## 12. 文献自述的开放问题

1. 学习停止时精度与速度的折中如何自动确定（ACT §4）。
2. 能否构建性能只随计算时间增加的模型，以及模型如何知道何时停止思考（Deep Thinking §5）。
3. 哪些任务能从更多测试时计算中获益（Path Independence 附录 C）。
4. Transformer 能在多大程度上学会使用循环层；padding 与循环能否在困难推理任务上实证结合（Padded Looped TC，Limitations）。
5. looped 模型偏向推理的归纳偏置从何而来；最佳循环策略是什么（Latent Thoughts）。
6. 外推窗口理论如何推广到 softmax 注意力与有限样本训练（Looped Depth Extrapolation）。
7. 稳定的停止不一定带来能外推的停止，"何时停止"应作为训练时的设计选择（Learned Stochastic Stopping）。
8. 学习式停止的研究需要把轨迹形成与退出读出分开（Halting Gate Diagnosis）。
9. 答案能保留不等于状态能复用（Compute Not Retain）。
10. 压缩循环、按难度分级的 RL、把 CoT 内化进循环等后训练方案；与 DEQ 不动点视角、线性注意力的结合；多个循环段（Huginn §9）。
11. 如何增强训练深度之外的外推；如何让 RL 基础设施支持可变深度（Ouro §5.3、§4.5）。
12. MoR 的结构是否适合继续扩大规模；最优的参数共享方式与 KV 共享约束（MoR 附录）。
13. 截断丢失梯度的测量能否比经验规则更好地预测截断代价（Lost Gradient）。
14. 如何设计能有效利用更多迭代的循环核心；如何兼顾早退精度与最终精度；停止与路由策略能否跨长度和难度迁移；如何把减少的循环计算变成实测的内存、吞吐与尾延迟收益（Looped Transformers Survey §7）。

## 13. 现有综述的分类对照

- **Latent Reasoning Survey**（2025）把潜空间推理分为 activation-based recurrence、hidden state propagation 和压缩显式推理的微调三类。本综述只覆盖第一类，即深度方向的循环；第二类属于序列方向的循环，第三类（如 Coconut）只作为对照。
- **Looped Transformers Survey**（2026-11）的正文按结构（循环结构、参数共享、状态更新与信息流）、训练（参数初始化与适配、对循环深度的暴露、监督与目标、梯度传播与优化）、推理（深度分配、停止准则与输出选择、执行效率）三轴组织，另有一节讨论已报告结果的可比性与部署决策。
  - 本综述的六个轴中，循环单元与状态输入对应其"结构"，深度与梯度监督对应其"训练"与"推理"。
  - 本综述多出的部分：2023 年以前的起源（ACT、DEQ、Deep Thinking）、表达能力理论、递归推理模型、语言以外的应用。该综述限定在语言建模与 NLP。
  - 两者都把"比较口径不统一"列为核心问题：该综述摘要称"the benefits of parameter sharing depend on resource constraints and evaluation metrics"，本综述 §5.5 列出了几种口径各自的结论。

## 14. 入门阅读顺序

1. UT：最初的建模思路，读 §2、§2.2 与附录 C（见 [精读](notes/2018-universal-transformer.md)）。
2. ACT 与 PonderNet：学习停止的两种原型，读 ACT §2 的 ponder cost 与 PonderNet §2。
3. DT-Recall：recall 与 progressive loss，循环模型训练的早期配方。
4. Looped ICL：小规模受控实验中最常被沿用的训练配方。
5. Latent Thoughts 与 Log-Depth Transformers：循环为什么偏向推理、循环次数对应什么复杂度类。
6. Huginn：LLM 规模的结构模板、随机循环次数与截断反传、失败训练的记录（见 [精读](notes/2025-huginn.md)）。
7. Ouro：整栈循环、熵正则退出门、7.7T token 的分阶段训练与 KV 实测（见 [精读](notes/2025-ouro.md)）。
8. MoR 与 Relaxed Recursive：token 级路由与从预训练模型改造。
9. Retrofitted Recurrence：改造已有 LLM 的完整流程。
10. Iso-Depth、Parcae、Truncate or Not：循环值多少、怎样稳定、要不要截断。
11. TRM 与 ARC Prize HRM Analysis：递归推理模型及其成绩的真实来源。
12. Dory1.0-4B 与 RD-VLA：工业规模的弹性深度模型，以及循环深度在 VLA 中的用法。
