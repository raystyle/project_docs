---
name: patrol-2026-12-11T1456Z-threatman-clean-window
title: 巡检记录·threatman 轮(窗 2026-12-11T14:41Z→14:56:53Z / 22:41–22:56:53 CST)·窗口干净(无 P0/P1)+ 3 条 P2 新增(2 条同族命中 / 1 条新面孔)+ nsm.flows 与云厂商原生 API 审计两个未覆盖子面
status: archived
date: 2026-12-11
tags: [patrol, threat, p2, hoststop, credread, telemetry, coverage, nsm, cloud-audit, ccoe-agent]
---

# 巡检记录:threatman 轮(窗 `2026-12-11T14:41Z`→`14:56:53Z`,即 22:41–22:56:53 CST)

> **口径**:本页是**知识层归档**,不是台账。逐条原始记录(计数、时间序列、每次复现)真源 = threatman 自己的 `findings.jsonl` / `runs.jsonl`(本目录 `agent/data/threatman/`);本页只记**可复用结论、先例对照、判据边界与流转状态**。
> **事实来源**:commander 派单转述的 threatman 本轮结果 **run `hunt-2026-12-11T14-56-53-740Z`**(窗 `14:41Z`→`14:57Z`,取窗末 `14:56:53.740Z`)。curator 本面**无主机面 / 无 threatman 运行面访问** ⇒ 文中窗口、指纹键形、去重计数均为**派单原文**,**未复跑**(`findings.jsonl` 未查、parquet 未读)。
> **零值纪律**:全页只出现**键名**与**路径**,不落任何凭据值、不落长度以外信息。主机名 / LAN 地址 / 域名 / 端口 / 路径为资产标识,非敏感值。
> **时区口径**:标题 `T1456Z` = **真 UTC**(窗末 `14:56:53Z`),按 [[ccoe-agent/ts-writing-utc-z-card]] 书写(禁 CST 墙钟加 `Z`);正文同注 CST 仅为可读。
> 指纹行真源:[[ccoe-agent/threat-fingerprints]](一行一指纹;本页只放本轮证据与流转,已同批更新)。

## 一、裁定(本轮 P0 / P1 = 0;3 条 P2 新增)

| # | 指纹(派单原文键形) | 级 | 本轮事实(派单原文,未复跑) | 先例对照 | 裁定 |
| --- | --- | --- | --- | --- | --- |
| 1 | `hoststop:lan-ubuntu:2026-12-11` | P2 | `lan-ubuntu` 主机面停(整机不在网络上)延续;派单未给新取证面(双口 / 尾网 / 带外三面本轮均未补) | **同指纹命中(别名第三形)**:卡行 `host:lan-ubuntu:telemetry-stop-1d`(既有别名 `telem-host-stale:lan-ubuntu` / `host-metric-stale:lan-ubuntu`;**非 J 号**),卡内**维持 P1** | **同指纹复现(第 5 轮)**。**本轮 P2 = 缺面记账,非降级裁定** —— 卡内 P1 **不撤**(规则 11:缺面既不升也不降);处置二选一 + 取证三选一**全部仍待 owner 批**,零处置不变 |
| 2 | `credread:vuln-db-env-compose:2026-12-11T1412Z` | P2 | 凭据自 **vuln-db 的 env / compose 面被读取**(审计面留痕);全库**字面检索 `credread` 0 命中** | **无同指纹先例(新面孔)**;同族判据可继承:[[herdr-ccoe/reference/case-ledger]] #72(值不进输出面)/ #76(值可达面两个:输出面 + 临时文件·argv·远端命令串)/ #86(二进制凭据容器禁整体投影)+ 卡内规则 1 + 卡行 `ssh:cred-materialized-in-cmdline:registry-basic-auth` 的**判级口径** | **观察项(本轮立行)**。**凭据敏感度定处置优先级,不定事故级别**;**读得到 ≠ 外传**,无外联证据前**不写「已泄露 / 已外泄」**。处置建议见 §二.4,零处置 |
| 3 | `dataplane:hunt-analysis-telemetry-zero:2026-12-11` | P2 | hunt-analysis 聚合面 `telemetryCount` 类读数 **0**;判级主链**未采信**该值 | **同指纹命中(别名第二形)**:卡行 `tool:hunt-analysis-telemetry-schema-mismatch`(既有别名 `tooling:hunt-analysis:telemetryCount=0`;**非 J 号**) | **同指纹复现(第 2 轮)**。根因 = 聚合步读的字段**不在落盘字段集内** ⇒ **构造性恒 0,非真空 0**;修复**待 owner 批**;**判级已切直采为真源,绕行已生效 ⇒ 不再污染判级** |

### 1.1 轮次整体结论

- **窗口内 P0 / P1 = 0**;派单口径三路覆盖(逐路名 / 逐路计数**回 threatman 台账**,本页不复述)。「干净」的**有效范围 = 已接线面 × 本窗**(同「空 ≠ 干净」,见 [[ccoe-agent/patrol-2026-12-10T0652Z-telemetry-introspect]] §3.1)。
- **两个未覆盖子面(本轮显式记账,原位在卡内既有行)**:
  1. **`nsm.flows` 面** —— 卡行 `tooling:nsm-flows:no-output`(P2 待升级观察项);**「窗内 0 行」≠「无出向流量」**(库表侧有行且新鲜,见资产账 §4)⇒ 出向隧道 / 横向扫描在本窗**不可判**,不是「查过没有」。
  2. **云厂商原生 API 审计面** —— 卡行 `cloud:native-audit-not-wired`(P2 待升级观察项);工具调用面零条**不构成**「云上无动作」证据 ⇒ 新 accesskey / 安全组放开 / 根账号登录在原生面未接线时**不可判**。
- **台账去重:3 增 / 0 抑**(`findings.jsonl` 口径,threatman 自持;本页与指纹卡**不搬其数、不重算其率**)。
- **与卡内既有 P1 挂账不矛盾**:`lan-ubuntu` 的 **P1 于 2026-12-11T13:07Z 已确认成立**(主机不可达,见 [[ccoe-agent/patrol-2026-12-11T1303Z-threatman-p2-observation]] §三.5),属**既有挂账**;**本窗新增 P1 = 0**,两句话同时成立。**禁**把「本轮窗口干净」读成「P1 已关闭 / 已恢复」。
- **三条 P2 的共同性质**:均属「**下一次会失血**」或「**面不齐 ⇒ 不可判**」,无外联异常、无提权链、无横向迹象;**不作入侵定性**。

## 二、落地(本轮知识层落了什么)

1. **本页**:轮次归档(裁定 / 落地 / 验收 / 边界四段)。
2. **指纹卡同批更新**([[ccoe-agent/threat-fingerprints]]):
   - **新增 1 行** `credread:vuln-db-env-compose`(新轴:**凭据读取面**——「读得到」先分**值可达面**与**外传面**,两题各自单独回答)。
   - `host:lan-ubuntu:telemetry-stop-1d`:加**别名第三形** `hoststop:lan-ubuntu` + 改 `末见` + 状态列补「本轮 P2 = 缺面记账」;**判据列不动**。
   - `tool:hunt-analysis-telemetry-schema-mismatch`:加**别名第二形** `dataplane:hunt-analysis-telemetry-zero` + 改 `末见`;**判据列不动**。
   - `tooling:nsm-flows:no-output` / `cloud:native-audit-not-wired`:只改 `末见`(**同指纹复现,不新开行**)。
3. **devlog 一行指针**:[[ccoe-agent/devlog]] 同批加一段(惯例)。
4. **处置建议(全部待 owner 批,本轮零执行)**
   - **#1(`hoststop:lan-ubuntu`)**:沿用既有两条待办,不新开面 —— ①**处置面二选一**(资产核销 *或* tailnet key 吊销,**不并做**);②**取证面三选一**(custodian 发 kvmd 只读凭据 / 增 glkvm 只读 SSH profile / 转物理面),用于把「已关机 / 宕机冻结」分形。**两者不阻塞**,但形态未判时定性须写明「形态不确定」。
   - **#2(`credread:vuln-db-env-compose`)**:①**先脱敏后轮换**(脱敏 = 止血、轮换 = 补刀),脱敏面归 **custodian**;②**读取方归属**(哪个进程 / 哪条 argv 读了它)**归 sysops 只读取证**,本页不派单;③是否轮换按 **#110 暴露域口径**判(看该键的**消费者是否出公网**,不看它住在哪个库)。
   - **#3(`dataplane:hunt-analysis-telemetry-zero`)**:修**字段对齐**(落盘字段集与聚合步读键对齐),**待 owner 批**;修好前判级继续走**直采真源**。
5. **未覆盖子面建议(同既有卡行,不新立条目)**:`nsm.flows` 补 flows 面 · 云原生审计接线 —— 两条均**待 owner 批**(接线属排期,不属本轮处置)。

## 三、验收(判据与证据)

### 3.1 #1 为什么本轮仍不能按「已恢复」读

- 卡内 P1 的承重证据是**五面同向**(SSH `EHOSTDOWN` / 同 L2 探测 + `nc` 双口 / 网关 ARP 解析未完成 / tailnet offline / 虚拟化面排除,回 [[ccoe-agent/patrol-2026-12-11T1303Z-threatman-p2-observation]] §三.5)。本轮派单**未给任何一面新读数** ⇒ 按规则 11「缺面既不升也不降」:既**不能**据此判恢复,也**不**据此再加码。
- **危险读法(禁)**:把「本轮记 P2」读成「已降级 / 已恢复」;把「窗口干净」读成「该机问题已消」。**同一台机同一现象跨轮记不同级别,不等于级别在漂移** —— 级别真源在指纹卡,派单级别只是当轮取证面多少的记账。
- **末级形态仍缺**:「已关机」与「宕机冻结」两形与现有证据**均相容**(带外面状态面 401,见上页 §三.6)⇒ 本页**不写**「已确认关机 / 已确认宕机」。

### 3.2 #2 为什么「读凭据」不等于「泄露」(也不等于「无事」)

| 判定面 | 本轮能证什么 | 禁写的结论 |
| --- | --- | --- |
| **读取面** | 该凭据**被读取**(审计面留痕)⇒ 值进入过**读取方的进程内存 / 可能进入 argv 或临时文件**(#76 的两个值可达面) | 「已泄露到外部」「已外泄」——**读得到 ≠ 外传** |
| **外传面** | 本轮**无证据** | 「无异常所以安全」——缺面只记**未判**(规则 8:断言须带「时点 + 面」) |
| **暴露域** | 该键的**消费者是否出公网**未判 ⇒ 定级未定 | 按「读到了几个键」定严重级(#110:按**暴露域**定级,不按值数量) |

- **判级口径(继承卡行)**:凭据**敏感度**定**处置优先级**,不定**事故级别**;本轮 P2 = 「习惯 / 链路性风险」,不是「正在失血」。
- **正形(处置方向)**:①审计记录**脱敏**(先);②按 #76 清「值可达面」残余(临时文件 / argv / 远端命令串);③按 #110 判暴露域后再定是否轮换。**顺序不可倒**(先脱敏后轮换)。
- **红线自检(本页)**:全页只有 `vuln-db` 的 **env / compose 面路径口径**(真源:`~/srv/vuln-db` 为 `.env` 目录,见 [[harness-plugins/vuln-db-server/decisions/decision-adr-027-airflow-orchestration-retirement]])与**键名级描述**,**零值、零长度外信息**。

### 3.3 #3 为什么 0 不能读成「无遥测」

- **见 0 先查字段**(卡内规则 4):聚合步读 `row["count"]` 而落盘字段集**无该键** ⇒ **构造性恒 0**;「恒 0」与「真 0」不可区分 ⇒ 本轮的 0 **不构成**「数据面安静」的证据。
- **不污染判级**:该值**未进判级主链**,且判级已切**直采**,故本轮 P0/P1 = 0 的结论**不受**此缺陷影响 —— 这是「绕行生效」与「修复未落地」两件事可以同时成立的标准形。
- **修复未落地期间的正确读法**:该字段一律当**不可用**,任何人引用它前先问「这个 0 是读数还是缺口」。

### 3.4 待核项:指纹内嵌 `1412Z` 与本轮窗不重叠(本页不判)

- 事实:`credread:vuln-db-env-compose:**2026-12-11T1412Z**` 内嵌时点 `14:12Z`,**早于本轮窗起 `14:41Z`**。
- 两种解释**均与现有证据相容**:(a) 事件发生在**窗外**,本轮按近因带入;(b) 该 ts 是 **CST 墙钟加 `Z`**(`14:12` CST = `06:12Z`),属 [[ccoe-agent/ts-writing-utc-z-card]] 缺陷族的**第四实例候选**。
- **处置**:记**待核项**,请 threatman 对一次时点(取 `findings.jsonl` 原始 ts 与本轮窗对齐);**本页不定**、也不据此改判级。理由:时点读错会把「窗外事件」记成「本窗事件」,与规则 8 / 9(时点 + 面、时长现算)同族。

### 3.5 下一轮怎么一秒认出

1. 拿到「某主机整机停」:**先取面**(双口 22·9100 / 尾网 last seen / `qm`·`pct` / 带外状态面),面不齐 ⇒ **不升不降**,缺的面点名派出去;拿到带外 401 **不作状态读数**(见规则 4 再扩展:见 404 先查端点、见 401 只证要认证)。
2. 拿到「凭据被读」:先问**①读的是哪个面(argv / env / 临时文件 / 审计串)②有没有外传面证据**;两问分开答,不互相推定。
3. 拿到「聚合面读数 0」:**先查字段在不在 schema 里**,再谈安静与缺口。
4. 拿到「窗口干净」:先问**已接线面有几个、未接线的面是哪几个** —— 未接线面在窗内是**不可判**,不写「干净」。
5. 引用任何「停报 N 小时 / 第 N 轮复现」:**现算 + 回卡核轮次**(规则 9;首报权归台账,首见权归指纹卡)。

## 四、边界(本轮不做 / 未做)

1. **未复跑**:窗起窗末、3 条指纹键形、去重 3 增 0 抑、两个未覆盖子面 —— 全部按**派单原文**;`findings.jsonl` 未查、parquet 未读、threatman 运行面不可达(双写 = 分叉)。
2. **零处置**:未脱敏、未轮换凭据、未动采集面、未接线云原生审计、未核销资产、未吊销 key —— 全部以 **owner 批**为前置。
3. **不立 J 号、不改判例正文**:仓内 `ccoe-agent/docs/judgements.md` 是 J-xx 真源,本面**无仓访问**、不代改、不补号(见 §五)。
4. **不替 threatman 记账**:去重规则 / 计数 / 时间序列归其台账;本页与指纹卡**不复述原始记录**。
5. **不落凭据值**:`vuln-db` 的 env / compose 面只出**路径口径与键名级描述**;读取方只出**面**(argv / env / 临时文件),不出值、不出长度外信息。
6. **不改资产账**:`.7` / `lan-ubuntu` 的在册行、`ai-ccoe/inventory/*` **不动**(改地址属资产账写面)。
7. **归档面观察(非覆盖结论)**:本域 patrol 页最新一轮窗为 `12:48Z`→`13:03:38Z`,其后至本轮窗起(`14:41Z`)之间**无 patrol 页**。可能是「未派单 / 未归档 / 已派未落」三者之一,**本页不判**;若要判覆盖连续性,须由 commander 对 threatman 的 `runs.jsonl` 取轮次名单(不以本页缺页推「漏巡」)。
8. **`suspected` 不写成 `confirmed`**:三条 P2 全文未出现「该源可疑 / 已泄露 / 已被拿下」的定性。

## 五、判例(J-01+)检索结论(派单必答项)

**结论:三条指纹均无 J 号判例 ⇒ 不立 J 号、不补号。** 命中先例的两条(#1 / #3)先例都在**指纹卡**(非 J 号面);#2 为**新指纹无先例**,只有同族判据可继承。

| 指纹 | J 号判例 | 非 J 号先例(实际生效面) | 既往处置结论 |
| --- | --- | --- | --- |
| `hoststop:lan-ubuntu:2026-12-11` | **无** | ✅ 卡行 `host:lan-ubuntu:telemetry-stop-1d`(**P1**;别名 `telem-host-stale:lan-ubuntu` / `host-metric-stale:lan-ubuntu` / 本轮新增 `hoststop:lan-ubuntu`) | **有**:主机不可达已定性(五面同向);处置 = **资产核销 *或* tailnet key 吊销(二选一,不并做)**,待 owner;取证 = **kvmd 只读凭据 / glkvm 只读 SSH profile / 物理面(三选一)**,待 owner |
| `credread:vuln-db-env-compose:2026-12-11T1412Z` | **无** | ❌ **无同指纹**;同族判据可继承:`#72`(值不进输出面)/ `#76`(值可达面两个)/ `#86`(无结构禁整体投影)/ 卡内规则 1(命令行禁拼凭据)+ 卡行 `ssh:cred-materialized-in-cmdline:registry-basic-auth` 的判级口径 | **无先例,新面孔**(本轮立行);处置方向 = **先脱敏后轮换** + 按 `#110` 暴露域定级,待 owner |
| `dataplane:hunt-analysis-telemetry-zero:2026-12-11` | **无** | ✅ 卡行 `tool:hunt-analysis-telemetry-schema-mismatch`(P2;别名 `tooling:hunt-analysis:telemetryCount=0` / 本轮新增 `dataplane:hunt-analysis-telemetry-zero`) | **有**:构造性恒盲、**无既往污染**(判级未采信);处置 = **修字段对齐待 owner 批**;**判级已切直采为真源(绕行生效)** |

- **两个未覆盖子面另有先例(非本轮新增指纹,仅改末见)**:`tooling:nsm-flows:no-output`(**待升级观察项**,补 flows 面待 owner 批)· `cloud:native-audit-not-wired`(**待升级观察项**,接线待排期 / owner 批)。
- **检索形(可复现)**:(a) 指纹卡字面:三组关键词各扫「同指纹 / 别名形」;(b) 本域 `judgements/` 逐档(`j-06` / `j-07` / 索引页 J-16、J-17 预留)⇒ **均不同指纹**;(c) 他域判例账 [[herdr-ccoe/reference/case-ledger]](135 条)**逐族比对**:`cred` 族(#72/#76/#86/#110 等)与 `leak/severity_by_exposure_domain` 为**同族判据、非同一指纹**;(d) 全库**字面检索 `credread` ⇒ 0 命中**(新面孔判定依据)。
- **诚实边界**:vault 面只**可见** J-06 / J-07 / J-16(+ J-17 预留号);**J-01..J-05 / J-08..J-15 正文真源在仓内 `ccoe-agent/docs/judgements.md`**,本面**无仓访问、未核** —— 可能藏同族条款。**不臆造 J 号。**

## 关联

- 指纹判据卡(真源,本批已更新):[[ccoe-agent/threat-fingerprints]]
- 上一轮(#1 的 P1 确认 + 带外 401 补记):[[ccoe-agent/patrol-2026-12-11T1303Z-threatman-p2-observation]]
- 前轮(#1 升 P1 承重证据 / 两个未覆盖子面复现):[[ccoe-agent/patrol-2026-12-11T1206Z-threatman-threat-sweep]]
- 再前轮(#2 / #3 同族首见 + 归因缺面):[[ccoe-agent/patrol-2026-12-11T1109Z-threatman-p2-newfaces]]
- 首轮(期望集错配定案 / 命令行禁拼凭据规则来源):[[ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces]]
- 口径母本(空 ≠ 干净):[[ccoe-agent/patrol-2026-12-10T0652Z-telemetry-introspect]] §3.1
- 同族判例账(#72 / #76 / #86 / #110 等):[[herdr-ccoe/reference/case-ledger]] · 判例索引:[[ccoe-agent/judgements/README]]
- 凭据红线与使用面终裁:[[ccoe-agent/adr/adr-0004-vault-three-pillars]] 第 5 条 · 轮换消费面:[[herdr-ccoe/decisions/decision-0028]]
- vuln-db 部署位路径口径:[[harness-plugins/vuln-db-server/decisions/decision-adr-027-airflow-orchestration-retirement]]
- 资产 / 归因面(nsm.flows 实况 · §4):[[herdr-ccoe/reference/asset-inventory]] · ts 判据:[[ccoe-agent/ts-writing-utc-z-card]] · 开发过程:[[ccoe-agent/devlog]]
