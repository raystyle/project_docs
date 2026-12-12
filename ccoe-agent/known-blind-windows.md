---
name: known-blind-windows
title: 已知盲窗台账(不可观测面清单:云原生审计 / 数据面 / 审计链;已知则写明、未知不洗白)
status: active
date: 2026-12-12
tags: [ledger, coverage, blind-window, cloud-audit, threat, ccoe-agent]
---

# 已知盲窗台账(known-blind-windows)

> **本页是什么**:巡检**不可观测面**的**唯一名册** —— 一行一盲窗,回答「这一面现在能不能判」。
> **与邻档分工(禁互抄)**:①[[ccoe-agent/threat-fingerprints]] = **判据**(这形怎么认、级别怎么定);②[[ccoe-agent/judgements/threat-cases/README]] = **判例正文**(TC-01+);③本页 = **状态名册 + 录入时点 + 处置归属**(接没接、谁去接、何时登记)。
> **为什么单独立档**:「**未知从最严**」需要一个落点 —— 不登记就只会在每轮报告里各写一句、互相矛盾;登记后**报告口径按最严、级别按证据**(见 §三 口径 2)。
> **零值纪律**:只出**面名 / 服务名 / 键名 / 资产标识 / 时点 / 判例号**,**零凭据值**(accesskey / token / secret 值一律不进本页)。

## 一、台账(在册盲窗)

| # | 面(不可观测的东西) | 归属家 / 服务 | 状态 | 不可观测范围 | 判据指针 | 录入时点 · 来源 |
| --- | --- | --- | --- | --- | --- | --- |
| **BW-01** | **阿里云原生审计面** | 阿里云 `ActionTrail` —— **未接入** | **open(未接线)** | 云控制面 **建 / 改 / 删**、**accesskey 变更**、**安全组 / 白名单放开**、**根账号登录** ⇒ 一律**不可判**;结论只能写「**无落地记录**」 | **TC-03**(`J-03`)· [[ccoe-agent/judgements/threat-cases/tc-03-cloud-audit-no-records-not-no-action]];卡行 `cloud:native-audit-not-wired` | **`2026-12-12T08:34:09Z`** = CST `2026-12-12 16:34:09` · **2026-12-12 threatman 巡检轮发现**(窗 `08:17:20Z`–`08:32:20Z`) |
| **BW-02** | **腾讯云原生审计面** | 腾讯云 `CloudAudit` —— **未接入** | **open(未接线)** | 同上(该家控制面写动作不可判) | 同上 | 同上 |
| **BW-03** | **Cloudflare 审计面** | Cloudflare `Audit Log` —— **未接入** | **open(未接线)** | 该家 **DNS / 规则 / Token / 成员权限** 类变更 ⇒ 不可判;**边缘侧写动作**在本地落地链上无投影 | 同上(+ **TC-10** 出站三题:边缘域出站只证行为面) | 同上 |

> **在册三家 = 本轮巡检实列**(阿里 / 腾讯 / Cloudflare);**名单口径待钉**:历史归档面曾列「三云 = 阿里 `ActionTrail` / 腾讯 `CloudAudit` / AWS `CloudTrail`」,且另处有「**四云**」表述(判例库 §5.4 #1)⇒ **API 清单未给全,禁据数量判覆盖面**(家数不改变「未接 = 不可判」的结论,但会让补面清单漏一家)。

## 二、同族已入卡面的盲面(只做指针,**不重复登记**)

> 这些面**已在指纹卡 / 判例正文里有行**,本页**不再造第二条真源**;列在此处只为「一次看全」——判据与状态仍以指针侧为准。

| 面 | 规范键 | 判据 / 判例 | 为何不入本册 |
| --- | --- | --- | --- |
| 出站数据面(`nsm.flows`)零行 | `tooling:nsm-flows:no-output` | **TC-09**(盲面 ≠ 无外传;长期不接 ⇒ 标结构性盲区、不计入「窗口干净」覆盖面) | 卡面已有行 + 判例正文齐备;状态随卡面刷新 |
| 本地 `ssh-audit` JSONL 停写 / 尾条落后 | `coverage:ssh-audit-tail-stale` | **TC-02**(尾条对时 + 静默三形判别) | 同上(能力轴行,逐轮回写末见) |
| 本地 `cloud-audit` JSONL 尾条落后 | `coverage:cloud-audit-tail-stale` | **TC-03** 同族(`tail` 落后 ≠ 链路坏,已 closed / 误报) | 同上 |
| 主机级遥测停报(`lan-win` / `lan-ubuntu`) | `defect:chdb-host-stale:lan-win` · `host:lan-ubuntu:telemetry-stop-1d` | **TC-08** / **TC-01**(P1 维持,主机侧离线) | 属**事件面**,不是「结构性盲面」;级别由卡面承载 |
| 聚合计数构造性恒盲 | `tool:hunt-analysis-telemetry-schema-mismatch` | **TC-04** + 规则 21 / 23 | 工具口径缺口,非面未接 |
| `cc_telemetry`(openobserve)降为参考面 | `coverage:telemetry-org-stop:cc_telemetry` | 判例库 §10.3 #1(降的是**判级主链地位,不是覆盖缺口本身**) | 覆盖缺口仍 open,归卡面 |

## 三、使用口径(三条硬规,本页生效)

1. **报告口径按最严**:本册任一面在**未接线**状态 ⇒ 该面在窗内的结论**只能写「无落地记录 / 不可判」**,**禁写**「云上无动作 / 无外传 / 云面无异常」(TC-03 一句话判据 + TC-09)。
2. **级别按证据,不按「未知」**:缺面**只记未判**,**不自动升 P1**(TC-03:「禁升 P1 的理由与禁降的理由同一条 —— 缺面只记未判,规则 8 / 11」)⇒ 本册条目的**级别 = P2 待升级观察项**(能力轴),**盲窗登记 ≠ 事件**,不进 P 级事件计数。
3. **升级只认新增证据**:①凭据面证据(accesskey 新增 / 权限变更)且**非经已接线面**产生 ②安全组 / 白名单放开**与外部目标叠加** ③根账号登录痕迹 ⇒ 升 **P1** 并派取证(TC-03 §五)。

**另两条防误用**:

4. **不得用「本地落地链新鲜」消解原生面缺位** —— 工具调用面 ≠ 云控制面原生面(TC-03 边界 1)。
5. **不得拿盲面凑「三无」** —— 盲面下的「无外联 / 无写入」是**未判**,不是清白(TC-09 / TC-05 边界 4)。

## 四、维护口径

1. **新盲窗 → 先查本册再登记**:已有同面 ⇒ 只更新「状态 / 录入时点其后一次核验」,**不新开行**。
2. **接线后**:状态改 `closed`(记接线时点 + 批号 + 首日基线对平结果),**不删行**(历史可回看)。
3. **录入时点与来源必填**,取时用 `brainmd_current_datetime`(**不猜日期**);来源写「哪一轮巡检 / 哪份回执发现」,不写「据说」。
4. **本册不做判据**:判据只在 TC 档 / 卡面;本册若与判例冲突,**以判例为准并回改本册**。
5. **处置归属不代行**:接线 / 取证 / 上机均归**工具面 / 云侧 / sysops / cloudops**;owner 批号是接线前置。

## 五、待钉 / 待批(本页零执行)

| # | 项 | 现状 | 归属 |
| --- | --- | --- | --- |
| 1 | **云原生审计 API 名单**(三家?四家?含 AWS `CloudTrail` 与否) | **待钉**(§一 注;禁据数量判覆盖面) | threatman / operator |
| 2 | **三家接线排期 + owner 批号** | **待批**(接线 = 云侧配置 / 工具面改动) | owner |
| 3 | **未接期间的替代取证面**(若有:云侧账单 / 登录通知 / 边缘日志导出) | **待评估** | commander / threatman |
| 4 | **`nsm.flows` 出口接线** | **待批**(接上后本册指针项可转实接面,但仍不删卡行) | commander 自修改流程 + owner |

## 六、关联

- 判例正文:[[ccoe-agent/judgements/threat-cases/tc-03-cloud-audit-no-records-not-no-action]](云面无记录)· [[ccoe-agent/judgements/threat-cases/tc-09-dataplane-flows-no-output-blind-face]](盲面 ≠ 无外传)· [[ccoe-agent/judgements/threat-cases/tc-02-audit-tail-stale-means-blind-window]](审计尾条)· [[ccoe-agent/judgements/threat-cases/tc-10-dns-egress-external-mcp-saas]](出站三题)
- 指纹判据卡(判据真源):[[ccoe-agent/threat-fingerprints]]
- 判例库索引:[[ccoe-agent/judgements/threat-cases/README]]
- 本册首次录入证据页:[[ccoe-agent/patrol-2026-12-12T0817Z-threatman-p2-archive]] §四(录入时点 / 来源)
- 遥测体系台账(邻档,不同面):[[herdr-ccoe/tracking/telemetry-inventory]]


## 七、追加登记与待 owner 批(2026-12-12 `08:40:44Z` / CST `16:40:44`)

> **本节为增量挂载点**(不重排 §一 表):新增一条盲面 **BW-04**,并把三条待办集中挂 owner 批。零值纪律不变。

### 7.1 新增条目(接 §一 编号)

| # | 面(不可观测的东西) | 归属家 / 服务 | 状态 | 不可观测范围 | 判据指针 | 录入时点 · 来源 |
| --- | --- | --- | --- | --- | --- | --- |
| **BW-04** | **薄壳探针无独立审计账** | threatman `ssh_exec`(薄壳 `execFile`)—— **设计上不写审计账** | **open(待 owner 批)** | 巡检「**新面孔**」判定**当前只覆盖 sysops 账**(`appendAudit` 调用方 = `ssh_read_command` / `ssh_change_with_confirm` 两工具);**非 sysops 通道上的动作在审计面不可见** ⇒ 该面只能记**未覆盖** | **TC-02** 形③ / §十 · 规则 16 / 19;同族卡片 [[ccoe-agent/case-ssh-audit-face-stall-probe-unwired-2026-12-11]] | **`2026-12-12T08:40:44Z`** · **本案闭案暴露的上层缺口**(来源:`ssh-audit-gap:lan-linux-sshd-unlogged-20261212` 闭案) |

> **为何单立一行而不归到 BW-01~03**:那三条是**未接的第三方面**;BW-04 是**自家探针的覆盖面缺口** —— 两者处置路径不同(前者接线、后者接 `appendAudit` 或建独立探针账)。

### 7.2 待 owner 批(三项集中挂账;本面零执行)

| # | 待办 | 内容 / 现状 | 归属 |
| --- | --- | --- | --- |
| 1 | **巡检覆盖面**(= BW-04) | 是否给 `ssh_exec` 接 `appendAudit` **或**建**独立探针账** ⇒ 属**工具面改动**,过 commander 自修改流程 | **owner 批** |
| 2 | **资产登记**(非盲窗, **不占 BW 编号**) | **`192.168.88.10`(ccoe 主机本机)不在 `asset_map` 13 台清单内**(未登记主机)⇒ 入资产登记待办 | **sysops / owner** |
| 3 | **云原生审计接线排期** | **BW-01 阿里 `ActionTrail` / BW-02 腾讯 `CloudAudit` / BW-03 Cloudflare `Audit Log`** 均未接 | **owner 批** |

> **台账边界重申**:第 2 项属**资产账**(与盲窗不同面),本册只挂指针、不建条目;资产账补登后本行改 `closed` 并留时点。

### 7.3 本节关联

- 闭案页:[[ccoe-agent/patrol-2026-12-12T0817Z-threatman-p2-archive]] §九(§9.3 待办表)
- 判例面:[[ccoe-agent/judgements/threat-cases/tc-02-audit-tail-stale-means-blind-window]] §十(形③ 定死)
- 卡面回写:[[ccoe-agent/threat-fingerprints]] §二十九
- 上节:§一~§六(本册主表与口径)

## 八、核验回写批(2026-12-12 `09:29Z` / CST `17:29`)—— **BW-01~03 状态不变(仍 open)/ 0 新条目 / 措辞钉为「有限覆盖」**

> **本节为增量挂载点**(同 §七 约定):**不重排 §一 表**、不新开行、不改判据。零值纪律不变。
> **本批性质**:威胁巡检轮(窗 `2026-12-12T09:14Z`–`09:29Z`)的**核验回写** —— 云审计链路仍**仅覆盖云岗本地落地 JSONL**,三云原生面**仍未接入**。

### 8.1 核验结果(三行状态不变)

| # | 面 | 状态 | 本次核验(时点 / 来源) | 变化 |
| --- | --- | --- | --- | --- |
| **BW-01** | 阿里云 `ActionTrail` | **open(未接线)** | `2026-12-12T09:29Z` · 2026-12-12 威胁巡检轮(窗 `09:14Z`–`09:29Z`)| **无变化**(不新开条目、不删行) |
| **BW-02** | 腾讯云 `CloudAudit` | **open(未接线)** | 同上 | 同上 |
| **BW-03** | Cloudflare `Audit Log` | **open(未接线)** | 同上 | 同上 |

### 8.2 措辞钉(本批新增口径,即生效)

1. **「有限覆盖」为默认措词**:接入排期前,云侧结论**一律**写「**有限覆盖 / 无落地记录 / 不可判**」;**禁写**「云侧无写动作 / 云侧无新凭据 / 未放开安全组」(TC-03 边界 1:本地链新鲜不消解原生面缺位)。
2. **「0 写动作」的作用域 = 本地落地链**:该读数为真**不等于**云控制面无写;引用必带「本地链」三字。
3. **家数 / 名单仍待钉**:本轮仍为**三家**(阿里 / 腾讯 / Cloudflare),历史「四云」表述未结 ⇒ **禁据数量判覆盖面**(§五 #1 不变)。
4. **本册不做判据**:本批只登「能不能判」;**升级只认新增证据**(凭据面 / 安全组·白名单放开 / 根账号登录),缺面**不自动升 P1**(§三 口径 2 不变)。

### 8.3 本节关联

- 证据页:[[ccoe-agent/patrol-2026-12-12T0914Z-threatman-p2-archive]] §2.2(云审计覆盖缺口)
- 判例面:[[ccoe-agent/judgements/threat-cases/tc-03-cloud-audit-no-records-not-no-action]] · 索引 [[ccoe-agent/judgements/threat-cases/README]] **§十五**
- 指纹卡:[[ccoe-agent/threat-fingerprints]] **§三十**(#10 行回写)
- 首次录入页:[[ccoe-agent/patrol-2026-12-12T0817Z-threatman-p2-archive]] §四
