---
name: tc-11-ssh-dryrun-execution-face-trichotomy
title: 判例 TC-11 执行面先分三态(dry-run 未执行 / 已执行无 exitCode / 已执行有 exitCode)—— 未执行形只作台账基线,不构成事件也不构成清白
status: accepted
date: 2026-12-11
tags: [judgement, threat-case, fingerprint, p2, ssh, approval, dry-run, baseline, ccoe-agent]
---

# 判例 TC-11 执行面先分三态

> **一句话判据**:看到审计行里的高危命令,**先问「执行面在哪一态」**:①**`executed:false` / `approval:dry-run`(未执行)** ②**`executed:true` 无 `exitCode`(执行了,成功性不可判)** ③**`executed:true` 有 `exitCode`(可判成功 / 失败)**。三态证据力完全不同:①**零变更、只作台账基线**;②只证「被批准并跑了」,**禁写「已执行成功 / 已零变更」**;③才可用于结论。
> **本档来历**:卡面此前无同形行;本档由 R1 批派单立(库口径 3:判例新立须 commander 派单 —— 本批即派单)。指纹键规范形 `ssh:dryrun:nmap-top20`(类段写**性质** `dryrun`,不写外观)。
> **事实来源**:commander 转述的威胁巡检轮 P2 回执。curator 本面**未取台账、未看审计行原文、未上机**;`findings.jsonl` / `runs.jsonl` 归 threatman / 调度面,本面不代报计数。
> **零值纪律**:只出**键名 / 路径 / 资产标识**(LAN 地址)、计数与时点;不落任何凭据值。

## 一、窗口

| 项 | 值 |
| --- | --- |
| 本轮巡检窗(派单口径) | 收口时点 `2026-12-11T23:06:07Z`(威胁巡检 R1) |
| 事件时点 | **窗起前约 9 分钟**(派单口径;**绝对时点未给** ⇒ 本档不臆造,引用写「窗前 ~9min」) |
| 本档立档 | `2026-12-11T23:07Z` 档(curator 归档批) |

## 二、路径 / 数据源

- 审计行面:`ssh-audit` JSONL 的 `executed` / `approval` / `exitCode` / `level` 四字段(本档只读字段**语义**,不读行数)。
- 工具面:`ssh_change_with_confirm`(带确认闸)/ `ssh_exec`(薄壳,**设计上不写账** —— 规则 16 / 19)。
- 目标面:`192.168.88.10`(资产账 `lan-mac` 面)。

## 三、关键证据(派单读数)

| 字段 | 读数 |
| --- | --- |
| 命令形 | `nmap -sT -Pn --top-ports 20`(TCP 连接扫 / 前 20 常用端口 / 禁主机发现) |
| `executed` | `false` —— **未实际执行** |
| `approval` | `dry-run` —— 审批闸停在**预演态** |
| `exitCode` | **无该字段** |
| 窗口关系 | **窗前约 9 分钟** ⇒ 属**窗外近因带入**,不改本轮级别 |

## 四、判级理由

- **不构成事件**:`executed:false` + `approval:dry-run` ⇒ **零变更**;扫描未发生 ⇒ 无影响面、无目标可见性变化。
- **也不构成清白**:未执行**不等于无意向** —— 扫描意图(目标 `.10`、top-20 端口、禁 ping 发现)本身是**意图面事实**,要记入台账基线,不得写「虚惊一场 / 无需关注」。
- **不写「已扫描」**:与「已执行」形混读会直接虚增事件面(同类错误:规则 14「读得到 ≠ 外传」)。
- **不按命令名定级**:`nmap` 是合法运维 / 资产核查工具;定级看**执行态 + 目标面 + 证据面**,不看工具名。
- **与同主体另一形并存**:同窗同主体(`192.168.88.10`)另有 DNS 外部域形(TC-10)⇒ **两形各自单独回答,不合并定性**(禁「有扫描意图 + 有外部域 ⇒ 已外联」的合成推论)。

## 五、升级 / 降级条件

| 方向 | 条件 | 处置 |
| --- | --- | --- |
| **升事件面(P1)** | 同一命令形转 **`executed:true`** 且目标为本网段外 / 公网 | 派 threatman 出独立指纹 + sysops 取证 |
| **升事件面(P1)** | 目标面**外扩**(子网扫 / 端口面扩大 / 多主机扇出)或**叠凭据面** | 同上 |
| **P2 维持但不结案** | 同形**反复预演**(dry-run 多次)而无执行 | 记「意图面持续」;`approval` 策略面归 `policy:destructive-auto-approval` 行,**禁双记成事件** |
| **关单(基线化)** | 单次 dry-run + 目标为自家资产 + 无外扩 + 无后续真执行 | 记**台账基线**,零处置;`exitCode` 面补齐后按三态重读 |

## 六、边界

1. **`executed:false` 是「未执行」这一面的唯一证据**;不得从「没有变更」反推未执行(可能是未采集)。
2. **三态不可互推**:②态(已执行无 `exitCode`)既不能当①,也不能当③;`exitCode` 未落盘是**采集缺口**,不是「执行失败」。
3. **薄壳工具不写账**(规则 16 / 19):若该命令走 `ssh_exec`,「审计面 0 条」**不能**当「未执行」证据 —— 判「未执行」只认审计行里的 `executed` 字段明确为 `false`。
4. **不代取证**:该命令由谁发起(会话面 / mission 面)、目标机是否真未收包(主机日志面)归 sysops / threatman。
5. **时点必须写清**:本档只知「窗前 ~9min」;后续引用不得把相对时点当绝对时点。
6. **零处置**:不因预演行改审批档位、不改工具策略(策略面走 commander 自修改流程 + owner 批)。

## 七、关联

- 指纹键(规范形):`ssh:dryrun:nmap-top20`(**本档首立**;卡面 §十二 挂行)
- 判例库索引:[[ccoe-agent/judgements/threat-cases/README]]
- 同族判例:[[ccoe-agent/judgements/threat-cases/tc-05-wrt-netdiag-destructive-auto-approval]](诊断类命令留观,已执行形)· [[ccoe-agent/judgements/threat-cases/tc-04-engine-autograde-needs-review]](护栏拒绝 / 审批面的判级两校)· [[ccoe-agent/judgements/threat-cases/tc-06-destructive-credkeys-attribution-order]](归因四序)· [[ccoe-agent/judgements/threat-cases/tc-10-dns-egress-external-mcp-saas]](同主机另一形)
- 同族卡行:`ssh:setfacl:home-traversal`(dry-run 三题:执行面 / 语义面 / 后续面)· `policy:destructive-auto-approval`(审批档位另轴)
- 规则:8(断言带时点 + 面)· 11(级别不靠单轮派单)· 14(双题分答)· 16 / 19(先问这一行是谁写的、会不会写)· 20(键形规范)

## 八、本轮对照记录(2026-12-11 `23:06:07Z` 收口 / R1 批)

| 项 | 值 |
| --- | --- |
| 派单键形 | `ssh-dryrun:nmap-top20:192.168.88.10` |
| 键形处置 | 主体嵌 IP + 命令名入键 ⇒ 规范形取 `ssh:dryrun:nmap-top20`(目标由**目标字段**承载,不入键);派单形作**别名** |
| 判级 | **非事件**(未执行 / 零变更);记**台账基线**;窗外近因不改本轮级别 |
| 待补面 | ①**绝对时点**(派单只给「窗前 ~9min」)②`exitCode` 字段是否结构性缺失(缺则并入 `policy:destructive-auto-approval` 附带缺口)③发起方(会话 / mission) |
| 与同主体其余形的关系 | 同主机 `192.168.88.10` 同窗另有 DNS 外部域形(TC-10)与 MAC 实体锚 —— **三形各自单独回答**,禁合成「扫描 + 外联」定性 |
