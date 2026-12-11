---
name: patrol-2026-12-11T2333Z-threatman-p2-archive
title: 归档批·威胁巡检轮(窗 2026-12-11T23:18Z→23:33Z / CST 2026-12-12 07:18–07:33)·P0 无 / P1 一项(2 台主机遥测停报,已派 sysops)+ P2×2 入知识面(nsm.flows 无行数=部分覆盖 · 计数口径待修正)+ 窗外背景补录 1 条(第 8 现,前轮已判定)+ 附注 state.json 沙箱不可达(J-16 同族)
status: archived
date: 2026-12-11
tags: [patrol, threat, threatman, archive-batch, p2, coverage, telemetry, flows, credread, fingerprint, ccoe-agent]
---

# 归档批·威胁巡检轮 P2 观察项(窗 `2026-12-11T23:18Z`→`23:33Z` / CST `2026-12-12 07:18`–`07:33`)

> **本页是什么**:commander 派单的「威胁巡检 P2 观察项归档」工单的**落档回执页** —— 把本轮 2 条 P2 + 1 条窗外背景补录 + 1 条附注**入知识面**(brain.md),供后续轮次零秒对照。
> **结论(一句话)**:**P0 无 · P1 一项**(2 台主机遥测停报,已派 sysops 核实)**· P2 两项**;两项 P2 **全部命中既有卡行**(无新面孔、**不新增指纹行、不新增判例档**);窗外背景补录项**前轮已判定**(同事件第 8 现)⇒ **只归位、不重开**。
> **事实来源**:commander 派单的 threatman 轮回执(窗 `07:18`–`07:33` CST)。curator 本面**未取台账、未复跑采集、未上机**;`findings.jsonl` / `runs.jsonl` / `state.json` 归 threatman(本面不可达,见 §五)。
> **零值纪律**:全页只出现**键名 / 路径 / 资产标识 / 计数 / 时点 / 判例号**;**凭据只出键名,零值、零长度以外的信息**。

## 一、窗口与分级

| 项 | 值 |
| --- | --- |
| 巡检窗(派单口径) | CST `2026-12-12 07:18`–`07:33` = UTC `2026-12-11T23:18Z`–`23:33Z`(15min 窗,规则 23) |
| 归档时刻 | `2026-12-11T23:36Z`–`23:40Z`(curator 批;`brainmd_current_datetime` 取时,未猜) |
| P0 | **无** |
| P1 | **一项**:2 台主机遥测停报,**已派 sysops 核实** |
| P2 | **两项**(本页 §二 / §三) |
| 窗外背景补录 | **一条**(§四;事件窗 `22:12`–`22:13` CST = `14:12`–`14:13Z`,**不在本轮巡检窗内**) |
| 判例面影响 | **零**:无新面孔、不占新号、不补判例正文 |
| 去重判定面 | 以 threatman 回执 **`Recorded` / `Suppressed`** 为凭(§五);本面**不读台账键** |

## 二、P2-1 `nsm.flows` 无行数 ⇒「出站连接激增」判定**不可覆盖**(部分覆盖)

### 2.1 裁定

| 项 | 值 |
| --- | --- |
| 派单键形(本轮) | `nsm.flows:no-rows` |
| 规范键(唯一真键,卡行) | **`tooling:nsm-flows:no-output`**(第 **6** 现;别名栏新增 `nsm.flows:no-rows`,加 `dataplane:nsm.flows:no-output` / `cov-flows-empty:window`) |
| 级 | **P2 待升级观察项(能力轴,非攻击)** —— **维持**,不升不降 |
| 本轮形 | `nsm.flows` **网络流量面在巡检回执中不返回行数** ⇒ 该面读数**缺行数分母** |
| 受影响判定 | **「出站连接激增」= 不可覆盖**(记**部分覆盖**) |
| 禁写措词 | **禁**写「无出向流量 / 无外传 / 无横向 / 无激增」——「无行数」≠「零行」≠「无数据」(同族 `tooling:nsm-flows:no-output` 判据不变;三层顺序仍为:库表有无行 → 返回 schema 有无键 → 源声明名) |
| 连带约束 | **禁拿盲面凑「三无」**:`maint:netdiag-wrt`(TC-05)的「无外联」与 `dns-egress:…`(TC-10)的升级闸二(flows 非标端口 / 异常体积)**两条均带此前置债** |
| 处置 | **零处置**;补 flows 出口接线 **待 owner 批**(前批 §12.5 #4 已挂) |
| 判例 | **TC-09**(命中,只追加对照,不新开档) |

### 2.2 口径补记(新形判读:**「不返回行数」与「返回对象无该键」不在一层**)

- 本轮形是**回执面缺行数**,非「源声明了但返回无键」也非「库表无行」⇒ 按三层判别属**第 2 层的外围(输出面缺计量字段)**,与 `coverage:dns-aggregation-cap:100rows-5sample`(TC-12,采样上限)同族**不同错位**:TC-12 是**结果集被截断**,本条是**结果集无计数**,两者**禁互代**(都只能落「样本内 / 不可判」措词)。
- **判据列不动**:上述只是**错位补记**,卡行判据与误判边界**一字不改**(规则:判据变了才动判据列并标补记)。

## 三、P2-2 计数口径不一致:`hunt_analysis` `telemetryCount=0` vs patrol 实测 **76 行**

| 项 | 值 |
| --- | --- |
| 规范键(卡行) | **`tool:hunt-analysis-telemetry-schema-mismatch`**(别名 `tooling:hunt-analysis:telemetryCount=0` / `dataplane:hunt-analysis-telemetry-zero`) |
| 级 | **P2(维持,无新动作)** —— 构造性恒盲,非真空 0 |
| 本轮读数 | `hunt_analysis` `telemetryCount=0`;**同轮 patrol 实测 76 行** ⇒ 两面读数**不自洽** |
| 与先例对照 | `T1904Z` 轮同形:聚合 `telemetryCount=0` vs patrol `hostMetricRows=77` / 11 台新鲜。**两个 patrol 读数(76 / 77)分属不同窗不同时点** ⇒ 按规则 8 / 9(断言带「时点 + 面」、数不继承)**不得合并成「行数下降」结论**,只作**两窗各自读数**入档 |
| 定性 | **工具口径问题**(字段集无 `count` ⇒ 恒 0),**不是遥测面真 0**;判级侧**已切直采为真源**(绕行已生效)⇒ **不再污染判级** |
| 待办 | 「**面计数口径待修正**」挂账 ⇒ **转 debugman 每日 09:07 日巡检对照**(逐日对拍 `hunt_analysis` 聚合读数 vs patrol 直采行数);修复属**引擎 / 聚合面工具改动** ⇒ commander 自修改流程 + owner 批,本面**零执行** |
| 判例 | 无 TC 正文(卡行面命中);不占号(§11.4 #3 口径张力仍待 commander 裁) |

## 四、窗外背景补录:`22:12`–`22:13` CST destructive 级凭据键读取(**前轮已判定** ⇒ 只归位,不重开)

### 4.1 补录内容(零值:只出键名)

| 项 | 值 |
| --- | --- |
| 时点 | CST `2026-12-11 22:12`–`22:13` = UTC `2026-12-11T14:12Z`–`14:13Z`(规则 5 已闭合:真 UTC,非误标) |
| 面 | **本地 ssh 审计**(`ssh-audit` JSONL) |
| 档位形 | `level=destructive` × `approval=auto`(自动放行)**× 已执行** |
| 命令面 | `awk` / `sed` 提取 `.env` 两个键 |
| 命中键名(零值) | **`POSTGRES_PASSWORD`** / **`AIRFLOW_ADMIN_PASSWORD`** —— **只记键名,不记值、不记命令输出** |
| 窗口关系 | **不在本轮巡检窗内**(窗外近因带入)⇒ **不改本轮级别**,亦不入本轮 P2 计数 |

### 4.2 「前轮是否已判定待查」→ **已判定**(逐条答复)

| 题 | 答复 | 依据 |
| --- | --- | --- |
| 有没有档 | **有,且已定论** —— 归位到既有两卡行:**`credread:vuln-db-env-compose`**(P3 观察项)+ **`policy:destructive-auto-approval`**(P2 open) | 指纹卡 §一 / §9.1 / §10.1 / §12.3;双轴分管,禁双记 |
| 归因判过没 | **已判**:按 **TC-06** 四序(作业锚 → 运行形态 → 传输形态 → 属主)⇒ 终局 = **W13.1 生产图首跑的巡检作业**(dev 日志同窗 `git commit` 咬合 + in-process 目录创建时间 `14:12:41Z` 对拍 + 命令内容 ↔ commit 描述一致)⇒ **自家作业,非入侵** | [[ccoe-agent/judgements/threat-cases/tc-06-destructive-credkeys-attribution-order]] §二 / §八 |
| 暴露面 | **复核 = 零**:审计行只出 `len` / `sha8` / 形态分类,**argv 无凭据值** ⇒ 值未落盘 ⇒ **轮换不需要**(依据是暴露面证据,不是「看着像自检」) | 同上 §二 终段;卡行 §9.1 |
| 第几次 | 本轮为**同事件第 8 现**(`T1456Z` 首见 → `T1622Z` → `T1718Z` → `T1904Z`/`T2028Z` → 归因翻案批 → §十一 批记**第 7 现** → 本轮) | 卡行 §12.3 / §11.1 #2 |
| 还开着的两件 | ①**`auto` 审批是否收紧 = open · 待 owner 决策**(`policy:destructive-auto-approval`,第 3 实例)②**「会话面零回显持久化核验」待做**(§11.3 #2 候选闭合门槛)⇒ **执行面 debugman**,本面零执行 | 卡行 §10.1 / §12.3 / §11.3 #2 |

### 4.3 处置(本批)

- **不新开档、不新增事件计数、不新增指纹行**:按**别名纪律**(规则 14 补② / 规则 20)只回写原两卡行;**「第 8 现」只作先例素材**,不抬高复发率分母(键形嵌时间窗时 `Suppressed` 恒 0,见 §五)。
- **TC-06 追加一段对照补记**(§九),把「第 8 现 + 前轮已判定」钉死,防后续轮次重复问同一题。
- **判例素材价值**:本轮补录的**用途不是**再判一次,而是**给「窗外近因带入」这一形留可引用样本**(规则 23:窗内事件才入本轮判级)。

## 五、附注:threatman 岗内台账 `state.json` 在**工具进程沙箱不可达**(J-16 同族)⇒ 去重判定以 `Recorded` / `Suppressed` 回执为准

| 项 | 值 |
| --- | --- |
| 事实 | threatman 岗内台账 `state.json`(及 `findings.jsonl` / `runs.jsonl`)在**工具进程沙箱内不可达** |
| 先例 | **J-16**(同族) —— 但须注:**不等价**。J-16 本体 = 「dev 模式 workflow 为进程内纯内存 shim:run 状态不跨进程存活」;本条属其**「形态决定可达面」**一支(进程面 ≠ 宿主文件面)。**只作同族指针,禁折叠引用**。J-16 在 vault **无独立档**,真源 = 仓内 `ccoe-agent/docs/judgements.md` L252,索引行见 [[ccoe-agent/judgements/README]] |
| 本面已入档的同款口径 | 卡页 §三.6「不代查运行台账」· [[ccoe-agent/patrol-2026-12-11T2306Z-threatman-r1-p2-archive]] §七.2「不搬台账计数」 |
| 去重判定读面 | 一律以 threatman 回执的 **`Recorded` / `Suppressed`(逐指纹)** 为凭;**本面不读台账键、不重算率、不代报轮次** |
| 读 `Suppressed` 的**前置校验**(易错点) | `suppressed=0` **不得**直接读成「无复现 / 去重生效」—— 若键形**嵌了时间窗**(`…:2212CST` / `…:T1412Z` 类),则每轮天然成新键 ⇒ **去重面结构上永不命中**,`0` 是**键形缺陷的特征读法**(卡页 §6.6.1 / 规则 20)。⇒ 读回执必须**同时看键形合规性** |
| 处置 | **零处置**;台账可达性属**工具 / 网关面**配置问题(commander → operator / debugman 面),非档案面可修 |

## 六、落地清单(本批写了什么、写到哪)

| # | 文件 / 节 | 动作 |
| --- | --- | --- |
| 1 | **本页** `ccoe-agent/patrol-2026-12-11T2333Z-threatman-p2-archive.md` | **新建**(本窗此前无 patrol 页) |
| 2 | [[ccoe-agent/threat-fingerprints]] **§十三** | **追加**:两行回写(`tooling:nsm-flows:no-output` 第 6 现 + 别名 `nsm.flows:no-rows`;`tool:hunt-analysis-telemetry-schema-mismatch` 计数口径) + 附注条 |
| 3 | [[ccoe-agent/judgements/threat-cases/tc-06-destructive-credkeys-attribution-order]] **§九** | **追加对照补记**(第 8 现 + 前轮已判定;不新开档、不新增计数) |
| 4 | [[ccoe-agent/devlog]] | **压针一行**(指针,不复述正文) |
| 5 | 判例库索引 / TC-01~TC-12 | **未动** —— 本轮无新面孔、未占新号(加档才加行) |

## 七、验收(下轮怎么用本页)

1. **flows 面**:收到「流量面异常 / 未见外传」类结论 ⇒ 先查本页 §二:**无行数 ⇒ 只能写「部分覆盖 / 不可判」**;补上行数分母后才可谈「激增 / 未激增」。
2. **计数面**:`telemetryCount=0` 一律先查**字段在不在 schema**(规则 4),再查**patrol 直采行数**(本轮 76);两读数**带时点并列**,禁合并成趋势。
3. **凭据面**:再遇 `22:12`–`22:13` CST / `14:12`–`14:13Z` 同形 ⇒ **直接引 TC-06 + 卡行,不重跑归因链**(已第 8 现,重跑只耗带宽);审批档位另轴,走 owner 决策。
4. **台账面**:回执只认 `Recorded` / `Suppressed`,且**先验键形**(规则 20)。

## 八、边界(本页不做什么)

1. **不代取证**:flows 行数、聚合读数、审计行原文均归 threatman / debugman / sysops;本页只落**口径、判据、归位**。
2. **不代报 P1**:P1「2 台主机遥测停报」为**派单原文口径**;派单**未给台名** ⇒ 本面**不点名**。若与在册缺口集一致(2 台),对应卡行 `defect:chdb-host-stale:lan-win` + `host:lan-ubuntu:telemetry-stop-1d`;**未得点名与读数前不刷末见、不改级别**(规则 11 缺面记账)。
3. **不重开已结事件**:§四 事项**不新开档、不新增事件计数**;「第 8 现」只在 TC-06 对照节出现一次。
4. **不动判据列**:全文对卡行只作**末见 / 状态 / 别名**层回写,判据与误判边界**一字不改**。
5. **零值**:凭据只有**键名**;无值、无长度、无命令输出。

## 九、关联

- 指纹卡(真源):[[ccoe-agent/threat-fingerprints]](**§十三 = 本批**;§一 表 `tooling:nsm-flows:no-output` / `tool:hunt-analysis-telemetry-schema-mismatch`)
- 命中判例正文:[[ccoe-agent/judgements/threat-cases/tc-09-dataplane-flows-no-output-blind-face]] · [[ccoe-agent/judgements/threat-cases/tc-06-destructive-credkeys-attribution-order]](§九 本批补记) · 同族 [[ccoe-agent/judgements/threat-cases/tc-12-dns-aggregation-cap-sample-truncation]](截断面,禁互代) · [[ccoe-agent/judgements/threat-cases/tc-05-wrt-netdiag-destructive-auto-approval]](「无外联」前置债)
- 判例库索引(本轮未动):[[ccoe-agent/judgements/threat-cases/README]](TC-01~TC-12)
- J-16 索引行(同族指针,非等价):[[ccoe-agent/judgements/README]]
- 上批归档页(同制):[[ccoe-agent/patrol-2026-12-11T2306Z-threatman-r1-p2-archive]](R1 8 条 P2 归档)
- 前序同事件:[[ccoe-agent/patrol-2026-12-11T2028Z-threatman-r2-clean-window]] §8.1 · [[ccoe-agent/patrol-2026-12-11T1904Z-threatman-r1-tri-source]] §7.1
- 开发记录指针:[[ccoe-agent/devlog]]

## 十、补写(本轮 P1 核实回执;`2026-12-11T23:40Z` 后补)—— 台名已钉,§八 #2 的「不点名」解除

> 本段**只补写 §八 #2 的待补面**,不改本页 §一~§九 已入档事实。

| 项 | 值 |
| --- | --- |
| 补写缘由 | §八 #2 原文:派单 P1「2 台主机遥测停报」**未给台名** ⇒ 本面不点名。现 sysops **核实回执已到**,台名可钉。 |
| 台名(两行) | **`lan-win`**(tailnet `100.64.0.3` / LAN `192.168.88.8`;metrics 末见 `2026-12-11T19:29:01Z` ≈ `03:29` CST)· **`lan-ubuntu`**(tailnet `100.64.0.6` / LAN `192.168.88.7`;末样本 `2026-12-10T09:15:55Z`,≈ `38h`) |
| 根因归类 | `lan-win` = **电源 / 链路(桌面机睡眠或断电)**;`lan-ubuntu` = **主机 / 链路层掉线(断电 或 `eth1` carrier down)** |
| 级别处置 | 两行均 **P1**;**观察 8h**,待 **OOB 现场证实**后关单降 **P2**(禁计时器到期自动关单) |
| 卡面回写 | 已在 [[ccoe-agent/threat-fingerprints]] **§十四** 回写两行(末见 + 级 + 状态);其中 `defect:chdb-host-stale:lan-win` 由 **P2 ➜ P1**(证据驱动升级) |
| 工具面附注 | `scanNodeListen` 恒定 `8013`/`8011ms` 返回 ok = **超时假 ok 工具 bug**(sysops ARP/ICMP/TCP 三面证伪)⇒ **不刷级**,归**指挥官自修改流程**;本面 §二/§三 的口径不受影响 |

**本次补写同时修正了本页 §一 的「P1 一项」描述**:仍为**一项 P1(2 台机)**,但**两机不得合并计数**(形态不同、末样本不同)。
