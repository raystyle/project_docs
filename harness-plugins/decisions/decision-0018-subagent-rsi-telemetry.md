---
project: harness-plugins
tags: [decision, rsi, subagent, telemetry]
---
# decision-0018: 全体系迁入子 agent 流程,遥测为 RSI 进化关键数据

**status**: accepted
**date**: 2026-12-05

## 背景

eval 试点证明子 agent 可承担评估角色(两轮抓真缺+判分 4/4);遥测三面(CC 会话/开发 span/生产)全链落 OpenObserve,可分析 hook(双道)、事件分布、token 趋势——裁判选手分离从规则变成可执行的日常。

## 决策

1. **子 agent 三角色全面化**:执行(Agent fork + worktree,写)/验证(Explore 只读,裁决)/评估(eval 子 agent,判分 SKILL)——主会话只做编排+门+裁定
2. **graph 编排验证 + AB 测试子 agent 化**:验证节点派只读子 agent,AB 的 B 侧数字必含遥测项(mcp2cli 查 cc_telemetry)
3. **遥测 = RSI 进化的关键工具和数据**:hook 遥测双道交叉验证(CC hook_execution 事件 = 外层执行状况 / harness-call hook.* span = 内部逻辑状况);RSI 三级证据自动采集——retained = 遥测时序 A/B 对比,improver = 机制变更前后同查询对比;明细分析驱动流程/skill/工具改进

## 备选

- 不迁子 agent(主会话全包):上下文污染+裁判选手不分,否决
- 引外部 orchestrator(LangGraph 形):重复造 CC 原生已备的执行器,否决(判例:flow 吸收原生工作流)

## 后果

- 正:主会话上下文预算聚焦编排裁定;验证独立性程序化;RSI 从自评变实测
- 负:子 agent 派单成本(brief 要写全,反孤岛纪律);eval 全量跑的 token 成本(裁定:留 audit 常态,skill 变更时跑对应)

## 关联

[[six-concept-vocabulary]] · [[concept-system-complete]] · [[subagent-workflow-comparison]] · [[telemetry-capability-assessment]]
