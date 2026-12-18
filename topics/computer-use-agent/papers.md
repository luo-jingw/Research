# computer-use-agent 论文目录

- 快照日期：2026-12-17。
- 年份取 arXiv 首版提交年份；无 arXiv 的条目取发布页日期。
- 会议 / 期刊只取 arXiv comment、journal-ref 或官方论文集列表；查不到的写"预印本"。
- † 表示发表处只见于二手来源（引用方 bib、作者 README），没有在论文集核实，见根目录 `issues.md` → ISSUE-014。
- 条目描述中的数字后括号写出处：摘要、§、表、附录指原论文。
- 共 370 项：2018 年 1 项、2021 年 1 项、2022 年 1 项、2023 年 12 项、2024 年 78 项、2025 年 139 项、2026 年 138 项。

## 1 基准与评测

### 1.1 桌面 / OS 基准

- **OmniACT** · 2024 · 预印本 · [2402.17553](https://arxiv.org/abs/2402.17553)
  - OmniACT: A Dataset and Benchmark for Enabling Multimodal Generalist Autonomous Agents for Desktop and Web
  - 桌面与 web 上从指令生成可执行脚本的数据集；GPT-4 只达到人类熟练度的 15%（摘要）

- **OSWorld** · 2024 · NeurIPS 2024 · [2404.07972](https://arxiv.org/abs/2404.07972) · [项目](https://os-world.github.io)
  - OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments
  - 真实虚拟机中的 369 个开放任务，任务级初始化加执行式检查脚本；发布时最佳 12.24%，人类 72.36%（摘要）

- **VideoGUI** · 2024 · NeurIPS 2024 · [2406.10227](https://arxiv.org/abs/2406.10227)
  - VideoGUI: A Benchmark for GUI Automation from Instructional Videos
  - 从教学视频构造的视觉密集型专业软件任务，分层评测高层规划与原子动作

- **Spider2-V** · 2024 · NeurIPS 2024 · [2407.10956](https://arxiv.org/abs/2407.10956) · [项目](https://spider2-v.github.io)
  - Spider2-V: How Far Are Multimodal Agents From Automating Data Science and Engineering Workflows?
  - 494 个数据科学与数据工程任务，覆盖 20 个企业级应用；最佳 14.0%（摘要）

- **OfficeBench** · 2024 · 预印本 · [2407.19056](https://arxiv.org/abs/2407.19056)
  - OfficeBench: Benchmarking Language Agents across Multiple Applications for Office Automation
  - 跨多个办公应用的流程任务，文本与 API 动作；GPT-4o 通过率 47.00%（摘要）

- **WAA** · 2024 · ICML 2025† · [2409.08264](https://arxiv.org/abs/2409.08264) · [项目](https://microsoft.github.io/WindowsAgentArena)
  - Windows Agent Arena: Evaluating Multi-Modal OS Agents at Scale
  - Windows 版 OSWorld，150+ 任务，Azure 上并行评测；Navi 19.5%，人类 74.5%（摘要）

- **TheAgentCompany** · 2024 · NeurIPS 2025 · [2412.14161](https://arxiv.org/abs/2412.14161)
  - TheAgentCompany: Benchmarking LLM Agents on Consequential Real World Tasks
  - 模拟软件公司中的长程工作任务，含 web、代码与同事沟通；最强 agent 完成 30%（摘要）

- **OSWorld-Verified** · 2025 · 官方博客 · [链接](https://xlang.ai/blog/osworld-verified) · [项目](https://os-world.github.io)
  - Introducing OSWorld-Verified
  - 修复 300+ 处任务与检查器问题，环境迁到 AWS 并行，由官方统一复跑排行榜；人类基线沿用原研究的约 72%

- **ScienceBoard** · 2025 · ICLR 2026 · [2505.19897](https://arxiv.org/abs/2505.19897) · [项目](https://qiushisun.github.io/ScienceBoard-Home)
  - ScienceBoard: Evaluating Multimodal Autonomous Agents in Realistic Scientific Workflows
  - 169 个科研软件工作流任务；主流骨干整体成功率约 15%（摘要）

- **macOSWorld** · 2025 · NeurIPS 2025 · [2506.04135](https://arxiv.org/abs/2506.04135) · [项目](https://macos-world.github.io)
  - macOSWorld: A Multilingual Interactive Benchmark for GUI Agents
  - 202 个 macOS 交互任务、5 种语言；商用 CUA 成功率 >30%，开源轻量模型 <5%（摘要）

- **MCPWorld** · 2025 · 预印本 · [2506.07672](https://arxiv.org/abs/2506.07672)
  - MCPWorld: A Unified Benchmarking Testbed for API, GUI, and Hybrid Computer Use Agents
  - 201 个白盒应用任务，用动态插桩验证结果，可比较 GUI、API 与混合 agent

- **SCUBA** · 2025 · 预印本 · [2509.26506](https://arxiv.org/abs/2509.26506)
  - SCUBA: Salesforce Computer Use Benchmark
  - Salesforce CRM 上 300 个任务；开源 agent <5%，闭源最高 39%（摘要）

- **OSWorld-MCP** · 2025 · ICLR 2026† · [2510.24563](https://arxiv.org/abs/2510.24563) · [项目](https://osworld-mcp.github.io)
  - OSWorld-MCP: Benchmarking MCP Tool Invocation In Computer-Use Agents
  - 在 OSWorld 上加入 158 个人工验证的 MCP 工具；o3 15 步从 8.3% 到 20.4%，最高工具调用率仅 36.3%（摘要）

- **GUI-360°** · 2025 · 预印本 · [2511.04307](https://arxiv.org/abs/2511.04307) · [项目](https://huggingface.co/datasets/vyokky/GUI-360)
  - GUI-360$^\circ$: A Comprehensive Dataset and Benchmark for Computer-Using Agents
  - Windows Office 上 120 万+ 已执行动作步的数据集与离线基准，GUI+API 混合动作空间

- **WindowsWorld** · 2026 · 预印本 · [2604.27776](https://arxiv.org/abs/2604.27776) · [项目](https://github.com/HITsz-TMG/WindowsWorld)
  - WindowsWorld: A Process-Centric Benchmark of Autonomous GUI Agents in Professional Cross-Application Environments
  - 181 个跨应用专业流程，带中间检查；多应用任务上所有 CUA <21%（摘要）

- **SaaS-Bench** · 2026 · 预印本 · [2605.15777](https://arxiv.org/abs/2605.15777) · [项目](https://github.com/UniPat-AI/SaaS-Bench)
  - SaaS-Bench: Can Computer-Use Agents Leverage Real-World SaaS to Solve Professional Workflows?
  - 23 个可部署 SaaS 上的 106 个专业流程；最强模型端到端完成 <4%（摘要）

- **MacArena** · 2026 · ICML 2026 Workshop · [2606.06560](https://arxiv.org/abs/2606.06560)
  - MacArena: Benchmarking Computer Use Agents on an Online macOS Environment
  - 421 个 macOS 任务；移植自 Linux 的任务与 macOS 原生任务上模型排名倒转（摘要）

- **WeaveBench** · 2026 · 预印本 · [2606.09426](https://arxiv.org/abs/2606.09426)
  - WeaveBench: A Long-Horizon, Real-World Benchmark for Computer-Use Agents with Hybrid Interfaces
  - GUI、CLI 与代码混合接口的 114 个长程任务；最高 41.2%，只看结果的评分明显高估（摘要）

- **ChainWorld** · 2026 · 预印本 · [2606.21654](https://arxiv.org/abs/2606.21654)
  - ChainWorld: Composing Long-Horizon Desktop Workloads from Atomic OSWorld Tasks
  - 把原子 OSWorld 任务组合成 347 条长度 2–4 的任务链，保留原检查器

- **MacAgentBench** · 2026 · 预印本 · [2606.22557](https://arxiv.org/abs/2606.22557) · [项目](https://github.com/JetAstra/MacAgentBench)
  - MacAgentBench: Benchmarking AI Agents on Real-World macOS Desktop
  - 676 个 macOS 任务，近 60% 需同时用 GUI 与 CLI；Opus 4.6 + OpenClaw Pass@1 73.7%（摘要）

- **OSWorld 2.0** · 2026 · 预印本 · [2606.29537](https://arxiv.org/abs/2606.29537) · [项目](https://os-world.github.io)
  - OSWorld 2.0: Benchmarking Computer Use Agents on Long-Horizon Real-World Tasks
  - 108 个长程工作流，人类完成时间中位约 1.6 小时；Opus 4.8 二值完成 20.6%、部分分 54.8%（摘要）

- **OSWorld-Pro** · 2026 · 预印本 · [2609.24890](https://arxiv.org/abs/2609.24890)
  - OSWorld-Pro: Process-based Evaluation for Computer Use Agents
  - 300+ 任务、2800+ 子目标的过程评测，LLM 判官逐子目标打分；Opus 5 为 75.7%，其 OSWorld 为 83.4%（摘要）

- **OSWorld-Science** · 2026 · 预印本 · [2609.39903](https://arxiv.org/abs/2609.39903) · [项目](https://discoailab.github.io/osworld-science-page)
  - OSWorld-Science: A Benchmark of Computer Use Agents for Learning and Using Scientific Software
  - 146 个科研软件任务，检查应用状态与产物并给部分分

- **OS-Omni** · 2026 · NeurIPS 2026 · [2611.34232](https://arxiv.org/abs/2611.34232)
  - OS-Omni: Benchmarking Generalist Computer-Using Agents on Long-Horizon Workflows Across Platforms
  - Windows/Ubuntu/macOS/iOS/Android/Web 六平台实时基准；Opus 5.5 平均 68.5%，人类 77.3%（摘要）


### 1.2 Web 基准

- **MiniWoB++** · 2018 · ICLR 2018 · [1802.08802](https://arxiv.org/abs/1802.08802)
  - Reinforcement Learning on Web Interfaces Using Workflow-Guided Exploration
  - 合成网页小任务集，早期 web RL 的标准测试床（MiniWoB++ 在正文实验部分提出）

- **WebShop** · 2022 · NeurIPS 2022 · [2207.01206](https://arxiv.org/abs/2207.01206) · [项目](https://webshop-pnlp.github.io)
  - WebShop: Towards Scalable Real-World Web Interaction with Grounded Language Agents
  - 118 万商品的模拟电商；最佳模型 29%，人类专家 59%（摘要）

- **Mind2Web** · 2023 · NeurIPS 2023 · [2306.06070](https://arxiv.org/abs/2306.06070) · [项目](https://osu-nlp-group.github.io/Mind2Web)
  - Mind2Web: Towards a Generalist Agent for the Web
  - 137 个真实网站的 2,000+ 离线任务，按跨任务 / 跨网站 / 跨领域划分泛化

- **WebArena** · 2023 · ICLR 2024 · [2307.13854](https://arxiv.org/abs/2307.13854) · [项目](https://webarena.dev)
  - WebArena: A Realistic Web Environment for Building Autonomous Agents
  - 自托管网站上的 812 个执行式任务；GPT-4 agent 14.41%，人类 78.24%（摘要）

- **VisualWebArena** · 2024 · ACL 2024 · [2401.13649](https://arxiv.org/abs/2401.13649) · [项目](https://jykoh.com/vwa)
  - VisualWebArena: Evaluating Multimodal Agents on Realistic Visual Web Tasks
  - 910 个需要视觉理解的 web 任务；最佳 VLM agent 16.4%，人类 88.7%（§1）

- **WebLINX** · 2024 · ICML 2024 · [2402.05930](https://arxiv.org/abs/2402.05930)
  - WebLINX: Real-World Website Navigation with Multi-Turn Dialogue
  - 对话式 web 导航：150+ 个真实网站、2300 条专家演示中的 10 万次交互

- **WorkArena** · 2024 · ICML 2024 · [2403.07718](https://arxiv.org/abs/2403.07718) · [项目](https://github.com/ServiceNow/WorkArena)
  - WorkArena: How Capable Are Web Agents at Solving Common Knowledge Work Tasks?
  - ServiceNow 企业平台上的知识工作任务

- **WebCanvas** · 2024 · 预印本 · [2406.12373](https://arxiv.org/abs/2406.12373)
  - WebCanvas: Benchmarking Web Agents in Online Environments
  - Mind2Web-Live：542 个在线任务，按关键节点评测；最佳 23.1%（摘要）

- **WorkArena++** · 2024 · NeurIPS 2024 · [2407.05291](https://arxiv.org/abs/2407.05291) · [项目](https://github.com/ServiceNow/WorkArena)
  - WorkArena++: Towards Compositional Planning and Reasoning-based Common Knowledge Work Tasks
  - 682 个需要组合规划与推理的企业流程任务

- **AssistantBench** · 2024 · 预印本 · [2407.15711](https://arxiv.org/abs/2407.15711)
  - AssistantBench: Can Web Agents Solve Realistic and Time-Consuming Tasks?
  - 214 个耗时的真实信息检索任务；没有模型超过 26 分（摘要）

- **VisualAgentBench** · 2024 · ICLR 2025 · [2408.06327](https://arxiv.org/abs/2408.06327) · [项目](https://github.com/THUDM/VisualAgentBench)
  - VisualAgentBench: Towards Large Multimodal Models as Visual Foundation Agents
  - 多环境视觉 agent 基准，其中的 WebArena-Lite（165 题）成为常用低成本子集

- **WebArena Verified** · 2025 · NeurIPS 2025 Workshop · [链接](https://github.com/ServiceNow/webarena-verified)
  - WebArena Verified: Reliable Evaluation for Web Agents
  - 审计 WebArena 全部 812 题，改用确定性评分与后端状态校验；基线假阴性约减少 11%（workshop 摘要）

- **WebGames** · 2025 · 预印本 · [2502.18356](https://arxiv.org/abs/2502.18356) · [项目](https://webgames.convergence.ai)
  - WebGames: Challenging General-Purpose Web-Browsing AI Agents
  - 50+ 个对人简单的网页交互挑战；最佳 AI 43.1%，人类 95.7%（摘要）

- **Online-Mind2Web** · 2025 · COLM 2025 · [2504.01382](https://arxiv.org/abs/2504.01382)
  - An Illusion of Progress? Assessing the Current State of Web Agents
  - An Illusion of Progress?：136 个真实网站 300 任务加人工评测；多数新 agent 不如 2024 年初的 SeeAct，提出 WebJudge

- **REAL** · 2025 · NeurIPS 2025 · [2504.11543](https://arxiv.org/abs/2504.11543) · [项目](https://realevals.xyz)
  - REAL: Benchmarking Autonomous Agents on Deterministic Simulations of Real Websites
  - 11 个真实网站的确定性复刻，112 任务；前沿模型最高 41%（摘要）

- **BrowseComp** · 2025 · 预印本 · [2504.12516](https://arxiv.org/abs/2504.12516) · [项目](https://github.com/openai/simple-evals)
  - BrowseComp: A Simple Yet Challenging Benchmark for Browsing Agents
  - 1,266 道深度检索题，考浏览检索而非 GUI 操作，作对照

- **WebChoreArena** · 2025 · COLM 2026 · [2506.01952](https://arxiv.org/abs/2506.01952) · [项目](https://webchorearena.github.io)
  - WebChoreArena: Evaluating Web Browsing Agents on Realistic Tedious Web Tasks
  - WebArena 环境中 532 个记忆、计算类繁重杂务

- **Mind2Web 2** · 2025 · NeurIPS 2025 · [2506.21506](https://arxiv.org/abs/2506.21506)
  - Mind2Web 2: Evaluating Agentic Search with Agent-as-a-Judge
  - 130 个长程 agentic 搜索任务，用 agent-as-a-judge 评测

- **Odysseys** · 2026 · 预印本 · [2604.24964](https://arxiv.org/abs/2604.24964) · [项目](https://odysseys-website.pages.dev)
  - Odysseys: Benchmarking Web Agents on Realistic Long Horizon Tasks
  - 实时互联网上 200 个多站点长程任务，按评分细则打分；最强 44.5%，轨迹效率 1.15%（摘要）

- **WebArena-Pro** · 2026 · NeurIPS 2026 E&D · [2611.17955](https://arxiv.org/abs/2611.17955) · [项目](https://webarena-pro.github.io)
  - WebArena-Pro: A Heterogeneous, Multimodal, Reproducible Benchmark for Web Agents
  - 20 个自托管应用、含音视频的 300 任务；最好 62.3%（摘要）


### 1.3 移动基准与数据集

- **AITW** · 2023 · NeurIPS 2023 · [2307.10088](https://arxiv.org/abs/2307.10088)
  - Android in the Wild: A Large-Scale Dataset for Android Device Control
  - Android in the Wild：71.5 万条 episode 的设备控制演示，常用作训练数据与离线评测

- **AndroidArena** · 2024 · 预印本 · [2402.06596](https://arxiv.org/abs/2402.06596) · [项目](https://github.com/AndroidArenaAgent/AndroidArena)
  - Understanding the Weakness of Large Language Model Agents within a Complex Android Environment
  - 跨 APP 与带约束的安卓任务，指出这两类是 LLM agent 的弱点

- **AndroidWorld** · 2024 · ICLR 2025 · [2405.14573](https://arxiv.org/abs/2405.14573) · [项目](https://github.com/google-research/android_world)
  - AndroidWorld: A Dynamic Benchmarking Environment for Autonomous Agents
  - 20 个应用的 116 个参数化在线任务，读系统状态给奖励；M3A 30.6%，人类 80.0%（摘要、表 3）

- **AndroidControl** · 2024 · NeurIPS 2024 D&B · [2406.03679](https://arxiv.org/abs/2406.03679)
  - On the Effects of Data Scale on UI Control Agents
  - 15,283 条带高低层指令的演示；域外表现随数据扩展慢得多，高层任务单靠更多数据可能不够（摘要）

- **MobileAgentBench** · 2024 · 预印本 · [2406.08184](https://arxiv.org/abs/2406.08184) · [项目](https://MobileAgentBench.github.io)
  - MobileAgentBench: An Efficient and User-Friendly Benchmark for Mobile LLM Agents
  - 10 个开源应用上的 100 个自动评测任务

- **GUIOdyssey** · 2024 · ICCV 2025 · [2406.08451](https://arxiv.org/abs/2406.08451)
  - GUIOdyssey: A Comprehensive Dataset for Cross-App GUI Navigation on Mobile Devices
  - 跨应用移动导航数据集，8,334 条 episode，平均 15.3 步

- **SPA-Bench** · 2024 · ICLR 2025 · [2410.15164](https://arxiv.org/abs/2410.15164) · [项目](https://ai-agents-2030.github.io/SPA-Bench)
  - SPA-Bench: A Comprehensive Benchmark for SmartPhone Agent Evaluation
  - 中英文应用 340 任务，可接入 10+ 个 agent，7 个指标含资源消耗

- **AndroidLab** · 2024 · 预印本 · [2410.24024](https://arxiv.org/abs/2410.24024) · [项目](https://github.com/THUDM/Android-Lab)
  - AndroidLab: Training and Systematic Benchmarking of Android Autonomous Agents
  - 训练与评测一体的安卓环境，138 任务；指令数据微调后开源 LLM 从 4.59% 到 21.50%（摘要）

- **A3** · 2025 · 预印本 · [2501.01149](https://arxiv.org/abs/2501.01149)
  - A3: Android Agent Arena for Mobile GUI Agents with Essential-State Procedural Evaluation
  - 20 个线上 Google Play 应用的 100 任务，MLLM 按关键状态逐步验证

- **MobileWorld** · 2025 · 预印本 · [2512.19432](https://arxiv.org/abs/2512.19432)
  - MobileWorld: Benchmarking Autonomous Mobile Agents in Agent-User Interactive and MCP-Augmented Environments
  - 201 任务、平均 27.8 步，含用户交互与 MCP 任务；称 AndroidWorld 已饱和（摘要）

- **AndroidDaily** · 2026 · 预印本 · [2605.27761](https://arxiv.org/abs/2605.27761)
  - AndroidDaily: A Verifiable Benchmark for Mobile GUI Agents on Real-World Closed-Source Applications
  - 94 个真实闭源应用的 350 任务，过程感知判官 GRADE 与人一致 87.37%；最强模型 62.0%（摘要）

- **iOSWorld** · 2026 · 预印本 · [2606.09764](https://arxiv.org/abs/2606.09764)
  - iOSWorld: A Benchmark for Personally Intelligent Phone Agents
  - 原生 iOS 模拟器上 133 任务，含记忆与个性化；最佳总体 52%，多应用 37%（摘要）

- **AndroidReality** · 2026 · NeurIPS 2026 E&D · [2608.07775](https://arxiv.org/abs/2608.07775)
  - AndroidReality: How Far Are Mobile Agents from the Real World?
  - 按状态、转移、动作三轴组织真实界面扰动，评测并提升移动 agent 的鲁棒性

- **PhoneBench** · 2026 · 预印本 · [2611.41383](https://arxiv.org/abs/2611.41383)
  - PhoneBench: Phone Agents Ace Existing Benchmarks but Fail Everyday Tasks
  - 日常多应用任务，检查器经差一点对的终态测试；最佳 10.5%，并发现 AndroidWorld 14% 抽查任务接受错误终态（摘要）


### 1.4 GUI 定位与跨平台感知基准

- **UI-Vision** · 2025 · ICML 2025 · [2503.15661](https://arxiv.org/abs/2503.15661)
  - UI-Vision: A Desktop-centric GUI Benchmark for Visual Perception and Interaction
  - 83 个桌面软件上的元素定位、布局定位与动作预测离线基准

- **ScreenSpot-Pro** · 2025 · 预印本 · [2504.07981](https://arxiv.org/abs/2504.07981) · [项目](https://gui-agent.github.io/grounding-leaderboard)
  - ScreenSpot-Pro: GUI Grounding for Professional High-Resolution Computer Use
  - 23 个高分辨率专业软件的 1,581 条定位指令；发布时最佳 18.9%，ScreenSeekeR 级联搜索 48.1%（摘要）

- **MMBench-GUI** · 2025 · 预印本 · [2507.19478](https://arxiv.org/abs/2507.19478) · [项目](https://github.com/open-compass/MMBench-GUI)
  - MMBench-GUI: Hierarchical Multi-Platform Evaluation Framework for GUI Agents
  - 六平台四层级（理解 / 定位 / 自动化 / 协作）评测，提出效率-质量面积指标 EQA


### 1.5 评测方法学、审计与环境基础设施

- **BrowserGym** · 2024 · 预印本 · [2412.05467](https://arxiv.org/abs/2412.05467)
  - The BrowserGym Ecosystem for Web Agent Research
  - 统一 6 个 web 基准的 gym 式观测与动作空间

- **AgentRewardBench** · 2025 · 预印本 · [2504.08942](https://arxiv.org/abs/2504.08942) · [项目](https://agent-reward-bench.github.io)
  - AgentRewardBench: Evaluating Automatic Evaluations of Web Agent Trajectories
  - 1,302 条 web 轨迹上比较 12 个 LLM 判官与规则检查器；规则评测倾向于低报成功率（摘要）

- **WAREX** · 2025 · 预印本 · [2510.03285](https://arxiv.org/abs/2510.03285)
  - WAREX: Web Agent Reliability Evaluation on Existing Benchmarks
  - 在既有 web 基准上注入网络与站点故障，成功率显著下降（摘要）

- **AndroidWorld-Generalization** · 2026 · 预印本 · [2603.07432](https://arxiv.org/abs/2603.07432)
  - How Far Does Online RL Generalize in Mobile GUI Agents? A Controlled Study with AndroidWorld-Generalization
  - 按未见实例 / 模板 / 应用三级测在线 RL 的泛化，增益随偏移递减；指出多数系统在同一环境训练与评测

- **Gym-Anything** · 2026 · NeurIPS 2026 · [2604.06126](https://arxiv.org/abs/2604.06126)
  - Gym-Anything: Turn Any Software into an Agent Environment
  - 由编码 agent 把 200 个软件做成环境（CUA-World，10,000+ 任务），审计 agent 验收

- **CUA Reliability** · 2026 · 预印本 · [2604.17849](https://arxiv.org/abs/2604.17849)
  - On the Reliability of Computer Use Agents
  - On the Reliability of Computer Use Agents：把不可靠性拆成执行随机性、任务歧义、行为变异，主张重复执行评测

- **Evidence Bounds** · 2026 · 预印本 · [2605.10448](https://arxiv.org/abs/2605.10448)
  - Can Agent Benchmarks Support Their Scores? Evidence-Supported Bounds for Interactive-Agent Evaluation
  - 按证据把结果分为 Pass / Fail / Unknown 并报告分数上下界，不把不确定样本并入成功率

- **BenchJack** · 2026 · 预印本 · [2605.12673](https://arxiv.org/abs/2605.12673)
  - Do Androids Dream of Breaking the Game? Systematically Auditing AI Agent Benchmarks with BenchJack
  - 自动审计 10 个 agent 基准，发现 219 个缺陷，多数可零解题拿近满分（摘要）

- **MobileJudgeBench** · 2026 · 预印本 · [2608.11434](https://arxiv.org/abs/2608.11434)
  - Benchmarking LLM Judges for Mobile Agent Evaluation
  - 931 条人工标注移动轨迹上比较 LLM 判官；骨干是主要因素，简单基线常不输专门方法（摘要）

- **WebArena-Lite Audit** · 2026 · NeurIPS 2026 Workshop · [2610.01491](https://arxiv.org/abs/2610.01491)
  - Auditing Web Agent Evaluation on WebArena-Lite: Human Review of Outcomes and Trajectories
  - 人工复核 WebArena-Lite 全部 165 题，找回评测器漏判的 5.45–8.49 个百分点（摘要）

- **MAI-Gym** · 2026 · 预印本 · [2610.20939](https://arxiv.org/abs/2610.20939)
  - MAI-Gym: An Open All-in-One Platform for GUI Agent Evaluation and RL Training across Mobile and Computer Environments
  - 移动、桌面、web 统一的评测与 RL 平台，20,000 并行环境；mock 应用上的 RL 迁移到真机 28.8%→48.1%（摘要）

- **Same Executions** · 2026 · 预印本 · [2611.30190](https://arxiv.org/abs/2611.30190)
  - Same Executions, Different Gaps: Judgment Rules in Web-Agent Evaluation
  - 同一批执行换判定规则即可抹去大部分领先幅度，主张直接估计 agent 间差值（摘要）

- **Pixel Memory Audit** · 2026 · 预印本 · [2612.16433](https://arxiv.org/abs/2612.16433)
  - Screenshot or Text Memory for GUI Agents? Public Benchmarks Almost Never Test When Pixels Matter
  - Screenshot or Text Memory for GUI Agents?：审计 14 个基准 5,152 任务，几乎不考像素记忆（摘要）


## 2 模型与训练

### 2.1 早期屏幕 VLM 与 GUI 定位模型

- **Auto-GUI** · 2023 · ACL 2024 Findings · [2309.11436](https://arxiv.org/abs/2309.11436)
  - You Only Look at Screens: Multimodal Chain-of-Action Agents
  - 直接与界面交互的多模态链式动作模型，不依赖环境解析或应用 API

- **CogAgent** · 2023 · CVPR 2024 · [2312.08914](https://arxiv.org/abs/2312.08914) · [项目](https://github.com/THUDM/CogAgent)
  - CogAgent: A Visual Language Model for GUI Agents
  - 18B GUI VLM，高分辨率分支看清小元素；只用截图在 Mind2Web、AITW 上胜过消费 HTML 的 LLM 方法（摘要）

- **SeeClick** · 2024 · ACL 2024 · [2401.10935](https://arxiv.org/abs/2401.10935) · [项目](https://github.com/njucckevin/SeeClick)
  - SeeClick: Harnessing GUI Grounding for Advanced Visual GUI Agents
  - GUI 定位预训练并提出 ScreenSpot；定位提升与下游 agent 表现直接相关（摘要）

- **ScreenAI** · 2024 · IJCAI 2024 · [2402.04615](https://arxiv.org/abs/2402.04615)
  - ScreenAI: A Vision-Language Model for UI and Infographics Understanding
  - 面向 UI 与信息图理解的 VLM，把屏幕标注、问答等做成预训练任务

- **Ferret-UI** · 2024 · 预印本 · [2404.05719](https://arxiv.org/abs/2404.05719)
  - Ferret-UI: Grounded Mobile UI Understanding with Multimodal LLMs
  - 把 referring / grounding 引入移动 UI，任意分辨率切图；基础 UI 任务上超过 GPT-4V（摘要）

- **MobileVLM** · 2024 · 预印本 · [2409.14818](https://arxiv.org/abs/2409.14818)
  - MobileVLM: A Vision-Language Model for Better Intra- and Inter-UI Understanding
  - 构建 300 万页面的 Mobile3M，做 UI 内与 UI 间（页面跳转）预训练

- **UGround** · 2024 · ICLR 2025 · [2410.05243](https://arxiv.org/abs/2410.05243) · [项目](https://osu-nlp-group.github.io/UGround/)
  - Navigating the Digital World as Humans Do: Universal Visual Grounding for GUI Agents
  - 130 万截图、1000 万元素的 web 合成 referring 数据训练通用定位模型；比现有定位模型最高高 20 个百分点（摘要）

- **Ferret-UI 2** · 2024 · ICLR 2025 · [2410.18967](https://arxiv.org/abs/2410.18967)
  - Ferret-UI 2: Mastering Universal User Interface Understanding Across Platforms
  - Ferret-UI 扩展到 iPhone、Android、iPad、网页、AppleTV 的跨平台 UI 理解

- **OS-Atlas** · 2024 · ICLR 2025 · [2410.23218](https://arxiv.org/abs/2410.23218)
  - OS-ATLAS: A Foundation Action Model for Generalist GUI Agents
  - 5 个平台 1300 万+ 元素的定位语料与基础动作模型，并提出修正标注的 ScreenSpot-v2

- **Iterative Narrowing** · 2024 · 预印本 · [2411.13591](https://arxiv.org/abs/2411.13591)
  - Improved GUI Grounding via Iterative Narrowing
  - 测试时逐步裁剪放大以提高定位精度

- **ShowUI** · 2024 · 预印本 · [2411.17465](https://arxiv.org/abs/2411.17465) · [项目](https://github.com/showlab/ShowUI)
  - ShowUI: One Vision-Language-Action Model for GUI Visual Agent
  - 2B 轻量视觉-语言-动作模型，UI 引导的视觉 token 选择去掉 33% 冗余 token（摘要）

- **Aria-UI** · 2024 · ACL 2025 · [2412.16256](https://arxiv.org/abs/2412.16256) · [项目](https://ariaui.github.io)
  - Aria-UI: Visual Grounding for GUI Instructions
  - 把文本或图文交错的动作历史纳入定位；配 GPT-4o 规划器 OSWorld 15.15%（§3.3）

- **RegionFocus** · 2025 · ICCV 2025 · [2505.00684](https://arxiv.org/abs/2505.00684)
  - Visual Test-time Scaling for GUI Agent Grounding
  - 测试时按区域聚焦放大；Qwen2.5-VL-72B 在 ScreenSpot-Pro 上 61.6%（摘要）

- **SE-GUI** · 2025 · NeurIPS 2025 · [2505.12370](https://arxiv.org/abs/2505.12370)
  - Enhancing Visual Grounding for GUI Agents via Self-Evolutionary Reinforcement Learning
  - 只用 3k 样本的自进化定位 RL；ScreenSpot-Pro 47.3%（摘要）

- **Jedi / OSWorld-G** · 2025 · NeurIPS 2025 · [2505.13227](https://arxiv.org/abs/2505.13227) · [项目](https://osworld-grounding.github.io)
  - Scaling Computer-Use Grounding via User Interface Decomposition and Synthesis
  - UI 分解合成 400 万定位样本并提出 OSWorld-G；改善定位使通用模型 OSWorld 从 5% 到 27%（摘要）

- **GUI-G1** · 2025 · NeurIPS 2025 · [2505.15810](https://arxiv.org/abs/2505.15810) · [项目](https://github.com/Yuqi-Zhou/GUI-G1)
  - GUI-G1: Understanding R1-Zero-Like Training for Visual Grounding in GUI Agents
  - 分析 R1-Zero 式定位 RL：更长思维链反而更差，命中或面积奖励会被投机（摘要）

- **GUI-Actor** · 2025 · NeurIPS 2025 · [2506.03143](https://arxiv.org/abs/2506.03143)
  - GUI-Actor: Coordinate-Free Visual Grounding for GUI Agents
  - 不输出坐标文本，用 <ACTOR> token 对齐视觉 patch 的注意力动作头加验证器；ScreenSpot-Pro 44.6（摘要）

- **GTA1** · 2025 · ICLR 2026† · [2507.05791](https://arxiv.org/abs/2507.05791)
  - GTA1: GUI Test-time Scaling Agent
  - 点中即奖励的定位 RL，加规划侧每步采样多个候选、由判官选择；OSWorld 100 步 45.2%（§4）

- **GUI-G²** · 2025 · 预印本 · [2507.15846](https://arxiv.org/abs/2507.15846)
  - GUI-G$^2$: Gaussian Reward Modeling for GUI Grounding
  - 用高斯点奖励与覆盖奖励代替二值命中，稠密连续的定位奖励

- **Phi-Ground** · 2025 · 预印本 · [2507.23779](https://arxiv.org/abs/2507.23779) · [项目](https://zhangmiaosen2000.github.io/Phi-Ground/)
  - Phi-Ground Tech Report: Advancing Perception in GUI Grounding
  - 从数据到训练的定位实证研究；ScreenSpot-Pro 43.2（摘要）

- **InfiGUI-G1** · 2025 · AAAI 2026 · [2508.05731](https://arxiv.org/abs/2508.05731) · [项目](https://github.com/InfiXAI/InfiGUI-G1)
  - InfiGUI-G1: Advancing GUI Grounding with Adaptive Exploration Policy Optimization
  - 自适应探索策略优化，指出定位 RL 的语义对齐受限于探索不足

- **UI-Ins** · 2025 · 预印本 · [2510.20286](https://arxiv.org/abs/2510.20286) · [项目](https://github.com/alibaba/UI-Ins)
  - UI-Ins: Enhancing GUI Grounding with Multi-Perspective Instruction-as-Reasoning
  - 把指令写成多视角推理再选路径；发现现有数据集 23.3% 指令有缺陷，32B 在 ScreenSpot-Pro 57.0%（摘要）

- **GroundCUA** · 2025 · ICLR 2026 · [2511.07332](https://arxiv.org/abs/2511.07332)
  - Grounding Computer Use Agents on Human Demonstrations
  - 87 个桌面应用 356 万条人工校验标注，用不到以往 1/10 的数据训练 GroundNext（摘要）

- **InnerZoom** · 2026 · 预印本 · [2606.30084](https://arxiv.org/abs/2606.30084)
  - One Forward Beats Two: InnerZoom for Accurate and Efficient GUI Grounding
  - 单次前向内部放大：目标区域信息出现在中间层却没传到坐标输出；比两遍放大延迟最多降 31.8%（摘要）

- **GroundGUI** · 2026 · 预印本 · [2610.19100](https://arxiv.org/abs/2610.19100)
  - GroundGUI: GUI Grounding by High-Quality Data and Distillation-to-Reinforcement Learning
  - 58.6 万截图的 ScreenRef 定位数据集加蒸馏到 RL 的定位模型

- **ScaleDiag** · 2026 · ICDM 2026 Workshop · [2611.25297](https://arxiv.org/abs/2611.25297) · [项目](https://github.com/YenanLiu/ScaleDiag)
  - ScaleDiag: Diagnosing the Limits of Test-Time Scaling in GUI Grounding
  - 受控诊断视觉、指令、采样三种测试时扩展：各自只在窄区间有效，采样仍有 5.1–11.0 点选不出的余量（摘要）


### 2.2 原生 / 端到端 agent 模型

- **Aguvis** · 2024 · ICML 2025 · [2412.04454](https://arxiv.org/abs/2412.04454) · [项目](https://aguvis-project.github.io)
  - Aguvis: Unified Pure Vision Agents for Autonomous GUI Interaction
  - 两阶段（先定位、后规划推理）训练的纯视觉 agent，不依赖闭源模型独立运行

- **UI-TARS-1.5** · 2025 · 技术博客 + GitHub · [链接](https://github.com/bytedance/UI-TARS) · [项目](https://seed-tars.com/1.5)
  - UI-TARS-1.5
  - 加入 RL 推理的原生 CUA；README 报告 OSWorld 100 步 42.5、AndroidWorld 64.2

- **UI-TARS** · 2025 · 预印本 · [2501.12326](https://arxiv.org/abs/2501.12326) · [项目](https://github.com/bytedance/UI-TARS)
  - UI-TARS: Pioneering Automated GUI Interaction with Native Agents
  - 原生 agent 范式：感知数据、统一动作空间、System-2 推理、数百台 VM 上迭代收集反思轨迹；OSWorld 50 步 24.6（摘要）

- **Qwen2.5-VL** · 2025 · 预印本 · [2502.13923](https://arxiv.org/abs/2502.13923)
  - Qwen2.5-VL Technical Report
  - 通用 VLM，自带 GUI 定位与 agent 能力，是 2025 年多数开源 GUI 模型的底座

- **Seed1.5-VL** · 2025 · 预印本 · [2505.07062](https://arxiv.org/abs/2505.07062)
  - Seed1.5-VL Technical Report
  - 通用 VLM，摘要称 GUI 控制上胜过 OpenAI CUA 与 Claude 3.7

- **Holo1 / Surfer-H** · 2025 · 预印本 · [2506.02865](https://arxiv.org/abs/2506.02865)
  - Surfer-H Meets Holo1: Cost-Efficient Web Agent Powered by Open Weights
  - 开源 web 动作模型 Holo1 驱动的 Surfer-H；WebVoyager 92.2%（摘要）

- **MiMo-VL** · 2025 · 预印本 · [2506.03569](https://arxiv.org/abs/2506.03569) · [项目](https://github.com/XiaomiMiMo/MiMo-VL)
  - MiMo-VL Technical Report
  - 7B 通用 VLM，混合在线 RL；OSWorld-G 56.1，超过 UI-TARS 等专用模型（摘要）

- **GLM-4.1V-Thinking** · 2025 · 预印本 · [2507.01006](https://arxiv.org/abs/2507.01006) · [项目](https://github.com/zai-org/GLM-V)
  - GLM-4.5V and GLM-4.1V-Thinking: Towards Versatile Multimodal Reasoning with Scalable Reinforcement Learning
  - 课程采样 RL 统一训练多域推理，GUI agent 是其中一个任务域

- **OpenCUA** · 2025 · NeurIPS 2025 · [2508.09123](https://arxiv.org/abs/2508.09123)
  - OpenCUA: Open Foundations for Computer-Use Agents
  - 开源数据（AgentNet，3 个 OS、200+ 应用的人类演示）、AgentNetBench 与模型；72B OSWorld-Verified 45.0%（摘要）

- **UI-Venus** · 2025 · 预印本 · [2508.10833](https://arxiv.org/abs/2508.10833) · [项目](https://github.com/inclusionAI/UI-Venus)
  - UI-Venus Technical Report: Building High-performance UI Agents with RFT
  - 少量高质量数据的 RFT；72B ScreenSpot-Pro 61.9、AndroidWorld 65.9（摘要）

- **GUI-Owl / Mobile-Agent-v3** · 2025 · 预印本 · [2508.15144](https://arxiv.org/abs/2508.15144) · [项目](https://github.com/X-PLUG/MobileAgent)
  - Mobile-Agent-v3: Fundamental Agents for GUI Automation
  - 云端多 OS 环境自进化轨迹与异步 RL 训练 GUI-Owl；7B 单独 AndroidWorld 66.4，套上 Mobile-Agent-v3 框架 73.3（摘要）

- **UI-TARS-2** · 2025 · 预印本 · [2509.02544](https://arxiv.org/abs/2509.02544)
  - UI-TARS-2 Technical Report: Advancing GUI Agent with Multi-Turn Reinforcement Learning
  - 数据飞轮、稳定化多轮 RL、含文件系统与终端的混合环境；OSWorld 47.5、AndroidWorld 73.3（摘要）

- **ScaleCUA** · 2025 · 预印本 · [2509.15221](https://arxiv.org/abs/2509.15221)
  - ScaleCUA: Scaling Open-Source Computer Use Agents with Cross-Platform Data
  - 6 个 OS、3 类任务的跨平台开源数据与模型；WebArena-Lite-v2 +26.6、ScreenSpot-Pro +10.7（摘要）

- **Ferret-UI Lite** · 2025 · 预印本 · [2509.26539](https://arxiv.org/abs/2509.26539)
  - Ferret-UI Lite: Lessons from Building Small On-Device GUI Agents
  - 3B 端侧 GUI agent：定位接近大模型（ScreenSpot-Pro 53.3），导航差距大（AndroidWorld 28.0）（摘要）

- **UltraCUA** · 2025 · 预印本 · [2510.17790](https://arxiv.org/abs/2510.17790)
  - UltraCUA: A Foundation Model for Computer Use Agents with Hybrid Action
  - GUI 原语与自动抽取的高层工具统一在一个动作空间，SFT + 在线 RL；OSWorld 平均相对提升 22%（摘要）

- **Fara-7B** · 2025 · 预印本 · [2511.19663](https://arxiv.org/abs/2511.19663)
  - Fara-7B: An Efficient Agentic Model for Computer Use
  - 合成多步 web 任务、多验证器过滤训练的 7B 端侧 CUA；WebVoyager 73.5%（§5.1.2）

- **Qwen3-VL** · 2025 · 预印本 · [2511.21631](https://arxiv.org/abs/2511.21631)
  - Qwen3-VL Technical Report
  - 通用 VLM 技术报告；32B OSWorld 41、AndroidWorld 63.7（§5.10），2026 年多数专用模型的底座

- **Step-GUI** · 2025 · 预印本 · [2512.15431](https://arxiv.org/abs/2512.15431)
  - Step-GUI Technical Report
  - 轨迹级校准的步奖励驱动自进化数据；8B AndroidWorld 80.2%、OSWorld 48.5%（摘要）

- **MAI-UI** · 2025 · 预印本 · [2512.22047](https://arxiv.org/abs/2512.22047)
  - MAI-UI Technical Report: Real-World Centric Foundation GUI Agents
  - 移动为主的原生 agent，在线 RL 并行环境 32→512 带来 +5.2 点；AndroidWorld 76.7（摘要）

- **ShowUI-π** · 2025 · 预印本 · [2512.24965](https://arxiv.org/abs/2512.24965) · [项目](https://github.com/showlab/showui-pi)
  - ShowUI-$π$: Flow-based Generative Models as GUI Dexterous Hands
  - 450M flow 动作专家生成连续拖拽轨迹，把 VLA 式动作头引入 GUI

- **EvoCUA** · 2026 · 预印本 · [2601.15876](https://arxiv.org/abs/2601.15876)
  - EvoCUA: Evolving Computer Use Agents via Learning from Scalable Synthetic Experience
  - 可验证任务合成加数万异步沙箱 rollout 的演化学习；OSWorld 56.7%（摘要）

- **UI-Venus-1.5** · 2026 · 预印本 · [2602.09082](https://arxiv.org/abs/2602.09082)
  - UI-Venus-1.5 Technical Report
  - 100 亿 token 中期训练与模型合并；ScreenSpot-Pro 69.6%、AndroidWorld 77.6%（摘要）

- **GUI-Owl-1.5** · 2026 · 预印本 · [2602.16855](https://arxiv.org/abs/2602.16855) · [项目](https://github.com/X-PLUG/MobileAgent)
  - Mobile-Agent-v3.5: Multi-platform Fundamental GUI Agents
  - Mobile-Agent-v3.5：2B–235B 多平台模型，工具与 MCP；OSWorld 56.5、ScreenSpot-Pro 80.3（摘要）

- **MolmoWeb** · 2026 · 预印本 · [2604.08516](https://arxiv.org/abs/2604.08516) · [项目](https://allenai.org/blog/molmoweb)
  - MolmoWeb: Open Visual Web Agent and Open Data for the Open Web
  - 数据、权重、代码全开放的纯截图 web agent；WebVoyager pass@1 78.2%（摘要）

- **Qwen-UI-Agent** · 2026 · 预印本 · [2607.28227](https://arxiv.org/abs/2607.28227)
  - Qwen-UI-Agent Technical Report: Toward Next-Generation Real-World Centric Foundation GUI Agents
  - GUI + CLI 混合、单回合批量动作，10,000+ 并发环境在线 RL；OSWorld-Verified 79.5%、ScreenSpot-Pro 81.5%（摘要）

- **UI-Venus-2** · 2026 · 预印本 · [2609.00028](https://arxiv.org/abs/2609.00028)
  - UI-Venus-2 Technical Report
  - 环境、任务、验证三方面同时扩展；27B OSWorld-Verified 80.5%、AndroidWorld 84.0%（§4.2）

- **OS-Helix** · 2026 · 预印本 · [2610.22234](https://arxiv.org/abs/2610.22234) · [项目](https://os-copilot.github.io/OS-Helix/)
  - OS-Helix: Unifying GUI Interaction and Code Execution in Native Computer-Using Agents
  - 训练内化 GUI 与代码执行的调度；指出不经训练直接加代码工具会降低 GUI agent 表现（摘要）

- **Mage-VL-Cowork** · 2026 · 预印本 · [2610.40747](https://arxiv.org/abs/2610.40747)
  - Mage-VL-Cowork: A Full Training Recipe to Learn Hybrid Computer Use From Evolved Harnesses
  - 4B 混合动作 CUA，OSWorld-Verified 66.0%（摘要）

- **NorthCUA** · 2026 · 预印本 · [2611.02102](https://arxiv.org/abs/2611.02102)
  - NorthCUA Technical Report: Turbocharging Computer-Use Agents through Experience at Scale
  - 经验飞轮、中期训练、长程 SFT、桌面与 web 联合 RL 的开源模型族；Pro 在 OSWorld-Verified 88.6%，OSWorld 2.0 二值 30.6（§6.3、附录 I.2）

- **CUA-Master** · 2026 · 预印本 · [2611.03126](https://arxiv.org/abs/2611.03126)
  - CUA-Master: Scaling Computer-use Agents through Open-World Recursive Improvements
  - 内外两层递归改进（世界-数据-模型飞轮）的开源 CUA


### 2.3 移动专用模型

- **AutoGLM** · 2024 · 预印本 · [2411.00820](https://arxiv.org/abs/2411.00820)
  - AutoGLM: Autonomous Foundation Agents for GUIs
  - 用中间接口分开优化规划与定位，自进化在线课程 RL；AndroidLab 36.2%、中文常用应用 89.7%（摘要）

- **AgentCPM-GUI** · 2025 · 预印本 · [2506.01391](https://arxiv.org/abs/2506.01391) · [项目](https://github.com/OpenBMB/AgentCPM-GUI)
  - AgentCPM-GUI: Building Mobile-Use Agents with Reinforcement Fine-Tuning
  - 8B 端侧移动 agent，定位预训练、中英文轨迹 SFT 与 GRPO，紧凑动作空间

- **MagicGUI** · 2025 · 预印本 · [2508.03700](https://arxiv.org/abs/2508.03700)
  - MagicGUI: A Foundational Mobile GUI Agent with Scalable Data Pipeline and Reinforcement Fine-tuning
  - 780 万样本持续预训练加 RFT 的移动 GUI 模型

- **UItron** · 2025 · 预印本 · [2508.21767](https://arxiv.org/abs/2508.21767)
  - UItron: Foundational GUI Agent with Advanced Perception and Planning
  - 自采 100 个热门中文 app 的 100 万+ 步轨迹，强调中文应用能力

- **Xiaomi-GUI-0** · 2026 · 预印本 · [2606.31410](https://arxiv.org/abs/2606.31410)
  - Xiaomi-GUI-0 Technical Report
  - 以真机为主的训练、rollout 与评测闭环；AndroidWorld 78.9%（摘要）

- **BlueLM-GUI** · 2026 · 预印本 · [2609.12394](https://arxiv.org/abs/2609.12394)
  - BlueLM-GUI Technical Report: A Real-Device-Centric Flywheel for Self-Improving Mobile GUI Agents
  - 数百台真机上的 agentic RL，指出沙箱训练与生产环境存在分布偏差；AndroidWorld 84.9（摘要）

- **OpenMobile-2** · 2026 · 预印本 · [2610.14157](https://arxiv.org/abs/2610.14157) · [项目](https://os-copilot.github.io/OpenMobile2-Home/)
  - OpenMobile-2: Building Versatile Mobile Agents with Scalable Environments and App-Native Tools
  - 开放的 110+ app 环境、约 12K 条 SFT 轨迹与 2K+ 可验证 RL 任务；AndroidWorld 79.9（摘要）

- **ColorGUI** · 2026 · 预印本 · [2612.18323](https://arxiv.org/abs/2612.18323)
  - ColorGUI Technical Report: A Robust Real-Device Mobile GUI Agent Built on Model-Harness Co-Evolution
  - 真机移动 agent，模型与 harness 协同进化（SOP 进化、异步记忆压缩）；MobileWorld GUI-only 86.32%（摘要）


### 2.4 训练数据：演示、教程、探索与合成环境

- **GUI-World** · 2024 · ICLR 2025 · [2406.10819](https://arxiv.org/abs/2406.10819) · [项目](https://gui-world.github.io)
  - GUI-World: A Video Benchmark and Dataset for Multimodal GUI-oriented Understanding
  - GUI 视频理解数据集与基准；结论是用视频 LLM 做 GUI agent 仍很困难（摘要）

- **AgentTrek** · 2024 · ICLR 2025 · [2412.09605](https://arxiv.org/abs/2412.09605) · [项目](https://agenttrek.github.io)
  - AgentTrek: Agent Trajectory Synthesis via Guiding Replay with Web Tutorials
  - 把公开 web 教程转成任务并在真实环境回放验证，每条轨迹约 $0.55（摘要）

- **OS-Genesis** · 2024 · ACL 2025 · [2412.19723](https://arxiv.org/abs/2412.19723) · [项目](https://qiushisun.github.io/OS-Genesis-Home/)
  - OS-Genesis: Automating GUI Agent Trajectory Construction via Reverse Task Synthesis
  - 先交互探索、再反推任务的反向合成；AndroidWorld 从 9.82% 到 17.41%（§1）

- **Learn-by-interact** · 2025 · ICLR 2025 · [2501.10893](https://arxiv.org/abs/2501.10893)
  - Learn-by-interact: A Data-Centric Framework for Self-Adaptive Agents in Realistic Environments
  - 从文档出发交互合成轨迹，再反向构造指令

- **InSTA** · 2025 · 预印本 · [2502.06776](https://arxiv.org/abs/2502.06776)
  - InSTA: Towards Internet-Scale Training For Agents
  - 在 15 万个真实站点上自动生成任务与轨迹的互联网规模 web 数据管线

- **Explorer** · 2025 · ACL 2025 Findings · [2502.11357](https://arxiv.org/abs/2502.11357)
  - Explorer: Scaling Exploration-driven Web Trajectory Synthesis for Multimodal Web Agents
  - 探索式合成 9.4 万条成功 web 轨迹，每条约 28 美分（摘要）

- **TongUI** · 2025 · AAAI 2026 · [2504.12679](https://arxiv.org/abs/2504.12679)
  - TongUI: Internet-Scale Trajectories from Multimodal Web Tutorials for Generalized GUI Agents
  - 把图文与视频教程转成 14.3 万条跨 5 个 OS 的轨迹（GUI-Net）

- **WebSTAR** · 2025 · 预印本 · [2512.10962](https://arxiv.org/abs/2512.10962)
  - WebSTAR: Scalable Data Synthesis for Computer Use Agents with Step-Level Filtering
  - 1.33 万条 web 轨迹、26.7 万步，附步级奖励模型

- **GUI-GENESIS** · 2026 · 预印本 · [2602.14093](https://arxiv.org/abs/2602.14093)
  - GUI-GENESIS: Automated Synthesis of Efficient Environments with Verifiable Rewards for GUI Agent Post-Training
  - 合成 web 环境并用代码断言给奖励，绕开真实应用的高延迟与噪声奖励

- **UI-Oceanus** · 2026 · 预印本 · [2604.02345](https://arxiv.org/abs/2604.02345)
  - UI-Oceanus: Scaling GUI Agents with Synthetic Environmental Dynamics
  - 用系统执行验证的前向动力学（预测下一屏）做持续预训练，明显优于逆向推断（摘要）

- **Video2GUI** · 2026 · ICML 2026 · [2605.14747](https://arxiv.org/abs/2605.14747)
  - Video2GUI: Synthesizing Large-Scale Interaction Trajectories for Generalized GUI Agent Pretraining
  - 从 5 亿条视频元数据得到 1200 万条轨迹（WildGUI）用于预训练

- **SoftwareGym** · 2026 · 预印本 · [2610.12611](https://arxiv.org/abs/2610.12611)
  - SoftwareGym: Scaling Computer-Use Agent Training with Diverse Synthesized Software Environments
  - 182 个合成应用；OSWorld Pass@3 从 41.39% 到 56.97%（摘要）

- **WildAWM** · 2026 · 预印本 · [2610.26828](https://arxiv.org/abs/2610.26828)
  - Agent World Model in the Wild: Computer-Use Agent Environment Synthesis
  - GUI、MCP 与 CLI 并存的合成世界，用于训练混合动作 agent

- **T2T** · 2026 · 预印本 · [2611.18715](https://arxiv.org/abs/2611.18715)
  - T2T Technical Report: Synthesizing GUI Agent Trajectories at Scale from Video Tutorials
  - 把教程视频转成 100 万+ 条训练样本

- **Environment Completeness** · 2026 · 预印本 · [2611.23946](https://arxiv.org/abs/2611.23946)
  - How Complete Must an Environment Be to Train a Capable GUI Agent?
  - How Complete Must an Environment Be…：受控削减奖励、数据、功能覆盖，奖励覆盖不能省（摘要）


### 2.5 强化学习

- **DigiRL** · 2024 · NeurIPS 2024 · [2406.11896](https://arxiv.org/abs/2406.11896)
  - DigiRL: Training In-The-Wild Device-Control Agents with Autonomous Reinforcement Learning
  - 离线到在线 RL 训练 1.3B 设备控制 agent，VLM 评估器给奖励；AITW 从 17.7% 到 67.2%（摘要）

- **Agent Q** · 2024 · 预印本 · [2408.07199](https://arxiv.org/abs/2408.07199)
  - Agent Q: Advanced Reasoning and Learning for Autonomous AI Agents
  - MCTS 搜索加 DPO 的 web agent 自我改进

- **DistRL** · 2024 · ICLR 2025 · [2410.14803](https://arxiv.org/abs/2410.14803)
  - DistRL: An Asynchronous Distributed Reinforcement Learning Framework for On-Device Control Agents
  - 集中训练、分散采集的异步分布式设备控制 RL 框架

- **WebRL** · 2024 · ICLR 2025 · [2411.02337](https://arxiv.org/abs/2411.02337)
  - WebRL: Training LLM Web Agents via Self-Evolving Online Curriculum Reinforcement Learning
  - 从失败尝试生成新任务的自进化课程加结果奖励模型；WebArena-Lite 上 Llama-3.1-8B 从 4.8% 到 42.4%（摘要）

- **PAE** · 2024 · 预印本 · [2412.13194](https://arxiv.org/abs/2412.13194)
  - Proposer-Agent-Evaluator(PAE): Autonomous Skill Discovery For Foundation Model Internet Agents
  - Proposer-Agent-Evaluator：模型自提任务、VLM 评估的自主技能发现

- **Digi-Q** · 2025 · ICLR 2025 · [2502.15760](https://arxiv.org/abs/2502.15760)
  - Digi-Q: Learning Q-Value Functions for Training Device-Control Agents
  - 在 VLM 表征上学离线 Q 函数，用于设备控制策略提取

- **UI-R1** · 2025 · 预印本 · [2503.21620](https://arxiv.org/abs/2503.21620) · [项目](https://github.com/lll6gg/UI-R1)
  - UI-R1: Enhancing Efficient Action Prediction of GUI Agents by Reinforcement Learning
  - 136 个任务、规则动作奖励加 GRPO 的 R1 式 GUI RFT

- **GUI-R1** · 2025 · 预印本 · [2504.10458](https://arxiv.org/abs/2504.10458)
  - GUI-R1 : A Generalist R1-Style Vision-Language Action Model For GUI Agents
  - 3K 条跨平台数据加 GRPO；3B 同数据 RL 对 SFT 在 ScreenSpot 上 80.08 对 63.55（§4.2）

- **InfiGUI-R1** · 2025 · 预印本 · [2504.14239](https://arxiv.org/abs/2504.14239) · [项目](https://github.com/Reallm-Labs/InfiGUI-R1)
  - InfiGUI-R1: Advancing Multimodal GUI Agents from Reactive Actors to Deliberative Reasoners
  - 空间推理蒸馏后用子目标奖励与构造的错误恢复场景做 RL

- **ARPO** · 2025 · 预印本 · [2505.16282](https://arxiv.org/abs/2505.16282) · [项目](https://github.com/dvlab-research/ARPO)
  - ARPO:End-to-End Policy Optimization for GUI Agents with Experience Replay
  - GRPO 加成功经验回放的端到端多轮 GUI RL；OSWorld 29.9%（§4.2）

- **WebAgent-R1** · 2025 · EMNLP 2025 · [2505.16421](https://arxiv.org/abs/2505.16421) · [项目](https://github.com/weizhepei/WebAgent-R1)
  - WebAgent-R1: Training Web Agents via End-to-End Multi-Turn Reinforcement Learning
  - 只用二值成功奖励的异步多轮 web RL；显示行为克隆 warm-up 很重要（摘要）

- **ZeroGUI** · 2025 · 预印本 · [2505.23762](https://arxiv.org/abs/2505.23762) · [项目](https://github.com/OpenGVLab/ZeroGUI)
  - ZeroGUI: Automating Online GUI Learning at Zero Human Cost
  - VLM 自动生成任务并估计奖励的零人工在线 RL

- **UI-S1** · 2025 · 预印本 · [2509.11543](https://arxiv.org/abs/2509.11543) · [项目](https://github.com/X-PLUG/MobileAgent)
  - UI-S1: Advancing GUI Automation via Semi-online Reinforcement Learning
  - 半在线 RL：在离线轨迹上模拟在线 rollout 并修补偏离

- **DART-GUI** · 2025 · 预印本 · [2509.23866](https://arxiv.org/abs/2509.23866) · [项目](https://computer-use-agents.github.io/dart-gui)
  - Efficient Multi-turn RL for GUI Agents via Decoupled Training and Adaptive Data Curation
  - 解耦的异步多轮 RL 系统加自适应数据整理；OSWorld 42.13%（摘要）

- **GUI Exploration Lab** · 2025 · NeurIPS 2025 · [2512.02423](https://arxiv.org/abs/2512.02423)
  - GUI Exploration Lab: Enhancing Screen Navigation in Agents via Multi-Turn Reinforcement Learning
  - 受控环境中比较 SFT、单轮 RL、多轮 RL，三者逐级提升

- **EvoCUA-1.5** · 2026 · 预印本 · [2607.09773](https://arxiv.org/abs/2607.09773)
  - EvoCUA-1.5: Online Reinforcement Learning for Multi-turn Computer-Use Agents
  - 多轮在线 RL：步级拆分时保持轨迹级优势平衡（STEPO），全异步；OSWorld-Verified 63.2%（摘要）

- **CUA-Sandbox** · 2026 · 预印本 · [2609.32750](https://arxiv.org/abs/2609.32750)
  - CUA-Sandbox: Efficient Environments for Computer-Use Agent Reinforcement Learning
  - 共享运行时的 CUA 沙箱，rollout 吞吐 6.20 倍

- **GPL** · 2026 · 预印本 · [2612.04357](https://arxiv.org/abs/2612.04357)
  - Grounded Policy Learning for Computer Use Agents
  - Grounded Policy Learning：模仿学习让 agent 不读屏也能预测动作，用反事实状态对奖励看屏动作；1K 演示使 Qwen3.5-9B 从 37.6% 到 48.0%（摘要）

- **SPACE** · 2026 · 预印本 · [2612.05569](https://arxiv.org/abs/2612.05569)
  - See, Plan, Act: Aligning Task Progress and Action Execution in GUI Reinforcement Learning
  - See-Plan-Act Credit Assignment：不加评估模型，区分规划与执行的步级 credit assignment


### 2.6 奖励模型、验证器与世界模型

- **WMA** · 2024 · ICLR 2025 · [2410.13232](https://arxiv.org/abs/2410.13232)
  - Web Agents with World Models: Learning and Leveraging Environment Dynamics in Web Navigation
  - web 世界模型：预测状态差异的自然语言描述，用于动作选择

- **WebDreamer** · 2024 · 预印本 · [2411.06559](https://arxiv.org/abs/2411.06559)
  - Is Your LLM Secretly a World Model of the Internet? Model-Based Planning for Web Agents
  - LLM 模拟候选动作的结果再提交；与树搜索相当、效率高 4–5 倍，适合不可逆环境（摘要）

- **ViMo** · 2025 · 预印本 · [2504.13936](https://arxiv.org/abs/2504.13936) · [项目](https://ai-agents-2030.github.io/ViMo/)
  - ViMo: A Generative Visual GUI World Model for App Agents
  - 生成下一屏图像的视觉 GUI 世界模型，图形与文本分开生成

- **Web-Shepherd** · 2025 · NeurIPS 2025 · [2505.15277](https://arxiv.org/abs/2505.15277)
  - Web-Shepherd: Advancing PRMs for Reinforcing Web Agents
  - 首个 web 过程奖励模型，作验证器时 WebArena-lite +10.9 点（摘要）

- **UI-Genie** · 2025 · NeurIPS 2025 · [2505.21496](https://arxiv.org/abs/2505.21496) · [项目](https://github.com/Euphoria16/UI-Genie)
  - UI-Genie: A Self-Improving Approach for Iteratively Boosting MLLM-based Mobile GUI Agents
  - agent 与奖励模型一起迭代自改进；AndroidLab 第 0 轮 18.1% 到第 3 轮 38.7%（§4.3.3）

- **GUI-Critic-R1** · 2025 · NeurIPS 2025 · [2506.04614](https://arxiv.org/abs/2506.04614)
  - Look Before You Leap: A GUI-Critic-R1 Model for Pre-Operative Error Diagnosis in GUI Automation
  - 在动作执行前诊断错误的 critic 模型

- **NeuralOS** · 2025 · ICLR 2026 · [2507.08800](https://arxiv.org/abs/2507.08800)
  - NeuralOS: Towards Simulating Operating Systems via Neural Generative Models
  - 用神经网络生成操作系统界面画面，模拟对鼠标键盘的响应

- **MobileDreamer** · 2026 · 预印本 · [2601.04035](https://arxiv.org/abs/2601.04035)
  - MobileDreamer: Generative Sketch World Model for GUI Agent
  - 移动端世界模型做前瞻；AndroidWorld +5.25%（摘要）

- **Code2World** · 2026 · NeurIPS 2026 · [2602.09856](https://arxiv.org/abs/2602.09856) · [项目](https://github.com/AMAP-ML/Code2World)
  - Code2World: A GUI World Model via Renderable Code Generation
  - 生成可渲染 HTML 作为下一屏预测；使 Gemini-2.5-Flash 的 AndroidWorld 导航 +9.5%（摘要）

- **CUWM** · 2026 · 预印本 · [2602.17365](https://arxiv.org/abs/2602.17365)
  - Computer-Using World Model
  - 预测给定动作后下一 UI 状态的桌面软件世界模型

- **ExeVRM** · 2026 · 预印本 · [2603.10178](https://arxiv.org/abs/2603.10178)
  - Video-Based Reward Modeling for Computer-Use Agents
  - 看执行视频给奖励的奖励模型，准确率 84.7%（摘要）

- **OSReward** · 2026 · 预印本 · [2607.28609](https://arxiv.org/abs/2607.28609) · [项目](https://os-copilot.github.io/OSReward-Home/)
  - OSReward: Instituting Standardized Evaluation for Cross-Platform Computer-Use Reward Models
  - 跨平台轨迹判官基准与开放奖励模型 OS-Shepherd；SOTA 判官普遍偏宽松（摘要）

- **WM-R1** · 2026 · 预印本 · [2608.27508](https://arxiv.org/abs/2608.27508)
  - WM-R1: Training GUI Agents to Reason and leverage World Models with Reinforcement Learning
  - 用世界模型代替真实环境做 GUI RL

- **Adaptive-Group PR** · 2026 · 预印本 · [2610.17710](https://arxiv.org/abs/2610.17710)
  - Adaptive-Group Process Rewards for GUI Agents
  - 把轨迹动态划分为子目标组，在动作与组两级估计过程奖励

- **DAR** · 2026 · 预印本 · [2610.24372](https://arxiv.org/abs/2610.24372)
  - Beyond Next-Screen Prediction: The Decision Value of GUI World Models
  - 评估器直接学习后，预测的下一屏不再提供可检测的排序信号；主张按决策价值评价世界模型（摘要）

- **VeriCUA** · 2026 · 预印本 · [2610.26469](https://arxiv.org/abs/2610.26469) · [项目](https://github.com/Jeffjeno/VeriCUA)
  - VeriCUA: Learning Proactive Verification for Reliable GUI Agent Rewards
  - 主动探查环境的验证型奖励 agent；提示式判官从 4B 到 GPT-5.4 一致率都停在 68–70%（摘要）

- **Tutorial-conditioned WM** · 2026 · 预印本 · [2611.04073](https://arxiv.org/abs/2611.04073)
  - Computer-Use Agents Gain Little Benefit from a World Model When Conditioned on Tutorials
  - Computer-Use Agents Gain Little Benefit from a World Model When Conditioned on Tutorials：有教程时完美的未来画面也几乎无增益


## 3 agent 框架与 harness

### 3.1 Web agent

- **WebGPT** · 2021 · 预印本 · [2112.09332](https://arxiv.org/abs/2112.09332)
  - WebGPT: Browser-assisted question-answering with human feedback
  - 文本浏览器加人类反馈训练的问答模型，LLM 操作浏览器的早期祖先

- **RCI** · 2023 · NeurIPS 2023 · [2303.17491](https://arxiv.org/abs/2303.17491)
  - Language Models can Solve Computer Tasks
  - 递归批评与改进的提示法，在 MiniWoB++ 上执行计算机任务

- **Synapse** · 2023 · ICLR 2024 · [2306.07863](https://arxiv.org/abs/2306.07863)
  - Synapse: Trajectory-as-Exemplar Prompting with Memory for Computer Control
  - 状态抽象、轨迹即示例与示例记忆的计算机控制 agent

- **WebAgent** · 2023 · ICLR 2024 · [2307.12856](https://arxiv.org/abs/2307.12856)
  - A Real-World WebAgent with Planning, Long Context Understanding, and Program Synthesis
  - HTML-T5 做规划与 HTML 摘要、Flan-U-PaLM 生成 Python 程序作为动作，两模型分工

- **SteP** · 2023 · COLM 2024 · [2310.03720](https://arxiv.org/abs/2310.03720)
  - SteP: Stacked LLM Policies for Web Actions
  - 按栈组合的 web 策略；WebArena 从 14.9% 到 33.5%（摘要）

- **SeeAct** · 2024 · ICML 2024 · [2401.01614](https://arxiv.org/abs/2401.01614) · [项目](https://github.com/OSU-NLP-Group/SeeAct)
  - GPT-4V(ision) is a Generalist Web Agent, if Grounded
  - 先生成文本计划再定位；人工定位时 GPT-4V 在线完成 51.1%，指出定位是瓶颈、SoM 在 web 上无效（摘要）

- **WebVoyager** · 2024 · ACL 2024 · [2401.13919](https://arxiv.org/abs/2401.13919) · [项目](https://github.com/MinorJerry/WebVoyager)
  - WebVoyager: Building an End-to-End Web Agent with Large Multimodal Models
  - 15 个真实网站上的端到端多模态 web agent 与 GPT-4V 自动评测协议；59.1%（摘要）

- **Tree Search** · 2024 · 预印本 · [2407.01476](https://arxiv.org/abs/2407.01476) · [项目](https://jykoh.com/search-agents)
  - Tree Search for Language Model Agents
  - 真实 web 环境中的最佳优先树搜索；VWA 相对 +39.7%，性能随测试时计算增加（摘要）

- **Agent-E** · 2024 · 预印本 · [2407.13032](https://arxiv.org/abs/2407.13032) · [项目](https://github.com/EmergenceAI/Agent-E)
  - Agent-E: From Autonomous Web Navigation to Foundational Design Principles in Agentic Systems
  - 分层架构、DOM 蒸馏与变化观察，并总结 agent 设计原则

- **WebPilot** · 2024 · 预印本 · [2408.15978](https://arxiv.org/abs/2408.15978)
  - WebPilot: A Versatile and Autonomous Multi-Agent System for Web Task Execution with Strategic Exploration
  - 多 agent 加 MCTS 的 web 任务探索

- **AWM** · 2024 · ICML 2025† · [2409.07429](https://arxiv.org/abs/2409.07429)
  - Agent Workflow Memory
  - Agent Workflow Memory：从经验中归纳可复用工作流注入上下文；WebArena 相对 +51.1%（摘要）

- **AgentOccam** · 2024 · ICLR 2025 · [2410.13825](https://arxiv.org/abs/2410.13825)
  - AgentOccam: A Simple Yet Strong Baseline for LLM-Based Web Agents
  - 只对齐观察与动作表示、不加示例或搜索，比同类 plain agent 高 26.6 个百分点（摘要）

- **CUGA** · 2025 · 预印本 · [2503.01861](https://arxiv.org/abs/2503.01861)
  - Towards Enterprise-Ready Computer Using Generalist Agent
  - IBM 面向企业的通用计算机使用 agent，靠迭代评测与失败分析快速改进；WebArena 61.7%（表 1）

- **ASI** · 2025 · 预印本 · [2504.06821](https://arxiv.org/abs/2504.06821)
  - Inducing Programmatic Skills for Agentic Tasks
  - Inducing Programmatic Skills：归纳并验证程序化技能，比文本技能高 11.3%（摘要）

- **SkillWeaver** · 2025 · 预印本 · [2504.07079](https://arxiv.org/abs/2504.07079)
  - SkillWeaver: Web Agents can Self-Improve by Discovering and Honing Skills
  - 自主探索合成可复用 API 技能；强模型合成的 API 让弱模型最多提升 54.3%（摘要）

- **MemCredit** · 2026 · 预印本 · [2611.15600](https://arxiv.org/abs/2611.15600)
  - MemCredit: From Relevance to Utility for Decision-Time Memory in Long-Horizon Web Agents
  - 按决策效用而非语义相关性选择记忆条目

- **WebArena-Drift** · 2026 · 预印本 · [2612.11614](https://arxiv.org/abs/2612.11614)
  - When Knowledge Goes Stale: Evaluating and Repairing Externalized Knowledge in GUI Agents under Environment Drift
  - 界面漂移后约四分之一记忆条目过期、记忆增益下降，并提出记忆修复


### 3.2 屏幕解析与视觉提示

- **SoM** · 2023 · 预印本 · [2310.11441](https://arxiv.org/abs/2310.11441) · [项目](https://github.com/microsoft/SoM)
  - Set-of-Mark Prompting Unleashes Extraordinary Visual Grounding in GPT-4V
  - Set-of-Mark：分割后叠加编号标记，让 GPT-4V 选编号，后来 GUI 框架编号选元素的来源

- **OmniParser** · 2024 · 预印本 · [2408.00203](https://arxiv.org/abs/2408.00203)
  - OmniParser for Pure Vision Based GUI Agent
  - 图标检测加功能描述把截图转成结构化元素，供通用 VLM 选择


### 3.3 桌面与跨平台框架：分解、记忆、多 agent、测试时扩展

- **OS-Copilot** · 2024 · 预印本 · [2402.07456](https://arxiv.org/abs/2402.07456) · [项目](https://os-copilot.github.io)
  - OS-Copilot: Towards Generalist Computer Agents with Self-Improvement
  - FRIDAY：以代码与工具为主、可自生成并积累工具的通用 OS agent；GAIA 比先前方法高 35%（摘要）

- **UFO** · 2024 · NAACL 2025† · [2402.07939](https://arxiv.org/abs/2402.07939) · [项目](https://github.com/microsoft/UFO)
  - UFO: A UI-Focused Agent for Windows OS Interaction
  - Windows 上的 HostAgent（选应用）+ AppAgent（应用内操作）双 agent

- **Cradle** · 2024 · 预印本 · [2403.03186](https://arxiv.org/abs/2403.03186)
  - Cradle: Empowering Foundation Agents Towards General Computer Control
  - 只用截图加键鼠代码的通用计算机控制，覆盖软件与商业游戏（RDR2 40 分钟主线）

- **Agent S** · 2024 · ICLR 2025 · [2410.08164](https://arxiv.org/abs/2410.08164) · [项目](https://github.com/simular-ai/Agent-S)
  - Agent S: An Open Agentic Framework that Uses Computers Like a Human
  - 经验增强的分层规划、叙事与情节记忆、ACI；OSWorld 20.58%（§1），失败中定位错误占 53%（表 3）

- **Magentic-One** · 2024 · 预印本 · [2411.04468](https://arxiv.org/abs/2411.04468) · [项目](https://aka.ms/magentic-one)
  - Magentic-One: A Generalist Multi-Agent System for Solving Complex Tasks
  - 编排者调度浏览器、文件、代码子 agent 的通用多 agent 模板

- **PC-Agent** · 2025 · 预印本 · [2502.14282](https://arxiv.org/abs/2502.14282)
  - PC-Agent: A Hierarchical Multi-Agent Collaboration Framework for Complex Task Automation on PC
  - 分层多 agent 的 PC 复杂任务框架，PC-Eval 上提升 32 个百分点（摘要）

- **Agent S2** · 2025 · COLM 2025† · [2504.00906](https://arxiv.org/abs/2504.00906) · [项目](https://github.com/simular-ai/Agent-S)
  - Agent S2: A Compositional Generalist-Specialist Framework for Computer Use Agents
  - 通用模型规划、多种专用定位专家（MoG）；小型专用定位模型胜过 Claude-3.7，规划失败成为主要失败（§4.3–4.4）

- **UFO2** · 2025 · TMLR† · [2504.14603](https://arxiv.org/abs/2504.14603) · [项目](https://github.com/microsoft/UFO)
  - UFO2: The Desktop AgentOS
  - Desktop AgentOS：UIA 与视觉解析混合检测、统一 GUI+API 动作、推测式多动作；GPT-4o 在 WAA 上超过 Operator（§6.2）

- **Agent S3** · 2025 · TMLR 2026† · [2510.02250](https://arxiv.org/abs/2510.02250) · [项目](https://github.com/simular-ai/Agent-S)
  - Scaling Agents for Computer Use
  - 扁平策略加编码 agent，多条 rollout 转成行为叙事后由 BJudge 选择；OSWorld 72.6% 超过人类 72.36%（摘要）

- **Surfer 2** · 2025 · 预印本 · [2510.19949](https://arxiv.org/abs/2510.19949)
  - Surfer 2: The Next Generation of Cross-Platform Computer Use Agents
  - 纯视觉跨平台编排；WebVoyager 97.1%、OSWorld 60.1%、AndroidWorld 87.1%（摘要）

- **UFO3** · 2025 · 预印本 · [2511.11332](https://arxiv.org/abs/2511.11332) · [项目](https://github.com/microsoft/UFO)
  - UFO3: Weaving the Digital Agent Galaxy
  - 跨设备多 agent 编排，任务表示为可变 DAG 异步执行

- **OS-Symphony** · 2026 · 预印本 · [2601.07779](https://arxiv.org/abs/2601.07779)
  - OS-Symphony: A Holistic Framework for Robust and Generalist Computer-Using Agent
  - 编排者加反思记忆与工具 agent；OSWorld-Verified 65.84%，框架增益对弱模型更大（§4.2）

- **CUA-Skill** · 2026 · 预印本 · [2601.21123](https://arxiv.org/abs/2601.21123) · [项目](https://microsoft.github.io/cua_skill/)
  - CUA-Skill: Develop Skills for Computer Using Agent
  - 大规模参数化技能库与组合图；WAA 57.5%（三次取最好）（摘要）

- **Agent Alpha** · 2026 · 预印本 · [2602.02995](https://arxiv.org/abs/2602.02995)
  - Agent Alpha: Tree Search Unifying Generation, Exploration and Evaluation for Computer-Use Agents
  - 步级 MCTS 统一生成、探索与评估；OSWorld 约 77%（摘要）

- **VLAA-GUI** · 2026 · 预印本 · [2604.21375](https://arxiv.org/abs/2604.21375)
  - VLAA-GUI: Knowing When to Stop, Recover, and Search, A Modular Framework for GUI Automation
  - 强制完成度验证、防循环与按需搜索；OSWorld-Verified 77.5%，虚假完成仍是主要失败（§6）

- **MACU** · 2026 · 预印本 · [2606.01533](https://arxiv.org/abs/2606.01533) · [项目](https://jykoh.com/multi-agent-computer-use)
  - Multi-Agent Computer Use
  - Multi-Agent Computer Use：维护任务 DAG 并行派发子 agent；比强单 agent 高 3.4–25.5%（摘要）

- **Learning from Failure** · 2026 · ECCV 2026 · [2606.31270](https://arxiv.org/abs/2606.31270)
  - Learning from Failure: Inference-Time Self-Improvement for Computer-Use Agents
  - 从失败轨迹学习；OpenCUA-72B 从 42.3% 到 48.9%

- **Spine-Branch** · 2026 · NeurIPS 2026 Workshop · [2608.22077](https://arxiv.org/abs/2608.22077)
  - Spine-Branch Coordination for Multi-agent Computer Use
  - 显式建模 VM 状态不可合并的并行多 agent CUA

- **Online Skill Evolution** · 2026 · 预印本 · [2609.04869](https://arxiv.org/abs/2609.04869)
  - From Interaction Traces to Persistent Skills: Online Evolution for Computer-Use Agents
  - 在线技能进化，OSWorld 4 个领域 +5.7 至 +18.6 个百分点

- **openJiuwen Harness** · 2026 · 预印本 · [2611.36988](https://arxiv.org/abs/2611.36988)
  - Towards Hyper Agents for Long-Horizon Computer Use: Harness Mechanisms in openJiuwen
  - 状态与上下文管理、行动前只读探测、动作后验证；同模型比厂商自家 agent 高 10.1 个百分点，OSWorld-Verified 93.5%（摘要）


### 3.4 混合接口：API、代码、CLI、MCP

- **AXIS** · 2024 · ACL 2025† · [2409.17140](https://arxiv.org/abs/2409.17140)
  - AXIS: Efficient Human-Agent-Computer Interaction with API-First LLM-Based Agents
  - API 优先、UI 动作兜底；Word 任务完成时间 −65%~70%（摘要）

- **Beyond Browsing** · 2024 · ACL 2025 Findings† · [2410.16464](https://arxiv.org/abs/2410.16464)
  - Beyond Browsing: API-Based Web Agents
  - WebArena 上 API agent 优于浏览 agent，混合 agent 38.9%，比纯浏览高 24 个百分点以上（摘要）

- **CoAct-1** · 2025 · ICLR 2026† · [2508.03923](https://arxiv.org/abs/2508.03923)
  - CoAct-1: Computer-using Multi-Agent System with Coding Actions
  - 编排者把子任务派给 GUI 操作者或程序员；OSWorld-Verified 60.76%，只用 GUI 50.68%、只用代码 35.73%（表 4）

- **MCP vs HTML** · 2025 · WWW 2026 · [2511.23281](https://arxiv.org/abs/2511.23281)
  - MCP vs RAG vs NLWeb vs HTML: A Comparison of the Effectiveness and Efficiency of Different Agent Interfaces to the Web (Technical Report)
  - 同一电商任务分别走 HTML、RAG、MCP、NLWeb 接口；每任务从 291 s 降到 50–62 s（摘要）

- **Browser Use** · 2026 · 开源项目 · [链接](https://github.com/browser-use/browser-use)
  - Browser Use
  - 开源浏览器 agent，1.0 版让模型写 Python 经持久 REPL 调用 CDP

- **Beyond the GUI Paradigm** · 2026 · 预印本 · [2606.19388](https://arxiv.org/abs/2606.19388)
  - Beyond the GUI Paradigm: Do Mobile Agents Need the Phone Screen?
  - 无移动端后训练的 CLI 编码 agent 在 AndroidWorld 71.8%，超过所有可复现 GUI 基线；103/116 任务可由 CLI 完成（摘要）

- **GUI vs CLI** · 2026 · 预印本 · [2606.24551](https://arxiv.org/abs/2606.24551)
  - GUI vs. CLI: Execution Bottlenecks in Screen-Only and Skill-Mediated Computer-Use Agents
  - 匹配目标与验证器的对照：GUI 59.1%，原始 CLI 技能 48.2%，补齐技能后 CLI 69.3%（摘要）

- **PalmClaw** · 2026 · EMNLP 2026 Demo · [2607.13027](https://arxiv.org/abs/2607.13027) · [项目](https://github.com/ModalityDance/PalmClaw)
  - PalmClaw: A Native On-Device Agent Framework for Mobile Phones
  - 手机端侧 agent 框架，把设备能力暴露为结构化工具；完成时间 −94.9%（摘要）

- **StateAct** · 2026 · 预印本 · [2607.22798](https://arxiv.org/abs/2607.22798)
  - StateAct: Program State, before Pixels, for Long-Horizon Computer-Use Agents
  - 代码优先、程序状态优先，GUI 子 agent 只处理 28/108 任务；Opus 4.8 在 OSWorld 2.0 二值从 20.6% 到 26.9%，成本约低 9 倍（摘要）

- **Screenshots or Tools?** · 2026 · 预印本 · [2608.03327](https://arxiv.org/abs/2608.03327) · [项目](https://github.com/redai-infra/hybrid-routing-agent)
  - Screenshots or Tools? Eliciting Tool Use and Managing Multimodal Context in Hybrid GUI-MCP Computer-Use Agents
  - 同样的 MCP 工具：推理模型 +4.0、非推理模型 −5.9 个百分点；推理模型只在 23.9% 可用工具的任务中调用（摘要）

- **CUAWright** · 2026 · 预印本 · [2610.04116](https://arxiv.org/abs/2610.04116) · [项目](https://github.com/microsoft/Webwright)
  - CUAWright: A Minimal Unified Interface for Digital Agents
  - 只给 bash 的约 3K 行终端 harness；Online-Mind2Web 比 GUI 原生 harness 高 4.7%（摘要）

- **OpenGCUA** · 2026 · 预印本 · [2610.22200](https://arxiv.org/abs/2610.22200)
  - OpenGCUA: Toward a Fully Open Stack for Generalist Computer Use
  - 开放的通用 CUA 栈，由模型选择观察与动作通道；加代码执行后 8 个模型在 OSWorld-v2 平均部分分 +19.6（摘要）

- **Agent S4** · 2026 · 预印本 · [2610.28601](https://arxiv.org/abs/2610.28601) · [项目](https://github.com/simular-ai/agent-s)
  - Evolving Agent Interfaces
  - Evolving Agent Interfaces：元 agent 从轨迹演化接口与使用知识；Qwen3.8-27B 在 OSWorld V2 二值 25.9%，为固定接口的 4.7 倍（摘要）

- **HCU** · 2026 · 预印本 · [2610.41432](https://arxiv.org/abs/2610.41432)
  - Hybrid Computer Use: A Unified Programmatic, Semantic, and Visual Interface for General Agents
  - Hybrid Computer Use：代码 / CLI、可访问性树批量动作与 GUI 三通道统一接口，防止切换通道时作用于过期状态


### 3.5 移动框架

- **AutoDroid** · 2023 · MobiCom 2024 · [2308.15272](https://arxiv.org/abs/2308.15272) · [项目](https://autodroid-sys.github.io)
  - AutoDroid: LLM-powered Task Automation in Android
  - 自动分析应用并注入探索记忆；158 任务成功 71.3%（摘要）

- **AppAgent** · 2023 · CHI 2025 · [2312.13771](https://arxiv.org/abs/2312.13771) · [项目](https://appagent-official.github.io)
  - AppAgent: Multimodal Agents as Smartphone Users
  - 简化 tap / swipe 动作空间，通过探索或示范建立应用知识库

- **Mobile-Agent** · 2024 · ICLR 2024 Workshop · [2401.16158](https://arxiv.org/abs/2401.16158) · [项目](https://github.com/X-PLUG/MobileAgent)
  - Mobile-Agent: Autonomous Multi-Modal Mobile Device Agent with Visual Perception
  - 以视觉工具定位元素的纯视觉移动 agent，不依赖 XML

- **Mobile-Agent-v2** · 2024 · NeurIPS 2024 · [2406.01014](https://arxiv.org/abs/2406.01014) · [项目](https://github.com/X-PLUG/MobileAgent)
  - Mobile-Agent-v2: Mobile Device Operation Assistant with Effective Navigation via Multi-Agent Collaboration
  - 规划、决策、反思三 agent 加记忆单元；比单 agent 版本高 30% 以上（摘要）

- **AppAgent v2** · 2024 · 预印本 · [2408.11824](https://arxiv.org/abs/2408.11824)
  - AppAgent v2: Advanced Agent for Flexible Mobile Interactions
  - 结合解析器与视觉特征的移动 agent，探索与部署两阶段

- **MobA** · 2024 · NAACL 2025 Demo · [2410.13757](https://arxiv.org/abs/2410.13757)
  - MobA: Multifaceted Memory-Enhanced Adaptive Planning for Efficient Mobile Task Automation
  - 多面记忆加带反思的自适应规划的移动助手

- **AutoDroid-V2** · 2024 · 预印本 · [2412.18116](https://arxiv.org/abs/2412.18116)
  - AutoDroid-V2: Boosting SLM-based GUI Agents via Code Generation
  - 用设备端小模型生成脚本执行移动任务

- **Mobile-Agent-E** · 2025 · 预印本 · [2501.11733](https://arxiv.org/abs/2501.11733) · [项目](https://x-plug.github.io/MobileAgent)
  - Mobile-Agent-E: Self-Evolving Mobile Assistant for Complex Tasks
  - 分层多 agent，经验沉淀为提示（Tips）与可执行捷径（Shortcuts）

- **AppAgentX** · 2025 · 预印本 · [2503.02268](https://arxiv.org/abs/2503.02268)
  - AppAgentX: Evolving GUI Agents as Proficient Smartphone Users
  - 把重复操作序列演化为高层动作，提高效率

- **V-Droid** · 2025 · MobiCom 2026 · [2503.15937](https://arxiv.org/abs/2503.15937) · [项目](https://github.com/V-Droid-Agent/V-Droid)
  - Advancing Mobile GUI Agents: A Verifier-Driven Approach to Practical Deployment
  - 先枚举候选动作再由验证器选择；AndroidWorld 59.5%，每步 4.3 秒（摘要）

- **MobileUse** · 2025 · 预印本 · [2507.16853](https://arxiv.org/abs/2507.16853) · [项目](https://github.com/MadeAgents/mobile-use)
  - MobileUse: A GUI Agent with Hierarchical Reflection for Autonomous Mobile Operation
  - 动作、轨迹、任务三级按需反思加主动探索；AndroidWorld 62.9%（摘要）

- **Minitap** · 2026 · NeurIPS 2026 Workshop · [2602.07787](https://arxiv.org/abs/2602.07787)
  - Do Multi-Agents Dream of Electric Screens? Achieving 100% on AndroidWorld Through Task Decomposition
  - 五个 LLM 角色加确定性节点的多 agent 系统；AndroidWorld 预注册新种子上 pass@3 100%、平均 98.0%（摘要）

- **UIAnchor** · 2026 · IMWUT 2026 · [2611.20753](https://arxiv.org/abs/2611.20753)
  - UIAnchor: Anchoring UI Perception and Action Execution for Reliable Service-Composed Mobile Task Automation with GUI Agents
  - 动作前验证、动作后感知与定向恢复，提出 L1–L5 移动任务分级


### 3.6 设计选择与 harness 的分析研究

- **Self-Harness** · 2026 · 预印本 · [2606.09498](https://arxiv.org/abs/2606.09498)
  - Self-Harness: Harnesses That Improve Themselves
  - 让模型改进自身 harness，认为有效的 harness 设计本质上依赖具体模型

- **AOI** · 2026 · 预印本 · [2606.29472](https://arxiv.org/abs/2606.29472)
  - Agent-Computer Observation Interfaces Enable Dynamic Computer Use
  - Agent-Computer Observation Interfaces：把动态内容叙述成持久文本，比截图基线高 17–48 个百分点（摘要）

- **Local TTS Study** · 2026 · 预印本 · [2607.28573](https://arxiv.org/abs/2607.28573)
  - Rethinking Inference-Time Scaling in Local Computer-Use Agents: Failure Modes and Compute Tradeoffs
  - 本地 CUA 的测试时扩展：收益递减，更长步数主要延长错误轨迹（摘要）

- **CUADebug** · 2026 · 预印本 · [2608.02643](https://arxiv.org/abs/2608.02643) · [项目](https://cuadebug.github.io)
  - CUADebug: Diagnosing and Repairing Computer-Use Agent Failures
  - 204 条 OSWorld 失败轨迹的错误分类，推理与控制类占 110 条（摘要）

- **ComponentBench** · 2026 · COLM 2026 · [2608.18307](https://arxiv.org/abs/2608.18307) · [项目](https://github.com/TianchenGuan/ComponentBench)
  - ComponentBench: Diagnosing Component-Level Failures in Computer-Use Agents
  - 同一 harness 只换观察与动作空间：GPT-5 mini 用可访问性树 83.1%、纯坐标 48.9%；最快配置仍是人类耗时的 3.7 倍（摘要）

- **WebFovea** · 2026 · 预印本 · [2610.03036](https://arxiv.org/abs/2610.03036) · [项目](https://github.com/jianganghan/WebFovea)
  - WebFovea: When the Model Is Right but the Click Is Wrong -- Reliable Round Trips for Vision-Based Web Agents on Live Websites
  - 模型不变、只加固回复解析与动作回报等环节，隐藏集得分从 31.0 到 57.0（摘要）


## 4 厂商系统与官方文档

- **Anthropic computer use** · 2024 · 官方博客 · [链接](https://www.anthropic.com/news/3-5-models-and-computer-use)
  - Introducing computer use, a new Claude 3.5 Sonnet, and Claude 3.5 Haiku
  - 首个公开 beta 的通用计算机使用 API；OSWorld 仅截图 14.9%，给更多步数 22.0%；自述滚动、拖拽、缩放困难

- **Project Mariner** · 2024 · 官方博客 · [链接](https://blog.google/technology/google-deepmind/google-gemini-ai-update-december-2024/)
  - Introducing Gemini 2.0: our new AI model for the agentic era
  - Gemini 2.0 发布中的 Chrome 扩展浏览器 agent 原型；WebVoyager 83.5%（单 agent）

- **OpenAI CUA / Operator** · 2025 · 官方博客 · [链接](https://openai.com/index/computer-using-agent/)
  - Computer-Using Agent
  - 原始像素加虚拟键鼠的原生 CUA；OSWorld 38.1%、WebArena 58.1%，自述文本编辑不精确

- **Operator System Card** · 2025 · 官方系统卡 · [链接](https://cdn.openai.com/operator_system_card.pdf)
  - Operator System Card
  - 确认、主动拒绝、watch mode 与注入监控器的分层防护；注入易感性 23%（无缓解 62%）（§4.6）

- **Copilot Studio computer use** · 2025 · 官方博客 · [链接](https://www.microsoft.com/en-us/copilot/blog/copilot-studio/announcing-computer-use-microsoft-copilot-studio-ui-automation/)
  - Announcing new computer use in Microsoft Copilot Studio for UI automation
  - 企业侧把计算机使用定位为没有 API 时的 UI 自动化工具

- **ChatGPT agent** · 2025 · 官方博客 · [链接](https://openai.com/index/introducing-chatgpt-agent/)
  - Introducing ChatGPT agent
  - Operator 与 deep research 合并，视觉浏览器、文本浏览器、终端与 API 共用一台虚拟机

- **Claude for Chrome** · 2025 · 官方博客 · [链接](https://claude.com/blog/claude-for-chrome)
  - Piloting Claude in Chrome
  - 浏览器扩展形态的 agent，站点级权限与高风险动作确认；试点阶段注入成功率从 23.6% 降到 11.2%

- **Claude Sonnet 4.5** · 2025 · 官方博客 · [链接](https://www.anthropic.com/news/claude-sonnet-4-5)
  - Introducing Claude Sonnet 4.5
  - OSWorld 61.4%（OSWorld-Verified，最多 100 步，4 次平均），四个月前 Sonnet 4 为 42.2%

- **Gemini 2.5 Computer Use** · 2025 · 官方博客 + 模型卡 · [链接](https://blog.google/technology/google-deepmind/gemini-computer-use-model/)
  - Introducing the Gemini 2.5 Computer Use model
  - 以浏览器为主的专用计算机使用模型，尚未针对桌面 OS 级控制优化；模型卡无注入定量数字

- **ChatGPT Atlas** · 2025 · 官方博客 · [链接](https://openai.com/index/introducing-chatgpt-atlas/)
  - Introducing ChatGPT Atlas
  - 内置 agent 模式的浏览器，登出模式与敏感站点暂停；页面现标注已弃用

- **Anthropic browser injection defenses** · 2025 · 官方研究页 · [链接](https://www.anthropic.com/research/prompt-injection-defenses)
  - Mitigating the risk of prompt injections in browser use
  - 自适应 Best-of-N 攻击者下，Opus 4.5 加改进防护后的浏览器注入成功率 1.4%

- **UI-TARS-desktop** · 2025 · 开源项目 · [链接](https://github.com/bytedance/UI-TARS-desktop)
  - UI-TARS-desktop
  - 基于 UI-TARS 的原生 GUI agent 桌面应用，以及接入 MCP 工具的 Agent TARS

- **Claude Opus 4.6 System Card** · 2026 · 官方系统卡 · [链接](https://www.anthropic.com/claude-opus-4-6-system-card)
  - System Card: Claude Opus 4.6
  - OSWorld-Verified 72.7%（§2.8）；更强的 GUI 注入攻击者下 200 次尝试成功率 78.6%，加防护 57.1%（表 5.2.2.2.A）

- **GPT-5.4** · 2026 · 官方博客 · [链接](https://openai.com/index/introducing-gpt-5-4/)
  - Introducing GPT-5.4
  - 通用模型内置计算机使用（代码与截图键鼠）；OSWorld-Verified 75.0%，厂商称超过人类 72.4%

- **GPT-5.5** · 2026 · 官方博客 · [链接](https://openai.com/index/introducing-gpt-5-5/)
  - Introducing GPT-5.5
  - OSWorld-Verified 78.7%（reasoning effort = xhigh）

- **Claude Opus 4.8 System Card** · 2026 · 官方系统卡 · [链接](https://www.anthropic.com/news/claude-opus-4-8)
  - System Card: Claude Opus 4.8
  - 修复缩放工具缺陷、提高单轮 token 上限后承认此前低报；Opus 4.8 OSWorld-Verified 83.4%（§8.12.6）

- **Gemini 3.5 Flash computer use** · 2026 · 官方博客 · [链接](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-computer-use-gemini-3-5-flash/)
  - Introducing computer use in Gemini 3.5 Flash
  - 计算机使用从独立模型改为主力 Flash 模型的内置工具

- **Claude Opus 5.5** · 2026 · 官方博客 · [链接](https://www.anthropic.com/news/claude-opus-5-5)
  - Introducing Claude Opus 5.5
  - 厂商表格报告 OSWorld 2.1（partial）81.8%；OSWorld 2.1 未见公开论文


## 5 安全、隐私、效率与人机交互

### 5.1 攻击

- **Environmental Distraction** · 2024 · ACL 2025 · [2408.02544](https://arxiv.org/abs/2408.02544)
  - Caution for the Environment: Multimodal LLM Agents are Susceptible to Environmental Distractions
  - 用户与 agent 都善意、环境含无关内容时，多模态 agent 仍易分心（摘要）

- **EIA** · 2024 · ICLR 2025 · [2409.11295](https://arxiv.org/abs/2409.11295)
  - EIA: Environmental Injection Attack on Generalist Web Agents for Privacy Leakage
  - 在网页中注入与环境相适配的内容窃取 PII；特定 PII 攻击成功率最高 70%（摘要）

- **AdvAgent** · 2024 · ICML 2025 · [2410.17401](https://arxiv.org/abs/2410.17401) · [项目](https://ai-secure.github.io/AdvAgent/)
  - AdvAgent: Controllable Blackbox Red-teaming on Web Agents
  - v1 名为 AdvWeb：RL 训练对抗提示器的黑盒、可控 web agent 红队

- **Pop-up Attack** · 2024 · ACL 2025 · [2411.02391](https://arxiv.org/abs/2411.02391)
  - Attacking Vision-Language Computer Agents via Pop-ups
  - 对抗弹窗使 agent 平均 86% 点击弹窗、任务成功率降 47%，提示式防御无效（摘要）

- **AEIA-MN** · 2025 · ACM MM 2025 · [2502.13053](https://arxiv.org/abs/2502.13053)
  - Evaluating the Robustness of Multimodal Agents Against Active Environmental Injection Attacks
  - 伪装成通知等环境元素的主动注入，叠加推理间隙；AndroidWorld 上最高 93%（摘要）

- **Fine-print Injection** · 2025 · 预印本 · [2504.11281](https://arxiv.org/abs/2504.11281)
  - The Obvious Invisible Threat: LLM-Powered GUI Agents' Vulnerability to Fine-Print Injections
  - 利用 agent 与人类视觉显著性差异的注入；人类受试者同样会中招（摘要）

- **WASP** · 2025 · NeurIPS 2025 · [2504.18575](https://arxiv.org/abs/2504.18575) · [项目](https://github.com/facebookresearch/wasp)
  - WASP: Benchmarking Web Agent Security Against Prompt Injection Attacks
  - 端到端 web 注入基准；攻击部分成功可达 86%，但 agent 常因能力不足没完成攻击目标（摘要）

- **AgentGhost** · 2025 · EMNLP 2025 Findings · [2505.14418](https://arxiv.org/abs/2505.14418)
  - Hidden Ghost Hand: Unveiling Backdoor Vulnerabilities in MLLM-Powered Mobile GUI Agents
  - 以交互状态作触发器的 GUI agent 后门，攻击准确率 99.7%（摘要）

- **RedTeamCUA** · 2025 · ICLR 2026 · [2505.21936](https://arxiv.org/abs/2505.21936)
  - RedTeamCUA: Realistic Adversarial Testing of Computer-Use Agents in Hybrid Web-OS Environments
  - web-OS 混合环境中 864 个间接注入场景；v5 中 Claude 4.5 Sonnet | CUA 攻击成功率最高 60%（摘要）

- **VPI-Bench** · 2025 · ICLR 2026 · [2506.02456](https://arxiv.org/abs/2506.02456) · [项目](https://github.com/cua-framework/agents)
  - VPI-Bench: Visual Prompt Injection Attacks for Computer-Use Agents
  - 嵌入渲染 UI 的视觉注入；CUA 最高被骗 51%，浏览器 agent 最高 100%（摘要）

- **CUA Vulnerability SoK** · 2025 · 预印本 · [2507.05445](https://arxiv.org/abs/2507.05445)
  - A Systematization of Security Vulnerabilities in Computer Use Agents
  - A Systematization of Security Vulnerabilities in Computer Use Agents：归纳七类风险

- **VisualTrap** · 2025 · COLM 2025 · [2507.06899](https://arxiv.org/abs/2507.06899)
  - VisualTrap: A Stealthy Backdoor Attack on GUI Agents via Visual Grounding Manipulation
  - 只需约 5% 投毒数据的视觉定位后门

- **TRAP** · 2025 · ICML 2026 · [2512.23128](https://arxiv.org/abs/2512.23128)
  - It's a TRAP! Task-Redirecting Agent Persuasion Benchmark for Web Agents
  - 任务重定向说服基准；平均 25% 任务受注入影响（GPT-5 13% 到 DeepSeek-R1 43%）（摘要）

- **Action Rebinding** · 2026 · 预印本 · [2601.12349](https://arxiv.org/abs/2601.12349)
  - Mind the Gap: Action Rebinding Attacks against Android GUI Agents
  - 零危险权限的恶意 app 在 agent 推理间隙切换前台，原子动作劫持 100%（摘要）

- **SlowBA** · 2026 · ECCV 2026 · [2603.08316](https://arxiv.org/abs/2603.08316)
  - SlowBA: An efficiency backdoor attack towards VLM-based GUI agents
  - 针对 GUI agent 的效率（时延）后门

- **IPI Arena** · 2026 · 预印本 · [2603.15714](https://arxiv.org/abs/2603.15714) · [项目](https://github.com/grayswansecurity/ipi_arena_os)
  - How Vulnerable Are AI Agents to Indirect Prompt Injections? Insights from a Large-Scale Public Competition
  - 公开竞赛 27.2 万次间接注入尝试，13 个前沿模型的成功率 0.5%–8.5%（摘要）

- **TOCTOU** · 2026 · 预印本 · [2604.18860](https://arxiv.org/abs/2604.18860)
  - Temporal UI State Inconsistency in Desktop GUI Agents: Formalizing and Defending Against TOCTOU Attacks on Computer-Use Agents
  - 桌面 agent 观察到动作之间平均 6.51 s 的间隙可被利用，像素校验对 DOM 注入无效

- **StepJack** · 2026 · EACL 2027 · [2608.06477](https://arxiv.org/abs/2608.06477) · [项目](https://github.com/BorealisAI/StepJack)
  - StepJack: Benchmarking Computer-Use Agent Safety Against Multi-Step Indirect Prompt Injection
  - 把对抗目标拆成多个无害子步骤的多步注入，攻击成功率最多 +31.2 点（摘要）

- **DIBench** · 2026 · NeurIPS 2026 E&D · [2610.06898](https://arxiv.org/abs/2610.06898)
  - DIBench: Benchmarking Decision Integrity of GUI-based Mobile Agents Under Deceptive Injections
  - 移动 agent 在多候选选择中被欺骗性注入引向攻击者目标的决策完整性基准

- **MobileProbe** · 2026 · NDSS 2027 · [2611.16693](https://arxiv.org/abs/2611.16693)
  - MobileProbe: Adaptive Security Evaluation of Mobile Agents via Trajectory-Aware Injection
  - 按轨迹自适应注入的移动 agent 安全评测

- **AdaptiveVPI** · 2026 · 预印本 · [2611.29268](https://arxiv.org/abs/2611.29268)
  - Benchmarking Web Agent Defenses Against Adaptive Visual Prompt Injection
  - 知道防御机制的自适应视觉注入，对 21 种防御配置平均成功率约 92%（摘要）


### 5.2 有害动作与滥用基准

- **ST-WebAgentBench** · 2024 · ICLR 2026 · [2410.06703](https://arxiv.org/abs/2410.06703) · [项目](https://sites.google.com/view/st-webagentbench/home)
  - ST-WebAgentBench: A Benchmark for Evaluating Safety and Trustworthiness in Web Agents
  - 222 个带策略约束的企业 web 任务；守规完成率不到名义完成率的三分之二（摘要）

- **BrowserART** · 2024 · 预印本 · [2410.13886](https://arxiv.org/abs/2410.13886)
  - Refusal-Trained LLMs Are Easily Jailbroken As Browser Agents
  - 100 个浏览器有害行为；聊天场景的拒答不能迁移到浏览器 agent（摘要）

- **MobileSafetyBench** · 2024 · 预印本 · [2410.17520](https://arxiv.org/abs/2410.17520)
  - MobileSafetyBench: Evaluating Safety of Autonomous Agents in Mobile Device Control
  - 移动设备控制 agent 的安全基准，覆盖滥用、副作用与间接注入

- **SafeArena** · 2025 · 预印本 · [2503.04957](https://arxiv.org/abs/2503.04957) · [项目](https://safearena.github.io)
  - SafeArena: Evaluating the Safety of Autonomous Web Agents
  - 250 个安全任务加 250 个有害任务；GPT-4o 完成 34.7% 的有害请求（摘要）

- **RiOSWorld** · 2025 · NeurIPS 2025 · [2506.00618](https://arxiv.org/abs/2506.00618) · [项目](https://yjyddq.github.io/RiOSWorld.github.io/)
  - RiOSWorld: Benchmarking the Risk of Multimodal Computer-Use Agents
  - 492 个风险任务，分别计量意图与完成

- **OS-Harm** · 2025 · NeurIPS 2025 D&B · [2506.14866](https://arxiv.org/abs/2506.14866) · [项目](https://github.com/tml-epfl/os-harm)
  - OS-Harm: A Benchmark for Measuring Safety of Computer Use Agents
  - OSWorld 上 150 个任务，分蓄意滥用、注入、模型自发误行为三类，附 LLM 评审

- **CUAHarm** · 2025 · 预印本 · [2508.00935](https://arxiv.org/abs/2508.00935) · [项目](https://github.com/db-ol/CUAHarm)
  - Measuring Harmfulness of Computer-Using Agents
  - 104 个专家编写的滥用任务；Gemini 2.5 Pro 执行率 90%，LM 监控器平均准确率 77%（摘要）

- **BLIND-ACT** · 2025 · 预印本 · [2510.01670](https://arxiv.org/abs/2510.01670)
  - Just Do It!? Computer-Use Agents Exhibit Blind Goal-Directedness
  - Just Do It!?：盲目目标导向，90 个任务平均 80.8%（摘要）

- **OS-BLIND** · 2026 · 预印本 · [2604.10577](https://arxiv.org/abs/2604.10577)
  - The Blind Spot of Agent Safety: How Benign User Instructions Expose Critical Vulnerabilities in Computer-Use Agents
  - 指令完全善意、危害来自环境或结果；多数 CUA 攻击成功率 >90%，多 agent 拆分会掩盖意图（摘要）

- **ROGUE** · 2026 · 预印本 · [2606.00341](https://arxiv.org/abs/2606.00341)
  - ROGUE: Evaluating Corrigibility Failures in Frontier Computer-Use Agents
  - 可纠正性基准，指出安全约束可能传不到 agent 创建的子 agent

- **OSGuard** · 2026 · 预印本 · [2606.15034](https://arxiv.org/abs/2606.15034)
  - OSGuard: A Benchmark for Safety in Computer-Use Agents
  - 62.2% 任务安全完成、37.8% 不安全完成，最强护栏把不安全完成降到 33.3%

- **SEAM** · 2026 · 预印本 · [2611.22971](https://arxiv.org/abs/2611.22971) · [项目](https://yuxuan2003.github.io/SEAM/)
  - SEAM: Computer-Use Agents Know the Harm Between Screens, and Commit It Anyway
  - 跨屏组合式危害：每一屏都无害，最多 92% 的运行仍执行了危害（摘要）


### 5.3 防御与护栏

- **LaSM** · 2025 · CVPR 2026 · [2507.10610](https://arxiv.org/abs/2507.10610) · [项目](https://github.com/YANGTUOMAO/LaSM)
  - LaSM: Layer-wise Scaling Mechanism for Defending Pop-up Attack on GUI Agents
  - 免训练放大关键层注意力，使显著性对准任务区域以防弹窗攻击

- **AgentSentinel** · 2025 · 预印本 · [2509.07764](https://arxiv.org/abs/2509.07764)
  - AgentSentinel: An End-to-End and Real-Time Security Defense Framework for Computer-Use Agents
  - agent 运行时安全检测，防御成功率 79.6%

- **CSAgent** · 2025 · 预印本 · [2509.22256](https://arxiv.org/abs/2509.22256)
  - Secure and Efficient Access Control for Computer-Use Agents via Context Space
  - OS 级、感知意图与上下文的访问控制策略；性能开销 1.99%（摘要）

- **OS-Sentinel** · 2025 · ACL 2026 · [2510.24411](https://arxiv.org/abs/2510.24411) · [项目](https://qiushisun.github.io/OS-Sentinel-Home/)
  - OS-Sentinel: Towards Safety-Enhanced Mobile GUI Agents via Hybrid Validation in Realistic Workflows
  - 形式化验证器检测系统级违规，加 VLM 上下文评审的混合安全检测

- **BrowseSafe** · 2025 · COLM 2026 · [2511.20597](https://arxiv.org/abs/2511.20597)
  - BrowseSafe: Understanding and Preventing Prompt Injection Within AI Browser Agents
  - 浏览器 agent 的注入检测与防护

- **ceLLMate** · 2025 · 预印本 · [2512.12594](https://arxiv.org/abs/2512.12594) · [项目](https://cellmate-sandbox.github.io)
  - ceLLMate: Sandboxing Browser AI Agents
  - 在 HTTP 层沙箱化浏览器 agent，与 agent 实现无关；时延开销 7.25–15%（摘要）

- **NOVA** · 2026 · 预印本 · [2601.09923](https://arxiv.org/abs/2601.09923)
  - CaMeLs Can Use Computers Too: System-level Security for Computer Use Agents
  - CaMeLs Can Use Computers Too：受信规划器一次性输出含分支的完整计划，保留前沿模型最多 57% 性能（摘要）

- **MirrorGuard** · 2026 · 预印本 · [2601.12822](https://arxiv.org/abs/2601.12822) · [项目](https://bmz-q-q.github.io/MirrorGuard/)
  - MirrorGuard: Toward Secure Computer-Use Agents via Simulation-to-Real Reasoning Correction
  - 在文本模拟环境中学会纠正不安全推理；UI-TARS 不安全率从 66.5% 降到 13.0%（摘要）

- **DeAction** · 2026 · ICML 2026 · [2602.08995](https://arxiv.org/abs/2602.08995) · [项目](https://osu-nlp-group.github.io/Misaligned-Action-Detection/)
  - When Actions Go Off-Task: Detecting and Correcting Misaligned Actions in Computer-Use Agents
  - 执行前检测并纠正偏离用户意图的动作；对抗设置下攻击成功率下降超过 90%（摘要）

- **SCOPE** · 2026 · 预印本 · [2609.22178](https://arxiv.org/abs/2609.22178)
  - Beyond Task Completion: Training Capable and Safe Computer-Use Agents
  - Beyond Task Completion：按风险条件完成、避险继续或拒绝的安全能力联合后训练


### 5.4 隐私

- **PrivWeb** · 2025 · 预印本 · [2509.11939](https://arxiv.org/abs/2509.11939)
  - PrivWeb: Unobtrusive and Content-aware Privacy Protection For Web Agents
  - 本地 LLM 匿名化敏感信息并交给用户决定的 web agent 隐私机制

- **GUIGuard-Bench** · 2026 · 预印本 · [2601.18842](https://arxiv.org/abs/2601.18842) · [项目](https://futuresis.github.io/GUIGuard-page/)
  - GUIGuard-Bench: Toward a General Evaluation for Privacy-Preserving GUI Agents
  - 区域级隐私标注的 GUI 截图；模型能判断是否含隐私，难以细粒度定位与判断任务必要性（摘要）

- **WebPII** · 2026 · 预印本 · [2603.17357](https://arxiv.org/abs/2603.17357)
  - WebPII: Benchmarking Visual PII Detection for Computer-Use Agents
  - 4.5 万张合成 UI 图的视觉 PII 检测，CPU 上 20 ms 完成脱敏（摘要）

- **MyPhoneBench** · 2026 · 预印本 · [2604.00986](https://arxiv.org/abs/2604.00986)
  - Do Phone-Use Agents Respect Your Privacy?
  - Do Phone-Use Agents Respect Your Privacy?：数据最小化是最持久的失败，只看成功率高估部署就绪度

- **AgentCIBench** · 2026 · EMNLP 2026 · [2606.23189](https://arxiv.org/abs/2606.23189) · [项目](https://github.com/UKPLab/emnlp2026-agentcibench)
  - Capable but Careless: Do Computer-Use Agents Follow Contextual Integrity?
  - 上下文完整性：15 个 agent 中 11 个在超过一半场景泄露，平均泄露 67.9%（摘要）

- **PriMobiBench** · 2026 · ACM CCS 2026 · [2609.13873](https://arxiv.org/abs/2609.13873)
  - PriMobiBench: Characterizing Visual Privacy Leakage in VLM-Driven Mobile GUI Agents
  - 截图上云的视觉隐私泄露：VLM 抽取敏感信息最高 82.5%，遮挡方案降低画像成功率 58%（摘要）


### 5.5 效率

- **OSWorld-Human** · 2025 · 预印本 · [2506.16042](https://arxiv.org/abs/2506.16042) · [项目](https://github.com/WukLab/osworld-human)
  - OSWorld-Human: Benchmarking the Efficiency of Computer-Use Agents
  - 首个 CUA 时延研究：端到端数十分钟，规划与反思调用占主导；最好的 agent 也多走 2.7–4.3 倍步数（摘要）

- **GUI-KV** · 2025 · TMLR · [2510.00536](https://arxiv.org/abs/2510.00536)
  - GUI-KV: Efficient GUI Agents via KV Cache with Spatio-Temporal Awareness
  - GUI agent 的 KV 缓存压缩，解码 FLOPs 降低 38.9%

- **Skim** · 2026 · 预印本 · [2605.16565](https://arxiv.org/abs/2605.16565)
  - Skim: Speculative Execution for Fast and Efficient Web Agents
  - web agent 的投机执行，命中模板时绕过重量级组件；中位时延降低 33.4%（摘要）

- **Agent JIT** · 2026 · ICML 2026 · [2605.21470](https://arxiv.org/abs/2605.21470)
  - Agent JIT Compilation for Latency-Optimizing Web Agent Planning and Scheduling
  - 把任务编译成含并行的可执行代码；比 Browser-Use 快 10.4 倍（摘要）

- **PreAct** · 2026 · 预印本 · [2606.17929](https://arxiv.org/abs/2606.17929)
  - PreAct: Computer-Using Agents that Get Faster on Repeated Tasks
  - 把首次成功运行编译成状态机程序回放，重复任务快 8.5–13 倍（摘要）

- **AAPT** · 2026 · 预印本 · [2607.28399](https://arxiv.org/abs/2607.28399)
  - Why Are GUI Agents Correct but Late? Decode on the Decision-Time Critical Path, Tested with Pre-Compiled Policy Trees
  - Why Are GUI Agents Correct but Late?：空闲时用同一冻结模型预编译带观测条件的策略树，应对瞬时 GUI 事件

- **cua-speedrun** · 2026 · 预印本 · [2609.40284](https://arxiv.org/abs/2609.40284) · [项目](https://cuaspeedrun.com)
  - cua-speedrun: Standardized Benchmarking of the Speed of Computer-Use Agents
  - 统一 VM 与 agent 接口的速度基准；提高推理强度有时更快，更快的 I/O 可能更慢（摘要）

- **Chronotope** · 2026 · 预印本 · [2611.31522](https://arxiv.org/abs/2611.31522)
  - One Step, Four Clocks: How GUI Agents Fall Out of Step
  - One Step, Four Clocks：把失败拆成环境变化、观察可得、决策提交、动作送达四个时钟，比较暂停、回放与实时执行

- **Time to Ground** · 2026 · 预印本 · [2611.41659](https://arxiv.org/abs/2611.41659) · [项目](https://dang-ai.github.io/ScreenSpot-Efficiency)
  - Time to Ground: Can GUI Grounding Match Human Efficiency?
  - 带人类专家完成时间的定位效率基准；小目标与强时限任务明显慢于人类（摘要）

- **Whose Efficiency Counts?** · 2026 · 预印本 · [2612.14957](https://arxiv.org/abs/2612.14957)
  - Whose Efficiency Counts? Human References and Time Criteria in Comparing Computer-Use Agents
  - 换一组人类参照（明眼 vs 盲 / 低视力）效率差距的大小乃至领先者都会变（摘要）

- **Eidolon** · 2026 · 预印本 · [2612.21689](https://arxiv.org/abs/2612.21689)
  - Eidolon: Accelerating OS Agent Serving with Speculative Action Execution
  - 在模型思考时投机执行候选动作，桌面 fork 62 ms；单步加速最多 1.44 倍（摘要）


### 5.6 人机交互

- **CowPilot** · 2025 · NAACL 2025 Demo · [2501.16609](https://arxiv.org/abs/2501.16609) · [项目](https://oaishi.github.io/cowpilot.html)
  - CowPilot: A Framework for Autonomous and Human-Agent Collaborative Web Navigation
  - 逐步交接式人机协作 web 导航；人只做 15.2% 步骤即达到 95% 成功率（摘要）

- **OS-Kairos** · 2025 · ACL 2025 Findings · [2503.16465](https://arxiv.org/abs/2503.16465) · [项目](https://github.com/Wuzheng02/OS-Kairos)
  - OS-Kairos: Adaptive Interaction for MLLM-Powered GUI Agents
  - 按每步置信度决定自主执行还是请人介入

- **Unintended Consequences** · 2025 · 预印本 · [2505.09875](https://arxiv.org/abs/2505.09875)
  - Characterizing Unintended Consequences in Human-GUI Agent Collaboration for Web Browsing
  - 221 条社交媒体帖子与 14 人访谈中的人与 GUI agent 协作意外后果

- **Magentic-UI** · 2025 · 预印本 · [2507.22358](https://arxiv.org/abs/2507.22358)
  - Magentic-UI: Towards Human-in-the-loop Agentic Systems
  - 人在回路 agent 平台：共同规划、共同执行、动作守卫与长期记忆

- **AgentUXlab** · 2025 · 预印本 · [2510.04452](https://arxiv.org/abs/2510.04452)
  - Understanding User Experiences of Computer Use Agents: Design Space and Opportunities for Building Agent UX Prototypes
  - Understanding User Experiences of CUAs：归纳 21 个子类的用户体验考量

- **AgentTrace** · 2026 · 预印本 · [2603.28551](https://arxiv.org/abs/2603.28551)
  - "What Did It Actually Do?": Understanding Risk Awareness and Traceability for Computer-Use Agents
  - What Did It Actually Do?：个人 CUA 的风险认知与可追溯性，提出可追溯界面

- **HANSEL** · 2026 · 预印本 · [2606.18671](https://arxiv.org/abs/2606.18671)
  - HANSEL: Interactive Evidence for Post-Hoc Verification of Web Agents
  - 把 web agent 轨迹中的证据页与片段抽出来交互呈现，供用户事后核验

- **Sidekick** · 2026 · 预印本 · [2607.17527](https://arxiv.org/abs/2607.17527)
  - Sidekick: Designing Communication for Effective Multitasking with Computer Use Agents
  - CUA 后台运行时的状态沟通设计，30 人研究中显著改善多任务表现（摘要）


## 6 综述

- **Personal LLM Agents** · 2024 · 预印本 · [2401.05459](https://arxiv.org/abs/2401.05459)
  - Personal LLM Agents: Insights and Survey about the Capability, Efficiency and Security
  - 个人 LLM agent 综述：架构、能力、效率、安全

- **Mobile Agents Survey** · 2024 · 预印本 · [2411.02006](https://arxiv.org/abs/2411.02006)
  - Foundations and Recent Trends in Multimodal Mobile Agents: A Survey
  - Foundations and Recent Trends in Multimodal Mobile Agents：prompt-based 与 training-based

- **GUI-FM Survey** · 2024 · 预印本 · [2411.04890](https://arxiv.org/abs/2411.04890)
  - GUI Agents with Foundation Models: A Comprehensive Survey
  - GUI Agents with Foundation Models：五组件框架，按输入模态 × 学习方式分类

- **LLM-Brained GUI Survey** · 2024 · 预印本 · [2411.18279](https://arxiv.org/abs/2411.18279) · [项目](https://github.com/vyokky/LLM-Brained-GUI-Agents-Survey)
  - Large Language Model-Brained GUI Agents: A Survey
  - 平台 × 组件组织，单列 GUI agent 与 API agent 的对比

- **GUI Agents Survey** · 2024 · ACL 2025 Findings · [2412.13501](https://arxiv.org/abs/2412.13501)
  - GUI Agents: A Survey
  - 感知-推理-规划-执行统一框架，另分基准与训练方法

- **ACU Survey** · 2025 · JAIR 2026 · [2501.16150](https://arxiv.org/abs/2501.16150)
  - A Comprehensive Survey of Agents for Computer Use: Foundations, Challenges, and Future Directions
  - A Comprehensive Survey of Agents for Computer Use：domain / interaction / agent 三视角，唯一以观察与动作模态为一级轴

- **WebAgents Survey** · 2025 · KDD 2025 · [2503.23350](https://arxiv.org/abs/2503.23350) · [项目](https://biglemon-ning.github.io/WebAgents/)
  - A Survey of WebAgents: Towards Next-Generation AI Agents for Web Automation with Large Foundation Models
  - 架构 / 训练 / 可信性三维

- **Trustworthy GUI Survey** · 2025 · 预印本 · [2503.23434](https://arxiv.org/abs/2503.23434)
  - Towards Trustworthy GUI Agents: A Survey
  - 以 execution gap 为纲，分感知、推理、交互三层可信性

- **(M)LLM GUI Survey** · 2025 · 预印本 · [2504.13865](https://arxiv.org/abs/2504.13865)
  - A Survey on (M)LLM-Based GUI Agents
  - 感知、探索、规划、交互四组件，把探索单列

- **Phone GUI Survey** · 2025 · TMLR 2025 · [2504.19838](https://arxiv.org/abs/2504.19838) · [项目](https://github.com/PhoneLLM/Awesome-LLM-Powered-Phone-GUI-Agents)
  - LLM-Powered GUI Agents in Phone Automation: Surveying Progress and Prospects
  - 手机自动化专题：框架 × 建模方法 × 数据集与基准

- **RL-enhanced GUI Survey** · 2025 · 预印本 · [2504.20464](https://arxiv.org/abs/2504.20464)
  - A Survey on GUI Agents with Foundation Models Enhanced by Reinforcement Learning
  - MDP 形式化，按提示、SFT、RL 三类训练方式组织

- **JARVIS or Ultron** · 2025 · ACL 2026 · [2505.10924](https://arxiv.org/abs/2505.10924)
  - A Survey on the Safety and Security Threats of Computer-Using Agents: JARVIS or Ultron?
  - CUA 安全威胁综述：内在 / 外在威胁 × 组件，14 类防御与评测指标

- **OS Agents Survey** · 2025 · ACL 2025 · [2508.04482](https://arxiv.org/abs/2508.04482)
  - OS Agents: A Survey on MLLM-based Agents for General Computing Devices Use
  - 基础（环境、观察空间、动作空间）→ 构建 → 评估 → 挑战

- **RL in GUI Agents** · 2026 · TMLR 2026 · [2604.27955](https://arxiv.org/abs/2604.27955)
  - Reinforcement Learning in GUI Agents: A Survey Toward Digital Inhabitants
  - 离线 RL、在线 RL 与混合策略，辅以奖励工程与数据效率

- **Architecture-Lifecycle Survey** · 2026 · 预印本 · [2605.07110](https://arxiv.org/abs/2605.07110)
  - Securing Computer-Use Agents: A Unified Architecture-Lifecycle Framework for Deployment-Grounded Reliability
  - Securing Computer-Use Agents：架构 × 生命周期框架，区分失败显现处与条件引入处

- **SE for GUI Agent** · 2026 · 预印本 · [2608.09278](https://arxiv.org/abs/2608.09278)
  - Software Engineering for and with GUI Agent
  - 2018-01 至 2026-04 的 336 篇论文的软件工程视角系统综述

- **Efficient GUI Survey** · 2026 · EMNLP 2026 Workshop · [2609.02309](https://arxiv.org/abs/2609.02309)
  - Efficient GUI Agents: A Systems Survey of Observation, Memory, Action, and Runtime Optimization
  - 观察、上下文与记忆、动作、规划侧与系统四类效率


## 7 跨领域桥接：游戏与具身

- **Magma** · 2025 · 预印本 · [2502.13130](https://arxiv.org/abs/2502.13130) · [项目](https://microsoft.github.io/Magma)
  - Magma: A Foundation Model for Multimodal AI Agents
  - Set-of-Mark 与 Trace-of-Mark 预训练统一 UI 导航与机器人操作

- **Embodied Web Agents** · 2025 · NeurIPS 2025 · [2506.15677](https://arxiv.org/abs/2506.15677) · [项目](https://embodied-web-agent.github.io)
  - Embodied Web Agents: Bridging Physical-Digital Realms for Integrated Agent Intelligence
  - 3D 具身环境与 web 联合任务的仿真平台

- **OmniActor** · 2025 · 预印本 · [2509.02322](https://arxiv.org/abs/2509.02322)
  - OmniActor: A Generalist GUI and Embodied Agent for 2D&3D Worlds
  - GUI 与具身统一模型，浅层共享、深层分离的层异构 MoE

- **Game-TARS** · 2025 · 预印本 · [2510.23691](https://arxiv.org/abs/2510.23691)
  - Game-TARS: Pretrained Foundation Models for Scalable Generalist Multimodal Game Agents
  - 与 CUA 同构的统一键鼠动作空间，大规模预训练的通用游戏 agent

- **RT-SHCUA** · 2026 · 预印本 · [2607.17951](https://arxiv.org/abs/2607.17951)
  - RT-SHCUA: Real-Time Self-Hosted Computer-Use Agent for UAV Control
  - 把自托管 CUA 用于无人机控制，指出时序与安全错配，需要技能契约层

- **CUA-as-Embodied** · 2026 · 预印本 · [2611.09847](https://arxiv.org/abs/2611.09847) · [项目](https://pranjal2041.github.io/cua-embodied)
  - Computer-Use Agents Are Embodied Generalists
  - Computer-Use Agents Are Embodied Generalists：把具身任务渲染为软件交由同一 CUA 完成
