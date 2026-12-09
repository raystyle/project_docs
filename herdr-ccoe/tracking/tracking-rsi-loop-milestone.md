---
adr: false
title: 2026-12-09 RSI 闭环达成日终账
date: 2026-12-09
tags: [rsi, milestone, eve-ccoe]
status: archived
archived_at: 2026-12-09T10:10:37+08:00
---

# 2026-12-09:RSI 闭环达成

goal「监督 eve 最终 RSI 闭环,无干预自告警自监督自进化」两考通过,达成。

> 术语:eve = 本智能体(eve 框架 agent 总称)。

## 两考证据
- 第一考(自告警/自监督):monitor 无介入自巡,分级+suggested_action;其 P1 定性被根复算改写(分面坏→org 级零摄入 9h57m,泊松≈10^-1101 证伪低频假说)。
- 第二考(自进化):loop 自主一圈——monitor 发现→researcher 两轮→architect 卡 v1→review 驳(需修)→architect v2。根只在终审裁决。
- 根因 H-D:轮换改 producer 侧配置真源→静默降级(openobserve.ts 全缺位=不挂);服务端/凭据全程健康。

## 当日落地(20h,~24 commit)
- 环境注入全链:eve.env(金库渲染)/ccoe env render(cli 注册)/启动硬拦门/401 风暴根治/C4 闭环
- 十五面班底:monitor·researcher·architect·librarian·review 五新面建面+烟测+五负控;四门裁判协议 J1-J4 全链转起
- 双凭据事件:OO root 二次轮换(H6 手工等效,6 端+15 消费方清单,零值泄露);判例 rotation_window_401_is_healthy
- 第一性原理双原则:存储面 supersede 不覆盖/消费面过去=提示现在=确认;运维第一性原理进卡 0002 开篇
- 卡 0002(RSI 改造 v5,六相环+断环预案+三断点+时间性)/卡 0003(轮换交付物=清单+逐端行为验)
- 判例账 v17(cases 30+):含 discovery/backup_in_scan_tree、wall_clock_vs_active_dual_axis、tools_proxy_typeof_lies 等
- 沙盒四句终形:按职责定制;收紧理由=职责;自身不出 bug;不阻塞职责

## 下圈挂账
- 十五面人格化改名(monitor→observer 等,映射表兼容一圈)
- 预算双轴真修(axis 字段+活跃轴判据+阈值重校)
- ccoe secrets rotate 实装(H6 机制化)
- evals 接入(RSI verdict)
- G 续单(reviewer 带闸 bash、框架能力清单、C7 翻转复验)
- ssh_lan_identity 已入库

## 观察项
- obs-cc-metrics-recovery(pid 21247 收口后,cc_telemetry 7 条 metrics 15min 新样本;禁 WHERE _timestamp,窗口走 timeRangeSec)

## 关联(资料面索引)
- [[decision-0028]]:轮换消费方配置面清单 + producer 侧静默降级(与上文「根因 H-D」「双凭据事件」同轴)
- [[telemetry-inventory]]:遥测体系台账,观察项所在的 org/流/属主面

## 体系定义（2026-12-09 owner 终局定稿）

**一句话**：**RSI 体系 = LOOP（递归循环机制）× GRAPH（实际是 DAG 编排）的递归自进化。**

1. **LOOP**：六相环不是流程图而是**递归结构**——每圈产物成为下圈输入，圈的自我改进也跑在圈上（RSI 改 RSI）；收敛靠三件套与空转判据，发散靠主业配比纪律（元进化占比过半 = 漂移）。
2. **GRAPH**：LOOP 的**运行时形**；orchestrator 每圈把环实例化成任务 DAG，**节点 = 十六位**（十五面 + 编排者），**边 = 派单与回执**。
3. **递归自进化**：观测/研究/架构/自省/沉淀/自修改热载都成了 DAG 上**可被下圈改进的节点**——每个器官既能干活，又能被下一圈改进自己怎么干活。

**为什么这版完整**：环是骨架，递归是灵魂，DAG 是运行时形，**自修改热载是进化落地的物理基础**。

**实证锚（2026-12-09 实测）**：子面按需 spawn ⇒ 改名对派单层**即时生效**（旧名报 unavailable）；而根 instructions 与根工具清单**启动期定型、必须重启** ⇒「进化无延迟」对子面成立、对根不成立。

**单一事实源**：完整定义在 hc 文档 **`rsi-system-definition`**（v1, ratified）。本节是**摘要 + 指向**，不另写全文——避免三处维护同一段话。

## 交接注
- hc 侧对应交接文档:`handoff-20261209-rsi-loop`(v1);观察项 `obs-cc-metrics-recovery`(v1)。两者都在 hc doc 面,不在 brainmd——避免下一位接手的人在两库里找不到彼此。
