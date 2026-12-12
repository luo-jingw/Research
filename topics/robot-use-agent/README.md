# robot-use-agent

RUA（robot-use agent）：基础模型 agent 通过某个接口使用机器人完成任务，类比 computer-use agent 操作电脑。覆盖 agent 交给执行层的几种产出物——程序、运动目标、语言或空间中间表示、代价与约束、奖励与环境与示教——以及对应的执行层、系统框架、harness 与接口研究、基准。重点回答四个问题：现有设计能否归纳出共同结构与原则；与人直接写机器人代码相比的优劣；与端到端 VLA / WAM 相比的优劣；code policy 与 VLA policy 之外还有哪些策略形态。

- 状态：第一轮综述完成（快照 2026-12-12）
- 最后更新：2026-12-12

## 范围

包含：
- 运行时使用：agent 在执行中写程序、发运动目标、调用技能或 VLA；
- 开发期使用：agent 写程序、奖励、环境或示教，部署的是不再调用模型的程序或小策略（robot-dev agent）；
- agent + 学习式低层策略的分层结构与中间表示接口；
- agent + 在线求解器（MPC、优化、TAMP）、agent + RL 或模仿学习训练出的小模型；
- 系统框架与中间件（ROS agent、MCP）、harness 与接口的系统研究、RUA 基准与安全；
- 人借助 agent 编程机器人的用户研究；专门训练的 RUA 模型与延迟优化。

不包含：
- 端到端 VLA / WAM 的结构与训练，只作为对照基线出现，见 [vla-wam-robustness](../vla-wam-robustness/README.md)、[vla-fast-control](../vla-fast-control/README.md)；
- agent 写字画画，见 [vla-drawing-writing](../vla-drawing-writing/README.md)；
- 纯导航的 VLN agent；与 LLM 无关的纯 RL、纯 TAMP；
- 机器人使用电脑（ROSWORLD）这类方向相反的工作，只在易混淆一节列出。

## 关键词

robot-use agent, RUA, agentic robot, agent as policy, agentic policies, code as policies, coding agent, harness, robot-use interface, MCP, ROS agent, hierarchical VLA agent, VLA as tool, orchestrator, intermediate representation, reward design, Eureka, generative simulation, robot-dev agent, task-level verification, illusory completion

## 文件

| 文件 | 内容 |
|---|---|
| [survey.md](survey.md) | 术语与范围、四轴分类、五个分支、四个问题的文献回答、趋势、开放问题、综述分类对照、阅读顺序 |
| [papers.md](papers.md) | 论文目录，199 项，按代码策略 / 直接控制 / 学习式低层 / 求解器与小模型 / 系统与基准 / 综述 / 易混淆分节 |
| `notes/` | 精读笔记（尚无） |
| `reports/` | 对外汇报材料（尚无） |

## 相关记录

- 待核实的元数据与文献间相互矛盾的结论：根目录 `issues.md` → ISSUE-013
- 候选研究方向：根目录 `opportunities.md` → OPT-024（计入实时性的受控 RUA 与 VLA 对比）、OPT-025（按构造覆盖的中间格式接口）、OPT-026（来自执行层信号的任务级验证）
