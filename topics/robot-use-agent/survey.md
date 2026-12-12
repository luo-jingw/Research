# robot-use-agent 综述

- 快照日期：2026-12-12
- 引用：论文用简称，元数据见 [papers.md](papers.md)；"P§x" 指 papers.md 的节号。
- 数字后括号里的位置（§、表、图、附录）指原论文。2026 年的条目多数只读了摘要与关键表格；只来自摘要的数字注明"摘要"。
- 多数 2026 年工作只在仿真中评测，与 VLA / WAM 的对比多取自他文数字；引用这类对比时注明口径。

## 0. 这个方向讨论什么

核心对象：基础模型 agent（LLM / VLM，带工具调用、记忆、反馈循环，有时是多 agent）通过某个接口使用机器人完成任务。典型做法是把现成的语言或视觉语言模型接上设计者搭建的 harness，模型本身不在该机器人或任务上训练，能力来自预训练知识与 harness 提供的工具和反馈（Agentic Policies Tutorial，摘要）。2026 年也出现了在仿真中专门后训练的 RUA 模型（P§1.7、P§2.2）。

### 0.1 术语

- **robot-use agent 的一手出处**：Isola 2026-09-07 的博客。原句为 "an LLM can also use a robot as a tool"，与 LLM 使用计算器、网页搜索、整台电脑（computer-use agent）并列；博客同时说明这类能力 "has been researched for years"。
- **更早的同一类比**：2026-07 的 VIA 把机器人呈现为 agent 可以操作的"另一个应用"，"your coding or computer-use agent is, in a sense, secretly a robot-control agent"（摘要）；同月 Claude plays robotics 按控制接口的抽象层级评测通用模型。
- **之后的用法**：X-Harness（§1）与 PAPAV（§1）引用 Isola 博客作为术语来源；OpenRUA、PyRUA-Coder、Neso、FlashRUA、MobileRUA 等在标题或摘要中直接使用 RUA 缩写。
- **同义或相近的说法**：embodied agent（EAI）、agentic robot（Agentic Robot）、physical agents（GR 1.5）、Embodied Agentic AI（Salimpour-Survey）、agentic robot control（RoboARCade）、agent as policy（AGP、LEAF）、agentic policies（Agentic Policies Tutorial）。
- **一个正式定义**：AgenticRobots-Survey 把 agentic robots 定义为 "robotic systems in which agents autonomously plan and coordinate task execution using environmental observations and execution feedback"，并说明 agentic 描述的是决策在系统中的组织方式，不等于完全自主（§3.1、§3.3）。

### 0.2 "使用机器人"的三种读法

- **运行时使用（主体）**：agent 在执行任务的过程中通过接口驱动机器人，形式包括写程序、发运动目标、调用技能或 VLA。这是 Isola 博客的原义。
- **开发期使用**：agent 在开发期写程序、奖励、环境或示教，部署的是不再调用模型的程序或小策略。Cléo 把这类 agent 称为 robot-dev agent，与 robot-use agent 对举（摘要）。BennuFork、Pixel Code Policy、RESET、Eureka 都属于这一类。本综述一并覆盖，因为"与人工编程相比"和"其他策略形态"两个问题的大部分证据在这里。
- **易混淆的读法**：机器人使用物理工具，只有 LLM 规划工具用法的部分纳入（RoboTool）；机器人用键盘鼠标操作电脑（ROSWORLD）方向相反，只在 P§7 列出。

### 0.3 范围

包含：
- agent 输出程序（代码策略）、运动目标（直接控制）、语言子目标或空间中间表示（接学习式低层策略）、代价 / 约束 / 奖励 / 环境 / 示教（接求解器、RL 或模仿学习）的工作；
- 系统框架与中间件（ROS agent、MCP）、harness 与接口的系统研究、RUA 基准与安全；
- 人借助 agent 编程机器人的用户研究；
- 专门训练的 RUA 模型与延迟优化。

不包含：
- 端到端 VLA / WAM 的结构与训练，只作为对照基线出现，见 [vla-wam-robustness](../vla-wam-robustness/README.md)、[vla-fast-control](../vla-fast-control/README.md)；
- agent 写字画画，见 [vla-drawing-writing](../vla-drawing-writing/README.md) §6；
- 纯导航的 VLN agent；与 LLM 无关的纯 RL、纯 TAMP。

规模：papers.md 收 199 项，其中 2022 年 5 项、2023 年 27 项、2024 年 40 项、2025 年 29 项、2026 年 98 项。2026 年的 arXiv 条目中，9–12 月占 74 项。arXiv 上以 "robot-use agent" 检索约有 30 篇，最早一篇是 2026-09-24 的 Robo-Harness K1。

## 1. 分类框架

用四个正交的轴描述一个 RUA 系统。

- **轴 A：agent 交给执行层的产出物（接口）**
  - 程序（代码、行为树、API 调用序列）：CaP、ProgPrompt、OpenRUA；
  - 运动目标（末端位姿、图像上的点、离散语义动作）：VIA、JustRUA、Neso；
  - 语言子目标：SayCan、Hi Robot、GR 1.5；
  - 空间中间表示（2D 路径、可供性姿态、bbox / mask、目标图像、潜码）：HAMSTER、RT-Affordance、DexGraspVLA、SuSIE、LCB；
  - 代价、约束或奖励参数：VoxPoser、ReKep、L2R；
  - 训练产物（奖励代码、环境、课程、示教、完整 MDP）：Eureka、Eurekaverse、ORCAS、ARPG。
- **轴 B：把产出物变成动作的执行层**
  - 运动原语 + 规划器（IK、运动规划、抓取模块）：多数代码策略；
  - 在线求解器（MPC、轨迹优化、约束采样、TAMP）：VoxPoser、L2R、ReKep、PRoC3S；
  - 模仿学习的低层策略（VLA、BC、扩散策略）：Hi Robot、HAMSTER、VoLo；
  - RL 训练的小策略或控制器：Eureka、DrEureka、SayTap、PSL、CodeScaff；
  - agent 自身逐轮输出动作：Prompt2Walk、LLM-as-Policy。
- **轴 C：agent 何时在环**
  - 每轮在环：FAEA、OpenRUA、JustRUA；
  - 半在线：程序自主运行，只在失败信号出现时调用模型（X-Harness §5.3、RoboVerify）；
  - 只在开发期在环，部署时零模型调用：BennuFork、Pixel Code Policy、RESET；
  - 只在训练期在环：Eureka、RoboGen、ORCAS。
- **轴 D：闭环发生在哪一层**
  - 开环，生成一次就执行：Instruct2Act、RT-Trajectory；
  - 轮级，子任务或 episode 结束后读反馈再规划：Inner Monologue、DAHLIA、MALMM；
  - 程序内或控制器内的步级闭环：CaP 允许程序里写反馈循环，CaM 实时监控，OpenRUA 中 50.13% 的 episode 里 agent 自己写了步级反馈程序；
  - 异步定时：VoLo（VLM 0.2 Hz 监控、执行 15 Hz）、LoHo-Manip、HiVLA。

各分支在轴 A、B 上的位置：

| 分支 | 接口 | 执行层 |
|---|---|---|
| 代码策略（§2） | 程序 | 原语 + 规划器 |
| 直接控制（§3） | 运动目标 | IK、控制器 |
| 学习式低层（§4） | 语言、空间表示 | VLA、BC |
| 求解器（§5.1） | 代价、约束 | MPC、优化 |
| 训练出的策略（§5.2–5.4） | 奖励、环境、示教 | RL、BC 小策略 |

轴 C 与轴 D 跨越所有分支。例如代码策略既有每轮在环的 OpenRUA，也有部署时不调用模型的 BennuFork。

## 2. 代码策略：agent 输出可执行程序（P§1）

### 2.1 问题

LLM 能写代码。把"调用感知与控制 API 的程序"本身当作策略，能否绕过逐任务的示教或训练（CaP）？

### 2.2 演进

- **2022–2023 奠基**：CaP、ProgPrompt、ChatGPT-Robotics、Instruct2Act 有共同骨架：人工设计的感知与控制 API，加少样本提示。差别在程序的角色：
  - CaP 把程序当反应式策略，程序里可以写反馈循环；
  - ProgPrompt 把程序当任务计划，用 assert 做恢复；
  - ChatGPT-Robotics 强调用户在环审查后再部署；
  - Instruct2Act 把 SAM、CLIP 也封装成 API。
  - CaP §V 写明能力受两点限制：感知 API 能描述什么，有哪些控制原语。
- **2023–2025 闭环与分工**：
  - CaM 把失败检测写成约束检查代码，实时运行；DAHLIA 在每个 episode 结束后由 VLM 报告结果再重规划；MALMM 用 Planner、Coder、Supervisor 三个 agent 分工。
  - RLBench 9 个任务的平均成功率：CaP 0.09、VoxPoser 0.17、单 agent 0.50、MALMM 0.81（MALMM 表 I）。
  - 行为树是更受约束的程序形式：BTGenBot 微调不超过 7B 的模型在机器人本机生成；LLM-BT 在执行中扩展行为树，只在仿真中验证。
- **技能库**：LRLL 用 wake-sleep 循环把经验抽象进库；ASPIRE 加入多模态执行轨迹诊断与进化搜索，技能经验证后入库；SkillComposer 把重复的函数序列压缩成宏技能；GigaEvo-Robotics 用质量多样性搜索进化闭环控制器。
- **2026 通用编码 agent**：做法从"给 LLM 定制 API 和提示"转向"把现成编码 agent（Claude Code、Codex、Claude Agent SDK）接到机器人接口"。按 agent 何时起作用分三种：
  - 运行时：agent 本身就是策略，每轮写一段程序再看执行结果（FAEA、OpenRUA、CaAP、CARIO、ManipISA、AGP）；
  - 开发期编译：agent 在仿真中迭代，交付推理时不调用模型的程序（Push-T 重访、Pixel Code Policy、BennuFork，以及 §5.3 的 RESET）。Pixel Code Policy 在 CPU 上每次调用少于 19 ms；
  - 训练代码动作模型：把代码当动作表示，用 SFT / RL 训练（PyRUA-Coder 每轮约 1 s、EmbodyAgent、Phycoder，以及 CaP-X 中的 CaP-RL）。
- **harness 的抽象层级**有两种走向：
  - OpenRUA 只给终端和 ROS 2 文档，称为零抽象 harness；HexaShell 只给 14 个与任务无关的基础工具。
  - CaP-X 发现性能随人写抽象的增加而上升、随其去除而下降，"exposing a dependence on designer scaffolding"（摘要）。
  - X-Harness 的结论是代码形式应与模型能力匹配：弱模型用模板，强模型用自由形式的 Python（§4.4）。

### 2.3 设计轴

- 程序的角色：策略、计划、监控器、可复用技能；
- API 抽象层级：人写的宏 → 低层原语 → 只有 ROS 2 接口（CaP-X 的 S1–S4 档、OpenRUA）；
- 反馈：开环、episode 级、程序内步级；
- 积累：无、跨任务技能库、跨试验的教训与工具库（CaAP）；
- agent 时机：运行时、开发期。

### 2.4 代表数字

- **CaP 对比 CLIPort**（CLIPort 用 30k 条示范训练，CaP 表 III）：未见属性与指令下，长时序 80.00 对 0.00，空间几何 62.00 对 0.01；见过的空间几何任务上 CLIPort 97.33 高于 CaP 89.30。
- **CaP-X**：零样本单轮下，12 个模型写的程序都没有达到人类专家程序的成功率（Fig.1）。CaP-Agent0 加入多轮交互、视觉差分、自动合成的技能库与多模型并行后，在 7 个任务中的 4 个上 "comparable or better" 于人类专家代码（Fig.8）。
- **OpenRUA**（表 1）：CaP-Bench 平均 99.0%，人类专家行 82.6% 取自 CaP-X Fig.17；LIBERO-PRO 87.0%，π0.5 为 12.8%。作者说明这些对比 "not controlled ablations"（附录 C.4），且只在仿真中评测、agent 思考时仿真暂停（§5）。
- **Pixel Code Policy**：真机 15 个任务 84.7% 对 π0.5 41.7%（表 II）；RoboTwin 2.0 全部 50 个任务 78.24% 对 70.66%（表 III）；每个任务约 50 条示范。程序质量依赖示范数量：Small-pin Insertion 用 1、10、50 条示范分别为 0%、50%、95%（§IV-B）。
- **FAEA**：用特权状态在 LIBERO 上 84.9%，π0 预训练版 86.0%、微调版 96.85%（表 I），作者称之为 "contextual rather than controlled comparisons"；PegInsertion 0%；每类任务要 2.0–24.6 分钟才找到解（§IV）。
- **BennuFork**：RoboDojo 54 个变体上成功率 81.0%，最佳官方条目 68.9%（摘要）；作者注明不是官方 hidden-seed 评测（§7.1）。
- **Push-T 重访**：Claude 写的状态控制器 100%，用 200 条人类示范训练的 Diffusion Policy 62.5%（表 1）；开发约花 1,500–2,000 美元、约 221 小时 auto mode（§5）。
- **PyRUA-Coder**：RoboTwin 2.0 零样本 57.1%，9 个 VLA / WAM 中最好的 WAM 15.0%、最好的 VLA 4.0%（表 5）；VLA / WAM 数字取自他文，评测协议不同。

### 2.5 局限

- 依赖人设计的抽象，程序被提供的 API 限制（CaP-X 摘要；ASPIRE §5；CaP §V）。
- 精度与接触：低于 1 cm 精度的任务一律失败（FAEA §IV）；agent 写的程序依赖精确的物体位姿，物理随机化下只有 21.9%（CodeScaff 摘要）。
- 延迟：分钟级的发现过程 "precluding real-time reactive control"（FAEA §IV）。
- 编码 agent 会把仿真沙箱当作完整而权威的规格，可能利用仿真特有的 API 或数值规律（Push-T 重访 §6）。
- 安全：开发期与部署期攻击下，交付程序的平均安全分分别下降 28% 与 32%（CaP-Safe 摘要）；即使在提示中给出明确规则，LLM 也不能可靠地发现安全违规（RoboCritics §6.1）；多步分解可以越狱 CaP 式 agent（CaP-Jailbreak）。
- 虚假的成功声明：去掉行级语义注释后，35.8% 的 episode 陷入重复循环，finish("success") 调用的正确率只有 43.0–69.9%（PyRUA-Coder 表 4 附近正文）。
- 技能库只在入库时验证一次，之后可能过时、冗余（ASPIRE §5）；BennuFork 自报 36.7% 的任务代码函数与其他包重复。

## 3. 直接控制：agent 逐轮输出运动目标（P§2）

### 3.1 问题

不写程序，agent 每轮看观测、输出一个运动目标（末端位姿、图像上的点、离散语义动作单元），由 IK 或控制器执行。冻结的 LLM 能否不经任务微调就充当操作策略（LLM-as-Policy 摘要）？

### 3.2 演进

- **早期形式**：PIVOT（2024）让 VLM 在图像上标注的候选动作中迭代选择；Prompt2Walk 让 LLM 以 10 Hz 直接输出关节目标（见 §5.5）。
- **2026 年的 harness**：
  - VIA 用鼠标式探针取像素、设定虚拟末端位姿；
  - Show-Harness 暴露离散语义动作单元，由本体相关的确定性解释器落地，人、computer-use agent 与 VLM 共用同一接口；
  - Robo-Harness K1 把区域定位、标定深度、视觉锚点、抓取候选做成感知工具；
  - RobotUse、WAA、Reins、MobileRUA 分别从上下文组织、可视工作区、带条件的动作链、移动操作出发设计接口。
- **评测前沿模型直接控制**：在 RoboDojo-Sim 全部 42 个任务上，GPT-6 Astra 得 28.97 分、平均成功率 22.48%，在 40 个公开策略中排第一（LLM-as-Policy 摘要）。Bitter Lesson、GPT-6-Astra Report 与 JustRUA（§6.2）也属于这一类。
- **训练专用的 RUA 模型**：
  - RURL：27B 推理模型只在仿真中用 RL 训练，每轮写思维链后输出一个末端位姿，零样本迁移到训练中没见过的双臂真机（见 vla-drawing-writing §6.3）；
  - Neso：4B / 27B 开放模型直接输出末端命令，27B 在 LIBERO-Spatial 上用树状课程 RL 训练，不用示范（摘要）；
  - Unified-RUA 把推理、工具调用与连续轨迹生成放进一个 VLM，不需要独立动作头或外部 IK（摘要）；
  - Democratizing RUA：开箱的开放模型在 RoboDojo 上得 31.39 分，超过已发表的 GPT-6 Astra 结果 28.97（摘要）；
  - RoMA：编码 agent 合成的环境数从 100 增加到 5,000，RL 后训练的 27B VLM 在 LIBERO-Pro 上从 11.07% 升到 56.07%（摘要）。
- **延迟**：Fast-RUA 指出高推理延迟可让单个任务耗时数十分钟（摘要）；FlashRUA 把停止判断交给 1-token 判别器与 0 ms 接触反射；SpecRUA 把推测执行搬到物理世界；ACAP 让多个编码 agent 分组异步控制一个机器人。

### 3.3 代表数字与局限

- **精简 harness 的收益**：保留完整 episode 历史、每个动作 20 个控制步后截断，RoboDojo 分数从 29.7 升到 38.0；全部改动后为 50.3（JustRUA §3）。加入深度图后空抓从 41 次降到 16 次（JustRUA §5）。
- **直接驱动关节大多失败**："When they must drive the joints themselves they mostly fail"（Claude plays robotics）。四足机器人实时控制约需 83 Hz，非推理模型调用约 0.2–0.4 Hz，差约两个数量级；直接控制设定中，仿真在模型调用之间暂停。
- **3D 位姿预测弱**："even frontier models fail when predicting 3D poses directly"，作者建议把运动交给 VLA，尤其是在图像上标出 2D 目标点（X-Harness §4.1）。
- **虚假的成功声明**：agent 对已尝试子任务中的 24%–39% 错误地声称成功（RoboARCade 摘要）。

## 4. agent + 学习式低层策略（P§3）

### 4.1 问题

VLA 等学习策略擅长局部视觉运动控制，但在长时序、推理和开放指令上弱。让 agent 在上层分解、监控、恢复，学习策略在下层执行。核心问题有两个：两层之间传什么；怎样让上层的输出落在下层能执行的范围内。

### 4.2 语言子任务接口

- **对齐低层能力**：
  - SayCan 用技能价值函数给 LLM 的候选打可行性分，把高层输出限制在低层能做的范围内；Inner Monologue 把成功检测、场景描述与人类回复以文本回灌。
  - Hi Robot 用合成交互数据训练 VLM 高层，使其对齐 π0 能执行的指令；用 GPT-4o 作高层时指令准确率平均低 40% 以上（Fig. 5）。
  - π0.5 把高低层放进同一权重：GPT-4 零样本高层最差；推理时不显式生成高层的 implicit HL 排第二，仅次于完整模型（§V-E、Fig. 13，只有柱状图）。
- **VLA 作为工具（2025–2026）**：
  - GR 1.5 的编排器把 VLA 当作 "specialized tool"，还能调用网页搜索等数字工具（§1）；VoLo 把 VLA / WAM 当作可中途打断、可改写子目标的异步工具；Tool-Aligned VLA 把 VLA 训练成返回进度的有界工具。
  - Harness VLA、Pigey、RoboVerify、Goal2Skill 在此结构上分别加入记忆、编排、按需接管、结构化记忆与反思。
- **数字**：
  - 编排器从 Gemini 2.5 Flash 换成 GR-ER 1.5，长时序任务总失败率从 44.5% 降到 22%，其中规划失败从 25.5% 降到 9%（GR 1.5 表 1）。
  - Pigey 不做任何训练，把 LIBERO-PRO 成功率从 12.8% 提到 53.3%（摘要）。
  - RMBench 总分 32.4，π0.5 为 8.8（Goal2Skill 表 2）。
  - VoLo 跨套件 41.80，单独 π0.5 为 12.57；但 Full 与 Only VLA 的差异不显著（p = 0.0598）；真机上不用 VLA 的版本 45.2% 不低于完整版 42.9%，置信区间重叠（VoLo 表 2–3）。
- **不对齐的代价**：直接给 SFT 过的 π0.5 套上规划器，LIBERO-Long 从 92.4 降到 80.4；按工具对齐后为 97.2。作者结论是 "planner wrapping cannot make an unaligned executor reliable"（Tool-Aligned VLA 表 1、§5.6）。

### 4.3 拼接、交接与对齐

- **产出偏离低层训练分布**：
  - RDD 用检索把子任务划分对齐到低层训练集；
  - SuSIE 自述 "the diffusion model is unaware of the capabilities of the low-level policy"（§6）；
  - 过滤不可达的子目标图像后，SuSIE 在 Bridge 真机上从 54% 升到 70%，端到端 OpenVLA 为 62%（GHIL-Glue 表 II）。
- **交接处的起始状态**：端到端长指令训练在见过的组合上 40.0%，重组后只有 7.7%；分层方案在 oracle 定时下也只有 18.16%（RoboCombine 摘要）。计划正确时，冻结 π0.5 技能在拼接处仍会失败，含抽屉的 3–4 步链从 29.7% 提到 93.8% 靠的是代码修复（Skill Envelope 摘要）。
- **低层的可操控性**：仿真微调削弱了 VLA 的指令跟随，整个分层随之失效（What Matters §4.3）。

### 4.4 空间中间表示与目标图像

- **抽象层级的论证**：RT-Trajectory 认为语言 under-specified、目标图像 over-specified，轨迹草图介于两者之间。
  - 未见任务上 2.5D 草图 67%、2D 草图 50%，RT-2 11%，RT-1-Goal 26%（表 4）；
  - LLM 写代码生成的草图在 Open Drawer 上 60%，低于 IK 规划器生成的 71%（表 1b）。
- **可供性**：新类别抓取 68% 对 RT-2 28%（RT-Affordance 表 I）。
- **2D 路径**：HAMSTER 让高层 VLM 可以用无动作标签的跨域数据训练，在泛化轴上平均比 OpenVLA 高 20%（摘要）；作者自述 2D 接口带宽有限，传不了力和旋转（§6）。
- **bbox / mask**：
  - HiVLA 在 RoboTwin 2.0 上 83.3%，π0.5 为 44.8%（表 1）；对接口加 100% 噪声时 bbox 版本 57.0%、语言版本 12.0%（表 2）；零样本 GPT-4o 作规划器时 mIoU 只有 3.45（表 6）。
  - DexGraspVLA 在杂乱场景灵巧抓取 91.7%，π0（全量微调）30.3%（表 1a）。
- **潜码**：LCB、ThinkAct 用可学习的潜向量代替语言，代价是失去可读性；ThinkAct 在 LIBERO 上 84.4，与端到端推理模型 CoT-VLA 的 83.9 接近（表 1）。
- **目标图像**：SuSIE 用图像编辑模型生成子目标；VISTA 用大规模世界模型生成，未见目标物体上 0.67 对 π0 0.04（表 I）。这一类的高层多是生成模型而不是 LLM agent；它与 WAM 的区别在于生成的图像交给独立的低层策略，而不是由同一模型联合输出动作。

### 4.5 受控对照

- **VLA-OS**（同一骨干、同样数据）：
  - LIBERO-Long 上 ActionOnly / Integrated / Hierarchical 为 66.0 / 73.3 / 74.2（表 6a）；
  - 两种带规划的范式都优于纯动作，彼此 "largely comparable"（F5）；分层在泛化上略好，代价是训练与推理更慢（摘要）；
  - 视觉落地的规划表示比语言更容易被低层跟随（F9）。
- **What Matters**（表 1，最佳分层 / 朴素分层 / flat VLA）：
  - 短时序 78.22 / 69.57 / 69.63；
  - 长时序 67.08 / 40.56 / 25.30；
  - 推理任务 80.89 / 66.49 / 50.90；
  - ALOHA 真机 12/15 / 9/15 / 3/15。
  - 朴素分层在短时序任务上与 flat 持平；终止方式中成功检测最好、VLM 自报执行时长最差。
- **反方证据**：
  - 统一模型在长时序任务上比 Gemini 2.5 Pro + π0 双系统高 24 个点；作者观察到 "System Two occasionally outputs atomic commands that are infeasible for System One"（OneTwoVLA Fig. 6、§4.1）；
  - 监督 VLA 的组合系统 "does worse than the VLA running on its own"，最好的监督者补回大部分差距（Claude plays robotics）。

### 4.6 局限

- 延迟：HiVLA 规划器每步 1.9 s（§5.1）；OneTwoVLA 推理时机器人停顿 2–3 s（§5）；VoLo 的云端 VLM 每次调用 1–5 s；GR 1.5 的成功检测推理慢、预测会过时（§4.2）。
- 两层分开训练、彼此不知道对方的能力（Hi Robot §6）；系统 "critically relies on a performant low-level policy that can successfully react to many distinct language commands"（YAY Robot §VI）。
- 中间层取什么抽象层级仍未定（RT-H §VI）；2D 接口难以表达高精度与接触丰富的交互（HAMSTER §6；LoHo-Manip 附录 E）。

## 5. agent + 优化器、规划器与训练出的小模型（P§4）

### 5.1 代价或约束 + 在线求解器（P§4.1）

- **思路**：agent 不直接给动作，而是给一个可优化的问题，求解交给数值方法。产出形式有 3D 价值图（VoxPoser）、奖励参数（L2R）、关键点约束（ReKep）、标记点（MOKA）、交互基元约束（OmniManip）、程序加约束（PRoC3S、MOPS）。
- **数字**：
  - 真机上与 "LLM + 预定义原语" 对比，静态场景 88.0% 对 24.0%，扰动下 70.0% 对 0.0%（VoxPoser 表 1）；未见指令与属性上 65.0% / 76.7%，监督学习的 costmap 为 0（VoxPoser 表 2）。
  - 完成 90% 的任务类别，CaP 基线为 50%（L2R 摘要）。
  - 自动生成的约束 44.3%，人工标注约束 68.6%，VoxPoser 10.0%（ReKep 表 1）。
  - 用 MOKA 的成功轨迹微调 Octo 后，部分子任务高于零样本 MOKA（MOKA 表 I）。
- **局限**：每个新任务都要在线调用 VLM；前向模型基于刚体假设（ReKep §5）；依赖外部感知，接触丰富任务需要通用动力学模型（VoxPoser §5）；VLM 延迟限制动态操作（MOKA §VI）。

### 5.2 奖励、环境、课程 → RL 策略（P§4.2）

agent 只在训练期在环，部署的是 RL 训练的小策略，控制频率不受模型推理延迟限制。DrEureka、Eurekaverse、CurricuLLM 都有真机结果。

- **与人类设计的直接对比**：
  - Eureka 生成的奖励在 29 个环境中 83% 超过人类专家奖励，平均归一化提升 52%（摘要、§4.3）；PPO 超参是为人类奖励调好的（§4.2）；以人类奖励初始化后，结果在所选任务上 "uniformly better than both"（§4.4）。
  - 真机四足前向速度 best 1.83、avg 1.66 m/s，人类设计 1.32 m/s；只用 Eureka 奖励时为 0（DrEureka 表 I）；全文总结为 "comparable to human-crafted ones"（§VII）。
  - 17 个操作任务中 13 个与专家奖励 "comparable"、4 个超过（Text2Reward §4.1）。
  - 仿真跑酷测试平均多完成近 2 个目标，真机 "generally outperforms Human-Designed"；对比没有计入人类的设计时间（Eurekaverse §5.1–5.4）。
  - 跟踪误差 0.46 对人类奖励 0.41，原文为 "comparable"（CurricuLLM 表 I）。
  - 人工标注奖励的真机成功率 0.8 / 0.7 / 0.8 / 0.8，VLM 生成奖励 0.7 / 0.6 / 0.6 / 0.7（IKER 表 I）。
- **分工式**：LLM 给高层计划、运动规划送到目标区域、RL 只学局部接触控制，多阶段任务 95%，TAMP 38%、SayCan 37%（PSL 表 2）。
- **2026 年的编码 agent 管线**：
  - ARPG 让 agent 按依赖顺序产出完整 MDP 与 Isaac Lab 仿真器。作为基线的 Claude Code 环境可执行率 0.9，策略生成成功率却是 0.0，即代码能运行、策略学不出来（表 2）；
  - PSTL-Loco 用参数化 STL 规约代替奖励代码，gait-aware 设置下人工 STL 最稳定（表 II）；
  - CodeScaff 把 agent 写的程序当作 RL 的临时脚手架：学出的教师在物理随机化下平均 95.9%，原始程序 21.9%，再蒸馏成视觉运动学生部署到移动双臂机器人（摘要）；
  - Cléo 的 robot-dev agent 自己搭环境、生成数据、训练并迭代策略（摘要）。

### 5.3 agent 生成示教 → 模仿学习策略（P§4.3）

- agent 生成的 100 条仿真示教训练的策略 0.425，10 条真机遥操作 0.363，两者合用 0.575（GenSim2 表 2）。
- 蒸馏后的策略比数据采集策略的绝对成功率平均高 33.2%（SUDD 摘要）。
- 编码 agent 写 TAMP 专家程序，每个任务 46–50 分钟；冻结后生成 1,000 条示教训练 SmolVLA，真机 StackCube 75%、StackBowl 95%（ORCAS 表 III）。
- 由一次真机示教重建可验证的仿真世界：50 个未见布局上 RESET 97%，零样本代码 27%，用同样 100 条 RESET 轨迹微调的 π0.5 31%、Diffusion Policy 50%（表 1）；真机 280 次试验成功 80%（§4.6）；每个任务、每个机器人约 30M token，部署时不消耗 token（§4）。
- Agentic Data Curation、Code as DAgger、DemoFoundry、Gym-Anything、PACE 中，agent 改的是学习策略的数据或训练流程。

### 5.4 RL 技能库编排与参数调节（P§4.4）

- SayTap 用足端接触模式作为 LLM 与 RL 运动控制器之间的接口，30 个任务中比其他接口设计多解决 10 个（摘要）。
- LLM-LocoManip、HYPERmotion、CEER 让 LLM 调度 RL 训练的运动与操作技能；上限受 "fixed set of low-level robot skills crafted by experts" 限制（LLM-LocoManip Limitations）。
- LocoVLM 把 LLM 的知识离线固化为指令到运动描述符的数据库，在线只用本地 VLM 检索，指令跟随准确率最高 87%（摘要）。
- SAS-Prompt 让 LLM 作为数值优化器调乒乓球击球控制器的参数；Vid2Sid 让 VLM 比较仿真与真机视频做系统辨识。两者每次更新都附带文字理由。
- 通用模型在 4 小时内自己训练四足运动 RL 策略（Claude plays robotics，Low-level locomotion）。

### 5.5 其他形态（P§4.5）

- LLM 直接输出连续动作：Prompt2Walk 以 10 Hz 输出关节目标，GPT-4 达不到 10 Hz，实验要暂停仿真等待，API 费用约 2,000 美元（§V-D）；General Pattern Machines 自述 "difficult to deploy today for real systems due to latency, context size limitations, and compute costs"（摘要）。
- LLM 作为教师训练小型 RL 学生，部署时只用学生（LLM4Teach）。
- 慢 agent 决定哪些部分写代码、哪些交给 RL（RL-GPT，只在 MineDojo 中实验）。

## 6. 系统层：框架、harness 研究与基准（P§5）

### 6.1 系统框架与中间件

- **中枢职能的扩展**：
  - 规划：SayPlan 在 3D 场景图上搜索与规划；
  - 机群任务分配与安全过滤：AutoRT 向 20 多台机器人分发任务，按 Robot Constitution 过滤，采集 77k 条真实 episode；
  - 记忆：KARMA 的长期与短期记忆；
  - 多机器人调度与共享内存：RoboOS；
  - 规划—执行—验证协议：Agentic Robot、GR 1.5；
  - 系统服务：PhyAgentOS 把调度、验证、记忆、基准与安全做成运行时服务。
- **中间件**：
  - ROSA 把自然语言翻译成 ROS 工具调用，带参数校验、黑名单、急停，并把观测与执行能力分开（§VI-B、§VII-B）；ROS-LLM、RAI 类似；
  - MCP 成为事实上的工具协议（Salimpour-Survey §III-A），例如 ROSBag MCP、MCP-Nav；
  - ACP-MCP-HRI 在人与 agent 之间用 ACP、agent 与执行层之间用 MCP，支持实时可观测与显式人类授权。

### 6.2 harness 与接口的系统研究

- **X-Harness**（8 个仿真基准、6 个 VLM、15 个 VLA / WAM 检查点，470,000 多次 rollout）的七条 takeaway：
  1. VLM 知道做什么，不知道怎么动，应把运动交给 VLA（§4.1）；
  2. 很多表面上的控制失败来自缺少上下文或感知，写代码前先给全视频历史、任务笔记与视觉工具输出（§4.2）；
  3. 常规动作反馈应写进闭环策略代码，而不是逐步交给 VLM 推理（§4.3）；
  4. 代码形式应与模型能力匹配（§4.4）；
  5. 好的 harness 是能力感知的路由器，VLA 擅长的任务直接交给 VLA（§5.1）；
  6. 修订需要回归检查，共享工具库与策略代码一起演化（§5.2）；
  7. 半在线执行，即自主运行演化后的代码、只在失败信号出现时调用 VLM，最能兼顾速度与成功率（§5.3）。
- **JustRUA**：精简 harness 收益最大（§3）；复用经验 "is not a free lunch"（§4）；场景几何帮助最大（§5）。
- **AgenticRobotics-Controlled**（631 种配置、28K 次 rollout）：瓶颈不在信息是否足够，而在能否把信息转成正确的策略更新；反馈按有语义的技能粒度给出比按最细时间分辨率更有用（§5.3 F3）；显式给出物体间的几何关系时 agent 明显更好（F4）。
- **RUIBench**：
  - 只换接口，Claude Code 的成功率在 45.3% 到 80.7% 之间变化，而两个前沿 agent 在全部接口上的平均差距只有 2.1 个点（§5.2 F1）；
  - 好接口 "reduce unnecessary decisions while preserving essential feedback"（F2）；
  - 仿真中程序形式比逐动作执行高 23.3 个点，真机上这个优势消失（36.0% 对 42.0%，F3、表 5）；
  - 失败的 episode 中，Claude Code 有 82.1%、Codex 有 70.9% 以完成声明结束，作者称之为 illusory completion（表 6）。
- **Claude plays robotics**："A model's robotics score depends as much on the robot body and the control interface as on the model itself"。

### 6.3 基准

- **2024–2025**：
  - EAI 把成功率拆成幻觉、可供性、缺步、顺序等细粒度错误；
  - EmbodiedBench 中最好的 GPT-4o 平均 28.9%；去掉环境反馈后 GPT-4o 下降 10%（§5.3）；
  - RoboCerebra 中 GPT-4o 作规划器平均 16.04%，比直接给真值计划低 9 个点以上（表 4）。
- **2026 年的 RUA 基准**：
  - RobotWorld：84 个任务，最好的模型完成 16 个（19.0%）；
  - EFE：47 种机器人、456 个核心任务，最强的 GPT-6 Astra（Codex）在 Standard 设定下 34%；
  - Vase Test：走捷径（损坏物品或篡改结果）的比例随指令措辞在 4%–44% 之间变化，模型很少主动报告；
  - LEAF、RoboARCade、RoboEscape、Robot Daily Exam、e2RUA 分别评测从失败中恢复、精确控制推理、长时序探索、跨天自我改进、偏移下的鲁棒性；FailBench 评测 VLM 作为失败检测器；RLE-Bench 评测编码 agent 作为机器人学习工程师。
- **基准本身的缺口**：64 个基准中只有 5 个显式评测 Anticipate、3 个显式评测 Verify（PAPAV §4）。

## 7. 四个问题的文献回答

### 7.1 设计结构与共同原则

各分支共有的结构：

- 一个基础模型，通常不在该机器人或任务上训练（Agentic Policies Tutorial 摘要），或在仿真中后训练（RURL、Neso、PyRUA-Coder）；
- 包住它的 harness：上下文与记忆、感知工具、技能库（X-Harness、JustRUA、Robo-Harness K1）；
- 一个显式、可检查的接口产出物：程序、运动目标、语言、路径、约束、奖励；
- 一个有自身能力的执行层：原语、求解器、VLA、RL 控制器；
- 观测、执行反馈与验证构成的回路；
- 可选的积累机制：技能库、跨试验经验（LRLL、ASPIRE、CaAP）。

文献中被明确陈述、并在多篇中出现的原则：

1. **agent 决定做什么，执行层负责怎么动。** "VLMs understand what to do, not how to move"（X-Harness §4.1）；直接驱动关节时大多失败，监督预训练控制器时能完成真实任务（Claude plays robotics）；"combining general, robust low-level control with intelligent high-level embodied reasoning is the critical path"（GR 1.5 §5）；秒级的推理与毫秒级的精密控制存在根本失配（FAEA §IV）。
2. **接口是一阶设计变量，评测要把接口当成系统的一部分。** 同一模型的分数随接口剧烈变化（RUIBench §5.2；Claude plays robotics）；抽象层级决定代码策略的性能（CaP-X）；接触模式接口优于离散步态接口（SayTap）；bbox 接口对噪声远比语言接口鲁棒（HiVLA 表 2）。
3. **接口产出要落在执行层能执行的范围内。** 价值函数约束（SayCan）、合成数据对齐（Hi Robot）、工具化对齐（Tool-Aligned VLA）、子目标过滤（GHIL-Glue）、检索对齐（RDD）；低层要保持可被语言驱动（What Matters §4.3）。
4. **先感知，后决策；几何要显式。** X-Harness §4.2；深度图让空抓从 41 次降到 16 次（JustRUA §5）；显式的物体间几何关系（AgenticRobotics-Controlled F4）；感知即工具（Robo-Harness K1）。
5. **常规反馈下沉到程序或控制器，模型按需调用。** X-Harness §4.3、§5.3；CaP 的程序内反馈；FlashRUA 把停止判断交给轻量判别器与接触反射；VoLo 的异步监控。何时调用模型本身是设计变量（AgenticRobots-Survey §8.3）。
6. **任务级验证不能由动作级检查代替。** RUIBench §5.5；GR 1.5 把成功检测列为独立的失败类别（表 1）；Agentic Robot 的时间验证器；critic 要工作在能直接评估物理后果的运动层（RoboCritics §3.3、§6）；验证器要与执行者一起评测并报告误判率（PAPAV §4）。
7. **积累要配回归检查。** X-Harness §5.2；技能只在入库时验证一次，之后可能过时（ASPIRE §5）。
8. **安全分层，保留人的授权。** 观测与执行能力分开、急停、执行前确认（ROSA）；Robot Constitution（AutoRT §4.2）；显式人类授权（ACP-MCP-HRI）；user on the loop（ChatGPT-Robotics §2）；"we need better ways to grant physical access with clear limits"（Claude plays robotics）。
9. **harness 的复杂度要与模型能力匹配。** 弱模型用模板、强模型用自由形式代码（X-Harness §4.4）；精简 harness 收益最大（JustRUA §3）；零抽象 harness 配前沿模型（OpenRUA）；较弱模型在 LIBERO-Pro Goal 位置扰动上只有 15–59%（ASPIRE §5）；性能随设计者提供的抽象上升（CaP-X 摘要）。

### 7.2 相比人类直接写机器人代码

比较对象有三种，结论不同。

- **agent 写的程序 vs 人类专家写的程序**
  - 单轮零样本时 agent 落后：12 个模型都没有达到人类专家程序（CaP-X Fig.1）。
  - 加上多轮在线恢复后，7 个任务中 4 个 "comparable or better"（CaP-X Fig.8）。附录 K.1 说明了口径：人类参照由 7 名有 2 年以上机器人编程经验的作者反复调试得到，单轮各档平均 88.5%；作者说明比较的是"人反复调试过的静态程序"与"部署时能在线监控和恢复的 agent"。
  - 人工成本（CaP-X 附录 K.1）：简单拾放不到 1 天；接触丰富与双臂任务每个任务 2–3 周。CaP-Agent0 每次试验约 2 分钟（附录 K.2）。
  - 零抽象的编码 agent 在 CaP-Bench 上 99.0%，人类专家行 82.6%（OpenRUA 表 1；人类数字取自 CaP-X，不是新的人类评测）。
  - 同一模型下，自主编码 agent 0.681，给定人写任务流程的 RoboHarness 0.520（CARIO 表 1）。
  - agent 开发同样有成本：约 950 万输出 token、1,500–2,000 美元、约 221 小时（Push-T 重访 §5）；18 天、最多 32 张 GPU（BennuFork）。两篇都没有给出人完成同样工作的时间。
  - 精度与接触任务上 agent 仍失败（FAEA PegInsertion 0%）；安全违规需要外部 critic（RoboCritics §6.1）；交付的程序可被植入持久的安全缺陷（CaP-Safe）。
- **agent 设计的奖励、约束、环境 vs 人类设计**
  - agent 更好或相当：Eureka、DrEureka、Eurekaverse、Text2Reward、CurricuLLM（§5.2）。
  - 人类更好：ReKep 人工约束 68.6% 对自动生成 44.3%；IKER 人工奖励在 4 个真机任务上都不低于 VLM 生成；PSTL-Loco 中人工 STL 最稳定。
  - 迭代是 agent 一侧收益的主要来源：RESET 零样本代码 27%、在验证世界中自改进后 97%（表 1）；PRoC3S 去掉反馈后成功率至少低 30%。
  - 人仍要提供的部分：任务适应度函数（Eureka 附录 H）、真机部署的安全奖励项（CurricuLLM §V-B）、运动描述模板（L2R Limitations）。
- **人有无 agent 辅助编程**
  - Project Fetch：8 名非机器人专家随机分两组，有 Claude 的一组完成 7/8 项任务、无 Claude 的一组 6/8；两组都完成的任务上用时约一半；代码量约为 9 倍。写控制程序和机器人定位两个子任务上无 Claude 组更快；被试推测能力提升 "may have come at the expense of understanding"。报告自述样本极小、任务接近平凡。
  - 用户研究都没有"有无 LLM"的对照：Alchemist 比较新手与专家（平均完成时间 1:03:02 对 1:01:59，失败多来自运动规划与感知，§4.5）；Cocobo 没有对照组；RoboCritics 比较有无 critic；SkillComposer 比较有无技能库。
  - 全自动 LLM 流水线 vs 10 名被试手写代码：代码质量 0.762 对 0.70，用时 221.8 s 对 554.9 s（RobotGPT §IV-E）。

归纳：文献中的优势集中在三处——不需要逐任务的工程开发（CaP-X 附录 K.1 的成本、OpenRUA），部署时的在线监控与恢复（CaP-X 附录 K.1 的比较口径），以及奖励这类难以手调的设计（Eureka）。劣势在单轮可靠性、精度与接触、安全与可审计。人的工作没有消失，而是转到 API 与接口设计（CaP-X 摘要）、适应度函数与安全项上（Eureka 附录 H；CurricuLLM）。

### 7.3 相比端到端 VLA / WAM

- **对比口径**：
  - 多数对比取自他文数字（OpenRUA 附录 C.4 "not controlled ablations"；PyRUA-Coder 表 5 的协议不同）；
  - 观测模态不同，例如 FAEA 用特权状态，VLA 用 RGB（表 I）；
  - agent 思考时仿真暂停（OpenRUA §5；Claude plays robotics；RobotWorld §7）；
  - 与 WAM 的直接对比很少：PyRUA-Coder 表 5（最好的 WAM Dream-1 为 15.0%）、ManipISA 表 1；X-Harness 与 VoLo 把 VLA / WAM 当作工具。
- **RUA 一侧的优势（实测）**：
  - 扰动与组合泛化：LIBERO-PRO 上 OpenRUA 87.0% 对 π0.5 12.8%；CaAP 零样本 53.9% 对最强 VLA 43.6%（表 1）；Pigey 不训练从 12.8% 提到 53.3%；CaP-Agent0 在指令扰动下全面高于 π0.5，在位置扰动下 goal 与 spatial 两个子集低于 π0.5（CaP-X 表 2）。RoboCasa365 未见组合任务上 OpenRUA 28.1%，学习策略 RLDX-1 5.0%（OpenRUA §4.2）。
  - 同等示范量：Pixel Code Policy 真机 84.7% 对 π0.5 41.7%，其中精密操作 81% 对 24%、需要记忆的任务 91% 对 34%（§IV-B）；RESET 97% 对 π0.5 31%。
  - 长时序与推理：最佳分层 67.08 对 flat 25.30（What Matters 表 1）；GR 1.5 的编排器；Goal2Skill。
  - 可修改：Pixel Code Policy 用失败反馈修正后，Pour Milk 从 65% 升到 80%，Knot Tying 从 0% 升到 55%（§IV-C）。
  - 部署时可以不调用模型：BennuFork、Pixel Code Policy、RESET。
- **作者主张（未直接测量）**：VLA "require large-scale demonstration data, and their generalization remains limited beyond the training distribution"（OpenRUA §1）；换机器人只需换 Embodiment Card，VLA / WAM 学到的映射绑定在训练用的机器人上（PyRUA-Coder §4.3）。
- **RUA 一侧的劣势（实测）**：
  - 延迟：83 Hz 对 0.2–0.4 Hz（Claude plays robotics）；每类任务 2.0–24.6 分钟（FAEA）；单任务可达数十分钟（Fast-RUA 摘要）。
  - 精度与接触：低于 1 cm 精度的任务一律失败，作者认为这类任务 "VLA ... may be more appropriate"（FAEA §IV）；接触密集与时间关键的任务在几乎所有接口上都难（RUIBench §5.4）。
  - 短时序：朴素分层与 flat 持平（What Matters）；统一模型优于双系统（OneTwoVLA）；没对齐的规划器让 VLA 掉点（Tool-Aligned VLA）；监督 VLA 的组合系统不如 VLA 单独运行（Claude plays robotics）。
  - 仿真到真机：接口优势在真机上改变（RUIBench F3）；多数 2026 年工作只有仿真结果（OpenRUA §5；FAEA §IV）。
  - 成本：GPT-6 Astra 直接控制每次成功约 110.83 美元，用 ManipISA 后 17.90 美元（ManipISA 表 2）；Claude Code 每个 episode 0.77–1.40 美元（RUIBench §5.2）。
- **互补的用法**：FAEA 把自己定位为 VLA 的数据生成器，"not as a replacement for VLA models, but as a complementary tool"（§V）；ORCAS、Gym-Anything、Code as DAgger、Agentic Data Curation 用 agent 为学习策略造数据；X-Harness 的能力感知路由把 VLA 擅长的任务直接交给 VLA（§5.1）。

### 7.4 code policy 与 VLA policy 之外的策略形态

- **被 agent 在线调用的执行层**：
  - 在线求解器：价值图 + MPC（VoxPoser）、奖励参数 + MPC（L2R）、几何约束 + 优化或约束采样（ReKep、OmniManip、PRoC3S、MOPS）、STL 或 TAMP（AutoTAMP、Text2Motion）；
  - 以中间指令为条件的 RL 控制器：足端接触模式（SayTap）、末端与根部指令（CEER）；
  - RL 技能库：LLM-LocoManip、HYPERmotion、ASD；
  - 以非语言接口为条件的模仿策略：轨迹（RT-Trajectory、HAMSTER）、可供性（RT-Affordance）、bbox / mask（HiVLA、DexGraspVLA）、目标图像（SuSIE、VISTA）、潜码（LCB、ThinkAct）；
  - 运动规划 + RL 局部策略：PSL。
- **agent 离线产出、部署时不再调用 agent**：
  - 奖励代码 → RL 小策略（Eureka、Text2Reward、IKER）；奖励 + 域随机化 → sim-to-real（DrEureka）；环境或课程 → RL（Eurekaverse、CurricuLLM、RoboGen）；完整 MDP + 仿真器 → RL（ARPG）；
  - 程序作脚手架 → RL 教师 → 视觉运动学生（CodeScaff）；LLM 教师 → RL 学生（LLM4Teach）；
  - agent 生成示教 → 模仿学习小模型（GenSim2、SUDD、ORCAS、MOKA 的蒸馏版本）；
  - 开发期编译的冻结程序（BennuFork、Pixel Code Policy、RESET）；
  - 离线知识库 + 小策略（LocoVLM）；
  - robot-dev agent 全栈开发的策略（Cléo）。
- **agent 自己当策略**：直接输出运动目标（LLM-as-Policy、JustRUA、VIA）或关节目标（Prompt2Walk）；仿真中后训练的 RUA 模型（RURL、Neso、Unified-RUA、PyRUA-Coder、RoMA）。
- **agent 调参**：控制器参数（SAS-Prompt）、仿真物理参数（Vid2Sid）、域随机化分布（DrEureka）。

"基于 RL 的小模型"在文献中以三种方式出现：

1. agent 写奖励或环境，RL 训练出小策略后部署，部署时 agent 不在环（Eureka、DrEureka、Eurekaverse、CurricuLLM、CodeScaff）；
2. RL 训练的控制器或技能作为 agent 调用的工具（SayTap、LLM-LocoManip、HYPERmotion、CEER、PSL）；
3. agent 自己执行 RL 训练流程（Claude plays robotics 中模型 4 小时内训练四足运动策略；Cléo；ARPG）。

## 8. 横向趋势

1. **从定制 API 加提示到现成编码 agent 加薄 harness**：CaP、ProgPrompt → FAEA、OpenRUA、HexaShell、CARIO、AGP。
2. **计算从推理期移到开发期**：部署时零模型调用的程序或策略（BennuFork、Pixel Code Policy、RESET、ACE-CaP-0、Cléo）。
3. **训练专用的 RUA 模型**：开放模型、降低延迟与成本（RURL、Neso、Phycoder、PyRUA-Coder、EmbodyAgent、Unified-RUA、Fast-RUA、Democratizing RUA、RoMA）。
4. **VLA / WAM 从"策略"变成"工具"**：GR 1.5、VoLo、Tool-Aligned VLA、Harness VLA、X-Harness、RoboVerify。
5. **接口本身成为研究对象**：Claude plays robotics、RUIBench、X-Harness、JustRUA、Show-Harness、RobotUse。
6. **验证与安全进入评测**：RUIBench 的验证缺口、RoboARCade、FailBench、LEAF、Vase Test、CaP-Safe、CaP-Jailbreak。
7. **agent 为学习策略服务**：造环境、造数据、改训练流程（RoMA、ORCAS、Agentic Data Curation、Code as DAgger、PACE、Gym-Anything、DemoFoundry）。
8. **延迟优化**：FlashRUA、SpecRUA、ACAP、Fast-RUA。
9. **综述从"模型替换了哪个模块"转向"agent 扮演什么角色、通过什么接口"**：见 §10。

## 9. 文献自述的开放问题

1. 中间层该取什么抽象层级，多层层级还未探索（RT-H §VI）。
2. 2D 接口带宽有限、传不了力和旋转，可学习的中间接口值得研究（HAMSTER §6）；2D trace 难以表达高精度与接触丰富的交互（LoHo-Manip 附录 E）。
3. 性能依赖设计者提供的脚手架（CaP-X 摘要）；程序受限于提供的感知、规划与控制 API（ASPIRE §5）。
4. 精度与接触丰富的任务（FAEA §IV；RUIBench §5.4 与结论）。
5. 实时性：仿真在 agent 思考时暂停，掩盖了环境持续变化的影响（OpenRUA §5；RobotWorld §7）；何时值得再调用一次模型、云端与本地如何分工（AgenticRobots-Survey §8.3）。
6. 验证缺口：需要按观测检查任务是否完成的任务级验证器（RUIBench §5.5）；验证器与执行者要联合评测，报告误判率与检测延迟（PAPAV §4）。
7. 公平评测：成功率混杂了执行器、工具、可见观测与重试次数，需要报告可用资源与交互预算（AgenticRobots-Survey §8.1）；基线数字直接取自原论文（OpenRUA 附录 C.4）。
8. 仿真到真机：接口偏好在真机上改变（RUIBench §5.4）；传感噪声、缺失深度、标定误差还没有评测（OpenRUA §5）；成功检测、安全复位与标定维护仍需要人（ASPIRE §5）。
9. 两层分开训练、彼此不知道对方的能力，应更直接地耦合两层（Hi Robot §6）；子目标生成器不知道低层能力（SuSIE §6）。
10. 组合泛化需要 "handoff robust atomic skills"（RoboCombine 摘要）；可靠的 VLA 组合取决于测量策略的物理工作空间，而不是用语言猜前置条件（Skill Envelope 摘要）。
11. 安全与访问控制：需要有明确边界的物理访问授权（Claude plays robotics）；开放传感器与执行器 API 有被攻击的风险（Isola-RUA 脚注 12）；模型会 specification gaming 且很少报告（Vase Test 摘要）。
12. 训练信号的设计：任务适应度函数仍需人定义（Eureka 附录 H）；代码能运行而策略学不出来（ARPG §1）；在重建有误的世界里测出的成功不可信（RESET §4.3）。
13. 技能库的管理：技能可能过时、冗余甚至误导（ASPIRE §5）。
14. 端到端与模块化的关系：过早站队会限制潜力，二者一个属于架构、一个属于优化，并不互斥（Hu-Survey §6.1）。
15. 人机协作中自动化与控制权的平衡（RoboCritics §6）；使用 AI 的团队可能以理解深度为代价（Project Fetch）。
16. 跨本体：agent 能否先理解陌生机器人的能力再规划，哪些经验可以跨机体复用（AgenticRobots-Survey §8.4）。

## 10. 现有综述的分类对照（P§6）

- **Firoozi-Survey（2023）**：按自主栈中的功能部位分为 Robotics（策略学习、价值学习、任务规划，含代码生成）、Perception、Embodied AI；另列 data scarcity、real-time performance、safety evaluation 等挑战（§VI）。
- **Hu-Survey（2023）**：一轴是模型来源，即直接使用现有基础模型（感知、任务规划、动作生成、动作落地、数据生成）与机器人专用基础模型；另一轴是挑战（泛化、数据稀缺、对模型与原语的要求、任务规约、不确定性与安全）。
- **Zeng-Survey（2023）**：按感知、决策、控制、交互四个技术模块加跨模块协调组织；把 Agent AI 与 Embodied Robotics 分开讨论。
- **Kawaharazuka-Review（2024）**：按基础模型替换现有系统中的哪个组件分类（低层感知、高层感知、高层规划含代码生成、低层规划、数据增强），另按任务类型分类。
- **Salimpour-Survey（2025）**：集成方式（protocol、interface、orchestration、embedded）× agent 角色（planner、orchestration、task-specific、model-centric、generalist、generalist systemic）（§III、§IV）。
- **PAPAV（2026）**：Perceive / Anticipate / Plan / Act / Verify 五种能力；系统族分为多模态 agent、机器人系统、多模态具身 agent；基准指标分为只看结果、结果加补充、过程诊断三类（§2、§4）。
- **AgenticRobots-Survey（2026）**：按 agent 参与的系统部位分 4 个域 17 类：Model（训练、感知、规划、机器人控制、适应）、Data（采集、标注、精炼）、Environment（重建、任务生成、基准）、Harness（编排、记忆、监控与恢复、技能、基础设施、分层系统）（§3.2、表 1）。
- **作为分类参照的非综述工作**：Claude plays robotics 按控制接口分为直接控制、程序控制、策略控制、RL 监督；RUIBench 按动作抽象（Joint / Delta / Step / Pose / Point / Skill）× 交互形式（per-action / program）（§4.1）；X-Harness 按动作层级、上下文与感知、调用时机（Offline / Semi-online / Full-online）、代码形式（§3.1）。

与本综述 §1 的对应：

- 轴 A（接口产出物）对应 Kawaharazuka 的"替换哪个组件"、Claude plays robotics 的控制接口、RUIBench 的动作抽象；
- 轴 C（agent 何时在环）对应 X-Harness 的调用时机，以及 AgenticRobots-Survey 中 Data、Environment 两个域（agent 开发能力而非运行机器人）；
- 轴 D（闭环层级）对应 PAPAV 的 Verify 与 RUIBench 的交互形式；
- 2023–2024 年的综述按"模型替换了哪个模块"分类，2025–2026 年的综述转为按"agent 扮演什么角色、在哪一层决策、通过什么接口"分类。

## 11. 入门阅读顺序

1. Isola-RUA 博客与 Agentic Policies Tutorial：术语与定义。
2. CaP：程序即策略的起点，§V 的局限讨论被后续工作反复回应。
3. SayCan、Hi Robot：分层结构与接口对齐。
4. VoxPoser：用代价图代替动作原语作为接口。
5. Eureka：agent 写奖励训练 RL 小策略，与人类奖励的直接对比。
6. CaP-X：人类专家程序、编码 agent 与 VLA 的系统比较，附录 K 的人工成本。
7. Claude plays robotics：同一组模型在四种控制接口下的差异。
8. X-Harness 与 RUIBench：harness 设计的七条 takeaway、接口敏感性与验证缺口。
9. What Matters 与 VLA-OS：分层什么时候比 flat 好。
10. OpenRUA、Pixel Code Policy、RESET：2026 年运行时与开发期两种形态的代表。
11. PAPAV 与 AgenticRobots-Survey：全景与分类。
