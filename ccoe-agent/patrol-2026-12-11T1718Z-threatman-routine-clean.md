---
name: patrol-2026-12-11T1718Z-threatman-routine-clean
title: 巡检记录·threatman 15min 例行轮(窗 2026-12-11T17:03Z→17:18Z / CST 2026-12-12 01:03–01:18)·窗口干净(P0/P1=0)+ 2 条 P2(主机停报同族三现 / destructive-auto 审批新轴)+ 三路覆盖
date: 2026-12-11
status: archived
tags: [patrol, threat, p2, host-telemetry, credential, approval-policy, coverage, ccoe-agent]
---

# 巡检记录:threatman 15min 例行轮(窗 `2026-12-11T17:03Z`→`17:18Z`,即 CST **2026-12-12** 01:03–01:18)

> **口径**:本页是**知识层归档**,不是台账。逐条原始记录(计数 / 时间序列 / 每次复现)真源 = threatman 的 `findings.jsonl` + `runs.jsonl`;本页只记**可复用结论、判据边界、判例关联与流转状态**,不与台账堆叠。
> **事实来源**:commander 派单转述(threatman 回执);curator 本面**无主机面 / 无 threatman 运行面访问**,文中计数、时间戳、命令形态均为**派单原文**,未复跑。
> **零值纪律**:凭据只出现**键名**与**路径**,不落任何值、不落长度以外信息。主机名 / LAN 地址 / 域名 / 端口 / MAC 为资产标识,非敏感值。
> **日界提示**:窗起点 `17:03Z` 已越过 UTC 日界(16:00Z),对应 CST 为**次日 01:03** ⇒ 本页 `date` 记 UTC 日 `2026-12-11`,正文凡「CST」一律标 `2026-12-12`。
> 指纹行真源:[[ccoe-agent/threat-fingerprints]](一行一指纹,本页只放本轮证据与流转)。

## 一、裁定(本轮 P0/P1 = 0;台账 `findingsRecorded=2`,首轮建账、无 24h 去重项)

| # | 项 | 派单级 | 卡面原级 | 本轮裁定 | 卡面动作 |
| --- | --- | --- | --- | --- | --- |
| 1 | **主机停报**:`lan-ubuntu` 遥测末样本 `2026-12-10T09:15:55Z`(本窗末现算 **32h02m** 前,与派单 ≈32h 一致);其余 **11/12** 台正常 | P2 | **P1** | **P1 维持,不降**(派单记 P2 = **缺面记账**,非降级裁定 —— 规则 11 第三实例)。派单「疑似 exporter / ingest 断」属**采集面单面假设**,与卡面「三面分离(采集 / 可达 / 虚拟化)后判形态」冲突 ⇒ 只记未判,**禁**据此写「采集器故障」或「主机已死」 | 改**末见** + 状态列补记(卡 §六) |
| 2 | **凭据读取簇**:CST 22:12–22:13(≡ `14:12`–`14:13Z`,**窗外**)三条 **destructive** 级命令读 `vuln-db` 的 `POSTGRES_PASSWORD` / `AIRFLOW_ADMIN_PASSWORD`(键名级,`executed=true`,`approval=auto`),零回显切片形,未见明文外泄 | P2 | **P3 观察项**(`credread:vuln-db-env-compose`) | **双轴拆记**:①**读取面 / 外传面 = 维持 P3**(零回显切片形 + 未见明文外泄 ⇒ 读取面仍不命中、值未落盘);②**审批档位面 = 新轴 P2** —— `destructive` 级 × `approval=auto` × `exitCode` 未落盘 ⇒ **策略缺口,非入侵形** | `credread` 行**只改末见 + 补记,禁双记**(别名纪律,规则 14 补②);**新增卡行** `policy:destructive-auto-approval`(卡 §六) |
| 3 | **判例命中校验**(派单记 J-15 / J-16) | — | — | vault 索引面核对:J-15 **无档、无独立行**;J-16 **有索引行但无独立档**(真源仓内 `docs/judgements.md` L252;且 J-16 族为「dev 形态 ≠ 生产形态」,与本轮「dev 内存链不作 replay 假设」同族可引)⇒ **只作引用,不补档、不改正文** | **judgements 面零写**(只报校验结论) |

**三路覆盖度(派单原文,未复跑)**

| 面 | 本轮读数 | 判据边界(本页落) |
| --- | --- | --- |
| chdb 遥测 | `ops.metrics_host` **77 行 / 11 台**(名单 12 ⇒ 缺 `lan-ubuntu`)+ `nsm.dns` **100 行**;常规面无异常 | 「11 台在报」只证**采集面**在报;缺口归属已定 = `lan-ubuntu` 一台(名单差集,见 `coverage:telemetry-host-gap:glkvm`) |
| 云审计 | 15min 窗 **0 读 0 写**(深夜零写动作) | 「0 条」先在**已接线面 × 本窗**成立(规则 10);`cloud:native-audit-not-wired` 的未接线子面**不因 0 条而消失** |
| 本地审计 | 窗内 **0 条 `ssh_exec`**;日级新面孔 **25** 条已比对;`destructive` **708** / `privileged` **76** 主体为 **allowlist 拒绝** = 防线生效 | ⚠ **「窗内 0 条 `ssh_exec`」结构性恒为零,不作「窗内无执行动作」的证据**(薄壳 `ssh_exec` 设计上不写审计账 —— 规则 16 / [[ccoe-agent/case-ssh-audit-face-stall-probe-unwired-2026-12-11]]);allowlist 拒绝 = **拒而不执行**,属**零变更**,与「已放行」不同形 |

**计数纪律**:台账本轮 `findingsRecorded=2`(首轮建账,无 24h 去重项);本页卡面动作 = **2 条指纹回写 + 1 条新行**,不进台账计数、不重算复发率。

## 二、落地(本轮知识层落了什么)

| 面 | 件 | 动作 |
| --- | --- | --- |
| 轮次页 | 本页 | 新建 |
| 指纹卡 | [[ccoe-agent/threat-fingerprints]] | **§六 增量挂载**:2 行回写(`host:lan-ubuntu:telemetry-stop-1d` / `credread:vuln-db-env-compose`,各只改末见 + 状态补记,**判据列未动**)+ **1 新行** `policy:destructive-auto-approval` + **规则 19** |
| 开发记录 | [[ccoe-agent/devlog]] | 一行指针段(本轮轮次 + 卡面变化 + 待批项) |
| 判例面 | [[ccoe-agent/judgements/README]] | **零写** —— 无同指纹判例,新号只**建议**不立(见 §3.4) |

**判例检索结论(可复现;三组关键词 × 四层范围)**

| 检索面 | 关键词组 | 命中 |
| --- | --- | --- |
| 本域 `judgements/` 逐档 + 索引页 | `主机遥测停报 遥测整机静默 exporter 断` | **0 命中 J 号**;承载面为**指纹卡行** `host:lan-ubuntu:telemetry-stop-1d`(P1)+ 规则 8 / 9 / 13,J-06 / J-07 / J-16 均不同指纹 |
| 全库 full-text | `destructive auto 自动批准 审批档位 approval` | **0 命中同指纹**(全库无任何「审批档位」轴的行;命中的都是**凭据读取面**与**轮换消费面**,不同题) |
| 全库 + 他域 | `凭据读取簇 vuln-db env compose 键名级` | 命中**同实质既有行** `credread:vuln-db-env-compose`(**P3**)+ 台账别名 `ssh:secret-parse:vuln-db-env` + 他域判例账 `cred/*` 族 ⇒ **同一事件,不新开凭据行** |

⇒ 两条 P2 **均无 J 号判例**:不立号、不补号(J-01..05 / J-08..15 真源在仓内 `docs/judgements.md`,本面未核,**不臆造**)。

## 三、验收(逐条判据与边界)

### 3.1 `lan-ubuntu` 遥测停报 —— **P1 维持,停报时长现算**

- **时长纪律(规则 9)**:本窗末 `17:18Z` − 末样本 `2026-12-10T09:15:55Z` = **32h02m**;**现算,不搬上一轮字符串**(上一轮为 ~31h,再上一轮 26h50m)。
- **派单措辞与卡面的关系**:派单称「疑似 exporter / ingest 断」是**采集面单面推断**;卡面判据要求**三面分离**:①采集面(指标停)②可达面(22 / 9100 双口)③虚拟化面(`qm` / `pct` 同名)。**单面停报只能证采集面停**,不足以写「主机死」也不足以写「采集器坏」⇒ 记**形态未判**。
- **派单归属(按派单原文记录)**:threatman 建议**派 sysops 核查,勿派安全侧** —— 即本条按**运维 / 资产面**流转,不作安全事件升级;与卡面「处置归 owner 人面(资产核销 / tailnet key 吊销 / IP 漂移核查三选一)」不冲突。
- **判据边界不变**:同 MAC 复用 ≠ 可达备路;`STALE` / `observe` 级先验不证可达(规则 13);形态仍按「网段漂移 / 离线 / 宕机冻结」并存记账。

### 3.2 destructive × `approval=auto` —— **新轴 P2:审批档位与动作破坏性脱钩**

- **事实(派单原文)**:三条 `destructive` 级命令读 `vuln-db` 的两个**键名**(`POSTGRES_PASSWORD` / `AIRFLOW_ADMIN_PASSWORD`),`executed=true`、`approval=auto`,输出零回显切片形,未见明文外泄。
- **两个轴必须分开答**(规则 14 双题结构的延伸):
  - **轴一 = 凭据读取面 / 外传面**:零回显切片形 + 无明文外泄 ⇒ 读取面**仍不命中**(与前两轮定论同向)⇒ **维持 P3**,轮换仍不需要。
  - **轴二 = 审批档位面(新)**:`destructive` × `auto` 批准 = **高危动作无需人面确认即执行**。风险不在「这次读了什么」,而在「**下一次 destructive 无需确认就会做别的**」⇒ 这是**策略缺口**,不是事件泄露。同级附带缺口:`exitCode` **未落盘** ⇒ 事后**不可判「是否成功 / 是否零变更」**。
- **误判边界**:①「`executed=true`」**只证被批准并执行**,不证成功(无 `exitCode` ⇒ 成功性不可判,不得写「已执行成功」);②不得因审批形**反推**读取方为恶意(规则 7:属主仍**未归因**);③也不得因「未见明文外泄」**反推**审批缺口不存在 —— 两题不同面,禁互相消解;④「零回显切片」是**采集 / 脱敏形**,不等于「值未触达执行面」。
- **处置建议(按派单,记录不执行)**:收紧审批档位(高危动作不设 `auto`)+ 补齐 `exitCode` 落盘。两者同属**工具面策略改动**,归 **operator / 根自修改流程**,须 **owner 批**;本面**零执行**。

### 3.3 三路覆盖度的两个判据补条(本轮新增知识)

1. **`ssh_exec` 零条 ≠ 窗内无执行**:薄壳执行工具**设计上不写审计账**(规则 16),故本地审计面「窗内 0 条 `ssh_exec`」是**结构性恒零**,不能作为「本窗无执行动作」的证据 —— 想证「窗内无执行」,必须取**接了 `appendAudit` 的通道**(`ssh_read_command` / `ssh_change_with_confirm`)的调用面,或会话日志面。**这是覆盖缺口,不是安静。**
2. **`destructive 708 / privileged 76` 主体为 allowlist 拒绝 = 防线生效,且是零变更**:拒绝形与「已放行」**不同形**,不得按同一处置;该读数同时是「策略面仍在门内」的**正向证据**(与 3.2 的 `auto` 缺口**不矛盾**:那是**不同工具面**的档位差异,须分管)。

### 3.4 判例校验结论(供标注用)

| 待校验题 | 判例库结论 | 可用标注 |
| --- | --- | --- |
| 「主机遥测停报」 | **无 J 号**(且**不建议**新立:判据已被指纹卡行 `host:lan-ubuntu:telemetry-stop-1d` + 规则 8 / 9 / 13 完整承载 —— 同判据不重复建档,索引页 §4 口径) | 标注为指纹行 + 规则号;派单里可写「同族:J-15(判级只取 chdb,不作采集面推断依据)」但**不得**写成 J 号判例 |
| 「destructive 级 auto 批准 / 凭据读取簇」 | **凭据读取面**:同实质既有行 `credread:vuln-db-env-compose`(P3),**无 J 号**;**审批档位面**:**全库无任何行** ⇒ 真新轴 | 新增指纹行 `policy:destructive-auto-approval`;若要立号,**建议 J-18**(一句话结论见下) |

**建议新号(只建议,不立例)**:若 commander 决定走号,建议取 **J-18**,一句话结论 ——
> **审批档位必须与动作破坏性挂钩:`destructive` 级禁 `auto` 批准,且执行面必须落 `exitCode` —— 「被批准并执行」不等于「成功」,无 `exitCode` 即不可判。**

**号位前置(需 commander 先钉)**:J-17 号在 [[ccoe-agent/adr/adr-0013-orchestration-engine-mission-run-workflow]] §〇.5 记「占号预留」,而同档 §〇.6(rev-3 根基翻转)一处作「**J-17 取消**」,两处记载**不一致** ⇒ 新号从 **J-18** 起,并由 commander 裁定 J-17 归属(本面不改号、不补档)。

## 四、边界(本轮不做 / 未做)

1. **未复跑**:遥测台数 / `nsm.dns` 行数 / 云审计与本地审计计数 / 审计日级新面孔 25 条比对 —— 全部按派单原文记录;引用前回 threatman 台账取原文。
2. **零处置**:不改审批档位、不补 `exitCode`、不重启 `lan-ubuntu`、不动 audit 账、不派单 —— **一条都没执行**。
3. **不代运维取证**:`exporter` / `ingest` 面核查、主机可达性、资产核销均为 **sysops** 执行面;本页只落**结论摘要**,不搬命令输出。
4. **不替他面立例**:新 J 号只**建议**;立号须 commander 派单 + 回仓内 `ccoe-agent/docs/judgements.md` 正文面走号。
5. **不替 threatman 记账**:`findings.jsonl` / `state.json` 归 threatman(24h 同指纹去重);本页与卡都不复述原始记录、不重算复发率。
6. **不写三种定论**:不写「主机已关机 / 采集器已坏 / 已成功读取」—— 均为**形态未判**。
7. **零值**:全页只出键名 / 路径 / 资产标识,零明文值、零长度以外信息。

## 五、跟踪点(下轮起必查)+ 待 owner 批

| # | 跟踪项 | 判定口径(下轮怎么看) | 当前状态 |
| --- | --- | --- | --- |
| 1 | **同指纹 24h 去重**:下一轮若再现 `host-metric-stale` / `credread` 形,台账应落**同一指纹**、不新增计数;若同一 `14:12`–`14:13Z` 事件以「今日新面孔」再记一次 ⇒ **重数信号** | 比对 `state.json` 的 `lastSeen` 是否只被**刷新**、键形是否只**加别名** | 本轮 `findingsRecorded=2`,**首轮建账、无去重项**(不可据此判去重是否生效) |
| 2 | **`lan-ubuntu` 恢复情况** | ①末样本是否推进(单证采集面)②22 / 9100 双口是否通(证可达面)③`tailscale` 端点是否 `online`(证主机面);**三面同向**才可改形态 | **未恢复**(末样本仍 `2026-12-10T09:15:55Z`);恢复动作归 **owner 人面 / sysops**,`agent` 不自治重启 |
| 3 | **`exitCode` 补齐进展** | 下轮同类 destructive 审计行是否带 `exitCode`;仍缺 ⇒ 新轴维持 P2 | **未补齐**(本轮仍缺) |
| 4 | 审批档位收紧(`destructive` 禁 `auto`) | 策略面改动是否落;落地后**同一动作形**的 `approval` 字段应变 `manual` / `confirm` | **待 owner 批**(工具面策略,归 operator / 根自修改流程) |
| 5 | 凭据读取簇**属主归属**(sysops 只读取证) | 有无工单 / profile 锚定 `14:12`–`14:13Z` 两条 | **继续挂起**(挂起 ≠ 撤销;规则 7:未归因 ≠ 可疑) |
| 6 | 本地审计面补「**接了 `appendAudit` 的通道**」读数 | 下轮是否给出 `ssh_read_command` / `ssh_change_with_confirm` 调用面(而非 `ssh_exec` 恒零) | **未给面**(§3.3 新提的覆盖缺口,非缺陷) |
| 7 | `nsm.flows` 单面未覆盖 / 云原生审计未接线 | 沿用前轮待批口径 | 本轮无新动作(本轮云审计回到「本地落地面 0 读 0 写」,原生面仍未接线) |

## 关联

- 指纹卡(真源):[[ccoe-agent/threat-fingerprints]](**§六 = 本批**:2 回写 + 1 新行 + 规则 19)
- 上一轮页:[[ccoe-agent/patrol-2026-12-11T1622Z-threatman-hold-and-newfaces]](P1 两条维持 / 审计账测试污染)
- 再前:[[ccoe-agent/patrol-2026-12-11T1456Z-threatman-clean-window]](§六 闭合批 · §七 闭卡批)· [[ccoe-agent/patrol-2026-12-11T1303Z-threatman-p2-observation]](sysops 核实回写)· [[ccoe-agent/patrol-2026-12-11T1206Z-threatman-threat-sweep]] · [[ccoe-agent/patrol-2026-12-11T1109Z-threatman-p2-newfaces]] · [[ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces]]
- 判例面(只引用不改档):[[ccoe-agent/judgements/README]](J-16 行 / J-17 预留) · [[ccoe-agent/case-ssh-audit-face-stall-probe-unwired-2026-12-11]](`ssh_exec` 不写账 ⇒ 规则 16)
- 口径母本:[[ccoe-agent/patrol-2026-12-10T0652Z-telemetry-introspect]](空 ≠ 干净)· [[ccoe-agent/ts-writing-utc-z-card]](`Z` 书写)
- 裁定面:[[ccoe-agent/adr/adr-0013-orchestration-engine-mission-run-workflow]](§〇.5 J-17 预留 / §〇.6 rev-3)
- 资产 / 归因面:[[herdr-ccoe/reference/asset-inventory]] §1 十三台 · 同族判例账:[[herdr-ccoe/reference/case-ledger]]
- 开发记录指针:[[ccoe-agent/devlog]]

## 补记(2026-12-11:台账键形核对回执)·跨键合并 + 双计实锤

> 事实 = commander 转述的 threatman 台账回执(`state.json` 不直读);本面**未读台账、未复跑**。

- **§五 #1 跟踪点回写**:**双计已实锤**(不再是风险假设)。同一 `14:12`–`14:13Z` 事件簇 = 知识层 **1** 份(本页 §一 #2 / 卡行 `credread:vuln-db-env-compose`)+ 台账面 **2** 键(`ssh:secret-parse:vuln-db-env` 旧形 · `cred-read-cluster:vuln-db.env:2212CST` 本轮新键)= **3 份记录、2 套键形**。根因 = **键形分裂**(卡形无时间戳 vs 台账形嵌 `2212CST`),**非丢条**。
- **关键读法校正**:台账 `suppressed=0` **不得**读作「本轮无复现 / 去重干净」—— 键内嵌时间窗 ⇒ 每轮天然成新键 ⇒ **去重面结构上永不命中**;`suppressed=0` 是**键形缺陷的特征读法**。
- **合并已落**(档案侧):两键已作**别名**挂入卡行(不新开行、不计新事件);首见保留(`credread` = T1456Z;`host` = 19:09 CST 轮),`lastSeen` 刷新到 **T1718Z**。映射表见 [[ccoe-agent/threat-fingerprints]] **§6.6.2**。
- **新规则**:**规则 20 —— 跨台账指纹必须单一规范键形 `类:主体`,禁嵌时间窗/日期/轮次;台账侧键形作别名,由档案侧维护映射;键形分裂 ⇒ 同事件合并、保留首见、只刷 `lastSeen`**。**先以规则落、不立 J 号**(J-17 号位待 owner 钉)。
- **实体基线补入卡行**(供 sysops 对拍):末样本 `2026-12-10T09:15:55Z`(= CST 2026-12-10 17:15:55);停报本窗末现算 **32h02m**(回执「停约 32.1h」同量级);**停报前样本量 `757,960`** ⇒ **有量、非从未上报** ⇒ 停报是**状态跳变**,采集面 / 主机面两形仍均相容 ⇒ **P1 维持、形态未判**。
- **零处置不变**:本补记只动归档面(卡 + 本页),未改台账、未改键、未派单。
