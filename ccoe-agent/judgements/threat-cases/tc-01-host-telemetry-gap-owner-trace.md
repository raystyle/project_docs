---
name: tc-01-host-telemetry-gap-owner-trace
title: 判例 TC-01 主机级遥测缺失先找属主排障痕迹 —— 有痕迹抑制「攻击」定性,但不撤销既有级别(派单号 J-01)
status: accepted
date: 2026-12-11
tags: [judgement, threat-case, fingerprint, p2, telemetry, coverage, ccoe-agent]
---

# 判例 TC-01 主机级遥测缺失先找属主排障痕迹

> **一句话判据**:**主机级遥测缺失先查「属主/运维排障痕迹」再定性** —— 缺口窗内目标链路上有属主排障动作(`arping` / `brctl` / `swconfig` / `logread`)⇒ 判**观察**,不作攻击定性;但**「有属主痕迹」只抑制攻击归因,不撤销既有级别**,且该机未恢复前**一律按盲窗计**。
> **分级双面(本判例要点)**:派单面记 **P2 观察(单轮面)**;卡面 `host:lan-ubuntu:telemetry-stop-1d` 为 **P1 维持(累计面,六面同向)**。两面**并记不互消** —— 派单级别是**缺面记账**,不是降级裁定(判据卡规则 11 第四实例)。引用时按面标注,不得折叠成一个级别。
> **事实来源**:威胁巡检第 1 轮派单回执(commander 转述 threatman 台账)。curator 本面**未读 `findings.jsonl` / 未取 `ops.metrics_host` / 未跑任何主机命令**(主机面归 sysops)。
> **零值纪律**:只出**键名 / 路径 / 资产标识**(主机名、LAN 地址、tailnet 地址为资产标识,非敏感值),不落任何凭据值。

## 一、窗口

| 项 | 值 |
| --- | --- |
| 巡检窗 | `2026-12-11T19:04Z`→`19:19Z`(CST 2026-12-12 03:04–03:19) |
| 轮次 | **威胁巡检制第 1 轮**(threatman 三路错峰轮扫:遥测 / 云审计 / 本地审计) |
| 事件面窗口 | **约 24h**(主机级停报,跨多轮累计;非本 15min 窗内事件) |
| 旁证窗(**另一面**) | `17:22Z`–`18:13Z`(CST 01:22–02:13)= wrt 侧排障痕迹窗,与判例 TC-05 **同窗同线索** |

## 二、路径 / 数据源

- 遥测面:`chdb` 库 `ops.metrics_host`(**名单 12 台 / 在报 11 台**;`missingHosts=["lan-ubuntu"]`)。
- 可靠性面:`tailscale` 节点表(地址 `100.64.0.6`,`offline`,`last seen 1d ago`)。
- 属主痕迹面:`wrt`(immortalwrt)本地排障命令痕迹(`arping` / `brctl` / `swconfig` / `logread`)。
- **不经本面**:`findings.jsonl` / `runs.jsonl` / `state.json` 台账面归 threatman / 调度面(本面不可达,不代报计数)。

## 三、关键证据

1. **缺口清单实算**:`missingHosts=["lan-ubuntu"]` —— 名单差集只此一台,与判据卡 `coverage:telemetry-host-gap:glkvm` 定论(12 vs 11 = lan-ubuntu 一台)一致。
2. **节点面**:`tailscale` `offline`,`last seen 1d ago`(与卡面末样本 `2026-12-10T09:15:55Z` / 离网 `2026-12-10T09:32:30Z` 同量级;停报时长**现算**至窗末 `19:19Z` = **34h03m**(末样本起)/ **33h46m**(离网起)。
3. **属主痕迹面(本轮新增)**:`wrt` 上 `17:22Z`–`18:13Z` 有 `arping` / `brctl` / `swconfig` / `logread` 排障痕迹 ⇒ **有人在该窗做过链路层排障**,形似属主 / sysops 主动作。
4. **形态面**:卡面已积累六面同向(SSH 超时 / L2 100% loss / 网关 ARP incomplete / tailnet 离线 / `qm list` 空 ⇒ 物理机 / `tx>0`·`rx=0`);本轮**未新增**可定形的面。

## 四、判级理由

- **判 P2 观察(派单面)**:单轮只拿到「缺口 + 节点离线 + 属主痕迹」三面,**缺**可定形面(带外 KVM 画面);按判据卡规则 11,**缺面既不升也不降**,本轮不作攻击定性。
- **不写「攻击 / 入侵」**:属主排障痕迹是**反证方向**的证据(指向维护动作),按规则 7(归因缺面 ≠ 可疑)与规则 8(断言须带时点 + 面),只能记「观察到排障动作」,不能记「有人恶意停服」。
- **也不写「已恢复 / 无风险」**:痕迹只证**有人处理**,不证**已恢复** —— 恢复的唯一判据是 `ops.metrics_host` 该机**补齐在报**(卡面恢复条件)。
- **P1 不撤**:卡面 P1 由六面同向支撑;本轮未拿到「面为阴」的新证据(规则 11 反向不适用)⇒ 维持。
- **报告口径**:该机**恢复前按盲窗计** —— 其覆盖缺位必须在结论里显式列出,不得并入「全窗干净」。

## 五、升级 / 降级条件

| 方向 | 条件 | 处置 |
| --- | --- | --- |
| **升级 P1(卡面已 P1,此处指「升为安全事件」)** | 属主痕迹**之外**出现出站/横向/凭据面证据(外联新目标、跨段建立成功、凭据读取面命中) | 派 threatman 出独立指纹 + commander 派单取证 |
| **升级(形态定论)** | 带外 KVM 画面到手(黑屏 + ATX 态 ⇒ 断电/电源;画面定格/panic ⇒ 硬挂) | 归 operator / custodian 取证面,**非本面** |
| **维持 P2** | 只有缺口 + 离线 + 属主痕迹,无可定形面 | 零处置,按盲窗记账 |
| **降级 / 关单** | `ops.metrics_host` 该机**恢复在报且样本补齐** | 关单;`rx 0` / `STALE` / `observe` 级先验**均不作**恢复证据(规则 13) |

## 六、边界

1. **不代做主机取证**:`ping` / `nc` / `ip neigh` / 网关 ARP / `tailscale status` / `qm list` / 带外 `/api/*` 均为 sysops / operator 执行面;本档只落**结论与证据摘要**。
2. **「有属主痕迹」不是清白证明**:痕迹只覆盖被采集到的那几条命令与那个时窗;窗外与未采集面**仍为未判**(规则 10)。
3. **时长一律现算**(规则 9):不得搬上一轮的「N 小时」字符串;本档给出的 34h03m / 33h46m 以窗末 `19:19Z` 为参考时刻。
4. **不写「已关机」**:「断电 / 电源故障」与「硬挂死 / 内核冻结」两形仍相容,`rx 0` 与「硬挂后网卡停发」也相容。
5. **级别冲突处置**:派单 P2 与卡面 P1 并记,**禁**用「本轮派单是 P2」反推「卡面 P1 撤回」。

## 七、关联

- 指纹卡行(唯一真键):[[ccoe-agent/threat-fingerprints]] `host:lan-ubuntu:telemetry-stop-1d`(别名:`host-stopreport:lan-ubuntu` · `telem-host-stale:lan-ubuntu` · `host-metric-stale:lan-ubuntu` · `hoststop:lan-ubuntu` · `hoststop:lan-ubuntu:2026-12-11`)· 覆盖口径行 `coverage:telemetry-host-gap:glkvm`
- 同轮同线索判例:[[ccoe-agent/judgements/threat-cases/tc-05-wrt-netdiag-destructive-auto-approval]](同窗 `17:22Z`–`18:13Z`)
- 轮次证据页:[[ccoe-agent/patrol-2026-12-11T1904Z-threatman-r1-tri-source]]
- 判例库索引:[[ccoe-agent/judgements/threat-cases/README]]
- 先例面(判据来源):[[ccoe-agent/patrol-2026-12-11T1206Z-threatman-threat-sweep]] §一 #1(升 P1)· [[ccoe-agent/patrol-2026-12-11T1718Z-threatman-routine-clean]] §3.1(归因更新)
