---
name: adr-0013-orchestration-engine-mission-run-workflow
title: ADR-0013 编排引擎 mission_run(拓扑波次机械编排 + ctx.agent 派单)——设计注 [accepted 2026-12-11;rev-4 嵌入式切形 2026-12-11 深夜]
status: accepted
date: 2026-12-11
tags: [adr, ccoe-agent, orchestration, workflow, mission-dag, blackboard, accepted, j-16, relate, graph-truth, embedded]
---

# ADR-0013 编排引擎:`mission_run` workflow(设计注)

> **状态口径**:`accepted` —— owner 已过审 2026-12-11;rev-3(根基翻转)/ rev-4(嵌入式切形)后仍 accepted。
> **本注主轴(rev-4)**:**持久根基 = relate 嵌入式目录 store 图真源,主 agent 读写、子 agent 只读共享**——不开服务,免常驻免凭据免新失效面。
> **W19 原文(派单转述,非 vault 真源)**:「编排引擎:`mission_run` workflow(主 agent 侧,DAG 形子 agent 调用默认路径)——use workflow body 读图→拓扑波次(依赖图机械编排)→`ctx.agent()` 派单(子会话)→黑板汇流→DAG 回写;先 ADR 设计注过审,试运行后才切默认」。

## 〇.8 rev-4 嵌入式切形(2026-12-11 深夜,owner paste 裁)

> **触发**:rev-3 落地 serve 形(HTTP 2190 + vault 凭据)后,owner paste 给出更简形:「嵌入式 + 目录 store,主 agent 读写,子 agent 只读,不开服务」。

**实测证实 paste 的并发声称(三方吻合:两份 paste + 并发实验)**:
- relate 原生并发模型(类型头原文):「One writer process per database; `readOnly: true` allows any number of readers」;
- 跨进程并发实测:写者进程持写 + 只读进程同时读到已提交数据 ✅;
- 只读句柄写被引擎拒:`WriteOnReadOnlyAccessDatabase` ✅(引擎级防线,不是约定);
- 同进程写者+只读读者并存(dev 形根/子同进程即此形)✅。

**rev-3 → rev-4 项**:

| 面 | rev-3(serve 形) | rev-4(嵌入式) |
| --- | --- | --- |
| 传输 | HTTP Query API v2(fetch) | 进程内 `Database.open`(目录 store) |
| 常驻件 | relate serve(2190,watchdog 新账) | **无**(免运维件) |
| 凭据面 | RELATE_HTTP_* 三键金库+Basic auth | **无**(引擎级 readOnly 拒写,不靠凭据) |
| 失效面 | serve 死=图不可读 | 图库文件即真源(随仓目录持久) |
| 子 agent 读面 | (规划中 MCP 直连) | **mission_graph_read 工具已铺十一子 agent** |
| store | missions.rl 单文件 | `agent/memory/relate-graphs/missions` 目录(env RELATE_MISSION_STORE 可覆写) |

**退役清单(rev-4 执行)**:relate-mission-serve.sh 删;RELATE_HTTP_* 三键金库清除;dev-with-vault-env.sh 注出面还原(嵌入式无 env 凭据需求);serve 冒烟知识保留在 §六(若日后再要网络面,契约已实测)。

**写权面(rev-4 明确)**:主进程 mission-graph-lib 全局单例持写句柄(roadmap_dag 同形);子 agent 的 mission_graph_read 开 readOnly 句柄——**写权靠引擎拒 + 工具面只读,双层**;mission_run 的状态回写仍全归 body(CAS),子 agent 汇报走派单回复不写图。

## 〇.6 rev-3 根基翻转(2026-12-11 晚,owner 四问裁)

> **触发**:owner 指出 J-16 闸的整个前提(「必须依赖 workflow runtime 断电续跑」)是自设的——状态真源放在我们自己控的 relate 图里,runtime 死活不再承重。owner 原话:「用 https://github.com/relatedb/relate 做一个 mcp 不就完了么」。

**owner 四问裁(rev-3)**:持久根基=图真源+幂等驱动 / MCP 形态=relate serve --mcp(rev-4 升级为嵌入式+子 agent 工具面) / 黑板进图 / 当晚建骨架。

```
状态真源:relate 图(MissionNode.status = 断点)
驱动器:mission_run workflow(死了重跑,幂等)
  重入三幂等:
    ① 重入先读图:done 节点不重派(settled Dispatch 差分)
    ② CAS 状态转移:前态不符即拒(单语句原子,防跳步/双写/竞态)
    ③ 黑板/派单记账 MERGE 幂等键(run+nodeId)
持久面:agent/memory/relate-graphs/missions(嵌入式目录 store)
```

**J-16/闸1/J-17 的地位变化(rev-3 起)**:
- **J-16**(dev 形零持久):仍成立,但只约束「dev 形跑通 ≠ 恢复结论」——现在不依赖 run 级恢复,**不再阻塞任何实现**;
- **闸 1(生产形定性)**:降级为**背景知识件**(探针半程实测:生产形 runId 真 workflow 体 + world.db kill -9 后留盘;恢复语义未完测也不再需要);
- **J-17 号**:取消预留。

## 〇.7 闸1 探针残留(半程实测,归档为背景知识)

2026-12-11 晚受控探针(/tmp/eve-probe,eve build + eve start,local world):
- 生产形 runId = `wrun_ULID` 真实体(非 dev 的 `wrun_in_process_*` 内存壳)✅;
- kill -9 后 `.eve/.workflow-data/world.db`(290KB)留盘,run 状态确实持久 ✅(① 有);
- 恢复语义(重启后续跑到 sleep-end?)**未完测**(owner 中断「用 relate 不就完了」,探针降级)。日后要定量重跑原 runbook;现在不挂账。

## 〇.3 三闸(rev-3 重定义;rev-4 判据已过半)

| 闸 | 内容 | 判据 | 状态 |
| --- | --- | --- | --- |
| **闸 1' 活体冒烟** | lib 全链冒烟 | 波次/CAS 拒跳步拒双写/黑板/派单幂等;typecheck+gate | ✅ 已过(rev-3 serve 形;**rev-4 嵌入式重跑亦全绿**+同进程写读共存+引擎拒写+负控) |
| **闸 2' 真派单试运行** | dev 会话真跑 mission_run(ctx.agent() 真派单到十岗);双轨:默认仍手工 | 重入副作用计数=1、run↔节点↔子会话可对账 | 待(排夜窗后) |
| **闸 3' 切默认** | owner 批 + 回退路径(手工派单改开关即回) | — | 待 |

原 §〇.3 四禁令:第 1 条解除(rev-3);第 2 条保留(双轨至闸 3');第 3 条弱化(无 run 级恢复依赖面);第 4 条保留(旁路仍禁)。

## 一、背景

现状:根 = orchestrator,子面干活;`mission_dag` 编排归 commander,子 agent 只有 view/report。四痛点:就绪判定靠读、派单靠手、汇流靠自觉、回写不可审计。**rev-3 增补第五痛点:run 状态原本只活在会话轨迹里,断了就不可续——图真源直接消灭这一条。**

## 二、决策(五段主链;rev-4 承重面)

**裁定:`mission_run` = 一个 eve workflow body(`defineWorkflowTool`),五段主链;状态真源 = relate 嵌入式图;runtime 恢复能力不是依赖。**

| # | 段 | 机制 |
| --- | --- | --- |
| 1 | 读图 | 读 relate 图一次快照(MissionNode+DEPENDS_ON+result 摘要);嵌入式写句柄单例 |
| 2 | 拓扑波次 | Kahn 分层;有环即拒;上游 failed ⇒ 传递下游不派(不持久化 blocked,免第二真源) |
| 3 | ctx.agent() 派单 | 每节点一子会话;派单包 = 节点id+验收口径+上游摘要;显式并发上限(分批) |
| 4 | 黑板汇流 | **BlackboardEntry :ATTACHED_TO 节点,落图**(裁定:黑板进图) |
| 5 | DAG 回写 | **CAS 状态转移**(前态不符即拒);只写本 run 派出节点 |

**约束性条款(rev-4)**:
1. body 无决策权(图形状/验收/失败处置归 commander/owner);无人值守不用 ctx.ask;
2. 单一编排面(同图并发 run 拒——CAS 天然防);
3. 回写幂等由图侧 CAS 自证(实测绿),不依赖任何 runtime 语义;
4. 不做轮询 sleep;
5. **写面单点**:建图/改边只走 mission_create(commander/owner);mission_run 只改状态属性——形状与状态分权;
6. **子面只读**:子 agent 写图被引擎拒(readOnly)+工具面只读,双层防线;子 agent 汇报走派单回复,回写归 body;
7. 凭据零进图(嵌入式后连凭据面都消了);Cypher 参数化(无注入面)。

## 三、备选方案

| 方案 | 裁定 | 理由 |
| --- | --- | --- |
| **G. relate 图真源+幂等驱动(rev-3 裁,rev-4 定形)** | **采** | 持久面自己控;J-16 无关化;黑板/DAG/派单单真源;嵌入式零运维件 |
| G'**传输面二选**(rev-3 serve HTTP / rev-4 嵌入式) | **嵌入式**(rev-4) | 免常驻免凭据免 watchdog 账;主仓 roadmap_dag 同形先例;serve 契约已实测留档,日后要网络面随时可切 |
| H. 自写 MCP server 包 relate | 否 | relate 自带 MCP 面(serve --mcp);rev-4 后连 serve 都不用 |
| A(手工,回退)/C(外部编排器)/D(子面互编排)/E/F(顺序倒置) | 不变 | 同 rev-1/2 |

## 四、后果

**正向**:rev-1 四正向 + 断点续跑不依赖 runtime + 黑板/派单/状态单真源可审计 + **零新增运维件**(嵌入式)+ 子 agent 只读面已铺(十一岗 mission_graph_read)。

**负向/挂账**:
1. ~~relate serve 常驻 watchdog 账~~ rev-4 消除(嵌入式无服务);
2. 闸 2' 未跑:真派单链未活体验(排夜窗后);
3. 并发上限预算面(同 rev-1);
4. JSON dag-store 双轨期:旧 mission_dag(JSON)与图真源并存,旧图不搬,新 mission 走图,JSON 面自然退役;
5. 嵌入式目录 store 写者独占:若未来多进程都要写(如多个独立 dev 实例同图),需回落 serve 形——单 writer 是约束不是缺陷(与「单一编排面」条款同向)。

## 五、边界

- mission_dag(JSON 工具)语义不变;新 mission 默认走图真源;
- 子 agent 工具面:mission_graph_read(只读)+ 既有 mission_dag_view/report(旧面)并存;
- J-16 按编号引用(仓内真源),J-17 取消;
- 图库目录 `agent/memory/relate-graphs/` 不进 git(运行数据)。

## 六、实测 / 转述分栏(rev-4 更新)

| 项 | 归类 |
| --- | --- |
| 嵌入式一写多读并发(跨进程 + 同进程)+ 只读句柄写被引擎拒(WriteOnReadOnlyAccess) | **实测**(2026-12-11 深夜,目录 store 并发实验) |
| 嵌入式 lib 冒烟:波次 [a]→[b,c]→[d]/CAS 拒跳步拒双写/依赖校验/黑板/派单 MERGE 幂等/负控(不存在面) | **实测**(smoke-embed-1,全绿) |
| mission_graph_read 工具:单节点/全图/黑板/负控 | **实测**(同上) |
| relate serve HTTP 契约(db=neo4j, Basic auth, statement 字段,参数化) | **实测**(rev-3 scratch;rev-4 退役留档) |
| 生产形 runId 真 workflow 体 + world.db 落盘(kill -9 后留) | **实测**(/tmp/eve-probe 半程) |
| 生产形恢复语义 | **未完测且不再需要** |
| ctx.agent() workflow body 可用 | 文档级+主仓既有用法;真派单活体=闸 2' |
| J-16 dev 零持久 | 判例(仓内 L252) |

## 七、待办(交接面,rev-4)

1. rev-3/rev-4 owner 裁均已落(四问裁 + paste 嵌入式裁);
2. ~~探针实测件~~ 归档(§〇.7);
3. **闸 2'(真派单试运行)**:dev 会话真跑 mission_run 小图(单波/两波)——排夜窗后;含子 agent mission_graph_read 活体验;
4. roadmap W19 勾账(图真源嵌入式形收口);W19.1 降级件同步改口径;
5. ~~serve 常驻化~~ rev-4 消除(无服务面)。

## 修订 / 沿革

| rev | 日期 | 变更 | 依据 |
| --- | --- | --- | --- |
| rev-1 | 2026-12-11 | 初稿:§〇 J-16 前提置顶 + §二 五段主链 + 三闸 | W19 派单 |
| rev-2 | 2026-12-11 | 过审收尾:owner 三问裁(J-16 只定 dev 形/放宽分支预案/J-17 预留) | owner 三问裁 |
| rev-3 | 2026-12-11 晚 | **根基翻转**:持久真源 = relate 图;J-16 闸降级;J-17 取消;骨架落地(serve HTTP 形) | owner 四问裁(「用 relate 做一个 MCP 不就完了么」) |
| rev-4 | 2026-12-11 深夜 | **嵌入式切形**:serve 退役,目录 store 一写多读(引擎级 readOnly 拒写);mission_graph_read 铺十一子 agent;RELATE_HTTP 凭据清零;§〇.8 新增 | owner paste 裁(「嵌入式 + 目录 store,主 agent 读写,子 agent 只读」) |

## 关联

- 体系口径:[[eve-agent/development-lessons]] · [[ccoe-agent/adr/adr-0003-file-bus-hook-messaging]]
- workflow API 先例:[[ccoe-agent/research/ssh-mcp-precedent]] · [[ccoe-agent/adr/adr-0006-remote-subagent]]
- J-16 真源:仓内 `ccoe-agent/docs/judgements.md` L252;索引 [[ccoe-agent/judgements/README]]
- 闸/边界同族:[[ccoe-agent/adr/adr-0012-openwrt-host-onboarding]] §三 · [[ccoe-agent/adr/adr-0010-selfmodify-constrained]]
- 索引:[[ccoe-agent/adr/README]] · [[ccoe-agent/judgements/README]]
