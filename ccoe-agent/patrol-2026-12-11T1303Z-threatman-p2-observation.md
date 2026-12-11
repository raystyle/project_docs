---
name: patrol-2026-12-11T1303Z-threatman-p2-observation
title: 巡检记录·threatman 轮(窗 2026-12-11T12:48Z→13:03:38Z / 20:48–21:03:38 CST)·P0/P1 归零 + 3 条 P2 观察项(2 条有先例 / 1 条新面孔)
status: archived
date: 2026-12-11
tags: [patrol, threat, p2, dns, egress, telemetry, ccoe-agent]
---

# 巡检记录:threatman 轮(窗 `2026-12-11T12:48Z`→`13:03:38Z`,即 20:48–21:03:38 CST)

> **口径**:本页是**知识层归档**,不是台账。逐条原始记录真源 = threatman 自己的 `findings.jsonl` / `runs.jsonl`(本目录 `agent/data/threatman/`);本页只记**可复用结论、先例对照、判据边界与流转状态**。
> **事实来源**:commander 派单转述的 threatman 本轮结果 + 原始 parquet 路径。curator 本面**无主机面 / 无 threatman 运行面访问**,文中时间戳、计数、rcode 均为**派单原文**,**未复跑**(parquet 未读、`findings.jsonl` 未查)。
> **零值纪律**:全页只出现**键名**与**路径**,不落任何凭据值;主机名 / LAN 地址 / 域名 / 端口为资产标识,非敏感值。
> **时区口径**:标题 `T1303Z` = **真 UTC**(窗末 `13:03:38Z`),按 [[ccoe-agent/ts-writing-utc-z-card]] 书写(禁 CST 墙钟加 `Z`)。
> 指纹行真源:[[ccoe-agent/threat-fingerprints]](一行一指纹;本页只放本轮证据与流转,已同批更新)。

## 一、裁定(本轮 3 条 P2 观察项;P0 / P1 = 0)

| # | 指纹(派单原文键形) | 级 | 本轮事实(派单原文,未复跑) | 先例对照 | 裁定 |
| --- | --- | --- | --- | --- | --- |
| 1 | `host-metric-stale:lan-ubuntu` | 派单记 **P2**(卡内维持 **P1**) | 主机指标持续停报,末样本 `2026-12-10T09:15:55Z`(**27.8h 前**);窗内 **11/12 台在报**,`staleHosts=[lan-ubuntu]`;证据 `raw/metrics-host-2026-12-11T13-03-38-150Z.parquet`。**threatman 无法核 liveness**(不在其 ssh 白名单) | **有**:卡内行 `host:lan-ubuntu:telemetry-stop-1d`(alias 本键形),**非 J 号**;首见 19:09 CST 轮,T1206Z 轮**升 P1** | **同指纹第 4 轮复现。本轮 P2 是「缺面记账」,不是降级裁定** —— 卡内 P1 **不撤**;建议派运维核实采集面 + 补双口可达面(见 §三.1) |
| 2 | `dns-egress:192.168.88.10:mcp-saas` | P2 | 该源解析外部 SaaS MCP 域:`mcp.honeycomb.io` / `mcp.ext.prod.honeycomb.io` / `mcp.datadoghq.com` / `mcp.notion.com`,`rcode=OK`;证据 `raw/dns-…2026-12-11T13-03-38-153Z.parquet`(派单原文截断,全名回 threatman 台账) | **无同指纹先例** ⇒ **新面孔**;可继承同族判据(卡内规则 7「归因缺面 ≠ 可疑」+ 1109Z 页 §4.1.5「查正常开发域不证清白」);**归因线索有**:`.10` 候选属主 = lan-mac | **观察项**。出站成功只证**行为面**;四个目标域**全库检索均无登记**(`honeycomb` 零命中)⇒ 需 owner **认领**后定,不自行定性(§三.2) |
| 3 | `dns-egress:192.168.88.12-13:api.deepseek.com` | P2 | 源 `192.168.88.12` / `.13` 对 `api.deepseek.com` 出站(A + AAAA,`OK`);**属主待钉** | **有**:卡内行 `dns:192.168.88.12-13:unattributed-src`(19:09 CST 轮首见,**非 J 号**),该轮事实里**已含** `api.deepseek.com` 目标 | **同指纹复现,只改末见**;处置口径继承:补 **DHCP lease / 交换机 FDB** 后再判,**属主仍未钉** ⇒ 仍记**未归因观察项** |

### 1.1 轮次整体结论

- **窗口内 P0 / P1 = 0**,云审计 / 本地审计两路**零事件**,「干净」的**有效范围 = 已接线面 × 本窗**(同「空 ≠ 干净」,见 [[ccoe-agent/patrol-2026-12-10T0652Z-telemetry-introspect]] §3.1)。
- **派单称「三条均为新面孔首报」,与 vault 记录不符,如实勘误**:#1 是**第 4 轮复现**且上轮已升 P1;#3 是**同源对同指纹复现**(域名侧为补强,不是首见);**仅 #2 是真新面孔**。
- 三条的共同点仍是「**下一次会失血**」而非「现在失血」:①采集面 / 属主面 / 归因面**结构性缺口**;②均无外联异常、无提权链、无横向迹象。

## 二、落地(本轮知识层落了什么)

1. **本页**:轮次归档(裁定 / 落地 / 验收 / 边界四段)。
2. **指纹卡同批更新**([[ccoe-agent/threat-fingerprints]]):
   - **新增 1 行** `dns-egress:192.168.88.10:mcp-saas`(新轴:**外部 SaaS 域出站**先分「在册 / 不在册」)。
   - `host:lan-ubuntu:telemetry-stop-1d`:改 `末见` + 状态列加**补记**(本轮 P2 = 缺面记账,非降级);判据列**不动**。
   - `dns:192.168.88.12-13:unattributed-src`:只改 `末见`(加派单键形 alias),**不新开行**。
3. **devlog 一行指针**:[[ccoe-agent/devlog]] 同批加一段(惯例)。
4. **处置建议(全部待 owner 批,本轮零执行)**
   - **#1**:①派 **sysops** 核采集面 liveness(该机不在 threatman ssh 白名单,需另面取证);②补**双口 22 / 9100 可达面**;③在①②未闭合前,**owner 侧「停机 / 退役」定性不变** —— 走资产核销 *或* tailnet key 吊销(二选一,不并做)。
   - **#2**:owner 认领四个目标域(`honeycomb` / `datadog` / `notion` 的 MCP 面)是否属本人工具链;若属预期 ⇒ 转「已认领外部 SaaS 域」记账(不升);若不属 ⇒ 转**外联异常**面再判(届时才谈升级)。属主面:sysops / operator 侧核 `192.168.88.10` 的 DHCP lease。
   - **#3**:同前轮 —— 先对齐 **DHCP lease / 交换机 FDB** 两面再谈归因,复发前不做归因结论。

## 三、验收(判据与证据)

### 3.1 #1 为什么不能按 P2 落档(证据不继承,但也不作废)

- **卡内 P1 的承重证据是「双口 22 / 9100 不可达」**(T1206Z 轮,窗末 `12:06:51Z`)。本轮 threatman **未验该面**(无 ssh 白名单)⇒ 按 §4.4「**缺面 ⇒ 只记未判**」,既**不能**据此升,也**不能**据此降。
- **静默时长现算核对(规则 9)**:`13:03:38Z − 2026-12-10T09:15:55Z = 27h47m43s ≈ 27.8h` ⇒ 派单给的 `27.8h` **自算正确**(对照上轮同末样本在 `12:06:51Z` 处为 `26h50m56s`,数在推进,不是搬旧字符串)。
- **危险读法(禁)**:把「本轮记 P2」读成「已降级 / 已恢复」。**双口面本轮未验 ≠ 已恢复**;「四面对齐 + 在册」的判据门槛没变,只是本轮只拿到两面(采集面 + 在册),缺的两面(threatman 侧可核面 / 虚拟化面)归 sysops。
- **`11/12 台在报` 只记不做结论**:该分母与卡内 `EXPECTED_HOSTS=11` 口径不一致(同轮病理),**缺台须用名单差集**得出,不用计数差(见指纹 `coverage:telemetry-host-gap:glkvm`)。

### 3.2 #2 为什么「不在册」不等于「恶意」(也不等于「清白」)

| 判定面 | 本轮事实 | 能证什么 | 禁写的结论 |
| --- | --- | --- | --- |
| 行为面 | 4 个外部 SaaS MCP 域解析 `rcode=OK`(A/AAAA 出站) | 该源**有出站解析行为** | 「已外联成功 / 数据已外泄」(解析成功 ≠ 建连,更 ≠ 外送成功) |
| 登记面 | 全库检索 `honeycomb` **零命中**;`datadoghq` / `mcp.notion.com` **无登记行**;在册可观测面 = **自建 openobserve**([[herdr-ccoe/reference/asset-inventory]] §2.1/§2.3) | 这四个域**不属在册栈** | 「未授权外联」(未登记 ≠ 未授权) |
| 属主面 | `.10` 候选属主 = **lan-mac**(资产账 §7 #12:册记 `192.168.88.169` / **实测 `.10`**,面板 DNS topClient 首位同证) | 有**归因线索**,可去 **DHCP lease** 面收敛 | 「已钉属主」(台账地址层本就陈旧,见资产账 §7 #12) |

- **判断方向**:`192.168.88.10` 若是**人机主工位**(lan-mac = macOS 人机主工位 + herdr GUI),其上跑 MCP 客户端(AI 桌面工具 / 编辑器)解析 `mcp.*` 外部域属**预期形候选**;这**降低可疑先验**,但**不作定论** —— 认领归 owner,属主归 sysops。
- **同族纪律(规则 7 反向同形)**:查「正常开发域」不证清白,查「不在册域」也不证恶意;两面都只证**登记状态**,不证**授权状态**。

### 3.3 #3 与前轮的口径连续性

- 同一对源地址、同一目标域,前轮已记「`ip neigh` 全表 / 11 台遥测清单 / tailscale 端点**三面均无对应 LAN 地址**」(见 [[ccoe-agent/patrol-2026-12-11T1109Z-threatman-p2-newfaces]] §一 #5)。
- 本轮**新证据只有「出站仍在持续 + A/AAAA 双形」** ⇒ 归因面**一张没补**,故**结论不动**:仍记未归因观察项,**不升、不定性**。

### 3.4 下一轮怎么一秒认出

1. 拿到「某主机指标停报」:先分四面(采集 / 双口 / 尾网 last seen / `qm`·`pct`)再判;**只拿到采集面 = 未判**,不升不降,缺的面点名派出去。
2. 拿到「DNS 出站到外部域」:先问**①源属主钉没钉 ②目标域在不在册**。属主未钉 ⇒ 归因缺面;域不在册 ⇒ 转**认领**,而不是转「威胁」。
3. 拿到「查正常开发域」:既不当清白证据,也不当恶意证据(同族:归因不许单面定)。
4. 引用任何「停报 N 小时」:现算(规则 9)。
5. 拿到「派单说全是新面孔」:先回卡查**同指纹历史**,口径以卡为准(**首报权归台账,首见权归指纹卡**)。

## 四、边界(本轮不做 / 未做)

1. **未复跑**:末样本时间、`staleHosts`、11/12 分母、4 个域名、`rcode` 全部按派单原文;parquet 未读、`findings.jsonl` 未查(双写 = 分叉)。
2. **零处置**:未派运维、未核 DHCP lease、未动采集面、未认领任何域、未吊销 key、未核销资产 —— 全部以 owner / commander 批复为前置。
3. **不立 J 号、不改判例正文**:仓内 `ccoe-agent/docs/judgements.md` 是 J-xx 真源,本面无仓访问、不代改、不补号(见 §五 先例结论)。
4. **不替 threatman 记账**:去重规则 / 计数 / 时间序列归其台账;本页与指纹卡不复述原始记录。
5. **不改资产账**:`ai-ccoe/inventory/machines.md` / [[herdr-ccoe/reference/asset-inventory]] 的 `.10` 归属行**不动**(改地址属资产账写面);本页只留线索与指针。
6. **`suspected` 不写成 `confirmed`**:#2 全文未出现「该源可疑 / 已外泄」的定性;#1 保持「停机或脱网」的运维形态定性,不作入侵定性。

## 五、判例(J-01+)检索结论(派单必答项)

**结论:三条指纹均无 J 号判例 ⇒ 不立 J 号、不补号。** 有先例的两条(#1 / #3)先例都在**指纹卡**(非 J 号面),不是判例账。

| 指纹 | J 号判例 | 非 J 号先例(实际生效面) | 处置口径是否既定 |
| --- | --- | --- | --- |
| `host-metric-stale:lan-ubuntu` | **无** | ✅ 卡行 `host:lan-ubuntu:telemetry-stop-1d`(P1) | **有**(四面归属 + 核销·吊销二选一) |
| `dns-egress:192.168.88.10:mcp-saas` | **无** | ❌ 无同指纹;**同族判据**可继承(规则 7 + 1109Z §4.1.5) | **无先例,新面孔**(本轮立行) |
| `dns-egress:192.168.88.12-13:api.deepseek.com` | **无** | ✅ 卡行 `dns:192.168.88.12-13:unattributed-src` | **有**(补 DHCP lease / FDB 后再判) |

- **检索形(可复现)**:(a) 全库 `判例 J-01` 三组关键词;(b) 本域 `judgements/` 逐档(`j-06` / `j-07` / 索引页 J-16 / J-17 预留)⇒ **均不同指纹**;(c) 指纹卡 `dns` / `egress` / `honeycomb` / `deepseek` / `metric` 面;(d) 同族页 T1651Z / T1109Z / T1206Z 三轮 §二 先例节。
- **诚实边界**:vault 面只**可见** J-06 / J-07 / J-16(+ J-17 预留号);**J-01..J-05 / J-08..J-15 正文真源在仓内 `ccoe-agent/docs/judgements.md`**,本面**无仓访问、未核** —— 可能藏同族条款。**不臆造 J 号。**

## 关联

- 指纹判据卡(真源,本批已更新):[[ccoe-agent/threat-fingerprints]]
- 上一轮(同指纹 #1 的 P1 承重证据 / #3 同源):[[ccoe-agent/patrol-2026-12-11T1206Z-threatman-threat-sweep]]
- 前轮(#3 的同指纹首见 + 归因缺面):[[ccoe-agent/patrol-2026-12-11T1109Z-threatman-p2-newfaces]]
- 首轮(期望集错配定案 / 存活旁证过期教训):[[ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces]]
- 口径母本(空 ≠ 干净):[[ccoe-agent/patrol-2026-12-10T0652Z-telemetry-introspect]] §3.1
- 属主线索(§7 #12 `.10` 实测 / §1 十三台 / §8 缺口):[[herdr-ccoe/reference/asset-inventory]]
- 遥测属主面:[[herdr-ccoe/tracking/telemetry-inventory]] · 静默状态机:[[herdr-ccoe/decisions/decision-0028]]
- 同机运维先例(主动关机非故障):[[herdr-ccoe/prds/prd-unified-infra-center]] §主机注记 · 可达性先例:[[ccoe-agent/adr/adr-0006-remote-subagent]]
- 判例索引:[[ccoe-agent/judgements/README]] · 时区判据:[[ccoe-agent/ts-writing-utc-z-card]] · 开发过程:[[ccoe-agent/devlog]]
