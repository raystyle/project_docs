---
project: harness-plugins
tags: [research, subagent, workflow, graph]
---
# CC 子 agent 动态工作流 × graph 闭环:业界对照(2026-12-05)

## 三大先例(README 实读)

- **LangGraph 45.8k**:图运行时——节点/边/**条件路由**(conditional_edges 按状态选下节点)/checkpointer 持久化(中断恢复)/子图嵌套。流程即图,状态在边间流(state 通道)。
- **deepagents 31.8k**(LangChain,README 自承『Inspired by Claude Code』):电池齐 harness——sub-agents(隔离上下文)/规划工具/上下文摘要与 offload/持久记忆/human-in-the-loop(工具调用前审批)/skills 按需加载/任意 MCP。
- **deer-flow 86k**(ByteDance):长程 SuperAgent——沙盒+记忆+工具+skill+子 agent+消息网关。

## 对照矩阵(我们 vs 三先例)

| 能力 | LangGraph | deepagents | deer-flow | 我们 |
|---|---|---|---|---|
| 图编排 | 节点/边/子图 | 隐式(plan 循环) | 任务图 | flow DAG ✓ |
| 状态持久 | checkpointer | memory 后端 | 记忆 | flows.db ✓ |
| 条件路由 | ✓ conditional_edges | plan 重排 | ✓ | ✗ deps 静态 |
| 节点间数据流 | state 通道 | 消息 | 消息 | ✗ note 纯文本 |
| 子 agent 隔离 | 子图 | ✓ 隔离上下文 | ✓ | ✓ Agent fork/worktree |
| 规划 | — | ✓ 显式 planning 工具 | ✓ | 模板静态 ✗ |
| 人审 | interrupt | ✓ 工具前审批 | — | ✓ HOLD 裁定点 |
| 程序门禁 | —(外部 CI) | — | — | ✓✓ lint 双时点+收轮验 |
| 遥测 | LangSmith | LangSmith | — | tlm ✓(子 agent 面缺) |
| MCP | ✓ | ✓ | ✓ | ✓ 4 server |

## 四个真差距(裁定后落)

1. **动态路由**:fail 节点后按状态选路(重试 vs 升级 vs 中止)——LangGraph conditional_edges 同形;我们 deps 全静态,fail 只能整轮停
2. **节点产物结构化**:flow done 的 note 是自由文本,LangGraph state 是结构化通道——节点间传"产物引用"(vault 路径/文件清单)而非叙述
3. **运行时改图**:deepagents 的 planning 是 agent 自己重排任务;我们模板进 git 不可动(设计取舍:静态=可审计;动态=敏捷)——**判例:折中形 = 模板静态 + run 级豁免记录**(fail 后 flow fail note 记路径偏移,不真改图)
4. **子 agent 遥测**:子 agent 无 span(只有主命令有)——telemetry 面扩子 agent 形(CC Agent 工具是主会话进程内,span 属性带 subagent 标记即可)

## 判定

门禁与程序验(我们独有优势)业界三先例全缺;四差距中 1/2 是真功能缺口,3 是设计取舍(折中已给),4 是覆盖面缺口。
