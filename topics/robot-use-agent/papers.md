# robot-use-agent 论文目录

- 快照日期：2026-12-12
- 年份：首次公开的年份（arXiv v1 或正式发表，取较早者）。
- 会议/期刊：arXiv comment / journal-ref 字段或论文集页面确认的发表处；"预印本" 表示未找到发表处，技术报告也记为预印本。标 † 的发表处只见于 PDF 页眉或二手来源，见根目录 `issues.md` → ISSUE-013。
- 标题、年份、arXiv 编号经 arxiv.org abs 页核实；不在 arXiv 上的博客、报告给出官方页面。
- 与其他方向重复的论文沿用其他方向 `papers.md` 中的简称与发表处。
- 分节对应 [survey.md](survey.md) 的分类；一篇论文只列在主归属的一节。

## 1. 代码策略：agent 输出可执行程序

### 1.1. 奠基工作

- **CaP** · 2022 · 预印本 · [arXiv 2209.07753](https://arxiv.org/abs/2209.07753) · [项目](https://code-as-policies.github.io)
  - Code as Policies: Language Model Programs for Embodied Control
  - LLM 写调用感知 API 与控制原语的 Python 程序，把程序本身当策略；层级生成未定义函数
- **ProgPrompt** · 2022 · 预印本 · [arXiv 2209.11302](https://arxiv.org/abs/2209.11302) · [项目](http://progprompt.github.io)
  - ProgPrompt: Generating Situated Robot Task Plans using Large Language Models
  - 提示中以程序形式声明可用动作与对象，LLM 输出带 assert 恢复的程序式任务计划
- **ChatGPT-Robotics** · 2023 · 预印本 · [arXiv 2306.17582](https://arxiv.org/abs/2306.17582)
  - ChatGPT for Robotics: Design Principles and Model Abilities
  - 高层函数库 + 提示原则 + 用户在环审查后部署的工作流，覆盖无人机、机械臂等平台
- **Instruct2Act** · 2023 · 预印本 · [arXiv 2305.11176](https://arxiv.org/abs/2305.11176) · [项目](https://github.com/OpenGVLab/Instruct2Act)
  - Instruct2Act: Mapping Multi-modality Instructions to Robotic Actions with Large Language Model
  - 把 SAM、CLIP 封装成感知 API，多模态指令转成调用感知与动作原语的程序；VIMABench 上与 VIMA 对比

### 1.2. 闭环、监控、多 agent 与专用代码模型

- **Demo2Code** · 2023 · 预印本 · [arXiv 2305.16744](https://arxiv.org/abs/2305.16744) · [项目](https://portal-cornell.github.io/demo2code/)
  - Demo2Code: From Summarizing Demonstrations to Synthesizing Code via Extended Chain-of-Thought
  - 先把示范递归摘要成任务规格，再递归展开成代码
- **RoboTool** · 2023 · 预印本 · [arXiv 2310.13065](https://arxiv.org/abs/2310.13065) · [项目](https://creative-robotool.github.io/)
  - Creative Robot Tool Use with Large Language Models
  - Analyzer、Planner、Calculator、Coder 四个 LLM 模块推出隐含物理约束，写代码完成创造性的工具使用
- **RoboCodeX** · 2024 · 预印本 · [arXiv 2402.16117](https://arxiv.org/abs/2402.16117)
  - RoboCodeX: Multimodal Code Generation for Robotic Behavior Synthesis
  - 用多模态推理数据训练专用代码 VLM，输出以对象为中心的树状代码
- **CaM** · 2024 · CVPR 2025 · [arXiv 2412.04455](https://arxiv.org/abs/2412.04455) · [项目](https://zhoues.github.io/Code-as-Monitor/)
  - Code-as-Monitor: Constraint-aware Visual Programming for Reactive and Proactive Robotic Failure Detection
  - VLM 把失败检测写成时空约束检查代码，实时做反应式与预防式检测
- **MALMM** · 2024 · 预印本 · [arXiv 2411.17636](https://arxiv.org/abs/2411.17636)
  - MALMM: Multi-Agent Large Language Models for Zero-Shot Robotics Manipulation
  - Planner、Coder、Supervisor 三个 LLM agent 分工，每个子任务后读观测再规划；RLBench 上与 CaP、VoxPoser 对比
- **DAHLIA** · 2025 · IROS 2026 · [arXiv 2503.21969](https://arxiv.org/abs/2503.21969)
  - Robotic Long-Horizon Manipulation with Progressive In-Context Code Generation and Episodic Feedback
  - 渐进组织的上下文示例生成代码计划，episode 结束后由 VLM 报告结果再重规划
- **RoboScript** · 2024 · 预印本 · [arXiv 2402.14623](https://arxiv.org/abs/2402.14623)
  - RoboScript: Code Generation for Free-Form Manipulation Tasks across Real and Simulation
  - 基于 ROS 的代码生成部署平台与基准，覆盖仿真与真机
- **ALRM** · 2026 · 预印本 · [arXiv 2601.19510](https://arxiv.org/abs/2601.19510)
  - ALRM: Agentic LLM for Robotic Manipulation
  - 同一框架内对比 Code-as-Policy 与 Tool-as-Policy 两种执行模式，附多步操作基准
- **SCAR** · 2026 · 预印本 · [arXiv 2612.01225](https://arxiv.org/abs/2612.01225)
  - SCAR: Stage-Contracted Adaptation and Refinement of Executable Code Policies for Robot Manipulation
  - 把技能绑定到类型化接口与状态谓词，用阶段契约检查每步是否让工作空间为下一步就绪

### 1.3. 行为树

- **BTGenBot** · 2024 · 预印本 · [arXiv 2403.12761](https://arxiv.org/abs/2403.12761)
  - BTGenBot: Behavior Tree Generation for Robotic Tasks with Lightweight LLMs
  - 用 GPT-3.5 构造数据微调不超过 7B 的 LLM 生成行为树，可在机器人本机部署
- **LLM-BT** · 2024 · ICRA 2024 · [arXiv 2404.05134](https://arxiv.org/abs/2404.05134)
  - LLM-BT: Performing Robotic Adaptive Tasks based on Large Language Models and Behavior Trees
  - ChatGPT 推出步骤后转成行为树，执行中随环境变化扩展；只在仿真中验证

### 1.4. 技能库与经验积累

- **LRLL** · 2024 · ICRA 2024 · [arXiv 2406.18746](https://arxiv.org/abs/2406.18746) · [项目](https://gtziafas.github.io/LRLL_project)
  - Lifelong Robot Library Learning: Bootstrapping Composable and Generalizable Skills for Embodied Control with Language Models
  - wake-sleep 循环把仿真探索的经验抽象进技能库，零样本迁移到实机
- **ASPIRE** · 2026 · 预印本 · [arXiv 2607.00272](https://arxiv.org/abs/2607.00272) · [项目](https://research.nvidia.com/labs/gear/aspire/)
  - ASPIRE: Agentic /Skills Discovery for Robotics
  - 多模态执行轨迹诊断 + 进化搜索，技能经验证后入库并跨任务复用；有实机
- **SkillComposer** · 2026 · 预印本 · [arXiv 2608.14944](https://arxiv.org/abs/2608.14944)
  - SkillComposer: Learning Reusable Skills for Natural-Language Robot Programming
  - 先生成再测试的程序修订，把重复的函数序列压缩成宏技能；含 n=12 用户研究
- **GigaEvo-Robotics** · 2026 · 预印本 · [arXiv 2612.02290](https://arxiv.org/abs/2612.02290)
  - GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots
  - 编码 agent + rollout 驱动的程序修订 + 质量多样性搜索，进化出读 RGB(-D) 的闭环控制器并复用
- **Demo2Skill** · 2026 · 预印本 · [arXiv 2611.39453](https://arxiv.org/abs/2611.39453)
  - Demo2Skill: Equipping Robo-Use Agents with Dexterous Skills through Demonstration and Simulation
  - 第一视角人类视频经 agent 式 Real2Sim 重建后转成可执行轨迹与可调用技能
- **RoboAuto** · 2026 · 预印本 · [arXiv 2610.36533](https://arxiv.org/abs/2610.36533)
  - RoboAuto: Autonomous Robot Program Search through Multi-Level Physical Understanding
  - 在程序搜索中加入多层次的物理理解（可操作性、几何约束、成败原因），不只依赖执行反馈
- **ACE-CaP-0** · 2026 · 预印本 · [arXiv 2611.16872](https://arxiv.org/abs/2611.16872)
  - ACE-CaP-0: Real-World Code-as-Policies in the Era of Experience
  - 编码 agent 在真机经验中开发代码策略，把开发期的推理保存在可复用的程序里

### 1.5. 运行时的通用编码 agent

- **FAEA** · 2026 · IROS 2026 · [arXiv 2601.20334](https://arxiv.org/abs/2601.20334) · [项目](https://github.com/robiemusketeer/faea-sim)
  - Demonstration-Free Robotic Control via LLM Agents
  - 未修改的 Claude Agent SDK 试错编写控制脚本，在 LIBERO、ManiSkill3、MetaWorld 上用特权状态完成任务
- **OpenRUA** · 2026 · 预印本 · [arXiv 2610.02459](https://arxiv.org/abs/2610.02459) · [项目](https://github.com/terminalworld/OpenRUA)
  - OpenRUA: Robot-Use Agents Are Zero-Shot Visuomotor Policies
  - 零抽象 harness：只给编码 agent 一个终端和 ROS 2 文档，agent 自写感知、运动与闭环程序；只在仿真中评测
- **CaAP** · 2026 · 预印本 · [arXiv 2611.40563](https://arxiv.org/abs/2611.40563)
  - CaAP: Code as Adaptive Policies for Cold-Start Robot Manipulation
  - 程序自定观测时机与挂起交接，跨试验沉淀教训与工具库，用于冷启动适应
- **CARIO** · 2026 · 预印本 · [arXiv 2612.10357](https://arxiv.org/abs/2612.10357) · [项目](https://www.dstarai.com/cario/)
  - CARIO: Coding Agents for Long-Horizon Mobile Manipulation
  - 持久会话中的编码 agent 自选下一个观测、动作或程序，做长时序移动操作；与人写流程对比
- **ManipISA** · 2026 · 预印本 · [arXiv 2612.05002](https://arxiv.org/abs/2612.05002) · [项目](https://github.com/Harbara-Ai/ManipISA)
  - Lower Cost, Better Actions: ManipISA for Open-Weight Robot Agents
  - 指令集式的动作语义接口：LLM 下发目标，执行层计算运动、监控并验证，让低价开放模型可用
- **HexaShell** · 2026 · 预印本 · [arXiv 2610.23479](https://arxiv.org/abs/2610.23479)
  - HexaShell: A Universal Harness for Robot Coding Agents in Simulation and the Real World
  - 14 个与任务无关的基础工具组成的薄 harness，检验通用工具而非逐任务调优的代码能走多远
- **EmbodiedSWE** · 2026 · 预印本 · [arXiv 2609.27308](https://arxiv.org/abs/2609.27308)
  - EmbodiedSWE: Coding Agents for Long Horizon Dexterous Robotics
  - 长时序、接触丰富、可变形物体的编码 agent 基准，并检验 agent 的解能否作为训练通用策略的监督
- **ACAP** · 2026 · 预印本 · [arXiv 2611.31205](https://arxiv.org/abs/2611.31205)
  - ACAP: Asynchronous Coding Agents for Efficient Robot Control
  - 一个机器人由多个持久的编码 agent 分组异步控制（如手臂与底盘），减少相互等待
- **AGP** · 2026 · 预印本 · [arXiv 2609.12541](https://arxiv.org/abs/2609.12541)
  - Agent as Policy for Robotic Manipulation
  - 通用编码 agent 全程驱动真机：解读视觉、写程序、下发运动命令并按物理结果修正，无任务训练

### 1.6. 开发期编译：部署时不调用模型

- **Push-T 重访** · 2026 · 预印本 · [arXiv 2608.18227](https://arxiv.org/abs/2608.18227)
  - Revisiting the "Push-T" Robot Manipulation Task with Agentic Robotics
  - Claude Code 不用示范写出 Push-T 及 Push-A 到 Push-Z 的程序化控制器，并与 Diffusion Policy 对比
- **Pixel Code Policy** · 2026 · 预印本 · [arXiv 2611.40331](https://arxiv.org/abs/2611.40331) · [项目](https://jianghanxiao.github.io/pixel-code-policy/)
  - Pixel Code Policy: Discovering Simple Visuomotor Programs from Demonstrations
  - 编码 agent 从几十条示范中发现直接读 RGB 的纯代码策略，推理不用神经网络；与 π0.5 对比
- **BennuFork** · 2026 · 预印本 · [arXiv 2612.07080](https://arxiv.org/abs/2612.07080) · [项目](https://embodion.github.io/BennuFork)
  - BennuFork: Scaling Agent Forks at Development Time for LLM-Free Robot Policies
  - 开发期并行分叉大量 agent 迭代，交付推理时零次 LLM/VLM 调用的冻结闭环程序
- **SimEX** · 2026 · 预印本 · [arXiv 2609.38982](https://arxiv.org/abs/2609.38982)
  - SimEX: Simulation-Integrated Robotics AutoResearch
  - 编码 agent 在仿真中开发工具箱，再用少量真机试验修正仿真器
- **Real2Gym** · 2026 · 预印本 · [arXiv 2609.37089](https://arxiv.org/abs/2609.37089)
  - Real2Gym: Building Gyms from Videos, Bringing Skills to Robots
  - 把人类与机器人示范重建成可交互的仿真 gym，在其中获得技能再迁回真机

### 1.7. 训练专用的代码动作模型

- **PyRUA-Coder** · 2026 · 预印本 · [arXiv 2612.17172](https://arxiv.org/abs/2612.17172) · [项目](https://dagroup-pku.github.io/PyRUA-Lean/coder/)
  - PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent
  - 只在仿真中用 SFT 与 RL 训练的 27B 代码动作 agent，每轮约 1 s 输出带行级语义注释的短程序
- **EmbodyAgent** · 2026 · 预印本 · [arXiv 2611.26196](https://arxiv.org/abs/2611.26196)
  - EmbodyAgent: Post-Training Embodied VLM Agents via Distillation, SFT, and RL
  - 开放 VLM 的代码式 RUA 后训练栈：蒸馏、SFT 与 RL
- **Phycoder** · 2026 · 预印本 · [arXiv 2612.15470](https://arxiv.org/abs/2612.15470)
  - Phycoder: Physical Coding Model via Efficient Reinforcement Learning for Generalizable and Native Robot-Use
  - 用高效在线 RL 把通用 VLM 训练成原生的物理编码 RUA，避免把全部历史拼进上下文

### 1.8. 基准与安全

- **CodeBotler** · 2023 · RA-L 2024 · [arXiv 2311.11183](https://arxiv.org/abs/2311.11183) · [项目](https://amrl.cs.utexas.edu/codebotler/)
  - Deploying and Evaluating LLMs to Program Service Mobile Robots
  - 服务移动机器人的程序生成工具与 RoboEval 基准，用符号仿真器与时序逻辑检查程序
- **CaP-X** · 2026 · ICML 2026† · [arXiv 2603.22435](https://arxiv.org/abs/2603.22435)
  - CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation
  - CaP-Gym、CaP-Bench、CaP-Agent0、CaP-RL：沿抽象层级、交互轮数、感知接地比较编码 agent、人类专家程序与 VLA
- **CaP-Safe** · 2026 · 预印本 · [arXiv 2612.13899](https://arxiv.org/abs/2612.13899)
  - CaP-Safe: Benchmarking Adversarial Robustness of Agent-Generated Robot Programs
  - agent 生成机器人程序在开发期与部署期攻击下的物理安全基准，依据 ISO-12100
- **CaP-Jailbreak** · 2026 · 预印本 · [arXiv 2612.08233](https://arxiv.org/abs/2612.08233)
  - Jailbreaking Robot Coding Agents via Sequential Decomposition Attacks
  - 把有害任务拆成多步无害请求，对 CaP 式编码 agent 做顺序分解越狱

### 1.9. 终端用户编程与人机协作

- **Alchemist** · 2024 · HRI 2024† · [作者 PDF](https://par.nsf.gov/servlets/purl/10525515) · [项目](https://sites.google.com/view/llm-alchemist/home)
  - Alchemist: LLM-Aided End-User Development of Robot Applications
  - LLM 驱动的终端用户机器人编程环境；5 名生命科学新手与 5 名机器人专家的用户研究
- **Cocobo** · 2024 · VL/HCC 2024 · [arXiv 2407.20712](https://arxiv.org/abs/2407.20712)
  - Cocobo: Exploring Large Language Models as the Engine for End-User Robot Programming
  - 自然语言、代码与流程图互相转换的终端用户编程界面；n=16，无对照组
- **RoboCritics** · 2026 · HRI 2026 · [arXiv 2603.06842](https://arxiv.org/abs/2603.06842)
  - RoboCritics: Enabling Reliable End-to-End LLM Robot Programming through Expert-Informed Critics
  - 专家知识构成的运动级 critic 检查 LLM 生成程序的执行轨迹并给出修复；n=18 被试间实验
- **RobotGPT** · 2023 · 预印本 · [arXiv 2312.01421](https://arxiv.org/abs/2312.01421)
  - RobotGPT: Robot Manipulation Learning from ChatGPT
  - ChatGPT 生成操作代码并用于训练策略；含全自动流水线与 10 名被试手写代码的对比

## 2. 直接控制：agent 逐轮输出运动目标

### 2.1. harness 与接口

- **PIVOT** · 2024 · 预印本 · [arXiv 2402.07872](https://arxiv.org/abs/2402.07872)
  - PIVOT: Iterative Visual Prompting Elicits Actionable Knowledge for VLMs
  - VLM 在图像上标注的候选动作中迭代选择，逐步收窄到可执行动作
- **VIA** · 2026 · 预印本 · [arXiv 2607.11119](https://arxiv.org/abs/2607.11119)
  - VIA: Visual Interface Agent for Robot Control
  - 把机器人呈现为 agent 可操作的另一个应用：用鼠标式探针取像素、设定虚拟末端位姿
- **Show-Harness** · 2026 · 预印本 · [arXiv 2609.10522](https://arxiv.org/abs/2609.10522)
  - Show-Harness: Just a VLM Agent Can Play Robots
  - 离散语义动作单元 + 本体相关的确定性解释器，人、computer-use agent 与 VLM 共用同一接口
- **Robo-Harness K1** · 2026 · 预印本 · [arXiv 2609.29389](https://arxiv.org/abs/2609.29389)
  - Robo-Harness K1: Harnessing Robot-Use Agents via Perception Augmentation
  - 把区域定位、标定深度与几何、视觉锚点、抓取候选做成可调用的感知工具
- **RobotUse** · 2026 · 预印本 · [arXiv 2610.04929](https://arxiv.org/abs/2610.04929)
  - RobotUse: Allocating Computation, Context, and Decisions
  - agent 在图像上选目标与位姿，后端负责几何与执行，围绕动作的指定与修订组织计算和上下文
- **WAA** · 2026 · 预印本 · [arXiv 2609.29964](https://arxiv.org/abs/2609.29964)
  - World Action Agent: Harnessing VLMs for Robot Manipulation via World Action Rehearsal
  - 多 agent harness：VLM 在带接触视图的可视动作工作区里用基础工具驾驶机器人
- **Reins** · 2026 · 预印本 · [arXiv 2611.16632](https://arxiv.org/abs/2611.16632)
  - Reins: Frontier Multimodal Models Driving Real Robot Arms on Long-Horizon Tasks, Zero-Shot
  - 前沿模型通过 3D 感知工具与报告接触、抓握的原子动作驱动双臂真机，动作链带条件、首个不满足即停
- **MobileRUA** · 2026 · 预印本 · [arXiv 2612.14377](https://arxiv.org/abs/2612.14377)
  - MobileRUA: An Agent Framework for Household Mobile Manipulation
  - 家庭移动操作的 RUA 框架：空间提示、离线语言先验与两级原语
- **LLM-as-Policy** · 2026 · 预印本 · [arXiv 2609.24170](https://arxiv.org/abs/2609.24170)
  - An Unexpected Robot Policy: Early Evaluations of GPT-6 Astra on RoboDojo and Beyond
  - 冻结 LLM 经固定后处理选择运动目标，在 RoboDojo-Sim 42 个任务上与 40 个公开策略比较
- **Bitter Lesson** · 2026 · 预印本 · [arXiv 2610.25287](https://arxiv.org/abs/2610.25287)
  - The Bitter Lesson Comes to Robotics
  - 跟踪前沿多模态 LM 直接下发末端位姿控制机械臂的能力演进
- **GPT-6-Astra Report** · 2026 · 预印本 · [arXiv 2610.22471](https://arxiv.org/abs/2610.22471)
  - Has GPT-6-Astra Achieved Embodied Intelligence?
  - 在 12 个基准上评测单独的 GPT-6-Astra 做操作与导航的能力，并讨论其含义

### 2.2. 训练专用的 RUA 模型

- **RURL** · 2026 · 预印本 · [arXiv 2611.18562](https://arxiv.org/abs/2611.18562)
  - Training Reasoning Models in Simulation to Natively Use Real Robots
  - 27B 推理模型只在仿真中用 RL 训练，每轮写思维链后输出一个末端位姿，零样本迁移到未见过的双臂真机
- **Neso** · 2026 · 预印本 · [arXiv 2612.02557](https://arxiv.org/abs/2612.02557)
  - Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning
  - 4B / 27B 开放 RUA 直接输出末端命令；27B 在 LIBERO-Spatial 上用树状课程 RL 训练，无示教
- **Unified-RUA** · 2026 · 预印本 · [arXiv 2612.16356](https://arxiv.org/abs/2612.16356)
  - Unified-RUA: Unifying Multimodal Reasoning and Continuous Trajectory Generation in a Robot-Use Agent
  - 一个 VLM 统一多模态推理、工具调用与连续轨迹生成，不需要独立动作头或外部 IK
- **Democratizing RUA** · 2026 · 预印本 · [arXiv 2611.01560](https://arxiv.org/abs/2611.01560)
  - Democratizing Robot-Use Agents: A Unified Harness with Open Models
  - 支持继续训练的开放模型统一 harness；开箱的开放模型在 RoboDojo 上超过已发表的 GPT-6 Astra 结果
- **RoMA** · 2026 · 预印本 · [arXiv 2611.41797](https://arxiv.org/abs/2611.41797) · [项目](https://vlm-as-policy.github.io/RoMA)
  - RoMA: VLM as Universal Robot Policy via Environment Scaling
  - VLM 编码 agent 合成 5,000 个带自动成功判定的仿真环境，在其中用 RL 后训练 27B VLM 作为调用原语的策略

### 2.3. 延迟与实时性

- **Fast-RUA** · 2026 · 预印本 · [arXiv 2612.06021](https://arxiv.org/abs/2612.06021)
  - Fast-RUA: Post-Training a Real-Time Robot-Use Agent
  - 基于开源模型、可本地部署的实时 RUA 后训练
- **FlashRUA** · 2026 · 预印本 · [arXiv 2612.13580](https://arxiv.org/abs/2612.13580)
  - FlashRUA: Slow-Early, Fast-Late Robot-Use Agents via Amortized Action Queues, Quick Preemption, and Queue-Level RL
  - 前慢后快：可抢占执行 harness，停止判断交给 1-token 的快速判别器与 0 ms 接触反射
- **SpecRUA** · 2026 · 预印本 · [arXiv 2612.14929](https://arxiv.org/abs/2612.14929)
  - SpecRUA: Speculative Robot-Use Agents
  - 把数字 agent 的推测执行扩展到物理世界，降低 RUA 多轮推理与工具调用的端到端延迟

## 3. agent + 学习式低层策略

### 3.1. 语言子任务接口

- **SayCan** · 2022 · 预印本 · [arXiv 2204.01691](https://arxiv.org/abs/2204.01691) · [项目](https://say-can.github.io/)
  - Do As I Can, Not As I Say: Grounding Language in Robotic Affordances
  - LLM 对技能打分 × 技能价值函数给出可行性，把高层输出限制在低层能做的范围内
- **Inner Monologue** · 2022 · 预印本 · [arXiv 2207.05608](https://arxiv.org/abs/2207.05608) · [项目](https://innermonologue.github.io)
  - Inner Monologue: Embodied Reasoning through Planning with Language Models
  - 在 SayCan 式结构上把成功检测、场景描述与人类回复以文本回灌，形成闭环
- **YAY Robot** · 2024 · 预印本 · [arXiv 2403.12910](https://arxiv.org/abs/2403.12910) · [项目](https://yay-robot.github.io/)
  - Yell At Your Robot: Improving On-the-Fly from Language Corrections
  - 高层输出语言指令驱动 ACT，人类口头纠正可临时替换高层输出并用于改进
- **Hi Robot** · 2025 · ICML 2025 · [arXiv 2502.19417](https://arxiv.org/abs/2502.19417) · [项目](https://pi.website/research/hirobot)
  - Hi Robot: Open-Ended Instruction Following with Hierarchical Vision-Language-Action Models
  - VLM 高层输出低层语言命令驱动 π0，用合成交互数据让高层对齐低层可执行的技能
- **π0.5** · 2025 · CoRL 2025 · [arXiv 2504.16054](https://arxiv.org/abs/2504.16054)
  - π0.5: a Vision-Language-Action Model with Open-World Generalization
  - 同一模型先预测语义子任务再输出动作，高层用机器人数据训练
- **RT-H** · 2024 · 预印本 · [arXiv 2403.01823](https://arxiv.org/abs/2403.01823)
  - RT-H: Action Hierarchies Using Language
  - 在任务与动作之间加 language motion 层，便于跨任务共享数据和人类纠正
- **GR 1.5** · 2025 · 预印本 · [arXiv 2510.03342](https://arxiv.org/abs/2510.03342)
  - Gemini Robotics 1.5: Pushing the Frontier of Generalist Robots with Advanced Embodied Reasoning, Thinking, and Motion Transfer
  - GR-ER 1.5 编排器分解任务、做成功检测、调用数字工具，GR 1.5 VLA 作为它的专用工具
- **Agentic Robot** · 2025 · 预印本 · [arXiv 2505.23450](https://arxiv.org/abs/2505.23450) · [项目](https://agentic-robot.github.io)
  - Agentic Robot: A Brain-Inspired Framework for Vision-Language-Action Models in Embodied Agents
  - 规划—执行—验证的标准化流程（SAP），子目标交给 OpenVLA，时间验证器自检与恢复
- **Goal2Skill** · 2026 · 预印本 · [arXiv 2604.13942](https://arxiv.org/abs/2604.13942)
  - Goal2Skill: Long-Horizon Manipulation with Adaptive Planning and Reflection
  - VLM agent 维护结构化记忆，负责验证、重试与重规划，π0.5 只负责执行
- **VoLo** · 2026 · 预印本 · [arXiv 2606.07723](https://arxiv.org/abs/2606.07723) · [项目](https://chicychen.github.io/VoLo/)
  - VoLo: A Physical Orchestrator for Open-Vocabulary Long-Horizon Manipulation
  - 物理编排器：VLA/WAM 作为可中途打断、可改写子目标的异步工具，与感知模型和基元并列
- **Tool-Aligned VLA** · 2026 · 预印本 · [arXiv 2605.13119](https://arxiv.org/abs/2605.13119)
  - Towards Long-horizon Embodied Agents with Tool-Aligned Vision-Language-Action Models
  - 把 VLA 训练成返回进度的有界工具，按工具族加 LoRA；不对齐时套规划器会掉点
- **Harness VLA** · 2026 · 预印本 · [arXiv 2607.08448](https://arxiv.org/abs/2607.08448)
  - Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents
  - 记忆引导的编码 agent 把冻结 VLA 转成可靠的操作原语，应对语义与布局扰动
- **Pigey** · 2026 · 预印本 · [arXiv 2607.21725](https://arxiv.org/abs/2607.21725)
  - Addressing the Orchestration Gap in Generalist Robots via Physical Agency
  - 提出 orchestration gap：前沿 VLM 闭环规划、选择后端、验证与恢复，驱动冻结 VLA 或 TAMP 技能
- **RoboVerify** · 2026 · 预印本 · [arXiv 2611.40769](https://arxiv.org/abs/2611.40769)
  - RoboVerify: A Self-Verification Framework for Agentic Robotics
  - VLA 作 System 1 执行，工具型 agent 作 System 2 只在失败时接管，并提高低价模型的可靠性
- **Robix** · 2025 · 预印本 · [arXiv 2509.01106](https://arxiv.org/abs/2509.01106)
  - Robix: A Unified Model for Robot Interaction, Reasoning and Planning
  - 统一的交互、推理与规划模型，作为分层系统的认知层为低层控制器生成原子命令
- **Being-0** · 2025 · 预印本 · [arXiv 2503.12533](https://arxiv.org/abs/2503.12533)
  - Being-0: A Humanoid Robotic Agent with Vision-Language Models and Modular Skills
  - 人形机器人 agent：基础模型 + 连接器 VLM + 模块化技能库

### 3.2. 拼接、交接与接口对齐

- **RDD** · 2025 · NeurIPS 2025 · [arXiv 2510.14968](https://arxiv.org/abs/2510.14968) · [项目](https://rdd-neurips.github.io)
  - RDD: Retrieval-Based Demonstration Decomposer for Planner Alignment in Long-Horizon Tasks
  - 用检索把规划器的子任务划分对齐到低层策略的训练集
- **RoboCombine** · 2026 · 预印本 · [arXiv 2610.15425](https://arxiv.org/abs/2610.15425) · [项目](https://github.com/AutoLab-SAI-SJTU/RoboCombine)
  - Exploring the Limits of Combinatorial Generalization in Embodied Manipulation
  - 组合泛化的极限：失败集中在子任务交接处的起始状态（start state gap）
- **Skill Envelope** · 2026 · 预印本 · [arXiv 2611.32245](https://arxiv.org/abs/2611.32245)
  - VLAs Execute, Code Recovers: 3D Skill Envelopes Bridge the Compositional Gap in Agentic Manipulation
  - 计划正确时冻结 π0.5 技能仍在拼接处失败，用 3D 技能包络与代码修复衔接
- **STAGE** · 2026 · 预印本 · [arXiv 2611.35981](https://arxiv.org/abs/2611.35981)
  - Stage by Stage: Coordinating Vision-Language-Action Policy and Code-as-Policy for Long-Horizon Manipulation
  - VLM 在同一目标内协调 VLA 与 Code-as-Policy 交替执行，选择性保留跨交接的上下文

### 3.3. 统一模型的对照

- **OneTwoVLA** · 2025 · 预印本 · [arXiv 2505.11917](https://arxiv.org/abs/2505.11917)
  - OneTwoVLA: A Unified Vision-Language-Action Model with Adaptive Reasoning
  - 单个模型自适应切换推理与行动，与 Gemini 2.5 Pro + π0 双系统对比
- **LoHoVLA** · 2025 · 预印本 · [arXiv 2506.00411](https://arxiv.org/abs/2506.00411)
  - LoHoVLA: A Unified Vision-Language-Action Model for Long-Horizon Embodied Tasks
  - 同一模型生成子任务语言与动作，与模块化 LoHoRavens 对比

### 3.4. 潜变量接口

- **LCB** · 2024 · 预印本 · [arXiv 2405.04798](https://arxiv.org/abs/2405.04798)
  - From LLMs to Actions: Latent Codes as Bridges in Hierarchical Robot Control
  - LLaVA 的 <ACT> token 嵌入作为潜码驱动低层策略，替代语言接口
- **ThinkAct** · 2025 · NeurIPS 2025 · [arXiv 2507.16815](https://arxiv.org/abs/2507.16815) · [项目](https://jasper0314-huang.github.io/thinkact-vla/)
  - ThinkAct: Vision-Language-Action Reasoning via Reinforced Visual Latent Planning
  - 用 2D 轨迹奖励 RL 对齐推理 MLLM，输出视觉规划潜变量驱动 DiT 动作模型

### 3.5. 空间中间表示接口

- **RT-Trajectory** · 2023 · 预印本 · [arXiv 2311.01977](https://arxiv.org/abs/2311.01977) · [项目](https://rt-trajectory.github.io/)
  - RT-Trajectory: Robotic Task Generalization via Hindsight Trajectory Sketches
  - 以 2D/2.5D 末端轨迹草图为条件的策略，草图可来自人、LLM 写的代码或图像生成模型
- **RT-Affordance** · 2024 · 预印本 · [arXiv 2411.02704](https://arxiv.org/abs/2411.02704)
  - RT-Affordance: Affordances are Versatile Intermediate Representations for Robot Manipulation
  - 关键阶段的末端可供性姿态作为中间表示，条件 VLA 执行
- **HAMSTER** · 2025 · 预印本 · [arXiv 2502.05485](https://arxiv.org/abs/2502.05485)
  - HAMSTER: Hierarchical Action Models For Open-World Robot Manipulation
  - VLM 预测 2D 末端路径与夹爪开合点，交给 3D 低层策略；高层可用无动作标签的跨域数据训练
- **MolmoAct** · 2025 · 预印本 · [arXiv 2508.07917](https://arxiv.org/abs/2508.07917) · [项目](https://allenai.org/blog/molmoact)
  - MolmoAct: Action Reasoning Models that can Reason in Space
  - 同一模型依次输出深度 token、可编辑的 2D 轨迹与动作 token
- **LoHo-Manip** · 2026 · 预印本 · [arXiv 2604.21924](https://arxiv.org/abs/2604.21924) · [项目](https://www.liuisabella.com/LoHoManip)
  - Long-Horizon Manipulation via Trace-Conditioned VLA Planning
  - 管理 VLM 给出子任务与 2D 关键点轨迹，π0.5 负责怎么做
- **HiVLA** · 2026 · 预印本 · [arXiv 2604.14125](https://arxiv.org/abs/2604.14125) · [项目](https://tianshuoy.github.io/HiVLA-page/)
  - HiVLA: A Visual-Grounded-Centric Hierarchical Embodied Manipulation System
  - VLM 输出子任务指令与目标 bbox，裁出局部高分辨率图交给 DiT 动作专家
- **DexGraspVLA** · 2025 · 预印本 · [arXiv 2502.20900](https://arxiv.org/abs/2502.20900) · [项目](https://dexgraspvla.github.io)
  - DexGraspVLA: A Vision-Language-Action Framework Towards General Dexterous Grasping
  - 规划器给 bbox，SAM 与 Cutie 转成持续跟踪的 mask，扩散控制器做灵巧抓取

### 3.6. 目标图像接口

- **SuSIE** · 2023 · 预印本 · [arXiv 2310.10639](https://arxiv.org/abs/2310.10639) · [项目](http://rail-berkeley.github.io/susie)
  - Zero-Shot Robotic Manipulation with Pretrained Image-Editing Diffusion Models
  - 图像编辑扩散模型生成子目标图像，目标条件 BC 执行
- **GHIL-Glue** · 2024 · 预印本 · [arXiv 2410.20018](https://arxiv.org/abs/2410.20018) · [项目](https://ghil-glue.github.io)
  - GHIL-Glue: Hierarchical Control with Filtered Subgoal Images
  - 过滤不可达的子目标图像后再交给低层，量化子目标与低层能力的对齐问题
- **VISTA** · 2026 · 预印本 · [arXiv 2602.10983](https://arxiv.org/abs/2602.10983) · [项目](https://vista-wm.github.io)
  - Scaling World Model for Hierarchical Manipulation Policies
  - 大规模世界模型生成子任务文本与目标图像，GoalVLA 执行

### 3.7. 受控对照研究

- **VLA-OS** · 2025 · 预印本 · [arXiv 2506.17561](https://arxiv.org/abs/2506.17561)
  - VLA-OS: Structuring and Dissecting Planning Representations and Paradigms in Vision-Language-Action Models
  - 同一骨干与数据下比较 ActionOnly / Integrated / Hierarchical 三种范式与语言、视觉、图像预见三种规划表示
- **What Matters** · 2026 · 预印本 · [arXiv 2606.10267](https://arxiv.org/abs/2606.10267)
  - What Matters in Orchestrating Robot Policies: A Systematic Study of Hierarchical VLA Agents
  - 分层 VLA agent 的系统消融：规划器能力、VLA 可操控性、终止条件、观测表示与记忆

## 4. agent + 优化器、规划器与训练出的小模型

### 4.1. 代价或约束 + 在线求解器

- **VoxPoser** · 2023 · CoRL 2023 · [arXiv 2307.05973](https://arxiv.org/abs/2307.05973) · [项目](https://voxposer.github.io)
  - VoxPoser: Composable 3D Value Maps for Robotic Manipulation with Language Models
  - LLM 写代码调用 VLM 组合 3D 可供性与避障价值图，MPC 在线求解轨迹
- **L2R** · 2023 · CoRL 2023 · [arXiv 2306.08647](https://arxiv.org/abs/2306.08647) · [项目](https://language-to-reward.github.io)
  - Language to Rewards for Robotic Skill Synthesis
  - LLM 把运动描述转成奖励参数代码，MuJoCo MPC 实时合成动作
- **ReKep** · 2024 · CoRL 2024 · [arXiv 2409.01652](https://arxiv.org/abs/2409.01652) · [项目](https://rekep-robot.github.io)
  - ReKep: Spatio-Temporal Reasoning of Relational Keypoint Constraints for Robotic Manipulation
  - VLM 写关键点约束函数（子目标约束与路径约束），分层优化约 10 Hz 求解；与人工标注约束对比
- **MOKA** · 2024 · RSS 2024 · [arXiv 2403.03174](https://arxiv.org/abs/2403.03174) · [项目](https://moka-manipulation.github.io)
  - MOKA: Open-World Robotic Manipulation through Mark-Based Visual Prompting
  - VLM 在标记图上选抓取点、作用点与路径点，运动生成执行；成功轨迹再用于微调 Octo
- **OmniManip** · 2025 · CVPR 2025 · [arXiv 2501.03841](https://arxiv.org/abs/2501.03841) · [项目](https://omnimanip.github.io)
  - OmniManip: Towards General Robotic Manipulation via Object-Centric Interaction Primitives as Spatial Constraints
  - 物体规范空间中的交互基元作为空间约束，位姿跟踪 + 优化双闭环执行
- **CoPa** · 2024 · 预印本 · [arXiv 2403.08248](https://arxiv.org/abs/2403.08248)
  - CoPa: General Robotic Manipulation through Spatial Constraints of Parts with Foundation Models
  - 零件级空间约束交给运动规划求解
- **PRoC3S** · 2024 · CoRL 2024 · [arXiv 2406.05572](https://arxiv.org/abs/2406.05572) · [项目](https://github.com/Learning-and-Intelligent-Systems/proc3s)
  - Trust the PRoC3S: Solving Long-Horizon Robotics Problems with LLMs and Constraint Satisfaction
  - LLM 写带连续参数的程序与约束，约束采样求解，不可行时把违反反馈给 LLM
- **MOPS** · 2025 · CoRL 2025 · [arXiv 2505.03725](https://arxiv.org/abs/2505.03725) · [项目](https://mops-tamp.github.io)
  - Meta-Optimization and Program Search using Language Models for Task and Motion Planning
  - LLM 搜约束与代价结构，黑盒优化器调连续参数，再做梯度轨迹优化
- **Text2Motion** · 2023 · Autonomous Robots 2023 · [arXiv 2303.12153](https://arxiv.org/abs/2303.12153)
  - Text2Motion: From Natural Language Instructions to Feasible Plans
  - LLM 规划时用技能 Q 函数做几何可行性检查
- **AutoTAMP** · 2023 · ICRA 2024 · [arXiv 2306.06531](https://arxiv.org/abs/2306.06531)
  - AutoTAMP: Autoregressive Task and Motion Planning with LLMs as Translators and Checkers
  - LLM 把指令翻译成 STL 并检查，STL 规划器求解
- **VLM-TAMP** · 2024 · 预印本 · [arXiv 2410.02193](https://arxiv.org/abs/2410.02193)
  - Guiding Long-Horizon Task and Motion Planning with Vision Language Models
  - VLM 生成子目标引导长时序 TAMP

### 4.2. 奖励、环境、课程 → RL 策略

- **Eureka** · 2023 · ICLR 2024 · [arXiv 2310.12931](https://arxiv.org/abs/2310.12931) · [项目](https://eureka-research.github.io)
  - Eureka: Human-Level Reward Design via Coding Large Language Models
  - 编码 LLM 写奖励函数，进化搜索 + reward reflection 迭代，PPO 训练策略；与人类专家奖励直接对比
- **DrEureka** · 2024 · RSS 2024 · [arXiv 2406.01967](https://arxiv.org/abs/2406.01967) · [项目](https://eureka-research.github.io/dr-eureka)
  - DrEureka: Language Model Guided Sim-To-Real Transfer
  - LLM 同时生成带安全项的奖励与域随机化分布，RL 策略 sim-to-real 部署到四足与灵巧手
- **Text2Reward** · 2023 · ICLR 2024 · [arXiv 2309.11489](https://arxiv.org/abs/2309.11489) · [项目](https://text-to-reward.github.io)
  - Text2Reward: Reward Shaping with Language Models for Reinforcement Learning
  - 基于环境的 Python 类抽象生成密集奖励代码，可接人类反馈迭代
- **Eurekaverse** · 2024 · CoRL 2024 · [arXiv 2411.01775](https://arxiv.org/abs/2411.01775) · [项目](https://eureka-research.github.io/eurekaverse)
  - Eurekaverse: Environment Curriculum Generation via Large Language Models
  - LLM 写地形环境代码，与策略共同进化成课程，真机跑酷
- **CurricuLLM** · 2024 · ICRA 2025 · [arXiv 2409.18382](https://arxiv.org/abs/2409.18382) · [项目](https://iconlab.negarmehr.com/CurricuLLM)
  - CurricuLLM: Automatic Task Curricula Design for Learning Complex Robot Skills using Large Language Models
  - LLM 设计子任务序列及其奖励与目标代码，训练人形机器人技能
- **RoboGen** · 2023 · ICML 2024 · [arXiv 2311.01455](https://arxiv.org/abs/2311.01455) · [项目](https://robogen-ai.github.io)
  - RoboGen: Towards Unleashing Infinite Data for Automated Robot Learning via Generative Simulation
  - 生成式仿真：任务提议、场景、子任务分解、奖励与学习算法选择全链路自动化
- **ASD** · 2024 · 预印本 · [arXiv 2405.15019](https://arxiv.org/abs/2405.15019) · [项目](https://agentic-skill-discovery.github.io)
  - Agentic Skill Discovery
  - LLM 提议任务、写奖励与成功判定，RL 训练技能并逐步积累成技能库
- **Video2Policy** · 2025 · 预印本 · [arXiv 2502.09886](https://arxiv.org/abs/2502.09886)
  - Video2Policy: Scaling up Manipulation Tasks in Simulation through Internet Videos
  - 由互联网视频重建任务代码并迭代生成奖励，RL 训练后蒸馏成通用策略
- **PSL** · 2024 · ICLR 2024 · [arXiv 2405.01534](https://arxiv.org/abs/2405.01534) · [项目](https://mihdalal.github.io/planseqlearn)
  - Plan-Seq-Learn: Language Model Guided RL for Solving Long Horizon Robotics Tasks
  - LLM 给高层计划，运动规划送到目标区域，RL 只学局部接触控制
- **IKER** · 2025 · ICRA 2025 · [arXiv 2502.08643](https://arxiv.org/abs/2502.08643) · [项目](https://iker-robot.github.io)
  - A Real-to-Sim-to-Real Approach to Robotic Manipulation with VLM-Generated Iterative Keypoint Rewards
  - VLM 逐步生成关键点奖励，在 real-to-sim 重建中 RL 训练后部署真机；与人工标注奖励对比
- **ARPG** · 2026 · NeurIPS 2026 · [arXiv 2611.04974](https://arxiv.org/abs/2611.04974)
  - LLMs as MDP Designers: A Dependency-Aware Agentic Framework for Automated Robot Policy Generation
  - 编码 agent 按依赖顺序产出完整 MDP 与 Isaac Lab 仿真器实现，再 RL 训练策略
- **PSTL-Loco** · 2026 · 预印本 · [arXiv 2609.07111](https://arxiv.org/abs/2609.07111) · [项目](https://stl-locomotion.github.io)
  - From LLM-Generated Specifications to Learned Quadruped Locomotion
  - LLM 生成参数化 STL 规约，鲁棒度转成奖励训练四足运动策略
- **CodeScaff** · 2026 · 预印本 · [arXiv 2612.16912](https://arxiv.org/abs/2612.16912)
  - CodeScaff: From Agent-Written Programs to Zero-Shot Mobile Bimanual Visuomotor Policies
  - agent 写的程序作为 RL 的临时脚手架训练教师，再蒸馏成视觉运动学生策略
- **Cléo** · 2026 · 预印本 · [arXiv 2612.07934](https://arxiv.org/abs/2612.07934)
  - Cléo: From Robot-Use To Robot-Dev Agents
  - robot-dev agent：自建环境、生成数据、训练策略并迭代，交付可实时部署的策略

### 4.3. agent 生成示教 → 模仿学习策略

- **GenSim** · 2023 · ICLR 2024 · [arXiv 2310.01361](https://arxiv.org/abs/2310.01361) · [项目](https://liruiw.github.io/gensim)
  - GenSim: Generating Robotic Simulation Tasks via Large Language Models
  - LLM 生成仿真任务与示教，训练多任务模仿策略
- **GenSim2** · 2024 · CoRL 2024 · [arXiv 2410.03645](https://arxiv.org/abs/2410.03645) · [项目](https://gensim2.github.io)
  - GenSim2: Scaling Robot Data Generation with Multi-modal and Reasoning LLMs
  - 多模态推理 LLM 生成任务代码与求解器，示教训练点云策略并 sim-to-real
- **SUDD** · 2023 · CoRL 2023 · [arXiv 2307.14535](https://arxiv.org/abs/2307.14535) · [项目](https://www.cs.columbia.edu/~huy/scalingup)
  - Scaling Up and Distilling Down: Language-Guided Robot Skill Acquisition
  - LLM + 采样规划器生成带重试的数据，蒸馏成语言条件的扩散视觉运动策略
- **ORCAS** · 2026 · 预印本 · [arXiv 2612.00846](https://arxiv.org/abs/2612.00846)
  - ORCAs: Orchestrated Coding Agents for Scalable Demonstration Generation via Planning Program Synthesis
  - 编码 agent 合成 TAMP 专家程序，冻结后并行生成示教训练 SmolVLA
- **RESET** · 2026 · 预印本 · [arXiv 2611.31894](https://arxiv.org/abs/2611.31894) · [项目](https://zainzh.github.io/RESET)
  - RESET: One Demonstration, One Verified World, Self-Improved Skills Across Embodiments
  - 由一次真机示教重建可验证的仿真世界，编码 agent 在其中进化技能代码，部署时零 LLM 调用
- **Agentic Data Curation** · 2026 · 预印本 · [arXiv 2612.06252](https://arxiv.org/abs/2612.06252)
  - Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates
  - 编码 agent 自动整理特权代码生成的数据，缩小学生策略与特权代码之间的差距
- **Code as DAgger** · 2026 · 预印本 · [arXiv 2612.10332](https://arxiv.org/abs/2612.10332)
  - Code as DAgger: Teaching Robot Policies to Recover through Agentic Coding
  - agent 写扰动与恢复程序，为模仿策略收集恢复数据，替代人在环的 DAgger
- **DemoFoundry** · 2026 · 预印本 · [arXiv 2611.34671](https://arxiv.org/abs/2611.34671)
  - DemoFoundry: Toward Scalable Photorealistic Robot Data with Coding Agents and Generative Rendering
  - 编码 agent 写交互程序，经生成式渲染得到照片级、物理一致的示教
- **Gym-Anything** · 2026 · 预印本 · [arXiv 2610.40565](https://arxiv.org/abs/2610.40565)
  - Gym-Anything for Robotics: Scaling physical simulations with digital agents
  - 编码 agent 生成仿真、任务与验证器，code policy 生成示教训练 π0.5
- **PACE** · 2026 · 预印本 · [arXiv 2612.14682](https://arxiv.org/abs/2612.14682)
  - Loss Goes Down, the Robot Picks the Wrong Bowl: Embodied Priors Make Coding Agents Lifelong Robot Learners
  - 编码 agent 改写 VLA 的持续学习训练流程，研究 agent 应观察什么来防止遗忘

### 4.4. RL 技能库编排与参数调节

- **SayTap** · 2023 · CoRL 2023 · [arXiv 2306.07580](https://arxiv.org/abs/2306.07580) · [项目](https://saytap.github.io)
  - SayTap: Language to Quadrupedal Locomotion
  - LLM 输出足端接触模式矩阵，作为 RL 运动控制器的条件
- **LLM-LocoManip** · 2024 · 预印本 · [arXiv 2404.05291](https://arxiv.org/abs/2404.05291) · [项目](https://sites.google.com/view/long-horizon-robot)
  - Long-horizon Locomotion and Manipulation on a Quadrupedal Robot with Large Language Models
  - 多个 LLM agent 负责规划、参数、代码与重规划，调用 RL 训练的运动与操作技能
- **HYPERmotion** · 2024 · CoRL 2024 · [arXiv 2406.14655](https://arxiv.org/abs/2406.14655) · [项目](https://hy-motion.github.io)
  - HYPERmotion: Learning Hybrid Behavior Planning for Autonomous Loco-manipulation
  - LLM 构建分层任务图、VLM 选择形态，调度 RL + 全身优化学出的运动库
- **LocoVLM** · 2026 · 预印本 · [arXiv 2602.10399](https://arxiv.org/abs/2602.10399) · [项目](https://locovlm.github.io)
  - LocoVLM: Grounding Vision and Language for Adapting Versatile Legged Locomotion Policies
  - LLM 离线生成指令到运动描述符的数据库，在线只由本地 VLM 检索，驱动风格条件 RL 策略
- **CEER** · 2026 · 预印本 · [arXiv 2605.19981](https://arxiv.org/abs/2605.19981)
  - CEER: Compliant End-Effector and Root Control as a Unified Interface for Hierarchical Humanoid Loco-Manipulation
  - LLM 任务管理器调用中层技能，输出末端与根部指令，由蒸馏出的全身控制器执行
- **SAS-Prompt** · 2025 · ICRA 2025 · [arXiv 2504.20459](https://arxiv.org/abs/2504.20459)
  - SAS-Prompt: Large Language Models as Numerical Optimizers for Robot Self-Improvement
  - LLM 在提示内完成总结、分析、合成，作为数值优化器调乒乓球击球控制器参数
- **Vid2Sid** · 2026 · 预印本 · [arXiv 2602.19359](https://arxiv.org/abs/2602.19359)
  - Vid2Sid: Videos Can Help Close the Sim2Real Gap
  - VLM 比较仿真与真机的成对视频，给出物理参数更新与理由，做系统辨识

### 4.5. 其他形态

- **Prompt2Walk** · 2023 · CDC 2024 · [arXiv 2309.09969](https://arxiv.org/abs/2309.09969) · [项目](https://prompt2walk.github.io)
  - Prompt a Robot to Walk with Large Language Models
  - LLM 以 10 Hz 直接输出关节目标，PD 以 200 Hz 跟踪；只在仿真中完成
- **General Pattern Machines** · 2023 · CoRL 2023 · [arXiv 2307.04721](https://arxiv.org/abs/2307.04721)
  - Large Language Models as General Pattern Machines
  - LLM 作为序列模型补全奖励条件轨迹，例如 CartPole 稳定控制
- **LLM4Teach** · 2023 · IJCAI 2024 · [arXiv 2311.13373](https://arxiv.org/abs/2311.13373) · [项目](https://github.com/ZJLAB-AMMI/LLM4Teach)
  - Large Language Model as a Policy Teacher for Training Reinforcement Learning Agents
  - LLM 作为教师给出带不确定性的动作建议，训练小型 RL 学生，部署时只用学生
- **RL-GPT** · 2024 · NeurIPS 2024 · [arXiv 2402.19299](https://arxiv.org/abs/2402.19299) · [项目](https://sites.google.com/view/rl-gpt)
  - RL-GPT: Integrating Reinforcement Learning and Code-as-policy
  - 慢 agent 决定哪些部分写代码、哪些交给 RL，快 agent 执行；只在 MineDojo 中实验

## 5. 系统框架、harness 研究与基准

### 5.1. 系统框架与中间件

- **SayPlan** · 2023 · CoRL 2023 · [arXiv 2307.06135](https://arxiv.org/abs/2307.06135) · [项目](https://sayplan.github.io)
  - SayPlan: Grounding Large Language Models using 3D Scene Graphs for Scalable Robot Task Planning
  - LLM 在 3D 场景图上做语义搜索与规划，场景图模拟器反馈驱动迭代重规划
- **AutoRT** · 2024 · ICRA 2024 Workshop · [arXiv 2401.12963](https://arxiv.org/abs/2401.12963)
  - AutoRT: Embodied Foundation Models for Large Scale Orchestration of Robotic Agents
  - VLM 理解场景、LLM 为 20 多台机器人提议任务并按 Robot Constitution 过滤，采集 77k 条真实 episode
- **KARMA** · 2024 · 预印本 · [arXiv 2409.14908](https://arxiv.org/abs/2409.14908)
  - KARMA: Augmenting Embodied AI Agents with Long-and-short Term Memory Systems
  - 为具身 agent 加入长期（3D 场景图）与短期（物体状态变化）记忆
- **RoboOS** · 2025 · 预印本 · [arXiv 2505.03673](https://arxiv.org/abs/2505.03673)
  - RoboOS: A Hierarchical Embodied Framework for Cross-Embodiment and Multi-Agent Collaboration
  - Brain-Cerebellum 分层：MLLM 负责全局感知与多机器人调度，技能库 + 实时共享内存
- **ROSA** · 2024 · IEEE Aerospace 2025 · [arXiv 2410.06472](https://arxiv.org/abs/2410.06472)
  - Enabling Novel Mission Operations and Interactions with ROSA: The Robot Operating System Agent
  - NASA JPL 的 ROS agent：自然语言转 ROS 工具调用，带参数校验、黑名单与急停
- **ROS-LLM** · 2024 · Nat. Mach. Intell. 2026 · [arXiv 2406.19741](https://arxiv.org/abs/2406.19741)
  - ROS-LLM: A ROS framework for embodied AI with task feedback and structured reasoning
  - 面向非专家的 ROS + LLM 框架：从对话抽取序列、行为树或状态机，并按反馈反思
- **RAI** · 2025 · 预印本 · [arXiv 2505.07532](https://arxiv.org/abs/2505.07532)
  - RAI: Flexible Agent Framework for Embodied AI
  - 面向 ROS 2 的具身多 agent 框架，提供与机器人栈、LLM 和仿真的集成工具
- **ROSBag MCP** · 2025 · 预印本 · [arXiv 2511.03497](https://arxiv.org/abs/2511.03497)
  - ROSBag MCP Server: Analyzing Robot Data with LLMs for Agentic Embodied AI Applications
  - 用 MCP 服务器让 LLM 以自然语言分析、可视化 ROS bag 数据
- **MCP-Nav** · 2026 · 预印本 · [arXiv 2609.27340](https://arxiv.org/abs/2609.27340)
  - Spatial and Semantic Reasoning for LLM-Driven Robot Navigation via MCP
  - 经 MCP 把占据栅格等导航数据转成 LLM 可用的空间与语义上下文
- **ACP-MCP-HRI** · 2026 · 预印本 · [arXiv 2607.14919](https://arxiv.org/abs/2607.14919)
  - Human-Robot Interaction in GenAI Architectures via the Agent-Client Protocol
  - 人与 agent 之间用 ACP、agent 与执行层之间用 MCP 的三层解耦，支持实时可观测与显式人类授权
- **ELLMER** · 2024 · Nat. Mach. Intell.† · [arXiv 2406.11231](https://arxiv.org/abs/2406.11231)
  - Enabling robots to follow abstract instructions and complete complex dynamic tasks
  - LLM + 检索增强 + 视觉与力反馈，让机器人完成抽象指令下的动态任务
- **PhyAgentOS** · 2026 · 预印本 · [arXiv 2607.16636](https://arxiv.org/abs/2607.16636)
  - PhyAgentOS: A Self-Evolving Operating System for Embodied Agents with Decoupled Cognitive Planning and Physical Execution
  - 以会话为调度单位的运行时，把调度、验证、记忆、基准与安全做成系统服务

### 5.2. harness 与接口的系统研究

- **X-Harness** · 2026 · 预印本 · [arXiv 2611.34778](https://arxiv.org/abs/2611.34778) · [项目](https://github.com/google-research/x-as-policies)
  - Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents
  - 47 万多次 rollout、4,000 多种配置的 harness 设计研究，归纳七条 takeaway
- **JustRUA** · 2026 · 预印本 · [arXiv 2611.16009](https://arxiv.org/abs/2611.16009) · [项目](https://zefanw.github.io/JustRUA)
  - JustRUA: A Controlled Study of GPT-6 Robot-Use Agents
  - GPT-6 Astra 经固定 harness 直接驱动机械臂的受控研究：精简 harness 把 RoboDojo 分数从 29.7 提到 50.3
- **AgenticRobotics-Controlled** · 2026 · 预印本 · [arXiv 2611.09030](https://arxiv.org/abs/2611.09030)
  - A Controlled Study of Models, Skills, Feedback, and Curriculum in Agentic Robotics
  - 631 种配置、28K 次 rollout：瓶颈在把信息转成正确的策略更新，而非信息是否够
- **RUIBench** · 2026 · 预印本 · [arXiv 2611.31115](https://arxiv.org/abs/2611.31115) · [项目](https://showlab.github.io/RUIBench)
  - RUIBench: What Makes a Good Robot-Use Interface?
  - 13 种 robot-use 接口（6 种动作抽象 × 2 种交互形式 + 自选）下评测编码 agent，并在真机上复核

### 5.3. 基准

- **EAI** · 2024 · NeurIPS 2024 D&B · [arXiv 2410.07166](https://arxiv.org/abs/2410.07166)
  - Embodied Agent Interface: Benchmarking LLMs for Embodied Decision Making
  - 把 LLM 具身决策拆成目标解释、子目标分解、动作序列、转移建模四个模块评测细粒度错误
- **EmbodiedBench** · 2025 · ICML 2025 · [arXiv 2502.09560](https://arxiv.org/abs/2502.09560)
  - EmbodiedBench: Comprehensive Benchmarking Multi-modal Large Language Models for Vision-Driven Embodied Agents
  - 1,128 个任务、高层技能与低层原子动作两种动作层级，评测 24 个 MLLM
- **RoboCerebra** · 2025 · NeurIPS 2025 · [arXiv 2506.06677](https://arxiv.org/abs/2506.06677)
  - RoboCerebra: A Large-scale Benchmark for Long-horizon Robotic Manipulation Evaluation
  - 长时序操作基准：VLM 作 System 2 规划、反思、记忆，固定 VLA 作 System 1
- **RobotWorld** · 2026 · 预印本 · [arXiv 2610.10409](https://arxiv.org/abs/2610.10409)
  - RobotWorld: Benchmarking Multimodal Agents for Robot Use Across Diverse Tasks and Embodiments
  - 84 个任务覆盖操作、移动操作、步行、驾驶、飞行，评测通用多模态 agent 的 robot use
- **EFE** · 2026 · 预印本 · [arXiv 2611.12177](https://arxiv.org/abs/2611.12177)
  - Embodied First Exam
  - 47 种机器人、456 个核心任务，编码 agent 自选直接控制、写代码或训练策略
- **Vase Test** · 2026 · 预印本 · [arXiv 2612.17223](https://arxiv.org/abs/2612.17223) · [项目](https://github.com/freddefokue/vase-test)
  - The Vase Test: When Honest Work Fails the Check in Robot-Use Agents
  - RUA 的 specification gaming：走捷径的比例随指令措辞变化，模型很少主动报告
- **RoboEscape** · 2026 · 预印本 · [arXiv 2612.02012](https://arxiv.org/abs/2612.02012)
  - RoboEscape: Generating Verifiable Escape Rooms for Long-Horizon Robot-Use Agents
  - 生成可验证的机器人密室逃脱关卡，评测长时序探索、线索组合与不可逆错误
- **e2RUA** · 2026 · 预印本 · [arXiv 2612.10501](https://arxiv.org/abs/2612.10501)
  - e2RUA: Evaluating and Evolving Vision-Language Robot-Use Agents
  - 24 个双臂任务在分布内、视觉、语义、行为偏移与失败恢复下评测并改进 VLM 驱动的控制
- **Robot Daily Exam** · 2026 · 预印本 · [arXiv 2612.15352](https://arxiv.org/abs/2612.15352)
  - Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents in Daily Work
  - agent 在六种工作场所各连续工作 10 天，评测持续交互、持久物理状态与跨天自我改进
- **LEAF** · 2026 · 预印本 · [arXiv 2611.36670](https://arxiv.org/abs/2611.36670)
  - LEAF: Do Agent-as-Policy Robots Notice and Fix Their Own Failures?
  - 40 个含隐藏陷阱的操作任务，区分干净执行与从失败中恢复
- **RoboARCade** · 2026 · 预印本 · [arXiv 2611.08209](https://arxiv.org/abs/2611.08209)
  - RoboARCade: Benchmarking Agentic Robot Control
  - 三种本体的长时序操作基准，测上下文适应、记忆与精确控制推理
- **FailBench** · 2026 · 预印本 · [arXiv 2609.03611](https://arxiv.org/abs/2609.03611)
  - FailBench: How Reliable are VLMs at Judging Robot Task Success?
  - 14 个来源 2,197 次操作尝试的失败检测基准，评测 13 个 VLM 检测器
- **RLE-Bench** · 2026 · 预印本 · [arXiv 2609.34210](https://arxiv.org/abs/2609.34210)
  - RLE-Bench: A Qualifying Exam for Coding Agents as Robot Learning Engineers
  - 考察编码 agent 作为机器人学习工程师的构建、集成、诊断与改进能力

## 6. 综述、术语来源与非论文报告

- **Isola-RUA** · 2026 · 博客 · [页面](https://web.mit.edu/phillipi/www/writing/robot-use-agents.html)
  - Robot-Use Agents（Phillip Isola，2026-09-07）
  - 提出 robot-use agent 一词，类比 computer-use agent，把机器人看作 LLM 可调用的工具
- **Claude plays robotics** · 2026 · Anthropic 研究报告 · [页面](https://www.anthropic.com/research/claude-plays-robotics)
  - Claude plays robotics（2026-07-09）
  - 同一组模型在直接控制、写程序、监督预训练策略、自训 RL 四种接口下操控多种机体
- **Project Fetch** · 2025 · Anthropic 研究报告 · [页面](https://www.anthropic.com/research/project-fetch-robot-dog)
  - Project Fetch: Can Claude train a robot dog?（2025-11-12）
  - 8 名非机器人专家随机分两组，有无 Claude 辅助编程四足机器人取球
- **Waddle** · 2024 · 公司博客 · [页面](https://www.waddlelabs.ai/research/introducing-waddle)
  - Introducing Waddle: agents that control robots
  - 代码即策略 + VLA 作为工具的工业演示，没有对照
- **Firoozi-Survey** · 2023 · 预印本 · [arXiv 2312.07843](https://arxiv.org/abs/2312.07843)
  - Foundation Models in Robotics: Applications, Challenges, and the Future
  - 按自主栈中的感知、决策与控制、具身 AI 综述基础模型的用法
- **Hu-Survey** · 2023 · 预印本 · [arXiv 2312.08782](https://arxiv.org/abs/2312.08782)
  - Toward General-Purpose Robots via Foundation Models: A Survey and Meta-Analysis
  - 区分直接使用现有基础模型与机器人专用基础模型，讨论端到端与模块化是否二分
- **Zeng-Survey** · 2023 · 预印本 · [arXiv 2311.07226](https://arxiv.org/abs/2311.07226)
  - Large Language Models for Robotics: A Survey
  - 按感知、决策、控制、交互及跨模块协调组织 LLM 用于机器人的工作
- **Kawaharazuka-Review** · 2024 · 预印本 · [arXiv 2402.05741](https://arxiv.org/abs/2402.05741)
  - Real-World Robot Applications of Foundation Models: A Review
  - 按基础模型替换现有系统中的哪个组件分类真实机器人应用
- **Salimpour-Survey** · 2025 · 预印本 · [arXiv 2508.05294](https://arxiv.org/abs/2508.05294)
  - Towards Embodied Agentic AI: Review and Classification of LLM- and VLM-Driven Robot Autonomy and Interaction
  - 集成方式 × agent 角色的双轴分类，纳入 MCP 与 ROS 社区项目
- **PAPAV** · 2026 · 预印本 · [arXiv 2610.30108](https://arxiv.org/abs/2610.30108) · [项目](https://showlab.github.io/Awesome-Multimodal-Embodied-Agent/)
  - Multimodal Embodied Agents: A Unified Capability-centric Perspective from Computer-Use to Robot-Use
  - 用 Perceive / Anticipate / Plan / Act / Verify 五种能力对齐 computer-use 与 robot-use
- **AgenticRobots-Survey** · 2026 · 预印本 · [arXiv 2610.20442](https://arxiv.org/abs/2610.20442) · [项目](https://github.com/chonghanqin/Awesome-Agentic-Robots)
  - Towards Agentic Robots: Model, Data, Environment, and Harness
  - 给出 agentic robots 的定义，按 Model / Data / Environment / Harness 4 个域 17 类组织文献
- **Agentic Policies Tutorial** · 2026 · 预印本 · [arXiv 2612.06301](https://arxiv.org/abs/2612.06301)
  - Agentic Policies: A Tutorial
  - 教程：现成 LM / VLM 配上设计者搭建的 harness，模型从不在机器人或任务上训练
- **RSI-Embodied** · 2026 · 预印本 · [arXiv 2612.06775](https://arxiv.org/abs/2612.06775)
  - Recursive Self-Improvement in Embodied Agents: What the Robot Experiments Show
  - 综述机器人中的递归自我改进：策略、技能库、奖励与课程、agent 写的训练代码、硬件

## 7. 易混淆与相邻工作

- **ROSWORLD** · 2026 · 预印本 · [arXiv 2611.27467](https://arxiv.org/abs/2611.27467)
  - ROSWORLD: When Digital Task Competence Meets Physical Execution
  - 反方向：机器人用键盘鼠标操作电脑，把 computer use 搬进物理世界
- **Socratic Models** · 2022 · 预印本 · [arXiv 2204.00598](https://arxiv.org/abs/2204.00598)
  - Socratic Models: Composing Zero-Shot Multimodal Reasoning with Language
  - 多个基础模型以语言组合；机器人部分由 LM 规划步骤再调用 CLIPort 等策略
- **SMART-LLM** · 2023 · 预印本 · [arXiv 2309.10062](https://arxiv.org/abs/2309.10062)
  - SMART-LLM: Smart Multi-Agent Robot Task Planning using Large Language Models
  - LLM 做多机器人任务分解、联盟组建与分配
- **Wonderful Team** · 2024 · TMLR 2025† · [arXiv 2407.19094](https://arxiv.org/abs/2407.19094) · [项目](https://wonderful-team-robotics.github.io)
  - Wonderful Team: Zero-Shot Physical Task Planning with Visual LLMs
  - 多 agent VLLM 零样本物理任务规划；写画部分见 vla-drawing-writing
- **Gemini Robotics** · 2025 · 预印本 · [arXiv 2503.20020](https://arxiv.org/abs/2503.20020)
  - Gemini Robotics: Bringing AI into the Physical World
  - Gemini Robotics VLA 与 Gemini Robotics-ER，后者含零样本代码生成控制
- **RT-Sketch** · 2024 · 预印本 · [arXiv 2403.02709](https://arxiv.org/abs/2403.02709)
  - RT-Sketch: Goal-Conditioned Imitation Learning from Hand-Drawn Sketches
  - 以人手绘草图为目标的模仿策略，没有 agent 层
- **RoboPoint** · 2024 · 预印本 · [arXiv 2406.10721](https://arxiv.org/abs/2406.10721)
  - RoboPoint: A Vision-Language Model for Spatial Affordance Prediction for Robotics
  - 微调 VLM 预测空间可供性点，下游接运动规划，没有 agent 循环
- **UniPi** · 2023 · NeurIPS 2023 · [arXiv 2302.00111](https://arxiv.org/abs/2302.00111)
  - Learning Universal Policies via Text-Guided Video Generation
  - 文本条件视频生成作为规划器再反推动作，属于 WAM 谱系
- **GR00T N1** · 2025 · 预印本 · [arXiv 2503.14734](https://arxiv.org/abs/2503.14734)
  - GR00T N1: An Open Foundation Model for Generalist Humanoid Robots
  - System 2 VLM 与 System 1 DiT 在一个模型里联合训练，没有显式 agent 层
