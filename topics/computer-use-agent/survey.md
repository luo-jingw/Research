# computer-use-agent 综述

- 快照日期：2026-12-17
- 引用：论文用简称，元数据见 [papers.md](papers.md)；"P§x" 指 papers.md 的节号。
- 数字后括号里的位置（摘要、§、表、图、附录）指原论文；厂商数字注明"厂商自报"，OSWorld-Verified 官方排行榜数字取自 2026-12-17 下载的 `osworld_verified_results.xlsx`，注明"官方复跑"。
- 2026 年的条目多数只读了摘要与关键表格。不同论文的步数预算、评测器版本、单次与多次 rollout 各不相同，引用对比时写明口径；口径不同的数字不直接比较。

## 0. 这个方向讨论什么

核心对象：基础模型 agent（LLM / VLM，带工具、记忆与反馈循环，有时是多 agent）操作电脑、网页或手机完成数字任务。它通过人使用的界面（截图、鼠标、键盘、触控）、操作系统或浏览器暴露的结构（可访问性树、DOM、Windows UIA），或者在 GUI 之外再加 API、shell、代码与 MCP 工具来行动。

### 0.1 术语

- **computer use 的产品出处**：Anthropic 2024-10-22 发布 "computer use" 公开 beta，模型看截图、移动光标、点击、输入（P§4）。OpenAI 2025-01-23 发布 Computer-Using Agent（CUA），"raw pixels" 加虚拟键鼠（P§4）。CUA 由此成为这类 agent 的通称。
- **学术界的并行名称**：GUI agent（GUI Agents Survey、LLM-Brained GUI Survey）、OS agent（OS Agents Survey）、web agent、mobile / phone agent、agents for computer use（ACU Survey）。这些名称按平台或界面划分，指的是同一类系统。
- **更早的设定**：Cradle 在 2024-03 提出 General Computer Control，只用"截图 + 键鼠"这一最统一的接口控制软件与游戏（P§3.3）。
- **2026 年的扩展定义**：OpenGCUA 把 generalist computer-use agent 定义为 "a system in which the model chooses how to observe, act, and organize its work across visual and programmatic interfaces"（摘要）。同年也有论文把只用 CLI 或工具调用的 harness 称为 CUA 基准，例如 AgentHazard 与 LPS-Bench，它们不涉及 GUI（见 ISSUE-014）。

### 0.2 "使用电脑"的三种读法

- **窄义：只走人的界面**。截图进、键鼠或触控出，不读可访问性树、不调 API。代表是 Anthropic computer use、OpenAI CUA、UI-TARS、Cradle。优点是对任何软件都适用，代价是定位误差与步数。
- **广义：任何计算机接口都可以用**。GUI 与可访问性树、API、shell、代码、MCP 并用，由 harness 或模型决定走哪条通道。代表是 UFO2、CoAct-1、ChatGPT agent（视觉浏览器、文本浏览器、终端、API 共用一台虚拟机）、GPT-5.4（Playwright 代码加截图键鼠）、OpenGCUA。
- **易混淆的读法**：
  - 软件工程 agent（修 bug、写代码库）、纯函数调用的 tool use、以检索为主的浏览 agent（BrowseComp）只作对照；
  - 机器人用键盘鼠标操作真实电脑（ROSWORLD）方向相反，已在 [robot-use-agent](../robot-use-agent/README.md) 的易混淆一节列出；
  - 人机交互里研究"人如何使用电脑"的工作不在范围内。

本综述覆盖窄义与广义两种读法：窄义是 2024–2025 年的主线，广义是 2026 年的主线（§5）。

### 0.3 范围

包含：
- 桌面、web、移动与跨平台的 CUA 基准、评测方法与环境基础设施；
- GUI 定位模型、原生端到端 agent 模型、训练数据、强化学习、奖励模型与世界模型；
- 基于现成模型的 agent 框架与 harness，GUI 与 API / 代码 / CLI / MCP 混合的接口；
- 厂商系统的公开文档；
- 安全、隐私、效率与人机交互；
- 与游戏、具身控制的桥接工作（只列桥接点）。

不包含：
- agent 使用机器人（RUA），见 [robot-use-agent](../robot-use-agent/README.md)；本综述 §10 只做对应；
- 软件工程 agent、纯函数调用 tool use、深度检索 agent，只作对照；
- 与基础模型无关的传统 RPA 与 GUI 测试脚本。

规模：papers.md 收 370 项：2018–2023 年 15 项、2024 年 78 项、2025 年 139 项、2026 年 138 项。按分支分，基准与评测 74 项、模型与训练 115 项、框架与 harness 72 项、厂商文档 18 项、安全效率与人机交互 68 项、综述 17 项、跨领域桥接 6 项。2026 年的 arXiv 条目中，7–12 月占 71 项。

## 1. 分类框架

用五个轴描述一个 CUA 系统。前两个轴描述接口，第三个轴描述能力放在哪里，后两个轴描述怎样学和在哪个平台上。

- **轴 A：观察通道**
  - 像素：只看截图（Anthropic computer use、OpenAI CUA、UI-TARS、Agent S2）；
  - 结构：可访问性树、DOM、Windows UIA、Android view hierarchy（AgentOccam、M3A、AutoDroid）；
  - 解析后的屏幕：分割或检测后叠加编号（SoM、OmniParser、Navi）；
  - 程序状态：用代码直接读文件、后端与 DOM，截图只在需要时用（StateAct）；
  - 连续观察：关键帧、音频转写、叙述文本（AOI）。
- **轴 B：动作通道**
  - 坐标级键鼠或触控（UI-TARS、OpenAI CUA）；
  - 元素编号与语义原语（Agent S 的 ACI、AppAgent 的简化 tap / swipe）；
  - API 与 MCP 工具（AXIS、OSWorld-MCP、UltraCUA）；
  - 代码与 shell（WebAgent、CoAct-1、CUAWright、Browser Use）；
  - 连续轨迹（ShowUI-π 的 flow 动作专家生成拖拽）。
- **轴 C：能力所在**
  - 通用模型 + harness：现成的前沿模型，能力来自预训练与 harness（Anthropic computer use、openJiuwen、VLAA-GUI）；
  - 专用（原生）模型：在 GUI 数据与环境中训练的端到端模型（UI-TARS 系列、OpenCUA、EvoCUA、MAI-UI）；
  - 组合：通用模型规划、专用模型定位（Agent S2、GTA1、Jedi 接 GPT-4o）；
  - 模型与 harness 协同进化（ColorGUI、Self-Harness）。

  OSWorld-Verified 官方排行榜用同一种划分标注每个条目：General model、Specialized model、Agentic framework。
- **轴 D：学习方式**
  - 只靠提示（SeeAct、Agent S）；
  - 监督微调：人类演示、教程、合成轨迹（OpenCUA、AgentTrek、OS-Genesis）；
  - 强化学习：离线、在线、多轮（DigiRL、WebRL、UI-TARS-2、EvoCUA-1.5）；
  - 测试时扩展：步级采样、轨迹选择、树搜索（GTA1、Agent S3、Agent Alpha）；
  - 部署中积累：记忆、技能、接口演化（AWM、SkillWeaver、Agent S4）。
- **轴 E：平台**：桌面（Windows / macOS / Linux）、web、移动（Android / iOS）、跨平台。

| 分支 | 主要回答的问题 |
|---|---|
| 基准与评测（§2） | 能力怎么测、测得准不准 |
| 模型与训练（§3） | 能力怎么练进模型 |
| 框架与 harness（§4） | 现成模型怎么组织 |
| 混合接口（§5） | GUI 之外还有哪些通道 |
| 框架与原生（§6） | 能力放在模型还是系统 |
| 安全与效率（§8–9） | 能不能放心用、快不快 |

## 2. 基准与评测

### 2.1 问题与演进

- **问题**：数字任务的结果大多可以从系统状态检查，但应用版本、网页内容、初始状态都会变；评测要同时可复现、贴近真实、能规模化。
- **第一代：离线逐步匹配**。Mind2Web、AITW、AndroidControl 把演示切成步，比较每步动作是否与标注一致，成本低但不反映闭环表现。
- **第二代：在线执行式检查**。WebArena（2023，自托管网站）、OSWorld（2024，真实虚拟机加任务级初始化与检查脚本）、AndroidWorld（2024，参数化任务、读系统状态给奖励）成为三个平台的事实标准。WAA、macOSWorld、Spider2-V、ScienceBoard 把 OSWorld 的范式扩展到 Windows、macOS、数据工程与科研软件。
- **第三代：修基准、规模化**。OSWorld-Verified（2025-07）修复 300+ 处任务与检查器问题，环境迁到 AWS 并行，由官方统一复跑排行榜；WebArena Verified 审计全部 812 题；评测环境同时被用作 RL 环境（MAI-Gym 的 20,000 个并行实例，Gym-Anything 由编码 agent 造出的 200 个软件环境）。
- **2026 年的转向**：旧基准接近或超过人类基线后，新基准往四个方向加难度：
  - 长程工作流：OSWorld 2.0 的任务人类中位要做约 1.6 小时，Claude Opus 4.7 平均调用 318 次工具，OSWorld 1.0 约 30 次（摘要）；
  - 过程评测：OSWorld-Pro 用 2800+ 个子目标逐步打分，WeaveBench、Odysseys 改用评分细则与部分分；
  - 跨应用与混合接口：WindowsWorld、MacAgentBench（近 60% 任务需要 GUI 与 CLI）、WeaveBench、OSWorld-MCP；
  - 跨平台与真实应用：OS-Omni（六平台）、MacArena、iOSWorld、AndroidDaily（94 个闭源应用）、SaaS-Bench、PhoneBench。

### 2.2 进展轨迹

**OSWorld / OSWorld-Verified**（人类基线 72.36%，原版论文摘要）：
- 2024-04：论文中最佳模型 12.24%（摘要）。
- 2024-10：Claude 3.5 Sonnet 仅截图 14.9%，给更多步数 22.0%（厂商自报）。
- 2025-01：UI-TARS 50 步 24.6（摘要）；OpenAI CUA 38.1%（厂商自报；OSWorld 官方自报表记为 200 步）。
- 2025-07：OSWorld-Verified 发布，官方复跑榜首为 GTA1 + o3 的 53.1%（100 步）；8 月 CoAct-1 为 60.76%（150 步）。
- 2025-12：Agent S3 用 N=10 的多 rollout 择优达到 72.58%（官方复跑），论文 v2 写 72.6%，"surpassing human-level performance at 72.36%"（摘要）。
- 2026-03：GPT-5.4 单模型 75.0%（厂商自报）。官方复跑中，第一个超过人类基线的通用模型条目是 2026-04-20 的 Kimi K2.6（73.06%），第一个超过人类基线的专用模型条目是同日的 Holo3-35B-A3B（82.56%）。
- 2026-12-17 的官方复跑榜：最高 90.19%（Intelligence-Indeed Agent，框架，使用代码动作，单次 rollout）；通用模型最高 85.96%（claude-fable-5）；专用模型最高 82.56%（Holo3-35B-A3B）。前 20 名中框架 10 个、通用模型 8 个、专用模型 2 个；一半使用代码动作，只有 2 个用多 rollout。
- 自报最高：openJiuwen + Claude Opus 5 为 93.5%（摘要），官方自报表标注 "not independently verified"。
- 后继基准 OSWorld 2.0（500 步）：最好的 Claude Opus 4.8 二值完成 20.6%、部分分 54.8%，GPT-5.5 约 13%（摘要）；NorthCUA-Pro 二值 30.6（附录 I.2）；StateAct 把 Opus 4.8 提到 26.9%（摘要）。

**AndroidWorld**（116 个任务，人类 80.0%，表 3）：
- 2024-05：M3A（GPT-4 Turbo）30.6%（摘要）。
- 2025：UI-TARS 46.6、UI-Venus-72B 65.9%、Mobile-Agent-v3 73.3、UI-TARS-2 73.3（各自摘要）。
- 2025-12：MAI-UI 以 76.7% 称端到端模型 SOTA；MobileWorld 同月称该基准已饱和（">90%"，未注明出处）。
- 2026-02：Minitap 的多 agent 系统在三个预注册、开发中未用过的种子上 pass@3 100.0%，平均 98.0%，pass^3 94.0%（摘要）。
- 2026-06：无移动端后训练的 Claude Code（Opus 4.7）走 CLI 达到 71.8%，超过三个可复现的 GUI 基线（69.3 / 68.1 / 57.8%）；116 个任务中 103 个可由 CLI 完成（Beyond the GUI Paradigm，摘要）。
- 2026-11：PhoneBench 审计发现抽查的 AndroidWorld 任务中 14% 会接受错误终态（摘要）。

**WebArena**（812 题，人类 78.24%，摘要）：
- 2023-07：GPT-4 agent 14.41%（摘要）。
- 2025-01：OpenAI CUA 58.1%（厂商自报，原评测器）；2025-02 IBM CUGA 61.7%（原评测器）。
- 2026-03：GPT-5.4 67.3%（WebArena-Verified，DOM + 截图，厂商自报）。
- 2026-07：Qwen-UI-Agent 73.6%（作者修正了参考答案与评测脚本，§3.3.3）。
- 原评测器、WebArena-Verified、作者修正版、WebArena-Lite（165 题）四种口径不能直接比较。

**ScreenSpot-Pro**（1,581 条定位指令，无人类基线）：
- 2025-04 发布时：OS-Atlas-7B 18.9%，ScreenSeekeR 级联搜索 48.1%（摘要）。
- 2025：UI-TARS-72B 38.1、GTA1-72B 58.4、UI-Venus-72B 61.9（排行榜与摘要）。
- 2026：GUI-Owl-1.5 80.3（摘要）、Qwen-UI-Agent 81.5（摘要，未上榜）；排行榜最高 85.7% 来自多模型级联加测试时放大。MAI-UI 的 73.5% 是放大结果，不放大为 67.9%。

### 2.3 评测本身的问题

文献对评测可信度的质疑集中在六类：
- **检查器假阴性与假阳性**：
  - 规则式评测倾向于低报成功率（AgentRewardBench 摘要）；
  - WebArena Verified 修复脆弱的子串匹配，基线假阴性约减少 11%；
  - 人工复核 WebArena-Lite 找回评测器漏判的 5.45–8.49 个百分点（WebArena-Lite Audit 摘要）；
  - PhoneBench 用"差一点对"的终态测试检查器，发现 MobileWorld 32% 的 GUI 任务、AndroidWorld 14% 的抽查任务会接受错误终态（摘要）。
- **奖励投机**：BenchJack 在 10 个 agent 基准上找到 219 个缺陷，多数基准可以一题不解拿到近满分，并在 3 轮迭代内修补了 WebArena 与 OSWorld（摘要）。
- **LLM 判官的可靠性**：
  - 没有单个判官在所有基准上最好（AgentRewardBench）；移动端判官的骨干决定它偏保守还是偏宽松（MobileJudgeBench）；
  - SOTA 判官普遍偏宽松（OSReward）；提示式判官一致率停在 68–70%（VeriCUA）；
  - 同一批执行换判定规则，可以在排名不变的情况下抹去大部分领先幅度（Same Executions 摘要）。
- **重复执行的方差**：On the Reliability of CUAs 把不可靠性拆成执行随机性、任务歧义与行为变异，主张在重复执行下评测（摘要）；Minitap 同时报告 pass@3 与 pass^3，相差 6 个百分点。
- **训练与测试同分布**：AndroidWorld-Generalization 指出超过 80% 的系统在同一环境训练与评测、训练任务未公开；在线 RL 的增益随分布偏移递减，Qwen3-VL-8B 在未见应用上为 +0（摘要）。MacArena 发现移植任务与原生任务上模型排名倒转，高分可能 "reflect familiarity with task distributions"（摘要）。
- **人类基线的定义**：OSWorld-Verified 沿用原研究的人类表现，未在修复后的任务上重测；Whose Efficiency Counts? 显示换一组人类参照，效率差距的大小乃至领先者都会变（摘要）。

另有一个能力盲区：Pixel Memory Audit 审计 14 个基准共 5,152 个任务，几乎都不考像素记忆（摘要）。

### 2.4 局限

- OSWorld、AndroidWorld、WebArena 都已接近或超过原论文的人类基线，但超越人类的结论带三个前提：多 rollout 择优或复杂框架；厂商自测且评测方式有改动；人类基线来自原版任务，未在修复版上重测。
- 2026 年厂商改了 OSWorld-Verified 的跑法：Anthropic 修复缩放工具缺陷、把单轮 token 上限从 16K 提到 128K，承认此前 "underreporting"（Opus 4.8 System Card §8.12.6），Sonnet 4.6 从官方复跑的 72.11% 变为厂商重测的 78.5%；OpenAI 报告 GPT-5.3-Codex 在保留原始分辨率的新参数下从 64.7% 变为 74.0%。2026 年的厂商数字与 2025 年的不在同一口径。
- 新基准（OSWorld 2.0、OS-Omni、PhoneBench）多数只有发布论文自己的结果，尚无第三方复跑。

## 3. 模型与训练

### 3.1 GUI 定位

- **问题**：给一张截图和一句指令，输出要点击的坐标或元素。2024–2025 年的共识是定位是 CUA 的主要瓶颈。
  - SeeClick 提出 ScreenSpot，发现定位提升与下游 agent 表现直接相关（摘要）；
  - SeeAct 在 web 上发现，人工代为定位时 GPT-4V 能在线完成 51.1% 的任务（摘要）；
  - Jedi 只改善定位，就让通用模型在 OSWorld 上从 5% 升到 27%（摘要）。
- **数据**：UGround 用 130 万截图、1000 万元素的 web 合成数据；OS-Atlas 合成 5 个平台 1300 万+ 元素；Jedi 合成 400 万样本；GroundCUA 改用 87 个桌面应用 356 万条人工校验标注，数据量不到以往的 1/10（摘要）。
- **输出形式**：主流是把坐标写成文本。GUI-Actor 改用与视觉 patch 对齐的注意力动作头，冻结骨干、只训约 1 亿参数的头即接近当时 SOTA（摘要）；InnerZoom 诊断出目标区域的信息停在中间层、没有传到坐标输出（摘要）；ShowUI-π 用 flow 动作专家生成连续拖拽，把 VLA 式动作头引入 GUI。
- **训练**：2025 年起转向 RL。奖励从二值命中演变为距离、高斯稠密奖励（GUI-G²），并加入框面积约束防投机（GUI-G1）；InfiGUI-G1 认为 RL 的瓶颈从空间精度转到语义探索。
- **测试时扩展**：逐步裁剪放大（Iterative Narrowing、RegionFocus）普遍有效。ScaleDiag 的受控诊断显示，三种测试时扩展各自只在窄区间有效：目标只占裁剪视图 0.32% 时全屏下的错误通常已可救回，重复采样仍有 5.1–11.0 点选不出的余量（摘要）。
- **要不要思考**：三篇论文条件不同，结论不能合并。
  - GUI-G1：更长的思维链反而让定位更差（摘要）；
  - GTA1：静态定位有无思考差别很小，动态环境中有益（§2、§4.3）；
  - UI-Ins：把推理写成多视角的指令选择时有帮助（摘要）。
- **饱和**：ScreenSpot-v2 已到 95% 左右（UI-Venus-72B 95.3%，摘要），ScreenSpot-Pro 到 2026 年超过 80%。研究重点转向单次前向、效率与端侧部署（InnerZoom、Time to Ground）。

### 3.2 原生端到端模型

- **范式**：Aguvis 与 UI-TARS 把定位、规划、推理与记忆合进一个只看截图的模型。UI-TARS 用大规模感知数据、统一动作空间、System-2 推理与数百台虚拟机上迭代收集的反思轨迹训练，OSWorld 50 步 24.6、AndroidWorld 46.6，摘要称端到端模型 "outperforms" 基于商用模型加专家提示的框架。
- **演进三步**：
  1. 推理 RL：UI-TARS-1.5 与 OpenAI CUA 都把 RL 训练的推理作为卖点，细节未公开。
  2. 数据与经验规模化：OpenCUA 用 3 个 OS、200+ 应用的人类演示加 reflective long CoT，72B 在 OSWorld-Verified 45.0%，消融显示反思式长思维链通过改善纠错带来显著提升（§5）；EvoCUA 用可验证任务合成与数万个异步沙箱 rollout 做演化学习，56.7%（摘要）。
  3. 多轮在线 RL 规模化：UI-TARS-2（增强 PPO、混合环境、统一沙箱）、MAI-UI、EvoCUA-1.5、Qwen-UI-Agent（10,000+ 并发环境、100+ 回合轨迹）。MAI-UI 给出量化结果：并行环境从 32 增到 512 带来 +5.2 点，步数预算从 15 增到 50 带来 +4.3 点（摘要）。
- **2026 年的特征**：
  - 底座几乎都换成 Qwen3-VL 或 Qwen3.5；
  - 动作空间从纯 GUI 扩展到 GUI + 代码 / CLI / MCP（UltraCUA、OS-Helix、GUI-Owl-1.5、Qwen-UI-Agent）；
  - 开源模型在 OSWorld-Verified 上到 76–89%（MAI-Gym-9B 76.2%、UI-Venus-2-27B 80.5%、NorthCUA-Pro 88.6%），但同一个 NorthCUA-Pro 在 OSWorld 2.0 上二值只有 30.6（附录 I.2），UI-Venus-2 也指出各家用的是 "model-specific action scaffolds"（§4.2.2）。
- **小模型**：Ferret-UI Lite（3B）的定位接近大模型（ScreenSpot-Pro 53.3），导航差距大（AndroidWorld 28.0、OSWorld 19.8）（摘要）；Fara-7B、MolmoWeb、Mage-VL-Cowork-4B 靠合成数据在特定领域接近大模型。
- **通用 VLM 的 agent 能力**：Qwen3-VL-32B 在 OSWorld 41、AndroidWorld 63.7（§5.10）；MiMo-VL 的 OSWorld-G 56.1 超过 UI-TARS 等专用模型（摘要）。专用与通用的界线在 2026 年模糊：前沿通用模型（GPT-5.4、Claude、Gemini 3.5 Flash）都内置计算机使用。

### 3.3 移动专用模型

- 从 AutoGLM 的"中间接口分开优化规划与定位 + 自进化在线课程 RL"，到 2026 年工业界的真机闭环：Xiaomi-GUI-0、BlueLM-GUI、ColorGUI、UI-Venus-2。
- 共同论点：沙箱训练与生产环境存在分布偏差，账号状态、权限弹窗、支付认证、风控会持续改变状态分布（Xiaomi-GUI-0、BlueLM-GUI 摘要），因此采集、训练、rollout 与评测都放到真机上。
- MAI-Gym 给出 mock 应用到真机迁移的直接证据：在 mock 购票应用上做 RL，真实手机上的成功率从 28.8% 升到 48.1%（摘要）。
- 中文应用能力被单独列为短板（UItron、AgentCPM-GUI、AutoGLM）。

### 3.4 训练数据

数据来源经历四代：
1. **人类演示**：AITW、AndroidControl、OpenCUA 的 AgentNet、GroundCUA。
2. **教程与视频转换**：AgentTrek（每条约 $0.55）、TongUI、Video2GUI（1200 万条轨迹用于预训练）、T2T。
3. **探索式与反向合成**：OS-Genesis（先交互、再反推任务，AndroidWorld 从 9.82% 到 17.41%，§1）、Explorer（每条约 28 美分）、InSTA（15 万个站点）。
4. **可验证的合成环境与任务**：GUI-GENESIS（代码断言给奖励）、SoftwareGym（182 个合成应用）、MAI-Gym、WildAWM、EvoCUA 的任务合成引擎。

关键结论：
- AndroidControl 早就给出 SFT 的上限：域内表现随数据增加，域外 "scales significantly more slowly"，高层任务 "fine-tuning on more data alone may be insufficient"（摘要）。这是后来转向交互经验与 RL 的主要动机。
- UI-Oceanus 用系统执行验证的前向动力学（预测下一屏）做持续预训练，明显优于逆向推断（摘要）。
- Environment Completeness 首次受控测量环境构造的取舍：验证器只认一条参考路径时成功率降 10.53 点；剪掉无关功能的收益在换成每个 episode 等权后反转（摘要）。

### 3.5 强化学习

- **在线 RL 相对静态 SFT 的优势**：DigiRL 在 AITW 上从 17.7% 到 67.2%，比静态演示 SFT 高 49.5 点（摘要）；WebRL 用自进化课程与结果奖励模型把 Llama-3.1-8B 在 WebArena-Lite 上从 4.8% 提到 42.4%（摘要）。
- **R1 式规则奖励 RFT（2025）**：UI-R1、GUI-R1、InfiGUI-R1 用少量数据加 GRPO。GUI-R1 的 3B 模型同样数据下 RL 对 SFT 在 ScreenSpot 上 80.08 对 63.55（§4.2）。这些多是单步动作预测，不是真正的多轮 RL。
- **多轮 RL 的难点**：奖励稀疏且延迟、轨迹变长、环境慢、上下文管理（ARPO、EvoCUA-1.5、UI-TARS-2 摘要）。对应方案：
  - 系统：全异步 rollout（DART-GUI、GUI-Owl）、共享运行时的沙箱（CUA-Sandbox，rollout 吞吐 6.20 倍）；
  - 样本：成功经验回放（ARPO）、任务难度筛选与课程（WebRL、EvoCUA-1.5）；
  - 算法：步级拆分时保持轨迹级优势平衡（EvoCUA-1.5 的 STEPO）、步级 credit assignment（SPACE、Adaptive-Group PR）；
  - 折中：在离线轨迹上模拟在线 rollout 的半在线 RL（UI-S1）。
- **消融结论**：行为克隆 warm-up 很重要（WebAgent-R1）；SFT → 单轮 RL → 多轮 RL 逐级提升（GUI Exploration Lab）；并行环境与步数预算都有可测收益（MAI-UI）。
- **模仿学习让 agent 不读屏**：GPL 指出，人类演示里几乎每个动作都有预期效果，agent 可以只凭指令和历史动作预测下一步；用反事实状态对只奖励"与当前屏幕匹配"的动作，1K 条演示就把 Qwen3.5-9B 在 OSWorld-Verified 上从 37.6% 提到 48.0%（摘要）。

### 3.6 奖励模型、验证器与世界模型

- **奖励来源三类**：规则或执行断言（OSWorld 式检查器、GUI-GENESIS）；VLM 判官、ORM 与 PRM（WebRL 的 ORM、Web-Shepherd、UI-Genie、OS-Shepherd、ExeVRM）；主动探查环境的验证 agent（VeriCUA）。
- **判官不可靠**：OSReward 发现 SOTA 判官普遍偏宽松；VeriCUA 发现提示式判官从 4B 到 GPT-5.4 一致率都停在 68–70%，关键在验证策略而不是判官规模（摘要）。
- **世界模型的形态**：文本状态差异（WMA）、LLM 模拟（WebDreamer）、像素生成（ViMo、NeuralOS）、可渲染代码（Code2World）、潜空间预测。用途有三：测试时前瞻、代替真实环境做 RL（WM-R1）、验证。
- **世界模型是否有用，结论相反**：
  - 正面：Code2World 使 Gemini-2.5-Flash 的 AndroidWorld 导航 +9.5%，MobileDreamer +5.25%（摘要）；
  - 反面：DAR 发现评估器直接学习后，预测的下一屏不再提供可检测的排序信号（摘要）；Tutorial-conditioned WM 发现有教程时即使给出完美的未来画面也几乎无增益。
  - 两边的共同点：前瞻的增益主要来自评估器，而不是预测出的画面本身。

### 3.7 瓶颈的迁移

- 2024–2025：定位是主要瓶颈（SeeClick、SeeAct、Jedi）。Agent S（2024）的失败任务中定位错误占 53.06%，执行错误占 79.59%（表 3，一个任务可有多种错误）。
- 2025：Agent S2 换上专用定位模型后，"planning failures are now the most frequent"（§4.4）。
- 2026：CUADebug 的 204 条 OSWorld 失败轨迹中，任务推理与控制类占 110 条（摘要）；VLAA-GUI 认为 "False completion remains the dominant failure mode"（§6）；OSWorld 2.0 的前沿 agent "rather than stumbling on basic GUI control or coding, they lose track of constraints, miss information that arrives mid-task, guess rather than ask the user, and skip verification"（摘要）；StateAct 说状态优先把瓶颈 "from perception toward reasoning"（摘要）。
- 引用"主要瓶颈"时要注明是哪一代模型和框架。

## 4. agent 框架与 harness

### 4.1 共同架构

几乎所有框架都可以拆成五段：
- 感知：截图、可访问性树 / DOM / UIA、屏幕解析；
- 规划：任务分解、重规划；
- 定位：把语言动作映射到坐标或元素；
- 执行：GUI 原语、API、代码、MCP；
- 反思与记忆：自评估、完成验证、经验与技能。

早期工作已经把这几段分开：WebAgent 用两个模型分别负责规划 / 摘要与程序合成；SeeAct 分开评测文本计划与定位；Cradle 把六个模块列为显式组件；Agent S 用 Manager / Worker、ACI 与记忆。2025–2026 年架构本身没变，变的是各段的比重：感知与定位越来越多交给专用定位模型或原生模型，框架的工程重心转向执行接口（代码、CLI、MCP、程序状态）与验证、上下文管理（VLAA-GUI、openJiuwen、StateAct）。

### 4.2 观察选择：结论随模型代际变化

- 2024 年 OSWorld：GPT-4o 只看截图 5.03%，用可访问性树 11.36%；SoM 反而让 GPT-4V 下降（表 5、§4.2）。
- WAA：UIA 树加像素检测（OmniParser）最好，"adding high-quality UIA markers … boosts performance by 57% for Omniparser"（§4.2）。
- AndroidWorld 的 M3A：SoM 对 GPT-4 Turbo 有害（30.6→25.4），对 Gemini 1.5 Pro 有益（19.4→22.8）（表 3）。
- SeeAct：SoM 在 web 上 "not effective"，最佳定位结合 HTML 与视觉（摘要）。
- AgentOccam：只对齐观察与动作表示、不加示例或搜索，就比同类 plain agent 高 26.6 个百分点（相对 +161%）（摘要）。
- 2026 年 ComponentBench：同一 harness、同一模型只换观察与动作空间，GPT-5 mini 用可访问性树 83.1%、纯坐标 48.9%（摘要）。
- 同期前沿商用系统都只看截图，在 OSWorld-Verified 上达到 75–86%。

结论：哪种观察最好取决于模型的视觉定位能力与任务粒度，没有跨模型的固定答案。观察的时效是新的设计维度：AOI 指出每 3–5 秒一张截图、没有音频，agent 在两次截图之间 "blind and deaf"，把动态内容叙述成持久文本比截图基线高 17–48 个百分点（摘要）。

### 4.3 规划与定位的分解

- **证据最强的组合**：通用模型规划、专用模型定位。
  - Jedi 接 GPT-4o，OSWorld 从 5% 到 27%（摘要）；
  - Agent S2 的多种定位专家（MoG）在 50 步时 33.85%→38.46%，小型专用定位模型胜过 Claude-3.7（§4.3）；
  - GTA1（o3 规划 + 7B 定位）100 步 45.2%，超过 OpenAI CUA o3 在 200 步时的 42.9%（§4）。
- **分层规划的价值依赖模型**：
  - Agent S 去掉分层规划从 26.15% 降到 20.00%（§4.3）；
  - Agent S3 去掉 Manager、改为扁平策略并加入编码 agent，成功率 +13.8%、LLM 调用 −52.3%、耗时 −62.4%（表 2，两项改动合并报告），论文认为单独的高层规划器 "unnecessary and sometimes counterproductive"（§3）；
  - 本地小模型上，结构分解引入规划与格式开销（Local TTS Study 摘要）；
  - 2026 年的新框架仍保留编排者，但它负责记忆、搜索与并行，不再逐步规划（OS-Symphony、VLAA-GUI、MACU）。

### 4.4 记忆与技能

- **形态**：工作流记忆（AWM，WebArena 相对 +51.1%）、叙事与情节记忆（Agent S）、提示与捷径（Mobile-Agent-E）、程序化技能（ASI、SkillWeaver、CUA-Skill）、里程碑式长期记忆（OS-Symphony）、SOP（ColorGUI）。
- **结论**：
  - 程序化、可验证的技能优于文本技能（ASI：+11.3%）；
  - 技能可以跨模型迁移，强模型合成的 API 让弱模型最多提升 54.3%（SkillWeaver 摘要）；
  - 记忆会过期：界面漂移后约四分之一的记忆条目失效（WebArena-Drift）；MemCredit 主张按决策效用而不是语义相关性选记忆。

### 4.5 多 agent

- 用途从"按认知角色拆分"转向"按并行与状态拆分"：
  - 按角色：Mobile-Agent-v2 的规划、决策、反思三 agent，比单 agent 高 30% 以上（摘要）；PC-Agent；
  - 按并行与状态：UFO3 的跨设备 DAG；MACU 的并行子 agent，比强单 agent 高 3.4–25.5%，Odysseys 上墙钟时间约快 1.5 倍（摘要）；Spine-Branch 显式建模"虚拟机状态无法合并"。
- CoAct-1 的骨干消融显示，系统表现对编排者的推理能力高度敏感。
- 风险面：OS-BLIND 发现多 agent 拆分会掩盖有害意图，Claude 4.5 Sonnet 的攻击成功率从 73.0% 升到 92.7%（摘要，§8）。

### 4.6 测试时扩展

- **步级**：GTA1 每步采样 K 个候选由判官选择，K=8 时 100 步 45.2%，K=1 时 43.4%（§4）；Agent Alpha 用步级 MCTS，OSWorld 约 77%（摘要，未给步数与算力口径）。
- **轨迹级宽度**：Agent S3 把多条 rollout 转成行为叙事再比较，N=10 时 72.6%，首次报告超过人类基线（摘要）。
- **模型化规划**：WebDreamer 用 LLM 模拟候选动作的后果，与树搜索相当、效率高 4–5 倍（摘要）。
- **限制**：
  - 轨迹级选择需要从同一初始状态多次独立 rollout（Agent S3 §5）；真实 web 中的不可逆动作使回溯不可行（WebDreamer 摘要）；
  - 本地小模型上，更长的步数主要是在延长错误轨迹（Local TTS Study 摘要）；
  - 官方复跑榜前 20 名中只有 2 个条目使用多 rollout，2026 年的高分主要来自单次 rollout 的框架与模型。

### 4.7 harness 本身就是变量

- **同模型、同步数预算**：openJiuwen 只加状态与上下文管理、行动前只读探测、动作后验证，主循环不训练、不加模型调用，OSWorld-Verified 93.5%，比同模型的厂商自家 agent 高 10.1 个百分点；去掉探测 −6.0、去掉状态管理 −6.6 / −5.5、去掉验证 −4.1 个百分点（摘要、表 3）。它的步数预算只计 GUI 动作，读文件与 shell 不计。
- **只改回路的可靠性**：WebFovea 四次提交模型不变，只加固回复解析、动作生效、结果回报与信息呈现，隐藏集得分从 31.0 升到 57.0；它发现坐标空间错配让所有点击落在目标坐标的 3/4 处（摘要）。
- **厂商成绩也依赖 harness**：Anthropic 修复缩放工具与 token 上限后承认此前低报（Opus 4.8 System Card §8.12.6）；Gemini 2.5 Computer Use 在 Online-Mind2Web 上官方榜单 69.0%、Browserbase 测得 65.7%，在 WebVoyager 上自报 88.9%、Browserbase 79.9%，模型卡写道 "self-reported results are difficult to compare"。
- **harness 是否通用**：OS-Symphony 与 VLAA-GUI 都发现框架增益对较弱的模型更大；Self-Harness 认为有效的 harness 设计 "inherently model-specific"（摘要）；openJiuwen 承认结论只来自单一模型与单次运行（§6）。

### 4.8 移动框架

- 方法谱系：文本 UI 表示加记忆注入（AutoDroid，158 任务成功 71.3%）→ 纯视觉工具链（Mobile-Agent）→ 多 agent、分层与自进化（Mobile-Agent-v2 / E、MobileUse）。另一支是验证器驱动：V-Droid 先枚举候选动作再由验证器选择，AndroidWorld 59.5%、每步 4.3 秒（摘要）。
- 框架与原生模型的同模型对比：Mobile-Agent-v3 在 GUI-Owl-7B 之上把 AndroidWorld 从 66.4 提到 73.3，OSWorld 从 29.4 提到 37.7（摘要）。
- 2026 年的走向：端侧化、把设备能力作为工具（PalmClaw，完成时间 −94.9%）；动作前后验证（UIAnchor）；模型与 harness 协同进化（ColorGUI）。

## 5. 混合接口：GUI 之外的通道

这是 2025–2026 年变化最大的设计问题：只走人的界面，还是把 API、代码、CLI、MCP 一起交给 agent。

- **正面证据**：
  - Beyond Browsing：WebArena 上 API agent 优于浏览 agent，混合 agent 38.9%，比纯浏览高 24 个百分点以上（摘要）；
  - AXIS：Word 任务完成时间 −65%~70%（摘要）；MCP vs HTML：每任务从 291 s 降到 50–62 s（摘要）；
  - UFO2：GUI+API 在 27 个 Office 任务上成功率 +6.1（GPT-4o）/ +8.2（o1）（表 5）；
  - CoAct-1：混合 60.76%，只用 GUI 50.68%，只用代码 35.73%（表 4）；
  - StateAct：Opus 4.8 在 OSWorld 2.0 上二值从 20.6% 到 26.9%，部分分从 54.8% 到 61.6%，单任务成本约低 9 倍（摘要）；
  - OpenGCUA：加代码执行与 harness-to-model decision transfer 后，8 个模型在 OSWorld-v2 上的平均部分分 +19.6、步数 −53.0%（摘要）；
  - 官方复跑榜前 20 名中一半使用代码动作。
- **移动端的 CLI 证据**：Beyond the GUI Paradigm 中，无移动端后训练的 CLI 编码 agent 在 AndroidWorld 71.8%、MobileWorld 51.9%，超过所有可复现的 GUI 基线；oracle CLI 能解 AndroidWorld 103/116、MobileWorld 101/117 个任务；在批量操作、多条件筛选、聚合、跨应用、隐藏设备状态五类任务上，每个 CLI agent 都胜过每个 GUI 基线，平均步数 10.7 对 18.6（摘要）。这对"AndroidWorld 测的是 GUI 能力"提出了疑问。
- **限制条件**：
  - 非推理模型加了同样的 MCP 工具反而 −5.9 个百分点，推理模型只在 23.9% 可用工具的任务中调用；"Behavior is steerable; competence is not"（Screenshots or Tools? 摘要）；
  - OSWorld-MCP 的最高工具调用率只有 36.3%（摘要）；
  - OS-Helix 报告不经训练直接加代码工具会让 GUI agent 变差，调度要靠训练内化（摘要）；
  - StateAct 的纯代码变体部分分 45.9%，低于截图基线的 54.8%（摘要）；
  - GUI vs CLI 的匹配对照中，原始 CLI 技能 48.2% 低于 GUI 59.1%，补齐技能后 CLI 达到 69.3%：GUI 的瓶颈在定位交互，CLI 的瓶颈在技能覆盖（摘要）。
- **结论**：混合接口的收益取决于两件事：模型能否判断何时切换通道，以及工具或技能的覆盖率。2026 年的方法因此把通道选择与接口本身交给模型：HCU 提供代码 / CLI、可访问性树批量动作与 GUI 三通道并防止作用于过期状态；Agent S4 让元 agent 从轨迹演化接口与使用知识，Qwen3.8-27B 在 OSWorld V2 上二值 25.9%，是固定接口的 4.7 倍（摘要）；CUAWright 只给 bash，在 Online-Mind2Web 上比 GUI 原生 harness 高 4.7%、在 Odysseys 上高 44.0%（摘要）。
- **厂商侧的同一走向**：ChatGPT agent 把视觉浏览器、文本浏览器、终端与 API 放进同一台虚拟机；GPT-5.4 把 Playwright 代码与截图键鼠合进同一个模型；Copilot Studio 把计算机使用定位为没有 API 时的工具（P§4）。

## 6. 能力放在模型还是系统

- **原生模型的主张**：UI-TARS（2025-01）称端到端模型 "outperforms" 依赖商用模型与专家提示的框架（OSWorld 24.6 对 Claude 22.0，摘要）。
- **随后的框架证据**：同一或更弱的模型加框架一再超过原生 CUA。
  - Agent S2：34.5%（50 步）；GTA1：45.2% 对 OpenAI CUA o3 的 42.9%；
  - UFO2：GPT-4o 在 WAA 上 27.9%，Operator 20.8%（§6.2）；
  - Mobile-Agent-v3：同一 GUI-Owl-7B 套上框架后 AndroidWorld 与 OSWorld 各高 7–8 个百分点。
- **2026 年的官方复跑榜**：三类各自的最高分是框架 90.19%、通用模型 85.96%、专用模型 82.56%。专用模型在 2025 年全年落后通用模型与框架（2025 年底专用模型最高 53.91%，通用模型 62.88%，框架 72.58%），2026-04-20 的 Holo3-35B-A3B（82.56%）才超过同期的通用模型与框架；开源专用模型的自报分数在 2026 下半年集中在 76–89%（§3.2）。
- **界线在消失**：
  - 前沿通用模型都内置了计算机使用，并把代码通道一起训练进去（GPT-5.4、Gemini 3.5 Flash）；
  - 原生模型也开始训练混合动作与工具（UltraCUA、OS-Helix、Qwen-UI-Agent）；
  - 框架增益仍在，但来源从"弥补定位"变成状态管理、验证与通道选择（openJiuwen、StateAct、VLAA-GUI）；
  - ColorGUI 的 model–harness co-evolution 与 Self-Harness 把"模型 × harness 协同设计"写成了方法。

## 7. 厂商系统

- **产品形态的三步**：
  1. 开发者自建 harness 的计算机使用 API：Anthropic computer use（2024-10）。
  2. 专用计算机使用模型或产品：OpenAI Operator / CUA（2025-01）、Gemini 2.5 Computer Use（2025-10，以浏览器为主，"not yet optimized for desktop OS-level control"）、Project Mariner（2024-12，Chrome 扩展）。
  3. 通用模型内置计算机使用并混合代码、终端与 API：ChatGPT agent（2025-07）、GPT-5.4（2026-03）、Gemini 3.5 Flash（2026-06）、Claude 各代模型。
- **部署形态的两极**：浏览器集成（Mariner、Claude for Chrome、ChatGPT Atlas）与企业 UI 自动化（Copilot Studio）。ChatGPT Atlas 的页面现已标注弃用。
- **OSWorld 系列的厂商数字**（各家口径不同）：
  - Claude 3.5 Sonnet 14.9%（2024-10，仅截图）→ OpenAI CUA 38.1%（2025-01）→ Claude Sonnet 4.5 61.4%（2025-09，OSWorld-Verified，100 步，4 次平均）→ Opus 4.6 72.7%（2026-02，§2.8）→ GPT-5.4 75.0%（2026-03）→ GPT-5.5 78.7%（2026-04）→ Opus 4.8 83.4%（2026-05，修复 harness 后）；
  - 2026 下半年厂商改报 "OSWorld 2.1"：Opus 5.5 页（2026-09-22）写 partial 81.8%；Fable 5.2 页（2026-11-09）在 "offline set, partial" 口径下给 Fable 5.2 89.3%、Opus 5.5 87.2%。OSWorld 2.1 未见公开论文或发布说明，同一模型在两张表里的数字不同（ISSUE-014）。
- **自述局限**：Anthropic 2024 博客写 "scrolling, dragging, zooming – currently present challenges"；OpenAI CUA 博客写 "CUA is not precise at text editing"，在陌生界面上靠试错。

## 8. 安全与隐私

### 8.1 攻击

- **注入渠道的扩展**：
  - DOM / HTML：EIA 窃取特定 PII 最高 70%（摘要）；AdvAgent 用 RL 训练黑盒对抗提示器；
  - 截图：对抗弹窗平均 86% 被点击、任务成功率降 47%，"忽略弹窗"之类的提示防御无效（Pop-up Attack 摘要）；VPI-Bench 中 CUA 最高被骗 51%、浏览器 agent 最高 100%（摘要）；
  - 移动端系统元素：AEIA-MN 伪装成通知并利用推理间隙，AndroidWorld 上最高 93%（摘要）；
  - 时间维度：Action Rebinding 的恶意 app 在 agent 推理间隙切换前台，原子动作劫持 100%、商用杀毒检出 0%（摘要）；TOCTOU 测得 OSWorld 上观察到动作的平均间隙 6.51 s；
  - 训练供应链：AgentGhost 以交互状态作后门触发器，攻击准确率 99.7%（摘要）；VisualTrap 只需约 5% 投毒数据。
- **"能力不足带来的安全"**：WASP 中攻击部分成功可达 86%，但 agent 常因能力不足没有完成攻击目标（摘要）；RedTeamCUA 区分攻击成功率与尝试率，尝试率高达 92.5%，v5 中端到端攻击成功率最高 60%（Claude 4.5 Sonnet | CUA，摘要）。能力提升会把"尝试"变成"成功"。
- **2026 年的攻击**：多步注入把目标拆成无害子步骤，最多 +31.2 点（StepJack）；针对防御的自适应攻击对 21 种防御配置平均约 92%（AdaptiveVPI）；公开竞赛 27.2 万次尝试，13 个前沿模型的成功率在 0.5%–8.5%，能力与鲁棒性弱相关（IPI Arena）。

### 8.2 有害动作

- **用户蓄意滥用**：BrowserART 显示聊天场景的拒答不能迁移到浏览器 agent，人工改写后 GPT-4o agent 尝试了 100 个有害行为中的 98 个（摘要）；SafeArena 中 GPT-4o 完成 34.7% 的有害请求；CUAHarm 中 Gemini 2.5 Pro 执行率 90%，且比 Gemini 1.5 Pro 更危险，LM 监控器平均准确率只有 77%（摘要）。
- **三类危害同场评测**：OS-Harm 在 OSWorld 上分蓄意滥用、注入、模型自发误行为三类，这一划分被广泛沿用；RiOSWorld 分别计量意图与完成；ST-WebAgentBench 区分守规完成与名义完成，前者不到后者的三分之二（摘要）。
- **输入全部善意但结果有害**：BLIND-ACT 的盲目目标导向率 80.8%；OS-BLIND 中多数 CUA 超过 90%，安全对齐 "primarily activates within the first few steps and rarely re-engages"；SEAM 的跨屏组合式危害中，agent 最多 92% 的运行仍执行了危害，"yet decline when the user states it in one sentence"（各自摘要）。

### 8.3 防御

- **四层**：
  - 模型内：LaSM 免训练放大关键层注意力；MirrorGuard 把 UI-TARS 的不安全率从 66.5% 降到 13.0%（摘要）；
  - 运行时监控：DeAction 在执行前检测偏离意图的动作，对抗设置下攻击成功率下降超过 90%（摘要）；OS-Sentinel 用形式化验证加 VLM 评审；
  - 系统级隔离与访问控制：NOVA 把 CaMeL 式双模型隔离推广到 CUA，受信规划器一次性输出含分支的完整计划，保留前沿模型最多 57% 的性能，残余风险是 Branch Steering（摘要）；CSAgent 的 OS 级策略开销 1.99%；ceLLMate 在 HTTP 层沙箱化浏览器 agent；
  - 产品层的人类确认：OpenAI 称确认机制使风险下降约 90%（Operator System Card §4.2）。
- **厂商数字不可比**：OpenAI Operator 的注入易感性 23%（无缓解 62%，只加提示 47%），o3 版 20%（§4.6、附录）；Anthropic 在浏览器场景用自适应 Best-of-N 攻击者，Opus 4.5 加改进防护后 1.4%；Opus 4.6 System Card 在更强的 GUI 攻击者下报告 200 次尝试 78.6%、加防护 57.1%（表 5.2.2.2.A）；Gemini 2.5 Computer Use 模型卡没有注入的定量数字。差异主要来自攻击者强度与分母定义。
- **防御论文与自适应评测的冲突**：DeAction、CSAgent 报告近乎完全防住，AdaptiveVPI 的自适应攻击对 21 种防御配置平均约 92%；多数防御论文没有做针对防御本身的自适应测试。

### 8.4 隐私

- 截图上云带来三类问题：直接泄露（PriMobiBench 中 VLM 抽取敏感信息最高 82.5%，画像推断约 70%）；跨应用的不当信息流（AgentCIBench 中 15 个 agent 有 11 个在超过一半场景泄露，平均 67.9%）；过度填写非必需信息（MyPhoneBench 发现数据最小化是最持久的失败）。
- 缓解集中在上云前脱敏：PriMobiBench 的遮挡方案把画像成功率降低 58%、性能损失约 8%；WebPII 在 CPU 上 20 ms 完成检测。GUIGuard-Bench 指出瓶颈在细粒度定位与判断信息是否为任务所必需。

## 9. 效率与人机交互

### 9.1 比人慢多少

- OSWorld-Human（2025）：端到端时延达数十分钟，而人类通常几分钟（摘要）；§1 的例子是 agent 12 分钟、人类不到 30 秒；规划、反思与评审调用占总时延的 76–96%（§3.1）；越靠后的步骤耗时可达开头的 3 倍，最好的 agent 也多走 2.7–4.3 倍步数（摘要）。
- ComponentBench（2026）：最快的配置仍是人类耗时的 3.7 倍（摘要）。
- cua-speedrun（2026）：在 OSWorld 上，GPT-5.6 Luna 经两种 harness、三档推理强度运行，平均任务时间 74–325 s（§3.2），原版人类参考为 111.94 s（附录 E.2），部分配置已快于人类参考；它还发现提高推理强度有时更快、更快的环境 I/O 可能让整体变慢（摘要）。两篇论文的任务子集、模型与口径都不同，不能连成一条趋势。
- Time to Ground：定位层面，简单任务已接近人类专家，小目标、复杂界面与强时限任务明显落后；开启思考后 Qwen3.5-9B 的平均时延从 0.74 s 升到 53.90 s（表 2 讨论）。
- 移动端：M3A 每任务 3.9 分钟，约为人类的 3 倍（AndroidWorld §4.2）。

### 9.2 提速方法

- 换接口或用 API 替代：AXIS（−65%~70%）、MCP vs HTML（291 s → 50–62 s）、PalmClaw（−94.9%）；
- 编译与缓存：Agent JIT 比 Browser-Use 快 10.4 倍；PreAct 把首次成功运行编译成状态机程序回放，快 8.5–13 倍；
- 投机执行：Skim 中位时延降低 33.4%；Eidolon 在模型思考时投机执行候选动作，单步加速最多 1.44 倍；
- 缓存与 token 压缩：GUI-KV 解码 FLOPs 降低 38.9%；
- 并行：MACU 在 Odysseys 上墙钟时间约快 1.5 倍；
- 副作用：时延本身也可以成为攻击目标（SlowBA）。

### 9.3 人机交互

- 逐步协作：CowPilot 中人只做 15.2% 的步骤，成功率达到 95%（摘要）。
- 按置信度求助：OS-Kairos 每步预测置信度，决定自主执行还是请人介入。
- 人在回路平台：Magentic-UI 的共同规划、共同执行、动作守卫与长期记忆。
- 后台运行与事后审计：Sidekick（30 人研究）、HANSEL、AgentTrace。经验研究发现用户对 agent 的授权范围、实际行为与残留副作用缺乏具体的心智模型，信任会随意外后果受损（Unintended Consequences、AgentTrace）。
- 人类监督能否兜底：Fine-print Injection 显示人类同样会被注入欺骗，"simple human oversight may not reliably prevent failures"（摘要）；厂商仍把确认与 watch mode 作为基础防线。这两组证据针对的失败类型不同（注入 vs 模型失误）。

## 10. 与 robot-use agent 的对应

robot-use agent（RUA）一词就是按 CUA 类比来的：Isola 的博客把 "use a robot as a tool" 与使用整台电脑并列，VIA 说 "your coding or computer-use agent is, in a sense, secretly a robot-control agent"，见 [robot-use-agent 综述](../robot-use-agent/survey.md) §0.1。下面的对应与差异，两边都有论文支撑。

- **直接的桥接工作**（P§7）：
  - Magma 用 Set-of-Mark 与 Trace-of-Mark 统一 UI 导航与机器人操作；OmniActor 用浅层共享、深层分离的 MoE 统一 GUI 与具身；
  - Game-TARS 与 UI-TARS-2 把同构的键鼠动作空间扩展到游戏，UI-TARS-2 在 15 款游戏上平均归一化得分 59.8，约为人类的 60%（摘要）；
  - CUA-as-Embodied 把具身任务渲染为软件，交给同一个 CUA 完成；
  - RT-SHCUA 把 CUA 用于无人机控制，指出时序与安全上的 "structural mismatch"，需要技能契约层（摘要）；
  - ShowUI-π 反过来把 VLA 式 flow 动作头引入 GUI，处理连续拖拽。
- **结构上的对应**（每条两边都有论文）：
  - 能力放在哪里：CUA 的"通用模型 + harness / 专用原生模型 / 组合"（§6）对应 RUA 的"agent + 接口 / 端到端 VLA / agent + 学习式低层策略"。CUA 的组合式证据（通用模型规划 + 专用定位）与 RUA 的"agent 决定做什么，执行层负责怎么动"同构。
  - 接口是一阶变量：ComponentBench（同模型换接口相差 34 个百分点）、AgentOccam 对应 RUA 的 RUIBench §5.2、Claude plays robotics（"A model's robotics score depends as much on the robot body and the control interface as on the model itself"）。
  - 代码通道：CoAct-1、StateAct、CUAWright 对应 RUA 的代码策略（CaP、CaP-X）；两边都发现纯代码不如"代码 + 原生通道"（StateAct 纯代码变体低于截图基线；RUA 中代码形式要与模型能力匹配，X-Harness §4.4）。
  - 任务级验证：VLAA-GUI 的虚假完成、StateAct 的 finish gate、openJiuwen 的动作后验证，对应 RUIBench 的 illusory completion（失败 episode 中 Claude Code 82.1%、Codex 70.9% 以完成声明结束，表 6）。
  - harness 复杂度要与模型匹配：框架增益对弱模型更大（OS-Symphony、VLAA-GUI），Agent S3 去掉 Manager 反而更好，对应 RUA 的 X-Harness §4.4 与 JustRUA。
  - 常规反馈下沉到程序：PreAct 把成功运行编译成程序回放、Agent JIT 编译任务，对应 RUA 综述 §7.1 的原则 5（X-Harness §5.3）。
- **差异**：
  - 时间：CUA 环境在 agent 思考时静止，轨迹级测试时扩展依赖从同一初始状态多次 rollout（Agent S3 §5）；机器人实时运行，四足控制约需 83 Hz，非推理模型调用约 0.2–0.4 Hz（Claude plays robotics）。RUA 一侧的若干仿真评测也在 agent 思考时暂停仿真（OpenRUA §5、Claude plays robotics、RobotWorld §7，见 RUA 综述 §7.3），与 CUA 的默认设定相同。
  - 可逆性：桌面与 web 的多数动作可以撤销或在沙箱中重置，真实 web 与物理世界一样有不可逆动作（WebDreamer 摘要；RT-SHCUA）。
  - 数据：CUA 有大规模可复位的执行环境（MAI-Gym 20,000 实例、Qwen-UI-Agent 10,000+ 并发环境），在线 RL 是 2026 年的主流训练方式；RUA 的同类规模只出现在仿真中。
  - 评测成熟度：CUA 已经有官方统一复跑的排行榜与针对评测器的审计（§2.3），RUA 的基准还在建立。

## 11. 横向趋势

1. **从定位瓶颈到推理与验证瓶颈**：SeeClick、Jedi → Agent S2 → CUADebug、VLAA-GUI、OSWorld 2.0、StateAct（§3.7）。
2. **从窄义到广义的计算机使用**：只看截图的 Anthropic computer use、OpenAI CUA、UI-TARS → GUI + 代码 / CLI / MCP 的 CoAct-1、UltraCUA、ChatGPT agent、GPT-5.4、OpenGCUA、HCU（§5）。
3. **从 SFT 到大规模在线多轮 RL**：AndroidControl 的 SFT 上限 → DigiRL、WebRL → UI-TARS-2、MAI-UI、EvoCUA-1.5、Qwen-UI-Agent；环境规模成为核心资源（MAI-Gym、Gym-Anything、CUA-Sandbox）。
4. **评测从"跑分"转向"审计评测本身"**：OSWorld-Verified、WebArena Verified、AgentRewardBench、BenchJack、PhoneBench 的检查器审计、Same Executions、AndroidWorld-Generalization。
5. **旧基准饱和后的新难度**：长程（OSWorld 2.0、Odysseys）、过程（OSWorld-Pro）、跨平台（OS-Omni、MacArena、iOSWorld）、真实应用（AndroidDaily、SaaS-Bench、PhoneBench）。
6. **harness 工程成为独立的研究对象**：openJiuwen、WebFovea、Self-Harness、Agent S4、ColorGUI；厂商承认 harness 缺陷导致低报（Opus 4.8 System Card）。
7. **移动端走向真机闭环**：Xiaomi-GUI-0、BlueLM-GUI、ColorGUI、MAI-Gym 的 mock 到真机迁移。
8. **安全评测从蓄意滥用转向善意输入下的危害与自适应攻击**：BrowserART、SafeArena → BLIND-ACT、OS-BLIND、SEAM → StepJack、AdaptiveVPI、IPI Arena。
9. **效率成为一等指标**：OSWorld-Human → cua-speedrun、Time to Ground、Whose Efficiency Counts?；PreAct、Agent JIT、Eidolon 等系统层提速。

## 12. 文献自述的开放问题

1. 旧基准高分不等于真实任务能力；前沿 agent 丢失约束、漏看中途到达的信息、猜而不问、跳过验证，在依赖隐藏状态的任务上最差（OSWorld 2.0 摘要；PhoneBench 摘要）。
2. 执行式检查器有假阴性与假阳性，基准需要 "secure by design"（AgentRewardBench；WebArena Verified；PhoneBench；BenchJack 摘要）。
3. LLM 判官与奖励模型偏宽松、一致率停在 68–70%，噪声需要显式建模（OSReward；VeriCUA；MobileJudgeBench）。
4. 训练与测试同分布、训练任务不公开，无法审计泛化（AndroidWorld-Generalization 摘要；MacArena 摘要）。
5. 静态模仿数据有天花板，"potential is currently bottlenecked by the constraints of static data scaling"（EvoCUA 摘要；UI-Oceanus 摘要；AndroidControl 摘要）。
6. 多轮 RL 的数据可扩展性、稀疏延迟奖励、环境稳定性与上下文管理（UI-TARS-2 摘要；EvoCUA-1.5 摘要；ARPO 摘要）。
7. 长程任务中的 credit assignment：结果型 GRPO 会强化成功轨迹里的错误动作，同组同奖励时优势为零（SPACE；Adaptive-Group PR）。
8. 模仿学习让 agent 不读屏（GPL 摘要）。
9. 沙箱与真实部署的分布差距：账号状态、权限弹窗、支付认证、风控（Xiaomi-GUI-0 摘要；BlueLM-GUI 摘要）。
10. 虚假完成仍是主要失败；判官只看到部分观察，会漏掉决定性证据（VLAA-GUI §6；VeriCUA）。
11. 精细操作：滚动、拖拽、缩放与文本编辑（Anthropic 2024 博客；OpenAI CUA 博客；ShowUI-π 摘要）。
12. 工具采纳缺口：模型已有更便宜的路径却从未被训练去走（Screenshots or Tools? 摘要；OSWorld-MCP 摘要）。
13. 手工接口跟不上新应用与新模型（Agent S4 摘要）；CLI 的不足主要来自技能覆盖（GUI vs CLI 摘要）。
14. 测试时扩展依赖可复位环境，真实环境中的不可逆动作使回溯不可行（Agent S3 §5；WebDreamer 摘要）。
15. 观察的时效与模态：截图之间 "blind and deaf"，感知到行动的间隔导致状态过期（AOI 摘要）。
16. harness 设计是否依赖具体模型（Self-Harness 摘要；openJiuwen §6）。
17. 防御要在自适应攻击者下评测，静态攻击集会造成虚假安全感（AdaptiveVPI 摘要；Opus 4.6 System Card §5.2.2）。
18. 安全识别没有转化为安全执行，安全对齐只在前几步生效，多 agent 拆分掩盖有害意图（SEAM 摘要；OS-BLIND 摘要）。
19. 架构隔离之后仍有 Branch Steering（NOVA 摘要）。
20. 隐私识别是隐私保护型 agent 的瓶颈（GUIGuard-Bench 摘要）。
21. 效率评测缺少可比性，速度评测存在 "reproducibility crisis"（cua-speedrun 摘要；Efficient GUI Survey 摘要）。
22. 人类监督需要低开销的界面，恢复、升级到人工与审计都还薄弱（JARVIS or Ultron §6.2；SE for GUI Agent 摘要）。
23. 厂商缺少可见的安全策略与系统评测结果（JARVIS or Ultron §6.1）。
24. CUA 直接控制物理系统时存在时序、安全与可追责性的错配（RT-SHCUA 摘要）。

## 13. 现有综述的分类对照

- **以平台 × 组件为主轴**：
  - LLM-Brained GUI Survey：平台（Web / Mobile / Computer / Cross-Platform）× 设计组件（环境、提示、推理、执行、记忆），单列 GUI agent 与 API agent 的对比（§IV-D）；
  - GUI-FM Survey：五组件框架，分类轴是输入模态（LLM vs MLLM）× 学习方式（提示 vs 训练）（§3.2）；这里的"输入模态"区分的是骨干是否多模态，不是界面通道；
  - GUI Agents Survey：基准 / 架构（感知-推理-规划-执行）/ 训练；
  - (M)LLM GUI Survey：感知、探索、规划、交互四组件；
  - OS Agents Survey：基础（环境、观察空间、动作空间、理解 / 规划 / 定位能力）→ 构建（基础模型、agent 框架）→ 评估 → 挑战。
- **以观察与动作模态为一级轴**：只有 ACU Survey（JAIR 2026）的 domain / interaction / agent 三视角，interaction 视角下分观察模态（截图、HTML）与动作模态（鼠标键盘、代码执行）。它最接近本综述的轴 A、轴 B。
- **平台专题**：Phone GUI Survey（框架 × 建模方法 × 数据集）、Mobile Agents Survey（prompt-based vs training-based）、WebAgents Survey（架构 / 训练 / 可信性）。
- **训练专题**：RL in GUI Agents（离线 / 在线 / 混合）、RL-enhanced GUI Survey（提示 / SFT / RL）。
- **安全专题**：JARVIS or Ultron（内在威胁按感知、大脑、动作组件，外在威胁按攻击类型，14 类防御）、Trustworthy GUI Survey（感知、推理、交互三层可信性）、Architecture-Lifecycle Survey（架构 × 生命周期）。
- **效率专题**：Efficient GUI Survey（观察、上下文与记忆、动作、规划侧与系统四类效率）；它把 GUI 与非 GUI 执行之间的切换当作效率机制，不是分类轴。

与本综述的差别：
- 已有综述把"能力放在模型还是系统"放在训练方式里讨论（prompt-based vs training-based）；本综述单列轴 C，并用官方排行榜的三类标注对照（§6）。
- 已有综述成书于 2024–2025 年，GUI 与 API 的混合多作为一节或一个效率机制出现；2026 年这已经是主线（§5）。
- 评测可信度在已有综述里多是"挑战"一节；本综述把它作为基准分支的主要内容（§2.3）。

## 14. 入门阅读顺序

1. **OSWorld**（P§1.1），再读 OSWorld-Verified 博客：执行式桌面评测的范式、人类基线、修基准的实际经验。
2. **WebArena** 与 **AndroidWorld**（P§1.2、P§1.3）：web 与移动的执行式评测母本。
3. **SeeAct**（P§3.1）：第一次把 web agent 拆成规划与定位分别评测，指出定位是瓶颈。
4. **AgentOccam**（P§3.1）：只对齐观察与动作空间就有 +161%，判断复杂框架是否必要的基准线。
5. **Jedi / OSWorld-G**（P§2.1）：用 OSWorld 5% → 27% 量化定位的作用。
6. **UI-TARS**（P§2.2）：原生 agent 范式的定义。
7. **Agent S2**（P§3.3）：通用模型规划 + 专用定位的组合框架，以及"规划失败已成为主要失败"的归因迁移。
8. **CoAct-1**（P§3.4）：代码即动作的清晰对照。
9. **Online-Mind2Web**（P§1.2）：换成真实任务与人工评测后结论反转。
10. **OpenCUA** 与 **UI-TARS-2**（P§2.2）：开源数据与配方，以及规模化多轮 RL 的工程方案。
11. **Agent S3**（P§3.3）：轨迹级测试时扩展首次超过人类基线，以及它依赖可复位环境的局限。
12. **OSWorld 2.0**（P§1.1）：超越人类之后的下一代难度，以及前沿 agent 的系统性失败模式。
13. **StateAct**、**Beyond the GUI Paradigm**、**Agent S4**（P§3.4）：2026 年接口问题的三种回答。
14. **openJiuwen Harness**（P§3.3）：同模型下 harness 带来的 10 个百分点。
15. 安全线：**OS-Harm**、**RedTeamCUA**、**JARVIS or Ultron**、**NOVA**（P§5、P§6）。
16. 效率线：**OSWorld-Human**、**cua-speedrun**（P§5.5）。
