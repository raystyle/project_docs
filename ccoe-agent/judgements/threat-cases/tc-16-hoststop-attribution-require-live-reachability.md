---
name: tc-16-hoststop-attribution-require-live-reachability
title: 判例 TC-16 停报归因必须实测可达性 —— 历史 inventory 回执不得作「主机在线」旁证;未实测只能写「未取到 / 不可判」
status: accepted
date: 2026-12-12
tags: [judgement, threat-case, fingerprint, attribution, host-stopreport, false-ok, reachability, false-positive, ccoe-agent]
---

# 判例 TC-16 停报归因 = 先实测可达性,再谈归因

> **一句话判据**:判「遥测停报」的归因(采集面缺口 / 主机下线 / agent 崩溃 / 失联)之前,**必须对目标机取实测可达面** —— **≥2 个独立面交叉**(L2 ICMP × 网关邻居表 × SSH/TCP × 端口扫描),且**时点与结论同窗**;**历史 inventory 回执**(尤其 `scanNodeListen` 类 `ok` + 恒定 ~8s 耗时)**一律不得**作可达旁证 —— 未实测**只能写「未取到 / 不可判」**,**禁写「采集面缺口、可达」**。
> **指纹键(唯一真键)**:**`attrib:hoststop-attribution:require-live-reachability`**(类段 `attrib` = 归因方法论,§19.3 类表在册;无时间戳 / 无窗次 / 无日期,合规则 20)。**别名 / 外观键形**:`hoststop-attribution:require-live-reachability` · `attrib:stopreport-needs-live-probe`(只作别名,**不入类表**、不另计事件)。
> **与既有判例的关系(禁互代)**:规则 29 / [[ccoe-agent/judgements/threat-cases/tc-14-connectivity-receipt-target-mismatch]] 管「`ok` 是不是**对着你要的那台机**给的」;§14.3 / **TC-08 边界补条**管「`ok` 是不是**超时被吞**」;本条管「**能不能用回执替代对目标的实测**」;规则 8 管「断言有没有带**时点 + 面**」⇒ **修一条不抵其他三条**。
> **事实来源**:2026-12-12 威胁巡检轮 sysops 只读复核回执(CST `12-12 11:27` = `03:27Z` 实测)+ 指纹卡 §21.6.2(候选规则 30 全文)/ §23.3 / §24.4 补记 A;立判建议见 [[ccoe-agent/judgements/threat-cases/README]] §11.4 #1。本面**未上机、未复跑探测、未读运行台账**。零值纪律:只出**键名 / 路径 / 资产标识 / 计数 / 时点**。

## 一、裁定

| 项 | 值 |
| --- | --- |
| 立判依据 | 同一误判源**已第 4 次**被当证据用(§12.1 ③ 已撤回 → §21.1 ② 不采纳 → §23.1 不采纳 → §24.1「可达但遥测断」不采纳);失败机制与 TC-13(时区)/ TC-14(`target` 错配)/ 假 `ok`(TC-08 边界补条)**正交** ⇒ 按 §7.2 分例口径独立成例 |
| 号位 | **TC-16**(commander 批「准立」,取号由根裁定;本库不自占号) |
| 观察形 | `lan-win` / `lan-ubuntu` 两机遥测停报;派单引 `inventory scanNodeListen` 回 **`ok`**(耗时落 `8011` / `8013` / `8014` / `8015` / `8019` ms 常量带)作「节点可达」旁证 ⇒ 判「**采集面缺口、非主机下线**」 |
| 实测形(推翻) | 双观测点 ICMP 不通(`.12` `Destination Host Unreachable` 3/3、`.4` 100% 丢包)· 网关邻居表 `FAILED`(同时刻 `.12` / `.4` / `.88` / `.99` 均 `REACHABLE` = 探测面自证)· SSH 20s 超时 / `EHOSTDOWN` · 端口扫描 **0 监听**(同工具对 `lan-linux` **47 条** ⇒ 非假阴)⇒ **主机下线** |
| 判级 | **本条不刷级**(方法论面);两机级别由各自行承载(`defect:chdb-host-stale:lan-win` / `host:lan-ubuntu:telemetry-stop-1d`,均 **P1 维持**) |
| 处置 | **终止以回执替代实测**的写法;修复前该 `ok` 一律「旁证作废」;工具面修复(fail-loud / `reachable` 标志)归 commander 自修改流程 + owner 批,**本面零执行** |
| 状态 | **accepted(判据即生效)**;不新增事件计数、不作复发率分母 |

## 二、判据(顺序不可换)

| 序 | 步骤 | 要回答的问题 | 假若不做的后果 |
| --- | --- | --- | --- |
| ① | **先取实测可达面**(≥2 独立面交叉,时点同窗) | 目标机**此刻**在不在网络上? | 拿历史回执当实测 ⇒ 把「没抛错」读成「主机在线」 |
| ② | **验回执的生成路径**(是否吞异常 / 恒定量耗时 / 有无 `target`) | 这个 `ok` **是怎么来的**? | `8.0s ± 少量毫秒` 的 `ok` 是**超时被吞**的特征形 |
| ③ | **再分三面归因**(主机在跑 / 采集链在写 / agent 进程活) | 停报落在哪一面? | 三面混写 ⇒「采集面缺口」与「主机下线」互相当证据 |
| ④ | **措词定档**:未实测只能写「未取到 / 不可判」 | 结论句能写多重? | 越档写「采集面缺口、可达」= 产出**看起来有证据的假阳性** |

**附带义务(四件,缺一不下结论)**

1. **差异面**:同工具对**同网段健康机**的正向读数(本例 `lan-linux` 扫出 47 条)⇒ 排除**假阴**。
2. **邻居表对照**:同表内其他地址 `REACHABLE` ⇒ 排除**探测面整体故障**。
3. **虚拟化面**:`qm` / `pct` / `net0` MAC 前缀(PVE 虚机 `BC:24:11`)⇒ 排除「虚机被关」形(本例两台 MAC 不符 ⇒ **物理机**)。
4. **时点差**:多机同时停报先比事件时点差(`lan-ubuntu` `42h` vs `lan-win` `7h51m` ⇒ **不同时** ⇒ 不支持「统一采集网关故障」);仅当差在采样精度内才允许「统一点故障」假设入列(且仍需探针面证据,规则 16)。

**为何「先实测后归因」是硬序**:归因在前会**锚定**判读 —— 一旦写成「采集面缺口、可达」,后续 ICMP 不通会被读成「网络抖动」、邻居表 `FAILED` 会被读成「缓存过期」。与规则 24(归因四序)同根,但错位不同:规则 24 管**自家工具链高危命令**的归属;**本条管「可达性这一面有没有实测」** —— 两条都是「先算面、再算级别」。

## 三、落地(本例形)与验收

1. **记账形** = 指纹键 `attrib:hoststop-attribution:require-live-reachability` + 状态 + **实例锚**(停报起点末样本 / 实测时点)+ **证据面清单**(哪几个独立面、各自读数、时点);缺任一 ⇒ 记「缺面」。
2. **停报归因段必写三句**:①实测面与读数 ②「不可判」的部分 ③回执**不**被采纳的理由(生成路径 / `target` / 时点三件)。
3. **验收(本条已过)**:①误判源**第 4 次**误用被识别并撤回;②两机级别**未因回执而降**(P1 维持);③实测面**≥2 独立面交叉**且**同窗**;④结论句未出现「采集面缺口、可达」。
4. **工具面待办(不在本条判据内)**:`scanNodeListen` **fail-loud**(空返回不吐 `ok` / 超时报错 / 显式 `reachable` 标志)—— 优先级已由根**上调为待办,待 owner 排期**(与 §22.2 #32 / 候选规则 31 同族)。

## 四、边界(误判边界;引本判例前必读)

1. **「实测不到」≠ 攻击**。可达性实测只判「在不在网」,**不判意图、不判入侵**;主机下线形态仍可能是断电 / 宕机 / 线缆 / 网口失联。
2. **`ok` 三型错位禁互代**:①`target` 错配(规则 29 / TC-14)②超时被吞(§14.3 / TC-08 边界补条)③**以回执替代实测(本条)**。三者可**叠加**(本例第 4 次误用同时踩②③),但**修一条不抵另两条**。
3. **历史 inventory 回执不是「实测」**。它只是**当时的**一次调用记录,既不含时点保证,也不含目标语义保证;引用必带「哪一次、什么时点、`target` 是谁」。
4. **本条不刷级、不结案**。`lan-win` / `lan-ubuntu` 的 P1 由各自行与实测面承载;本条**不构成**降级或关单理由(规则 11:级别只由证据驱动;计时器到期不关单)。
5. **两机禁合并计数**。形态不同(桌面机睡眠 / 断电 × 断电 / `eth1` carrier down)、末样本不同 ⇒ 只算「两项 P1」,不互为复发率分母。
6. **「主机不可达 ⇒ 采集面恒零」不是「采集面故障」**(补条 D,§21.6.2):push 模型下主机不在网,采集器本就不会写 ⇒ **不得用不可能有读数的面证明该面有问题**(与规则 19 / 规则 10 同根)。
7. **本条不与缺面三兄弟互代**:TC-02(时间轴盲窗)· TC-03(面未接)· TC-09(出口未交付)· TC-12(采样截断)管的是**别的面的缺**;本条只管**可达性面有没有实测**。
8. **禁自行摘 `KNOWN_HOSTS`**:摘除会改 `coverage:telemetry-host-gap:glkvm` 的**期望集(差集分母)** ⇒ 把缺口改成干净;须 owner 批 + 两题各答(资产是否真退役 / tailnet key 是否吊销)。

## 五、关联

- 判据全文(卡面):[[ccoe-agent/threat-fingerprints]] **§21.6.2**(候选规则 30:停报归因必须实测可达性 + 附带义务四件 + 补条 D / E)· **§23.3**(假 `ok` 第 4 例)· **§24.4 补记 A**(第 5-6 例,常量带扩至 `8011`–`8019`)
- 立判建议 / 索引:[[ccoe-agent/judgements/threat-cases/README]] **§九**(sysops 复核回写批)· **§11.4 #1** · **§11.7**(本批落号)
- 事实来源页:[[ccoe-agent/patrol-2026-12-12T0305Z-threatman-clean-window]] §七(sysops 只读复核)· [[ccoe-agent/patrol-2026-12-12T0333Z-threatman-offline-rootcause]] · [[ccoe-agent/patrol-2026-12-12T0402Z-threatman-p2-archive]] · [[ccoe-agent/patrol-2026-12-12T0527Z-threatman-p2-archive]]
- 同指纹命中 / 被本判据承载的两行:[[ccoe-agent/judgements/threat-cases/tc-08-host-silent-short-window-slow-response]](半活形 + 假 `ok` 边界补条)· [[ccoe-agent/judgements/threat-cases/tc-01-host-telemetry-gap-owner-trace]](整机不可达形)
- 禁互代同族:[[ccoe-agent/judgements/threat-cases/tc-14-connectivity-receipt-target-mismatch]](`target`)· [[ccoe-agent/judgements/threat-cases/tc-13-audit-ts-utc-misread-false-night-p1]](时区口径)· [[ccoe-agent/judgements/threat-cases/tc-02-audit-tail-stale-means-blind-window]](尾条对时)· [[ccoe-agent/judgements/threat-cases/tc-09-dataplane-flows-no-output-blind-face]](缺面 ≠ 干净)· [[ccoe-agent/judgements/threat-cases/tc-12-dns-aggregation-cap-sample-truncation]](截断作用域)
- 方法论同根:规则 8(时点 + 面)· 规则 10(0 条先分三形)· 规则 16(先验探针接线)· 规则 19(先问会不会写)· 规则 24(归因四序)· 规则 26(缺键 ≠ 零值)· 规则 29(回执 `target`)
- 开发记录指针:[[ccoe-agent/devlog]](fail-loud 修复已上调为待办)
