# computer-use-agent

CUA（computer-use agent）：基础模型 agent 操作电脑、网页或手机完成数字任务。它可以只走人的界面（截图、鼠标、键盘、触控），也可以利用可访问性树、DOM 等结构，或者在 GUI 之外加上 API、shell、代码与 MCP 工具。本方向覆盖六部分：
- 基准与评测可信度；
- GUI 定位与原生端到端模型、训练数据、强化学习、奖励模型与世界模型；
- 基于现成模型的框架与 harness；
- GUI 与程序化接口的混合；
- 厂商系统；
- 安全、隐私、效率与人机交互。

另有一节与 robot-use agent 对照。

- 状态：第一轮综述完成（快照 2026-12-17）
- 最后更新：2026-12-17

## 范围

包含：
- 桌面、web、移动与跨平台的 CUA 基准、评测方法、评测审计与环境基础设施；
- GUI 定位模型、原生端到端 agent 模型、训练数据、在线与多轮强化学习、奖励模型、验证器与世界模型；
- agent 框架与 harness：规划与定位分解、记忆与技能、多 agent、测试时扩展；
- GUI 与 API / 代码 / CLI / MCP 混合的接口；
- 厂商系统的公开文档（博客、系统卡、模型卡）；
- 攻击、有害动作、防御、隐私、效率与人机交互；
- 与游戏、具身控制的桥接工作。

不包含：
- agent 使用机器人，见 [robot-use-agent](../robot-use-agent/README.md)；
- 软件工程 agent、纯函数调用 tool use、深度检索 agent，只作对照；
- 与基础模型无关的传统 RPA 与 GUI 测试脚本。

## 关键词

computer-use agent, CUA, GUI agent, OS agent, web agent, mobile agent, GUI grounding, native agent model, OSWorld, OSWorld-Verified, WebArena, AndroidWorld, ScreenSpot-Pro, accessibility tree, set-of-mark, planner-grounder, harness, hybrid action space, MCP, code as action, multi-turn RL, process reward model, GUI world model, test-time scaling, prompt injection, false completion

## 文件

| 文件 | 内容 |
|---|---|
| [survey.md](survey.md) | 术语与范围、五轴分类、基准与评测、模型与训练、框架与 harness、混合接口、厂商系统、安全与效率、与 RUA 的对应、趋势、开放问题、综述对照、阅读顺序 |
| [papers.md](papers.md) | 论文目录，370 项，分基准 / 模型与训练 / 框架 / 厂商文档 / 安全效率与人机交互 / 综述 / 桥接 |
| `notes/` | 精读笔记（尚无） |
| `reports/` | 对外汇报材料（尚无） |

## 相关记录

- 待核实的元数据、口径冲突与文献间相互矛盾的结论：根目录 `issues.md` → ISSUE-014
- 候选研究方向：根目录 `opportunities.md` → OPT-027（用近似正确终态审计判官与奖励模型）、OPT-028（接口通道选择的训练与评测）、OPT-029（CUA 的实时性与不可暂停环境）
