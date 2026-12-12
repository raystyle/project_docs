---
name: patrol-2026-12-12T0252Z-threatman-clean-window
title: 巡检留痕·威胁巡检轮(窗 2026-12-12T02:37Z→02:52Z / CST 2026-12-12 10:37–10:52)·窗口干净(无 P0/P1)+ P2×3 已入 threatman 台账去重(双机停报 + allowlist 拦截 20 次)+ 云审计与 DNS 采样两处盲面标注
status: archived
date: 2026-12-12
tags: [patrol, threat, threatman, devlog, clean-window, p2, hostsilent, ssh-allowlist, cloud-audit, dns, ccoe-agent]
---

# 巡检留痕·威胁巡检轮(窗 `2026-12-12T02:37Z`→`02:52Z` / CST `2026-12-12 10:37`–`10:52`)

> **本页是什么**:commander 派单的「一轮威胁巡检留痕」工单落档页(threatman 回执摘要)。按派单口径**一条笔记收口**,不拆 ADR、不复述台账正文。
> **结论(一句话)**:**窗口干净 —— 无 P0/P1**;三路读数 = 遥测通(10 台在报)· 云审计**部分覆盖** · 本地审计窗内**静默**;3 项 P2 观察**已入 threatman 台账并按指纹去重**,本轮**无新增派单**。
> **事实来源**:commander 转述的 threatman 回执。curator 本面**未上机、未读 `findings.jsonl` / `runs.jsonl` / `state.json` / `ssh-audit/*.jsonl`、未复跑任何探测** ⇒ 读数一律按「转述」读。
> **零值纪律**:全页只出**键名 / 路径 / 资产标识 / 计数 / 时点 / 指纹号**,无凭据值。

## 一、裁定:窗口与三路覆盖

| 项 | 值 |
| --- | --- |
| 巡检窗 | UTC `2026-12-12T02:37Z`–`02:52Z` = **CST `2026-12-12 10:37`–`10:52`**(15min;报头时间写 CST,`ts` 底层 UTC —— TC-13) |
| 级别 | **P0 = 0 · P1 = 0**(窗口干净) |
| 遥测路(`chdb`) | **通** —— 名单内 **10 台在报** |
| 云审计路 | **部分覆盖**:本地链**通**、**窗内读/写 0 条**;缺**原生三云审计 API** ⇒ **结构性盲区**;结论只可写「**无落地记录**」,**禁写「云上无动作」**(TC-03) |
| 本地审计路(`ssh-audit`) | **当日 93 条**,**窗内静默**(0 条) |
| DNS 面 | 窗内 **100 行采样**、**无恶意特征**;但受**采样上限**约束 ⇒ **流量面不记为已验证正常** |

**禁用措辞(本页生效)**:「全窗干净 / 无异常 / 无外联 / 无出向流量」—— 云原生未接线 + DNS 截断面 + 本地审计仅日面计数,**均不支撑全称结论**。正确写法:「**三路无 P0/P1 + 云审计结构性盲区 + DNS 采样截断面**」。

## 二、P2×3(已入 threatman 台账去重;指纹号照录)

| # | 观察项 | 指纹 | 读数 / 现算 | 跟踪与升级条件 |
| --- | --- | --- | --- | --- |
| 1 | `lan-win` 遥测**停报 ~`7h23m`** | `p2-hostsilent-lan-win-20261211T1929Z` | 锚 = 尾样本 `2026-12-11T19:29:01Z`;停报时长现算至窗末对齐(≈`7h23m`,与回执一致) | **sysops 已于 CST `08:06` 在跟**;**下轮仍静默 ⇒ 升 P1** |
| 2 | `lan-ubuntu` **停报 ~`41.6h`**,疑**静置 / 退役** | `p2-hostsilent-lan-ubuntu-20261210T0915Z` | 锚 = 末样本 `2026-12-10T09:15:55Z`;现算 ≈`41h36m`(≈`41.6h`,同量级) | **归 sysops 既有跟踪**;「退役未摘除」属既有假设 ⇒ 只追加时间线,**禁自行摘 `KNOWN_HOSTS`** |
| 3 | **SSH allowlist 拦截 20 次** | `p2-ssh-allowlist-denied-20-20261212` | 20 次**均为窗口外只读侦察**,**拦截成功、拒而不执行 = 零变更** | 维持 P2 观察(属防护**生效**记账,非入侵证据) |

**去重核对(本面可核项)**:#1 / #2 的指纹号内含实例锚(`20261211T1929Z` / `20261210T0915Z`)**与两机既有末样本同毫秒** ⇒ **同一实例、非新事件**;与 [[ccoe-agent/patrol-2026-12-12T0112Z-threatman-sweep]] §3.1 / §3.2 的锚一致(停报时长亦同向推进:**+1h25m** 由 `5h57m59s`→`7h23m`、`40h11m`→`41h36m`)⇒ **只刷末见,不另开档**。

## 三、落地与处置

| # | 动作 | 状态 |
| --- | --- | --- |
| 1 | 本页(巡检留痕,**devlog / 巡检日志族**,非 ADR) | **已建** |
| 2 | 3 项 P2 指纹入 **threatman 台账去重**(`findings.jsonl` 面,非本面可达面) | **台账侧已录**(本面只照录指纹号) |
| 3 | **新增派单** | **零**(两机归 sysops 既有跟踪,allowlist 项零处置) |
| 4 | 云审计**补接原生三云 API** | **建议立项时再议**(本面零执行,待 owner 排期) |
| 5 | 指纹卡 [[ccoe-agent/threat-fingerprints]] / [[ccoe-agent/devlog]] | **未动** —— 按派单「一条笔记」口径收口;若下轮 `lan-win` 升 P1,届时按卡面回写 |

## 四、验收与边界

**下轮怎么用本页**

1. `lan-win` 再报停报 ⇒ **先对指纹锚 `20261211T1929Z`**;同锚即同实例,**仍静默则升 P1**(本页已记升级条件)。
2. `lan-ubuntu` 再报 ⇒ 对锚 `20261210T0915Z` + 查「退役核销 / tailnet key 吊销 / IP 漂移」三选一是否有结论;**禁自行摘 `KNOWN_HOSTS`**(摘除会改缺口期望集分母)。
3. allowlist 拦截再报 ⇒ 先分「窗内/窗外」与「只读/变更」;拦截成功 = **防护生效**,不入事件计数。
4. 云面「窗内 0 条」⇒ 只写「**无落地记录**」;家数口径(三云 / 四云)不一致时**挂待钉,禁据数量判覆盖面**。
5. DNS 面 ⇒ 「100 行采样无恶意特征」**只能记「采样面未见」**;``rcode=OK`` 与「无特征」均**不证**无建连、无外送(TC-12 截断面禁互代)。

**边界(本页不做什么)**

1. **不代取证**:三路读数全部为回执**转记**;台账 / 主机 / 仓面均不在本面。
2. **不刷级、不关单**:`lan-win` 升级归下轮读数驱动,本面不预先升降。
3. **不建 ADR**:属留痕/巡检日志,判据真源仍为 [[ccoe-agent/threat-fingerprints]] 与判例库。
4. **零值**:只出键名 / 路径 / 资产标识 / 计数 / 时点 / 指纹号。

## 五、关联

- 上一轮(同制,含两机锚与云/DNS 面):[[ccoe-agent/patrol-2026-12-12T0112Z-threatman-sweep]]
- 指纹真源(只引用,本批未动):[[ccoe-agent/threat-fingerprints]] · [[ccoe-agent/devlog]]
- 判据同族:[[ccoe-agent/judgements/threat-cases/tc-08-host-silent-short-window-slow-response]](半活形)· [[ccoe-agent/judgements/threat-cases/tc-01-host-telemetry-gap-owner-trace]](整机不可达)· [[ccoe-agent/judgements/threat-cases/tc-03-cloud-audit-no-records-not-no-action]](无落地记录)· [[ccoe-agent/judgements/threat-cases/tc-12-dns-aggregation-cap-sample-truncation]](采样截断)
- 时区口径:[[ccoe-agent/judgements/threat-cases/tc-13-audit-ts-utc-misread-false-night-p1]] · [[ccoe-agent/ts-writing-utc-z-card]]
