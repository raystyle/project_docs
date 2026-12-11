---
name: patrol-2026-12-11T1904Z-threatman-r1-tri-source
title: 巡检记录·威胁巡检制第 1 轮(threatman 三路错峰轮扫;窗 2026-12-11T19:04Z→19:19Z / CST 2026-12-12 03:04–03:19)·无 P0/P1 + 两路盲窗 + 5 条 P2 立判例 TC-01~TC-05
status: active
date: 2026-12-11
tags: [patrol, threat, threatman, round1, coverage, p2, fingerprint, ccoe-agent]
---

# 巡检记录·威胁巡检制第 1 轮(三路错峰轮扫)

> **窗口**:`2026-12-11T19:04Z`→`19:19Z`(CST 2026-12-12 03:04–03:19)· 轮次 = **威胁巡检制第 1 轮**(threatman 每 15 分钟错峰轮扫,三路 = 遥测 / 云审计 / 本地审计)。
> **结论(一句话)**:**无 P0/P1;遥测面窗口干净 + 两路盲窗** ⇒ **禁止写成「全窗干净」**。
> **事实来源**:commander 派单转述 threatman 第 1 轮回执。curator 本面**未取台账 / 未复跑采集 / 未上机**;凡未复跑处按「转述」读。
> **零值纪律**:只出**键名 / 路径 / 资产标识 / 计数**,不落任何凭据值。

## 一、裁定(四段骨架①)

### 1.1 分面结论(强制分写,不得合并成一句)

| 面 | 数据源 | 本窗读数 | 可下结论 | 不可下结论 |
| --- | --- | --- | --- | --- |
| 遥测 | `chdb` `ops.metrics_host` | 名单 12 台 / **在报 11 台**(新鲜) | 该面本窗**干净** | 不得外推到其他面 |
| 遥测 | `chdb` `nsm.dns` | `rcode` **全 OK** | 解析面本窗无异常形 | 不得读作「无外联」 |
| 本地审计 | `ssh-audit` JSONL | 尾条 `18:13:42Z`(落后 **65m18s**)/ 窗内 **0 条** | **盲窗**,无记录 | 不得写「无异常 / 窗内无执行」 |
| 云审计 | `cloud-audit` JSONL | 尾条 `16:25:03Z`(落后 **2h53m57s**)/ `reads`·`writes`·`failed` 全 **0** | **无落地记录** | 不得写「云上无动作」 |
| 云原生 | `ActionTrail` / `CloudAudit` / `CloudTrail` | **未接入** | 该面**不可判** | 不得用本地链新鲜消解缺面 |

### 1.2 结论句(归档口径母本,后续轮次照拄)

> 「本轮**无 P0/P1**;**遥测面窗口干净**(`ops.metrics_host` 11/12 在报、`nsm.dns` `rcode` 全 OK);**本地审计面盲窗**(尾条落后 ~65min);**云面只无落地记录**(尾条落后 ~2h54m,**三云原生审计 API 未接入 ⇒ 云控制面动作不可判**)。因此结论为「**遥测面干净 + 两路盲窗**」。」

### 1.3 禁用措辞表(本页即生效)

| 禁写 | 理由 | 正确写法 |
| --- | --- | --- |
| 「全窗干净 / 无异常 / 零风险」 | 两路盲窗存在 ⇒ 覆翇面不全 | 「遥测面干净 + 两路盲窗」 |
| 「窗内无执行」 | `ssh_exec` 结构性不写账 + 尾条落后 | 「本地审计面无记录(盲窗)」 |
| 「云上无动作」 | 原生审计 API 未接入 | 「无落地记录,云控制面不可判」 |
| 「lan-ubuntu 已关机」 | 断电 / 硬挂 / 离线三形尚并存 | 「主机离线(形态未判),待带外 KVM」 |

## 二、5 条 P2 → 判例 TC-01~TC-05(四段骨架②)

| 派单号 | 档案号 | 指纹键 | 级 | 一句话 | 档 |
| --- | --- | --- | --- | --- | --- |
| J-01 | **TC-01** | `host:lan-ubuntu:telemetry-stop-1d`(既有行) | 派单 P2 观察 / 卡面 P1 维持 | 遥测缺失 + 属主排障痕迹 ⇒ 不升 P1;**恢复前按盲窗计** | [[ccoe-agent/judgements/threat-cases/tc-01-host-telemetry-gap-owner-trace]] |
| J-02 | **TC-02** | `coverage:ssh-audit-tail-stale`(新立) | P2 | 尾条落后 = 盲窗,**必显式声明** | [[ccoe-agent/judgements/threat-cases/tc-02-audit-tail-stale-means-blind-window]] |
| J-03 | **TC-03** | `cloud:native-audit-not-wired`(既有行) | P2 | 无落地记录 ≠ 无动作 | [[ccoe-agent/judgements/threat-cases/tc-03-cloud-audit-no-records-not-no-action]] |
| J-04 | **TC-04** | `policy:autograde-needs-review`(新立) | P2 | 引擎自动判级需人工复核(首例) | [[ccoe-agent/judgements/threat-cases/tc-04-engine-autograde-needs-review]] |
| J-05 | **TC-05** | `maint:netdiag-wrt`(新立) | P2 留观 | 诊断类 destructive 三无 + 同线索 | [[ccoe-agent/judgements/threat-cases/tc-05-wrt-netdiag-destructive-auto-approval]] |

**编号说明(重要)**:派单的 `J-01~J-05` **不能直接当档案号** —— 仓内 `ccoe-agent/docs/judgements.md` 的 J-01/J-02/J-03 已被占(另有其文),J-06/J-07 已落 vault。本批改落 **`TC-`(Threat Case)** 命名空间,**映射表存于** [[ccoe-agent/judgements/threat-cases/README]]。如需正式占 J 号,须 commander 派单走仓内正文面。

### 2.1 J-04 的两条额外记账提醒(防引用失真)

1. **分项未闭合**:护栏拦截分项合计 **283**(`grep` 91 · `ls` 66 · 控制字符 56 · 未分类 46 · `docker` 24) ≠ 总数 **361**,**差 78** ⇒ 引用只能写「样本分项」,差额**未拆分不得自行归类**。
2. **范围超窗**:361 条是**全天聚合**,本窗为 **15min** ⇒ 不得当成本窗事件引。

## 三、落地(四段骨架③)

### 3.1 threatman 已落盘产物(键名级)

- `findings.jsonl`:`findingsRecorded=5` / `suppressed=0`(**同指纹去重本制首轮启用,首轮全为新键 ⇒ `suppressed=0` 属预期**;从下轮起 `suppressed` 首次非零 = 去重面真正生效的活体验证)。
- 4 个 `parquet`(逐面明细)+ `runs.jsonl`(运行台账)。
- **本页不搬这些台账的具体数值**(归 threatman / 调度面)。

### 3.2 档案侧本批落档清单

| 类 | 路径 | 内容 |
| --- | --- | --- |
| 轮次页 | 本页 | 第 1 轮回执四段归档 + 禁用措辞表 |
| 判例索引 | [[ccoe-agent/judgements/threat-cases/README]] | TC 命名空间 + 派单号映射 + 对照流程 |
| 判例档 | `ccoe-agent/judgements/threat-cases/tc-01..tc-05` | 5 档(每条含窗口 / 路径数据源 / 关键证据 / 判级理由 / 升级条件 / 边界) |
| 指纹卡 | [[ccoe-agent/threat-fingerprints]] §七 | 回写 3 行末见 + 新立 3 行 + 规则 21 / 22 |

## 四、已知问题(非判例,供后续对照)

**`hunt_analysis` 与 `threat_patrol` 遥测计数不一致**:前者 `telemetryCount:0`,后者同窗 `hostMetricRows:77` / **11 台新鲜** ⇒ 分析引擎遥测聚合步**疑似空转**。

- **同指纹对照结果**:**不是新面孔** —— 命中判据卡既有行 `tool:hunt-analysis-telemetry-schema-mismatch`(别名 `tooling:hunt-analysis:telemetryCount=0` / `dataplane:hunt-analysis-telemetry-zero`),本轮**只回写末见,不新开行、不新增事件**。
- **待办**:threatman 说**下轮将生成独立指纹记录**;若后续轮次**复现**该不一致 ⇒ **建议派 debugman 查分析引擎聚合步**(聚合口径参照规则 4「见 0 先查字段」:先确认字段在不在落盘 schema 里)。
- **已生效的绕行**:判级已切直采为真源 ⇒ 本缺陷**不再污染判级**(卡面已记录)。

## 五、验收(四段骨架④——后续轮次怎么用)

1. **对照先例** —— 第 2 轮起,每条 P2 先按 §二表 / 判例索引的**指纹键**对照;命中则只回写末见 + 引用先例(**24h 去重内不新开档**),未命中才报 commander 批新号(TC-06+)。
2. **口径验收** —— 每轮结论句必须**分面写**;出现「全窗干净 / 无异常」而未列盲窗 ⇏ 视为**口径违规**,退回重写。
3. **盲窗必跟踪** —— TC-02 / TC-03 两路盲窗的**闭合判据**(尾条跟上墙钟 + 条目级差集 = 0 / 原生面接线对平)未达成前,不得把这两路当「已覆盖」。
4. **判例台账与指纹卡同步** —— 每轮归档批同时改两处(卡面行 + TC 档补记);只改一处 = 分叉。

## 六、边界(本页不做什么)

1. **不搬台账计数 / 不重算率**:`findings.jsonl` / `runs.jsonl` / `state.json` 归 threatman / 调度面;本页只落结论与口径。
2. **不代取证**:SSH / `ping` / `nc` / `ip neigh` / tailscale / `qm` / 带外 `/api/*` 均为 sysops / operator 执行面。
3. **不定攻击定性**:本轮无任何攻击证据;「属主排障痕迹」只抑制归因,不构成清白证明。
4. **不改判例正文**:TC 档为判例面,本页只引用;修正走各档「补记」段。
5. **不占 J 号**:`J-01~J-05` 已被仓内占用,本批用 TC 前缀(见 §二 编号说明)。

## 七、关联

- 判例库索引(本批首建):[[ccoe-agent/judgements/threat-cases/README]]
- 指纹卡(§七 = 本批增量节):[[ccoe-agent/threat-fingerprints]]
- 前一轮证据页(同制前身 15min 轮):[[ccoe-agent/patrol-2026-12-11T1718Z-threatman-routine-clean]]
- 同族卡页:[[ccoe-agent/case-ssh-audit-face-stall-probe-unwired-2026-12-11]] · [[ccoe-agent/judgements/README]]
- 口径母本:[[ccoe-agent/patrol-2026-12-10T0652Z-telemetry-introspect]] · 资产 / 归因面:[[herdr-ccoe/reference/asset-inventory]]
