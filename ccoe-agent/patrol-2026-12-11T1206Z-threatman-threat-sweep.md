---
name: patrol-2026-12-11T1206Z-threatman-threat-sweep
title: 巡检记录·threatman 威胁基线扫轮(窗 2026-12-11T11:51:51Z→12:06:51Z / 19:51:51–20:06:51 CST)·1 条 P1 主机静默 + 3 项覆盖缺口
status: archived
date: 2026-12-11
tags: [patrol, threat, p1, p2, coverage, telemetry, asset, ssh, audit, ccoe-agent]
---

# 巡检记录:threatman 威胁基线扫轮(窗 `2026-12-11T11:51:51Z`→`12:06:51Z`,即 19:51:51–20:06:51 CST)

> **口径**:本页是**知识层归档**,不是台账。逐条原始记录真源 = threatman 自己的 `agent/data/threatman/findings.jsonl`(+ `runs.jsonl`);本页只记可复用结论、判据边界、判例关联与流转状态。
> **事实来源**:commander 派单转述的 threatman 本轮结果。curator 本面**无主机面 / 无 threatman 运行面访问**,文中时间戳与不可达结论均为**派单原文**,**未复跑**(parquet 未读、`findings.jsonl` 未查、22/9100 未自探)。
> **零值纪律**:全页只出现键名与路径,不落任何凭据值;主机名 / tailnet IP / 端口为资产标识,非敏感值。
> **时区口径**:标题 `T1206Z` = **真 UTC**(窗末 `12:06:51Z`,= 20:06:51 CST),按 [[ccoe-agent/ts-writing-utc-z-card]] 书写(禁 CST 墙钟加 `Z`)。
> 指纹行真源:[[ccoe-agent/threat-fingerprints]](一行一指纹;本页只放本轮证据与流转,已同批更新)。

## 一、裁定(本轮 1 条 P1 + 3 项 P2 覆盖缺口)

| # | 指纹(派单原文键形) | 级 | 本轮事实(派单原文,未复跑) | 裁定 |
| --- | --- | --- | --- | --- |
| 1 | `telem-host-stale:lan-ubuntu`(卡内既有行别名:`host:lan-ubuntu:telemetry-stop-1d`) | **P1** | 指标停报 **>26h**(最后样本 `2026-12-10T09:15:55Z`);**22 / 9100 双口均不可达**;lan-pve `qm`/`pct` 上**无该实例** | **判关机或脱网,非入侵指纹**。判级依据见 §4.1(静默跨 24h + 双口不可达 + 无异常外联形态)⇒ 由上轮 P2 观察项**升 P1**;**待 owner 核实停机原因 / 是否退役** |
| 2 | `cov-flows-empty:window` | P2 | `nsm.flows` **窗内 0 行** | **覆盖缺口**。形态 = **取数面空**,不是「无流量」:库表侧有行且新鲜(资产账 §4 口径 714 万行),故判「出口不在 / 取数面缺」——见 §4.3 |
| 3 | `cov-cloud-local-only` | P2 | 云审计**仅本地落地链**,原生 ActionTrail / CloudAudit 等**未接** | **覆盖缺口**。形态 = **审计面分层缺腿**;「本地链有记录」只证 agent 动作面,不证云控制面(根账号登录 / 新 accesskey / 安全组放开) |
| 4 | `cov-ssh-quiet:window` | P2(**观察项,建议降级记账**) | ssh 面**窗内 0 条**,**白天正常**(前轮全日基线 2509 条) | **合法安静候选,不是覆盖缺口**:窗内 0 条本身不构成缺口,缺口须证「采集器停写」(末样本对时)或「面未接」;本轮只给 0 条 + 白天 ⇒ 只记账,不升 P1(见 §4.3) |

### 1.1 轮次整体结论

- **窗口内无攻击 / 泄露 / 越权迹象,P0 无。**
- 上述「干净」的**有效范围 = 已接线面 × 本窗**:三条覆盖缺口(flows / 云原生审计 / ssh 面)显式挂账,未观测面不因「窗内 0」而变绿(同「空 ≠ 干净」)。
- **主机面唯一 P1 是运维形态(停机/脱网),不是安全事件**;它的敞口面不是「当前失血」,而是**资产台账未核销 + 离线节点 tailnet key 仍在册**(同卡内既有行判据)。

## 二、先例检索(派单附带必答:lan-ubuntu 停机/退役史 + `telem-host-stale` 同族)

**结论:有「同机运维先例」(关机 / 不可达各一条),但无同指纹判例 ⇒ 不立 J 号;也不存在能解释本次停报的既有记录。**

| # | 检索面 | 关键词组 | 命中 | 与本轮的关系 |
| --- | --- | --- | --- | --- |
| A | vault 全库 | `lan-ubuntu` / `关机 维护 退役` / `主动关机 升级 非故障` | [[herdr-ccoe/prds/prd-unified-infra-center]] §主机注记:**「lan-ubuntu 2026-12-01 用户主动关机升级(非故障)」** | **最强先例,但只是「同机同形态」**:证明该机**有过主动关机(非故障)的运维动作** ⇒ 停机假设的**先验优先级高于入侵假设**;**不能继承结论**(12-01 那次≠12-10 起的停报,时点/原因/是否重启均不同) |
| B | `ccoe-agent/` | `lan-ubuntu SSH 不可达` | [[ccoe-agent/adr/adr-0006-remote-subagent]]:lan-ubuntu(`192.168.88.7`)「注:SSH 当时不可达」 | **可达性波动有前例**(ADR 立项当日即不可达)⇒ 22 口不通不是新病,也**不证关机**(当时该机仍在网) |
| C | `herdr-ccoe/reference` | `资产 台账 在册 pve 虚机 核销` | [[herdr-ccoe/reference/asset-inventory]] §1(**lan-ubuntu = 在册 13 台之一,独立机**)· §8(该机 docker 面不可读) | 支撑本轮**关键反证**:`qm`/`pct` 无同名 ⇒ 只证「非 pve 虚机」,**不证销号**(同账 glkvm 亦非 pve 虚机);「在册」与「活着」是两件事,台账未核销才是敞口 |
| D | `herdr-ccoe/tracking` | `expected_silent 静默 状态机` | [[herdr-ccoe/decisions/decision-0028]] 状态机:`ok / stale / silent / expected_silent(**必带 expires_at,≤7d**) / unknown`;实况面 [[herdr-ccoe/tracking/telemetry-inventory]] §2.1.1 | **静默必须走状态机**:登记过的静默(`expected_silent`)才算合法;**未登记的长静默只能记 `silent` ⇒ 该升即升**,不许长期挂 `unknown` 了事 |
| E | `ccoe-agent/judgements/`(J-01+) | 逐档读 `j-06` / `j-07` / 索引页 J-16 | 三条**均不同指纹**(procd env 整组覆盖 / rustls trust anchor / dev 形 workflow shim) | 无同指纹判例 |
| F | 同族指纹卡 | `telem-host-stale` / `指标停报` / `采集停` | 卡内 `host:lan-ubuntu:telemetry-stop-1d`(上轮开档)+ `coverage:telemetry-host-gap:glkvm`(期望集错配) | **同指纹复现,不新开行**:按卡纪律只改 `状态` / `末见` |

**诚实边界**:vault 面**只可见** J-06 / J-07 / J-16;J-01..J-05、J-08..J-15 正文真源在仓内 `ccoe-agent/docs/judgements.md`,**本面无仓访问、未核**——可能藏同族条款。**不臆造 J 号**:本轮 4 条一律以指纹行进卡,升级走 commander 派单后在仓内正文面走号。

## 三、落地(本轮知识层落了什么)

1. **本页**:轮次归档(裁定 / 先例 / 验收 / 边界四段)。
2. **指纹卡同批更新**([[ccoe-agent/threat-fingerprints]]):
   - `host:lan-ubuntu:telemetry-stop-1d`:加派单键形别名 `telem-host-stale:lan-ubuntu`;**P2 → P1**;末见更新;状态改「**P1 待 owner 核实停机原因 / 是否退役**」;判据列加补记(双口不可达入形)。
   - `tooling:nsm-flows:no-output` / `cloud:native-audit-not-wired`:各加派单键形别名(`cov-flows-empty:window` / `cov-cloud-local-only`),末见更新(**不新开行**:同轴不同形)。
   - **新增 1 行** `cov:ssh-audit-quiet:window`(新轴:窗口静默的「合法安静 vs 覆盖缺口」判别)。
3. **devlog 指针**:[[ccoe-agent/devlog]] 同批加一段(惯例:每轮巡检页在 devlog 留一行指针)。
4. **台账机制记账(不搬数)**:threatman **本轮起建 `findings.jsonl`**,下轮起按 **24h 同指纹去重**。知识层分工不变:去重规则 / 计数 / 时间序列归台账,本页只记判据与流转。
5. **处置建议(全部待 owner 批,本轮未执行任何处置)**
   - **#1**:owner 侧核实「停机原因 / 是否退役」→ 定了再走**资产核销** *或* **tailnet key 吊销**(二选一,不并做:核销后吊销是空操作,吊销后核销丢追责线索);核实前**不动**任何面。
   - **#2**:补 `nsm.flows` 取数面(先核返回 schema 契约,再动代码);判级时**不得**把「窗内 0 行」写成「无流量」。
   - **#3**:三云原生审计各接一腿,按「根账号登录 / 新 accesskey / 安全组变更」三类事件优先验通。
   - **#4**:ssh 面按「合法安静」记账即可;若要闭合为缺口,须先给**采集器末样本对时**证据(窗内 0 = 无人登录 ≠ 采集停)。
6. **本轮未做(显式记账)**:不读 parquet / 不复跑 / 不查 `findings.jsonl`(双写=分叉)/ 不吊销 key / 不核销资产 / 不改云审计接线 / **不立 J 号、不改判例正文**。

## 四、验收(判据与证据)

### 4.1 #1 为什么这轮是 P1(判据变了什么)

- **分级不看「恐怖程度」,看两件事**:①**能不能自己恢复**(静默已跨 24h 样本窗,且不是 agent 侧能自愈的形态)②**敞口是否仍开**(资产台账在册未核销 + 离线节点 tailnet key 在册)。两条同向 ⇒ P1。
- **为什么仍不是安全事件**:无外联异常、无提权链、无横向迹象;形态完全可由「关机 / 脱网」解释;且**同机有主动关机非故障先例**(§二 A)。
- **本轮入形(判据列补记)**:「指标停报 + **双口(22 / 9100)不可达** + `qm`/`pct` 无同名 + 在册」= 关机/脱网的**四面对齐**;上轮只有采集面 + 尾网面两面。**双口不可达**是新增的承重证据(采集停只能证 vector/agent 停,双口不通才指向主机不在)。
- **不继承的部分**:上轮「ARP / RST 旁证活着」是 `16:51 CST` 时点结论,早已过期(同卡规则 8:存活性断言必须带时点 + 面)。

### 4.2 静默时长必须按引用时刻重算(本轮记账级勘误)

- 同一末样本 `2026-12-10T09:15:55Z`:上轮页在窗末 `11:09:50Z` 处实为 **25h53m55s**(原文记 `>26h`,略早);本轮窗末 `12:06:51Z` 处为 **26h50m56s**。
- **判据**:静默 / 过期 / `last seen` 这类**时长量一律按引用时刻重算**,不搬上轮文字(同族:旧旁证不继承,数字也不继承)。上轮原文**不改**(时点纪律:历史事实保持原样,勘误走补记)。

### 4.3 三条 P2 的「0 / 缺口」三层归属(下轮一秒认出)

| 指纹 | 「0」是哪一层的 0 | 反向证据长什么样 | 禁写的结论 |
| --- | --- | --- | --- |
| `cov-flows-empty:window` | **取数出口面**:窗内 0 行 | 库表有行且新鲜 ⇒ **数据在、出口不在** | 「无出向流量 / 无横向扫描」 |
| `cov-cloud-local-only` | **覆盖轴**:原生面未接线 | 本地落地链有记录(只覆盖 agent 动作) | 「云上无动作」 |
| `cov-ssh-quiet:window` | **合法安静**:窗内无人登录(白天) | **采集器末样本对时**(而非窗内计数)才判停写 | 「ssh 面覆盖缺口」(未验采集器前不成立) |

**三条通用纪律**:见 0 先问「哪一面 / 有没有行 / 键在不在 / 采集器还活着吗」,再谈异常;「空 ≠ 干净」与「0 条 ≠ 缺面」是同一把尺子的两端。

### 4.4 下一轮怎么一秒认出

1. 拿到「指标停报」:先**分四面登记**(采集 / 双口可达 / 尾网 last seen / 虚拟化 `qm`·`pct`),再看**在册否**;四面对齐 + 在册 ⇒ 关机/脱网形态,开 P1;缺面 ⇒ 只记未判。
2. 拿到「flows 窗内 0 行」:先查**库表行数**;有行 = 出口不在(判取数面),无行 = 采集链(判采集面)。
3. 拿到「云审计 N 条」:先问**几路接线**;只有本地落地链 ⇒ 覆盖缺口不会因本地链新鲜而消失。
4. 拿到「ssh 面窗内 0 条」:先看**是否白天窗 + 有无全日基线**;两个都成立 ⇒ 合法安静,不升 P1、不记缺口。
5. 引用任何「停报 N 小时」:现算。

## 五、边界(本轮不做 / 未做)

1. **未复跑**:所有时间戳、不可达结论、缺口计数均按派单原文;本面无主机面、无 threatman 运行面。
2. **零处置**:资产核销、key 吊销、flows 取数面、云审计接线**一条都没执行**,全部以 owner / commander 批复为前置。
3. **不改资产账**:`ai-ccoe/inventory/machines.md` / [[herdr-ccoe/reference/asset-inventory]] 的 lan-ubuntu 行**不动**(核销/退役属资产账写面,归 sysops + owner 批);本页只留指针与判据。
4. **不替 threatman 记账**:`findings.jsonl` / `runs.jsonl` 归 threatman;本页不复述原始记录,去重规则不在此重写。
5. **不立 J 号、不改判例正文**:仓内 `ccoe-agent/docs/judgements.md` 是 J-xx 真源,本面无仓访问、不代改、不补号。
6. **P1 ≠ 事故**:#1 是**运维形态 + 敞口记账**,全文未出现任何「入侵 / 疑似失陷」的定性;`suspected` 不写成 `confirmed`。

## 关联

- 指纹判据卡(真源,本批已更新):[[ccoe-agent/threat-fingerprints]]
- 上一轮同族页(必同读,§一 #1 即本轮的同一指纹前身):[[ccoe-agent/patrol-2026-12-11T1109Z-threatman-p2-newfaces]]
- 前轮(首轮判断 + 追查定案):[[ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces]]
- 口径母本(空 ≠ 干净):[[ccoe-agent/patrol-2026-12-10T0652Z-telemetry-introspect]] §3.1
- **同机先例(主动关机非故障)**:[[herdr-ccoe/prds/prd-unified-infra-center]] §主机注记
- 可达性先例:[[ccoe-agent/adr/adr-0006-remote-subagent]]
- 资产与归因面:[[herdr-ccoe/reference/asset-inventory]](§1 十三台 / §4 nsm.flows 实况 / §8 缺口)
- 机器册:[[ai-ccoe/inventory/machines]] · 遥测属主面:[[herdr-ccoe/tracking/telemetry-inventory]]
- 静默状态机依据:[[herdr-ccoe/decisions/decision-0028]]
- 判例索引:[[ccoe-agent/judgements/README]] · 他域判例账:[[herdr-ccoe/reference/case-ledger]]
- 时区书写判据:[[ccoe-agent/ts-writing-utc-z-card]] · 开发过程:[[ccoe-agent/devlog]]
