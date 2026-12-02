# Universal Transformer 精读

- **论文**：Universal Transformers
- **作者**：Mostafa Dehghani, Stephan Gouws, Oriol Vinyals, Jakob Uszkoreit, Łukasz Kaiser（Google Brain、DeepMind、University of Amsterdam）
- **链接**：[arXiv 1807.03819](https://arxiv.org/abs/1807.03819)
- **版本**：v1 2018-07-10；本笔记依据 v3（2019-03-05）。
- **发表处**：ICLR 2019（arXiv comment 字段）
- **代码**：[tensorflow/tensor2tensor](https://github.com/tensorflow/tensor2tensor)（原文 §5 给出）
- **在本方向的位置**：第一个把 Transformer 改成"深度方向循环"的模型，定下了这个谱系的基本形式：同一个块在深度上反复作用于所有位置的表示，加按位置的动态停止。后来的 looped / recurrent-depth 模型都从这里分出去，差别见 [survey.md](../survey.md) §3。

## 1. 问题

原文给出的出发点是两个缺陷（摘要、§1）：

- RNN 按序列逐步计算，训练慢；Transformer 并行，但"fail to generalize in many simple tasks that recurrent models handle with ease, e.g. copying strings or even simple logical inference when the string or formula lengths exceed those observed at training time"。
- Transformer 的固定层数"foregoes RNNs' inductive bias towards learning iterative or recursive transformations"。

UT 想同时拿到 Transformer 的并行性与全局感受野，和 RNN 的循环归纳偏置。

## 2. 模型

- **循环发生在深度上**："the UT does not recur over positions in the sequence, but over consecutive revisions of the vector representations of each position (i.e., over "depth")"（§2.1）。
- **每一步**（式 4、5）：
  - A^t = LayerNorm((H^{t−1} + P^t) + MultiHeadSelfAttention(H^{t−1} + P^t))；
  - H^t = LayerNorm(A^t + Transition(A^t))；
  - Transition 按任务选可分离卷积或逐位置的两层全连接（中间一个 ReLU）；
  - 自注意力和 Transition 的权重在所有步之间共享（§4 脚注 5）。
- **循环的单位是整个编码器（或整个解码器）**：编码器只有一个块，循环 T 次；解码器结构相同，另外对编码器的最终表示 H^T 做交叉注意力（§2.1）。
- **步数嵌入**：P^t 是位置与步数两个正弦嵌入之和（式 6、7），每一步都把当前步数 t 加到状态上。
- **初始化**：H^0 是输入符号的嵌入；之后的步不再重新注入输入嵌入，只加 P^t。
- **固定步数时**："the Universal Transformer is equivalent to a multi-layer Transformer with tied parameters across all its layers"（§4）。作者认为更有意义的看法是"a block of parallel RNNs (one for each symbol, with shared parameters)"，每步通过注意力读取上一步所有位置的状态。

## 3. 动态停止（ACT）

- **动机**："certain symbols (e.g. some words or phonemes) are usually more ambiguous than others. It is therefore reasonable to allocate more processing resources to these more ambiguous symbols"（§2.2）。
- **机制**（附录 C 的 TensorFlow 代码）：
  - 每个位置每步由一个 sigmoid 线性层输出停止概率 p，累加到该位置的 halting probability；
  - 累计超过阈值（超参数，0 到 1 之间）的位置在这一步停止，余量 remainder = 1 − 累计概率作为最后一步的权重；
  - 新状态 = 本步变换后的状态 × update_weight + 上一状态 × (1 − update_weight)，已停止的位置权重为 0，状态直接复制；
  - 所有位置都停止或达到最大步数时结束。
- **结果**：在 bAbI、LAMBADA 等结构化任务上动态停止提高了精度，在机器翻译上"marginally degraded results"（§1）。

## 4. 关键数字

- **LAMBADA**（表 3，LM 设置的 test 困惑度与准确率）：
  - Transformer 7321（0.0），LSTM 5174（0.0）；
  - UT 固定 6 步 319（0.17），UT 动态停止 142（0.19）；
  - 动态停止模型在测试集上平均走 8.2 ± 2.1 步；另训了固定 8 步和 9 步的 UT，test 困惑度 202 和 239，都不如动态停止。作者据此认为动态停止"may act as a useful regularizer"（§3.3）。
- **bAbI 10K、单任务训练**（表 1）：平均错误率 Transformer 15.2%（10/20 任务失败），UT 0.23%（0/20），UT 动态停止 0.21%（0/20）。
- **算法任务**（表 4）：训练长度 40、测试长度 400，序列级准确率：
  - Copy：Transformer 0.03，UT 0.35；
  - Reverse：Transformer 0.06，UT 0.46；
  - Addition：Transformer 0.0，UT 0.02；
  - Neural GPU 三项都是 1.0，但用了专门的课程训练，其他模型没有。
- **WMT14 En-De**（表 7）：UT base 28.9 BLEU，Transformer base 28.0，参数量相同；这个 UT 用全连接 Transition、不用 ACT。

## 5. 理论主张

- 标准 Transformer 的串行步数等于层数，与输入长度无关；在有限精度下，这意味着它不能计算通用（附录 B）。
- 步数随输入长度增长时，UT 没有这个限制；这一点与是否使用 ACT 无关，只要求步数不是常数（附录 B）。
- 把自注意力设成恒等、Transition 设成卷积、步数设成输入长度，UT 就退化为 Neural GPU（§4）。

## 6. 与当前做法的差异（对照用）

- 循环单元是整个编码器 / 解码器的唯一一个块；2025 年以后的 LLM 规模模型多数只循环中间的若干层（Huginn 的 prelude / recurrent block / coda），或循环一个多层块（Ouro 的 24 层整体）。
- 没有 input injection，靠步数嵌入区分迭代；Huginn 认为 input injection 是稳定迭代的必要条件，并且发现把步数作为输入"interacts badly with path independence"（见 [2025-huginn.md](2025-huginn.md) §2）。
- 动机是算法任务的归纳偏置与计算通用性，规模是 base 级别的机器翻译和语言建模；当前的主要动机是测试时计算扩展（latent reasoning）与参数效率。
- 停止机制是逐位置的 ACT；当前做法有训练时随机采样步数、熵正则的退出分布（Ouro）、token 级路由（Mixture-of-Recursions）等。
