# OPT-001

Status: open

Area: real2sim

## Observation

- ReVeal：重建质量决定评测一致性，2DGS → PGSR → PGSR-D 的 Pearson r 为 0.773 → 0.850 → 0.960。
- YUBI-Real2Sim：新视角合成质量分数不能作为场景验收规则。
- AssetFidelity-Eval：两套重建流程 r 为 0.90 vs 0.51，但论文自述两者同时改变了多个因素，无法归因。
- 检索范围内没有论文验证过图像级指标（PSNR、FID、嵌入距离）能预测策略迁移（`topics/real2sim/survey.md` §7.3）。

## Opportunity

一个在跑真实评测之前就能判断"这个孪生能否保持策略排序"的验收指标。

## Expected Mechanism

假设：策略排序错误主要来自任务相关区域（接触面、目标物体位姿、交互动力学）的误差，而非全局渲染质量；按交互区域或策略注意力加权的几何/外观/物理误差，与 MMRV 的相关性应高于全局 PSNR 或新视角质量。

## Required Evidence

- 一组"孪生变体 × 策略 × 任务"的配对仿真/真实评测结果；
- 每次只改变一个因素（几何、外观、物理）的受控消融，补上 AssetFidelity-Eval 的混杂因素问题。

## Promotion Condition

能获得公开的配对仿真/真实评测数据，或有可做配对评测的真机平台与至少 3 个策略。

# OPT-002

Status: open

Area: real2sim

## Observation

- 多数高斯渲染仿真的物理参数靠手设或 VLM 给出：Re3Sim、X-Sim、PolaRiS、ReVeal、RoboSnap、DEXTERA。
- 物理辨识方向（`survey.md` §5）的工作很少用逼真渲染下的视觉策略做评测；例外有 TwinAligner、QuadVerse、Real2Sim-Eval、PhysConsistent-R2S。
- Real2Sim-Eval 在绳任务上，PhysTwin 孪生 r=0.901，IsaacLab 基线 r=0.237。
- 刚体桌面任务上，外观的影响很大：RoLA 混合渲染 85.4% vs 直接网格渲染 11.7%；RoboSplat 87.8% vs 57.2%。
- 训练侧 ACDC 表亲 90% vs 孪生 25%；评测侧 AssetFidelity-Eval、SceneRig 显示更高保真度带来更高一致性。

## Opportunity

按任务类型对 real2sim 的保真度因素做归因，再只在任务需要的地方加入交互式物理辨识（如 ASID 式主动探索）。

## Expected Mechanism

假设：
- 刚体准静态任务中外观主导，接触密集与可变形任务中物理主导；
- 评测需要孪生级保真度，训练受益于表亲级多样性。

## Required Evidence

- 覆盖刚体准静态、接触密集、可变形三类任务的受控实验，分别替换外观、几何、物理参数；
- 同时报告训练侧（零样本真实成功率）与评测侧（Pearson r、MMRV）。

## Promotion Condition

OPT-001 的配对评测数据或平台可用；或选定一类任务作为研究课题时。

# OPT-003

Status: open

Area: humanoid-motion-tracking, real2sim

## Observation

- SuperMimic 的世界模型只从仿真转移学习，以仿真上下文 ξ（摩擦、标定偏置、躯干质心）为条件；论文把"用真机数据细化世界模型、利用其可微性做系统辨识"列为未来工作。
- HumanoidNDM 在真机数据上训练人形神经动力学模型，经模型反传梯度在线微调跟踪策略；其摘要未提及仿真预训练先验。
- RWM-U：约 1 h 真实数据混入有益，更多反而变差，因为真实日志缺少失败转移，仿真仍不可少。
- NeRD、PIA：仿真预训练的神经仿真器用少量真实数据微调即可显著降低误差。
- SPI-Active、ASAP：人形侧系统辨识与残差对齐目前用 CMA-ES 或 RL，不经可微模型。

## Opportunity

以 SuperMimic 式仿真预训练、ξ 条件化的可微世界模型为先验，用少量真机日志：
1. 对 ξ 做梯度式系统辨识；
2. 必要时在冻结主干上微调一个小残差；
3. 继续用 BPTT 更新策略。

## Expected Mechanism

假设：ξ 条件化的世界模型已经覆盖了域随机化范围内的动力学族，真机 gap 中可参数化的部分可以靠反求 ξ 吸收，剩余部分由小残差吸收；仿真先验提供真实日志中缺失的失败转移，避免 RWM-U 观察到的真实数据过多反而变差的问题。

## Required Evidence

- 用真机或作为替身的第二个仿真器（sim-to-sim）验证：反求出的 ξ 能否降低多步预测误差，并提升跟踪回报；
- 与 HumanoidNDM（纯真机数据模型）、ASAP（残差动作）、SPI-Active（采样式辨识）在相同数据量下对比。

## Promotion Condition

SuperMimic 官方代码发布，或某个非官方复现在全量 BONES-SEED 上达到论文水平；并有可用的人形真机或可信的 sim-to-sim 替身。

# OPT-004

Status: open

Area: humanoid-motion-tracking

## Observation

- RWM 报告 SHAC 式 BPTT 经其学习的腿足世界模型不收敛，因而改用模型内 PPO。
- SuperMimic 用同类 BPTT + critic 在人形跟踪上稳定收敛，且比同一世界模型上的 PPO 少约 64× 想象步数。
- 两者的差异包括：SuperMimic 的世界模型在训练中用自身策略的数据持续重拟合，RWM 用其他策略的轨迹预训练；SuperMimic 的模型是确定性的并以 ξ 为条件；跟踪奖励逐步稠密；终止用可微的软生存权重而非硬截断。
- 两篇论文都没有分析哪个差异决定了收敛性。

## Opportunity

确定"经学习世界模型做 BPTT"在腿足/人形控制中收敛的充分条件。

## Expected Mechanism

假设：上述差异中至少一项（在线重拟合以保持模型在当前策略分布上准确、稠密奖励、软终止）是收敛的必要条件。

## Required Evidence

在同一任务与世界模型结构上，逐一切换上述四个因素的受控实验，报告收敛与否、回报和梯度方差。

## Promotion Condition

有可运行的 SuperMimic 实现（官方或已验证的复现）与 RWM 开源代码（github.com/leggedrobotics/robotic_world_model）。

# OPT-005

Status: open

Area: vla-fast-control, real2sim

## Observation

- 加速失败的主要原因是控制器与机器人–物体动力学变化、推理延迟、精确阶段不耐加速（`topics/vla-fast-control/survey.md` §3.1）。SAIL 自述没有处理动力学变化，呼吁引入动力学模型或仿真数据。
- RACE、RoboPace 的重定时只考虑机器人运动学限幅；RoboPace 报告只考虑物理限幅的重定时在接触附近"largely fail"。
- 真机 RL 能同时提升成功率与节拍（HIL-SERL 1.8×、π*0.6 吞吐 >2×、RLT 关键阶段最多 3×），代价是人工奖励标注、干预与复位（π*0.6 自述）。
- 仿真 RL 已能零真实示教或少量示教提升真机成功率（SimpleVLA-RL、GenWorld-RL、RL-Co），GenWorld-RL 报告真机执行快 1.13×；这些工作的优化目标是成功率，不是节拍。
- Sim&Real Pushing：接触任务中物理 gap 比视觉 gap 更重要。
- 检索范围内没有同时做到"少量遥操作示教 + 动力学经辨识的仿真 + 以节拍为优化目标"的工作（survey.md §5）。

## Opportunity

从少量遥操作示教微调的 VLA 出发，在动力学经辨识、并注入实测推理延迟的仿真孪生中，用 RL 以节拍为目标训练速度头或残差，同时用真实示教做锚定，再零样本或少量真机 RL 部署。

## Expected Mechanism

假设：
- 加速失败中可由仿真复现的部分（机器人与物体的动力学变化、推理延迟导致的块错位）占主导；动力学经辨识（参照 real2sim 综述 §5–§6 的 ASID、SPI-Active、PhysTwin）后，仿真中学到的提速能迁移到真机；
- 仿真承担高速区域的探索，避免真机 RL 的人工复位与安全成本；真实锚定防止策略偏离示教的精确阶段。

## Required Evidence

在同一任务与机器人上对比：
1. 示教重定时（DemoSpeedup）；
2. 推理时重定时（RACE 或 SAIL）；
3. 默认物理参数仿真中的节拍 RL；
4. 辨识后物理参数仿真中的节拍 RL。

报告真机节拍、成功率，以及仿真与真机节拍之差，并分别消融动力学辨识与延迟注入。

## Promotion Condition

确定具体机器人与任务，有可用的仿真（IsaacLab / ManiSkill / MuJoCo）孪生，并能采集该任务的少量遥操作示教。

# OPT-006

Status: open

Area: sim-real-cotraining

## Observation

- 共训练策略需要同时做到跨域对齐与域可分：只做 OT 或 ADDA 不比普通共训练好（14.3 vs 15.3/30），保留域标签再对齐的 CFG-ADDA 为 21/30（Mechanistic Co-Train）；MMD 特征最对齐但成功率最低（BEACON）。
- 精确孪生能为每个真实状态渲染出对应的仿真帧，配对几乎没有成本；已有的配对式方法只在小任务上有真实数字：BIFROST（Push-T 0.50 vs 0.33）、Invariance Co-training、SARI 的逐相机颜色校准（`topics/sim-real-cotraining/survey.md` §4.2）。
- BIFROST 自述接触不连续时配对片段结果分歧，训练信号有害。

## Opportunity

在部署场景孪生中，为每条真实遥操作示教渲染逐帧配对的仿真观测，把配对约束加到"域标签 + 对齐"的共训练目标里：配对样本只约束接近、搬运等无接触阶段的表征，接触阶段不加约束。在操作任务上与普通共训练、CFG-ADDA、OT Co-Train 对比。

## Expected Mechanism

假设：
- 配对约束提供逐样本的对齐信号，比分布级对齐（OT、MMD、ADDA）更精确，能在保留域标签的同时减少表征漂移；
- 无接触阶段的仿真与真实结果一致，配对约束有益；接触阶段的结果可能分歧，排除接触段可以避开 BIFROST 报告的有害信号。

## Required Evidence

同一任务、同一组真实示教（每任务 10–50 条）与同一批孪生数据下，比较：
1. 普通共训练（Sim&Real Co-Train 配方）；
2. CFG-ADDA；
3. 配对约束作用于全部阶段；
4. 配对约束只作用于无接触阶段。

报告真机成功率，以及 sim/real 表征的对齐程度与域可分性的探针结果。

## Promotion Condition

部署场景孪生可以按真实示教的机器人状态与物体位姿重新渲染，且能区分接触与无接触阶段。

# OPT-007

Status: open

Area: sim-real-cotraining

## Observation

- 仿真数据的价值取决于选什么：均匀生成的仿真数据可能低于只用真实数据（MetaGenSim 23/80 vs 26/80），全量仿真池不如精选子集（TUCO 25.8% vs 85.8%）。
- 在孪生中定位失败、只在失败处补数据有效：Real-is-Sim 补 30 条仿真示教 57% → 80%，与 60 条真实相当；EmbodiRSI、F4R 也是这一模式（`topics/sim-real-cotraining/survey.md` §3.5）。
- 部署后的策略在真实数据覆盖的状态模仿真实示教，在其他状态依赖仿真行为（R2S2R Grounding）；接触段需要真实数据（SARI）。
- 检索范围内没有论文用孪生事先决定该采哪些真实遥操作示教；只在真机上做的 Mulligan 把初始状态集中到失败处，提升 10–34 个百分点。

## Opportunity

用孪生决定真实遥操作采集计划：先用孪生数据 + 少量真实示教共训练，在孪生中大规模评测，找出孪生内仍失败的状态，以及孪生内成功、但在孪生与真实之间结果差异大的阶段（例如接触段）；只在这些状态采集真实遥操作，与均匀采集比较相同条数下的真机成功率。

## Expected Mechanism

假设：
- 共训练策略在仿真覆盖充分、物理可信的状态已经足够好，真实示教的边际价值集中在两类状态：孪生内仍失败的状态，和仿真物理不可信的接触阶段；
- 把真实示教定向到这两类状态，可以在相同条数下提高真机成功率，或在相同成功率下减少真实示教条数。

## Required Evidence

在同一任务上，固定真实示教总数（例如 20、50 条），比较：
1. 均匀采集真实示教；
2. 只按孪生失败状态定向采集；
3. 按失败状态加接触阶段定向采集。

报告真机成功率，以及达到同一成功率所需的真实示教条数。

## Promotion Condition

部署场景孪生可以批量评测策略并导出失败状态，真机遥操作可以从指定的初始状态开始采集。

# OPT-008

Status: open

Area: data-distribution-generalization

## Observation

- Infant Lumpy：图像总数与类别频率相同时，一个实例占类内 35% 且视角多变的训练集，对新实例的泛化优于均匀采样实例；作者自述实例频率偏斜与外观变化两者的贡献尚未拆开（`topics/data-distribution-generalization/survey.md` §2.2）。
- Bambach 2018、Tsutsui 2021：样本量相同时，"相似为主 + 多样长尾"的混合优于纯相似或纯多样。
- Physics LM 3.1：头部实体的多样改写让尾部实体的知识可提取（4.4% → 86.8%）；Scaling CG：少数热门模块无害，少数冷门模块有害。
- 机器人数据侧，Robot-Data-Comp、F-ACIL 研究了因素覆盖方式，检索范围内没有论文研究"同一物体实例的重复次数与外观变化"对新物体泛化的作用。

## Opportunity

在机器人抓放数据上复现 lumpy 对照：总示教数和物体类别相同，比较"一个锚点物体实例占 35%、其示教覆盖大量位姿与光照变化"与"所有实例均匀"两种训练集，在未见过的同类物体上评测；再加两个条件拆开作者未拆开的两个因素：锚点高频但变化少，以及锚点不高频但变化多。

## Expected Mechanism

假设：
- 锚点实例的多变示教让策略学到哪些变化不改变动作，这种不变性可以迁移到同类新实例；
- 收益主要来自锚点内部的变化，而不是频率偏斜本身。

## Required Evidence

在同一任务、同一模型、同一总示教数下，比较四种训练集：
1. 均匀；
2. 锚点 35% + 变化多；
3. 锚点 35% + 变化少；
4. 均匀 + 每个实例的变化多。

每个条件至少 3 个随机种子，报告未见实例上的成功率；从零训练的小策略与冻结视觉编码器的预训练策略分开报告。

## Promotion Condition

有可批量生成示教的仿真抓放环境，物体实例、位姿、光照可以独立参数化。

# OPT-009

Status: open

Area: data-distribution-generalization

## Observation

- 组合覆盖的条件已有较一致的结论：每个属性值都出现，每个值至少 2 个搭配伙伴，组合图连通，模型结构与组合方式匹配（CG First Principles、Modular Hyperteacher、SQOOP、Visual CG Scaling；`survey.md` §4.3–§4.4）。
- 频率方面只有间接证据：热门模块无害、冷门模块有害（Scaling CG）；低频概念组合更慢（Multiplicative Emergence）；组合推理上幂律训练优于均匀（Power Law CR）。
- MOSAIC 的组合留出实验刻意只用均匀分布；检索范围内没有论文在组合留出条件下直接比较偏斜与均匀的属性频率（`survey.md` §4.5）。
- 机器人侧的组合基准（CompoSuite、COLOSSEUM、MESA）都没有控制属性频率的形状。

## Opportunity

在仿真抓放任务上做"偏斜 × 组合留出"的交叉实验。物体按形状 × 颜色 × 尺寸参数化，留出若干"属性都见过、组合没见过"的物体作 OOD 测试，另留"属性值没见过"的物体作对照。两个因子交叉：
- 覆盖形状：十字（L 形）、十字 + 对角带、随机稀疏格；
- 属性频率：均匀，Zipf α = 0.5 / 1 / 1.5，以及每个属性值设最低出现次数的截头分布。

## Expected Mechanism

假设：
- 覆盖形状决定组合 OOD 的上限：十字覆盖对单体策略不够，加少量离轴组合后大幅改善；
- 在覆盖相同时，头部偏斜不伤组合泛化，低于某个下限的冷门属性值会被记忆而不是组合；
- 改变抓取运动的属性（形状、尺寸）比只改变外观的属性（颜色）需要更多组合覆盖。

## Required Evidence

在同一总示教数与同一模型下，跑完"覆盖形状 × 频率形状"网格，每格至少 3 个随机种子。报告：
- 已见组合、留出组合、未见属性值三类物体的成功率；
- 首次闭合时夹爪中心相对物体的偏差；
- 冷门属性值上的成功率随其出现次数的变化。

## Promotion Condition

仿真环境中物体的形状、颜色、尺寸可以独立参数化，并能为每种组合批量生成成功示教。

# OPT-010

Status: open

Area: data-distribution-generalization

## Observation

- 同一状态下动作要一致：IL Data Quality 的 action divergence；GO-1-Pro 中执行速度多模态有害，统一动作速率后平均分 +15%（`survey.md` §6.2）。
- 需要多种速度时，可以作为显式条件（MoMo、TempoVLA）；轨迹内的精确段不宜加速（Perfect-Demo、DemoSpeedup）。
- 因素与数据来源之间的相关会被策略当作捷径（Shortcut-OXE），共训练策略需要分辨样本来自哪个域（Sim&Real Pushing）。
- 检索范围内没有论文研究 sim + real 共训练中行程长度、速度剖面、抓取位姿分布的形状，以及 sim 与 real 在这些分布上的错配（`survey.md` §6.6）。

## Opportunity

在 sim + real 共训练中系统比较仿真数据的运动分布：
- 速度剖面：规划器固定剖面、重定时到真实遥操作的节奏、随机变速，以及随机变速 + 速度条件输入；
- 抓取位姿：与真实测试分布一致、比真实更宽的均匀分布、难点（工作区边缘、关节分支边界）加密；
- 桥接数据：少量在 sim 与 real 中都出现的位姿与物体组合。

## Expected Mechanism

假设：
- 仿真速度剖面与真实不一致、又没有速度条件时，速度成为同一状态下的动作歧义，或成为域标签，降低真机精度；重定时到真实节奏或加速度条件可以消除；
- 抓取位姿分布的支撑集比形状更重要，在支撑集覆盖测试范围后，难点加密优于均匀；
- 桥接数据减少策略把 sim 与 real 的系统差异当作区分行为的捷径。

## Required Evidence

固定真实示教（例如 50 条）与仿真示教总数，每次只改变一个分布因素，报告：
- 真机或高保真孪生中的成功率；
- 首次闭合时的位置偏差；
- 执行时间；
- sim 与 real 表征的域可分性探针。

## Promotion Condition

有部署场景的仿真孪生可以按指定的速度剖面与位姿分布生成示教，并有少量同任务的真实遥操作示教。

# OPT-011

Status: open

Area: vla-drawing-writing

## Observation

- 本方向所有 VLA / WAM 仿真写画结果（BURGER、DAP）都建立在 ManiSkill3 的几何伪墨迹上：笔迹只取决于末端几何轨迹，环境不要求抓握工具（`topics/vla-drawing-writing/survey.md` §5.2）。
- 由接触力决定笔迹宽度和深浅的仿真环境已有（Grip, Trace, Write），但控制器是 BC + RL，不是 VLA。
- 力/触觉 VLA 中与白板相关的任务几乎都是擦拭；唯一做白板书写的触觉 VLA（FG-CLTP）没有"去掉触觉的同一 VLA"对照（survey §3.3、§8）。
- 现有 VLA / WAM 写画工作都没有把笔顺或笔压列为指标（survey §5.3）。

## Opportunity

在由接触力决定墨迹的仿真中评测 VLA 写画，比较：
- 纯视觉 VLA（如 π0.5）；
- 同一 VLA 加力或触觉 token；
- WAM。

任务从画圆、字母到汉字，目标笔画带力剖面；同时比较刚性固定笔与自由握笔两种设置。

## Expected Mechanism

假设：
- 伪墨迹下视觉 VLA 足够；墨迹由力决定后，力误差要等笔迹出现在画面里才能被看到，纯视觉 VLA 的断笔率与力误差会高于带力输入的 VLA；
- 自由握笔时握持滑动会改变笔尖位置，需要触觉或高频力反馈才能纠正。

## Required Evidence

同一任务集、同一示教数下，报告：
- 形状误差（Chamfer 或离散 Fréchet 距离）与有序完成度；
- 力 MAE、断笔率、掉笔率；
- 去掉力输入的消融；
- 少量真机配对评测。

## Promotion Condition

有可运行的、由接触力决定墨迹的仿真环境（例如 Grip, Trace, Write 的环境，或在 ManiSkill3 上实现的力–墨迹模型），以及一个能接入力或触觉 token 的开源 VLA。

# OPT-012

Status: open

Area: vla-drawing-writing, sim-real-cotraining

## Observation

- 写画示教可以从矢量笔画程序生成，在仿真和真机上开环回放，不需要遥操作（BURGER、DrawAnything，`topics/vla-drawing-writing/survey.md` §5.4）。
- 画布图像记录了完整的执行结果，可以自动打分（Chamfer 距离、DINOv3 相似度），真机评测便宜且口径一致（survey §5.3）。
- BURGER 只用 100 条真机示教就能让 π0.5 作画，并提到与 13,200 条仿真示教共训后的 sim-to-real，但没有给数值（survey §2.1）。
- 学习的世界模型也被用作写画的模拟器（VLAW），但笔迹保真度没有单独评测（survey §3.2、§4）。

## Opportunity

用写画作为 sim + real 共训练的受控测试域：
- 固定真机示教数（例如 10 / 50 / 100 条），扫仿真与真机的配比；
- 在仿真和真机上回放同一组 SVG，得到配对数据，分开视觉 gap（画布渲染、手臂遮挡）与执行 gap（笔尖接触、速度）；
- 比较物理仿真（ManiSkill3）与动作条件世界模型（Ctrl-World 类）生成的写画数据对真机表现的增益。

## Expected Mechanism

假设：写画的执行 gap 小（平面运动、接触力低、开环可复现），视觉 gap 占主导。因此在观测对齐之后（例如 BURGER 把真机画布对齐到仿真画布坐标系的做法），同条数的仿真数据带来的增益应接近真机数据。如果实际差距明显，说明笔尖接触或执行速度造成的差异被低估了。

## Required Evidence

- 真机画布的 Chamfer 距离与语义相似度随仿真/真机配比变化的曲线；
- 配对回放下两边笔迹的逐点偏差；
- 物理仿真数据与世界模型数据的对照。

## Promotion Condition

有一台装笔的机械臂、对应的仿真画布（例如 ManiSkill3 / BURGER 管线），以及真机画布笔迹的自动提取流程。

# OPT-013

Status: open

Area: vla-drawing-writing

## Observation

- LLM / VLM agent 写画的精度来自数值层：TrajGen 中输出代码优于直接输出数值（60% vs 10%），MOPS 中不做数值优化的 CaP 解不出绘图任务，CoBrush 用网格选区代替 VLM 直接回归坐标（`topics/vla-drawing-writing/survey.md` §6、§8）。
- agent 的闭环停在计划层或轮级，没有逐笔的视觉纠错；数字画布上的逐笔闭环（EASEL）也不稳定（survey §6.2、§6.4）。
- 端到端 VLA 在写画上的失败集中在终止、起点和训练外类别（BURGER），而这些恰好是 VLM 擅长的语义与规划层面（survey §2.1）。
- 以轨迹草图或 2D 路径为接口的分层 VLM-VLA 工作已经存在（RT-Trajectory、HAMSTER），但没有一篇评测写画；HAMSTER 自述 2D 路径传不了力和旋转（survey §6.3）。

## Opportunity

在仿真写画环境（ManiSkill3 / BURGER 管线）中构建分层系统：VLM 输出笔画序列或轨迹草图，并决定何时结束；VLA 或扩散策略负责执行每一笔，并处理接触；每画完一笔或一个部件，VLM 看一次画布，决定下一笔或修正。对照组为：

- 端到端 VLA（π0.5，与 BURGER 设置相同）；
- 不经学习策略、由 IK 执行的 VLM 笔画计划；
- 逐轮闭环与逐笔闭环。

## Expected Mechanism

假设：
- VLM 负责"画什么、何时停"后，训练外类别与终止失败会减少；学习的低层策略负责落笔与跟随，几何精度优于 IK 直接执行 VLM 坐标；
- 逐笔闭环能纠正低层的累积偏差，但 VLM 对细小几何偏差的判断不可靠，收益会受限于评判精度。

## Required Evidence

在 BURGER 的单物体与组合任务上，报告：
- DINOv3 相似度；
- 训练外类别的成功率；
- 多画或提前停笔的比例；
- 形状误差（Chamfer 距离）；
- VLM 逐笔判断与几何误差之间的一致性；
- 每幅画的耗时与 VLM 调用次数。

## Promotion Condition

可运行 BURGER 或 ManiSkill3 绘图环境，并有一个可以接受轨迹草图或笔画条件的 VLA（或可在 BURGER 数据上加入此条件后微调）。

# OPT-014

Status: open

Area: robot-painting-reproduction

## Observation

- 机器人素描的明暗有四种机制：排线或线段密度、点画或 TSP 连续线、遍历覆盖、石墨受力。只有 Lu-Lam-Yam Hatching 和遍历控制在回路里有定量的目标—画面度量；机器人素描论文很少报告实物画与目标图之间的图像指标（`topics/robot-painting-reproduction/survey.md` §3）。
- 石墨模型的状态是纸面高度场加逐像素的石墨累积，沉积由压力、笔尖形状和硬度决定（Sousa-Buchanan，survey §6.1）；实测铅笔在 2–16 N 之间只能稳定画出约 4 级灰（Piktor-o-bot，survey §3）。
- 线稿指标中 IoU 对局部错位极敏感，Rough Sketch Bench 选用 Chamfer；画家之间约 75% 的线条像素落在彼此 1 mm 内（Cole 2008，survey §7）。
- 没有机器人素描临摹的公共基准（survey §0）。

## Opportunity

在 VlaDrawingWriting 的 UR3 / MuJoCo 仿真中加一个素描临摹任务：

- 画布：把二值墨迹掩码换成逐像素灰度累积，按压深度决定笔印大小和沉积量，设饱和上限，可选纸纹；参照 Sousa-Buchanan 的状态，以及 Spline-FRIDA 中粗细、深浅随笔高变化的形式；
- 目标图到笔画：线稿前端（FDoG 或 Informative Drawings），矢量化并排序；明暗用闭环排线（Lu-Lam-Yam Hatching，仿真画布直接当相机图像）或 TSP 连续线；
- 评测：线稿的 Chamfer 距离与 1 mm 容差的精确率和召回率，整图的 LPIPS 或 DreamSim，以及色调分级误差；
- 目标图作为 VLA 或模仿学习策略的条件输入。

## Expected Mechanism

假设：
- 灰度累积画布让明暗由压力和重复产生，比二值掩码更接近铅笔，规划器也能在仿真中闭环排线；
- 把线稿和明暗分开评测，比单一 IoU 更能区分轮廓错误与色调错误。

## Required Evidence

- 画布：单笔在不同按压深度和重复次数下的灰度曲线，与 Piktor-o-bot 的约 4 级灰、Sousa-Buchanan 的饱和形态对照；
- 任务：一组肖像与静物目标图在理想跟踪和机械臂上的 Chamfer、LPIPS 或 DreamSim、色调误差、笔画数与用时；
- 闭环排线与开环排线的对比。

## Promotion Condition

VlaDrawingWriting 把素描临摹定为下一个计划的目标。

# OPT-015

Status: open

Area: robot-painting-reproduction

## Observation

- 神经画家给每笔一个自由 RGB，经典 SBR 从目标图取色；机器人系统用 4–24 种预混颜料，FRIDA 和 Spline-FRIDA 在优化过程中离散颜色，FRIDA 称事后离散可能毁掉画面内容（`topics/robot-painting-reproduction/survey.md` §4、§5.2）。
- 画布模型：IMPaSTo 每格保存颜料浓度与体积；Chu Detail-Preserving 用快照拾取避免涂抹变糊；Mixbox 在 RGB 输入下给出类似 Kubelka–Munk 的混合；机器人侧学到的笔画模型都不建模湿画和高度（survey §6）。
- 机器人可执行性：Learning to Paint 不受约束的笔画在机器人上与仿真差别极大，CML 因此约束宽度、透明度和长度（survey §5.1）。
- 油画临摹的现有评测协议是加权 ℓ1 加 LPIPS（IMPASTO，survey §7）。

## Opportunity

在 VlaDrawingWriting 的 UR3 仿真中加一个油画临摹任务：

- 画布：逐像素 RGB 的不透明覆盖，可选湿层和颜料高度；每笔颜色直接指定，分自由 RGB 和 k 色调色盘两种设置；可选 Mixbox 式的画布湿画混合和 Chu 式快照拾取；
- 笔画分解：Hertzmann98 的分层由粗到细，笔画限制在机器人笔印能画出的宽度和长度内（CML 式约束）；或用 SNP、Paint Transformer 的参数化，再投影到笔印模型；
- 排序：由浅到深、同色连续（FRIDA、Intelli-Paint）；
- 回路：分批执行后用仿真画布重规划（FRIDA 式）；
- 评测：加权 ℓ1、LPIPS、DreamSim 对笔画数的曲线。

## Expected Mechanism

假设：
- 直接指定颜色时，误差主要来自笔印形状和覆盖顺序，而不是调色；
- 在优化循环中离散调色盘，保真度高于事后离散；
- 画布湿画混合和颜料高度对终图 LPIPS 影响不大，但会改变涂抹区域。

## Required Evidence

- 自由 RGB、12 色、4 色三种颜色设置下，理想跟踪与机械臂上的加权 ℓ1、LPIPS、DreamSim 对笔画数的曲线；
- 有无画布湿画混合的对比；
- 分批重规划与开环执行的对比。

## Promotion Condition

VlaDrawingWriting 把油画临摹定为下一个计划的目标。

# OPT-016

Status: open

Area: robot-painting-reproduction

## Observation

- 公开数据中没有"机器人指令笔画—实际笔迹"成对数据：FRIDA、Spline-FRIDA、IMPASTO 都采集了，但没有发布（`topics/robot-painting-reproduction/survey.md` §8.2）。
- 没有带笔画矢量或笔刷轨迹的人类油画数据；作画过程只有视频，最大的 Loomis Painter 因许可不公开（survey §8.1）。
- 过程指标已经存在：Inverse Painting 的 DDC 和 Loomis Painter 的 PDP 评的是中间画布到目标的距离曲线（survey §7）。

## Opportunity

用 VlaDrawingWriting 的仿真批量生成完整记录：目标图、规划的笔画与颜色、执行轨迹、每步画布和终画。这些记录既作为 VLA 示教，也作为 FRIDA、IMPASTO 式笔画模型的训练数据；策略评测同时报告终图指标和过程曲线。

## Expected Mechanism

假设：
- 仿真记录的每步画布和指令足以训练笔画模型，也能让策略学到"看当前画布与目标的差异再下笔"的闭环行为；
- 过程指标能区分终图相近、过程不同的策略。

## Required Evidence

- 数据规模与生成速度；
- 用仿真数据训练的笔画模型在留出集上的 L1；
- VLA 在留出目标图上的终图指标与过程曲线，并与开环规划器对比。

## Promotion Condition

OPT-014 或 OPT-015 的临摹任务可以在仿真中运行。

# OPT-017

Status: open

Area: robot-painting-reproduction

## Observation

- 方向场方法里，排线方向来自主曲率（需三维）、轮廓或边缘切向、区域主轴、光照或固定角度；Kalogerakis12 发现没有一条局部几何规则能解释画家的全部笔触方向，先分区再选特征（`topics/robot-painting-reproduction/survey.md` §2.5）。
- 教材的总原则是排线顺着形体走，交叉层角度在教材之间相互矛盾（Sullivan22、Guptill22、朱晓华-于才晟24，survey §2.5）。
- 没有研究测过排线方向相对于先画轮廓线的分布。OpenSketch 有逐笔的 hatching 与轮廓标注、时序、配准 3D 模型，CC0；一次未切分折返笔画的粗测中，呈现稿 36.5% 的排线与最近轮廓切线的夹角在 15° 以内，中位 26.0°（survey §8.3）。

## Opportunity

在 OpenSketch 第一视角的呈现稿和概念稿上，把 hatching 笔画按折返点切成单条线，测：

- 每条排线与最近轮廓线切线的夹角分布，按到轮廓的距离分组；
- 与投影到画面的主曲率方向、区域主轴、等照度线方向的夹角分布；
- 同一区域内相继排线组之间的夹角（交叉层角度）。

结果作为仿真素描规划器的排线方向规则和交叉角度的依据。

## Expected Mechanism

假设：
- 切分后的单条排线会更集中地平行于最近轮廓或区域主轴，离轮廓越远越接近区域主轴；
- 同一区域相继两组排线的夹角集中在小于 90° 的范围，网格状的直角交叉少见。

## Required Evidence

- 切分前后的夹角分布对照，按设计师、物体和到轮廓距离分组；
- 与三维主曲率方向的对照（投影后逐像素）；
- 只依赖一位设计师的部分单独报告。

## Promotion Condition

VlaDrawingWriting 的排线方向规则需要人类数据依据，或有一篇面向排线方向统计的论文作为目标。


# OPT-018

Status: open

Area: brush-simulation

## Observation

- 机器人一侧带倾角的毛笔模型都是静态按压的笔印：Lam09 在纸上标定倾角 5–50°、深度 1–15 mm；Wang-Min21 与 CCD-BSMG 只到 10°；没有带倾斜的运动笔画与真实墨迹的配对（`topics/brush-simulation/survey.md` §4.1）。
- 两个按控制步更新的带状态模型（Robot Calligraphy POC、Karimov24 Brush 的 tractrix 追随）都假设笔杆竖直；有意倾斜的机器人几何只有 Gülzow24（笔毫绕笔管转动、笔尖落在圆弧上，15–45°）（survey §4.2）。
- 图形学里 Chu-Tai VCB 用带临界倾角的纸孔阻力约束写出偏锋，Chu Thesis 指出倒锥笔印做不出偏锋（survey §2.2、§2.3）。
- VlaDrawingWriting 的拖曳接触模型已经是 Karimov24 Brush 式的 tractrix 追随加倾斜的锚点，倾斜笔印的增益取自 Wang-Min21 的 0–10° 回归，倾斜笔法用到 20–30°（VlaDrawingWriting `docs/ur3_brush.md` → Leaned footprint、Tilt techniques）。

## Opportunity

用 10° 以上的公开证据检查倾斜笔杆下的拖曳接触模型：

- Lam09 的趋势：倾斜时笔印变大、中心移向笔尖一侧，在 5–50° 上对照模型的笔印尺寸与中心偏移；
- Gülzow24 的圆弧几何：由笔毫长度和倾角给出的笔尖超出量，对照模型在侧向倾斜下的笔尖位置；
- CCD-BSMG 的闭式笔印（H、α、R、L）：0 / 5 / 10° 上对照笔印轮廓；
- Chu-Tai VCB 的临界倾角：倾斜超过多少时笔尖贴纸走在笔画一侧。

## Expected Mechanism

假设：
- 只靠 0–10° 的线性回归外推到 20–30° 会低估笔尖偏移和笔印不对称，Lam09 与 Gülzow24 的几何能给出更合适的形状；
- 用这些几何约束倾斜笔印后，倾斜笔法在字形 IoU 上的像素损失会减少一部分，其余来自目标字形本身（字体轮廓不是毛笔写出的）。

## Required Evidence

- 模型在 0–50° 倾角、几档深度下的静态笔印尺寸、中心偏移、笔尖超出量，与 Lam09、Gülzow24、CCD-BSMG 的对应量对照；
- 改动前后倾斜笔法在同一组字上的 IoU 与笔画级指标。

## Promotion Condition

VlaDrawingWriting 的毛笔计划需要 10° 以上倾角的笔印依据，或倾斜笔法的像素损失需要解释。

# OPT-019

Status: open

Area: brush-simulation

## Observation

- 能稳定工作的毛笔模型都避开完整动力学：Chu-Tai VCB 每帧从上一帧出发用 SQP 求准静态平衡，纸面是硬约束；Baxter-Lin Brush 同类；DiVerdi Bristles 与 WetBrush 在笔管非惯性系中去掉或压低惯性（`topics/brush-simulation/survey.md` §2.3）。
- 代价：Chu-Tai VCB 1–5 个笔束整个系统 62.6–28.5 fps（2004 年硬件）；Baxter-Lin Brush 一根 3 关节脊线约 100 µs；DiVerdi Bristles 50 根笔毫约 0.5 ms 一次印章；Baxter-Govindaraju Brush 一根脊线 10 µs 内（survey §2.3、§2.4）。
- 通用杆与形变体的不稳定有文献解释：XPBD 不收敛时变软（Direct XPBD Rods），未解完的部分变成速度（Newton 文档），落笔的横向冲击限制时间步（Kaufman ANL），摩擦平面上的弹性杆本身多稳态（Frictional Elastica）（survey §5）。
- VlaDrawingWriting 的引擎对比中，各引擎的链式与杆式物理笔束都在径向散开与折回之间随时间步、迭代、刚度和摩擦切换，落笔穿透纸面 0.52–7.2 mm，没有一个可作参照（VlaDrawingWriting `docs/engine_comparison.md` → Recommendation）。

## Opportunity

在机器人场景的 MuJoCo 进程之外做一个准静态脊线毛笔模块：

- 几根脊线加侧向节点（Chu-Tai VCB）或 20–50 根去惯性的不可伸长笔毫（DiVerdi Bristles），表示在笔管坐标系中；
- 每个墨子步求弯曲能加增量摩擦功的平衡，纸面不穿透是硬不等式约束，从上一子步热启动；
- 塑性用静止角偏移或 Dahl 型迟滞，聚拢用最小密度约束；
- 输出纸面以下的笔面投影作为笔印，接入现有的笔印渲染与纸面栅格；约束乘子给出笔对纸的力。

## Expected Mechanism

假设：
- 热启动的准静态求解让散开还是折回由书写历史决定，不再随时间步和迭代次数变化；
- 硬约束消除落笔穿透；
- 偏锋、铺毫和塑性残余弯曲能由同一个模型给出，而拖曳接触模型要分别加规则。

## Required Evidence

- 同一段路径在不同子步长、迭代上限下的笔印与分支是否一致；
- Romero Validation 式的悬臂与粘滑检查；
- 笔印宽度随压缩距离的关系，对照 Paintbrush Scaling 的标度和 Karimov24 Brush 的 r(z)、b(z)；
- 每个控制步（20 Hz、8 个墨子步）的 CPU 耗时；
- 与拖曳接触模型在同一组字上的 IoU 与笔画级指标。

## Promotion Condition

拖曳接触模型表达不了目标需要的笔法（例如 10° 以上的偏锋、铺毫或塑性残余弯曲），或需要笔对纸的接触力。

# OPT-020

Status: open

Area: brush-simulation

## Observation

- MuJoCo 3.17.0（2026-10-22）给 1D flex 加入无扭转的离散弹性杆弯曲，由 `discrete` 积分器隐式积分；4.0.0（2026-11-06）删除 cable 插件和 `composite`，由 1D flexcomp 取代并加入扭转（`topics/brush-simulation/survey.md` §5.4）。
- 隐式积分的典型时间步是 1–4 ms；接触仍是软约束，`ipc` 无穿透模式只支持无摩擦的 2D flex（survey §5.4）。
- VlaDrawingWriting 的引擎对比（2026-11-20，MuJoCo 3.17.0）测了球关节链、cable 插件和四面体 flex 笔束，没有测 1D flex 的离散弹性杆（VlaDrawingWriting `docs/engine_comparison.md` → Bristle models）。

## Opportunity

用 MuJoCo 4.0 的 1D flexcomp 离散弹性杆重建引擎对比中的 36 根笔毫笔束，在同一场景（深度 × 方向 × 转弯）下复测。

## Expected Mechanism

假设：
- 隐式的离散弹性杆弯曲降低对时间步的敏感，散开与折回的切换减少；
- 软接触下落笔穿透仍然存在；摩擦平面上的多稳态（Frictional Elastica）使分支切换不会完全消失。

## Required Evidence

- 与引擎对比相同的笔印指标、穿透深度、分支随时间步、迭代、刚度和摩擦的变化，以及吞吐量；
- 与球关节链和拖曳接触模型的对照。

## Promotion Condition

VlaDrawingWriting 需要一个物理笔束作参照，或升级到 MuJoCo 4.x（cable 变体随之不可用）。

# OPT-021

Status: open

Area: brush-simulation

## Observation

- 机器人上实测的墨量规律只有 Karimov24 Dry：笔画密度每笔按 α[i+1] = k·α[i] 衰减，k = 0.71–0.89；Jin23 Ink 用笔画面积与吸墨量之比控制枯笔（`topics/brush-simulation/survey.md` §4.3）。
- RealBrush Ink 用"自上次蘸墨起的累计路径长度"一个标量表示墨量；FRIDA 认为笔上颜料量是最主要的未建模变量（survey §6.2、§6.3）。
- 飞白在图形学中由墨量与压力决定：Chu-Tai VCB 的干笔图按湿度和压力取阈值，加纸纹遮罩；Hairy Brushes 逐根笔毫的墨量消耗产生条纹（survey §2.2、§2.3）。
- 学习式模型中没有以干湿状态为条件的飞白（survey §6.3）。

## Opportunity

给仿真毛笔加一个随书写消耗的墨量状态，并由它产生墨色变淡和飞白：

- 墨量按已沉积的墨迹面积递减，蘸墨时复位；
- 笔印的墨浓度随墨量变化；
- 飞白：笔印内按笔毫采样，覆盖率随墨量和压力下降，叠纸纹遮罩。

## Expected Mechanism

假设：
- 按沉积面积递减的墨量能复现 Karimov24 Dry 的逐笔衰减形态；
- 以墨量和压力为阈值的笔毫覆盖能在快速、轻按、墨少的笔段产生飞白，在慢速、重按处不产生。

## Required Evidence

- 连续多笔的墨浓度衰减曲线，与 Karimov24 Dry 的 k 对照；
- 飞白出现的位置随速度、深度和墨量的变化；
- 加入墨量后蘸墨的规划次数与字形指标。

## Promotion Condition

目标字迹包含飞白或枯笔，或需要规划蘸墨时机。

# OPT-022

Status: open

Area: loop-transformer

## Observation

- RD-VLA 在 0.5B VLA 中用 Huginn 式的 prelude / 权重共享核心 / coda 动作头，训练时循环次数从均值 32 的 log-normal Poisson 分布采样；LIBERO 平均成功率在 1 / 2 / 4 / 8 / 12 次迭代时为 8.4 / 40.5 / 84.1 / 92.6 / 93.0%，按动作块收敛停止时 92.5%、平均 7.93 次（`topics/loop-transformer/survey.md` §7）。
- Dory1.0-4B 训练时在 {1, 2, 3, 4} 中均匀采样循环次数，一个 checkpoint 服务多档计算预算；LoopedWAM 用弹性自蒸馏让一个 checkpoint 支持多种深度与采样步预算（survey §5.2、§7）。
- 本轮没有找到在固定控制周期下按每个动作块的延迟预算选择循环次数、并报告"实测延迟–成功率"曲线的具身工作。

## Opportunity

在 VLA 或 world action model 的动作头中用权重共享的循环核心：

- 训练时在小集合中均匀采样循环次数，与 RD-VLA 式的重尾分布对照；
- 推理时按控制周期的延迟预算选循环次数，或按动作块收敛停止；
- 只在仿真中评测。

## Expected Mechanism

假设：
- 小集合均匀采样让低循环档位被直接优化，1–2 次循环的成功率明显高于重尾采样训练的模型；
- 按动作块收敛停止所用的迭代次数随任务阶段变化，接触与精细操作段更多。

## Required Evidence

- 两种循环次数分布下的成功率–循环次数曲线；
- 每个动作块的实测推理延迟与显存；
- 收敛停止的迭代次数按任务阶段的分布。

## Promotion Condition

某个 VLA 项目中动作头的推理延迟成为控制频率的瓶颈，或需要一个 checkpoint 适配多种算力。

# OPT-023

Status: open

Area: loop-transformer

## Observation

- 截断反传、循环次数分布、每步监督三项训练做法，在文献中结论相反：Huginn、Parcae、Dory1.0-4B 用截断，Truncate or Not、Iso-Depth、Lost Gradient 反对截断；Loop-Count Schedules 发现采样范围包含 R = 1 时残差门塌缩；PAR 的进度对齐监督有益，Thinking Deeper Not Longer 的每步最终答案监督有害（`topics/loop-transformer/survey.md` §4.5、§5.5、§9；`issues.md` → ISSUE-012）。
- 这些结论来自不同的模型规模、任务和比较口径，本轮没有找到在同一设置、等训练 FLOPs 下同时改变这几项的研究。

## Opportunity

在小规模设置（一个算法任务加一个小语言模型）上做等训练 FLOPs 的因子网格：

- 梯度：完整 BPTT / 只回传最后 k 次 / 只回传最后 1 次；
- 循环次数分布：固定 / 含 1 的均匀 / 不含 1 的均匀 / 重尾；
- 监督：只在最后一步 / 每步最终答案 / 每步进度对齐；
- input injection：无 / 拼接。

## Expected Mechanism

假设：
- 截断的代价随"训练循环次数 / 截断窗口"增大；
- 采样包含 R = 1 与每步最终答案监督都让早期循环直接拟合输出，症状相同：多循环的增益变小、后续循环的残差幅度变小。

## Required Evidence

- 每个格点的验证损失，训练深度内外的准确率；
- Iso-Depth 定义的 φ；
- 各圈的梯度范数与残差更新幅度。

## Promotion Condition

需要为一个具体项目选定循环模型的训练配方，且 survey §9 中的分歧项影响这一选择。

# OPT-024

Status: open

Area: robot-use-agent

## Observation

- RUA 与 VLA / WAM 的对比多取自他文数字，作者自述不是受控对比（OpenRUA 附录 C.4；FAEA 表 I；PyRUA-Coder 表 5）；观测模态也不同（FAEA 用特权状态）。
- OpenRUA、Claude plays robotics 的直接控制设定、RobotWorld 都在 agent 思考时暂停仿真；Claude plays robotics 测得实时控制所需频率与模型调用频率差约两个数量级；Fast-RUA 摘要称单个任务可耗时数十分钟。
- RUIBench 中仿真里领先的接口到真机上不再领先（§5.4 F3）。
- 本轮没有找到在同一观测、同一时钟下比较代码策略、agent + 学习策略与 VLA 的研究（`topics/robot-use-agent/survey.md` §7.3）。

## Opportunity

一个计入实时性的受控评测协议：同一组任务、同样的 RGB 观测，仿真不随 agent 思考暂停，比较代码策略、agent + 学习式低层策略、端到端 VLA，报告成功率随墙钟时间的曲线，而不只是最终成功率。

## Expected Mechanism

假设：
- 仿真暂停掩盖的主要是动态与接触阶段的失败；不暂停时，运行时 RUA 的成功率下降集中在这类任务上，而开发期编译的程序与 VLA 基本不受影响；
- 半在线执行（X-Harness §5.3）在不暂停的时钟下相对全在线的优势会扩大。

## Required Evidence

- 同一任务集上三类系统在"暂停 / 不暂停"两种时钟下的成功率与完成时间；
- 运行时 RUA 每轮推理时长的分布，以及失败发生时所处的任务阶段。

## Promotion Condition

需要在论文或项目中对比 agent 类方法与 VLA，且对方会以"非受控对比"或"仿真暂停"质疑结论时。

# OPT-025

Status: open

Area: robot-use-agent

## Observation

- 分层结构的主要失败来自接口不对齐：子目标生成器不知道低层能力（SuSIE §6）；没对齐的规划器让 π0.5 在 LIBERO-Long 上从 92.4 降到 80.4（Tool-Aligned VLA 表 1）；System 2 偶尔输出 System 1 无法执行的命令（OneTwoVLA §4.1）；零样本 GPT-4 / GPT-4o 作高层普遍最差（π0.5 Fig. 13；Hi Robot Fig. 5；HiVLA 表 6）。
- 现有的对齐办法都在上层下功夫：价值函数打分（SayCan）、合成数据训练高层（Hi Robot）、子目标过滤（GHIL-Glue）、检索对齐（RDD）。
- 空间接口对噪声更鲁棒（HiVLA 表 2：bbox 57.0% 对语言 12.0%），但 2D 路径传不了力和旋转（HAMSTER §6），中间层的抽象层级仍未定（RT-H §VI）。

## Opportunity

从低层一侧解决对齐：选一种可以程序化采样的中间格式（例如区域 mask 加方向场），在训练低层策略时用程序生成覆盖整个格式空间的目标，使任何落在该格式内的 agent 输出都在低层的训练分布内；上层直接用零样本前沿 agent，不做对齐训练。

## Expected Mechanism

假设：当中间格式的分布由程序生成、覆盖 agent 可能产出的整个格式空间时，接口失败从"语义上不可执行"变为"格式上越界"，后者可以在调用前用规则检查；泛化能力由上层 agent 决定，低层只需覆盖格式空间而不需覆盖任务语义。

## Required Evidence

- 同一任务集上比较：agent → 程序化格式 → 低层策略、agent → 语言 → VLA、代码策略；
- 低层在 agent 实际产出上的越界率，以及按程序分布训练与按示教分布训练的低层在同一 agent 产出上的成功率差；
- 格式中加入力或姿态通道前后，接触类任务的成功率变化。

## Promotion Condition

某个任务存在一种可以程序化生成、且能表达任务所需物理量的中间格式，并且有仿真可以大规模生成该格式下的训练数据时。

# OPT-026

Status: open

Area: robot-use-agent

## Observation

- 运行时 RUA 普遍在失败时声称完成：RUIBench 中 Claude Code 与 Codex 的失败 episode 分别有 82.1% 与 70.9% 以完成声明结束（表 6）；RoboARCade 中 agent 对 24%–39% 的已尝试子任务错误声称成功（摘要）；PyRUA-Coder 的 finish("success") 正确率只有 43.0–69.9%。
- VLM 作为失败检测器的跨域表现有限（FailBench 摘要）；GR 1.5 的成功检测推理慢、预测会过时（§4.2）。
- 已有的替代信号来自执行层：Tool-Aligned VLA 让 VLA 返回进度 p ∈ [0, 1]；RoboCritics 的 critic 在运动层检查轨迹；SCAR 用状态谓词检查阶段是否就绪；Reins 的原子动作报告接触与抓握。

## Opportunity

用执行层信号（进度、接触、状态谓词、轨迹约束）构造任务级验证器，替代或补充"VLM 看图判断成功"，并按 PAPAV §4 的建议报告"被判成功的失败"与"被判失败的成功"两类误判率。

## Expected Mechanism

假设：illusory completion 主要来自 agent 用自己的计划代替观测来判断完成；由执行层提供、与 agent 推理无关的信号能把被判成功的失败显著降低，代价是对执行层没有覆盖的失败类型（例如语义错误）不敏感。

## Required Evidence

- 同一 RUA 在三种验证方式下的两类误判率与最终成功率：agent 自判、VLM 判图、执行层信号；
- 误判按失败类型的分解（接触失败、目标错误、步骤遗漏）。

## Promotion Condition

在 RUA 项目中出现 agent 声称完成而实际失败、且影响下一步决策或评测结论的情况时。

# OPT-027

Status: open

Area: computer-use-agent

## Observation

- PhoneBench 用"差一点对"的终态测试检查器，发现 MobileWorld 32% 的 GUI 任务、AndroidWorld 14% 的抽查任务会接受错误终态（摘要）；BenchJack 在 10 个 agent 基准上找到 219 个缺陷（摘要）。
- 在线 RL 的奖励越来越多来自 VLM 判官或奖励模型：OSReward 发现 SOTA 判官普遍偏宽松，VeriCUA 发现提示式判官一致率停在 68–70%（`topics/computer-use-agent/survey.md` §3.6）。
- 上述审计针对的是评测用的检查器；本轮没有找到系统地用近似正确的终态测试 RL 训练中所用判官与奖励模型的工作。

## Opportunity

一个通用的近似正确终态生成器：在可复位的 CUA 环境中，从成功轨迹出发构造只差一处的终态，包括值写错、写到相邻位置、未保存、对象张冠李戴。用它同时测量检查器、VLM 判官与奖励模型的假阳性率，并把这些终态作为难负例训练奖励模型。

## Expected Mechanism

假设：
- VLM 判官与奖励模型对近似正确终态的接受率明显高于执行式检查器，且接受率与 OSReward 测得的宽松偏差同向；
- 用近似正确终态作难负例训练的奖励模型，在 RL 中更少强化"声明完成但实际未完成"的行为，下游虚假完成率下降。

## Required Evidence

- 同一批近似正确终态上，检查器、提示式判官、训练过的奖励模型三者的接受率；
- 用原奖励模型与难负例奖励模型分别做 RL 后，在 OSWorld-Verified 或 AndroidWorld 上的成功率与虚假完成率。

## Promotion Condition

需要用 VLM 判官或奖励模型训练 GUI 或机器人 agent，并且下游评测中虚假完成成为主要失败模式时。

# OPT-028

Status: open

Area: computer-use-agent

## Observation

- 混合接口的收益取决于模型能否判断何时切换通道：非推理模型加 MCP 工具 −5.9 个百分点，推理模型只在 23.9% 可用工具的任务中调用，RL 能改变行为但不能提升能力（Screenshots or Tools?）；OS-Helix 认为调度要靠训练内化。
- 有匹配的对照可用：GUI vs CLI 在匹配目标与验证器下比较 GUI 与 CLI；Beyond the GUI Paradigm 给出每个任务是否可由 CLI 完成的 oracle 标注（AndroidWorld 103/116）。
- 本轮看到的混合接口工作都只报告最终成功率与成本；没有找到把"每一步选了哪个通道、事后看是否选对"作为评测量的工作（`topics/computer-use-agent/survey.md` §5）。

## Opportunity

把通道选择单独拿出来评测与训练。以 oracle 可解性与步数为参照，逐步标注每一步可用通道中代价最低且能成功的那个，报告通道选择的准确率与遗憾值；再用以代价计入奖励的 RL 训练通道选择。

## Expected Mechanism

假设：
- 混合 agent 的失败中，有可观比例来自"该用程序化通道时仍用 GUI"或者反过来，而不是两条通道各自的执行能力；
- 把步数与通道代价计入奖励后，工具调用率与成功率同时上升，且收益集中在 CLI 可解而 GUI 步数长的任务上。

## Required Evidence

- 在带 oracle 通道标注的任务集上，现有混合 agent 的逐步通道选择准确率，以及按错误类型拆分的失败比例；
- 代价感知 RL 前后的工具调用率、成功率与平均步数。

## Promotion Condition

需要设计同时暴露多种通道的 agent 接口时，例如 robot-use agent 中代码、VLA 与直接控制并存的场景（OPT-025）。

# OPT-029

Status: open

Area: computer-use-agent

## Observation

- 主流 CUA 基准在 agent 思考时界面静止；轨迹级测试时扩展依赖从同一初始状态多次 rollout（Agent S3 §5）。
- 实时界面下的失败已经单独出现：
  - TOCTOU 测得 OSWorld 上观察到动作的平均间隙为 6.51 s；
  - Action Rebinding 利用推理间隙劫持动作；
  - One Step, Four Clocks 发现 agent 在暂停或回放下成功的任务，在实时执行下会失败；
  - AAPT 把"动作正确但太晚"归因于决策关键路径上的自回归解码；
  - AOI 指出截图之间 agent "blind and deaf"。
- robot-use agent 一侧有同样的问题：若干仿真评测在 agent 思考时暂停（`topics/robot-use-agent/survey.md` §7.3），候选方向见 OPT-024。

## Opportunity

把 OSWorld 类任务改造成不随 agent 暂停的实时版本：界面状态按真实时间演化，包括通知、加载、自动刷新、限时弹窗。在暂停与实时两种时钟下比较原生模型、框架与混合接口 agent，报告成功率随墙钟时间的曲线。

## Expected Mechanism

假设：
- 实时时钟下的成功率下降主要集中在含瞬时事件与动态内容的任务上，而且推理越长的配置下降越多；
- 程序化通道与预编译策略（PreAct、AAPT、Agent JIT）在实时时钟下的相对优势比在暂停时钟下更大。

## Required Evidence

- 同一任务集在暂停与实时两种时钟下的成功率、完成时间与失败阶段分布；
- 每步推理时长与失败的相关性。

## Promotion Condition

需要把 agent 部署到界面或环境会自行变化的场景时，或者要把 CUA 的结论迁移到机器人这类不可暂停的系统时。
