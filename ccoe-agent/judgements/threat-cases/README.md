---
name: threat-case-index
title: 威胁判例库索引(TC 命名空间;供后续巡检按指纹对照先例)
status: active
date: 2026-12-11
tags: [judgement, index, threat-case, fingerprint, threat, ccoe-agent]
---

# 威胁判例库索引(TC-01+)

> **本库是什么**:威胁巡检的**判例面** —— 一条判例 = 一个「可零秒认出的指纹形状」+ 判级理由 + 升级条件。后续每轮收到 P2 发现,**先来本表对照指纹**,同指纹则只回写末见 / 状态(不新开),否则再新立。
> **为什么不用 J-01~J-05(重要)**:仓内 `ccoe-agent/docs/judgements.md` 的 **J-01 / J-02 / J-03 已占号**(procd env / 自签 TLS / openwrt 三坑族),J-06 / J-07 已在 vault 落档,J-16 已占、J-17 号码记载不一致待 owner 钉。**若把威胁判例也叫 J-01~J-05,索引会与编号真源直接冲突**(两份不同的 J-01) ⇒ 本库用 **`TC-`(Threat Case)** 命名空间,**不与仓内 J 号串号**;派单号映射见下表。
> **派单号 ↔ 档案号映射**:派单 `J-01` → **TC-01** · `J-02` → **TC-02** · `J-03` → **TC-03** · `J-04` → **TC-04** · `J-05` → **TC-05**。回单 / 台账引用派单号时可以写「J-0x(=TC-0x)」,**但卡面与本库正文一律用 TC**。
> **与判据卡分工**:[[ccoe-agent/threat-fingerprints]] = **指纹行**(一行一指纹,含状态与末见);本库 = **判例正文**(一次事故的形状 + 判据 + 升级条件)。**互链不互抄**:本库不记计数与时间序列,卡面不重复正文。
> **零值纪律**:全库只出**键名 / 路径 / 资产标识 / 计数**,不落任何凭据值。

## 一、判例对照表(后续轮次按此表对照指纹)

| # | 指纹键(唯一真键) | 一句话判据 | 级 | 升级条件(要点) | 首见 | 档 |
| --- | --- | --- | --- | --- | --- | --- |
| **TC-01**(派单 J-01) | `host:lan-ubuntu:telemetry-stop-1d`(既有卡行) | 主机级遥测缺失**先找属主排障痕迹**;有痕迹只抑制攻击定性、**不撤销既有级别**;未恢复前**按盲窗计** | **派单面 P2 观察** / **卡面 P1 维持**(两面并记) | 痕迹之外出现出站/横向/凭据面证据 ⇒ 升事件面;恢复只认 `ops.metrics_host` 补齐 | 2026-12-11 第 1 轮 | [[ccoe-agent/judgements/threat-cases/tc-01-host-telemetry-gap-owner-trace]] |
| **TC-02**(派单 J-02) | `coverage:ssh-audit-tail-stale`(**本库首立**) | 审计 JSONL **尾条对时**:尾条落后于窗末墙钟 ⇒ 盲窗,**只能写「无记录」不得写「无异常」** | P2(数据面能力) | 尾条跟上但窗内有调用仍零落账(真盲窗)→ 派 debugman;盲窗期叠外部迹证 → P1 | 2026-12-11 第 1 轮 | [[ccoe-agent/judgements/threat-cases/tc-02-audit-tail-stale-means-blind-window]] |
| **TC-03**(派单 J-03) | `cloud:native-audit-not-wired`(既有卡行,别名 `cov-cloud-local-only`) | 云面**无落地记录 ≠ 云上无动作**;原生审计 API 未接入时只能写「无落地记录」 | P2(待升级观察项) | owner 批接线;accesskey / 安全组 / 根账号登录在未接线面 ⇒ 不可判 | 2026-12-11 第 1 轮(同卡行首见更早) | [[ccoe-agent/judgements/threat-cases/tc-03-cloud-audit-no-records-not-no-action]] |
| **TC-04**(派单 J-04) | `policy:autograde-needs-review`(**本库首立**) | **引擎自动判级先过两校**:①聚合范围是否定窗 ②失败是否护栏拒绝类;任一命中 ⇒ 不采纳、人工压 P2 | P2 | 护栏拒绝转绕过/提权成功、非内部 agent 源、叠凭据面 ⇒ P1 | 2026-12-11 第 1 轮 | [[ccoe-agent/judgements/threat-cases/tc-04-engine-autograde-needs-review]] |
| **TC-05**(派单 J-05) | `maint:netdiag-wrt`(**本库首立**) | 诊断类 `destructive` 命令先看**三无**(无外联 / 无写入 / 无凭据读取)+ 同线索 ⇒ P2 留观;审批档位另轴分管 | P2 | 目标外扩 / 伴随写动作 / 叠凭据面 ⇒ **硬升 P1** | 2026-12-11 第 1 轮(事件窗 `17:22Z`–`18:13Z`) | [[ccoe-agent/judgements/threat-cases/tc-05-wrt-netdiag-destructive-auto-approval]] |

## 二、对照流程(第 2 轮起必走)

1. **取指纹** —— 新 P2 发现先写成**规范键 `类:主体`**(无时间戳 / 无窗次 / 无日期,判据卡规则 20)。
2. **对照本表** —— 命中已有行的 **指纹键或别名** ⇒ **同指纹**:只回写卡面 `末见` / 状态列,给派单一条「同先例」引用;**24h 去重内不新开档、不新增事件计数**。
3. **未命中** ⇒ 先查卡面是否已有同实质但不同键形(别名纪律,规则 14 补②);仍无 ⇒ 报 commander 批后新立 **TC-06+**(取下一个空号)。
4. **升级 / 降级** —— 只能由**新增证据**驱动(规则 11 反向不适用);缺面只记未判,不改级别。升级回写该 TC 档的「补记」段 + 卡面状态列。

**一句话检索法**:`brainmd_search_notes` 搜**指纹键词干**(如 `ssh-audit-tail-stale` / `autograde` / `netdiag-wrt`)→ 命中本表或卡面 → 再 `find_related` 扩层。

## 三、维护口径

1. **加档同批加行**:新 TC 落 vault 时本表同批补行(索引不得说谎)。
2. **同族并档不并号**:同一「形态判据族」的新证据并进原 TC 档的补记,**不新占号**(同 [[ccoe-agent/judgements/README]] 规则 7)。
3. **不并 J 号**:本库**不向**仓内 `docs/judgements.md` 写号;**若要正式占 J 号,须 commander 派单走仓内正文面 + owner 批**,本库只做 vault 面落档。
4. **与指纹卡同步**:每轮归档批同时握两手 —— 卡面加/回写行(状态 + 末见)、本库加/补档(判据 + 升级条件);两侧同一指纹键。
5. **不改历史行**:正文变更走「补记」段;判据变了才动「一句话判据」并标「补记」。

## 四、当前缺口(待补,记账)

- TC-01 / TC-03 的指纹行在卡面**已有更早首见**(非本轮新立)⇒ 引用「首见」时按卡面,不按本库立档日。
- 本库目前**只覆盖威胁巡检三路**;凭据面 / 入侵取证面后续另派。

## 关联

- 指纹判据卡(真源):[[ccoe-agent/threat-fingerprints]](§七 = 威胁巡检制第 1 轮归档批)
- 轮次证据页(首轮):[[ccoe-agent/patrol-2026-12-11T1904Z-threatman-r1-tri-source]]
- 判例索引(dev 面 J 号):[[ccoe-agent/judgements/README]](**J 号真源在仓内,本库不串号**)
- 同族卡页(TC-02 继承其先验):[[ccoe-agent/case-ssh-audit-face-stall-probe-unwired-2026-12-11]]
