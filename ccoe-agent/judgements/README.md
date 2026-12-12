---
name: judgements-index
title: ccoe-agent 判例索引(vault 落档面;J-06 / J-07 已归档;非 J 号指纹判据另立卡)
status: active
date: 2026-12-10
tags: [judgement, index, ccoe-agent]
---

# ccoe-agent 判例索引

> **编号与正文真源**:仓内 `ccoe-agent/docs/judgements.md`(J-xx)。
> **本页职责**:只做 **vault 落档索引** —— 哪条判例已在 brain.md 有档、档在哪、一句话判据是什么。
> **体例对齐** [[ccoe-agent/adr/README]]:索引行只写「编号 / 文件 / 标题 / 状态 / 一句判据 / 日期」;**判例详情回各档与本仓原文,不在索引页复述**;**不改历史行**(修订走该档自己的「补记 / 沿革」节)。
> **链接形**:表格内用裸 wikilink(不带 `\|` 别名)—— 别名形不会被图谱解析。

| # | 文件 | 标题 | 一句话判据 | 日期 |
| --- | --- | --- | --- | --- |
| J-06 | [[ccoe-agent/judgements/j-06-procd-env-second-call-overwrites]] | procd 的 env 组是「整组覆盖」—— 两次 `procd_set_param env` 只保留最后一次 | 看 `ubus call service list` 的 env 组,不看 init 脚本 | 2026-12-10 |
| J-07 | [[ccoe-agent/judgements/j-07-rustls-trust-anchor-needs-ca]] | rustls 不接受「裸自签 leaf」当 trust anchor —— 证书必须两级 PKI | 用客户端同款 TLS 栈(rustls/webpki)验证书,openssl OK 不作数 | 2026-12-10 |
| J-16 | —(vault 无独立档;真源仓内 `ccoe-agent/docs/judgements.md` L252) | dev 模式 workflow 是进程内纯内存 shim:run 状态不跨进程死存活,重启≠恢复;同族:dev 态无调度时钟,cron 不自火,点火走 dev schedules 路由(404 枚举) | dev 模式 workflow 引擎为进程内 shim(`eve/dist/src/execution/in-process/workflow-shim.js`),run 状态 / step 事件纯内存,进程死 = run 消失、无恢复路径;跨重启恢复语义必须上生产形(持久 world)或外置落盘;**验证「恢复语义」先问形态(dev / production)**;**同族判据(dev 态调度,并档)**:dev 形态无调度时钟(`dev-entry.js` 零 schedule 接线,调度器只在 `create-host-nitro.js` / 部署形),故 dev 下 cron 表达式是装饰、不自火;dev 点火正规路由 = `POST http://127.0.0.1:2000/eve/v1/dev/schedules/<scheduleId>`(未知 id 得 404,报错体即在册名单可枚举),值守轮询用 nohup 分离脚本,不信会话后台任务 | 2026-12-11 |

### 补记 J-16(2026-12-11;只索引,不复述正文)

- **场景锚**:`wf_replay_probe` 探针(sleep 步 + mark 步)sleep 中 kill dev 进程,重启后 `mark-done` **永不落盘**(W11.3 第五门)。
- **真源**:仓内 `ccoe-agent/docs/judgements.md` L252(正文以仓为准,本页只做索引行)。
- **反向指针**:裁定面见 [[ccoe-agent/adr/adr-0013-orchestration-engine-mission-run-workflow]] §〇.1 / §〇.2(仅引用编号 + 标题);**J-17(生产形持久层定性)只在 ADR-0013 §〇.5 占号预留,本页不立行**。
- **同族补录(2026-12-11,仓内同条目已补、owner 已采纳;与 J-16 并档)**:dev 态调度时钟缺失 → cron 不自火 → 点火走 dev schedules 路由(404 报错体 = 在册名单);主题与上表 J-16 行同一「dev 形态非生产形态」判据族,故**不另立行、不另建档**;**J-17 号不占**(留给 W19.1 生产形持久层定性)。细节以仓内同条目为准。

## 未在 vault 单独落档的编号(不造假行)

- **J-01 / J-02**:仅仓内 `docs/judgements.md`;vault 面**无档、也无引用面**(curator 本面无仓访问,内容未取)。
- **J-03**:仓内原文是真源;vault 面已有**落地引用**而非独立档 —— [[ccoe-agent/adr/adr-0012-openwrt-host-onboarding]] §四 三坑(procd env 单参数形 / 自签必 v3+SAN / BusyBox 无 `install`)+ [[ccoe-agent/devlog]] O5 三条判例溯源。故**不另建独立档**:单一真源不分叉,ADR 已承载的就只留指针。
- **J-16**:vault 面**无独立档**(只有上表索引行 + 补记,2026-12-11 补;同日同族补录亦并入该行,未另立行);正文真源仓内 L252。不另建 vault 档 —— 判例正文单真源在仓内。
- **J-04 及以后的编号(J-16 除外)**:本面在 vault 全局检索**未见引用**(三组关键词已换);是否存在由仓内 `docs/judgements.md` 定,**本面不补号、不臆造**。需要时由 commander 派单补档。

## 维护口径

1. **加档同批加行**:新增 J-xx 落 vault 时**同批**在本表补一行 —— 索引不得说谎(加档不加行 = 索引失真)。
2. **索引不复述**:判例正文只在各档里;索引页出现第二条正文 = 分叉风险。
3. **判例 vs ADR 分工**:ADR = 裁定/架构(为什么这么建);判例 = 一次事故的**形状 + 判据**(下次怎么一秒认出)。两者**互链不互抄**。
4. **不重复建档的判据**:若某判例的结论**已被现有档/ADR 完整承载**,只补指针不新建文件;#J-06 与 J-03 即此关系(同源,新层是「两次调用整组覆盖」+ ubus 判据面,故单独立档并联到 J-03)。
5. **时点纪律**:新档写 `date`;内容变更走该档内「补记」段,不回改历史行。
6. **非 J 号判据面不进本表**:巡检类「指纹判据」(无 J 号、不属仓内正文编号链)另立卡维护 —— 见 [[ccoe-agent/threat-fingerprints]];本表**不加非 J 行**,防与编号真源分叉。
7. **同族补录并档不并号**:同一「形态判据族」的新证据(如 dev 调度时钟缺失)并进原行 + 补记,**不新占 J 号**;号只由仓内 `docs/judgements.md` 的条目边界决定。

## 关联

- ADR 索引(同目录体例母本):[[ccoe-agent/adr/README]]
- J-03 落地面:[[ccoe-agent/adr/adr-0012-openwrt-host-onboarding]](§四 四段坑表 / §八 实测·推断分栏)
- J-16 引用面:[[ccoe-agent/adr/adr-0013-orchestration-engine-mission-run-workflow]](§〇.1 定性引用 / §〇.5 J-17 号预留)
- 非 J 号指纹判据(巡检面,同族):[[ccoe-agent/threat-fingerprints]]
- 他域判例账(不属本索引,只作同族指针):[[herdr-ccoe/reference/case-ledger]]
- 开发过程:[[ccoe-agent/devlog]](O5 节三条判例溯源)

## 威胁判例库(vault 面,独立命名空间 `TC-`;**不占 J 号**)

> **本节为何存在(2026-12-11 归档批新增)**:威胁巡检制(第 1 轮 `19:04Z`–`19:19Z`)首批要立「判例 J-01~J-05」,但 **J-01 / J-02 / J-03 已被仓内 `docs/judgements.md` 占号**(本节上方「未在 vault 单独落档」已记),J-06 / J-07 已落本目录,J-16 已占、J-17 号码记载不一致。若照派单直接用 J-01~J-05,**索引会出现两份不同的 J-01** ⇒ 按本页维护口径 2(索引不复述)、口径 7(并档不并号)与「单一真源」纪律,**改落 `TC-`(Threat Case)命名空间**。

**派单号 ↔ 档案号**:`J-01`→**TC-01** · `J-02`→**TC-02** · `J-03`→**TC-03** · `J-04`→**TC-04** · `J-05`→**TC-05**。

**追加(2026-12-11 W13.1 归因翻案批)**:派单「**判例 A**」→ **TC-06** · 「**判例 B**」→ **TC-07**;两者**不占 J 号**(`J-06` / `J-07` 已由本目录 dev 面判例占用,同口径 7)。

**边界(本节不破本页口径)**:

1. **不进上方 J 号表** —— 威胁判例无 J 号,属「非 J 号判据面」,按本页维护口径 6 另立卡/库维护。
2. **不向仓内写号** —— 本库只做 vault 面落档;**若要正式占 J 号,须 commander 派单 + 回仓内 `docs/judgements.md` 正文面走号 + owner 批**,本面不臆造。
3. **J-04 / J-05 仍归仓内定** —— 本库立 TC-04 / TC-05 **不代表**仓内 J-04 / J-05 不存在或已释放;两者**互不推定**。
4. **与指纹卡同步维护** —— 判例正文在 TC 库,指纹行状态在 [[ccoe-agent/threat-fingerprints]];每轮归档批两手同改。

**落地**:

| 面 | 位置 |
| --- | --- |
| 威胁判例库索引(对照表 + 24h 去重对照流程) | [[ccoe-agent/judgements/threat-cases/README]] |
| 判例正文 TC-01~TC-07 | `ccoe-agent/judgements/threat-cases/tc-01..tc-07`(TC-06 / TC-07 于 2026-12-11 W13.1 归因翻案批新增) |
| 首轮证据页 | [[ccoe-agent/patrol-2026-12-11T1904Z-threatman-r1-tri-source]] |

**一句话检索法**:后续巡检要「对照先例」时,搜**指纹键词干**(如 `ssh-audit-tail-stale` / `autograde` / `netdiag-wrt` / `destructive-credkeys` / `test-writes-real-ledger`)→ 命中 TC 表或指纹卡 → 再 `find_related` 扩层;**不要在 J 号链里找威胁判例**。

## 威胁判例库追加(2026-12-11 威胁巡检制第 3 轮 `21:40Z` 归档批)

> 本节延续上方「威胁判例库」段,**不改上方 J 号表、不改历史行**。

- **新增两档**:**TC-08**(半活形停报:短窗停报 + 慢响应旁证)· **TC-09**(出站数据面零行 = 盲面)。两者**均不占 J 号**。
- **落档方式(本批首次成形的体例)**:两档均为「**卡行已有、判例正文未有**」⇒ **只补判例正文**:[[ccoe-agent/judgements/threat-cases/tc-08-host-silent-short-window-slow-response]] · [[ccoe-agent/judgements/threat-cases/tc-09-dataplane-flows-no-output-blind-face]];**不新开指纹行、不新增事件计数**，指纹行仍在 [[ccoe-agent/threat-fingerprints]](`defect:chdb-host-stale:lan-win` / `tooling:nsm-flows:no-output`)。
- **只追加对照(不新立)三档**:TC-01(派单 P2-2，同指纹命中)· TC-04(派单「引擎改进项」，第 3 实例)· TC-06(派单 P2-4，同事件簇第 6 现);三档各有一个「§八 本轮对照记录」段。
- **不新占 J 号的理由不变**:`J-01`~`J-03` 仓内占号、`J-06` / `J-07` 本目录占号、`J-16` 已占、`J-17` 号位记载不一致(ADR-0013 §〇.5 预留 vs §〇.6 取消)⇒ 威胁判例一律走 `TC-` 命名空间;**若日后要为威胁判例正式占 J 号，新号从 `J-18` 起且待 owner 钉**。
- **属于本页口径 1(加档同批加行)的执行面**:威胁判例的行加在 **TC 库对照表**([[ccoe-agent/judgements/threat-cases/README]])，**不进上方 J 号表**(口径 6:非 J 号判据面不进本表)。


## 威胁判例库追加(2026-12-12 威胁巡检轮归档批;窗 `03:05:39Z`–`03:20:39Z`)

> 本节延续上方两段,**不改 J 号表、不改历史行**;只记号位口径的又一次派单张力。

- **派单口径 vs 本页口径(又一次)**:本轮派单要求新判例「**接 J-01+ 既有序列编号**」⇒ 本页口径不变:**不接 J 号**。理由同上方两段:`J-01`~`J-05` 已映射 `TC-01`~`TC-05`;`J-06` / `J-07` 本目录占号(+ `J-08` 已落);`J-16` 已占、`J-17` 号位记载不一致;本库**不向仓内 `docs/judgements.md` 写号**(须 commander 派单 + owner 批)。
- **本批落档**:**TC-15**(十六进制 / 随机子域「DGA 形态」误报的归因排除法)→ [[ccoe-agent/judgements/threat-cases/tc-15-dns-hex-subdomain-dga-attribution-exclusion]];**不新开指纹行**(挂既有行 `dns:high-entropy-label:baseline-pending` 的状态列 `attributed-benign`)。
- **号位现状**:已占至 **TC-15** ⇒ **下一空号 `TC-16`**;若日后要为威胁判例正式占 J 号,新号仍**从 `J-18` 起且待 owner 钉**(同上方段)。
- **检索提醒**:搜「判例」时**先分别看待两套链** —— J 链(仓内正文真源)→ 本页上方表;**TC 链**(威胁巡检面)→ [[ccoe-agent/judgements/threat-cases/README]]。两套**互不推定**(同上方边界 3)。


## 威胁判例库追加(2026-12-12 根裁定回执批;**只修号位,不改 J 号表**)

> 本节延续上方各段,**不改 J 号表、不改历史行**;只把号位口径拉回真实。

- **本批落档**:**TC-16**(停报归因必须实测可达性 —— 历史 inventory 回执不得作「主机在线」旁证)→ [[ccoe-agent/judgements/threat-cases/tc-16-hoststop-attribution-require-live-reachability]];**不新开指纹行**(挂具 §21.6.2 候选规则 30 + 假 `ok` 系列)。
- **号位现状(本节为准)**:**已占至 `TC-16` ⇒ 下一空号 `TC-17`**(上方「下一空号 `TC-16`」行自此作废,不再引用);J 号口径不变:若日后要正式占 J 号,新号仍**从 `J-18` 起且待 owner 钉**。
- **检索提醒不变**:J 链(仓内正文真源)与 TC 链(威胁巡检面)**互不推定**。


## 威胁判例库追加(2026-12-12 窗归档批;只修号位,不改 J 号表)

> 本节延续上方各段,**不改 J 号表、不改历史行**;只把号位口径拉回真实。

- **本批落档**:**TC-17**(「删痕遗留脚本指向未在册网段空转」= 只读归因、不处置不升级;终止属变更须 owner)→ [[ccoe-agent/judgements/threat-cases/tc-17-leftover-job-idle-probe-readonly-attribution]];**同批新开指纹行**(卡面 **§31.3 / #36** `stale-job:lan-pve:nacos-race-leftover`)。
- **同批不立档两条**:①`egress:wrt:tc-hk-xray-2053`(wrt sing-box 网关级出站 → `tc-hk` xray `2053` **在册资产**)⇒ **归因销项条目**;②`host:lan-ubuntu:telemetry-stop-1d`(派单形 `host-dark:…`)⇒ **既有行别名归位**。两者**不占号、不新增事件计数**。
- **号位现状(本节为准)**:**已占至 `TC-17` ⇒ 下一空号 `TC-18`**(上方「下一空号 `TC-17`」行自此作废,不再引用);J 号口径不变:若日后要正式占 J 号,新号仍**从 `J-18` 起且待 owner 钉**。
- **落档面**:卡面回写 = [[ccoe-agent/threat-fingerprints]] **§三十一**;TC 库索引 = [[ccoe-agent/judgements/threat-cases/README]] **§十六**。
- **检索提醒不变**:J 链(仓内正文真源)与 TC 链(威胁巡检面)**互不推定**。


## 威胁判例库追加(2026-12-13 `01:15`–`01:35` CST 轮归档批;窗 `2026-12-12T17:15Z`–`17:35Z`;**只修号位,不改 J 号表**)

> 本节延续上方各段,**不改 J 号表、不改历史行**;记 J 号口径的第九次派单张力与本次落档面。

- **派单口径 vs 本页口径(第九次)**:本轮派单要求「在**先例/判例 J 系列所在笔记**追加一条新判例、**编号顺延 J 系列**」⇒ **本页 J 号表不动、不接 J 号**。理由同上方各段:`J-01`~`J-05` 已映射 `TC-01`~`TC-05`;`J-06` / `J-07` / `J-08` 由本目录 dev 面判例占用;`J-16` 已占、`J-17` 号位记载不一致(ADR-0013 §〇.5 预留 vs §〇.6 取消);**本页不向仓内 `docs/judgements.md` 写号**(须 commander 派单 + owner 批)。若日后要为威胁判例正式占 J 号,**新号从 `J-18` 起且待 owner 钉**。
- **本批落档**:**TC-19**(「聚合虚警先验窗口边界」—— `hunt_analysis` 聚合未按 `windowMinutes` 过滤导致 P1「深夜已执行且失败命令 152 条」误报;规则 = **尾条时间戳 vs 窗口起点定窗,过不了即驳回 P 级且修复前不得作判级主链**)→ [[ccoe-agent/judgements/threat-cases/tc-19-aggregation-false-window-boundary-first]]。
- **号位现状(本节为准)**:**已占至 `TC-19` ⇒ 下一空号 `TC-20`**;J 号口径不变(正式占号从 `J-18` 起、待 owner 钉)。
- **同批 P2 观察 4 条**(主机停报盲区 / 深夜 LLM·MCP SaaS 外联 / `43.161.248.154:2053` 已销项复核 / 工具面口径缺陷)**均不新开行、不新增事件计数**;落档面 = [[ccoe-agent/judgements/threat-cases/README]] **§十八**。
- **检索提醒不变**:J 链(仓内正文真源)→ 本页上方表;**TC 链**(威胁巡检面)→ [[ccoe-agent/judgements/threat-cases/README]];两套**互不推定**。
