---
name: patrol-2026-12-11T2306Z-threatman-r1-p2-archive
title: 归档批·威胁巡检 R1(窗收口 2026-12-11T23:06:07Z)·P2 判例归档 8 条:3 条新立正文(TC-10/11/12)+ 5 条同指纹命中先例(TC-01/03/04/08/09)+ 三处口径差异入档
status: archived
date: 2026-12-11
tags: [patrol, threat, threatman, archive-batch, p2, judgement, threat-case, dns, ssh, telemetry, coverage, ccoe-agent]
---

# 归档批·威胁巡检 R1 P2 判例归档(2026-12-11 `23:06:07Z` 收口)

> **本页是什么**:threatman 威胁巡检 R1 的 P2 发现**入知识面**(brain.md)的归档批 —— 以后续巡检轮次能**零秒对照指纹**。
> **为什么要本页**:threatman 岗**自身无权访问 context 网关**(本面不可达),归档后由 **commander 检索转述**;本页即转述源的可引用背书。
> **结论(一句话)**:**新立判例正文 3 条(TC-10 / TC-11 / TC-12)**;**同指纹命中先例 5 条**(TC-01 / TC-03 / TC-04 / TC-08 / TC-09)—— **不新开档、不新增事件计数**;**已派单动作(lan-win / lan-ubuntu → sysops 只读巡检)已留痕**。
> **事实来源**:commander 派单的 threatman R1 回执原文。curator 本面**未取台账、未复跑采集、未上机**;`findings.jsonl` / `runs.jsonl` / `state.json` 归 threatman / 调度面,本页**不搬其数值、不重算率**。
> **零值纪律**:只出**键名 / 路径 / 资产标识 / 计数 / 时点 / 判例号**;零凭据值。

## 一、窗口与分级

| 项 | 值 |
| --- | --- |
| 巡检轮次(派单口径) | **威胁巡检 R1** |
| 窗收口时点 | `2026-12-11T23:06:07Z`(= CST `2026-12-12 07:06:07`) |
| 归档时刻 | `2026-12-11T23:07Z`–`23:08Z`(curator 批) |
| 分级 | **P2 × 8**(派单标题写「7 条」,正文实际列 **8 条** ⇒ 差异入档,见 §四 #1) |
| 去重窗 | **24h 同指纹去重窗**内(派单原文);本页**按判例库对照流程重校**后:**5 条命中先例 / 3 条新立正文** |
| P0 / P1 | 派单未报(分级短报口径)⇒ **本页不代报 P0/P1 读数**(归 threatman 台账) |

## 二、八条 P2 × 判例对照总表(后续轮次照此表对照)

| # | 派单键形 | 规范指纹键(唯一真键) | 判例 | 动作 | 级 | 升级条件(要点) | 处置 / 派单痕迹 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `host-stop-report:lan-win` | `defect:chdb-host-stale:lan-win` | **TC-08**(命中) | 只回写末见 / 状态(§九) | **P2 观察项维持**(非安全事件) | 停报跨 `24h` 且多面同向(⇒ 并入 TC-01)· 叠出站/横向/凭据面 · `KNOWN_HOSTS` 缺口 ≥3 台 | **已派 sysops 只读巡检**(派单原文);本面零执行 |
| 2 | `host-stop-report:lan-ubuntu` | `host:lan-ubuntu:telemetry-stop-1d` | **TC-01**(命中) | 只追加对照记录(§九) | **P1 维持,不降**(规则 11 第六实例) | 属主痕迹之外的出站/横向/凭据面证据 ⇒ 升事件面;恢复只认 `ops.metrics_host` 补齐 | **已派 sysops 只读巡检**(派单原文);零处置、不自治重启 |
| 3 | `dns-newface:mcp-vendor-endpoints:192.168.88.10` | `dns-egress:192.168.88.10:mcp-saas` | **TC-10**(**新立正文**) | **新档**+卡行回写 | P2 观察项 | **同指纹 ≥3 次/小时** 或 **flows 非标端口 / 异常体积**(两条均带前置债,见 TC-10 §五) | 归属核查归 sysops 只读;本面零执行 |
| 4 | `ssh-dryrun:nmap-top20:192.168.88.10` | `ssh:dryrun:nmap-top20` | **TC-11**(**新立**) | **新档**+卡面挂行 | **非事件**(未执行 / 零变更)· P2 台账基线 | 转 `executed:true` 且目标出网段 / 目标外扩 / 叠凭据面 | **台账基线**,零处置;不因预演改审批策略 |
| 5 | `ssh-guard:shell-control-char-reject` | `policy:autograde-needs-review` | **TC-04**(命中) | 只追加对照记录(§九) | **非事件 / 不升 P1** | 护栏拒结转**绕过 / 提权成功** · 非内部 agent 源 · 叠凭据面 | 记「审批闸正向形态」;384 为**日面聚合**,不入事件计数 |
| 6 | `toolgap:cloud-native-audit-api` | `cloud:native-audit-not-wired` | **TC-03**(命中) | 只追加对照记录(附) | P2 待升级观察项 | owner 批接线;未接线面下的 accesskey / 安全组 / 根账号登录 ⇒ 不可判 | 接线待 owner 排期;结论只能写「**无落地记录**」 |
| 7 | `toolgap:nsm-flows-not-surface` | `tooling:nsm-flows:no-output` | **TC-09**(命中,第 5 现) | 只追加对照记录(附) | P2 待升级观察项(能力轴) | 接通后出现外传 / 非常规端口实证 · 叠凭据面 · 多面同时静默 ⇒ P1 | 「横向扫描 / 流量体积」两项记**不可判**;零处置 |
| 8 | `toolgap:dns-aggregation-cap` | `coverage:dns-aggregation-cap:100rows-5sample` | **TC-12**(**新立**) | **新档**+卡面挂行 | P2(数据面能力,非攻击) | 已证实漏报 ⇒ 升 P1 立项;接上聚合计数 + 分页 ⇒ 可关单 | 结论一律写「**样本内未见 / 全量不可判**」 |

## 三、编号与落档路径(concrete,供 commander 转述)

### 3.1 新立判例(3 条)

| 判例号 | 路径 | 指纹键 |
| --- | --- | --- |
| **TC-10** | `ccoe-agent/judgements/threat-cases/tc-10-dns-egress-external-mcp-saas.md` | `dns-egress:192.168.88.10:mcp-saas` |
| **TC-11** | `ccoe-agent/judgements/threat-cases/tc-11-ssh-dryrun-execution-face-trichotomy.md` | `ssh:dryrun:nmap-top20` |
| **TC-12** | `ccoe-agent/judgements/threat-cases/tc-12-dns-aggregation-cap-sample-truncation.md` | `coverage:dns-aggregation-cap:100rows-5sample` |

### 3.2 同指纹对照记录(5 条,不新开档)

| 判例号 | 路径 | 本轮追加节 |
| --- | --- | --- |
| TC-08 | `ccoe-agent/judgements/threat-cases/tc-08-host-silent-short-window-slow-response.md` | §九(节号更正为 §六) |
| TC-01 | `ccoe-agent/judgements/threat-cases/tc-01-host-telemetry-gap-owner-trace.md` | §九 |
| TC-04 | `ccoe-agent/judgements/threat-cases/tc-04-engine-autograde-needs-review.md` | §九 |
| TC-03 | `ccoe-agent/judgements/threat-cases/tc-03-cloud-audit-no-records-not-no-action.md` | 附(节号待并表) |
| TC-09 | `ccoe-agent/judgements/threat-cases/tc-09-dataplane-flows-no-output-blind-face.md` | 附(节号待并表) |

### 3.3 索引与卡面同批更新(防分叉)

- 判例库索引:[[ccoe-agent/judgements/threat-cases/README]] —— 同批加 **TC-10 / TC-11 / TC-12** 三行 + 本批映射段。
- 指纹卡:[[ccoe-agent/threat-fingerprints]] **§十二**(增量挂载点) —— 7 行末见 / 状态回写 + 1 新行(`ssh:dryrun:nmap-top20`)+ 1 新行(`coverage:dns-aggregation-cap:…`)+ 规则 25。
- 本页:轮次证据页(代 patrol 页;本窗 threatman 未产页)。

## 四、口径差异入档(归档面的主要价值:**不把归档做成“附议”**)

| # | 派单口径 | 归档面实况 | 处置 |
| --- | --- | --- | --- |
| 1 | 标题写「**7 条** P2」 | 正文实际列 **8 条**(编号 1–8) | **按 8 条全部归档**;差异记此;不猜「哪一条是多的」(正文已逐条编号) |
| 2 | 「均为**新面孔、无先例**」 | **5/8 命中先例**(TC-01 / 03 / 04 / 08 / 09);其中 DNS 自 `T1303Z` 已在案、flows 为第 5 现、cloud 为第 N 现 | 按库口径**只回写不新开**;本页 §二 给出双栏(派单形 vs 规范键)防下轮再错 |
| 3 | 「**四云**原生审计 API 未接」 | 卡面 / 前轮归档只列 **三云**(`ActionTrail` / `CloudAudit` / `CloudTrail`) | 记「API 清单待钉」;不据数量判覆盖面(TC-03 附) |
| 4 | lan-ubuntu「停报约 **38h**」 | 实算 **`37h50m12s`**(末样本 `2026-12-10T09:15:55Z` → `23:06:07Z`) | 同量级、不矛盾;引用按现算(规则 9) |
| 5 | lan-ubuntu「逼近 **2 天 TTL**」 | **TTL 归属面未标**(tailnet key / 台账保留 / 资产核销?) | 记「阈值面待钉」;**不得**据此推「到期即自动结案」(级别只由证据驱动) |
| 6 | DNS 项称「主机名未钉死,候选 lan-mac」 | 卡面 `T2028Z` 已将**源属主钉为 `lan-mac`** | 两口径不矛盾但**三绑定未闭环**(IP ↔ MAC ↔ 主机名);新实体锚 = MAC `d0:11:e5:b4:13:f1` 已入 TC-10 |
| 7 | nmap 项「窗前 9 分钟」 | **绝对时点未给** | 记「相对时点」;**不臆造时刻**(TC-11 边界 5) |

## 五、已派单动作留痕(不代执行、不追单)

| 项 | 派单对象 | 范围 | 本面状态 |
| --- | --- | --- | --- |
| #1 `lan-win` 指标断流 | **sysops**(只读巡检) | 采集链对时 / 缓冲回放 / 主机时钟对时三面 | 已派;**回执未到**;本面零执行 |
| #2 `lan-ubuntu` 停报(逼近 2 天 TTL) | **sysops**(只读巡检) | 恢复三面同向(22/9100 双口 + tailnet `online` + `ops.metrics_host` 补齐) | 已派;**回执未到**;恢复前按**盲窗计** |

> **本面不追单、不升级派单**:两张单均在 sysops 执行面;回执到了由 commander 转补,本面只做**入档回写**。

## 六、验收(后续轮次怎么用本页)

1. **对照顺序**:收到 P2 ⇒ ①将派单键形**规范化为 `类:主体`**(无时间戳 / 无窗次 / 无日期,规则 20)②对照本页 §二 或 [[ccoe-agent/judgements/threat-cases/README]] ③命中 ⇒ **只回写末见 + 状态**,引用判例号;**24h 去重内不新开档**。
2. **新立门槛**:未命中 ⇒ 先查别名形 ⇒ 仍无 ⇒ **报 commander 批后取 TC-13+**(本库**不自行占号**;TC-13 为下一个空号)。
3. **结论措词验收(适用本批五面)**:
   - DNS 项:禁写「已外联 / 已外泄」,只能写「解析面 `rcode=OK`,外联面未证」。
   - `lan-win` 项:禁写「已离线」,只能写「指标停报 + 节点可达,半活形待定形」。
   - `lan-ubuntu` 项:禁写「已关机 / 已结案」,只能写「P1 维持,三形待 KVM 画面定」。
   - flows 项:禁写「无外传 / 无横向」,只能写「面未通 ⇒ 不可判」。
   - DNS 聚合项:带「**样本内 / 全量**」限定词。
4. **必补面清单(下轮跟踪)**:①两张 sysops 单回执 ②DNS 7 天基线 ③`nsm.flows` 行数回传 ④DNS 聚合的截断标志 + 总数 ⑤`exitCode` 是否结构性缺失 ⑥nmap 项绝对时点与发起方。

## 七、边界(本页不做什么)

1. **不代取证**:主机 / 网络 / 云面均归 sysops / operator / threatman;本页只落**规范键、判例号、级别、升级条件、派单痕迹**。
2. **不搬台账计数**:`findings` / `runs` / `state` 面本面不可达;本页出现的 `384` / `57` / `195` / `100` / `5` 均为**派单原文口径的引用**,不作复发率分母。
3. **不占 J 号**:TC 命名空间与仓内 `docs/judgements.md` 的 J 号**不串号**(J-01~J-05 已映射 TC-01~TC-05;J-06 / J-07 已被 dev 面占用)。
4. **不改历史行**:对 5 个既有判例均为**追加对照节**,不改判据 / 边界原文。
5. **零值**:只出键名 / 路径 / 资产标识 / 计数 / 时点。

## 八、关联

- 判例库索引:[[ccoe-agent/judgements/threat-cases/README]](TC-01~**TC-12**)
- 指纹卡(真源):[[ccoe-agent/threat-fingerprints]](**§十二 = 本批**)
- 新立三档:[[ccoe-agent/judgements/threat-cases/tc-10-dns-egress-external-mcp-saas]] · [[ccoe-agent/judgements/threat-cases/tc-11-ssh-dryrun-execution-face-trichotomy]] · [[ccoe-agent/judgements/threat-cases/tc-12-dns-aggregation-cap-sample-truncation]]
- 命中先例:TC-08 / TC-01 / TC-04 / TC-03 / TC-09(§三.2 逐档路径)
- 同主体前序证据页:DNS = [[ccoe-agent/patrol-2026-12-11T1303Z-threatman-p2-observation]] §三.2 + [[ccoe-agent/patrol-2026-12-11T2028Z-threatman-r2-clean-window]] §2.5;`lan-win` = T2028Z §2.3;`lan-ubuntu` = T1904Z / T2028Z
- 上批归档页(同制):[[ccoe-agent/patrol-2026-12-11T2028Z-threatman-r2-clean-window]](第 2 轮)· 第 3 轮(`21:40Z`)与 `T2222Z` 批**无独立 patrol 页**
- 开发记录指针:[[ccoe-agent/devlog]]
