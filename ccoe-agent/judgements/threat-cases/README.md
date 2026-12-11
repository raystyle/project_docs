---
name: threat-case-index
title: 威胁判例库索引(TC 命名空间;供后续巡检按指纹对照先例)
status: active
date: 2026-12-11
tags: [judgement, index, threat-case, fingerprint, threat, ccoe-agent]
---

# 威胁判例库索引(TC-01+)

> **本库是什么**:威胁巡检的**判例面** —— 一条判例 = 一个「可零秒认出的指纹形状」+ 判级理由 + 升级条件。后续每轮收到 P2 发现,**先来本表对照指纹**,同指纹则只回写末见 / 状态(不新开),否则再新立。
> **为什么不用 J-01~J-05(重要)**:仓内 `ccoe-agent/docs/judgements.md` 的 **J-01 / J-02 / J-03 已占号**(procd env / 自签 TLS / openwrt 三坑族),J-06 / J-07 已在 vault 落档,J-16 已占、J-17 号码记载不一致待 owner 钉。**若把威胁判例也叫 J-01~J-05,索引会与编号真源直接冲突**(两份不同的 J-01) ⇒ 本库用 **`TC-`(Threat Case)** 命名空间,**不与仓内 J 号串号**;派单号映射见下表。
> **派单号 ↔ 档案号映射**:派单 `J-01` → **TC-01** · `J-02` → **TC-02** · `J-03` → **TC-03** · `J-04` → **TC-04** · `J-05` → **TC-05**。回单 / 台账引用派单号时可以写「J-0x(=TC-0x)」,**但卡面与本库正文一律用 TC**。
> **追加映射(2026-12-11 W13.1 归因翻案批)**:派单「**判例 A**」→ **TC-06** · 「**判例 B**」→ **TC-07**。**两者均不占 J 号** —— `J-06` / `J-07` 已由 dev 面判例占用([[ccoe-agent/judgements/README]]),本库按口径 3 只做 vault 面落档。
> **追加(2026-12-11 第 3 轮 `21:40Z` 归档批)**:本批**无派单 J 号** ⇒ 接 **TC-08**(派单 P2-1 半活形停报)· **TC-09**(派单 P2-3 数据面零行);同批对 **TC-01(P2-2)/ TC-04(引擎项)/ TC-06(P2-4)** 只做「对照记录」追加,**不新开档、不新增事件计数**。
> **与判据卡分工**:[[ccoe-agent/threat-fingerprints]] = **指纹行**(一行一指纹,含状态与末见);本库 = **判例正文**(一次事故的形状 + 判据 + 升级条件)。**互链不互抄**:本库不记计数与时间序列,卡面不重复正文。
> **零值纪律**:全库只出**键名 / 路径 / 资产标识 / 计数**,不落任何凭据值。

## 一、判例对照表(后续轮次按此表对照指纹)

| # | 指纹键(唯一真键) | 一句话判据 | 级 | 升级条件(要点) | 首见 | 档 |
| --- | --- | --- | --- | --- | --- | --- |
| **TC-01**(派单 J-01) | `host:lan-ubuntu:telemetry-stop-1d`(既有卡行) | 主机级遥测缺失**先找属主排障痕迹**;有痕迹只抑制攻击定性、**不撤销既有级别**;未恢复前**按盲窗计** | **派单面 P2 观察** / **卡面 P1 维持**(两面并记) | 痕迹之外出现出站/横向/凭据面证据 ⇒ 升事件面;恢复只认 `ops.metrics_host` 补齐 | 2026-12-11 第 1 轮 | [[ccoe-agent/judgements/threat-cases/tc-01-host-telemetry-gap-owner-trace]] |
| **TC-02**(派单 J-02) | `coverage:ssh-audit-tail-stale`(**本库首立**) | 审计 JSONL **尾条对时**:尾条落后于窗末墙钟 ⇒ 盲窗,**只能写「无记录」不得写「无异常」** | P2(数据面能力) | 尾条跟上但窗内有调用仍零落账(真盲窗)→ 派 debugman;盲窗期叠外部迹证 → P1 | 2026-12-11 第 1 轮 | [[ccoe-agent/judgements/threat-cases/tc-02-audit-tail-stale-means-blind-window]] |
| **TC-03**(派单 J-03) | `cloud:native-audit-not-wired`(既有卡行,别名 `cov-cloud-local-only`) | 云面**无落地记录 ≠ 云上无动作**;原生审计 API 未接入时只能写「无落地记录」 | P2(待升级观察项) | owner 批接线;accesskey / 安全组 / 根账号登录在未接线面 ⇒ 不可判 | 2026-12-11 第 1 轮(同卡行首见更早) | [[ccoe-agent/judgements/threat-cases/tc-03-cloud-audit-no-records-not-no-action]] |
| **TC-04**(派单 J-04) | `policy:autograde-needs-review`(**本库首立**) | **引擎自动判级先过两校**:①聚合范围是否定窗 ②失败是否护栏拒绝类;任一命中 ⇒ 不采纳、人工压 P2 | P2 | 护栏拒绝转绕过/提权成功、非内部 agent 源、叠凭据面 ⇒ P1 | 2026-12-11 第 1 轮 | [[ccoe-agent/judgements/threat-cases/tc-04-engine-autograde-needs-review]] |
| **TC-05**(派单 J-05) | `maint:netdiag-wrt`(**本库首立**) | 诊断类 `destructive` 命令先看**三无**(无外联 / 无写入 / 无凭据读取)+ 同线索 ⇒ P2 留观;审批档位另轴分管 | P2 | 目标外扩 / 伴随写动作 / 叠凭据面 ⇒ **硬升 P1** | 2026-12-11 第 1 轮(事件窗 `17:22Z`–`18:13Z`) | [[ccoe-agent/judgements/threat-cases/tc-05-wrt-netdiag-destructive-auto-approval]] |
| **TC-06**(派单=判例 A) | `attrib:ssh-audit-destructive-credkeys`(**本库首立**) | 「`destructive` + `approval=auto` + 凭据键名」形态**先查作业锚**:①dev 日志**同窗 `git commit` / mission** ②in-process 目录**创建时间**对拍 ③sshd 认证数(须先判**传输形态**:`ssh-pool` 复用下**认证数 ≠ 命令数**)④**才**问属主 | P2(归因方法论面,非事件) | 作业锚找不到 / 时间或内容对不上 · argv 或输出面出凭据值 · 目标超出自家仓 ⇒ 升 P1 转取证;凡以「认证数≠命令数」下的结论必须补传输形态证据 | 2026-12-11(事件窗 `14:12:13Z`–`14:14:35Z`;归档批 `21:26Z`) | [[ccoe-agent/judgements/threat-cases/tc-06-destructive-credkeys-attribution-order]] |
| **TC-07**(派单=判例 B) | `defect:ssh-audit-test-writes-real-ledger`(既有卡行,本条**判例正文首立**) | **测试不许写真实账**:账里混入非产线 `profile`(`test-host` / `t2`)行 ⇒ 行数与增量失效,只认**尾条对时**;修法在**写入侧**(`mkdtemp` + `chdir` + `realpathSync`),不在判据侧 | P2(工程缺陷轴,非攻击) | 为适配脏账而改判据 / 放阈 · 存量假行删除未批即执行(**数据红线**)⇒ 不得动 | 2026-12-11(T1622Z 轮卡行首立) | [[ccoe-agent/judgements/threat-cases/tc-07-audit-test-writes-real-ledger]] |
| **TC-08**(派单=第 3 轮 P2-1) | `defect:chdb-host-stale:lan-win`(既有卡行,本条**判例正文首立**;别名 `host-silent:lan-win` · 派单形 `host-silent:lan-win:<ts>`) | **短窗停报 + 慢响应旁证 = 半活形**:先分三面(主机在跑 / 采集链在写 / agent 进程活),**慢响应只证①,不证②③**;不写「主机离线」也不写「已恢复」 | P2 观察项(缺面记账) | 停报跨 `24h` 且多面同向(⇒ 并入 TC-01)· 叠出站/横向/凭据面 · `KNOWN_HOSTS` 缺口集 ≥3 台 | 2026-12-11(T2028Z 轮卡行首见 / 第 3 轮立判例) | [[ccoe-agent/judgements/threat-cases/tc-08-host-silent-short-window-slow-response]] |
| **TC-09**(派单=第 3 轮 P2-3) | `tooling:nsm-flows:no-output`(既有卡行,本条**判例正文首立**;别名 `dataplane:nsm.flows:no-output` · `cov-flows-empty:window`) | **出站数据面零行 = 盲面,不是「无外传」**:三项检查(数据外传 / 非常规端口 / 异常外连)记「不可判」;三层判别 = 库表有无行 → 返回 schema 有无键 → 源声明名 | P2 待升级观察项(能力轴) | 接通后出现外传/非常规端口实证 · 叠凭据面 · 多面同时静默 ⇒ P1;长期不接则标「结构性盲区」 | 2026-12-11(19:09 CST 轮卡行首见 / 第 4 现时立判例) | [[ccoe-agent/judgements/threat-cases/tc-09-dataplane-flows-no-output-blind-face]] |

## 二、对照流程(第 2 轮起必走)

1. **取指纹** —— 新 P2 发现先写成**规范键 `类:主体`**(无时间戳 / 无窗次 / 无日期,判据卡规则 20)。
2. **对照本表** —— 命中已有行的 **指纹键或别名** ⇒ **同指纹**:只回写卡面 `末见` / 状态列,给派单一条「同先例」引用;**24h 去重内不新开档、不新增事件计数**。
3. **未命中** ⇒ 先查卡面是否已有同实质但不同键形(别名纪律,规则 14 补②);仍无 ⇒ 报 commander 批后新立 **TC-08+**(取下一个空号)。
4. **升级 / 降级** —— 只能由**新增证据**驱动(规则 11 反向不适用);缺面只记未判,不改级别。升级回写该 TC 档的「补记」段 + 卡面状态列。

**一句话检索法**:`brainmd_search_notes` 搜**指纹键词干**(如 `ssh-audit-tail-stale` / `autograde` / `netdiag-wrt` / `destructive-credkeys` / `test-writes-real-ledger` / `host-silent` / `nsm-flows`)→ 命中本表或卡面 → 再 `find_related` 扩层。

## 三、维护口径

1. **加档同批加行**:新 TC 落 vault 时本表同批补行(索引不得说谎)。
2. **同族并档不并号**:同一「形态判据族」的新证据并进原 TC 档的补记,**不新占号**(同 [[ccoe-agent/judgements/README]] 规则 7)。
3. **不并 J 号**:本库**不向**仓内 `docs/judgements.md` 写号;**若要正式占 J 号,须 commander 派单走仓内正文面 + owner 批**,本库只做 vault 面落档。
4. **与指纹卡同步**:每轮归档批同时握两手 —— 卡面加/回写行(状态 + 末见)、本库加/补档(判据 + 升级条件);两侧同一指纹键。
5. **不改历史行**:正文变更走「补记」段;判据变了才动「一句话判据」并标「补记」。
6. **「卡行已有、判例正文未有」也算未命中**:卡行管**状态 / 末见**,判例正文管**判据 / 升级条件**;后者缺失时可补立正文(TC-07 / TC-08 / TC-09 三个先例:均为**只补正文,不新开卡行、不新增事件计数**)。

## 四、当前缺口(待补,记账)

- TC-01 / TC-03 的指纹行在卡面**已有更早首见**(非本轮新立)⇒ 引用「首见」时按卡面,不按本库立档日。
- 本库目前**只覆盖威胁巡检三路**;凭据面 / 入侵取证面后续另派。
- **TC-06 / TC-07 的两个口径缺口**:①TC-06 是**方法论判例**,不挂事件计数,与卡行 `credread:*` / `policy:destructive-auto-approval` 是「方法 / 事件」关系(禁互相当事件重数);②TC-07 的卡行**早已存在**,本条只补判例正文 + 提交态(`c3cd7ba`),不另开指纹行。
- **TC-08 / TC-09(第 3 轮新增)的两个口径缺口**:①TC-08 与 TC-01 是**同族不同形**(半活形 / 整机不可达形),**禁互相继承级别**;②TC-09 是「缺面三兄弟」的**第三条腿**(TC-02 时间轴盲窗 · TC-03 面未接 · TC-09 出口交付断),修一层**不能**抵另一层。
- **待 commander / owner 批面**(非判例,卡面 §九 / §十 记账):`policy:destructive-auto-approval` **是否收紧 `auto`(open · 待 owner 决策)** · 遥测归因腿静默 · 存量 **492 条**假档案删除 · `nsm.flows` 出口接线 · `hunt_analysis` day-scope **窗口切分**。
- **TC-06 §八 记的路径表述不一致**(`/home/ray/srv/vuln-db/.env` vs `/home/ray/repos/vuln-db-server/**/.env`)⇒ **待钉**,结论不依赖该字串。

## 关联

- 指纹判据卡(真源):[[ccoe-agent/threat-fingerprints]](§七 = 威胁巡检制第 1 轮归档批;**§八 = 第 2 轮**;**§九 = W13.1 归因翻案批**:规则 24 + TC-06 / TC-07 指针;**§十 = 第 3 轮 `21:40Z` 批**:TC-08 / TC-09 指针 + 行回写)
- 轮次证据页(首轮):[[ccoe-agent/patrol-2026-12-11T1904Z-threatman-r1-tri-source]]
- 轮次证据页(第 2 轮):[[ccoe-agent/patrol-2026-12-11T2028Z-threatman-r2-clean-window]]
- 第 3 轮(`21:40Z` 档):**无独立 patrol 页** ⇒ 证据面以上游回执为准,本批只做**转记与判据沉淀**,不代取证、不重算台账计数
- 判例索引(dev 面 J 号):[[ccoe-agent/judgements/README]](**J 号真源在仓内,本库不串号**)
- 同族卡页(TC-02 / TC-07 继承其先验):[[ccoe-agent/case-ssh-audit-face-stall-probe-unwired-2026-12-11]]
- **TC-06 / TC-07 的事实来源**:W13.1 归因翻案批派单(commander 亲验五岗交叉 + 宿主日志对拍回执);**该事件**无独立 patrol 页
- **TC-08 / TC-09 的事实来源**:第 3 轮 `21:40Z` 档派单回执;**本批未新增上机取证、未新增台账读数**
