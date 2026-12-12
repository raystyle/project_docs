---
name: patrol-2026-12-12T0817Z-threatman-p2-archive
title: 归档页·威胁巡检轮(窗 2026-12-12T08:17:20Z→08:32:20Z / CST 12-12 16:17:20–16:32:20)·P0/P1=0 + P2×3(ssh 审计落盘缺口 / destructive 部署形态属主待归因 / Vercel 网关出站 DNS)·0 新指纹行 · 0 新判例号 · 三问先例全命中(TC-02 / TC-05+TC-06 / TC-03)· 新建「已知盲窗台账」BW-01~BW-03
status: archived
date: 2026-12-12
tags: [patrol, threat, threatman, devlog, p2, ssh-audit, coverage, destructive, dns, blind-window, judgement, ccoe-agent]
---

# 归档页·威胁巡检轮(窗 `2026-12-12T08:17:20Z`→`08:32:20Z` / CST `2026-12-12 16:17:20`–`16:32:20`)

> **本页是什么**:commander 派单的「威胁巡检收尾 · 知识面三件事」落档页(①先例三问对照 ②本轮结论归档 ③已知盲窗台账录入)。**一条笔记收口**:不拆 ADR、不复跑探测、不重算台账计数、不动任何代码或策略。
> **结论(一句话)**:**P0/P1 = 0,3 条 P2 全部命中既有判例正文(TC-02 / TC-05 + TC-06 / TC-03)** ⇒ **0 新指纹行、0 新判例号**(号位不变:`TC-17` 仍空);**三个对照问题均「有先例」,无一条需答「无先例」**;云原生审计面三路未接 ⇒ 首次落**独立台账** [[ccoe-agent/known-blind-windows]](BW-01~BW-03)。
> **编号口径(防串号,第五次说明)**:派单提到的「**判例 J-01+**」在本仓有两套链,**互不推定** —— ①`J-xx` 链(dev 面,正文真源在仓内 `ccoe-agent/docs/judgements.md`,见 [[ccoe-agent/judgements/README]]);②威胁巡检面一律用 **`TC-xx`**([[ccoe-agent/judgements/threat-cases/README]])。**工单问的「先例」= TC 链**,下文一律给 **TC 号 + 派单号映射**(`J-01`≡`TC-01` … `J-05`≡`TC-05`)。
> **事实来源**:commander 派单转述的 threatman 三路扫描回执(窗口 + 三条 P2 键串 + 去向)。curator 本面**未上机、未读 `findings.jsonl` / `runs.jsonl`、未复跑 `ssh-audit` / `dig` / `grep`** ⇒ 读数一律按「**转述**」读。
> **零值纪律**:全页只出**键名 / 路径 / 资产标识 / 计数 / 时点 / 指纹串 / 判例号**,**零凭据值**。

## 一、裁定:窗口、口径与三条归属

| 项 | 值 |
| --- | --- |
| 巡检窗 | UTC `2026-12-12T08:17:20Z`–`08:32:20Z` = **CST `2026-12-12 16:17:20`–`16:32:20`**(15min;报头写 CST,`ts` 底层 UTC —— TC-13) |
| 级别(派单口径) | **P0 = 0 · P1 = 0 · P2 = 3**(三路扫描无 P0/P1) |
| 级别(知识层口径) | 三条均 **P2 观察 / 能力轴维持**;**无级别回退、无级别上调**(规则 11 反向不适用);两行主机停报行(`lan-win` / `lan-ubuntu`)**本批未列、未刷**,卡面 **P1 维持** |
| 判例面 | **0 新立**;三条**均直命中**既有判例正文 ⇒ 判据增量走**补记 / 补条**;**下一空号仍为 `TC-17`** |
| 去重面 | 三条均为**首批上报、无 24h 重复**(派单口径);`recorded` / `suppressed` 读数**未给** ⇒ **本面不代读去重态**(卡 §13.3 附注条);三条派单键形均**非规范形**(见 §三)⇒ 若入台账须按规则 20 先归一 |
| 台账面(本批新增) | [[ccoe-agent/known-blind-windows]](已知盲窗台账;本批 **BW-01~BW-03** 云原生审计三路) |

**禁用措辞(本页生效)**:「全窗干净 / 无异常 / 云上无动作 / 审计面正常 / 已恢复」。正确写法:「**P0/P1 派单口径为 0 + 三条 P2 均有先例 + ssh 审计落盘链路缺口待核查 + 云原生审计三面不可观测(盲窗台账 BW-01~03)**」。

## 二、三问先例对照(工单第 ① 项;逐问给判例号 + 结论 + 引用边界)

> **读法**:每问先给**有无先例**,再给**判例号 + 一句话结论**,最后给**引用边界**(哪里不能外推)。查不到的一律写「无先例」——本批**三问全部有先例**。

### 2.1 问①「ssh 审计链静默:sshd 层有 `Accepted` 登录但 `ssh-audit` JSONL 不落盘」

| 项 | 内容 |
| --- | --- |
| **有无先例** | **有(直接)** |
| **判例号** | **TC-02**(派单号 `J-02`)· [[ccoe-agent/judgements/threat-cases/tc-02-audit-tail-stale-means-blind-window]] |
| **一句话结论** | **审计 JSONL 先做「尾条对时」;尾条落后 / 窗内有动作仍零落账 ⇒ 该窗是盲窗,只能写「无记录 / 未覆盖」,不得写「无异常 / 窗内无执行」。** 定级 = **P2(数据面能力,coverage)**,**非攻击事件** |
| **本轮落在判例的哪一形** | TC-02 **§五 升级条件①「尾条跟得上墙钟,但窗内确有 ssh 工具调用仍零落账 ⇒ 真盲窗」** = **形②**;同判例 §八 把「静默」拆三形:**形①合法安静**(尾条在窗首前 + 窗后 1–2 个节拍内有写入 = 链路存活)/ **形②采集停写 · 盲窗** / **形③探针不写账**(设计上不写审计,结构性恒零,规则 16 / 19)。本轮「sshd 有 `Accepted` 而 JSONL 零行」**不是形①**(有动作发生),**默认落形②**,但须先过「同写入者」一判(见本表「引用边界」①) |
| **处置(判例原口径)** | 形②⇒ **派 debugman / operator 查采集器 + `appendAudit` 接线**;升 **P1** 只在**盲窗期同时出现其余两面(遥测 / 云审计)的外部迹证**(新外联 / 提权 / 凭据面命中)。本轮派单已**派 sysops 核查落盘链路** ⇒ 与该口径同向 |
| **引用边界(禁外推)** | ①**「sshd 层 `Accepted`」不等于「`ssh-audit` 应有一行」** —— 两者**写入者不同**:`ssh-audit` 记的是**经 agent 审计通道**的调用,外部直连 sshd 不经 `appendAudit` ⇒ 属**形③ / 异面**,不构成盲窗证据(先问「这个面会不会写」,规则 19);②**不得拿 `ssh_exec` 薄壳当活性探针**(零增量 = 结构性恒零 ⇒ 该误判已有卡 [[ccoe-agent/case-ssh-audit-face-stall-probe-unwired-2026-12-11]]);③**尾条对时必须同一面 + 同一时区链**,`Z` 遇 CST 墙钟先排「误标 `Z`」(规则 5 / TC-13);④**「窗后 1min 有写入」只证链路通,不证窗内动作被看见**(TC-02 §8.3 硬口径) |
| **本批增量(待 commander 钉)** | 建议给 TC-02 补一条**前置判属**:命中「sshd 有认证 × 审计面零行」时**第一步判「该认证是否经审计通道」**(可答面 = 传输形态 / `profile` / 通道字段),判属不明时**只记「不可判」**,禁直接定「盲窗」也禁直接定「安静」—— 已按补条形式落 TC-02 补记 + 卡面 §二十八 |
| **规范键(归档用)** | `coverage:ssh-audit-tail-stale`(TC-02 首立键);派单串 `ssh-audit-gap:lan-linux-sshd-unlogged-20261212` **含日期尾段 ⇒ 非规范形,只作别名**(规则 20) |

### 2.2 问②「属主未钉 + `destructive` 命令 + `auto` 审批」的定级先例

| 项 | 内容 |
| --- | --- |
| **有无先例** | **有(两条直接 + 一条卡行 + 一条待裁建议)** |
| **判例号** | **TC-05**(派单号 `J-05`,诊断类 destructive + `auto`)· [[ccoe-agent/judgements/threat-cases/tc-05-wrt-netdiag-destructive-auto-approval]];**TC-06**(派单=判例 A,归因四序)· [[ccoe-agent/judgements/threat-cases/tc-06-destructive-credkeys-attribution-order]];卡行 **`policy:destructive-auto-approval`(#19,P2 open)**;建议号 **`TC-17`(待裁、未占)** 见判例库 §12.3 |
| **定级先例结论** | **P2**。TC-05 原句:**「属主未钉(归因缺面)+ `destructive` + `approval=auto` ⇒ 判 P2 留观,不升 P1」**;且**「深夜带 + `destructive` 级本身不是判据 —— 时间与级别标签只定处置优先级,不定事故级别」**(TC-05 边界 5)。⇒ **threatman 本轮按 P2 观察处理,与先例一致** |
| **但「归因顺序」需按先例修正一处** | threatman 表述为「**按属主闸先归因、归因不到再升 P1**」⇒ TC-06 的顺序是 **①作业锚(dev 日志同窗 `git commit` / mission)→ ②运行形态(in-process 目录创建时间)→ ③传输形态(`ssh-pool` 复用下**认证数 ≠ 命令数**)→ ④**才**属主问询**。**属主问询是最后一序,不是第一序**;跳过 ①②直接问属主 = 先例里实际发生过的一轮浪费 |
| **升 P1 的硬闸(判例原文,不是「归因不到」)** | **TC-06 §五**:作业锚**找不到**或**时间 / 内容对不上**;argv / 输出面出现**凭据值**;目标**超出自家仓** ⇒ 升 P1 转取证。**TC-05 §五**:目标外扩(出 LAN / 公网 / 跨网段扇出)· 伴随**写动作** · 叠**凭据面** ⇒ 升 P1。判例库 §12.3 的 `TC-17` 建议把升级闸归成四条:**①目标非自家作业 ②后果不可撤销(数据删除 / 服务中断 / 凭据面)③对外连接实证 ④非单次(同形重复)**。⇒ **「属主未答」≠ 自动 P1;「作业锚失败 / 后果不可撤销 / 对外实证 / 重复形」才是 P1** |
| **两轴纪律(防双记)** | ①**治理轴** = `approval=auto` 档位缺口本身(**不因本次后果轻微而消解**,卡行 #19 维持 open);②**判级轴** = 后果域三件(时序 → 目标所有权 → 有无对外连接)。**两轴分管,禁互相消解**(TC-05 双轴口径) |
| **引用边界(禁外推)** | ①**禁套 TC-05「三无」**(动作类 ≠ 诊断类:部署 / 拉镜像是**有写入语义**的动作);②`executed=true` 无 `exitCode` ⇒ **成功性不可判**,禁写「已执行成功 / 已零变更」(TC-11 / 规则 25);③「无对外连接」在 `nsm.flows` 盲面下**只能按派单口径引用**(TC-09);④`auto` 是否收紧属**工具面策略**,与判级口径**禁互代** |

### 2.3 问③「未知从最严」是否适用于「云侧无调用记录 = 不可观测」

| 项 | 内容 |
| --- | --- |
| **有无先例** | **有(直接)** |
| **判例号** | **TC-03**(派单号 `J-03`)· [[ccoe-agent/judgements/threat-cases/tc-03-cloud-audit-no-records-not-no-action]];同族 **TC-09**(盲面 ≠ 无外传)· [[ccoe-agent/judgements/threat-cases/tc-09-dataplane-flows-no-output-blind-face]] |
| **一句话结论(分两处答)** | **「最严」适用在「措辞 / 覆盖面声明」上,不适用在「级别」上** —— ①**措辞面按最严**:原生审计 API 未接入 ⇒ 该零是**无效读数**,结论**只能写「无落地记录」**,禁写「云上无动作 / 云面无异常」(TC-03 一句话判据);②**级别面不自动最严**:TC-03 原句 **「禁升 P1 的理由与禁降的理由同一条 —— 缺面只记未判(规则 8 / 11):既不能用『见到 0』定『无事』,也不能用『看不到』定『有事』」** ⇒ 定级 = **P2 待升级观察项**,**不按最严升 P1** |
| **升 P1 的唯一驱动** | **新增证据**,不是「看不见」本身:①出现**凭据面**证据(accesskey 新增 / 权限变更)且非经已接线面产生 ②**安全组 / 白名单放开**与外部目标叠加 ③**根账号登录**痕迹(TC-03 §五) |
| **「长期不接」怎么办** | 走 **「结构性盲区」** 登记而不是升级:**TC-09 原口径** —— 长期未接 ⇒ 在巡检结论里把该面**标为结构性盲区**,**不计入「窗口干净」的覆盖面**;TC-03 ⇒ 覆盖缺口维持 open、待 owner 批接线。⇒ 本批落地 = [[ccoe-agent/known-blind-windows]] **BW-01~BW-03**(盲窗**登记在册**,级别仍 P2) |
| **引用边界(禁外推)** | ①**本地落地链「新鲜」不消解原生面缺位**(两层不同面:工具调用面 ≠ 云控制面原生面);②**不能拿盲面凑「三无」**(TC-09 / TC-05 边界 4);③**不得据「三云 / 四云」数量判覆盖面**(名单口径仍待钉,见 §四) |

### 2.4 三问汇总(给 threatman 的一句话回执)

| 问 | 有先例? | 判例号 | 定级结论 |
| --- | --- | --- | --- |
| ① ssh 审计链静默 / JSONL 不落盘 | **有** | **TC-02**(`J-02`) | **P2 能力轴**;落**形②盲窗**候选(须先判该 `Accepted` 是否经审计通道);报告只能写「**无记录**」 |
| ② 属主未钉 + destructive + auto | **有** | **TC-05**(`J-05`)+ **TC-06** + 卡 #19 + §12.3 `TC-17` 建议 | **P2 一致**;归因须走**四序(作业锚→运行形态→传输形态→属主)**;P1 闸 = 作业锚失败 / 后果不可撤销 / 对外实证 / 重复形 |
| ③ 云侧不可观测是否「从最严」 | **有** | **TC-03**(`J-03`)+ TC-09 | **措辞最严、级别不最严**:**P2 待升级观察项**;缺面只记未判;长期不接 ⇒ 记「结构性盲区」并落台账 |

## 三、三条 P2 逐条(派单键形**原文保留** → 规范键 → 判例 → 裁定)

> **为何逐字保留派单串**:24h 去重对照与后续判例引用都以**派单串**回搜;规范键由档案侧另列(规则 20 恒为 `类:主体`,**无时间戳 / 窗次 / 日期 / 计数**)。

### 3.1 `ssh-audit-gap:lan-linux-sshd-unlogged-20261212` —— **TC-02 命中(审计落盘链缺口)**

| 项 | 内容 |
| --- | --- |
| 派单串(原样) | **`ssh-audit-gap:lan-linux-sshd-unlogged-20261212`** —— 类段非在册类(写**现象 + 主机 + 日期尾段**)⇒ **非规范形,只作别名** |
| 规范键 / 判例 | **`coverage:ssh-audit-tail-stale`** / **TC-02**;同族 `cov:ssh-audit-quiet:window`(规则 10)· `audit:ssh-audit-probe-unwired:face-stall`(规则 16 / 19)· `defect:ssh-audit-test-writes-real-ledger`(规则 18) |
| 事实面(转述) | **`sshd` 层有 `Accepted` 登录记录**,而 **`ssh-audit` JSONL 不落盘**;主机面 = `lan-linux` |
| 裁定 | **P2 维持(数据面能力轴,非攻击)**;判形 = **形②盲窗候选**(窗内有动作 × 审计面零行)⇒ 已按派单**派 sysops 核查落盘链路** = 与 TC-02 §五 处置口径同向 |
| 报告口径(硬) | 只能写「**审计面窗内无落盘 / 无记录**」;**禁写「无异常 / 窗内无执行 / 审计面正常」**(TC-02 一句话判据) |
| **仍缺的一面(待补,不结案)** | ①**该 `Accepted` 是否经 agent 审计通道**(决定形② vs 形③ / 异面)· ②**尾条时点 + 窗后首次写入时点 + 窗内调用数**三件(TC-02 §8.4 建议口径)· ③`ssh-audit` 尾条是否**跟得上墙钟** |
| 去向 | TC-02 **本轮对照 + 前置判属补条** · 卡 [[ccoe-agent/threat-fingerprints]] **§二十八** · 判例库 §十四 |

### 3.2 `ssh-newface-cmds:model-deploy-destructive-20261212` —— **TC-05 + TC-06 命中(属主待归因)**

| 项 | 内容 |
| --- | --- |
| 派单串(原样) | **`ssh-newface-cmds:model-deploy-destructive-20261212`** —— 类段写**外观**(`newface`)+ 日期尾段 ⇒ **非规范形,只作别名** |
| 规范键 / 判例 | **`policy:destructive-auto-approval`**(卡 #19,P2 open)+ **TC-05 / TC-06**;归因方法论面键 `attrib:ssh-audit-destructive-credkeys`(TC-06) |
| 事件窗(派单转述) | **`2026-12-12T03:53Z`–`07:29Z`** = **CST `11:53`–`15:29`** ⇒ **早于本轮巡检窗,属「窗外近因带入」**(同 TC-05 体例);**非深夜窗** ⇒ 时间**不入判据**(TC-05 边界 5),只定处置优先级 |
| 事实面(转述) | 形态 = **`ollama` / `llama.cpp` / `embeddinggemma` 部署**;`destructive` 级命令;`approval=auto`;**属主待 sysops 归因中** |
| 裁定 | **P2 观察维持**(与 §2.2 先例一致);**治理轴(审批档位缺口)照旧 open,不因本次后果轻而消解**;归因按 **四序** 走(作业锚 → 运行形态 → 传输形态 → 属主) |
| **升格闸(硬,任一命中即 P1)** | ①**作业锚找不到 / 时间内容对不上** ②**目标非自家作业 / 超出自家仓** ③**后果不可撤销(数据删除 / 服务中断 / 凭据面)** ④**对外连接实证**(flows 盲面下只能按派单口径引用)⑤**非单次(同形重复)**(TC-05 §五 + TC-06 §五 + 判例库 §12.3) |
| 闭合条件 | 属主面钉住(**工单 / mission / 作业记录锚定**)且窗内无写动作异常 ⇒ 改状态列;`auto` 档位缺口**不随本条闭合**(卡 #19 独立 open) |
| 去向 | TC-05 / TC-06 本轮对照(§2.2 已引判据)· 卡 §二十八 回写 · 判例库 §十四;`TC-17` 立判建议**仍待裁**(本批不占号) |

### 3.3 `telemetry-dns:vercel-aigateway-egress-192.168.88.10` —— **TC-15 + TC-10 命中(建基线观察项)**

| 项 | 内容 |
| --- | --- |
| 派单串(原样) | **`telemetry-dns:vercel-aigateway-egress-192.168.88.10`** —— 类段写**面名**(`telemetry-dns`)+ 源 IP 入键 ⇒ **非规范形,只作别名** |
| 规范键 / 判例 | **`dns:high-entropy-label:baseline-pending`**(卡行 17)与 **`dns-egress:192.168.88.10:mcp-saas`**(TC-10,出站三题);**TC-15** 管归因排除 / **TC-10** 管三题分答 / **TC-12** 管截断面 —— **三者禁互代** |
| 事实面(转述) | **`192.168.88.10` 解析 `ai-gateway.vercel.sh`**;处置 = **建基线观察项** |
| 裁定 | **P2 观察维持**;三题分答口径:**属主**(主机层既有锚 = `lan-mac`)/ **在册**(是否登记)/ **外联**(解析成功**只证行为面**,`rcode=OK` 不等于已建连) |
| **不许写成「新面孔」** | 7 天基线未建前**禁判新面孔**(TC-10 / 判例库 §11.1 #4 口径);正确写法 = **「域并集新增一枚观察域名」**;且须先拿**域全串**回搜先例锚(TC-15) |
| 与既有实例的关系 | 此前同 IP 命中 `*.vercel-dns-013.com` 高熵子域(TC-15 实例锚 `a5a0de4e3add4334.vercel-dns-013.com`)与 MCP SaaS 域并集;本轮为 **`vercel.sh` 网关域**(不同基域)⇒ **不并入 TC-15 实例**,按**同族新域枚**记观察,**不新增事件计数** |
| 仍缺的面 | ①解析出的 **IP 集**(与既有 A 面锚比对)· ②**配对出站流量**(flows 盲面下只能记不可判)· ③7 天频次 / 熵分布 / `NS`·`SOA` 基线三面 |
| 去向 | 卡 §二十八 回写(域并集 + 末见)· 判例库 §十四;不新占号 |

## 四、已知盲窗台账录入(工单第 ③ 项;本批新增档案)

| 项 | 内容 |
| --- | --- |
| 台账档 | **[[ccoe-agent/known-blind-windows]](新建,本批首档)** |
| 录入条目 | **BW-01** 阿里云 `ActionTrail` 未接 · **BW-02** 腾讯云 `CloudAudit` 未接 · **BW-03** Cloudflare `Audit Log` 未接 |
| 录入时间 | **`2026-12-12T08:34:09Z` = CST `2026-12-12 16:34:09`**(取时工具 `brainmd_current_datetime`,不猜) |
| 来源 | **2026-12-12 threatman 巡检轮发现**(本页 §三 三路扫描回执;窗 `08:17:20Z`–`08:32:20Z`) |
| 不可观测范围(三面同款) | 云控制面 **建 / 改 / 删**、**accesskey 或 Token 变更**、**安全组 / 白名单 / 权限放开**、**根账号登录** 类写动作 ⇒ 一律**不可判**;结论只能写「**无落地记录**」(TC-03) |
| 级别 | **P2 待升级观察项**(能力轴);**盲窗登记 ≠ 事件**,不入 P 级事件计数 |
| **名单口径待钉** | 历史归档面列**三云 = 阿里 `ActionTrail` / 腾讯 `CloudAudit` / AWS `CloudTrail`**(TC-03 §二);**本轮为 阿里 / 腾讯 / Cloudflare**,且历史「四云」表述仍在(判例库 §5.4 #1)⇒ **API 清单未给全,禁据数量判覆盖面**;台账按**本轮实列三家**入册,名单差异挂待钉 |
| 处置归属 | 接线 = **工具面 / 云侧配置改动**,须 **owner 排期 + 批号**;本面**零执行** |

## 五、落地清单(本批实做)

| # | 动作 | 落点 | 状态 |
| --- | --- | --- | --- |
| 1 | 本轮归档页(本页) | `ccoe-agent/patrol-2026-12-12T0817Z-threatman-p2-archive.md` | **已写** |
| 2 | 三问先例对照回执 | 本页 §二(判例号 + 结论 + 引用边界) | **已写** |
| 3 | **已知盲窗台账**(新建) | [[ccoe-agent/known-blind-windows]] BW-01~BW-03 | **已写** |
| 4 | 判例库索引本轮对照 | [[ccoe-agent/judgements/threat-cases/README]] **§十四** | **已写** |
| 5 | 指纹卡回写 | [[ccoe-agent/threat-fingerprints]] **§二十八**(3 行末见 / 1 补条 / 待钉) | **已写** |
| 6 | 新增判例号 / 新增指纹行 / 新增事件计数 | — | **全部为零**(号位仍 `TC-17`) |
| 7 | 代码 / 策略 / 工具面改动 | — | **零**(`auto` 收紧、`scanNodeListen` fail-loud、flows 接线、DNS 基线三面、云原生审计接线均仍属待批面) |

## 六、验收(下轮 threatman 怎么用)

1. **见到「sshd 有 `Accepted` × `ssh-audit` 零行」** ⇒ 三步:①**先判该认证是否经审计通道**(形② vs 形③ / 异面)②取「**尾条时点 + 窗后首次写入时点 + 窗内调用数**」三件 ③报告只写「**无记录**」;三件不齐 ⇒ **不结案**。
2. **见到 `destructive` × `approval=auto`** ⇒ 直接调 **TC-05(判级轴)/ TC-06(归因四序)**;归因**从作业锚起**,**不要**先问属主;级别**默认 P2**,只有 §3.2 五条升格闸任一命中才升 **P1**。
3. **见到云面「无记录」** ⇒ 先查 [[ccoe-agent/known-blind-windows]]:①面在册且未接 ⇒ 写「**无落地记录 / 不可判**」②**禁写「云上无动作」**③升级只认新增证据(凭据面 / 安全组 / 根账号)。
4. **见到 `*.vercel.sh` / `*.vercel-dns-0xx.com` 类域** ⇒ 先拿**域全串**回搜 TC-15 实例锚:一字不差 ⇒ 同实例;不同基域 ⇒ **域并集新增**,记「观察域枚」,**不写「新面孔」、不入事件计数**。
5. **判例检索法不变**:搜**指纹键词干**(`ssh-audit-tail-stale` / `destructive-auto-approval` / `high-entropy-label` / `native-audit-not-wired`)→ 命中 TC 表或卡面 → 再 `find_related` 扩层;**不要在 J 号链里找威胁判例**。

## 七、边界(本页不做什么)

1. **不代取证 / 不代读台账**:全部读数为回执**转记**;`findings.jsonl` / `runs.jsonl`、主机面、云 API 面均不在本面可达面。
2. **不刷级**:三条均**维持 P2**;两行主机停报行**未列、未刷**(规则 11)。
3. **不占号**:0 新判例号、0 新指纹行;**立号须 commander 派单 + owner 批**(库口径 3)。`TC-17` 立判建议自 §12.3 起仍**待裁**,本批不占。
4. **不改工具 / 不改策略**:云原生审计接线、`auto` 收紧、flows 接线、DNS 基线三面、`scanNodeListen` fail-loud 均归 **commander 自修改流程 + owner 批**。
5. **不拆 ADR、不改 devlog 正文**:本批只做巡检面归档 + 台账 + 判例面补记(ADR = 裁定 / 架构,判例 = 形状 / 判据,巡检页 = 逐轮证据)。
6. **零值**:本页所有 IP / 主机名 / 域名 / 时点 / 计数均为**资产标识、时长或计数**,**非凭据值**;未出现任何 token / secret / key 值。

## 八、关联

- 命中判例正文:[[ccoe-agent/judgements/threat-cases/tc-02-audit-tail-stale-means-blind-window]](问①/§3.1)· [[ccoe-agent/judgements/threat-cases/tc-05-wrt-netdiag-destructive-auto-approval]](问②/§3.2)· [[ccoe-agent/judgements/threat-cases/tc-06-destructive-credkeys-attribution-order]](问② 归因四序)· [[ccoe-agent/judgements/threat-cases/tc-03-cloud-audit-no-records-not-no-action]](问③)· [[ccoe-agent/judgements/threat-cases/tc-15-dns-hex-subdomain-dga-attribution-exclusion]] · [[ccoe-agent/judgements/threat-cases/tc-10-dns-egress-external-mcp-saas]](§3.3)
- 禁互代同族:[[ccoe-agent/judgements/threat-cases/tc-09-dataplane-flows-no-output-blind-face]](盲面 ≠ 无外传)· [[ccoe-agent/judgements/threat-cases/tc-11-ssh-dryrun-execution-face-trichotomy]](执行三态)· [[ccoe-agent/judgements/threat-cases/tc-12-dns-aggregation-cap-sample-truncation]](截断面)· [[ccoe-agent/judgements/threat-cases/tc-13-audit-ts-utc-misread-false-night-p1]](时区)
- **新建台账**:[[ccoe-agent/known-blind-windows]](已知盲窗台账;BW-01~03)
- 指纹判据卡(本批落点):[[ccoe-agent/threat-fingerprints]] **§二十八**
- 判例库索引(本批挂载):[[ccoe-agent/judgements/threat-cases/README]] **§十四**(下一空号 `TC-17` 不变)
- 直接前序页:[[ccoe-agent/patrol-2026-12-12T0748Z-threatman-p2-archive]] · [[ccoe-agent/patrol-2026-12-12T0652Z-threatman-p2-archive]]
- 同族先验:[[ccoe-agent/case-ssh-audit-face-stall-probe-unwired-2026-12-11]](形③ 探针不写账)
- J 号面:[[ccoe-agent/judgements/README]](J 号真源在仓内;与 TC 链**互不推定**)


## 九、闭案批(归档 `2026-12-12T08:40:44Z` / CST `16:40:44`)—— **2 条 P2 闭案 + 3 条待办入账**

> **本节为增量挂载点**:不重写 §一~§八 任何事实与判据,只把两条 P2 的**闭案结论**回填到原位置并附证据链。**闭的是「事件 / 归因面」,不闭「治理轴 / 覆盖缺口轴」**(双轴纪律)。
> **事实来源**:commander 派单转述的 sysops 实测诊断 + threatman 台账对拍。curator 本面**未上机、未读 `ssh-audit` JSONL 原文** ⇒ 读数按「转述」读。

### 9.1 闭案 1 —— `ssh-audit-gap:lan-linux-sshd-unlogged-20261212` ⇒ **TC-02 形③(探针不写账),非盲窗**

| 项 | 内容 |
| --- | --- |
| 原裁定(§3.1) | P2 能力轴;判**形②盲窗候选**;待补「是否经审计通道」一判 |
| **实测定根因** | `appendAudit`(agent 侧 `lib/ssh-audit.ts`)的**调用方只有 sysops 的 `ssh_read_command` / `ssh_change_with_confirm` 两工具**;threatman 的 **`ssh_exec` 是薄壳 `execFile`,设计上不写审计账** ⇒ **`sshd` 有 `Accepted` 而账静默 = 形③「探针不写账」**,**非链路断、非盲窗** |
| 链路健康旁证 | **`08:33:33Z`(sysops 会话开跑)起 JSONL 恢复 `53` 条落盘** ⇒ **写入路径始终健康**(探针不开跑就没行,预期行为) |
| sysops 诊断佐证 | `lan-linux` 侧**无 ssh-audit 写入面**(写入方在 `192.168.88.10` = ccoe 主机本机);盘 / inode / `sshd` / `journal` **全排除** |
| **闭案定性** | **threatman 误把探针形态读成缺口**;§2.1「引用边界①」(sshd `Accepted` ≠ ssh-audit 应有一行)**正确命中**;**TC-02 §九 补条 A(前置判属序⓪)在本案中正确生效** |
| 不闭的面(双轴) | ①**探针覆盖面缺口仍 open** —— 薄壳 `ssh_exec` 无独立审计账 ⇒ 巡检「新面孔」判定**只覆盖 sysops 账**(已转 **BW-04**,台账新增);②`defect:ssh-audit-test-writes-real-ledger`(规则 18)**与本案无关**,不抵账 |
| 报告口径回写 | 改为「**`ssh-audit` 无行 = 该探针不写账(形③),本窗审计面仅覆盖 sysops 工具链**」;**仍禁**写「全窗审计覆盖无异常」 |

### 9.2 闭案 2 —— `ssh-newface-cmds:model-deploy-destructive-20261212` ⇒ **内部部署作业(已归因闭案)**

| 项 | 内容 |
| --- | --- |
| 原裁定(§3.2) | P2 观察维持;属主待归因;归因走四序 |
| **属主已钉** | **ccoe 班组自己发起的模型部署战役**(`ollama v0.40.22` / `llama.cpp` / `embeddinggemma` / `llama-embed` 服务;`2026-12-12 03:53Z`–`07:31Z`) |
| 证据链 | ① **dev 日志**(`.eve/logs/dev-2026-12-11T22-50-21….log`)同窗有 `hc_run --name ollama-win --on lan-win` 与 `06:28:03Z` 起部署序曲,与 `ssh-audit` JSONL 记录**精确同步**;② JSONL 全批走 **sysops 工具链**,`approval=read-channel` / `auto` 字段完整;③ 主机侧 `ray@192.168.88.10` tty 会话,全舰队共用 key,**非外部** |
| **TC-06 四序逐序结果** | **①作业锚 ✓**(dev 日志同窗提交 / `hc_run` 作业名)**→ ②运行形态 ✓**(工具链调用一致)**→ ③传输形态 ✓**(JSONL 全批走 sysops 工具链)**→ ④属主 = ccoe 内部部署作业** |
| **P1 硬闸校** | 四条升格闸(§3.2)逐条未命中 ⇒ **无 P1 硬闸触发** |
| 闭案标注 | 指纹 `ssh-newface-cmds:model-deploy-destructive-20261212` 标「**已归因闭案**」;规范键 `policy:destructive-auto-approval`(#19)**行为面闭案** |
| **不闭的面(双轴)** | **治理轴** = `approval=auto` 档位缺口**仍 open**(待 owner 决策),**不因本案后果为零而消解**(TC-05 双轴口径);`executed` 无 `exitCode` 面仍记「成功性不可判」 |

### 9.3 待办入账(3 条;本面零执行)

| # | 待办 | 内容 | 落点 | 归属 |
| --- | --- | --- | --- | --- |
| 1 | **巡检覆盖面** | 薄壳探针(`threatman ssh_exec`)无独立审计账 ⇒ 「新面孔」判定当前**只覆盖 sysops 账**;是否给 `ssh_exec` 接 `appendAudit` **或**建独立探针账 | [[ccoe-agent/known-blind-windows]] **BW-04** | **owner 批**(工具面改动) |
| 2 | **资产登记** | `192.168.88.10`(ccoe 主机本机)**不在 `asset_map` 13 台清单内**(未登记主机) | 同上台账 §七 待办表 + 资产账待登 | **sysops / owner** |
| 3 | **云原生审计接线排期** | **BW-01 / BW-02 / BW-03** 三家未接 | [[ccoe-agent/known-blind-windows]] §一 | **owner 批** |

> 三条**同批挂 owner 批**,不拆单、不代行。第 1 条属**工具面改动**⇒ 过 commander 自修改流程;第 2 条属**资产账登记**(与盲窗不同面),台账只挂指针。

### 9.4 本节关联

- 判例面回写:[[ccoe-agent/judgements/threat-cases/tc-02-audit-tail-stale-means-blind-window]] §十(形③ 闭案)· [[ccoe-agent/judgements/threat-cases/tc-06-destructive-credkeys-attribution-order]] §十(四序四✓)
- 指纹卡:[[ccoe-agent/threat-fingerprints]] §二十九(2 行闭案回写 + 待办指针)
- 台账:[[ccoe-agent/known-blind-windows]] §七(**BW-04** 新增 + 待 owner 批三项)
- 同族先验:[[ccoe-agent/case-ssh-audit-face-stall-probe-unwired-2026-12-11]](形③ 母本卡片)
