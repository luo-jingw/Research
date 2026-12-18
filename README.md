# Research

多方向的科研调研工作区。每个研究方向（topic）一个目录，包含综述、论文目录、精读笔记与汇报材料。

## Topics

| Topic | 状态 | 范围 |
|---|---|---|
| [real2sim](topics/real2sim/README.md) | 第一轮综述 · 2026-10-30 | 把真实世界的场景、物体、动力学重建进仿真器，用于机器人策略训练、数据生成与评测 |
| [humanoid-motion-tracking](topics/humanoid-motion-tracking/README.md) | 第一轮综述 · 2026-10-30 | 人形机器人全身控制的动作跟踪路线（DeepMimic → BeyondMimic → SONIC → SuperMimic），含可微学习动力学 / 世界模型训练分支 |
| [vla-fast-control](topics/vla-fast-control/README.md) | 第一轮综述 · 2026-10-30 | VLA 实机快速控制：推理加速与实时执行、超过示教速度的执行、少量遥操作数据 + 仿真的训练配方 |
| [sim-real-cotraining](topics/sim-real-cotraining/README.md) | 第一轮综述 · 2026-10-31 | 大量仿真数据 + 少量真实遥操作的训练配方：混合与分阶段、gap 对齐、孪生内数据生成、共训练后的策略提升 |
| [data-distribution-generalization](topics/data-distribution-generalization/README.md) | 第一轮综述 · 2026-11-06 | 训练数据的分布形状与泛化：频率偏斜与长尾、同一实例的多变重复、属性组合的覆盖、动作风格的一致性；覆盖认知发展、视觉、LLM 与具身 |
| [vla-drawing-writing](topics/vla-drawing-writing/README.md) | 第一轮综述 · 2026-11-18 | 用 VLA、world action model 或 LLM / VLM agent 控制机器人写字、画画，以仿真为主：仿真写画基准与笔迹实现、真机对照、世界模型预测写画画面、agent 写画 |
| [vla-wam-robustness](topics/vla-wam-robustness/README.md) | 第一轮综述 · 2026-11-20 | VLA 与 world action model 对部署 setup 漂移（相机位姿、光照、纹理等）的鲁棒性：基准与分析、冻结或少参数的视觉域适应（FTM 谱系）、无标签测试时适应、条件注入结构与干预位置 |
| [robot-painting-reproduction](topics/robot-painting-reproduction/README.md) | 第一轮综述，增补排线方向 · 2026-11-21 | 机器人临摹素描与油画：目标图像到笔画的分解、机器人素描与油画系统、铅笔炭笔与油画颜料的仿真与渲染、临摹的评测与数据；调色暂以直接指定画笔颜色代替 |
| [brush-simulation](topics/brush-simulation/README.md) | 第一轮综述 · 2026-11-24 | 毛笔与笔刷的仿真与建模：图形学虚拟毛笔、墨与纸、机器人书法的毛笔模型、笔毫物理仿真、可微与学习式笔刷模型 |
| [loop-transformer](topics/loop-transformer/README.md) | 第一轮综述 · 2026-12-01 | 深度方向循环（权重共享）的 Transformer：起源（ACT、UT、DEQ）、理论与算法学习、LLM 规模的 looped / recurrent-depth 模型、递归推理模型、语言以外的应用，以及训练方法 |
| [robot-use-agent](topics/robot-use-agent/README.md) | 第一轮综述 · 2026-12-12 | 基础模型 agent 通过接口使用机器人（RUA）：代码策略、agent + 学习式低层策略、agent + 优化器或 RL 小模型、系统层框架；共同设计原则，与人工编程、端到端 VLA / WAM 的比较 |
| [computer-use-agent](topics/computer-use-agent/README.md) | 第一轮综述 · 2026-12-17 | 基础模型 agent 操作电脑、网页与手机（CUA）：基准与评测可信度、GUI 定位与原生模型、在线 RL、框架与 harness、GUI 与 API / 代码 / CLI / MCP 混合接口、安全与效率，以及与 RUA 的对应 |

每个 topic 目录下：

| 文件 | 内容 |
|---|---|
| `README.md` | 范围、关键词、状态、文件索引 |
| `survey.md` | 综述：分类框架、各分支脉络、趋势、文献自述的开放问题、入门阅读顺序 |
| `papers.md` | 论文目录，元数据经检索核实 |
| `notes/` | 精读笔记 |
| `reports/` | 汇报材料 |

## 跨 topic 的记录

| 文件 | 内容 |
|---|---|
| [opportunities.md](opportunities.md) | 基于调研提出的候选研究方向，`Area:` 标明所属 topic |
| [issues.md](issues.md) | 待核实的论文元数据与未解决问题 |
| [PROJECT.md](PROJECT.md) | 目录结构、命名、状态归属与写作约定 |
