---
name: patrol-2026-12-11T1109Z-threatman-p2-newfaces
title: 巡检记录·threatman 轮(窗 2026-12-11T10:54:50Z→11:09:50Z / 18:54:50–19:09:50 CST)·5 条 P2 观察项归档
status: archived
date: 2026-12-11
tags: [patrol, threat, p2, coverage, audit, dns, asset, ccoe-agent]
---

# 巡检记录:threatman 轮(窗 `2026-12-11T10:54:50Z`→`11:09:50Z`,即 18:54:50–19:09:50 CST)

> **口径**:本页是**知识层归档**,不是台账。逐条原始记录(计数、时间序列、每次复现)真源 = threatman 自己的 `findings.jsonl` / `runs.jsonl`;**本页只记可复用结论、判据边界、判例关联与流转状态**,不与台账堆叠。
> **事实来源**:commander 派单转述的 threatman 本轮结果 + 原始数据路径。curator 本面**无主机面 / 无 threatman 运行面访问**,文中计数与时间戳均为**派单原文**,**未复跑**(parquet 未读、`findings.jsonl` 未查)。引用前回台账与本轮工单取原文。
> **零值纪律**:全页只出现**键名**与**路径**,不落任何凭据值。本轮 5 条均无凭据面,记的 IP / 主机名 / 域名均为资产标识,非敏感值。
> **时区口径**:标题 `T1109Z` 为**真 UTC**(= 19:09 CST 窗末),非「CST 墙钟加 Z」写法 —— 见 [[ccoe-agent/ts-writing-utc-z-card]](同族页曾以文件名后缀犯过此缺陷,本页刻意按 UTC 落)。
> 指纹行真源:[[ccoe-agent/threat-fingerprints]](一行一指纹,本页只放本轮证据与流转,已同批加行)。

## 一、裁定(本轮 5 条 P2 新面孔)

| # | 指纹(原文保留) | 级 | 本轮事实(派单原文,未复跑) | 裁定 |
| --- | --- | --- | --- | --- |
| 1 | `host:lan-ubuntu:telemetry-stop-1d` | P2 | lan-ubuntu(`100.64.0.6`)主机指标末次上报 `2026-12-10 09:15:55Z`(**>26h**),tailscale **offline / last seen 1d**;lan-pve `qm`/`pct` 无同名 VM/CT。形态 = **资产台账未核销 + 离线节点 tailnet key 仍在册** | **待升级观察项**。三面分别归属:采集面(指标停)/ 尾网面(offline 1d)/ 虚拟化面(qm·pct 无同名)。**建议**:核销资产 **或** 吊销 tailnet key(二者择一即可闭合敞口,不是两步) |
| 2 | `tooling:hunt-analysis:telemetryCount=0` | P2 | `hunt_analysis` 在 **15min / 5min 两窗**均 `telemetryCount:0`;而 `threat_patrol` **直采** metrics **77 行** + dns **100 行**已落 parquet。**本轮判级已改用直采为真源** | **同指纹复现**(卡内既有行 `tool:hunt-analysis-telemetry-schema-mismatch`)⇒ **不新开行**,只更新末见/状态。新事实 = **判级绕行已生效**(直采为真源)⇒ 污染风险闭环;聚合步仍未修 |
| 3 | `tooling:nsm-flows:no-output` | P2 | 源声明 `nsm.flows`,但返回对象**无 `flows` 字段** ⇒ 出向隧道 / 横向扫描**无法判** | **待升级观察项**。形态 = **数据在、出口不在**(库表侧 nsm.flows 714 万行且新鲜,见 [[herdr-ccoe/reference/asset-inventory]] §4)⇒ 判「取数面缺字段」,不判「无流」。**建议**:补 `flows` 面 |
| 4 | `cloud:native-audit-not-wired` | P2 | 云审计只有 **MCP 工具调用面** JSONL;ActionTrail / CloudAudit / CloudTrail **原生面未接线**。盲区 = 新 accesskey / 安全组放开 / **根账号登录** | **待升级观察项**。形态 = **审计覆盖面缺口**,不是「云上无动作」。**建议**:排期接线(三云各一腿) |
| 5 | `dns:192.168.88.12-13:unattributed-src` | P2 | `nsm.dns` 窗内源 `192.168.88.12` / `.13` 查**正常开发域**(`api.deepseek.com` / `deb.debian.org` / `github.com`),但 lan-linux `ip neigh` 全表、11 台遥测清单、tailscale 端点**均无对应 LAN 地址** ⇒ **属主未钉,不归因** | **待升级观察项**。形态 = **归因缺面**,不是可疑主机。**建议**:下轮复发补 **DHCP lease / 交换机 FDB** 后再判 |

**五条共同的「为什么是 P2 观察项而不是 P1」**:①均无外联异常、无提权链、无「正在失血」的证据;②每条都能由**既有结构的已知缺口**解释(期望集口径 / 聚合字段 / 取数面未接 / 覆盖未接线 / 归因面未接);③五条都属于「**下一次会失血**」而非「现在失血」。

### 1.1 轮次整体结论(本轮)

- **窗口内已观测面干净:无 P0 / P1。** 该结论的**证据面** = 三路检查点(下列),不是「没看见告警」。
- **遥测面**:直采 metrics **77 行**(**11/12 台在报**)、dns **100 行**。
- **云审计面**:窗内 **0 条**;12h 扩窗 **205 条** = 只读 **190** / 写 **10** / 失败 **5**;写动作**均在白天 08:40–09:54 CST**、身份 `operator`、pier 编排域、**无新 accesskey / 无安全组放开**。
- **本地审计面**:`ssh-audit` 窗内 **0 条**(全日 **2509**;新面孔 **25 条全在窗口前**已入台账)。
- **原始数据**:`agent/data/threatman/raw/{metrics-host,dns}-2026-12-11T11-10-51*.parquet`、`ssh-audit/cloud-audit-2026-12-11.parquet`;台账 `findings.jsonl` / `runs.jsonl` 已记(threatman 自持)。

> **「干净」的边界(必读)**:上列「0 条」全部是**已接线面的 0**,不是「全云全网的 0」。#4 的原生面未接线、#3 的 flows 面不可判、#5 的源属主未钉 ⇒ 本轮干净结论的**有效范围 = 已观测面**,未观测面在 #3 / #4 / #5 三条里显式挂账。

## 二、落地(本轮知识层落了什么 / 建议了什么)

1. **本轮归档**:本页(轮次归档)+ [[ccoe-agent/threat-fingerprints]] **同批加 4 行、更新 1 行**(指纹卡加行纪律:新指纹加行、同指纹只改状态/末见)。
2. **判例检索已做(结论见 §三)**:vault 可见判例**无同指纹先例** ⇒ **不立 J 号、不补号**;5 条一律记 **待升级观察项**,升级路径走 commander 派单 + 仓内 `ccoe-agent/docs/judgements.md` 正文面走号。
3. **处置建议(全部待 owner 批,本轮未执行任何处置)**
   - #1:sysops 侧确认 lan-ubuntu 是**已退役待核销**还是**掉线待复活**;定了再走「资产核销」**或**「tailnet key 吊销」——**先定性再选动作**,不要两边都做(核销后吊销是空操作,吊销后核销会丢追责线索)。
   - #2:修聚合步字段对齐(`landTelemetryStep` 落盘字段集 ↔ 聚合步读取键);修前**判级继续走直采**,不动判级主链。
   - #3:补 `nsm` 取数面的 `flows` 键(先核返回 schema 契约,再动代码)。
   - #4:三云原生审计各接一腿(ActionTrail / CloudAudit / CloudTrail),按「根账号登录 + 新 accesskey + 安全组变更」三类事件优先验通。
   - #5:先把 **DHCP lease / 交换机 FDB** 两面对齐成归因取数面,再接进 `nsm` 侧;复发前不做归因结论。
4. **本轮未做的(显式记账)**:不写 `findings.jsonl`(双写 = 分叉);不改主机 / 不吊销 key / 不动云审计接线 / 不读 parquet 复算;**不立 J 号、不改判例正文**。

## 三、判例库检索结论(J-01+,本轮必答题)

**结论:无同指纹先例 ⇒ 不立 J 号,5 条全部记「待升级观察项」。** 检索形与范围(可复现):

| 检索面 | 关键词组 | 命中 |
| --- | --- | --- |
| `ccoe-agent/` 全目录(含 `judgements/`) | `nsm flows 隧道 横向扫描 流面` / `CloudTrail ActionTrail 云审计 原生面 接线` / `tailnet key 吊销 离线节点 资产核销` | **无同指纹**;命中为凭据分发/轮换面、dev 形态面 |
| `herdr-ccoe/reference`(他域判例账 `case-ledger.md`) | `采集停 上报中断 离线 属主未定 归因缺面 探针` | **有同族、无同指纹**:命中项为「探针锚点须必然存在」族(#112 `http/401_not_handler_proof` 同级) |
| `herdr-ccoe/tracking` + `herdr-ccoe/reference/asset-inventory` | `nsm flows 采集 属主 活写 静默 空壳` / `192.168.88 DHCP lease 交换机 FDB 归属` | **同族口径**命中 2 处(详见 §4.1),指向「双面判活写」与「LAN 地址台账已陈旧」 |
| `ccoe-agent/judgements/` 现有档 | 逐档读(`j-06` / `j-07` / 索引页 J-16) | 三条**均不同指纹**(procd env 覆盖 / rustls trust anchor / dev 模式 workflow shim) |

**诚实边界**:vault 面**只可见** J-06 / J-07 / J-16(`[[ccoe-agent/judgements/README]]` 自述 J-01..J-05、J-08..J-15 正文真源在仓内 `ccoe-agent/docs/judgements.md`)。**本面无仓访问** ⇒ 那 12 条编号**未核**,可能藏同族条款。**不臆造 J 号**:本轮 5 条一律以「待升级观察项」+ 指纹键入卡,升级由 commander 派单后在仓内正文面走号。

## 四、验收(判据与证据)

### 4.1 与同族既有口径的关联(只留指针,不另立条目)

1. **#1 同族 = 卡内 `coverage:telemetry-host-gap:glkvm`(强关联,须同读)**:该行记「期望集错配」定案,且**其 §6.1 已点明 lan-ubuntu 与 glkvm 是两台真缺口、「两台均活着、但 vector 未上报」(ARP / RST 旁证)**。本轮 #1 是**同一台机器的另一面证据**:尾网面已 `offline 1d`。
   ⇒ **知识层最值钱的一条**:那条「活着」结论是 **16:51 CST 时点**的旁证;**存活性断言必须带时点**,旧旁证不能继承。同机两条指纹(采集缺口 / 资产未核销)**不合并**:判据轴不同(那条判「采集面」,这条判「资产与 key 面」)。
2. **#2 = 卡内既有行本尊**:`tool:hunt-analysis-telemetry-schema-mismatch`(聚合步读 `row["count"]`、落盘无该键 ⇒ 恒 0 且非真空 0)。本轮补一条**新事实**:判级已切直采 ⇒ **该指纹不再污染判级**;「未采信」从**判断**升级为**机制**(绕行生效)。
3. **#3 同族 = 卡内「可复用规则 4:见 0 先查字段」+ [[herdr-ccoe/tracking/telemetry-inventory]] 的「活写 / 静默 / 空壳」双面判**:本轮把「见 0 先查字段」**扩到「见无字段先查键在不在」** —— 空输出同样要分三层(库表有无行 / 返回 schema 有无该键 / 源声明名),三层的证据面完全不同。
4. **#4 同族 = 卡内 `coverage:cloud-audit-tail-stale`(同文件、不同轴)** + 卡内规则 2「**空 ≠ 干净**」+ [[ccoe-agent/patrol-2026-12-10T0652Z-telemetry-introspect]] §3.1(**只认新样本到账 / 锚推进,不认窗口 0 行**)。
   ⇒ **轴不同,故必须分开记**:那条判「时间轴落后」(已裁定为误报),这条判「**覆盖轴缺面**」—— 覆盖面缺口**不会**因为「tail 是新鲜的」而消失。
5. **#5 同族 = [[herdr-ccoe/reference/asset-inventory]] §7 待决策 #12**(lan-mac 册记 `192.168.88.169` / 实测 `.10`,地址陈旧):该账已自认**LAN 地址层是台账负债** ⇒ `.12` / `.13` 钉不住属主属**同源结构性缺口**,不是本轮新病。另叠 [[herdr-ccoe/reference/case-ledger]] 族「不用单源定活死」的判据同形:**归因也不许单面定**。

### 4.2 下一轮怎么一秒认出(判据,已入指纹卡)

- **#1**:拿到「指标停」先**分三面登记**(采集 / 尾网 offline·last seen / 虚拟化 qm·pct),再判形态。**`qm`/`pct` 无同名只证「非 pve 虚机」——lan-ubuntu 是资产账 §1 在册 13 台里的独立机,该账同页 glkvm 亦非 pve 虚机 ⇒ 缺名不证销号。** 形态成立的门槛 = **资产台账在册 + 尾网 offline + 采集停**同向;处置二选一(核销 **或** 吊销 key),不并做。
- **#2**:看到 `telemetryCount:0` 先问**「直采有没有行」**:直采有行 = 聚合面坏(本轮形态);直采也无行 = 真无数据。两种形态的处置完全不同(修字段 vs 查采集链)。
- **#3**:看到「源声明了但返回无此字段」,先查**库表有没有行**(资产账口径:714 万行、新鲜)⇒ 有行即「数据在、出口不在」,判取数面,别写成「无出向流量」。
- **#4**:看到「云审计 0 条」先问**「几路接线」**:只有 MCP 工具调用面 ⇒ 该 0 条**只覆盖 agent 动作**,根账号登录 / 新 accesskey / 安全组放开**结构性不可判**(不是「查过没有」)。
- **#5**:看到「源地址钉不住属主」先列**已接线的归因面**(`ip neigh` / 遥测清单 / tailnet 端点)再点**缺的面**(DHCP lease / 交换机 FDB);缺面存在 ⇒ 只记**未归因**。**查正常开发域既不证清白也不证恶意**(正常域复用为 C2 是行业常态,反之也成立)。

## 五、边界(本轮不做 / 未做)

1. **未复跑**:parquet 行数(77 / 100)、三路检查点计数、90 分钟窗时间戳、`ip neigh` 全表 —— 全部按派单原文记录。
2. **零处置**:key 吊销、资产核销、聚合步/P 取数面/云审计接线的任何改动**一条都没执行**,全部以 owner / commander 批复为前置。
3. **不立 J 号、不改判例正文**:`ccoe-agent/docs/judgements.md` 是 J-xx 编号与正文真源,本面无仓访问、不代改、不补号。
4. **不替 threatman 记账**:`findings.jsonl` / `runs.jsonl` 归 threatman;本页与指纹卡**不复述原始记录**,避免同一事实两处维护。
5. **「11/12 台在报」只记不做结论**:该分母与卡内 `EXPECTED_HOSTS=11`(硬编码魔数)口径**不一致**,两轮分母数值不同正是「期望集非名单」的病理表现;本轮**不推断名单已改**,列为观察项,与 #1 同批待拟。
6. **`suspected` 不写成 `confirmed`**:#5 的「查正常开发域」是**行为描述**,不是清白证明,也不是恶意线索 —— 全文未出现任何「该源可疑」的定性。

## 关联

- 指纹卡(真源,本批已加行):[[ccoe-agent/threat-fingerprints]]
- 上一轮同族页(必同读):[[ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces]](§6.1 lan-ubuntu 存活旁证 / §6.2 新增两条指纹)
- 口径母本:[[ccoe-agent/patrol-2026-12-10T0652Z-telemetry-introspect]](§3.1「空 ≠ 干净」)
- 资产与归因面:[[herdr-ccoe/reference/asset-inventory]](§1 十三台 / §4 nsm.flows 实况 / §7 #12 地址陈旧 / §7 #16 登记矛盾)
- 遥测属主面:[[herdr-ccoe/tracking/telemetry-inventory]](属主 × 流 × 接入面 / 活写·静默·空壳双面判)
- 判例索引:[[ccoe-agent/judgements/README]] · 他域判例账:[[herdr-ccoe/reference/case-ledger]]
- 时区书写判据:[[ccoe-agent/ts-writing-utc-z-card]] · 开发过程:[[ccoe-agent/devlog]]
