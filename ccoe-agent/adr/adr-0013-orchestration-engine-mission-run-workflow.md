---
name: adr-0013-orchestration-engine-mission-run-workflow
title: ADR-0013 编排引擎 mission_run(拓扑波次机械编排 + ctx.agent 派单)——设计注 [accepted 2026-12-11;rev-3 根基翻转 2026-12-11 晚]
status: accepted
date: 2026-12-11
tags: [adr, ccoe-agent, orchestration, workflow, mission-dag, blackboard, accepted, gate, j-16, relate, graph-truth]
---

# ADR-0013 编排引擎:`mission_run` workflow(设计注)

> **状态口径**:`accepted` —— owner 已过审 2026-12-11;**rev-3(2026-12-11 晚)根基翻转后仍 accepted**(owner 四问裁,见 §〇.6)。
> **本注主轴(rev-3)**:**持久根基 = relate 图真源** —— 不再要求 workflow runtime 断电续跑;J-16 闸(原 §〇)从「前置阻塞」降级为「背景知识」。owner 原话:「用 https://github.com/relatedb/relate 做一个 mcp 不就完了么」。
> **W19 原文(派单转述,非 vault 真源)**:「编排引擎:`mission_run` workflow(主 agent 侧,DAG 形子 agent 调用默认路径)——use workflow body 读 `mission_dag`→拓扑波次(依赖图机械编排)→`ctx.agent()` 派单(子会话)→黑板汇流→DAG 回写;先 ADR 设计注过审,试运行后才切默认」。

## 〇.6 rev-3 根基翻转(2026-12-11 晚,owner 四问裁)

> **触发**:owner 指出 J-16 闸的整个前提(「必须依赖 workflow runtime 断电续跑」)是自设的——状态真源可以放在我们自己控的 relate 图里,runtime 死活不再承重。

**owner 四问裁(2026-12-11 晚,AskUserQuestion 全答)**:

| 问 | 裁定 |
| --- | --- |
| 持久根基 | **图真源+幂等驱动**(替代 runtime 持久):状态真源=relate 图,workflow 只当驱动器,死了重跑,幂等从断点续;J-16 阻塞消解 |
| MCP 形态 | **relate serve --mcp**(自带 MCP 面,`--mcp stdio|PORT`;不用自写 MCP server) |
| 黑板写入 | **黑板进图**(BlackboardEntry :ATTACHED_TO 节点,单真源) |
| 推进方式 | **改 ADR+建骨架(当晚)**:mission_run 工具第一版当场落地 |

**翻转后的架构(§二 主链五段不变,承重面换)**:

```
状态真源:relate 图(MissionNode.status = 断点)
驱动器:mission_run workflow(死了重跑,幂等)
  重入三幂等:
    ① 重入先读图:done 节点不重派(settled Dispatch 差分)
    ② CAS 状态转移:前态不符即拒(单语句原子,防跳步/双写/竞态)
    ③ 黑板/派单记账 MERGE 幂等键(run+nodeId)
持久面:agent/memory/relate-graphs/missions.rl(serve --http 2190,Basic auth,凭据金库)
```

**J-16/闸1/J-17 的地位变化**:
- **J-16**(dev 形零持久):仍成立,但只约束「dev 形跑通 ≠ 恢复结论」——现在我们本来也不依赖 run 级恢复,**不再阻塞任何实现**;
- **闸 1(生产形定性)**:从「实现前置」降级为**背景知识件**(探针已半程实测:生产形 = Nitro + local world SQLite `.eve/.workflow-data/world.db`,kill -9 后 world.db 留盘;恢复语义未完测,但已无关紧要——见 §〇.7 探针残留);
- **J-17 号**:取消预留(不再立号——定性件降级,无判例体量)。原 §〇.5 删除。

## 〇.7 闸1 探针残留(半程实测,归档为背景知识)

2026-12-11 晚受控探针(/tmp/eve-probe,eve build + eve start,local world):
- 生产形 runId = `wrun_ULID` 真实体(非 dev 的 `wrun_in_process_*` 内存壳)✅;
- kill -9 后 `.eve/.workflow-data/world.db`(290KB)留盘,run 状态确实持久 ✅(① 有);
- 恢复语义(重启后续跑到 sleep-end?)**未完测**(owner 中断「用 relate 不就完了」,探针降级,不再需要)。生产形恢复语义若日后要定量,重跑 §〇.4.1 runbook;现在不挂账。

## 〇、~~前提:J-16 定性闸~~(rev-3 已降级,保留原文供考古)

> **rev-3 注**:本节在 rev-1/2 是全文前置闸(「持久层定性未过前只到设计承诺」)。rev-3 根基翻转后,**「持久层」的语义从「workflow runtime 的 run 持存」改为「relate 图的显式回写」**——后者我们自己控、已实测(CAS/幂等/黑板全绿),故本闸解除。原文要点存档:dev 形 workflow 是进程内内存 shim(J-16,仓内 judgements L252),run 状态不跨进程死存活;容错设计原被迫押注 runtime 持久答案,现改为不依赖。

## 〇.3 ~~未过闸期间的禁令~~(rev-3:三闸重定义)

原三闸(定性→试运行→切默认)基于「runtime 持久未定性」。rev-3 后:

| 闸(rev-3) | 内容 | 判据 |
| --- | --- | --- |
| **闸 1' 活体冒烟** | ✅ 已过(2026-12-11 晚):createMission/readGraph/waveOrder/casStatus/writeBlackboard/recordDispatch 全绿(波次 `[a]→[b,c]→[d]`、CAS 拒跳步拒双写、MERGE 幂等);typecheck+gate 4/4 | 本档记录 + 仓内 commit |
| **闸 2' 真派单试运行** | mission_run 在真 dev 会话跑一张真图(ctx.agent() 真派单到十岗);双轨:默认仍手工,mission_run 只显式触发 | 同 rev-1 闸 2(重入副作用计数=1、run↔节点↔子会话可对账) |
| **闸 3' 切默认** | owner 批 + 回退路径(手工派单改开关即回) | 同 rev-1 闸 3 |

原 §〇.3 四禁令(不落实现/不切默认/不拿 dev 形当生产结论/不加旁路):第 1 条**解除**(rev-3 裁定当场建骨架);第 2 条**保留**(双轨至闸 3');第 3 条**弱化**(无 run 级恢复依赖面,dev 形只测「编排逻辑对」——这本来就是我们唯一要的);第 4 条**保留**(旁路仍禁)。

## 一、背景

(不变)现状:根 = orchestrator,子面干活;`mission_dag` 编排归 commander,子 agent 只有 view/report。四痛点:就绪判定靠读、派单靠手、汇流靠自觉、回写不可审计。**rev-3 增补第五痛点:run 状态原本只活在会话轨迹里,断了就不可续——图真源直接消灭这一条。**

## 二、决策(五段主链;rev-3 承重面换)

**裁定:`mission_run` = 一个 eve workflow body(`defineWorkflowTool`),五段主链;状态真源 = relate 图;runtime 恢复能力不是依赖。**

| # | 段 | 机制 | rev-3 变化 |
| --- | --- | --- | --- |
| 1 | 读图 | 读 relate 图一次快照(MissionNode+DEPENDS_ON+result 摘要) | ~~mission_dag_view~~ → 图真源 HTTP 读 |
| 2 | 拓扑波次 | Kahn 分层;有环即拒;上游 failed ⇒ 传递下游不派(不持久化 blocked,免第二真源) | 波次逻辑不变 |
| 3 | ctx.agent() 派单 | 每节点一子会话;派单包 = 节点id+验收口径+上游摘要;显式并发上限(分批) | 不变 |
| 4 | 黑板汇流 | **BlackboardEntry :ATTACHED_TO 节点,落图**(裁定:黑板进图) | 原引用既有黑板面 → 现在黑板=图属性 |
| 5 | DAG 回写 | **CAS 状态转移**(前态不符即拒);只写本 run 派出节点 | 原幂等要求 → 现在图侧 CAS 硬保证 |

**约束性条款(rev-3)**:
1. body 无决策权(图形状/验收/失败处置归 commander/owner);无人值守不用 ctx.ask;
2. 单一编排面(同图并发 run = 拒——CAS 天然防,两个 run 派同一节点只有一个 pending→running 成功);
3. ~~回写幂等依赖 ④ 回放语义~~ → **回写幂等由图侧 CAS 自证**(实测绿),不再依赖任何 runtime 语义;
4. 不做轮询 sleep。

**新增(rev-3)**:
5. **写面单点**:图的形状(建图/改边)只走 mission_create(commander/owner);mission_run 只改状态属性——形状与状态分权;
6. **凭据零进图**:派单包只有节点id/口径/摘要;serve 密钥走 env+金库,不进 Cypher 不进日志。

## 三、备选方案(rev-3 增补)

| 方案 | 裁定 | 理由 |
| --- | --- | --- |
| **G. relate 图真源+幂等驱动(rev-3 本案)** | **采** | 持久面自己控;MCP 面白拿(serve --mcp);J-16 无关化;黑板/DAG/派单单真源 |
| H. 自写 MCP server 包 relate | 否 | relate serve 自带 MCP 面(stdio/PORT),自写=重复造轮 |
| ~~B 候选(待持久层定性)~~ | rev-3 已定性(见上) | — |
| A(手工,回退)/C(外部编排器)/D(子面互编排)/E/F(顺序倒置) | 不变 | 同 rev-1/2 |

## 四、后果

**正向**:rev-1 四正向全保留 + **断点续跑不依赖 runtime**(进程死=重跑 mission_run,图上是断点);**黑板/派单/状态单真源可审计**(全在图,一条 Cypher 查全史);**MCP 面白拿**(子 agent 可经 relate MCP 直读图——未来闸 2' 可验)。

**负向/挂账**:
1. **新增运维件**:relate serve 常驻(2190 口,vault 凭据)——挂 watchdog 族(新失效面:serve 死 = mission_run 降级「图不可读」报错,不崩溃);
2. 闸 2' 未跑:真派单链(ctx.agent → 十岗)未活体验;
3. 并发上限预算面(同 rev-1);
4. **JSON dag-store 双轨期**:既有 mission_dag(JSON 文件)与图真源并存,按图逐步迁(旧图不搬,新 mission 走图;JSON 面自然退役);
5. 调试面:run 级可观测靠 Dispatch 节点(run+nodeId+responseStatus 可查)。

## 五、边界

- mission_dag(JSON 工具)语义不变(旧面保留);**新 mission 默认走图真源**;
- 不改子 agent 工具面(mission_dag_report 旧面照旧;子 agent 经 ctx.agent 收到派单,不直接写图——回写归 body);
- 凭据纪律:RELATE_HTTP_PASSWORD 金库零回显;Cypher 参数化(无注入面);
- J-16 仍按编号引用(仓内真源),J-17 **取消预留**。

## 六、实测 / 转述分栏(rev-3 更新)

| 项 | 归类 |
| --- | --- |
| relate serve HTTP 契约(db=neo4j, Basic auth, statement 字段,参数化, counters) | **实测**(2026-12-11 晚,scratch 库) |
| CAS 条件 SET(拒跳步/拒双写)、MERGE 幂等、波次 [a]→[b,c]→[d]、依赖校验 | **实测**(smoke-1 图,全绿) |
| relate 自带 MCP 面(--mcp stdio|PORT, --read-only) | **实测**(CLI help + serve 起,stdio 面未深用) |
| 生产形 runId 真 workflow 体 + world.db 落盘(kill -9 后留) | **实测**(/tmp/eve-probe 半程) |
| 生产形恢复语义(重启续跑) | **未完测且不再需要**(rev-3 无 run 级恢复依赖) |
| ctx.agent() 在 workflow body 可用、outputSchema/result 三态 | **实测(文档级+主仓既有用法)**;真派单活体=闸 2' |
| J-16 dev 零持久 | 判例(仓内 L252) |

## 七、待办(交接面,rev-3)

1. ~~owner 审本稿~~ 已过审(rev-1/2);**rev-3 四问裁已落**(2026-12-11 晚);
2. ~~探针实测件~~ 降级归档(§〇.7),不再挂 roadmap;
3. **闸 2'(真派单试运行)**:dev 会话真跑 mission_run(小图,单波/两波)——排夜窗后;
4. roadmap W19 勾账(图真源形收口);W19.1 降级件在 roadmap 侧同步改口径;
5. relate serve 常驻化挂 watchdog(或 launchd)——夜窗后与 watch 面一起收。

## 修订 / 沿革

| rev | 日期 | 变更 | 依据 |
| --- | --- | --- | --- |
| rev-1 | 2026-12-11 | 初稿:§〇 J-16 前提置顶 + §二 五段主链 + 三闸 | W19 派单 |
| rev-2 | 2026-12-11 | 过审收尾:owner 三问裁(J-16 只定 dev 形/放宽分支预案/J-17 预留) | owner 三问裁 |
| rev-3 | 2026-12-11 晚 | **根基翻转**:持久真源 = relate 图(serve HTTP/MCP),runtime 恢复能力不再是依赖;J-16 闸降级背景知识;J-17 取消;§〇.3 三闸重定义(闸1' 活体冒烟已过);§二 表格 rev-3 列;新增方案 G/H;§六/§七 同步;骨架已落地(agent/lib/mission-graph-lib.ts + agent/tools/mission_run.ts + mission_create.ts + scripts/relate-mission-serve.sh,smoke 全绿) | **owner 四问裁**(「用 relate 做一个 MCP 不就完了么」) |

## 关联

- 体系口径:[[eve-agent/development-lessons]] · [[ccoe-agent/adr/adr-0003-file-bus-hook-messaging]]
- workflow API 先例:[[ccoe-agent/research/ssh-mcp-precedent]] · [[ccoe-agent/adr/adr-0006-remote-subagent]]
- J-16 真源:仓内 `ccoe-agent/docs/judgements.md` L252;索引 [[ccoe-agent/judgements/README]]
- 闸/边界同族:[[ccoe-agent/adr/adr-0012-openwrt-host-onboarding]] §三 · [[ccoe-agent/adr/adr-0010-selfmodify-constrained]]
- 索引:[[ccoe-agent/adr/README]] · [[ccoe-agent/judgements/README]]
