---
name: tc-05-wrt-netdiag-destructive-auto-approval
title: 判例 TC-05 深夜带网络诊断类 destructive 命令:无外联 / 无写入 / 无凭据读取 ⇒ P2 留观(派单号 J-05)
status: accepted
date: 2026-12-11
tags: [judgement, threat-case, fingerprint, p2, policy, netdiag, wrt, ccoe-agent]
---

# 判例 TC-05 深夜带网络诊断类 destructive 命令

> **一句话判据**:**对 `destructive` 级命令先看「三无」再看「谁在跑」** —— 无外联、无写入、无凭据读取,且与某主机故障**同线索**(属主排障)→ 判 **P2 留观**,不升 P1;升级只由**目标外扩**或**伴随写动作**触发。
> **两个轴分开记(禁双记)**:①**行为面**(本条:诊断命令做了什么)②**审批档位面**(判据卡 `policy:destructive-auto-approval`:`approval=auto` 本身就是策略缺口)。两面各回答各的,不得互相消解。
> **事实来源**:威胁巡检第 1 轮派单回执。curator 本面**未上机、未重跑任何命令、未读 `executed` 行原文**。
> **零值纪律**:只出**命令名词 / 接口名 / 键名**,不贴参数值、不落凭据值。

## 一、窗口

| 项 | 值 |
| --- | --- |
| 事件窗 | CST **2026-12-12 01:22–02:13** ≡ UTC **`2026-12-11T17:22Z`–`18:13Z`** |
| 归属轮次 | 威胁巡检制第 1 轮(事件属**窗外近因带入**,在本轮窗 `19:04Z`–`19:19Z` 前) |
| 目标面 | `wrt`(immortalwrt 路由) |
| 同一线索 | lan-ubuntu 离线排障(**与判例 TC-01 同窗同线索**) |

## 二、路径 / 数据源

- 本地审计面:`ssh-audit` JSONL(命令串 + `approval` + `executed`)。
- 命令面:`arping -I <iface>` / `brctl` / `swconfig` / **carrier 读取**类链路层诊断。
- 审批面:`approval = auto`;`executed = true`(**无 `exitCode` 面**)。
- 判据卡的相邻面:审批档位行 `policy:destructive-auto-approval`(P2 open,待 owner 批)。

## 三、关键证据

1. **三无**:无**外联**(无外部目标 / 无新建连接迹证)、无**写入**(无配置变更命令形)、无**凭据读取**(无键名级读取形)。
2. **命令语义为读取型诊断**:`carrier` / `brctl show` / `swconfig` 查询属**链路状态读取**;`arping` **带接口名** = 二层可达性探查,均属排障正形。
3. **同线索**:同一窗口 `wrt` 上还有 `logread` 痕迹,且时序上紧跟 lan-ubuntu 停报(见 TC-01 证据 3)⇒ **属主/运维排障**假设优于攻击假设。
4. **审批档位**:`auto` + `executed=true` ⇒ 高危级动作**未经人面确认即执行**;但 `executed=true` **只证被批准并执行,不证成功**(无 `exitCode` 面)。

## 四、判级理由

- **判 P2 留观**:三无成立 + 同线索指向排障 ⇒ 无攻击特征;**但**属主**未钉**(归因缺面,规则 7)且 `exitCode` 缺失 ⇒ 不结案、不写「确认属主作业」。
- **不升 P1**:深夜带 + `destructive` 级**本身不是判据**(时间与级别标签只定**处置优先级**,不定**事故级别**);缺外联 / 写入 / 凭据三面证据。
- **不降 P3**:审批档位缺口(`auto`)与「无成功证据」两条仍开 ⇒ 保留 P2。
- **与 TC-01 的关系**:同一线索的两端 —— TC-01 管「主机为什么不见」,本条管「链路侧有人做了什么」。

## 五、升级条件(**硬条件,命中即升 P1**)

| 方向 | 条件 | 处置 |
| --- | --- | --- |
| **升 P1(目标外扩)** | 同类命令目标**超出本 LAN / 指向公网 / 跨网段扇出**(非排障必需的目标集) | 升 P1,派 threatman 出独立指纹 |
| **升 P1(伴随写动作)** | 出现**写形**(接口 / 桥 / VLAN / 防火墙 / 路由表变更)与诊断命令同窗叠加 | 升 P1,网络配置面需 owner 知情 |
| **升 P1(凭据面)** | 与凭据读取面 / 外传面任一命中叠加 | 升 P1,转 credread 面族分管 |
| **维持 P2** | 三无不变,且仍与排障线索同向 | 零处置留观 |
| **闭合 / 降 P3** | 属主面钉住(工单 / 作业记录锚定)且窗口内无写动作 | 改状态列 |

## 六、边界

1. **不把诊断命令当攻击**:`arping` / `brctl` / `swconfig` / `carrier` 均为合法运维工具;判据只看**目标范围 × 是否写入 × 是否碰凭据**三要素,不看工具名。
2. **不代上机**:路径 / 接口 / 路由表的实际读取归 sysops;本档只落结论。
3. **不双记**:审批档位缺口归 `policy:destructive-auto-approval` 行,本条只记**行为面**;两行同存不算两条事件(规则 14 补②)。
4. **「无外联」若缺出站采集面则不构成清白** —— 本窗出站面(`nsm.flows`)本身存在无输出先例(判据卡 `tooling:nsm-flows:no-output`)⇒ 「三无」中的「无外联」需按**已接线面**读,缺面只记未判(规则 8)。
5. **深夜带不是可疑证据**:时间只调**处置优先级**(不在深夜做配置变更),不入级别判据。

## 七、关联

- 指纹卡行(唯一真键):`maint:netdiag-wrt`(**本判例首立**);双轴行:[[ccoe-agent/threat-fingerprints]] `policy:destructive-auto-approval`(P2 open,待 owner 批)
- 同轮同线索判例:[[ccoe-agent/judgements/threat-cases/tc-01-host-telemetry-gap-owner-trace]](lan-ubuntu 停报)
- 轮次证据页:[[ccoe-agent/patrol-2026-12-11T1904Z-threatman-r1-tri-source]]
- 判例库索引:[[ccoe-agent/judgements/threat-cases/README]]
- 先例面:[[ccoe-agent/patrol-2026-12-11T1718Z-threatman-routine-clean]] §3.2 / §3.3(审批档位新轴)
