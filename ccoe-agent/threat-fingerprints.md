---
name: threat-fingerprints
title: threatman 指纹判据卡(知识层一行一指纹;逐轮证据回 patrol 页)
status: active
date: 2026-12-11
tags: [index, threat, fingerprint, p2, ccoe-agent]
---

# threatman 指纹判据卡

> **分工(防堆叠)**:`findings.jsonl` 台账 = **逐轮原始发现**(执行面,threatman 自持);本页 = **知识层指纹行** —— 一条指纹一行:一句话判据 + 误判边界 + 关联 + 状态。**本页不复述计数与时间序列**,那些回各轮 patrol 页。
> **加行纪律**:①新指纹才加行;②同指纹复现 = 只改该行 `状态` / `末见`,并回该轮 patrol 页补一段;③**判据变了才动判据列**,并标「补记」——不改历史事实。④加行同批把首见轮次写进「证据页」列,索引不得说谎。
> **零值纪律**:全页只出现**键名**与**路径**,不落任何凭据值、不落长度以外信息。
> **末次更新**:2026-12-11(轮次追查定案批次:①② 判据与状态变更;④⑤ 新行)· 同日修复落批:新增 `defect:cloud-audit-write-actions-classified-as-read`(**closed / fixed**)

## 一、指纹行

| 指纹 | 级 | 一句话判据 | 误判边界 | 首见 | 末见 | 状态 | 证据页 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `coverage:telemetry-host-gap:glkvm` | P2 | **先证期望集,再比差**:期望集是**名单**(可枚举)时才能用差集判缺口;上报数 < **硬编码计数** 不构成缺口证据 | 上报数 < 期望数 只在期望集为真名单时成立;缺口台数/台名**必须用名单差集**得出(计数差会把「编外在上报」误算成「缺台」) | 2026-12-11(16:51–17:07 CST 轮) | 同(定案批次) | **根因已定(期望集错配),修复待 owner 批** | [[ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces]] §一 / §六.1 |
| `coverage:cloud-audit-tail-stale` | P2 | **先问写入者形态**:`tail` 落后只在**存在定时写入者**时指向链路滞后;事件驱动落盘的文件,空档本身是**合法安静** | 「`tail` 落后」≠ 链路坏;「空档」≠ 丢数据。前置判据 = 该文件有没有定时写入者(crontab / timer) | 2026-12-11(同上) | 同(定案批次) | **closed(误报,threatman 已撤回)** | [[ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces]] §一 / §六.1 |
| `ssh:cred-materialized-in-cmdline:registry-basic-auth` | P2 | 审计**命令串里出现凭据键名形**(经 `$(cat …)` 内联拼串) = 凭据已 materialize 到命令行面(`ps`/shell 历史/审计日志三面同时留痕) | 命中**不等于泄露到外部**(需外联/异常目标证据);凭据敏感度定**处置优先级**,不定**事故级别** | 2026-12-11(同上) | 同 | **open**(处置待 owner 批,未执行) | [[ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces]] §一 / §六.1 |
| `audit:sandbox-fs-write-not-merged` | **P1 观察项**(commander 已采纳) | 沙箱副本与主文件的**条目级差集 > 0** ⇒ 审计写入落副本、未回灌主链(盲区比例只能用差集/主链口径算) | **副本存在 ≠ 盲区**(可能完全重叠)⇒ 必须做**条目级差集**;存在性与计数差都不作数 | 2026-12-11(同上) | 同 | **根因已定,修复待 owner 批** | [[ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces]] §六.2 |
| `tool:hunt-analysis-telemetry-schema-mismatch` | P2 | 聚合步读 `row["count"]` 而**落盘字段集无 `count`** ⇒ 读数**恒 0 且非真空 0**(构造性恒盲) | 「恒 0」与「真 0」不可区分 ⇒ 见 0 先查**字段在不在**;需再查该值是否进过判级主链(已查:未采信) | 2026-12-11(同上) | 同 | **修复待 owner 批** | [[ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces]] §六.2 |
| `defect:cloud-audit-write-actions-classified-as-read` | P2 | **读/写分类只认正向枚举**:动作在**只读动作枚举集内**才算 `read`,**不在集内一律按写计**(未知从严);**禁**用「动词前缀白名单」做兜底(前缀兜底 = 漏判入口) | 反向不成立:「不在写名单里 ⇒ 就是读」是错的。新增动作落在枚举外 ⇒ 必须落写桶,**该桶多计是设计,不是误报**;判「分类坏了」= 写语义动作出现在 `read` 桶,不是桶里数字大小 | 2026-12-11(§六 追查批次) | 2026-12-11(修复落地) | **closed / fixed(修复日期 2026-12-11)** | [[ccoe-agent/devlog]] §「2026-12-11 巡检修复沉淀」一 · 判据依据 #71 / #78 / #107 |

## 二、可复用规则(从指纹里提出来的行为约束)

1. **命令行禁拼凭据**(2026-12-11 随本轮归档沉淀):禁 `$(cat <secret-file>)` 内联进 shell 串,**凭据只走 env 通道 / 文件通道**。理由:命令行面同时落到 `ps`、shell 历史、审计日志,**三面都不受产物清理逻辑管辖**。
   - **registry basic auth 正形(2026-12-11 补记)**:取数面走 **env / file 通道**,投递面走 **stdin**(如 `docker login --password-stdin`)或进程内变量扩参 —— **不进 argv 字面、不拼远端 shell 命令串**、不把 `$(cat …)` 内联进 curl/shell 串。依据判例 **#76** `cred/temp_file_is_also_a_value_sink`(值可达面两个:①输出面 ②**临时文件 / 命令行参数 / 远端命令串**)+ #72 + #126 + #85(stdin 通道不转发会静默写 0 字节 ⇒ 改 stdin 必须同时验字节数)。
   - 正形载体:[[ccoe-agent/adr/adr-0004-vault-three-pillars]] 第 5 条(`sops exec-env` = 使用面终裁)· 先例证据包:[[ccoe-agent/research/devops-precedent-benchmark-2026-12-11]] §2(SOPS exec-env 零明文注入 / Vault Agent `env_template`+`exec` / Docker secrets tmpfs)。
   - 同族判例:#72(值不进输出面)· #126(`hc run` 无 `--env`、argv 吃旗标)· 本域 [[ccoe-agent/devlog]] R8(`pier_api_token` 不进 argv / 日志 / 输出面)。
2. **空 ≠ 干净**(遥测面早已定调;本条指纹是它在审计面的复用,但需叠上图 2 的前置):见 [[ccoe-agent/patrol-2026-12-10T0652Z-telemetry-introspect]] §3.1。
3. **差集判据 > 存在性/计数差**(2026-12-11 新增):审「有没有丢」一律做**条目级差集**(副本 vs 主文件、期望名单 vs 实际上报);「文件存在」「行数少了」都不作数。
4. **见 0 先查字段**(2026-12-11 新增):聚合面读数为 0 时,先确认**字段名在落盘 schema 里存在**,再谈异常。
5. **ts 书写**:带 `Z` 的时间戳差整 8h ⇒ 先怀疑 CST 墙钟被加 `Z`,不是时钟漂移 —— [[ccoe-agent/ts-writing-utc-z-card]](三实例合并,含本域文件名样本)。
6. **枚举给白名单,不给黑名单**(2026-12-11 修复落批新增):分类器 / 闸门类判据一律写成**「正面列举合法集 + 集外按最严归类」**,不写「前缀 / 禁名 + 兜底」。理由:黑名单与前缀兜底**必然跟不上新增实体**(#71 静态名单债),而漏判是**静默**的;正向枚举的错法是**多计**,多计在审计面可被发现,漏判不能(#78 口径失真 / #107 断言极性)。

## 三、本页不做什么

1. **不记原始数据**:计数、`tail` 时间戳、日志片段、副本条目数一律回 threatman 台账;本页只在判据里引用「口径」不引用「数值」。
2. **不立 J 号**:判断是否有同指纹判例的责任在本页的检索口径(三组关键词 + 四层范围:本域 `judgements/` → 本域全目录 → 他域 case-ledger → 逐档读);**新开 J 号须 commander 派单 + 回仓内 `ccoe-agent/docs/judgements.md` 正文面走号**,本页不臆造。
3. **不派单、不处置**:本页只记状态与待办流转,执行面归 sysops / custodian / operator / debugman。
4. **不改台账计数口径**:`findings.jsonl` 归 threatman;本页不搬其数、不重算其率。

## 关联

- 证据页(本轮):[[ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces]](§一 首轮判断 / §六 追查定案)
- 修复记录:[[ccoe-agent/devlog]] §「2026-12-11 巡检修复沉淀」(cloud-audit 分类器 closed + registry basic auth 正形 + 两处待核)
- ts 书写判据卡:[[ccoe-agent/ts-writing-utc-z-card]]
- 口径母本:[[ccoe-agent/patrol-2026-12-10T0652Z-telemetry-introspect]] · 开发过程:[[ccoe-agent/devlog]]
- 同族台账:[[herdr-ccoe/tracking/tracking-fleet-drift]] · [[herdr-ccoe/tracking/telemetry-inventory]] · 同族判例账:[[herdr-ccoe/reference/case-ledger]]
