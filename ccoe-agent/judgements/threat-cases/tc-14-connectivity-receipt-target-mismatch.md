---
name: tc-14-connectivity-receipt-target-mismatch
title: 判例 TC-14 引用连通性回执前必须核对 target —— ok 只对回执自己的主机成立,禁凭 ok 推断目标主机在线
status: accepted
date: 2026-12-12
tags: [judgement, threat-case, fingerprint, misjudge, receipt, target, connectivity, false-positive, ccoe-agent]
---

# 判例 TC-14 回执 `target` 错配 = 「主机在线」假阳性源

> **一句话判据**:引用任何**连通性回执**(`scanNodeListen` / `ping` / `nc` / `ssh` 探活类)之前,**逐项核对三件** —— ①**`target` 主机**(IP / 主机名)②**`profile` / 通道** ③**时点**;**`ok` 只对该回执自己的 `target` 成立**,**禁凭「`ok`」推断「目标主机在线」**。若回执 `target` ≠ 结论主体 ⇒ 该回执对目标机是 **零信息**(既不证在线,**也不证离线**),只能记「未取到」。
> **指纹键(唯一真键)**:**`misjudge:receipt-target-mismatch`**(类段 `misjudge:` = 判定性质「判读口径错」,不写外观;与 **TC-13** 同类段、**失败机制正交**)。**别名 / 外观键形**:`receipt:target-mismatch` · `attrib:receipt-target-mismatch`(只作别名,不另计事件)。
> **规则号**:**规则 29**(commander 钉 `2026-12-12`,即生效;全文见 [[ccoe-agent/threat-fingerprints]] §19.2)。
> **为何独立成例(commander 裁定)**:①**失败机制正交** —— TC-13 错在「时区口径」(ts 误读),本条错在「**证据主体**」(回执对象);②**会复发** —— 任何**按 `target` 出回执**的工具面都适用,不是一次性事故。
> **事实来源**:2026-12-12 威胁巡检轮 commander 复核回执。本面**未上机、未跑探测、未取回执原文**。零值纪律:只出**键名 / 路径 / 资产标识 / 时点**。

## 一、裁定

| 项 | 值 |
| --- | --- |
| 轮次 / 归档 | 2026-12-12 威胁巡检轮(复核归档同日) |
| 误报形 | 同轮须报「`lan-win` 主机在线仅采集面停报」,旁证引 **sysops `00:06` 回执**;而该回执的 `actual target` = **`lan-linux`(`192.168.88.12`)** —— **回执与结论主体不是同一台机** |
| 复核结论 | **误报**。`lan-win` 实测 = **主机离线**(LAN `ping` **100% 丢包** + `tailscale` **offline**) |
| 本档裁定级别 | **误报(已纠正)**;口径面 **即生效常驻**(规则 29);不入事件计数、不作复发率分母 |
| 危害实质 | 错配的 `ok` 产出**看起来有证据的假阳性**,把离线机的**真因压掉一轮**(与「缺面只记未判」相反:这是**拿了错的证据当证据**) |

## 二、判据(为什么错、错在哪一层)

1. **`ok` 是有主体的**:回执语义 = 「**对该 `target` 的探测**成功」,不是「链路正常」也不是「某主机在」。回执丢了主体就看 `ok`,等于把「另一台机器可连」读成「这台机器在线」。
2. **三件齐备才可引用**:`target` · `profile` / 通道 · 时点。缺任一件 ⇒ 不得作存活旁证。
3. **错配的退化解**:`target ≠ 结论主体` ⇒ 该回执对目标机**零信息**。不得反向下结论(不能因「回执不是这台」就写「这台离线」)—— **离线仍需自己的面**(如 `ping` 100% loss / `tailscale` offline / ARP FAILED)。两题分答。
4. **与三条同族规则 / 补条的错位分工(禁互代)**:
   - **本条** 管「`ok` 是不是**对着你要的那台机**给的」;
   - [[ccoe-agent/judgements/threat-cases/tc-08-host-silent-short-window-slow-response]]「边界补条」管「`ok` 是不是**超时被吞**」(假 `ok`:恒定 8s 级耗时);
   - 规则 8 管「断言有没有带**时点 + 面**」;规则 27 管「属主结论落在**哪一层**(主机 / 通道 / 身份)」。
5. **与 TC-13 的关系**:同属 `misjudge:` 类(判读口径错),**机制正交** —— TC-13 = 时间轴口径(UTC/CST),本条 = 证据主体(回执 `target`);**两条禁互相消解**。

## 三、纠正 / 升级条件

| 方向 | 条件 | 处置 |
| --- | --- | --- |
| **维持(口径常驻)** | 回执三件齐备且 `target` = 结论主体 | 可继续作存活旁证;仍须与 ≥2 个独立面交叉(同 TC-08 补条) |
| **记误报一笔** | 错配 `ok` 被当作在线旁证并抑制了真因(P1 延迟定形) | 回写卡行 + 记误报;不刷级 |
| **升 P2(能力债)** | 回执面**结构上不携 `target` 字段**(无法核对) | 转工具面补字段(如 `target` / `profile` 入回执体)⇒ **commander 自修改流程 + owner 批**,本面零执行 |
| **降 / 关单** | 工具面已强制带 `target`,且连续两轮回执 `target` 与结论主体一致 | 挂「已纠正」,保留历史行 |

## 四、边界

1. **`ok` 不证在线**;**缺配也不证离线** —— 两种反向推论都错。
2. **不替代实测**:主机恢复只认 `ops.metrics_host` 补齐(卡面口径);不认任何单一回执 `ok`。
3. **不刷级**:本条是**口径面**;主机停报 / 可达到的级别归 `host:` / `defect:chdb-host-stale:*` 行。
4. **与「假 `ok`」同族不同错位**:两条都属「先问这个读数是谁给的」,但一个查**超时**、一个查**主体**;修一条**不抵**另一条。
5. **本面零执行**:探活 / 回执面字段变更归 sysops / operator / 工具面;本档只落判据。

## 五、关联

- 规则 29(全文):[[ccoe-agent/threat-fingerprints]] §19.2 · 类段表 `misjudge:`:同 §19.3
- 同批互指判例(时间轴口径侧):[[ccoe-agent/judgements/threat-cases/tc-13-audit-ts-utc-misread-false-night-p1]]
- 同族判例:[[ccoe-agent/judgements/threat-cases/tc-08-host-silent-short-window-slow-response]](假 `ok` 补条 / 半活形三面)· [[ccoe-agent/judgements/threat-cases/tc-01-host-telemetry-gap-owner-trace]](整机不可达形)
- 判例库索引:[[ccoe-agent/judgements/threat-cases/README]](TC-01~TC-14;本批挂 §七)
- 规则:8(时点 + 面)· 27(归属三层)· 29(本条)
