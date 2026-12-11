---
name: tc-03-cloud-audit-no-records-not-no-action
title: 判例 TC-03 云面无落地记录 ≠ 云上无动作 —— 未接入原生审计面时结论只能写「无落地记录」(派单号 J-03)
status: accepted
date: 2026-12-11
tags: [judgement, threat-case, fingerprint, p2, coverage, cloud-audit, ccoe-agent]
---

# 判例 TC-03 云面无落地记录 ≠ 云上无动作

> **一句话判据**:**先问「这个面接上了没」,再读它的零** —— `cloud-audit` 本地 JSONL 窗内 `reads` / `writes` / `failed` **全 0**,且三云原生审计 API(`ActionTrail` / `CloudAudit` / `CloudTrail`)**未接入** ⇒ 该零是**无效读数**,结论只能写「**无落地记录**」,禁写「云上无动作 / 云面无异常」。
> **归类**:数据面能力问题(coverage),**非攻击事件**。
> **事实来源**:威胁巡检第 1 轮派单回执。curator 本面**未调云 API、未读 `cloud-audit` 文件**。
> **零值纪律**:只出**键名 / 路径 / 资产标识**,不落任何凭据值(本次未涉及任何 accesskey 键值)。

## 一、窗口

| 项 | 值 |
| --- | --- |
| 巡检窗 | `2026-12-11T19:04Z`→`19:19Z`(CST 2026-12-12 03:04–03:19) |
| 采集器尾条(`cloud-audit` JSONL) | **`2026-12-11T16:25:03Z`** |
| 落后量(**现算**) | 窗末 `19:19Z` × 尾条 ⇒ **2h53m57s**(派单记 2h54m) |
| 窗内计数 | `reads` = **0** · `writes` = **0** · `failed` = **0** |

## 二、路径 / 数据源

- 本地落地链:`cloud-audit` **JSONL**(事件驱动;经 agent 的云操作才落账)。
- 原生面(**未接线**):阿里云 `ActionTrail` · 腾讯云 `CloudAudit` · AWS `CloudTrail`。
- **两层不可互代**:工具调用面(经 agent 的动作) ≠ 云控制面原生面;前者零条**不构成**后者零条的证据。

## 三、关键证据

1. **尾条双证**:`16:25:03Z` 尾条 + 落后 `2h54m` ⇒ 本窗**链路末段未落新记录**。
2. **窗内三计数全 0**:`reads` / `writes` / `failed` 均 0 ⇒ 两个可能形并存:①窗内无经 agent 的云动作 ②链路滞后 —— **未分**。
3. **原生面缺位**:三云审计 API **未接入** ⇒ 新增 accesskey / 安全组放开 / 根账号登录这类动作在原生面**不可判**。
4. **不作为清白的旁证**:本地落地链「新鲜」也**不会**让原生面缺位消失(两者不同面)。

## 四、判级理由

- **判 P2(待升级观察项)**:属**可见度缺口**,不是已发生的行为异常;无任何攻击特征。
- **禁升 P1 的理由与禁降的理由同一条**:**缺面只记未判**(规则 8 / 11) —— 既不能用「见到 0」定「无事」,也不能用「看不到」定「有事」。
- **本判例的核心是措辞纪律**:结论句必须**分面 + 分段声明覆盖**:「遥测面在本窗干净;本地审计面盲窗(尾条落后);云面**无落地记录**(原生审计面未接入 ⇒ 云控制面动作**不可判**)」。
- **同指纹先例**:本条与判据卡既有行 `cloud:native-audit-not-wired`(别名 `cov-cloud-local-only`)**同指纹** ⇒ 本轮**不新开事件**,只回写末见(别名纪律 / 规则 14 补②)。

## 五、升级条件

| 方向 | 条件 | 处置 |
| --- | --- | --- |
| **升 P2 → 排期推动** | owner 批原生审计面接线(三云任一或全量) | 接线后本行转「可判」;首日必做基线对平 |
| **升 P1(事件面)** | ①出现**凭据面**证据(accesskey 新增 / 权限变更)且**不是**经已接线面产生 ②安全组 / 白名单放开与外部目标叠加 ③根账号登录痕迹 | 派 threatman 出独立指纹 + commander 派单取证 |
| **闭合 / 降 P3** | 原生面接线完成 + 本地面与原生面对平后零差异 | 状态改 `closed / fixed` |

## 六、边界

1. **「无落地记录」不是「无动作」**:二者差一个「有没有写入者」,同族于判据卡规则 19(先问这个面会不会写)。
2. **不代查云**:调 API / 取 `ActionTrail` / 改安全组均属执行面(归 sysops / cloudops),本档只落结论。
3. **零值红线**:接线与取证过程若涉及 accesskey,只记**键名**,值不进对话、不进笔记。
4. **不得用「本地链新鲜」消解缺面**:两条链的属主、写入者、覆盖范围均不同。

## 七、关联

- 指纹卡行(唯一真键):[[ccoe-agent/threat-fingerprints]] `cloud:native-audit-not-wired`(别名:`cov-cloud-local-only`)· 同族:`coverage:cloud-audit-tail-stale`(`tail` 落后 ≠ 链路坏,closed/误报)
- 轮次证据页:[[ccoe-agent/patrol-2026-12-11T1904Z-threatman-r1-tri-source]]
- 判例库索引:[[ccoe-agent/judgements/threat-cases/README]]
- 同轮同族判例:[[ccoe-agent/judgements/threat-cases/tc-02-audit-tail-stale-means-blind-window]](同一纪律在本地审计面)
- 先例面:[[ccoe-agent/patrol-2026-12-11T1109Z-threatman-p2-newfaces]] §一 #4 · [[ccoe-agent/patrol-2026-12-11T1456Z-threatman-clean-window]] §1.1
