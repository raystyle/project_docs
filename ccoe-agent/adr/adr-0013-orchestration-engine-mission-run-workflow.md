---
name: adr-0013-orchestration-engine-mission-run-workflow
title: ADR-0013 编排引擎 mission_run(拓扑波次机械编排 + ctx.agent 派单)——设计注 [accepted;闸2' PASS + 闸3' 批准 2026-12-11 深夜]
status: accepted
date: 2026-12-11
tags: [adr, ccoe-agent, orchestration, workflow, mission-dag, blackboard, accepted, j-16, relate, graph-truth, embedded, gate2-passed]
---

# ADR-0013 编排引擎:`mission_run` workflow(设计注)

> **状态口径**:`accepted`;闸2' 已 PASS(2026-12-11 深夜实测),闸3'(切默认)**owner 已批**(「继续 可以」2026-12-11 18:47),切换执行带夜窗豁免。
> **本注主轴(rev-4)**:持久根基 = relate 嵌入式目录 store 图真源,主 agent 读写、子 agent 只读共享——不开服务,免常驻免凭据免新失效面。
> **W19 原文(派单转述)**:「编排引擎:`mission_run` workflow(主 agent 侧,DAG 形子 agent 调用默认路径)——use workflow body 读图→拓扑波次→`ctx.agent()` 派单→黑板汇流→DAG 回写;先 ADR 设计注过审,试运行后才切默认」。

## 〇.9 闸2' PASS + 闸3' 批准(2026-12-11 深夜,rev-5 实锚)

**闸2' 真派单试运行——三验全过(18:31-18:40,eve dev 会话活体)**:

| 验点 | 实测证据 |
| --- | --- |
| 五段主链真派单 | 图 `w19-gate2-smoke` 两波两节点 done 2/2:probe-health(sysops,查 2000 口 health 200/ok/ready)→ probe-verify(curator,复核收口);黑板 BlackboardEntry 2 条挂靠正确;Dispatch 记账 2 条(run `wrun_in_process_01M9JAKX…`) |
| 子 agent 只读面首战 | **curator 用 mission_graph_read 查到上游 status=done + result 全文**——十一岗只读工具首次活体验,读到即图真源 |
| 幂等重跑 | 第二次 mission_run:新 runId、零派单(dispatched 缺省)、直接命中「图已收口,无事可派(断点续跑幂等命中)」——断点续跑语义实证 |

**并发模型三证(闸2' 附带)**:eve 持写执行中,另一进程只读句柄同时旁观图态(running→done 实时可见)✅;第二写者被 `storage locked` 引擎拒 ✅;写者退出后新进程可接写 ✅。

**闸3'(切默认)owner 批**:2026-12-11 18:47 owner 消息「继续 可以」——mission_run 从显式触发升为子 agent 派单默认路径。**切换带夜窗豁免**:今夜 01:00-03:00 窗口执行形不动(夜窗 runbook 自持工序),窗后(eve tick 链恢复常态轮)全面接管。**回退路径**(闸3' 判据):主 agent 派单改回逐轮手工 = instructions.md 一行禁令即回,无代码回滚。

## 〇.8 rev-4 嵌入式切形(owner paste 裁)

**实测证实 paste 并发声称**:一写者+任意多读者(类型头原文);跨进程写者+读者并存;只读句柄写被引擎拒(`WriteOnReadOnlyAccessDatabase`);同进程写者+只读读者并存。

| 面 | rev-3(serve) | rev-4(嵌入式) |
| --- | --- | --- |
| 传输 | HTTP Query API v2 | 进程内 `Database.open`(目录 store) |
| 常驻件 | relate serve(2190) | **无** |
| 凭据面 | RELATE_HTTP_* 金库 | **无**(引擎级 readOnly) |
| 子 agent 读面 | (规划 MCP 直连) | mission_graph_read 铺十一子 agent |
| store | missions.rl | `agent/memory/relate-graphs/missions` 目录 |

退役清单已执行:serve 脚本删、RELATE_HTTP 三键金库清除、env 注出面还原。写权面:主进程写句柄单例 + 子 agent readOnly 引擎拒,双层;子 agent 汇报走派单回复,回写归 body。

## 〇.6 rev-3 根基翻转(owner:「用 relate 做一个 MCP 不就完了么」)

四问裁:图真源+幂等驱动 / relate 面(→rev-4 嵌入式) / 黑板进图 / 当晚建骨架。J-16 降级(只约束 dev 形跑通≠恢复结论,不再阻塞);闸1 探针降级背景知识;J-17 取消。

## 〇.7 闸1 探针残留(归档)

生产形 runId 真实体(`wrun_ULID`)、kill -9 后 world.db(290KB)留盘=run 状态持久;恢复语义未完测且不再需要(rev-3 起无 run 级恢复依赖)。

## 〇.3 三闸终态

| 闸 | 状态 |
| --- | --- |
| 闸 1' 活体冒烟 | ✅ rev-3/rev-4 双形全绿 |
| 闸 2' 真派单试运行 | ✅ **PASS**(§〇.9 三验) |
| 闸 3' 切默认 | **owner 已批**(18:47)——切换执行中(夜窗豁免,窗后接管);回退=instructions 一行禁令 |

## 二、决策(五段主链,rev-4 承重面)

读图(嵌入式快照)→ 拓扑波次(Kahn,有环即拒,failed 传递下游不派)→ ctx.agent() 派单(节点id+口径+上游摘要,分批守并发上限)→ 黑板落图(BlackboardEntry :ATTACHED_TO)→ CAS 回写(前态不符即拒,只写本 run 派出节点)。

约束性条款:body 无决策权/不用 ctx.ask;单一编排面(CAS 防);幂等图侧自证;不轮询;写面单点(mission_create 归 commander);子面只读(引擎+工具双层);凭据零进图(嵌入式后凭据面消失)。

## 三、备选方案

采:G(rev-3 裁,rev-4 嵌入式定形)。否:H(自写 MCP——relate 自带面)、C(外部编排器)、D(子面互编排)、E/F(顺序倒置)。A(手工)= 回退路径,闸3' 在位。

## 四、后果

正向:波次机械可复现、派单可审计、根上下文释放、失败收敛默认形、断点续跑不依赖 runtime、黑板/派单/状态单真源、零运维件、子面只读已铺且首战过。

负向/挂账:并发上限预算面;JSON dag-store 双轨期(旧图不搬,新 mission 走图);单写者约束(多进程写需求回落 serve 形,契约留档);闸3' 切换后需观察首批默认路径 mission(错误面:拓扑错/派错比手工难复现,靠 Dispatch 记账查)。

## 五、边界

mission_dag(JSON)旧面并存;子 agent 面 mission_graph_read+旧 view/report 并存;J-16 按编号引用(仓内 L252),J-17 取消;图库不进 git。

## 六、实测 / 转述分栏

| 项 | 归类 |
| --- | --- |
| 闸2' 三验(真派单/只读面/幂等重跑)+ 并发三证 | **实测**(2026-12-11 18:31-18:40,w19-gate2-smoke) |
| 嵌入式一写多读+引擎拒写+同进程共存 | **实测**(目录 store 并发实验) |
| lib 冒烟(波次/CAS/黑板/派单/负控) | **实测**(smoke-embed-1) |
| mission_graph_read(单节点/全图/黑板/负控 + 子 agent 活体) | **实测** |
| serve HTTP 契约 | **实测**(rev-3,退役留档) |
| 生产形 runId 真体 + world.db 持久 | **实测**(半程) |
| 生产形恢复语义 | 未完测且不需要 |
| J-16 | 判例(仓内 L252) |

## 七、待办

1. ~~闸2'~~ **PASS**(§〇.9);
2. **闸3' 切换执行**:夜窗豁免,窗后 mission_run 为默认派单路径;首批默认 mission 观察件(错误面靠 Dispatch 记账);
3. roadmap W19 状态:试运行首锚已落(闸2' PASS)+ 闸3' 批准——**W19 可收 done 条件达成待切换落地确认**;
4. JSON dag-store 双轨退役观察(新 mission 全走图,旧图自然衰减)。

## 修订 / 沿革

| rev | 日期 | 变更 | 依据 |
| --- | --- | --- | --- |
| rev-1 | 2026-12-11 | 初稿:J-16 前提置顶 + 五段主链 + 三闸 | W19 派单 |
| rev-2 | 2026-12-11 | 过审收尾:owner 三问裁 | owner 三问裁 |
| rev-3 | 2026-12-11 晚 | 根基翻转:relate 图真源;J-16 降级;J-17 取消;骨架落地(serve 形) | owner:「用 relate 做一个 MCP 不就完了么」 |
| rev-4 | 2026-12-11 深夜 | 嵌入式切形:serve 退役,一写多读;mission_graph_read 铺十一岗 | owner paste 裁 |
| rev-5 | 2026-12-11 深夜 | **闸2' PASS 实锚**(三验+并发三证,§〇.9)+ **闸3' owner 批**(「继续 可以」)——切换执行带夜窗豁免,回退路径在位 | 实测 + owner 批 |

## 关联

- 体系口径:[[eve-agent/development-lessons]] · [[ccoe-agent/adr/adr-0003-file-bus-hook-messaging]]
- workflow API 先例:[[ccoe-agent/research/ssh-mcp-precedent]] · [[ccoe-agent/adr/adr-0006-remote-subagent]]
- J-16 真源:仓内 `docs/judgements.md` L252;索引 [[ccoe-agent/judgements/README]]
- 闸/边界同族:[[ccoe-agent/adr/adr-0012-openwrt-host-onboarding]] · [[ccoe-agent/adr/adr-0010-selfmodify-constrained]]
- 索引:[[ccoe-agent/adr/README]] · [[ccoe-agent/judgements/README]]
