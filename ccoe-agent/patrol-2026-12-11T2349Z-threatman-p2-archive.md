---
name: patrol-2026-12-11T2349Z-threatman-p2-archive
title: 归档批·威胁巡检轮(窗 2026-12-11T23:49Z→2026-12-12T00:04Z / CST 2026-12-12 07:49–08:04)·四件事入知识面(遥测步计数缺陷定案 A 分支 · 两条 P2 命令链属主闭环维持 P2 · 审计面缺 agent 身份字段挂账 · 整改三单待批)
status: archived
date: 2026-12-12
tags: [patrol, threat, threatman, archive-batch, p2, telemetry, hunt-analysis, ssh-audit, attribution, policy, credread, ccoe-agent]
---

# 归档批·威胁巡检轮 P2(窗 `2026-12-11T23:49Z`→`2026-12-12T00:04Z` / CST `2026-12-12 07:49`–`08:04`)

> **本页是什么**:commander 派单的「威胁巡检轮 P2 归档」工单的**落档回执页** —— 四件事入知识面:①遥测步计数缺陷(同指纹复现,**不新开号**)②两条 P2 命令链**属主闭环**③审计面**结构性缺口**挂账 ④**整改挂账**三单。
> **结论(一句话)**:①**定案 A 分支 = 工具契约偏离**(取数面健康、计数键恒 0);②两条命令链**属主已钉到宿主 Mac + 密钥指纹 + `ssh_*` 通道**,**维持 P2 不升 P1**、无未授权证据;③审计 JSONL **无 agent 身份 / 会话字段** ⇒ 属主只能到「宿主 + 通道」;**属归因能力轴缺口**,非攻击;④三单整改**全部待 owner 批、本面零执行**。
> **事实来源**:commander 派单原文(含 commander 实读 `runs.jsonl` 末行)+ sysops 归因回执 + debugman 先例对照。curator 本面**未读台账、未上机、未复跑任何探测**;`runs.jsonl` / `findings.jsonl` / `ssh-audit/*.jsonl` 均**不在本面可达面**(见 [[ccoe-agent/threat-fingerprints]] §13.3)。
> **零值纪律**:全页只出**键名 / 路径 / 资产标识 / 计数 / 时点 / 指纹前缀**;**凭据零值、零长度以外的信息**。

## 一、窗口与分级

| 项 | 值 |
| --- | --- |
| 巡检窗(派单口径) | UTC `2026-12-11T23:49Z`–`2026-12-12T00:04Z` = CST `2026-12-12 07:49`–`08:04`(15min 窗,规则 23) |
| 归档时刻 | `2026-12-12T00:12Z` 起(curator 批;`brainmd_current_datetime` 取时,未猜) |
| 本轮交付 | **四件事** = ①②③④(各占本页一节) |
| 新增指纹行 | **2 行**(§四 `audit:ssh-audit-no-agent-identity` · §五 `policy:readonly-face-rejects-netdiag`) |
| 回写既有行 | **4 行**(`tool:hunt-analysis-telemetry-schema-mismatch` · `maint:netdiag-wrt` · `credread:vuln-db-env-compose` · `host:lan-ubuntu` / `defect:chdb-host-stale:lan-win` 两行) |
| 判例面 | **零新增号**:①②③④ 全部命中既有卡行 / TC-05 / TC-06 判据,**不占新号**(下一空号仍 `TC-13`) |
| 本面零执行项 | 全部整改与修复(§六) |

## 二、① `hunt_analysis` 遥测步计数缺陷 —— 同指纹复现,定案 **A 分支(工具契约偏离)**

### 2.1 归位(键形纪律)

| 项 | 值 |
| --- | --- |
| 规范键(唯一真键,卡行) | **`tool:hunt-analysis-telemetry-schema-mismatch`** |
| 既有别名(不另计事件) | `tooling:hunt-analysis:telemetryCount=0` · `dataplane:hunt-analysis-telemetry-zero` |
| 本轮处置 | **同指纹复现 ⇒ 只改该行末见 + 状态,不新开行、不新开号、不嵌时间窗**(规则 20:键形禁嵌时间窗 / 窗次 / 日期) |
| 级 | **P2 维持**(构造性恒盲,非真空 0) |

### 2.2 新证据(commander 实读,本面转记)

| 面 | 读数 | 来源 |
| --- | --- | --- |
| `runs.jsonl` 末行 | ts **`2026-12-12T00:04:50.778Z`** · `chdb.ok=true` · `hostsReporting=10` · `chdb.rows=76` | commander 实读(本面**未读**) |
| `hunt_analysis` 遥测步 | **`telemetryCount=0`** | 派单回执 |

### 2.3 定案:A 分支 = **工具契约偏离**(非取数面故障)

- **分支判别**:A = **工具契约偏离**(落盘 schema 无 `count` 字段、聚合步读 `row["count"]`);B = 取数面故障(采集 / 入库断链)。
- **A 成立的证据链**:①`chdb.ok=true` ②`chdb.rows=76`(**有行**)③`hostsReporting=10`(**有台在报**)⇒ **取数面健康** ⇒ 0 不可能来自「无数据」,只能来自**读的是不存在的键**。
- **交叉断言(同轮)**:`hostsReporting=10` 与 `KNOWN_HOSTS` **12** 台 ⇒ 缺口 **2 台 = `lan-ubuntu` + `lan-win`**,与本窗双 P1 口径**自洽**(12 − 2 = 10)。**只记自洽,不作任何定性 / 恢复证据**(规则 8:断言须带时点 + 面;此处是「同一轮两面数一致」,不是「主机状态已判」)。

### 2.4 措词纪律(写死,防二次误读)

| 允许写 | **禁写** |
| --- | --- |
| 「**聚合读数 0,取数面未证(不可用字段)**」 | 「**取数 0 行**」/「遥测无数据」/「主机无上报」/「采集面停写」 |
| 「计数字段不在落盘 schema(字段契约偏离)」 | 「聚合步空转 ⇒ 遥测面真 0」 |
| 「判级已切直采为真源(绕行已生效)」 | 「该读数可用于判级」 |

理由:0 与「不可用字段」在数值上同形、在证据力上相反 —— 前者是**读数**,后者是**没有读数**;把后者写成前者,等于用字段缺失冒充「面上干净」(与规则 26、TC-04 / TC-12 同族;TC-12 管「被截断」、本条管「键不存在」,**禁互代**)。

### 2.5 修复三件(待 owner 批;批后走 commander 自修改流程)

| # | 修复项 | 要点 | 归属 |
| --- | --- | --- | --- |
| 1 | **字段契约对齐** | 落盘 schema ↔ 聚合步读取键**同一契约**(落盘补 `count` 或聚合改读实有键) | 引擎 / 工具面 ⇒ commander 自修改流程 |
| 2 | **fail-loud 缺键报 `unknown`** | 键缺失**不得静默取 0**;须报 `unknown` / 报错,让「没读数」在输出面与「0」可分 | 同上 |
| 3 | **同轮交叉断言** | 聚合读数与直采读数**同轮并列**(如 `telemetryCount` vs `chdb.rows`),不一致即报 | 同上 |
| — | 前置 | **本面零执行**;未批不动码、不动 schema、不动判级链 | — |

### 2.6 现次口径差异(记账,防「同一事件重数」)

- **派单口径**:**第 4 现**。
- **卡面逐轮台账**:`T1651Z`(首见)→ `T1456Z` → `T1904Z` → `23:33Z` 窗(§13.1)→ **本轮** ⇒ 按卡面计为 **第 5 现**。
- **处置**:本页**标题与状态列按派单口径写「第 4 现」并附注差异**,**不擅自改数**;**现次计数口径待 commander 钉**(差异只影响复发率分母,不影响判级 —— 该指纹 P2 恒定、无升格条件被触发)。

## 三、② 两条 P2 命令链**属主闭环** —— 维持 P2,不升 P1

### 3.1 属主面终局(两链共用)

| 项 | 值 |
| --- | --- |
| 源端主机 | **宿主 Mac `192.168.88.10`**(**Apple OUI**;`.10` = **宿主现用地址**) |
| 密钥指纹 | **`o4LOUqN…`**(**只记前缀**,零值) |
| 通道 | **`ssh_*` 工具通道** —— 判据:JSONL 行**带 `classifier` / `executed` 字段**即证为该通道产物(工具面自证) |
| 定性 | **自家主机 + 自家密钥 + 自家工具通道** ⇒ **未取得任何非授权证据** |
| 级 | **维持 P2,不升 P1**(派单明确「维持 P2」) |

> **术语待钉(记账,不动他域正文)**:资产账 [[herdr-ccoe/reference/asset-inventory]] §7 #12 曾把 `.10` 实测记作 `lan-mac`;本轮派单称「**宿主 Mac**」。二者**疑为同一实体两名**,以派单为准记账,**资产账正文归他域**,本面只留待钉指针。

### 3.2 链一:`wrt` 诊断命令簇 —— **时序反转**,方向是「主机掉线 → 排障网关链路」

| 项 | 值 |
| --- | --- |
| 命令窗 | CST `01:22`–`02:13` = UTC **`17:22Z`–`18:13Z`**(落在 `maint:netdiag-wrt` / TC-05 **既有事件窗内**) |
| 命令面 | `arping` / `brctl` / `logread` / `rc`(**全读语义**) |
| 时序反转(本轮核心) | `lan-ubuntu` **停报起点 CST 2026-12-10 17:15**(=`2026-12-10T09:15:55Z` 末样本)**早于该命令窗约 32h** ⇒ **因果方向 = 主机先掉线 → 后有人排障网关链路**,**不是**「排障动作导致掉线」 |
| 旁证 | `wrt` **uptime 72 天未重启** ⇒ 排障未触发重启,链路状态无因命令而变 |
| 判定 | **属主排障候选形态成立**(TC-05「三无 + 同线索」:无外联 / 无写入 / 无凭据读取)⇒ **P2 留观维持,不升 P1** |
| 与既有行关系 | 归位 `maint:netdiag-wrt`(TC-05),**只改末见 + 状态**,判据列 / 边界列一字不动 |

### 3.3 链二:`.env` 读取 —— 部署调试链,**值零回显成立**

| 项 | 值 |
| --- | --- |
| 时点 | CST `22:12` = UTC **`14:12Z`** ⇒ 与既有事件簇 `14:12:13Z`–`14:14:35Z` **同簇**(同实质**第 9 现**) |
| 作业形态 | **`vuln-db` / Airflow 部署调试链**:`docker ps` / `docker logs` → **键名提取** |
| 脱敏纪律 | `sed` 替换含 **`<REDACTED>`** 占位 ⇒ **脱敏纪律在场**;**值零回显成立** |
| 命中键名(零值) | **`POSTGRES_PASSWORD`** / **`AIRFLOW_ADMIN_PASSWORD`**;**两键 = 已轮换的历史键** |
| 暴露面 | **零**:argv 无值、输出面无值、外传面无证据;两键已轮换 ⇒ **残余面亦为零** |
| 判定 | **`credread:vuln-db-env-compose` P3 观察项维持;处置零动作;轮换不需要**(本轮依据升级:不只「值未落盘」,且「两键已轮换」) |
| 与 TC-06 关系 | 本轮补的是 TC-06 四序的 **③传输形态 / 属主面**终局(§3.1);**作业锚(§二 W13.1 生产图首跑)与暴露面(§二 终段)结论不变**,**不重跑归因链** |
| 禁双记 | 与 `policy:destructive-auto-approval` **双轴分管**(那条管「谁能不确认就执行」);本轮**未报审批档位新读数** ⇒ **该行不刷末见** |

### 3.4 两链共享判据:**时序先于意图**

以时间为序排前后:①**故障起点**(末样本 / 离网时点)②**处置动作窗**(命令窗)③**结论**。①②顺序颠倒时,同一串命令可以是「肇事链」也可以是「排障链」,单看命令无法区分 —— 只有时序能分。本例 32h 时差即把「嫌疑链」翻成「**排障链**」。(规则 28,见卡片 §16.3)

## 四、③ 审计面结构性缺口:`ssh-audit` JSONL **无 agent 身份 / 会话字段**

### 4.1 事实

| 项 | 值 |
| --- | --- |
| 面 | `agent/memory/ssh-audit/*.jsonl` |
| 字段集(实测) | `ts` · `profile` · `target` · `user` · `level` · `reason` · `command` · `executed` · `approval` · `exitCode` |
| 缺字段 | **无 agent 身份 / 会话字段**(无 `agent` / `sessionId` / `runId` 类) |
| 后果 | 属主**只能定到「宿主 + agent 通道」**,**定不到具体 agent** ⇒ 多 agent 并行时**行为不可分摊** |
| 级 | **P2 归因能力轴**(非攻击、非数据丢失) |

### 4.2 为何这不是小事(与本轮 ② 的耦合)

- 本轮属主闭环**恰好能钉到宿主**:靠的是**源主机 + 密钥指纹 + 工具通道**三面(§3.1)—— 即**网络 / 通道面**证据。
- 一旦涉及**同宿主上的多个 agent**(ccoe 班组本身就 operator / custodian / sysops / curator 多岗并行),通道面就**饱和**:同一通道、同一密钥、同一宿主 ⇒ **身份面必须由本字段提供**;缺字段时,「谁下的这条命令」**结构性不可判**。
- ⇒ 记账口径:**「有通道 ≠ 有身份」**;缺身份面时**只记「宿主 + 通道」,禁写到具体岗位 / agent**(臆造身份 = 把缺面读成结论,规则 7 同族)。

### 4.3 处置(待批,本面零执行)

| # | 项 | 归属 |
| --- | --- | --- |
| 1 | 工具面审计行**补 `agent` 字段**(并建议同时补 `sessionId` / `runId`,便于跨面 join) | **commander 自修改流程 + owner 批** |
| 2 | 补字段前,**存量分析一律按「宿主 + 通道」口径写**,不按岗位分摊 | 本面(卡面口径,即生效) |
| 3 | 补字段属**契约变更** ⇒ 需与 `maint:netdiag-wrt` / `credread` 等既有行的「属主面」口径**同时切换**,不得一半新一半旧 | commander 排期 |

## 五、④ 整改挂账三单(待 owner 批,全部**未执行**)

### 5.1 a) `wrt` **只读端拒诊断命令** ⇒ 排障被迫走**写面**

| 项 | 值 |
| --- | --- |
| 现象 | `wrt` **只读端**把 `arping` / `brctl show` / `logread` / `rc` 判 **`unclassified` 拒** ⇒ 同一排障**只能走 `wrt-rw` 写面执行** |
| 风险 | ①**攻击面放大**:读诊断本可零写权完成,却被推到写面 ②**审计分档失真**:写面承载了读语义动作 ⇒ 「写」桶含读语义,分档不再自解释(与 `defect:cloud-audit-write-actions-classified-as-read` 同族**不同错位**:那条错在**分类**,本条错在**闸门粒度**) |
| 处置建议 | 把**只读诊断动作**(`arping` / `brctl show` / `logread` / `rc` 读取形)收进**只读 allowlist**(按规则 6:**正向列举合法集**、集外按最严归类) |
| 级 | **P2 工具面策略缺口**(卡行 `policy:readonly-face-rejects-netdiag`) |
| 分管 | 与 TC-05(`maint:netdiag-wrt`)**分管禁互消解**:TC-05 判「这批命令是什么行为」,本条判「闸门为何把它们推到写面」 |

### 5.2 b) `.env` **明文凭据在项目目录由 agent 直读** ⇒ 应改 **custodian / vault 分发**

| 项 | 值 |
| --- | --- |
| 现象 | `vuln-db` 项目目录 `.env` **明文**存在,**agent 可直读**(本轮链二即走此路) |
| 风险 | 读取面**不需要任何授权动作**即可触达值域 ⇒ 每一次「读键名」都可能顺带读值;审计能否留住「读了什么」取决于输出面,**不取决于权限面** |
| 处置建议 | ①凭据改 **custodian / vault 分发**(env 注入 / file 通道,**不进 argv**、不进项目目录明文);②项目目录 `.env` 收口为**键名占位**或移出扫描面 |
| 归位 | **不新开卡行**(与本页 §3.3 `credread:vuln-db-env-compose` **同一实质的根因面**,按别名纪律挂原行,**防双计**);写入本行「整改挂账」 |
| 依据 | 卡面规则 1(命令行禁拼凭据)+ 规则 14(读取面 / 外传面)+ [[ccoe-agent/adr/adr-0004-vault-three-pillars]] 第 5 条(`sops exec-env` = 使用面终裁) |

### 5.3 c) `lan-ubuntu` / `lan-win` 整机离线 —— 带外检查需 owner 批

| 项 | 值 |
| --- | --- |
| 定性(本轮确认) | **整机离线(L2 不可达)**,**非 exporter / 采集面故障** ⇒ 与卡面「三面分离」判据一致,**采集面单面假设排除** |
| `lan-win` 追加影响面(新) | **影响 `herdr-app` / 十项目会话面**(宿主侧 GUI 工作区所在机)⇒ 影响面从「遥测缺一台」扩到「**会话 / 操作面降级**」 |
| 级 | **两行均 P1 维持**;观察窗 `23:33Z` 起 **8h**(**最早不早于 `2026-12-12T07:33Z`**),本批时点 `00:12Z` **仍在窗内** ⇒ **不关单、不降级** |
| 禁 | ①**禁因计时器到期自动关单 / 降级**(级别只由证据驱动)②**禁自行摘 `KNOWN_HOSTS`**(= 改差集分母,把缺口改成干净)③`scanNodeListen` 修复前**不得以其 `ok` 作恢复证据**(超时假 ok,卡面 §14.3) |
| 待批 | **带外检查**(glkvm KVM 画面 / 交换机端口 link 状态)**需 owner 批**;两前置键面仍缺(custodian 侧) |

### 5.4 整改挂账汇总表(本面零执行)

| # | 项 | 状态 | 归属 |
| --- | --- | --- | --- |
| 1 | `hunt_analysis` 字段契约对齐 + fail-loud + 同轮交叉断言 | **待 owner 批** | commander 自修改流程 |
| 2 | `wrt` 只读 allowlist 收诊断命令 | **待 owner 批** | operator / commander |
| 3 | `.env` 明文 → custodian / vault 分发 | **待 owner 批** | custodian + operator |
| 4 | 审计行补 `agent` / `sessionId` 字段 | **待 owner 批** | commander 自修改流程 |
| 5 | 两机带外检查(glkvm / 交换机端口) | **待 owner 批** | owner / sysops |
| 6 | 卡面**合表债**(§四~§十五 六批增量未并入 §一 表) | **建议 owner 批一次合表批** | 本面提出,commander 裁 |

## 六、落地清单(本批写了什么)

| # | 文件 / 节 | 动作 |
| --- | --- | --- |
| 1 | **本页** `ccoe-agent/patrol-2026-12-11T2349Z-threatman-p2-archive.md` | **新建**(本窗此前无 patrol 页) |
| 2 | [[ccoe-agent/threat-fingerprints]] **§十六** | **追加**:5 行回写 + **2 新行** + **规则 26 / 27 / 28** + 待批清单 |
| 3 | [[ccoe-agent/devlog]] | **压针一行**(指针,不复述正文) |
| 4 | 判例库索引 / TC-01~TC-12 | **未动** —— 零新增号(加档才加行) |
| 5 | 他域正文(资产账术语、`ssh-audit` 代码面、引擎契约) | **未动** —— 不在本面写权内 |

## 七、验收(下轮怎么用本页)

1. 见到 `hunt_analysis` **`telemetryCount=0`** ⇒ 直接引 §2.4 措词表:写「**聚合读数 0,取数面未证(不可用字段)**」,**不得**写「取数 0 行」;要判取数面,取 `runs.jsonl` 的 `chdb.ok` / `chdb.rows` / `hostsReporting`。
2. 见到 `wrt` 诊断类命令 ⇒ 先比**时序**(故障起点 vs 命令窗),再谈意图(§3.4);落在 `17:22Z`–`18:13Z` 窗内的一律**同案不重开**。
3. 见到 `14:12Z` 附近 `.env` 读取 ⇒ **直接引 TC-06 + 卡行,不重跑归因链**;审批档位另轴(未报读数则**不刷末见**)。
4. 见到「谁下的命令」类追问 ⇒ 先看 §4:**审计行无 agent 字段 ⇒ 只能答到「宿主 + 通道」**,答不到岗位就是**结构性缺面**,不要用推测补。

## 八、边界(本页不做什么)

1. **不代取证**:`runs.jsonl` 末行、`ssh-audit` 字段集、`wrt` 命令面均为**转记**;本面无台账、无主机面、无仓面。
2. **不代改码**:字段契约、allowlist、审计字段、`.env` 分发均为**工具面改动** ⇒ commander 自修改流程 + owner 批。
3. **不刷 P1 / 不关单**:两机 P1 的 8h 观察窗未满且证据未变 ⇒ 本批**只回写状态,不动级别**。
4. **不重数**:第 4 现 / 第 9 现只作**先例素材**,入事件计数须按派单口径;`telemetryCount` / `chdb.rows` 等读数**不入事件计数、不作复发率分母**。
5. **零值**:凭据只出**键名**;密钥只出**指纹前缀**(`o4LOUqN…`)。

## 九、关联

- 指纹卡(真源):[[ccoe-agent/threat-fingerprints]](**§十六 = 本批**;§2 = 遥测计数行 / §3.3 = `credread` 行 / §3.2 = `maint:netdiag-wrt` / §4 = 审计身份缺口行 / §5.1 = 只读闸门行)
- 命中判例:[[ccoe-agent/judgements/threat-cases/tc-05-wrt-netdiag-destructive-auto-approval]](链一行为面)· [[ccoe-agent/judgements/threat-cases/tc-06-destructive-credkeys-attribution-order]](链二归因四序)· 同族禁互代:[[ccoe-agent/judgements/threat-cases/tc-04-engine-autograde-needs-review]](引擎级别采纳)· [[ccoe-agent/judgements/threat-cases/tc-12-dns-aggregation-cap-sample-truncation]](截断面)· [[ccoe-agent/judgements/threat-cases/tc-08-host-silent-short-window-slow-response]](假 ok 边界)· [[ccoe-agent/judgements/threat-cases/tc-01-host-telemetry-gap-owner-trace]](整机不可达形)
- 前轮页(同制):[[ccoe-agent/patrol-2026-12-11T2333Z-threatman-p2-archive]](§十 台名已钉 · 双 P1 观察 8h)
- 首判依据页:[[ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces]] §6.2 #5(遥测计数缺陷首判)
- 同族卡页:[[ccoe-agent/case-ssh-audit-face-stall-probe-unwired-2026-12-11]](规则 16~19 母本:先问「这一行是谁写的」)
- 金库分发终裁:[[ccoe-agent/adr/adr-0004-vault-three-pillars]] 第 5 条(`sops exec-env`)
- 资产 / 术语待钉:[[herdr-ccoe/reference/asset-inventory]] §7 #12(`.10` 记作 `lan-mac`,与「宿主 Mac」疑同实体两名;他域正文不在本面写权内)
- 开发记录指针:[[ccoe-agent/devlog]]

## 十、勘误(本页自纠,不改上文判断)

1. **§一 表「回写既有行 = 4 行」计数错**:实为 **5 行** —— `tool:hunt-analysis-telemetry-schema-mismatch` · `maint:netdiag-wrt` · `credread:vuln-db-env-compose` · `host:lan-ubuntu:telemetry-stop-1d` · `defect:chdb-host-stale:lan-win`(后两行分别各算一行)。清单本身无误,仅计数写了 4。
2. **口径提醒**:本页 §2.6 的「第 4 现 / 第 5 现」差异为**计数口径差异**,**不是两起事件**;引用时必带口径方(派单 / 卡面),禁当复发率分母。
