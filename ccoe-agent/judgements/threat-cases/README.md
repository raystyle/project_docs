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

## 五、2026-12-11T2306Z 归档批(威胁巡检 R1 收口 `23:06:07Z` / 归档 `23:07Z`–`23:09Z`)—— **3 新立 + 5 对照**

> **本节为增量挂载点**(同卡面 §四~§十二 约定):新档 / 映射 / 缺口先挂本节,**即时生效**;待下一批整理时并入 §一 对照表。**不重排历史行、不改历史事实**。
> **本批性质**:commander 派单的 threatman R1 P2 归档工单(8 条,标题写 7 条)。派单口径称「均为新面孔、无先例」⇒ **本面按去重真源重校**,实况 = **5 命中 / 3 新立**。

### 5.1 新增判例(3 条,同批已入 §一 等效表)

| # | 指纹键(唯一真键) | 一句话判据 | 级 | 升级条件(要点) | 首见 | 档 |
| --- | --- | --- | --- | --- | --- | --- |
| **TC-10** | `dns-egress:192.168.88.10:mcp-saas`(卡行 **T1303Z** 首见;本档 = **补正文**) | 解析成功只证**行为面**;三题分答(属主 / 在册 / 外联) | P2 观察项 | **同指纹 ≥3 次/小时** · **flows 非标端口 / 异常体积** · 出现 egress 实连证据 | 2026-12-11 T1303Z(正文 `2306Z` 批) | [[ccoe-agent/judgements/threat-cases/tc-10-dns-egress-external-mcp-saas]] |
| **TC-11** | `ssh:dryrun:nmap-top20`(**本库 / 卡面均首立**) | 执行面先分**三态**(`executed:false` / `true` 无 `exitCode` / `true` 有 `exitCode`);未执行形**只作台账基线**,不构成事件也不构成清白 | **非事件**· P2 基线 | 转 `executed:true` 且目标出网段 · 目标外扩 / 扇出 · 叠凭据面 | 2026-12-11(事件窗前 ~9min) | [[ccoe-agent/judgements/threat-cases/tc-11-ssh-dryrun-execution-face-trichotomy]] |
| **TC-12** | `coverage:dns-aggregation-cap:100rows-5sample`(**本库 / 卡面均首立**) | 采样上限 = 判定**作用域边界**;截断下的「无命中」只能记**不可判** | P2(数据面能力) | 已证实漏报 ⇒ P1 立项;接上**聚合计数 + 分页** ⇒ 可关单 | 2026-12-11(`2306Z` 批) | [[ccoe-agent/judgements/threat-cases/tc-12-dns-aggregation-cap-sample-truncation]] |

### 5.2 同指纹命中(5 条,只追加对照节;不新开档、不新增事件计数)

| 指纹 / 判例 | 本轮派单键形 | 对照节 |
| --- | --- | --- |
| `defect:chdb-host-stale:lan-win` / **TC-08** | `host-stop-report:lan-win` | TC-08 §九(节号更正为 §六) |
| `host:lan-ubuntu:telemetry-stop-1d` / **TC-01** | `host-stop-report:lan-ubuntu` | TC-01 §九 |
| `policy:autograde-needs-review` / **TC-04** | `ssh-guard:shell-control-char-reject` | TC-04 §九 |
| `cloud:native-audit-not-wired` / **TC-03** | `toolgap:cloud-native-audit-api` | TC-03 附 |
| `tooling:nsm-flows:no-output` / **TC-09** | `toolgap:nsm-flows-not-surface` | TC-09 附 |

### 5.3 别名归位(规则 20 即生效;不新增事件计数)

| 规范键 | 本批派单键形 | 归位依据 |
| --- | --- | --- |
| `host:lan-ubuntu:telemetry-stop-1d` | `host-stop-report:lan-ubuntu` | 卡行已有 `host-stopreport:lan-ubuntu`(仅连字符位差);同末样本 `2026-12-10T09:15:55Z` |
| `defect:chdb-host-stale:lan-win` | `host-stop-report:lan-win` | 同主体 `lan-win`;同尾样本 `19:29:01Z` |
| `dns-egress:192.168.88.10:mcp-saas` | `dns-newface:mcp-vendor-endpoints:192.168.88.10` | 类段写**外观**(`newface`)+ 主体嵌 IP ⇒ 规范类段 = 性质 `dns-egress` |
| `ssh:dryrun:nmap-top20` | `ssh-dryrun:nmap-top20:192.168.88.10` | 目标不入键(由目标字段承载);命令名保留作主体 |
| `coverage:dns-aggregation-cap:100rows-5sample` | `toolgap:dns-aggregation-cap` | 类段写**外观**(工具缺口)⇒ 规范类段 = `coverage`(覆盖能力) |
| `policy:autograde-needs-review` | `ssh-guard:shell-control-char-reject` | 题面不同但**判据同一条**(护栏拒结类失败不升 P1)⇒ 入原行,禁双记 |
| `cloud:native-audit-not-wired` | `toolgap:cloud-native-audit-api` | 同面(云原生审计未接线) |
| `tooling:nsm-flows:no-output` | `toolgap:nsm-flows-not-surface` | 同面(出口未交付);与 TC-12(**有输出但截断**)**禁互代** |

### 5.4 本批待钉 / 待批(本面零执行)

| # | 项 | 现状 | 归属 |
| --- | --- | --- | --- |
| 1 | **云原生审计 API 名单**:派单称「**四云**」,卡面只列三云 | **待钉**(不据数量判覆盖面) | threatman / operator |
| 2 | **lan-ubuntu「2 天 TTL」归属面**(tailnet key / 台账 / 资产核销) | **待钉**(禁因计时器结案) | owner |
| 3 | **`lan-mac` IP ↔ MAC ↔ 主机名三绑定** | **未闭环**(新实体锚 MAC `d0:11:e5:b4:13:f1` 已入) | sysops 只读 |
| 4 | **DNS 聚合输出面**:截断标志 / 总数 / 样本规则 | **待补** | operator / debugman |
| 5 | **两张 sysops 只读巡检单回执**(`lan-win` / `lan-ubuntu`) | **待回执** | sysops |

### 5.5 下一空号

**`TC-13`**(本批已占至 TC-12;新立仍须 commander 派单,本库不自行占号)。

## 六、判例 TC-13 归档批(2026-12-12 威胁巡检轮 commander 复核;归档时点 `2026-12-12T00:38Z` / CST `08:38`)—— **1 新立 + 1 附带判据候选 + 1 同指纹对照**

> **本节为增量挂载点**(同 §五 约定):新档 / 映射 / 缺口先挂本节,**即时生效**;待下一批整理时并入 §一 对照表。**不重排历史行、不改历史事实**。
> **本批性质**:commander 复核两项误报的归档①审计 `ts` 时区口径误读 → 深夜写误报 P1(→ **新立 TC-13**)②`lan-win` / `lan-ubuntu` 停报 = 主机离线(→ **同指纹存 TC-08,不新开**)。
> **号位**:§5.5 记「下一空号 `TC-13`」⇒ **本批占用**;**下一空号改为 `TC-14`**(§5.5 原文不改,号位以本节为准,同 §9.7 覆盖法)。
> **零值纪律**:只出**键名 / 路径 / 资产标识 / 计数 / 时点 / 判例号**。

### 6.1 新增判例(1 条,等效入 §一 对照表)

| # | 指纹键(唯一真键) | 一句话判据 | 级 | 升级条件(要点) | 首见 | 档 |
| --- | --- | --- | --- | --- | --- | --- |
| **TC-13** | `misjudge:audit-ts-utc-as-cst`(**本库首立**;新类段 `misjudge:`) | 审计 JSONL 的 `ts` **一律 UTC(`Z`)**;判「深夜(CST `00:00`–`07:59`)」前**必须先 +8**;**报头窗口时间一律写 CST**;「深夜 + 高危写」类 P1 定性前**先对拍 mission 图工序留痕**(ADR-0013 = 变更单真源) | **P1 误报 → 撤回(closed)** | ①+8 后真落 CST `00–07` ②mission 图留痕找不到 / 对不上 ③伴新 accesskey / 安全组放开 / 出站证据 ⇒ **真 P1**;工具面回退(`tsCst` 缺失 / 落盘改 CST)⇒ 记「口径回退」且期间深夜判定不可采信 | 2026-12-12 巡检轮(复核归档同日) | [[ccoe-agent/judgements/threat-cases/tc-13-audit-ts-utc-misread-false-night-p1]] |

### 6.2 别名 / 键形归位(规则 20 即生效;不新增事件计数)

| 规范键 | 本批别名键形 | 归位依据 |
| --- | --- | --- |
| `misjudge:audit-ts-utc-as-cst` | `false-night-p1:audit-ts-utc` · `ts-caliber:audit-ts-utc` | 类段写**判定性质**(人工判读口径错);后两者写的是**外观**(`false-night-p1` = 结论形、`ts-caliber` = 面名)⇒ 只作别名;三者均无时间戳 / 窗次 ⇒ 合规则 20 |

### 6.3 同指纹对照(不新开档、不新增事件计数)

| 判例 / 卡行 | 本批内容 | 落法 |
| --- | --- | --- |
| **TC-08** / `defect:chdb-host-stale:lan-win` · `host:lan-ubuntu:telemetry-stop-1d` | 同轮第二项误报(`lan-win` / `lan-ubuntu` 停报)**复核为主机离线**:LAN `ping` **100% 丢包** + `tailscale` **offline**;起点 `lan-win` **12-12 `03:29` CST**(=`19:29:01Z`,同毫秒)· `lan-ubuntu` **12-10 `17:16` CST**(末样本 `09:15:55Z`) | 已由 TC-08「补记 / 边界补条」节 + 卡面 §14.1 承载 ⇒ 本批**只对照引用**,TC-13 §6.1 只留指针;**两机禁合并计数** |

### 6.4 待 commander 批 / 待钉(本面零执行)

| # | 项 | 现状 | 归属 |
| --- | --- | --- | --- |
| 1 | **回执 `target` 核对判据**的规则号(候选 **规则 29**) | 判据**已即时生效**(TC-13 §6.2 + 卡面 §18.2),**号未钉** | commander |
| 2 | 该判据**是否独立成判例**(取 `TC-14`) | **未占号**;本批不自行占(口径 3) | commander 派单 |
| 3 | 新类段 `misjudge:` 入类表 | 档案侧首用;类表按需长(规则 20 补条) | 档案侧(已记) |

### 6.5 本节关联

- 判例正文:[[ccoe-agent/judgements/threat-cases/tc-13-audit-ts-utc-misread-false-night-p1]](裁定 / 判据 / 落地 / 纠正条件 / 边界 / 附带记录)
- 指纹卡(本批行 + 判据补条):[[ccoe-agent/threat-fingerprints]] §十八
- ts 书写侧判据卡(与本档互补:书写侧 vs 读数侧):[[ccoe-agent/ts-writing-utc-z-card]]
- 变更单真源:[[ccoe-agent/adr/adr-0013-orchestration-engine-mission-run-workflow]](mission 图 = 多节点派单图真源)
- 同窗既有读数(本误报的直接矛盾面):[[ccoe-agent/threat-fingerprints]] §8.1

## 七、裁定落钉批(2026-12-12 commander 钉)—— **TC-14 独立成例 + 规则 29 落号**

> **本节为增量挂载点**(同 §五 / §六 约定):新档 / 映射 / 缺口先挂本节,**即时生效**;待下一批整理时并入 §一 对照表。**不重排历史行、不改历史事实**。
> **本批性质**:结掉 §6.4 两项待钉(①规则号 ②是否独立成例)+ 新增一条判例正文(TC-14)。
> **号位**:§6 已占 `TC-13` ⇒ 本批接 **`TC-14`**;**下一空号改为 `TC-15`**(§5.5 / §6 原文不改,号位以本节为准)。
> **零值纪律**:只出**键名 / 路径 / 资产标识 / 计数 / 时点 / 判例号**。

### 7.1 新增判例(1 条,等效入 §一 对照表)

| # | 指纹键(唯一真键) | 一句话判据 | 级 | 升级条件(要点) | 首见 | 档 |
| --- | --- | --- | --- | --- | --- | --- |
| **TC-14** | `misjudge:receipt-target-mismatch`(与 TC-13 **同类段、失败机制正交**) | 引用连通性回执前核对**三件**(`target` / `profile`·通道 / 时点);**`ok` 只对回执自己的 `target` 成立**,禁凭 `ok` 推断目标主机在线;**错配 ⇒ 对目标机零信息**(既不证在线也不证离线,只能记「未取到」) | **误报(已纠正)**;口径面**即生效常驻**(规则 29) | 回执面**结构上不携 `target`** ⇒ 升 P2 能力债(工具面补字段,待 owner 批);错配 `ok` 抑制真因并延迟 P1 定形 ⇒ 记误报一笔 | 2026-12-12 巡检轮(sysops `00:06` 回执 target=`lan-linux`) | [[ccoe-agent/judgements/threat-cases/tc-14-connectivity-receipt-target-mismatch]] |

### 7.2 双例互指(本批批准的分例口径)

| 判例 | 指纹键 | 错位 | 互指 |
| --- | --- | --- | --- |
| **TC-13** | `misjudge:audit-ts-utc-as-cst` | **时间轴口径**(ts UTC 未 +8 ⇒ 白天误作深夜) | 本页 §6 → 本文 §7;TC-13 「补记」节 → TC-14 |
| **TC-14** | `misjudge:receipt-target-mismatch` | **证据主体**(回执 `target` ≠ 结论主体) | 同上(双向) |

**分例口径(commander 钉)**:失败机制**正交**(时区 vs 主体)+ **会复发** ⇒ **独立成例**;**同类段不并例**。⇒ 两条**禁互相消解**:治好一条**不抵**另一条;任一复现时按各自指纹键入行。

### 7.3 §6.4 待钉项结办

| # | 原项 | 结果 |
| --- | --- | --- |
| 1 | 「回执 `target` 核对」的规则号 | **已钉 = 规则 29**(全文 = [[ccoe-agent/threat-fingerprints]] §19.2) |
| 2 | 是否独立成判例(`TC-14`) | **已批**:TC-14 已立档(本文 §7.1),与 TC-13 双向互指 |
| 3 | `misjudge:` 类段入类表 | **已落**:卡面 §19.3 **类段表首建**,`misjudge:` 在册 |

### 7.4 本节关联

- 判例正文(本批新增):[[ccoe-agent/judgements/threat-cases/tc-14-connectivity-receipt-target-mismatch]]
- 互指判例:[[ccoe-agent/judgements/threat-cases/tc-13-audit-ts-utc-misread-false-night-p1]](§补记)
- 指纹卡:[[ccoe-agent/threat-fingerprints]](新行 / 规则 29 / 类表 均在 **§十九 合表批**)
- 同族错位对照:[[ccoe-agent/judgements/threat-cases/tc-08-host-silent-short-window-slow-response]](假 `ok` 边界补条)


## 八、威胁巡检轮归档批(窗 `2026-12-12T03:05:39Z`→`03:20:39Z` / CST `2026-12-12 11:05:39`–`11:20:39`;归档 `03:22Z`)—— **1 新立(TC-15)+ 4 同指纹对照**

> **本节为增量挂载点**(同 §五~§七 约定):新档 / 映射 / 缺口先挂本节,**即时生效**;待下一批整理时并入 §一 对照表。**不重排历史行、不改历史事实**。
> **本批性质**:commander 派单的「威胁巡检一轮结果归档 + 沉淀新判例」工单。P2×4:**1 条归因排除(新立判例)** + **3 条同指纹对照(不新开档、不新增事件计数)**。
> **号位**:§七 已占 `TC-14` ⇒ 本批接 **`TC-15`**;**下一空号改为 `TC-16`**(§5.5 / §6 / §7 原文不改,号位以本节为准)。
> **编号口径(重要,防串号)**:派单要求「新判例编号**接 J-01+ 既有序列**」⇒ **本库不接 J 号**。理由:①`J-01`~`J-05` 已映射 `TC-01`~`TC-05`;②`J-06` / `J-07` / `J-08` 已由 **dev 面**判例占用([[ccoe-agent/judgements/README]]);③本库**口径 3**:不向仓内 `docs/judgements.md` 写号,正式占 J 号须 commander 派单走仓内正文面 + owner 批。⇒ **vault 面接 `TC-15`**;若日后要正式 J 号,另走上述流程。
> **零值纪律**:只出**键名 / 路径 / 资产标识 / 计数 / 时点 / 判例号**。

### 8.1 新增判例(1 条,等效入 §一 对照表)

| # | 指纹键(唯一真键) | 一句话判据 | 级 | 升级 / 重开条件(要点) | 首见 | 档 |
| --- | --- | --- | --- | --- | --- | --- |
| **TC-15** | `dns:high-entropy-label:baseline-pending`(既有行;本例状态挂 **`attributed-benign`**;别名 `dns|attributed-benign|192.168.88.10` · `dns:dga-shape:vercel-dns-013`) | **十六进制 / 高熵子域先反向归因再定级**:①`getent ahosts <子域>` 与可疑上游域比对解析 ②同 IP ⇒ CDN / 网关的 **CNAME 目标** ③`ip neigh` / DHCP / `auth.log` 确认源属主(管理员工位 + 密钥认证 + 低失败率 = 良性) ④记 `attributed-benign` 并**终止升级** | **不升级(良性,实例已闭)** | 重开面 = 解析 IP 集变化 · 上游域非 CDN 族 · `dig` 出现非预期 CNAME · **已接线面**上的外传 / 非常规端口 / 异常体积 · 源属主变更;**7 天频次 + 熵分布 + 解析链三面齐备**才可关基线面(本条**只结实例、不结基线**) | 2026-12-12 巡检轮(窗 `03:05:39Z`–`03:20:39Z`) | [[ccoe-agent/judgements/threat-cases/tc-15-dns-hex-subdomain-dga-attribution-exclusion]] |

### 8.2 同指纹对照(4 条,只追加对照;不新开档、不新增事件计数)

| 派单键形(本轮) | 规范键 / 判例 | 对照结论 |
| --- | --- | --- |
| `telemetry|host-stopreport|lan-win` | `defect:chdb-host-stale:lan-win` / **TC-08** | **「采集面缺口非失联」不采纳,P1 维持**。旁证 `scanNodeListen` `08:06` `8014ms` `ok` **三重失效**:①**窗外** ②**假 `ok`**(`8014` 落入 `8011` / `8013` / `8014` **常量带**)③`target` 面待核(疑同 TC-14 回执 `lan-linux`)⇒ §14.3 + **规则 29** + TC-08 边界补条**并立** |
| `telemetry|host-stopreport|lan-ubuntu` | `host:lan-ubuntu:telemetry-stop-1d` / **TC-01** | **P1 维持**;42h 现算成立;**「2 天 TTL」锚点面仍待钉**,禁因计时器结案;新增「数据不可回看」受影响面(取证面) |
| `dns|attributed-benign|192.168.88.10→ai-gateway.vercel.sh` | `dns:high-entropy-label:baseline-pending` | **本条即 §8.1 的 TC-15**(归因排除成立);与 **TC-10**(出站三题)/ **TC-12**(截断)**禁互代** |
| `ssh-audit|allowlist-refusal|agent-cmd` | `policy:autograde-needs-review` / **TC-04** + 同判据族 `policy:readonly-face-rejects-netdiag` | **护栏生效、非入侵**(第二校命中 ⇒ 引擎 / 告警级别不采纳);**但「全部在窗内 08:05–09:30」与窗口 CST `11:05`–`11:20` 不自洽** ⇒ 措辞改「当日日面」,不入本轮判级(规则 23) |

### 8.3 别名归位(规则 20 即生效;不新增事件计数)

| 规范键 | 本轮派单键形 | 归位依据 |
| --- | --- | --- |
| `dns:high-entropy-label:baseline-pending` | `dns|attributed-benign|192.168.88.10` | **管道隔段形不合规则 20**(键形恒为 `类:主体`,无管道 / 无时间戳);且 `attributed-benign` 是**状态**不是类段 ⇒ 作**状态标记**入本行状态列,不新开行、不入类表 |
| `defect:chdb-host-stale:lan-win` | `telemetry|host-stopreport|lan-win` | 同主体 `lan-win`、同实例锚 `19:29:01Z`;类段写**判定性质** `defect`(非面名 `telemetry`) |
| `host:lan-ubuntu:telemetry-stop-1d` | `telemetry|host-stopreport|lan-ubuntu` | 同上(同主体、同末样本 `2026-12-10T09:15:55Z`) |
| `policy:autograde-needs-review` | `ssh-audit|allowlist-refusal|agent-cmd` | 判据同一条(护栏拒绝类失败不升 P1 / 不入事件计数)⇒ 入原行;是否**拆行**(类段候选 `policy:allowlist-narrow:agent-cmd`)**待 commander 钉**,本批不自行拆 |

### 8.4 本批待钉 / 待批(本面零执行)

| # | 项 | 现状 | 归属 |
| --- | --- | --- | --- |
| 1 | 派单「~11.9h」停报时长与实例锚 `19:29:01Z` **不自洽**(反推参考时刻 ≈ `07:23:01Z`,晚于窗末 `4h02m22s`) | **待钉**(卡面按现算 `7h51m38s` 入档) | threatman 台账 |
| 2 | `08:06` `scanNodeListen` 回执 ↔ **TC-14** 回执(`target = lan-linux`)**是否同一条** | **待钉**(§20.1 ④ 已挂,本批为**第三佐证**:同工具 + 同时点 + `8014ms` 常量带) | threatman / sysops |
| 3 | allowlist 拒绝 20 条的**窗口口径**(「窗内」vs「当日日面」) | **待钉**(不影响免责结论) | threatman |
| 4 | `policy:allowlist-refusal:agent-cmd` **是否拆行** | **待钉**;本批按同判据入原行不双计 | commander |
| 5 | allowlist「**未分类 3**」条的动作名枚举 | **待补**(规则 6 正向枚举的正常多计,但应可分项) | threatman / operator |
| 6 | **`grep -c` 三项计数 `5014` / `1755` / `2` 的多面映射** | **待钉**(`5014` 归属面未定) | threatman |
| 7 | 7 天 DNS 基线(频次 + 熵分布 + `NS`/`SOA`) | **仍缺**(本例 `attributed-benign` **不抵**基线面) | threatman / operator |

### 8.5 本节关联

- 判例正文(本批新增):[[ccoe-agent/judgements/threat-cases/tc-15-dns-hex-subdomain-dga-attribution-exclusion]]
- 档案页(本批证据面):[[ccoe-agent/patrol-2026-12-12T0305Z-threatman-clean-window]]
- 指纹卡(本批回写):[[ccoe-agent/threat-fingerprints]] **§二十一**
- 同指纹命中先例:[[ccoe-agent/judgements/threat-cases/tc-08-host-silent-short-window-slow-response]] · [[ccoe-agent/judgements/threat-cases/tc-01-host-telemetry-gap-owner-trace]] · [[ccoe-agent/judgements/threat-cases/tc-04-engine-autograde-needs-review]]
- 禁互代同族:[[ccoe-agent/judgements/threat-cases/tc-10-dns-egress-external-mcp-saas]] · [[ccoe-agent/judgements/threat-cases/tc-12-dns-aggregation-cap-sample-truncation]] · [[ccoe-agent/judgements/threat-cases/tc-14-connectivity-receipt-target-mismatch]]
- 上批:§七(TC-14 落钉批)· §六(TC-13 归档批)

## 九、sysops 复核回写批(CST `2026-12-12 11:27` = `03:27Z` 实测;归档 `03:29Z`)—— **0 新立 / 2 同指纹回写 / 1 判据待钉**

> **本节为增量挂载点**(同 §五~§八 约定):新档 / 映射 / 缺口先挂本节,**即时生效**;待下一批整理时并入 §一 对照表。**不重排历史行、不改历史事实**。
> **本批性质**:commander 派给的 **sysops 只读复核回执**(对 `lan-win` / `lan-ubuntu` 停报的实测复核)**推翻了「采集面缺口、可达」初判** ⇒ 本批**不新增判例号**、**不新开指纹行**,只做①同指纹回写②判据待钉挂账。
> **号位**:§八 已占 `TC-15` ⇒ **下一空号仍为 `TC-16`;本批不占号**(库口径 3)。
> **零值纪律**:只出**键名 / 路径 / 资产标识 / 计数 / 时点 / 判例号**。

### 9.1 同指纹对照回写(2 条;只追加对照,不新开档、不新增事件计数)

| 判例 / 卡行 | 本批实测结论 | 落法 |
| --- | --- | --- |
| **TC-08** / `defect:chdb-host-stale:lan-win` | **「采集面缺口、可达」形作废** —— 实测整机 **L2 不可达**:SSH 直连 20s 超时 · 双观测点 ICMP 不通(`.12` `Destination Host Unreachable` 3/3、`.4` 100% 丢包 3/3)· 网关邻居表 `192.168.88.8 dev eth1 FAILED`(同时刻 `.12`/`.4`/`.88`/`.99` 均 `REACHABLE` = 探测面自证)· 端口扫描 **0 监听**(同工具对 `lan-linux` 47 条 ⇒ 非假阴)⇒ **主机下线**,初始形候选 = 断电 / 宕机 / 网线脱开 / 网口失联。**关键证伪**:`08:06` CST `scanNodeListen` `ok`(`8014ms`)= **假 `ok`**,旁证**确定性作废**(由「疑」升「实锤」) | **TC-08 不改档**:属其「半活形 ➜ 整机不可达」的升级面,已由卡面 §14.1 / §21.1 / **§21.6** 与 TC-08 边界补条承载;本批只留指针;**P1 维持**(不得回退);**两机禁合并计数** |
| **TC-01** / `host:lan-ubuntu:telemetry-stop-1d` | **同向:主机下线** —— SSH `EHOSTDOWN`(ARP 无法完成)· 网关邻居表 `FAILED` · **本机双网口(`wlo1` / `enp89s0`)ARP 均 `FAILED`** · 端口扫描 **0 监听**;MAC `20:1e:88:3c:d9:c6` 在网关另有 `10.10.10.13`(`STALE`)= **不证存活**(规则 13) | 同上(只对照);**P1 维持**;**TTL(~CST `17:15` 到期)是否延长** = 待 owner 批 |

**共用面(不占号,供后续引用)**:①**两台均物理机**(PVE 宿主 8 台虚机 `net0` MAC 前缀 `BC:24:11`,与两台不符)⇒ 虚拟化面转阴;②**方法边界** = tailnet 基线健康(`lan-linux` / `lan-linux2` / `lan-pve` 全通)、异常只在目标两台、sysops **全程零变更**;③**事件时点差** `42h04m`(`lan-ubuntu`)vs `7h51m`(`lan-win`)= **不同时** ⇒ 不支持「采集网关统一故障」。

### 9.2 待钉:判据候选(即生效;号未钉,本库不自行占号)

| # | 项 | 内容 | 归属 |
| --- | --- | --- | --- |
| 1 | **候选规则 30** —— 停报归因必须实测可达性,不得以历史 inventory 回执作旁证 | 全文 = [[ccoe-agent/threat-fingerprints]] **§21.6.2**(含四件附带义务:差异面 / 邻居表对照 / 虚拟化面 / 时点差;含补条 D 采集面结构性恒零 · 补条 E 多机共因须同时性) | **待 commander 钉号** |
| 2 | 该判据**是否独立成判例**(取 `TC-16`) | 建议**立**:两年内已发生**两次**同类误判(§12.1 ③ 已撤回 / 本轮派单);且失败机制与时区(TC-13)、`target` 错配(TC-14)、假 `ok`(TC-08 补条)**正交** ⇒ 按 §7.2 分例口径可独立 | **待 commander 派单**(库口径 3) |
| 3 | 若立判例 / 指纹行:键形候选 | 类段 = **`attrib:`**(在册类段 = 归因方法论);主体候选 `hoststop-attribution:require-live-reachability`;无时间戳 / 窗次 ⇒ 合规则 20 | 档案侧预拟(待批后落) |

### 9.3 处置待办(本库零执行;与卡面 §21.6.3 同源)

1. **glkvm 带外核查电源 / 链路** —— 待 owner 批(登录门 401 旧账见卡面 §6.6.7)。
2. **`ops.metrics_host` TTL(~CST `17:15` 到期)是否延长以保留 `lan-ubuntu` 最后遥测证据** —— 待 owner 批。
3. **`10.10.10.13` 管理腿复核** —— 需 sysops profile(不证存活口径不变)。
4. **主机上线后补核 `vector` agent**(unit / 日志 / 上报时间戳)—— 待主机可达。

### 9.4 本节关联

- 事实来源页:[[ccoe-agent/patrol-2026-12-12T0305Z-threatman-clean-window]] **§七**(sysops 复核回写全文)
- 指纹卡(本批回写):[[ccoe-agent/threat-fingerprints]] **§21.6**(两行状态覆盖 + 候选规则 30 + 待办)
- 同判例:[[ccoe-agent/judgements/threat-cases/tc-08-host-silent-short-window-slow-response]] · [[ccoe-agent/judgements/threat-cases/tc-01-host-telemetry-gap-owner-trace]]
- 禁互代同族:[[ccoe-agent/judgements/threat-cases/tc-14-connectivity-receipt-target-mismatch]](`target`)· [[ccoe-agent/judgements/threat-cases/tc-13-audit-ts-utc-misread-false-night-p1]](时区)· [[ccoe-agent/judgements/threat-cases/tc-09-dataplane-flows-no-output-blind-face]](缺面 ≠ 干净)
- 上批:§八(TC-15 新立批)

## 十、威胁巡检轮归档批(窗 `2026-12-12T04:02:22Z`→`04:17:22Z` / CST `2026-12-12 12:02:22`–`12:17:22`;归档 `04:19Z`)—— **0 新立 / 3 同指纹对照 / 号位不变**

> **本节为增量挂载点**(同 §五~§九 约定):新档 / 映射 / 缺口先挂本节,**即时生效**;待下一批整理时并入 §一 对照表。**不重排历史行、不改历史事实**。
> **本批性质**:commander 派单的「威胁巡检短报 + 三 P2 指纹归档」工单。派单口径 P0 = 0 / P1 = 0 / P2 = 3,并称「均 24h 新增、无去重压制」。
> **本面重校结果**:**3/3 全部命中既有行 / 既有判例** ⇒ **本批不新立档、不新占号**;**下一空号仍为 `TC-16`**(库口径 3:本库不自行占号)。
> **零值纪律**:只出**键名 / 路径 / 资产标识 / 计数 / 时点 / 判例号**。

### 10.1 三指纹 × 先例对照(派单键形 → 规范键 → 判例 → 结论)

| # | 派单键形(原样保留) | 规范键 / 判例 | 对照结论 |
| --- | --- | --- | --- |
| 1 | **`host-stopreport:lan-win:chdb-metrics`** | `defect:chdb-host-stale:lan-win` / **TC-08**(半活形)· TC-01(整机不可达形) | **「节点可达 ⇒ agent 侧停报、非主机下线」不采纳**。`11:25` CST(`03:25Z`)`scanNodeListen` `ok` / `8014ms` **三重失效**:①**假 `ok`**(`8011`/`8013`/`8014` 常量带,**第 4 例**)②**与同晨 `11:27` CST sysops 实测(整机 L2 不可达)仅差 2 分钟即冲突**③`target` 面未标(规则 29,疑同 TC-14 回执 `lan-linux`)。⇒ 维持**主机侧离线 · 根因已定**;**P1 维持**(§15.1 落定不得回退);派单「核采集器」保留为**独立面**作业,**与「主机是否在线」禁互证** |
| 2 | **`host-stopreport:lan-ubuntu:chdb-metrics`** | `host:lan-ubuntu:telemetry-stop-1d` / **TC-01** | **接受同向结论;P1 维持(规则 11 第十一实例)**。停报现算 `43h01m27s`(至窗末);`ops.metrics_host` **2 天 TTL 余量 `4h58m33s` ≈ `5h`** ⇒ 派单「约 5h 后掉出遥测面」**数值自洽、锚点面仍待钉**;**禁因 TTL 到期降级 / 结案**;资产核查归 sysops(核销 / key 吊销 / IP 漂移三选一),**禁自行摘 `KNOWN_HOSTS`**(摘 = 改差集分母) |
| 3 | **`dataplane:telemetry-count-mismatch:hunt_analysis-vs-patrol`** | `tool:hunt-analysis-telemetry-schema-mismatch` / **TC-04**(引擎级别须人工过校)· 规则 21 / 23 / 26 | **口径一致、维持 P2**。`telemetryCount=0` vs `hostMetricRows=76` / 10 台 ⇒ 定性不变 = **构造性恒盲**(字段集无 `count`);派单「勿按引擎口径直判盲窗」= 既有口径的正向确认。**新发现**:`76`/`10` 与 `2026-12-12T00:04:50.778Z` 运行末行**逐值相同** ⇒ **疑同一读数复述**,不作趋势 |

### 10.2 别名归位(规则 20 即生效;不新增事件计数)

| 规范键 | 本轮派单键形 | 归位依据 |
| --- | --- | --- |
| `defect:chdb-host-stale:lan-win` | `host-stopreport:lan-win:chdb-metrics` | 同主体、同末样本 `19:29:01Z`;类段写**面名 + 数据源** = 外观 ⇒ 规范类段 = 性质 `defect` |
| `host:lan-ubuntu:telemetry-stop-1d` | `host-stopreport:lan-ubuntu:chdb-metrics` | 同上(同末样本 `2026-12-10T09:15:55Z`) |
| `tool:hunt-analysis-telemetry-schema-mismatch` | `dataplane:telemetry-count-mismatch:hunt_analysis-vs-patrol` | 同面(聚合计数 vs 直采行数);`dataplane` 已入「不合规 / 别名类段」行 ⇒ **只作别名** |

### 10.3 本批两处口径补充(不新立判例;待 commander 钉后归并)

| # | 口径 | 内容 | 与现有条款关系 |
| --- | --- | --- | --- |
| 1 | **降级为「参考面」的指纹仍不结案** | `cc_telemetry`(openobserve)降为**应用异常参考面、不进 P 级判级主链** ⇒ 但该行 `coverage:telemetry-org-stop:cc_telemetry` 的**覆盖缺口本身仍 open**、仍待认领 | 规则 22(干净只能写在已接线的面上)+「不同面禁互相消解」;**禁**用「已降为参考面」消掉覆盖缺口 |
| 2 | **`suppressed = 0` 先验键形再读计数** | 本轮两条停报键形比台账既有键形**多出 `:chdb-metrics` 尾段** ⇒ 去重面**结构上不命中** ⇒ `0` 是**键形缺陷的特征读法**,不是「无复现」 | 卡 §6.6.1 / §13.3 附注条 / **规则 20**(首个实例已由 `credread` 簇立;本轮为**第二实例**) |同样适用:若判同一事件 ⇒ 本轮 `recorded=3` 中 2 条属双计(污染复发率分母),**待 threatman 对拍** |
| 3 | **「落地链干净」只能写在本地面** | 派单口径「落地链干净」**未附 `ssh-audit` 尾条时点 / 窗内条数** ⇒ 连「是否盲窗」都未排除 ⇒ 记「**派单口径,本面不代判**」 | **TC-02**(尾条对时)+ 规则 22(结论作用域) |

> **号位与 J 号面**:下一空号 **`TC-16`**;若日后要为威胁判例正式占 J 号,**新号从 `J-18` 起且待 owner 钉**(同 [[ccoe-agent/judgements/README]] 口径)。**J-15 在 vault 无档、无索引行**(真源仓内 `ccoe-agent/docs/judgements.md`)⇒ 本批**只按派单口径转记,未引其正文、未据其立行**。

### 10.4 本批待钉 / 待批(本面零执行)

| # | 项 | 现状 | 归属 |
| --- | --- | --- | --- |
| 1 | **停报键形漂移**(`<host>:chdb-metrics` vs `<host>`)是否同事件 | **待对拍**(影响复发率分母,不影响判级) | threatman |
| 2 | 计数读数 `76`/`10` 是否复述 `00:04:50.778Z` 末行 | **待钉** | threatman / debugman |
| 3 | **派单级别 vs 卡面级别两套口径**是否统一 | **待 commander 钉**;未钉前 **卡面 P1 为准,派单 P2 记缺面记账** | commander |
| 4 | `ops.metrics_host` **TTL 锚点** + 是否延长 | **待钉 + 待 owner 批** | owner / operator |
| 5 | `scanNodeListen` **fail-loud 修复优先级** | **待 owner 批**;本批为**第 3 次坐实误判源** ⇒ 建议上调(本面只提议) | commander 自修改流程 + owner |

### 10.5 本节关联

- 判例正文(本批**未新增**,全部命中):[[ccoe-agent/judgements/threat-cases/tc-08-host-silent-short-window-slow-response]] · [[ccoe-agent/judgements/threat-cases/tc-01-host-telemetry-gap-owner-trace]] · [[ccoe-agent/judgements/threat-cases/tc-04-engine-autograde-needs-review]]
- 禁互代同族:[[ccoe-agent/judgements/threat-cases/tc-14-connectivity-receipt-target-mismatch]](`target`)· [[ccoe-agent/judgements/threat-cases/tc-13-audit-ts-utc-misread-false-night-p1]](时区)· [[ccoe-agent/judgements/threat-cases/tc-03-cloud-audit-no-records-not-no-action]](云面「无记录」)· [[ccoe-agent/judgements/threat-cases/tc-09-dataplane-flows-no-output-blind-face]](缺面 ≠ 干净)
- 证据页(本批唯一):[[ccoe-agent/patrol-2026-12-12T0402Z-threatman-p2-archive]]
- 指纹卡(本批回写):[[ccoe-agent/threat-fingerprints]] **§二十三**
- 上批:§九(sysops 复核回写批)· §八(TC-15 新立批)


### 10.6 本节勘误(自校;不改 §10.1~§10.5 事实,口径以本节为准)

1. **§10.3 标题计数**:写作「本批**两处**口径补充」,表内实为 **3 行(#1 / #2 / #3)** ⇒ 正确读法 =「**三处**」(**条数 3**,非 2)。
2. **§10.3 #2 行单元格边界**:该行末尾多出一段无分隔符的尾文(原文为 `|同样适用:若判同一事件 ⇒ ...`),被读成**第 5 个单元格** ⇒ 正确读法 = **该尾文属本行「与现有条款关系」列内部内容**(不另立行);重录如下:

> **#2(`suppressed = 0` 先验键形再读计数)完整读法**:本轮两条停报键形比台账既有键形**多出 `:chdb-metrics` 尾段** ⇒ 去重面**结构上不命中** ⇒ `0` 是**键形缺陷的特征读法**,不是「无复现」。依据 = 卡 §6.6.1 / §13.3 附注条 / **规则 20**(首例 = `credread` 簇;本轮为**第二实例**)。**同样适用**:若判同一事件 ⇒ 本轮 `recorded=3` 中 **2 条属双计**(污染复发率分母),**待 threatman 对拍**。

3. **本节体例声明**:上述两项为**格式/计数自校**,**不动任何判据、不改任何结论、不产生事件计数**;合表(下次)时按本节录入。



## 十一、威胁巡检轮归档批(窗 `2026-12-12T05:27Z`→`05:42Z` / CST `2026-12-12 13:27`–`13:42`;归档 `05:45Z`)—— **0 新立 / 4 同指纹对照 / 号位不变**

> **本节为增量挂载点**(同 §五~§十 约定):新档 / 映射 / 缺口先挂本节,**即时生效**;待下一批整理时并入 §一 对照表。**不重排历史行、不改历史事实**。
> **本批性质**:commander 派单的「威胁巡检短报归档 + 判例对照」工单。派单口径 P0 = 0 / P1 = 0 / P2 = 3。
> **本面重校结果**:**4/4 命中既有行 / 既有判例** ⇒ **本批不新立档、不新占号**;**下一空号仍为 `TC-16`**(库口径 3:本库不自行占号)。
> **零值纪律**:只出**键名 / 路径 / 资产标识 / 计数 / 时点 / 判例号**。

### 11.1 四指纹 × 先例对照(派单键形 → 规范键 → 判例 → 结论)

| # | 派单键形(原样保留) | 规范键 / 判例 | 对照结论 |
| --- | --- | --- | --- |
| 1 | **`host-silent:lan-ubuntu,lan-win:2026-12-12`** | `defect:chdb-host-stale:lan-win`(**TC-08** 半活形)· `host:lan-ubuntu:telemetry-stop-1d`(**TC-01** 整机不可达形) | **「可达但遥测断」不采纳**。旁证 `05:15:40Z` `inventory` `ok:true` / `8015` / `8019` ms **四重失效**:①**假 `ok`**(常量带扩至 `8011`–`8019`;**第 5-6 例**)②**窗外**(早于窗首 `11m20s`)③**与 §21.6 实测(`03:27Z` 两台 L2 不可达)相反**④`target`/`profile` 未标(规则 29)。⇒ 维持**主机侧离线 · 根因已定**;**P1 维持**(不得回退);「监控暗区」描述**接受**(与 P1 同向);**两机禁合并计数** |
| 2 | **`ssh-allowlist-deny:2026-12-12`** | `policy:autograde-needs-review` / **TC-04** + 同判据族 `policy:readonly-face-rejects-netdiag` | **护栏生效、非事件、不升 P1**(第二校命中)。日面 **44 条 `executed=false`**(分项 `grep 13` / `curl 5` / `ls 3` / `docker 3` / 未分类 `17` = `41`,**差 `3` 未分项**);派单**明写「全在窗口前」⇒ 措词合规(正向)**;`curl 5` 被拦 = **护栏正向价值**,但 `executed=false` ⇒ **零变更** ⇒ 禁写「试图外传」(规则 25 三态①);不入事件计数 |
| 3 | **`env-key-enum:lan-linux:vuln-db-server/.env:2026-12-12`** | 新行 `credread:env-keyname-enum:lan-linux`(卡 §24.2 #34);先例 = **TC-06**(归因四序)+ 规则 **14** / **24** / **27**;同实质族卡行 `credread:vuln-db-env-compose`(P3) | **判据已被覆盖 ⇒ 不立新档**。①**读取面(值面)未命中**(`cut -d= -f1` 只出键名);②**外传面无证据 = 未判**;③**属主未归因**(无作业锚)⇒ **禁填岗位名**;④升格闸入档:**`.env` 值读取 或 外传(curl/rsync 出站)⇒ P1**;⑤**级别张力待钉**(派单 P2 vs 同族既有 P3 倾向) |
| 4 | 补充观察(DNS):`mcp.honeycomb.io` / `mcp.datadoghq.com` / **`mcp.linear.app`** | `dns-egress:192.168.88.10:mcp-saas` / **TC-10**(边界见 TC-15 / TC-12) | **观察项维持(第 4 现;域并集 4 枚)**。三题分答:属主(主机层已结 = `lan-mac`)/ 在册(均**不在册**)/ 外联(**未证**,`rcode=OK` 只证解析);`mcp.linear.app` = **新增域枚**,**不写成「新面孔」**(7 天基线未建前禁判);**DGA 排除成立但不得消掉基线缺口**(TC-12 禁互代) |

### 11.2 别名归位(规则 20 即生效;不新增事件计数)

| 规范键 | 本轮派单键形 | 归位依据 |
| --- | --- | --- |
| `defect:chdb-host-stale:lan-win` + `host:lan-ubuntu:telemetry-stop-1d` | `host-silent:lan-ubuntu,lan-win:2026-12-12` | **两台并一键 + 日期入键** = 违规形 ⇒ 拆回两行、只作别名;**两机禁合并计数** |
| `policy:autograde-needs-review` | `ssh-allowlist-deny:2026-12-12` | 类段写**外观**(「被拒」)+ 日期尾段;判据同一条(护栏拒结类不升 P1)⇒ 入原行;是否拆 `policy:allowlist-narrow:agent-cmd` 仍待钉 |
| `credread:env-keyname-enum:lan-linux` | `env-key-enum:lan-linux:vuln-db-server/.env:2026-12-12` | 类段写外观 + 日期 + 路径入键 ⇒ 规范类段 = 性质 `credread`;主体 = 键名枚举形 + 主机 |

> **键形漂移提醒**:三条派单键均带**日期尾段**或**并键** ⇒ 若入台账则**去重面结构上不命中**(`suppressed` 恒 `0`);本批派单**未给 `recorded` / `suppressed`** ⇒ 本面**不代读去重态**。

### 11.3 本批两条判据补记(不新立判例号;待 commander 钉后归并)

| # | 补记 | 内容 | 与现有条款关系 |
| --- | --- | --- | --- |
| 1 | **假 `ok` 常量带扩宽 + 误用第 4 次** | 本轮 `8015` / `8019` ms 均回 `ok` ⇒ 累加 **6 例 / 5 个取值**(`8011`/`8013`/`8014`/`8015`/`8019`);判别法**不依赖三面同向**;**误用第 4 次**(§12.1 ③ / §21.1 ② / §23.1 / 本轮) | 卡 §14.3 / §21.2 补条 A / §22.2 #32;TC-08 边界补条(禁互代:与本条管「`ok` 怎么给的」不同) |
| 2 | **跨通道语义分歧**(本批新形) | 同一轮:`cut`+`stat`(读语义)经 **`read-channel` 放行**;`grep`/`ls`/`curl`(同读语义)被 **`allowlist` 拒** ⇒ 闸门粒度不一致。**归因未定**(通道差异 vs 分类器差异)⇒ **待钉** | 卡 §16.2 `policy:readonly-face-rejects-netdiag`(第 4 实例);修法仍为**只读动作正向枚举**(规则 6),不放宽为黑名单 |

### 11.4 立新判建议(交根裁定;本库不自行占号)

| # | 项 | 建议 | 理由 |
| --- | --- | --- | --- |
| 1 | **候选规则 30**(停报归因必须实测可达性;不得以历史 `inventory` 回执作旁证)是否立 **`TC-16`** | **建议立** | 该判据**已即时生效但至今未占号**;而**同一误判源已第 4 次误用**;失败机制与时区(TC-13)、`target` 错配(TC-14)、假 `ok`(TC-08 补条)**正交**(符合 §7.2 分例口径 = 失败机制正交 + 会复发 ⇒ 可独立成例)。键形候选:`attrib:hoststop-attribution:require-live-reachability`(类段 `attrib` 在册) |
| 2 | `credread:env-keyname-enum:lan-linux` 是否立判 | **不建议立** | 判据已被 **TC-06 + 规则 14/24/27** 完整覆盖(读取面 / 外传面 / 归因四序 / 归属三层);且目前仅 **1 次**、属主未归因 ⇒ 按库口径 6 补正文即可,不新占号 |
| 3 | 跨通道语义分歧是否立判 | **暂不建议**,先取归因 | 归因未定(通道 vs 分类器)时立判会把「待钉事实」冻结成判据;归因到位再定 |

### 11.5 本批待钉 / 待批(本面零执行)

| # | 项 | 现状 | 归属 |
| --- | --- | --- | --- |
| 1 | `credread` 新行是否并入 `vuln-db-env-compose` | 待 commander 钉 | commander |
| 2 | 该行级别(派单 P2 vs 同族 P3 倾向) | 待 commander 钉 | commander |
| 3 | 两条命令各走哪条通道(`profile` / `classifier`) | 待钉 | threatman / operator |
| 4 | 派单级别 vs 卡面级别口径 | 待 commander 钉 | commander |
| 5 | `ops.metrics_host` TTL **延长** | **硬时限** `09:15:55Z`(本批已结锚点面 = 末样本 + 48h) | owner |

### 11.6 本节关联

- 证据页(本批唯一):[[ccoe-agent/patrol-2026-12-12T0527Z-threatman-p2-archive]]
- 指纹卡(本批回写):[[ccoe-agent/threat-fingerprints]] **§二十四**(#34 新行 + 补记 A/B/C/D + 待钉)
- 同指纹命中判例:[[ccoe-agent/judgements/threat-cases/tc-08-host-silent-short-window-slow-response]] · [[ccoe-agent/judgements/threat-cases/tc-01-host-telemetry-gap-owner-trace]] · [[ccoe-agent/judgements/threat-cases/tc-04-engine-autograde-needs-review]] · [[ccoe-agent/judgements/threat-cases/tc-06-destructive-credkeys-attribution-order]] · [[ccoe-agent/judgements/threat-cases/tc-10-dns-egress-external-mcp-saas]]
- 禁互代同族:[[ccoe-agent/judgements/threat-cases/tc-14-connectivity-receipt-target-mismatch]] · [[ccoe-agent/judgements/threat-cases/tc-13-audit-ts-utc-misread-false-night-p1]] · [[ccoe-agent/judgements/threat-cases/tc-11-ssh-dryrun-execution-face-trichotomy]] · [[ccoe-agent/judgements/threat-cases/tc-12-dns-aggregation-cap-sample-truncation]] · [[ccoe-agent/judgements/threat-cases/tc-15-dns-hex-subdomain-dga-attribution-exclusion]]
- 上批:§十(窗 `04:02Z`–`04:17Z`)· §九(sysops 复核回写批)· §八(TC-15 新立批)


### 11.7 根裁定回执批(2026-12-12 `05:47Z` / CST `13:47`;归档 = 本面)**—— TC-16 准立 + #34 并档 + 跨通道维持待钉**

> **本节为 §十一 内追加节**(同 §21.6 体例),不重排 §11.1~§11.6;**覆盖声明**:本节对 §11.4 #1 / §11.5 #1 #2 / §11.3 #2 做**结办 / 挂账更新**,原文事实保留不重写。
> **裁定来源**:**根裁定回执**(三项钉案),经 commander 转下;**本面零执行**:未上机、未改他档判据。零值纪律:只出**键名 / 路径 / 资产标识 / 计数 / 时点 / 判例号**。

#### 11.7.1 TC-16 立判落号(§11.4 #1 结;等效入 §一 对照表 / 后续入 §19.1 主表面)

| # | 指纹键(唯一真键) | 一句话判据 | 级 | 升级 / 重开条件(要点) | 首见 | 档 |
| --- | --- | --- | --- | --- | --- | --- |
| **TC-16** | `attrib:hoststop-attribution:require-live-reachability`(别名 `hoststop-attribution:require-live-reachability` · `attrib:stopreport-needs-live-probe`) | **停报归因必须先实测可达性**:≥2 个独立面交叉(L2 ICMP × 网关邻居表 × SSH/TCP × 端口扫描)且时点同窗;**历史 inventory 回执(尤其 `scanNodeListen` 类 `ok` + 恒定 ~8s 耗时)一律不得**作「主机在线」旁证;未实测**只能写「未取到 / 不可判」,禁写「采集面缺口、可达」** | **方法论面(不刷级)**;两机级别由各自行承载(P1 维持) | 回执面结构上不携 `target` ⇒ 转 TC-14 口径;恒定耗时 `ok` ⇒ 转 TC-08 边界补条;实测面**未过 ≥2 独立面**则只能记缺面 | 2026-12-12 巡检轮(sysops `03:27Z` 复核) | [[ccoe-agent/judgements/threat-cases/tc-16-hoststop-attribution-require-live-reachability]] |

- **立判理由(根给定)**:误判源**第 4 次**被当证据用;失败机制与时区(TC-13)、`target` 错配(TC-14)、假 `ok`(TC-08 补条)**正交** ⇒ 合 §7.2 分例口径(机制正交 + 会复发 ⇒ 可独立成例)。
- **判据全文位置**:[[ccoe-agent/threat-fingerprints]] **§21.6.2**(规则全文 + 附带义务四件 + 补条 D / E);卡面规则表占号随**合表批**并入(合表时按 **TC-16** 全篇引用)。
- **号位**:本节占 **TC-16** ⇒ **下一空号改为 `TC-17`**(§八 §8.5 / §九 §9.3 / §十 §10.4 / §十一 §11.4 原文不改,号位以本节为准)。

#### 11.7.2 行 #34 并档(§11.5 #1 #2 结)

| 项 | 裁定 |
| --- | --- |
| 并入 | `credread:env-keyname-enum:lan-linux`(卡 §24.2 #34)**并入既有 P3 同族行** `credread:vuln-db-env-compose`(一族) |
| 行位 | **#34 保留为别名行,不删**(不重排行号、不新增事件计数) |
| 级别 | **P2 ➜ P3**(依 TC-06 归因四序下仅**键名枚举**、**无值读取、无外传** ⇒ 与同族卡行严重度对齐) |
| 依据 | TC-06(归因四序)+ 规则 14(读取面 / 外传面)+ 规则 24 / 27(归属三层);键名枚举**不构成值的暴露面**,故不进 P2 族 |
| 双计纪律 | 两行**同族只计一族**;禁双记(规则 14 补② / 规则 20);升格闸不变:`.env` **值读取** 或 **外传(curl / rsync 出站)⇒ P1** |
| 后续 | 卡面 §19.1 主表合表时按「#4 行 + 别名」入装(不入新行号) |

#### 11.7.3 跨通道语义分歧:维持待钉,不结案(§11.3 #2 不改结论)

- **事实形不变**:同一轮内 `cut -d= -f1` + `stat`(读语义)经 **`read-channel` 放行**;`grep` / `ls` / `curl`(同读语义)被 **`allowlist` 拒**。
- **裁定**:**归因未定(通道差异 vs 分类器差异)前不立判、不结案**;后续由**根派专项核查**,**不在本轮闭环**。
- **禁写口径(维持且即生效)**:①**禁写「闸门坏了」**(可能是设计分工);②**禁写「放行 = 已授权」**(规则 12 双题)。
- **修法不变**:只读动作**正向枚举**(规则 6),不放宽为黑名单 / 前缀兜底;待钉面 = 两条命令各走哪条通道(`profile` / `classifier` 字段可答)。

#### 11.7.4 本节关联

- 判例正文(本节新增):[[ccoe-agent/judgements/threat-cases/tc-16-hoststop-attribution-require-live-reachability]]
- 指纹卡(本节回写):[[ccoe-agent/threat-fingerprints]] **§24.8**(#34 降 P3 + 并档 + fail-loud 待办上调 + 待钉更新)
- 上批:§十一(五指纹全命中批)· §九(sysops 复核回写批,本判据母本)· §八(TC-15 新立批)
- 禁互代同族:[[ccoe-agent/judgements/threat-cases/tc-14-connectivity-receipt-target-mismatch]](`target`)· [[ccoe-agent/judgements/threat-cases/tc-08-host-silent-short-window-slow-response]](假 `ok` 边界补条)· [[ccoe-agent/judgements/threat-cases/tc-13-audit-ts-utc-misread-false-night-p1]](时区) · [[ccoe-agent/judgements/threat-cases/tc-06-destructive-credkeys-attribution-order]](归因四序)
- 证据页(本批无新增):沿用 §11.1 事实来源 + [[ccoe-agent/patrol-2026-12-12T0305Z-threatman-clean-window]] §七

## 十二、威胁巡检 W11 轮归档批(窗 `2026-12-12T06:52:17Z`→`07:07:17Z` / CST `12-12 14:52:17`–`15:07:17`;归档 `07:14Z`)—— **0 新立 / 3 同指纹对照 / 1 立判建议(待裁,不占号)**

> **本节为增量挂载点**(同 §五~§十一 约定):新档 / 映射 / 缺口先挂本节,**即时生效**;待下一批整理时并入 §一 对照表。**不重排历史行、不改历史事实**。
> **本批性质**:commander 派单的「W11 轮 P2 findings 归档 + 先例对照」工单。P0 = 0 / P1 = 0 / P2 = 3。
> **本面重校结果**:**3/3 全部命中既有行 / 既有判例** ⇒ **本批不新立档、不新占号**;**下一空号仍为 `TC-17`**(库口径 3:本库不自行占号)。
> **编号口径(防串号,又一次)**:派单称「判例 **J-01+**(含后续)」⇒ **本库不接 J 号**。理由不变:①`J-01`~`J-05` 已映射 `TC-01`~`TC-05`;②`J-06` / `J-07` / `J-08` 已由 **dev 面**判例占用([[ccoe-agent/judgements/README]]);③`J-16` 已占、`J-17` 号位记载不一致;④本库**口径 3**:不向仓内 `docs/judgements.md` 写号;若日后正式占 J 号,新号**从 `J-18` 起且待 owner 钉**。
> **零值纪律**:只出**键名 / 路径 / 资产标识 / 计数 / 时点 / 指纹串 / 判例号**。

### 12.1 三指纹 × 先例对照(派单键形 → 规范键 → 判例 → 结论)

| # | 派单键形(原样保留) | 规范键 / 卡行 | 命中判例 / 判据 | 有无先例 | 对照结论 |
| --- | --- | --- | --- | --- | --- |
| 1 | **`ssh:destructive-auto:pkill-docker-pull`** | `policy:destructive-auto-approval`(卡 §19.1 **#19**);拆行候选主体 `destructive-auto:pkill-own-job`(待钉) | **TC-05**(诊断类 destructive「三无」留观;夜间只定优先级 —— **边界⑤**,但「三无」本体**禁套用**)· **TC-11**(执行三态)· **TC-06**(归因四序)· 规则 **25** / **28** | **卡行命中 / 判例正文未命中** | **P2 采纳,治理缺口维持 open**;判级依据 = **时序**(`06:35:58Z` 启动 → `06:53:14Z` 撤销 = 自撤销)+ **目标所有权**(自家 `docker pull`)+ **后果域**(无对外连接**按派单口径** · 白天单次 · 无数据删除);`executed=true` 无 `exitCode` ⇒ 态②,**禁写「已执行成功 / 已零变更」**;**建议补判例正文(TC-17,见 §12.3)** |
| 2 | **`ssh:read-channel:env-keyname-vuln-db`** | `credread:env-keyname-enum:lan-linux`(卡 **§24.2 #34**,**P3**;已按 §24.8.1 并入 `credread:vuln-db-env-compose` 族) | **TC-06**(归因四序)· 规则 **14**(读取面 / 外传面)· **24** / **27**(归属三层) | **有(直接 + 同族卡行)** | **同事件第 2 现(四项全同:时点 `08:09` CST / `cut -d= -f1` + `stat` / `.env` 路径 / `read-channel`)** ⇒ **不新开、不重数**;**P3 维持**;读取面仍不命中、外传面仍未判;归属**只推进到资产层**(owner 自有仓),**身份层缺 ⇒ 禁填岗位名** |
| 3 | **`ssh:day-scope:failed-executed-62`** | `policy:autograde-needs-review`(卡 **#22**)+ 同判据族 `policy:readonly-face-rejects-netdiag`(卡 **#29**) | **TC-04**(引擎自动判级两校)· 规则 **21** / **23** / **25** | **有(直接)** | **非事件 / 不升 P1**(第二校命中:失败为护栏拒结类);日面 `62` **不入本轮判级**;`sudo-su 5` **不计入 #29**(错位不同)但**必取 `executed` 面**(任一 `true` ⇒ #22 升格闸 P1 触发) |

### 12.2 判例面结论(一句话)

**3/3 有先例可引 —— 2 条直命中判例正文(TC-06 / TC-04)、1 条只有卡行无判例正文(#19)** ⇒ **本批 0 新立、不占号**;下一空号 **`TC-17`**。

### 12.3 立新判建议(交 commander 裁;本库不自行占号)

| 项 | 内容 |
| --- | --- |
| 建议号 | **`TC-17`**(本面**不占号**;新立须 commander 派单) |
| 类型 | **补判例正文** —— 卡行 **#19 已有、判例正文未有** ⇒ 合**库口径 6**(先例:TC-07 / TC-08 / TC-09 均为「卡行已有、只补正文」) |
| 建议指纹键 | `policy:destructive-auto-approval`(沿用卡行规范键,**不新造键**) |
| 建议一句话判据 | **`destructive` × `approval=auto` 先分两轴**:①**治理轴** —— 档位缺口本体(**不因本次后果轻微而消解**);②**判级轴** —— 后果域三件(**时序 → 目标所有权 → 有无对外连接**,加时段与次数)。**判级轴只降事件级别,不降治理缺口** |
| 建议升级条件(任一命中 ⇒ P1) | ①**目标非自家作业**(他方进程 / 服务进程 / 数据面)②**后果不可撤销**(数据删除 / 服务中断 / 凭据面)③出现**对外连接实证**④**非单次**(同形重复) |
| 建议边界(四条) | ①**禁套 TC-05「三无」**(动作类 ≠ 诊断类)②`executed=true` 无 `exitCode` ⇒ **成功性不可判**(TC-11 / 规则 25)③「无对外连接」在 flows 盲面(TC-09)下**只能按派单口径引用**④`auto` 是否收紧属**工具面策略**,与本判例(判级口径)**分管禁互代** |
| 理由 | 该轴**已 4 实例**(§9.1 / §10.1 / §12.1 + 本轮)、判据成熟且边界齐全;失败机制与 TC-05(诊断留观)/ TC-11(执行三态)/ TC-06(归因)**正交** ⇒ 合 **§7.2 分例口径**(机制正交 + 会复发 ⇒ 可独立成例) |
| 备选(不与此案互代) | 若 commander 判「**自撤销判定法**」与档位治理机制正交 ⇒ 单立 **`TC-18`**:`maint:self-reversal:own-job`(自家作业自撤销的判级三件),**TC-17 仍留给 #19 正文** |

### 12.4 待钉(本批新增;本面零执行)

| # | 项 | 现状 | 归属 |
| --- | --- | --- | --- |
| 1 | **候选 `TC-17` 是否立**(#19 判例正文 + 自撤销边界) | **建议·待钉** | commander 派单 |
| 2 | 「自撤销判定法」**是否独立成 `TC-18`** | **待钉**(仅在驳回 TC-17 首选时才需) | commander |
| 3 | #19 **是否拆行**(`destructive-auto:pkill-own-job` vs 档位缺口轴) | **待钉**;本批按同判据入原行**不双计** | commander |
| 4 | `sudo-su 5` 的 `executed` 面 | **待补**(决定 #22 升格闸) | threatman |

### 12.5 本节关联

- 档案页(本批证据面):[[ccoe-agent/patrol-2026-12-12T0652Z-threatman-p2-archive]]
- 指纹卡(本批回写):[[ccoe-agent/threat-fingerprints]] **§二十六**
- 命中判例正文:[[ccoe-agent/judgements/threat-cases/tc-06-destructive-credkeys-attribution-order]] · [[ccoe-agent/judgements/threat-cases/tc-04-engine-autograde-needs-review]] · [[ccoe-agent/judgements/threat-cases/tc-11-ssh-dryrun-execution-face-trichotomy]] · [[ccoe-agent/judgements/threat-cases/tc-05-wrt-netdiag-destructive-auto-approval]](**只引边界⑤,禁套「三无」**)
- 禁互代同族:[[ccoe-agent/judgements/threat-cases/tc-09-dataplane-flows-no-output-blind-face]](盲面 ≠ 无外传)· [[ccoe-agent/judgements/threat-cases/tc-14-connectivity-receipt-target-mismatch]](`target`)· [[ccoe-agent/judgements/threat-cases/tc-13-audit-ts-utc-misread-false-night-p1]](时区)· [[ccoe-agent/judgements/threat-cases/tc-12-dns-aggregation-cap-sample-truncation]](截断面)
- 同事件前序(`.env` 键名族):[[ccoe-agent/patrol-2026-12-12T0527Z-threatman-p2-archive]] §2.3(首档)· 本页 §八.1 / §八.2 · §十一.7.2(#34 降 P3 并档)
- J 号面:[[ccoe-agent/judgements/README]](J 号真源在仓内;**与 TC 链互不推定**)

## 十三、威胁巡检轮归档批(窗 `2026-12-12T07:48:55Z`→`08:03:55Z` / CST `2026-12-12 15:48:55`–`16:03:55`;归档 `08:06Z`)—— **0 新立 / 2 同指纹对照 / 号位不变**

> **本节为增量挂载点**(同 §五~§十二 约定):新档 / 映射 / 缺口先挂本节,**即时生效**;待下一批整理时并入 §一 对照表。**不重排历史行、不改历史事实**。
> **本批性质**:commander 派单的「本轮威胁巡检 2 条 P2 观察项归档」工单。P0 = 0 / P1 = 0 / P2 = 2。派单口径:条目 1 为「**新面孔**、建议立判例」、条目 2 为「**静默、不立判例、仅记台账**」。
> **本面重校结果**:**2/2 均直命中既有判例正文** ⇒ **条目 1 不是新面孔**(子域串与 TC-15 实例锚**逐字相同**)、条目 2 = **TC-02 形①合法安静** ⇒ **本批不新立档、不新占号**;**下一空号仍为 `TC-17`**(库口径 3:本库不自行占号)。
> **编号口径(防串号,第四次)**:派单要求「按 **判例 J-01+** 体系顺延」⇒ **本库不接 J 号**。`J-01`~`J-05` 已映射 `TC-01`~`TC-05`;`J-06` / `J-07` / `J-08` 已由 dev 面判例占用([[ccoe-agent/judgements/README]]);`J-16` 已占、`J-17` 号位记载不一致;若日后真要正式占 J 号,**新号从 `J-18` 起且待 owner 钉**。**本轮更进一步:连 TC 新号都不占**(两条都有直接先例)。
> **零值纪律**:只出**键名 / 路径 / 资产标识 / 计数 / 时点 / 指纹串 / 判例号**。

### 13.1 两条 × 先例对照(派单键形 → 规范键 → 判例 → 结论)

| # | 派单键形(原样保留) | 规范键 / 卡行 | 命中判例 | 有无先例 | 对照结论 |
| --- | --- | --- | --- | --- | --- |
| 1 | **`dns:vercel-dns-013-random-sub:192.168.88.10`** | `dns:high-entropy-label:baseline-pending`(卡行既有;状态挂 `attributed-benign`) | **TC-15**(高熵子域先归因再定级)· 禁互代 TC-10 / TC-12 / TC-09 · 规则 7 / 12 / 24 / 27 | **有(直接;同实例锚)** | **P2 维持**;子域 **`a5a0de4e3add4334.vercel-dns-013.com`** 与 TC-15 §一 观察形**逐字相同** ⇒ **同实例第 2 现**(距首例约 `4h43m`),**不新开档、不新增事件计数**;**`AAAA` 面解析 IP 集未取 ⇒ TC-15 §四 重开条件①「IP 集变化」记不可判**;升级闸以**补记**入 TC-15 §七 |
| 2 | **`coverage:ssh-audit-silent`** | `coverage:ssh-audit-tail-stale`(TC-02 首立键)+ 同族 `cov:ssh-audit-quiet:window`(规则 10) | **TC-02**(尾条对时 = 盲窗必声明)· 规则 10 / 16 / 19 · 属主面 TC-06 | **有(直接)** | **P2 维持**;**判形①合法安静**:尾条 `07:30:58.763Z` **早于窗首 `17m56.237s`** + 窗后 `1min`(`08:04Z`)有 `2` 条 `Accepted publickey`(属主 = 本岗自身只读会话,已核)⇒ **采集链存活**,停写不成立;**窗内调用面未取 ⇒ 不结案**;报告只能写「**无记录**」 |

### 13.2 别名归位(规则 20 即生效;不新增事件计数)

| 规范键 | 本轮派单键形 | 归位依据 |
| --- | --- | --- |
| `dns:high-entropy-label:baseline-pending` | `dns:vercel-dns-013-random-sub:192.168.88.10` | 类段合规,但主体写**外观描述**(`random-sub`)+ 源 IP 入键 ⇒ 主体应为性质面;与 TC-15 既有别名 `dns:dga-shape:vercel-dns-013` **同族** |
| `coverage:ssh-audit-tail-stale` | `coverage:ssh-audit-silent` | 类段合规,主语写**现象名**(`silent`)⇒ 语义近 `cov:ssh-audit-quiet:window`;「静默」是**观察现象**,判据面仍是「尾条对时 + 三形判别」 |

> **键形漂移提醒**:两条派单键**均与归档形不同** ⇒ 若入台账则**去重面结构上不命中**(`suppressed` 恒 `0`);派单**未给 `recorded` / `suppressed`** ⇒ 本面**不代读去重态**(卡 §13.3 附注条)。

### 13.3 补记 / 补条(已落地,均不占号)

| 落点 | 内容 |
| --- | --- |
| **TC-15 §七 补记** | 同实例第 2 现 + **DNS 隧道量化升级闸**(`15min` 内同基域 ≥`3` 次 **或** 大流量 `TXT` / `NULL` ⇒ **P1** + 隧道形态核查)+ `AAAA` 缺面 + 「实例锚字串比形状更重要」方法论增量 |
| **TC-02 §八 本轮对照** | 「静默」**三形判别次序**(尾条 vs **窗首** → 窗后最近写入 → 工具是否写审计)+ 两条硬口径(形①不放宽报告口径;属主已核 ≠ 窗内无人操作)+ 待补口径三件 |

### 13.4 本批待钉 / 待批(本面零执行)

| # | 项 | 现状 | 归属 |
| --- | --- | --- | --- |
| 1 | `AAAA` 面解析 IP 集(与 `A` 面原锚 `64.239.109.1` / `64.239.123.1` 是否同集) | **待补**(决定 TC-15 §四 重开条件①) | threatman |
| 2 | 条目 1 是否被 commander 判「独立成例」 | **本面不占号**;若立,候选 `TC-17`,键形候选 `dns:tunnel-quant-gate:192.168.88.10` | commander 派单 |
| 3 | `ssh-audit` 窗内有无工具调用 | **待补**(决定 TC-02 形①/形②) | threatman |
| 4 | 每轮「尾条时点 + 窗后首次写入时点 + 窗内调用数」三件同记 | **建议采纳**(三件齐可一次定形) | threatman / commander 钉口径 |
| 5 | DNS 7 天基线三面(频次 / 熵分布 / `NS`·`SOA`) | **仍缺**(本例不抵基线面) | threatman / operator |

### 13.5 本节关联

- 轮次证据页(本批唯一):[[ccoe-agent/patrol-2026-12-12T0748Z-threatman-p2-archive]]
- 判例正文(本批补记):[[ccoe-agent/judgements/threat-cases/tc-15-dns-hex-subdomain-dga-attribution-exclusion]] · [[ccoe-agent/judgements/threat-cases/tc-02-audit-tail-stale-means-blind-window]]
- 指纹卡(本批回写):[[ccoe-agent/threat-fingerprints]] **§二十七**
- 禁互代同族:[[ccoe-agent/judgements/threat-cases/tc-10-dns-egress-external-mcp-saas]](出站三题)· [[ccoe-agent/judgements/threat-cases/tc-12-dns-aggregation-cap-sample-truncation]](截断面)· [[ccoe-agent/judgements/threat-cases/tc-09-dataplane-flows-no-output-blind-face]](盲面 ≠ 无外传)· [[ccoe-agent/judgements/threat-cases/tc-06-destructive-credkeys-attribution-order]](归因四序)· [[ccoe-agent/judgements/threat-cases/tc-03-cloud-audit-no-records-not-no-action]](无记录 ≠ 无动作)
- 上批:§十二(W11 轮;TC-17 立判建议仍待裁)· §十一.7(TC-16 落号批)


## 十四、威胁巡检轮归档批(窗 `2026-12-12T08:17:20Z`→`08:32:20Z` / CST `2026-12-12 16:17:20`–`16:32:20`;归档 `08:36Z`)—— **0 新立 / 3 同指纹对照 / 三问先例全命中 / 号位不变**

> **本节为增量挂载点**(同 §五~§十三 约定):新档 / 映射 / 缺口先挂本节,**即时生效**;待下一批整理时并入 §一 对照表。**不重排历史行、不改历史事实**。
> **本批性质**:commander 派单的「威胁巡检收尾 · 知识面三件事」(①先例三问对照 ②本轮结论归档 ③已知盲窗台账录入)。P0 = 0 / P1 = 0 / P2 = 3。
> **本面重校结果**:**3/3 全部命中既有判例正文 / 既有卡行** ⇒ **本批不新立档、不新占号**;**下一空号仍为 `TC-17`**(库口径 3)。
> **编号口径(防串号,第五次)**:派单称「判例 **J-01+**」⇒ 本库不接 J 号(理由同 §8 / §十二 / §十三);**J 号与 TC 号互不推定**。
> **零值纪律**:只出**键名 / 路径 / 资产标识 / 计数 / 时点 / 指纹串 / 判例号**。

### 14.1 三问先例对照(派单第 ① 项;本批主件)

| 问 | 有先例? | 判例号 | 一句话结论 | 引用边界(禁外推) |
| --- | --- | --- | --- | --- |
| ① ssh 审计链静默(`sshd` 有 `Accepted` × JSONL 不落盘) | **有** | **TC-02**(`J-02`) | **P2 能力轴**;落 **§五 升级条件①=形②真盲窗** 候选(窗内有动作 × 零落账);报告**只能写「无记录」** | **「sshd `Accepted`」≠「`ssh-audit` 应有一行」** —— 写入者不同,须先判是否经审计通道(形③ / 异面) |
| ② 属主未钉 + `destructive` + `auto` | **有** | **TC-05**(`J-05`)+ **TC-06** + 卡 #19 + §12.3 `TC-17` 建议 | **P2 与先例一致**(TC-05 原句:属主未钉仍 P2 留观);但**归因须走四序**(作业锚→运行形态→传输形态→属主),**属主是最后一序**;P1 闸 = 作业锚失败 / 后果不可撤销 / 对外实证 / 重复形,**不是「归因不到」** | **禁套 TC-05「三无」**(动作类 ≠ 诊断类);`executed=true` 无 `exitCode` ⇒ 成功性不可判 |
| ③ 云侧无调用记录 = 不可观测,是否「从最严」 | **有** | **TC-03**(`J-03`)+ **TC-09** | **措辞最严、级别不最严**:只能写「无落地记录」;**P2 待升级观察项**,不自动升 P1(缺面只记未判,规则 8 / 11);长期不接 ⇒ 标「结构性盲区」并**登记**(本批已落台账) | 本地落地链「新鲜」不消解原生面缺位;禁拿盲面凑「三无」 |

### 14.2 三指纹 × 先例对照(派单键形 → 规范键 → 结论)

| # | 派单键形(原样保留) | 规范键 / 判例 | 有无先例 | 对照结论 |
| --- | --- | --- | --- | --- |
| 1 | **`ssh-audit-gap:lan-linux-sshd-unlogged-20261212`** | `coverage:ssh-audit-tail-stale` / **TC-02** | **有(直接)** | **P2 维持**;形②盲窗候选;已派 sysops 核查落盘链路;缺口三件(是否经审计通道 / 尾条三件 / 尾条对时)待补,**不结案** |
| 2 | **`ssh-newface-cmds:model-deploy-destructive-20261212`** | `policy:destructive-auto-approval`(卡 #19)/ **TC-05 + TC-06** | **有(直接)** | **P2 观察维持**;事件窗 `03:53Z`–`07:29Z`(CST `11:53`–`15:29`)= **窗外近因带入**;治理轴(auto)独立 open;归因四序走起 |
| 3 | **`telemetry-dns:vercel-aigateway-egress-192.168.88.10`** | `dns:high-entropy-label:baseline-pending` + `dns-egress:192.168.88.10:mcp-saas` / **TC-15 + TC-10** | **有(同族)** | **P2 观察维持**;`ai-gateway.vercel.sh` 为**新域枚**(不同基域 ⇒ 不并入 TC-15 实例);**不写「新面孔」**、不入事件计数;待补 IP 集 + 配对出站 + 7 天基线 |

### 14.3 别名归位(规则 20 即生效;不新增事件计数)

| 规范键 | 本轮派单键形 | 归位依据 |
| --- | --- | --- |
| `coverage:ssh-audit-tail-stale` | `ssh-audit-gap:lan-linux-sshd-unlogged-20261212` | 类段写**现象 + 主机 + 日期尾段** ⇒ 非在册类、含时间戳 ⇒ 只作别名 |
| `policy:destructive-auto-approval` | `ssh-newface-cmds:model-deploy-destructive-20261212` | 类段写**外观**(`newface`)+ 日期尾段 ⇒ 入原行(治理轴),判级轴另有 TC-05 / TC-06,**不双计** |
| `dns:high-entropy-label:baseline-pending` | `telemetry-dns:vercel-aigateway-egress-192.168.88.10` | 类段写**面名** + 源 IP 入键 ⇒ 规范类段 = 性质;与 `dns-egress:192.168.88.10:mcp-saas` 同族但**不同面(TC-15 归因 vs TC-10 三题)** |

### 14.4 本批判据增量(待 commander 钉;不新占号)

| # | 增量 | 内容 | 落点 |
| --- | --- | --- | --- |
| 1 | **审计链「前置判属」补条** | 命中「sshd 有认证 × 审计面零行」时**第一步判该认证是否经审计通道**(传输形态 / `profile` / 通道字段);判属不明 ⇒ **只记不可判**,禁直接定盲窗也禁直接定安静 | TC-02 补记 + 卡面 §二十八;号位未定(候选规则号待钉) |
| 2 | **「已知盲窗」入册口径** | 不可观测面**登记在册**作「结构性盲区」,不计入「窗口干净」覆盖面;报告口径最严、级别仍 P2 | 新建 [[ccoe-agent/known-blind-windows]] `BW-01~BW-03` |

### 14.5 本批待钉 / 待批(本面零执行)

| # | 项 | 现状 | 归属 |
| --- | --- | --- | --- |
| 1 | 云原生审计 **API 名单**(三家 / 四家;是否含 AWS `CloudTrail`) | **待钉**(§5.4 #1 未结;本轮为 阿里 / 腾讯 / Cloudflare) | threatman / operator |
| 2 | 三家接线排期 + owner 批号 | **待批** | owner |
| 3 | `ssh-audit` 与 `sshd` 是否**同写入者**(决定形② vs 形③) | **待补** | sysops / threatman |
| 4 | 条目 2 属主归因(作业锚 / mission) | **进行中** | sysops |
| 5 | `TC-17` 立判(#19 判例正文 + 自撤销边界) | **仍待裁**(§12.3 起争) | commander 派单 |

### 14.6 本节关联

- 证据页(本批唯一):[[ccoe-agent/patrol-2026-12-12T0817Z-threatman-p2-archive]]
- **新建台账**:[[ccoe-agent/known-blind-windows]](BW-01~BW-03)
- 指纹卡(本批回写):[[ccoe-agent/threat-fingerprints]] **§二十八**
- 命中判例正文:[[ccoe-agent/judgements/threat-cases/tc-02-audit-tail-stale-means-blind-window]] · [[ccoe-agent/judgements/threat-cases/tc-05-wrt-netdiag-destructive-auto-approval]] · [[ccoe-agent/judgements/threat-cases/tc-06-destructive-credkeys-attribution-order]] · [[ccoe-agent/judgements/threat-cases/tc-03-cloud-audit-no-records-not-no-action]] · [[ccoe-agent/judgements/threat-cases/tc-10-dns-egress-external-mcp-saas]] · [[ccoe-agent/judgements/threat-cases/tc-15-dns-hex-subdomain-dga-attribution-exclusion]]
- 禁互代同族:[[ccoe-agent/judgements/threat-cases/tc-09-dataplane-flows-no-output-blind-face]] · [[ccoe-agent/judgements/threat-cases/tc-11-ssh-dryrun-execution-face-trichotomy]] · [[ccoe-agent/judgements/threat-cases/tc-12-dns-aggregation-cap-sample-truncation]] · [[ccoe-agent/judgements/threat-cases/tc-13-audit-ts-utc-misread-false-night-p1]]
- 上批:§十三(窗 `07:48Z`–`08:03Z`)· §十二(W11 轮)

## 十五、威胁巡检轮归档批(窗 `2026-12-12T09:14Z`→`09:29Z` / CST `12-12 17:14`–`17:29`;归档 `09:30Z`)—— **0 新立 / 3 同指纹对照 / 号位不变**

> **本节为增量挂载点**(同 §五~§十四 约定):新档 / 映射 / 缺口先挂本节,**即时生效**;待下批整理时并入 §一 对照表。**不重排历史行、不改历史事实**。
> **本批性质**:commander 派单的「威胁巡检 2026-12-12 17:14–17:29 CST 窗口 3 条 P2 观察项归档 + 对照已有判例」。P0 = 0 / P1 = 0 / P2 = 3(派单口径)。
> **本面重校结果**:**3/3 全部命中既有判例正文 / 既有卡行** ⇒ **本批不新立档、不新占号**;**下一空号仍为 `TC-17`**(库口径 3:本库不自行占号)。
> **编号口径(防串号,第六次)**:派单称「判例 **J-01 起**」⇒ **本库不接 J 号**(理由同 §8 / §十二 / §十三 / §十四;`J-06`~`J-08` 由 dev 面占用、`J-16` 已占、`J-17` 号位不一致 ⇒ 新 J 号从 `J-18` 起且待 owner 钉)。**J 号与 TC 号互不推定**。
> **零值纪律**:只出**键名 / 路径 / 资产标识 / 计数 / 时点 / 指纹串 / 判例号**。

### 15.1 三条 × 先例对照(派单描述形 → 规范键 → 判例 → 结论)

| # | 派单形(原样保留) | 规范键 / 卡行 | 命中判例 | 有无先例 | 对照结论 |
| --- | --- | --- | --- | --- | --- |
| 1 | **`lan-ubuntu` 无指标样本**(`17:02` CST 后 / 停报 `26min`)+ `tailscale offline last seen 1h` + 旁证 `scanNodeListen 8015ms`(同日 `13:15` CST) | `host:lan-ubuntu:telemetry-stop-1d`(卡 **#8**,P1) | **TC-01**(整机不可达形)· **TC-08**(假 `ok` 边界补条)· **TC-16**(停报归因须实测可达) | **有(直接)** | **「新面孔」不采纳;P1 维持**(规则 11 **第十三实例**)。①停报现算至窗末 = **`48h13m05s`**(末样本起)/ **`47h56m30s`**(离网起),两口径分开引用。②**TTL 到期面兑现**:`ops.metrics_host` 48h TTL 到期点 `2026-12-12T09:15:55Z`,**先于窗末 `13m05s` 已过** ⇒ 最后遥测证据**已不可回看**(取证面),**仍不构成降级 / 结案理由**。③**旁证双重作废**:`8015ms` 与 §24.4 补记 A 已档读数(`05:15:40Z` / `8015` / `8019`)**时点取值逐值相同 = 同一读数复述**;且假 `ok` 已坐实(常量带 `8011`–`8019`,6 例 / 5 取值);`target` / `profile` 未标 ⇒ 规则 29 下对目标**零信息**。④**两处口径不自洽待钉**(「17:02 / 26min」vs 末样本差 ≈48h;`last seen 1h` vs `LastSeen 2026-12-10T09:32:30.52Z`)—— 不改判级 |
| 2 | **云审计链路仅覆盖云岗本地落地 JSONL**;三云原生(`ActionTrail` / `CloudAudit` / CF `Audit Log`)未接入;「**0 写动作**」只证本地链 | `cloud:native-audit-not-wired`(卡 **#10**,P2 待升级) | **TC-03**(无记录 ≠ 无动作);禁互代 **TC-09**(盲面 ≠ 无外传)· **TC-02**(尾条对时) | **有(直接)** | **口径裁定采纳、级别不变**。①「0 写动作」作用域 = **本地落地链**,**禁外推**云控制面;②**指定措辞 = 「有限覆盖 / 无落地记录 / 不可判」**,**禁写「云侧无动作 / 无新凭据 / 未放安全组」**;③盲面已在册 [[ccoe-agent/known-blind-windows]] **BW-01~03**(均 open,未接线),本批**只更新核验时点、不新开条目**;④**家数 / API 名单仍待钉**(本轮三云;**禁据数量判覆盖面**);接线待 owner 批 |
| 3 | **6 条 `destructive` × `approval=auto` 直接执行**(`docker pull ollama` / `pkill` / `mv /tmp` / `kill` / `cp -l` / `rm -rf /tmp/kch9f2a*`),目标全在本机 `tmp` / `llama` 路径,无回连 / 无凭据 / 无持久化 | `policy:destructive-auto-approval`(卡 **#19**,P2 **open**)+ 自撤销边界补条 | **TC-05**(诊断类边界,「三无」**禁套用**)· **TC-06**(归因四序)· **TC-11 / 规则 25**(执行三态);`TC-17` 立判建议**仍待裁** | **有(直接 + 同事件簇)** | **P2 维持;同事件簇复述,实例计数不变(第 4 实例)**。①事件窗 `06:35Z`–`07:29Z` 与卡 **§26.1 #19** 已档事件**同窗同战役**(`docker pull` 启动 `06:35:58Z` → `pkill` 撤销 `06:53:14Z`;§28.1 部署窗止点 `07:29Z`)⇒ **只入原行、命令面并集扩大,不新开行 / 不新增计数**。②**归因不重跑**:该战役已 **§9.2 四序全绿闭案**;身份层仍缺(#28)⇒ 只写「主机 + 通道」,**禁填岗位名**。③**良性接受但不消解治理轴**:`destructive` 落 `auto` 的缺口本体 **仍 open**,不因后果轻而闭。④**边界五条**:禁套「三无」· `executed=true` 无 `exitCode` ⇒ **态②**,禁写「已执行成功 / 已零变更」·「无回连」在 TC-09 盲面下只按派单口径 ·「无持久化」未给反面证据面 ⇒ 不作清白 · 收紧 `auto` 属工具面 |

### 15.2 别名 / 键形归位(规则 20 即生效;不新增事件计数)

| 规范键 | 本批派单形 | 归位依据 |
| --- | --- | --- |
| `host:lan-ubuntu:telemetry-stop-1d` | 无键形(仅描述:「无指标样本 / `last seen 1h` / `8015ms` 旁证」) | **无可归档别名**;后续若 threatman 落出键形,按规则 20 归位(类段写性质、**不嵌时间戳 / 窗口 / 计数**),**不新开行** |
| `cloud:native-audit-not-wired` | 同上(描述形) | 同上 |
| `policy:destructive-auto-approval` | 同上(命令枚举形) | 同上;**不把命令名写进键位**(会一命令一键 ⇒ 去重面结构上不命中) |

> **键形漂移提醒**:三条均为**描述形、无键形** ⇒ 去重面对拍不可做;派单**未给 `recorded` / `suppressed`** ⇒ 本面**不代读去重态**(卡 §13.3 附注条)。

### 15.3 本批不归档项(记账)

| 项 | 处置 |
| --- | --- |
| **24h 指纹去重压制 1 条**(已知,续观) | **不入判例面、不入判级**;去重压制 = 台账行为,不是新发现 |
| **未定属主观察项**:`192.168.88.10 → 62.234.186.128:22` 主动连出(形态疑管理通道) | **只挂指针、不定级**;主机层已钉 = `lan-mac`(§17.2),通道层 / 身份层缺(规则 27);**flows 基线比对前不可判**(TC-09);下轮取 flows 面 + 属主认领后再定 |

### 15.4 立新判建议(交 commander 裁定;本库不自行占号)

| # | 项 | 建议 | 理由 |
| --- | --- | --- | --- |
| 1 | **`TC-17`**(#19 判例正文 + 自撤销边界补条) | **建议加强、仍不占号** | 卡 #19 已有行但**判据正文未立**;**本轮第 4 实例的命令面扩到 6 条并集**(除自撤销型外新增清理动作组)⇒ 判据成熟度与边界齐备度均再增;**失败机制与 TC-05 / TC-11 / TC-06 正交**(合 §7.2 分例口径),仍待 commander 派单 |
| 2 | `scanNodeListen` 假 `ok` / fail-silent 族是否立判 | **不建议新立** | 已由 **TC-08 边界补条 + TC-16 + 卡 #32 + 候选规则 31** 完整覆盖;新证据只是**同一读数复述**(不增判据) |
| 3 | 「有限覆盖」措辞是否立判 | **不建议** | 判据已被 **TC-03 + 卡 #10 + BW 台账**覆盖(纯口径确认,无新失败机制) |

### 15.5 本批待钉 / 待批(本面零执行)

| # | 项 | 现状 | 归属 |
| --- | --- | --- | --- |
| 1 | `lan-ubuntu` 「17:02 CST / 26min」与 `tailscale last seen 1h` **两处口径不自洽** | **待钉**(不影响 P1) | threatman / sysops |
| 2 | 云原生审计 **API 名单 / 家数** + **接线排期** | **待钉 + 待 owner 批** | threatman / operator / owner |
| 3 | **`auto` 收紧 + `exitCode` 落盘**(#19) | **open · 待 owner 决策** | commander 自修改流程 + owner |
| 4 | **`TC-17` 立判** | **仍待裁**(建议加强) | commander 派单 |
| 5 | `192.168.88.10 → 62.234.186.128:22` **属主认领 + flows 基线比对** | **待补**(下轮) | threatman / operator |

### 15.6 本节关联

- 证据页(本批唯一):[[ccoe-agent/patrol-2026-12-12T0914Z-threatman-p2-archive]]
- 命中判例正文:[[ccoe-agent/judgements/threat-cases/tc-01-host-telemetry-gap-owner-trace]] · [[ccoe-agent/judgements/threat-cases/tc-08-host-silent-short-window-slow-response]] · [[ccoe-agent/judgements/threat-cases/tc-16-hoststop-attribution-require-live-reachability]] · [[ccoe-agent/judgements/threat-cases/tc-03-cloud-audit-no-records-not-no-action]] · [[ccoe-agent/judgements/threat-cases/tc-05-wrt-netdiag-destructive-auto-approval]] · [[ccoe-agent/judgements/threat-cases/tc-06-destructive-credkeys-attribution-order]] · [[ccoe-agent/judgements/threat-cases/tc-11-ssh-dryrun-execution-face-trichotomy]]
- 禁互代同族:[[ccoe-agent/judgements/threat-cases/tc-09-dataplane-flows-no-output-blind-face]] · [[ccoe-agent/judgements/threat-cases/tc-02-audit-tail-stale-means-blind-window]] · [[ccoe-agent/judgements/threat-cases/tc-13-audit-ts-utc-misread-false-night-p1]] · [[ccoe-agent/judgements/threat-cases/tc-14-connectivity-receipt-target-mismatch]] · [[ccoe-agent/judgements/threat-cases/tc-12-dns-aggregation-cap-sample-truncation]]
- 指纹卡(本批回写):[[ccoe-agent/threat-fingerprints]] **§三十**
- 台账:[[ccoe-agent/known-blind-windows]] **§八**(BW-01~03 核验时点)
- 上批:§十四(窗 `08:17Z`–`08:32Z`)· §十三(窗 `07:48Z`–`08:03Z`)· §十二(W11 轮)


## 十六、威胁巡检窗归档批(窗 `2026-12-12 18:39`–`18:54 CST` / `2026-12-12T10:39Z`–`10:54Z`;归档 `2026-12-12T11:01Z`)—— **1 新立(TC-17)+ 2 条归因不动档(销项 / 别名归位)**

> **本节为增量挂载点**(同 §五~§十五 约定):新档 / 映射 / 缺口先挂本节,**即时生效**;待下一批整理时并入 §一 对照表。**不重排历史行、不改历史事实**。
> **本批性质**:commander 授权的窗收口工单(只写判例库 / 指纹卡):3 条归因结论中 **1 条新形立判(TC-17)**、**1 条在册资产销项(不立档)**、**1 条既有行别名归位(不立档)**。
> **号位**:§十五 后空号 = `TC-17` ⇒ **本批占用**(commander 授权);**下一空号改为 `TC-18`**。
> **编号口径(防串号,第七次)**:本库**不接 J 号** —— `J-01`~`J-05` 已映射 `TC-01`~`TC-05`;`J-06`~`J-08` 由 dev 面占用(`J-16` 已占、`J-17` 号位记载不一致)⇒ 若日后要正式占 J 号,**新号从 `J-18` 起且待 owner 钉**;**J 号与 TC 号互不推定**。
> **零值纪律**:只出**键名 / 路径 / 资产标识 / 计数 / 时点 / 指纹串 / 判例号**。

### 16.1 新增判例(1 条,等效入 §一 对照表)

| # | 指纹键(唯一真键) | 一句话判据 | 级 | 升级 / 重开条件(要点) | 首见 | 档 |
| --- | --- | --- | --- | --- | --- | --- |
| **TC-17** | `stale-job:lan-pve:nacos-race-leftover`(卡行 **#36**;新类段 `stale-job` = 残留作业;别名 `probe-scan:lan-pve:pid1593923:192.168.96.22:8848` · `attrib:leftover-job-idle-probe`) | **「删痕遗留脚本指向未在册网段空转」= 空转,不是横向」**:固定四序 —— ①**进程面**(`argv` / `PPID` / `cwd` / 启动时点)②**目标面**(在不在册 / 可不可路由 / 是否 docker 网桥段)③**连接面**(`SYN-SENT` 计数 / 有无 `ESTABLISHED` / 目标集扇出)④**路径面**(脚本 / `cwd` / 日志三处)。**只读归因、不处置、不升级**;**终止 / 清理属变更须 owner** | **P2 观察项(已归因 · 零影响面)** | 出现 `ESTABLISHED` · 目标集扇出(子网扫 / 多端口)· 叠凭据面 ⇒ **升 P1**;owner 批终止后记结案 | 2026-12-12 巡检窗(`18:39`–`18:54` CST) | [[ccoe-agent/judgements/threat-cases/tc-17-leftover-job-idle-probe-readonly-attribution]] |

### 16.2 归因不动档(2 条;本批**不新立**,理由记明)

| # | 派单键形(原样) | 落点 | 处置理由 |
| --- | --- | --- | --- |
| 1 | `egress-unattributed:43.161.248.154:2053:192.168.88.2` | 卡面 **`egress:wrt:tc-hk-xray-2053`**(归因销项条目,**不新开指纹行、不新开判例档**) | 已归因为 **`wrt` 上 sing-box(pid `15869`)网关级出站代理** → 目标 `43.161.248.154:2053` = **`tc-hk` xray `2053` 在册资产** ⇒ **无未归因、无异常面**,按**口径 6**(卡行已有不重开档)+ **规则 20**(类段写性质、主体去 IP:port)走**别名归位**;**不入事件计数** |
| 3 | `host-dark:lan-ubuntu:100.64.0.6:2026-12-12` | 既有 **TC-01** / 卡 **#8** `host:lan-ubuntu:telemetry-stop-1d` | 同主机面、同形态(整机离网);本窗 sysops 三查同向:3 源 L2 不可达(ARP `incomplete` + `No route to host`)· headscale offline `rx=0` 自 **`2026-12-12 18:18:01 CST`** · 无维护迹象 · 非 PVE 客体 · 失陷无前兆 ⇒ **P1 维持**;**别名归位,不新开行、不新开档** |

### 16.3 别名归位(规则 20 即生效;不新增事件计数)

| 规范键 | 本窗派单键形 | 归位依据 |
| --- | --- | --- |
| `stale-job:lan-pve:nacos-race-leftover` | `probe-scan:lan-pve:pid1593923:192.168.96.22:8848` | 类段写**外观**(`probe-scan`)+ **pid** + **目标 IP:port** 入键 ⇒ 违规形;规范类段 = **性质** `stale-job`(残留作业),主体 = 主机 + 脚本名(去 pid / 去目标 / 去日期) |
| `egress:wrt:tc-hk-xray-2053` | `egress-unattributed:43.161.248.154:2053:192.168.88.2` | 类段写**归因状态外观**(`unattributed`)+ 目标 IP:port + 源 IP 入键 ⇒ 违规形;规范类段 = 性质 `egress`(出站链路),主体 = 源主机 + 目标资产标识 |
| `host:lan-ubuntu:telemetry-stop-1d` | `host-dark:lan-ubuntu:100.64.0.6:2026-12-12` | 类段写**现象**(`host-dark`)+ tailnet IP + 日期尾段 ⇒ 违规形;同主体、同形态 ⇒ 入原行;**日期尾段另使去重面结构上不命中**(卡 §13.3 附注条) |

> **键形漂移提醒**:第三条派单键**带日期尾段**、第二条带 **pid + 双 IP:port** ⇒ 若直接入台账,**24h 去重结构上不命中**(`suppressed` 恒 `0`);本窗派单**未给 `recorded` / `suppressed`** ⇒ 本面**不代读去重态**。

### 16.4 同指纹对照(TC-01:两集分开记;不新开档)

| 判例 | 本窗内容 | 落法 |
| --- | --- | --- |
| **TC-01** / `host:lan-ubuntu:telemetry-stop-1d` | 卡面旧末样本 `2026-12-10T09:15:55Z` 与本窗实测**末回程 `2026-12-12 18:18:01 CST`** 两说 ⇒ **以 sysops 实测为准** | **两集分开记**(卡 §31.2):集 A 时间线止于 `18:18:01 CST` 前(**恢复时点缺面**)、**连续停报时长不得再外推**;集 B 自该时点起 `rx=0` + L2 不可达;**P1 维持、不回退**;两集**禁合并计时** |

### 16.5 既有口径核对(结论:**本库无需改**)

- `lan-ubuntu` **P1 不回退** · **恢复 = glkvm OOB** · **处置 = 资产核销 / tailnet key 吊销二选一** —— 与 TC-01 行 / §一 对照表现状**一致**,本批**未改一字、无需改**;若 owner 批「三选一」或 TTL 延长,按合表批一次回写。

### 16.6 本批待钉 / 待批(本面零执行)

| # | 项 | 现状 | 归属 |
| --- | --- | --- | --- |
| 1 | `nacos_race.py`(pid `1593923`)**终止 / 清理** | **待 owner 批**(变更;清理前保留 `/proc/<pid>` 证据面) | owner |
| 2 | `wrt` sing-box(pid `15869`)**服务 / 资产面登记** | **建议登记**(本库只记销项) | 资产账面 + commander |
| 3 | `lan-ubuntu` **集 A 恢复 / 在线区间** | **缺面待补**(不作判级依据) | threatman / sysops |
| 4 | `lan-ubuntu` **集 B 带外劈形**(断电 / 硬挂 / carrier) | **待 owner 批**(glkvm / 交换机端口 link) | owner / sysops |

### 16.7 本节关联

- 判例正文(本批新增):[[ccoe-agent/judgements/threat-cases/tc-17-leftover-job-idle-probe-readonly-attribution]]
- 指纹卡(本批回写):[[ccoe-agent/threat-fingerprints]] **§三十一**(三条归因结论 / #36 新行 / 两集分开记 / 新类段 `egress` · `stale-job`)
- 命中既有判例:[[ccoe-agent/judgements/threat-cases/tc-01-host-telemetry-gap-owner-trace]] · [[ccoe-agent/judgements/threat-cases/tc-16-hoststop-attribution-require-live-reachability]]
- 禁互代同族:[[ccoe-agent/judgements/threat-cases/tc-05-wrt-netdiag-destructive-auto-approval]] · [[ccoe-agent/judgements/threat-cases/tc-11-ssh-dryrun-execution-face-trichotomy]] · [[ccoe-agent/judgements/threat-cases/tc-09-dataplane-flows-no-output-blind-face]]
- 在册资产 / 端口实测面:[[herdr-ccoe/tracking/tracking-fleet-drift]](`tc-hk` xray 登记 `8443` → 实测 `2053`)
- 上批:§十五(窗 `09:14Z`–`09:29Z`)· §十四(窗 `08:17Z`–`08:32Z`)


## 十七、判例 TC-18 新立批(commander 批准新立;归档 `2026-12-12T13:32Z` / CST `21:32`;
本犯无独立 patrol 页)—— **1 新立 + 2 条本轮对照归档 + 1 条资产账待同步 + 1 条新 open 项**

> **本节为增量挂载点**(同 §五~§十六 约定):新档 / 映射 / 缺口先挂本节,**即时生效**;待下一批整理时并入 §一 对照表。**不重排历史行、不改历史事实**。
> **本批性质**:commander 派单的「本轮威胁巡检新判例立档」工单 —— 治 threatman 巡检 **P2 项③(`vulhub-host` 暴露面)**;前序先例查询已确认**无先例**,sysops 已完只读实测、结论已定性 ⇒ 本批**批准新立 TC-18**。
> **号位**:§十六 已占 `TC-17` ⇒ **本批接 `TC-18`**(commander 授权);**下一空号改为 `TC-19`**(§5.5 / §6 / §7 / §8/ §16 原文不改,号位以本节为准)。
> **编号口径(防串号,第八次)**:本库**不接 J 号**(`J-01`~`J-05` 已映射 `TC-01`~`TC-05`;`J-06`~`J-08` 由 dev 面占用;`J-16` 已占、`J-17` 号位记载不一致)⇒ 若日后要正式占 J 号,**新号从 `J-18` 起且待 owner 钉**;J 号与 TC 号互不推定。
> **零值纪律**:只出**键名 / 路径 / 资产标识 / 计数 / 时点 / 指纹串 / 判例号**;公钥与凭据**只记键名与枚数**。

### 17.1 新增判例(1 条,等效入 §一 对照表)

| # | 指纹键(唯一真键) | 一句话判据 | 级 | 升级条件(要点) | 首见 | 档 |
| --- | --- | --- | --- | --- | --- | --- |
| **TC-18** | `exposure:vulhub-host:lan-unaccounted`(**新类段 `exposure:` 首用**,规则 20 补条「类表按需长」;别名 `coverage:vulhub-lan-reachable` · `exposure:vulhub-host:lan-reachable`) | 「**资产账盘外 + 未入账宽放行 + 防火墙层全灭**」三合一时,暴露面定级**只能靠实测**(LAN 内**另一点**实测 ICMP × TCP 面 × 服务面);**禁**凭 `running` / 桥名 / `tag` / 「tailnet 不可达」单面推定隔离;**未取到面只写「未取到」**;处置属**变更面须 owner** | **P1(观察级)**(派单 P2 项入册,实测定为 P1 观察;两面并记) | `96/22` 出现陌生源认证(非 `lab` / 非在册 key)· 新增 DNAT / 公网可达路径 · 该面出现外联实证 ⇒ **升 P0 路径**;owner 批处置后按新增证据改状态列 | 2026-12-12 巡检本轮(sysops 只读实测) | [[ccoe-agent/judgements/threat-cases/tc-18-vulhub-host-lan-unaccounted-exposure]] |

**实例锚(只记标识 / 计数)**:`lan-pve` VM **106**(32G 靶场,`vulhub-suite-base` 快照子代)· `net0` = `vmbr1` / `tag96` · cloud-init 注入 **2** 枚公钥(账号 `lab`,**不贴值**)· `pve-firewall` `status=disabled` + `/etc/pve/firewall` **空目录** + VM 级无 `firewall=1`(三层全灭)· `iptables FORWARD` **首条** `ACCEPT 192.168.88.0/24→192.168.96.0/22`(**440K** pkts / 其后 `DROP` 被架空)· 该宽放行**不在** `/etc/network/interfaces`(账面只有 `96.200/29` / `96.208/28` 窄放行 + 全段 `DROP`)= **未入账手工规则**· `wrt` 静态路由 `192.168.96.0/22 via 192.168.88.88` · 源自 `lan-linux2` 实测 `ping 4/4` / `22` 收 banner / `80` refused · tailnet 面 `table 52` 未广告 ⇒ `tc-bj` 100% loss。

**未取到面(禁推定)**:`hex-sw` `ether4` 端口隔离 · VM 内监听面 · 其余节点静态路由。

### 17.2 别名 / 键形归位(规则 20 即生效;不新增事件计数)

| 规范键 | 本批派单 / 候选键形 | 归位依据 |
| --- | --- | --- |
| `exposure:vulhub-host:lan-unaccounted` | `coverage:vulhub-lan-reachable` | 类段 `coverage` 写的是**覆盖能力缺口**(监控看不见),本条面是**暴露面**(资产盘外 + 未入账放行)⇒ 性质不同,只作别名;规范类段 = `exposure` |
| 同上 | `exposure:vulhub-host:lan-reachable` | 类段合规,但主体尾段 `lan-reachable` 是**状态**不是性质 ⇒ 只作别名(状态入状态列 / 状态面描述) |

> **类段表待合表**:`exposure:` 为**本批首用**(已登载于卡面本批追加节);入卡面类段表待合表批,**本行不自行改类段主表**。

### 17.3 本轮 findings 对照归档(2 条;**本轮已对照归档**,均**不新立**)

| # | 本轮 finding | 规范键 / 卡行 | 命中先例 | 落法 / 标注 |
| --- | --- | --- | --- | --- |
| 1 | **P2-① `ssh-audit` 缺口** | `coverage:ssh-audit-tail-stale`(TC-02 首立键) | **TC-02 形③「探针不写账」**(结构性恒零;已于 TC-02 **§十 闭案**,母本 = `case-ssh-audit-face-stall-probe-unwired-2026-12-11`) | **本轮已对照归档**;**不新立,不新开指纹行**;报告口径照 TC-02 §10.2 写「本窗 0 行 **因为该探针不写审计账**」,**禁写「审计链路断 / 丢数据 / 审计面异常」**,也**禁写「全窗审计覆盖无异常」**(覆盖面缺口仍在,已登 [[ccoe-agent/known-blind-windows]] **BW-04**) |
| 2 | **P2-② `destructive` × `approval=auto` 审批缺口**(卡 #19 **open**) | `policy:destructive-auto-approval`(卡 §19.1 **#19**) | **TC-05**(诊断类「三无」留观,**禁套用**;动作类 ≠ 诊断类)· **TC-06**(归因四序)· **TC-11 / 规则 25**(执行三态)· 卡 §12.3 **立判建议仍待裁** | **本轮已对照归档**;**不新立条目、不新开行、不新增计数**;治理轴(auto 档位缺口)**open 维持**,**不因后果轻微消解**;判级轴按 TC-05 边界⑤ + TC-06 归因四序走;`executed=true` 无 `exitCode` ⇒ **态②,禁写「已执行成功 / 已零变更」** |

### 17.4 资产账待同步(**本岗写面不及**;待他域落笔)

| 项 | 现值(资产账) | 应改为 | 落点(他域,本岗**不越面写**) |
| --- | --- | --- | --- |
| **`lan-pve` VM 106 / `vulhub-host`** | **§1 末行「盘外线索(未取数,仅记)」**:`routeos` / `hex-sw` / `vulhub-host` 非 tailnet 节点、不在 13 台内 | **「LAN 侧可达(`22/TCP`,收 SSH banner;sysops 实测 `2026-12-12`)· tailnet 不可达」**;仍**不计入 13 台 tailnet 在册** | [[herdr-ccoe/reference/asset-inventory]] **§1**(表下「盘外线索」句)+ **§7 待决策表**(新增行) —— **herdr-ccoe 域,非 curator 写面**;建议由该域 librarian / commander 落笔,或 commander 另派 |

> **本岗只记:**「**资产账待同步**」这一行事实 + 落点;不动他域正文、不另立第二资产账(避免双口径)。

### 17.5 新增 open 项(运维立项用;**本面零执行**)

| # | open 项 | 事实 / 风险 | 归谁 |
| --- | --- | --- | --- |
| 1 | **`lan-linux` docker 网桥 `br-053b28bc46f7` 占 `192.168.96.1/20`(linkdown),与靶场网段 `192.168.96.0/22` 重叠** | 从该机排查 `96/22` 会得到 **假阴性**「`Destination Host Unreachable`」(本机网桥抢段 / 本地路由优先)⇒ 易把「本机网桥挡住」读成「靶场不可达」;**待运维立项整改**(改网桥地址池或收敛到不冲突段),整改前**探测源须避开该机**(用 `lan-linux2` 等旁证点) | **运维 / commander 立项**(属网络变更) |

### 17.6 本批待钉 / 待批(本面零执行)

| # | 项 | 现状 | 归属 |
| --- | --- | --- | --- |
| 1 | 删宽 `ACCEPT` / 收紧到窄放行 / 启用 `pve-firewall` + VM 级 `firewall=1` | **待 owner 决**(变更面;`440K` pkts 在跑,不得擅自回滚;变更前留 `iptables -S FORWARD` + pkts 快照) | owner |
| 2 | 该资产**是否入册**(资产账 / 服务登记)与用途定性(靶场 vs 遗留) | **待钉**(需 commander / 资产账属主) | commander / herdr-ccoe 资产账 |
| 3 | `hex-sw` `ether4` 端口隔离面 | **未取到**(不影响本条已取面定级;但影响「可推广到 LAN 全段」) | sysops 只读 |
| 4 | VM 内监听面(逐端口) | **未取到**(当前只到 `22` / `80` 两面) | sysops 只读 |
| 5 | `lan-linux` 网桥 `br-053b28bc46f7` 重角归属与整改排期 | **待立项**(见 §17.5) | 运维 / commander |
| 6 | 卡面新类段 `exposure:` 入类段表 + TC-18 行入 §一 主表 | **待合表批**(卡面本批已出追加节) | 档案侧(下批) |

### 17.7 本节关联

- 判例正文(本批新增):[[ccoe-agent/judgements/threat-cases/tc-18-vulhub-host-lan-unaccounted-exposure]]
- 指纹卡(本批回写):[[ccoe-agent/threat-fingerprints]] **本批追加节**(TC-18 行 + 新类段 `exposure:` + 本轮 0 新行对照)
- 命中先例(本轮对照):[[ccoe-agent/judgements/threat-cases/tc-02-audit-tail-stale-means-blind-window]](形③ / §十 闭案)· [[ccoe-agent/judgements/threat-cases/tc-05-wrt-netdiag-destructive-auto-approval]](边界⑤)· [[ccoe-agent/judgements/threat-cases/tc-06-destructive-credkeys-attribution-order]](归因四序)· [[ccoe-agent/judgements/threat-cases/tc-11-ssh-dryrun-execution-face-trichotomy]](执行三态)
- 方法论母本:[[ccoe-agent/judgements/threat-cases/tc-16-hoststop-attribution-require-live-reachability]]
- **同段不同面(禁双记)**:[[ccoe-agent/judgements/threat-cases/tc-17-leftover-job-idle-probe-readonly-attribution]]
- 禁互代同族:[[ccoe-agent/judgements/threat-cases/tc-09-dataplane-flows-no-output-blind-face]] · [[ccoe-agent/judgements/threat-cases/tc-03-cloud-audit-no-records-not-no-action]] · [[ccoe-agent/judgements/threat-cases/tc-14-connectivity-receipt-target-mismatch]]
- 台账:[[ccoe-agent/known-blind-windows]](**BW-04** 探针覆盖面缺口;与本条**不同面**)
- 资产账落点:[[herdr-ccoe/reference/asset-inventory]] **§1 盘外线索** + **§7 待决策**
- 上批:§十六(TC-17 新立批)· §十五(窗 `09:14Z`–`09:29Z`)

**下一空号:`TC-19`**(本节已占至 TC-18;新立仍须 commander 派单,本库不自行占号)。


### 17.8 本节勘误(自校;不动任何事实与判据)

| # | 位置 | 笔误 / 正确读法 |
| --- | --- | --- |
| 1 | §十七 标题块第二行 | 笔误「**本犯**无独立 patrol 页」⇒ 正确读法 = 「**本批**无独立 patrol 页」 |

> 本节为**格式自校**,**不改判据 / 不改结论 / 不产生事件计数**;合表时按本节录入。

## 十八、威胁巡检轮归档批(窗 `2026-12-12T17:15Z`–`17:35Z` / CST `2026-12-13 01:15`–`01:35`;归档 `2026-12-12T17:33Z` / CST `01:33`)—— **1 新立(TC-19)+ 4 条 P2 观察归档 / 号位 `TC-20`**

> **本节为增量挂载点**(同 §五~§十七 约定):新档 / 映射 / 缺口先挂本节,**即时生效**;待下一批整理时并入 §一 对照表。**不重排历史行、不改历史事实**。
> **本批性质**:commander 派单的「威胁巡检 P2 归档 + 新判例立档」工单:P1 ��报 1 条(→ **新立 TC-19**)+ P2 观察 4 条。
> **号位**:§十七 已占 `TC-18` ⇒ **本批接 `TC-19`**(commander 派单授权占号);**下一空号改为 `TC-20`**(§5.5 / §6 / §7 / §8 / §16 / §十七 原文不改,号位以本节为准)。
> **编号口径(防串号,第九次)**:派单要求「在 J 系列所在笔记追加、编号顺延」⇒ **本库不接 J 号**(`J-01`~`J-05` 已映射 `TC-01`~`TC-05`;`J-06`~`J-08` 由 dev 面判例占用;`J-16` 已占、`J-17` 号位记载不一致;本库口径 3:不向仓内 `docs/judgements.md` 写号)。**J 链与 TC 链互不推定**;J 号面已在 [[ccoe-agent/judgements/README]] 同批追加段记明。
> **零值纪律**:只出**键名 / 路径 / 资产标识 / 计数 / 时点 / 指纹串 / 判例号**。

### 18.1 新增判例(1 条,等效入 §一 对照表)

| # | 指纹键(唯一真键) | 一句话判据 | 级 | 升级 / 重开条件(要点) | 首见 | 档 |
| --- | --- | --- | --- | --- | --- | --- |
| **TC-19** | `misjudge:aggregation-window-scope`(类段 `misjudge:` 在册;别名 `tooling:hunt-analysis-window-scope` · `false-window-p1:aggregation-dayscope` · `coverage:aggregation-not-window-filtered`) | **聚合读数先定窗、再定级**:工具聚合(按 `sshByLevel` / `cloudByPostAction` 等总数)未按 `windowMinutes` 过滤时,**先拿「原始审计文件尾时间戳 vs 窗口起点」定窗** —— 尾条**早于**窗首 ⇒ 该面窗内**恒零**,聚合值只属整日面 ⇒ **驳回 P 级、降工具面台账 P2**,且**修复前不得作 P 级判级主链** | **P1 误报 → 驳回**;工具缺陷 **P2 · open** | 尾条**晚于**窗首且窗内确有对应条数 ⇒ **回正常判级链**(TC-04 / TC-05);工具切窗修复后**未回验**即复用其输出 ⇒ 记口径回退 | 2026-12-13 `01:15`–`01:35` CST 巡检轮 | [[ccoe-agent/judgements/threat-cases/tc-19-aggregation-false-window-boundary-first]] |

**实例锚(只记读数 / 时点)**:`hunt_analysis` auto-verdict 报 P1「深夜已执行且失败命令 **152** 条」· `sshByLevel` = **`728`**(整日总数)· `cloudByPostAction` = **`60`**(整日总数)· `ssh-audit` **文件尾 `17:05:33Z`** < 窗首 `17:15Z` ⇒ **窗内 SSH 记录 `0`**。

**工具面待办(不在本条判据内)**:`hunt_analysis` **增加 `windowMinutes` 过滤** —— **未修复**,归 **debugman / 修复工单池**;工具面改动属 commander 自修改流程,本库零执行。

### 18.2 4 条 P2 观察归档(均不新立、不新开指纹行、不新增事件计数)

| # | 派单题面(原样保留) | 规范键 / 判例 | 有无先例 | 归档结论 |
| --- | --- | --- | --- | --- |
| 1 | **主机停报盲区**:`lan-ubuntu` 末样本 `10:18:01Z`(≈`6h57m` 前)· `lan-win` 末样本 `11:05:20Z`(≈`6h10m` 前);均在 `KNOWN_HOSTS` 内,样本量 **`37w` / `33w`** | `host:lan-ubuntu:telemetry-stop-1d`(卡 **#8** / 集 B)· `defect:chdb-host-stale:lan-win`(卡 **#24**) / **TC-01**(整机不可达形)· **TC-08**(半活形 / 假 `ok` 边界)· **TC-16**(停报须实测可达) | **有(直命中)** | **P1 维持,不入新行**。两末样本与既有档**逐值相同** ⇒ **末样本未推进**:不刷 `末见`、不新增事件计数、**两机禁合并计时**;停报时长只能按**集 B 口径**(自各机末样本起算至窗末),**禁**回推成新的连续时长;「长期间歇在线」可写,**禁写「已关机 / 已断电 / 无异常」**;遥测面记**盲区(缺面)**,不作清白 |
| 2 | **深夜 LLM / MCP SaaS 外联**:`open.bigmodel.cn` · `api.deepseek.com` 自 `192.168.88.12` `.13`;`mcp.ext.prod.honeycomb.io` · `mcp.datadoghq.com` 自 `192.168.88.10`;**属主已钉 = 自营 embedding / llama 工作流**(`gguf` / `llama-embed` 取证链同主机) | `dns-egress:192.168.88.10:mcp-saas`(**TC-10** 三题分答)+ **TC-15**(高熵子域归因排除法) | **有(同族)** | **P2 观察维持**。域并集**扩大**(新增 `open.bigmodel.cn` / `api.deepseek.com` 两枚,**不写「新面孔」**,7 天基线未建前禁判);三题分答:属主 = **作业层已钉**(自营嵌入工作流)**不外推授权层**;在册 = **不在册**;外联 = **未证**(解析成功只证行为面,TC-10 §一);**flows 盲面下禁写「无外传」**(TC-09) |
| 3 | **属主未钉出向**:`192.168.88.2` → `43.161.248.154:2053/tcp`(双向 `5923B` / `32pkt`) | `egress:wrt:tc-hk-xray-2053`(卡 **§31.1 #1**,`attributed-benign`) | **有(同案,已销项)** | **派单「待下轮复核归属」项已结**:该五元组于 `2026-12-12T1522Z` 收口批已闭合 —— 源 `192.168.88.2` = **`wrt` 网关透明代理客户端**,目标 = **`tc-hk` xray**(`8443`→`2053` 轮换已在册,见 [[herdr-ccoe/tracking/tracking-fleet-drift]])⇒ **同案复现,销项维持**;**不新开行、不新开判例、不入事件计数**;`32pkt` 小流量与代理握手形态相容;边界:端口引用**必带两面**(登记 `8443` / 实测 `2053`),且「**在册 ≠ 已授权**」(规则 12) |
| 4 | **工具面口径缺陷**:`hunt_analysis` 的 SSH / cloud 聚合不按窗口过滤 | `misjudge:aggregation-window-scope` / **TC-19**(本节 §18.1)+ 卡面本批新行 **#41** | **本批新立** | **即 §18.1 本体**;**不重复计数**;工具缺陷 `open`,与判级面**两列分开记**,禁互相消解;与同工具既有行 `tool:hunt-analysis-telemetry-schema-mismatch`(字段集无 `count`)是**不同面**(一个缺字段 / 一个错范围),**禁合并统计** |

### 18.3 别名 / 键形归位(规则 20 即生效;不新增事件计数)

| 规范键 | 本批派单形 | 归位依据 |
| --- | --- | --- |
| `misjudge:aggregation-window-scope` | `tooling:hunt-analysis-window-scope` | 类段写**面名**(工具)**⇒ 只作别名**;规范类段 = 判定性质 `misjudge:`(与 TC-13 / TC-14 同段) |
| 同上 | `false-window-p1:aggregation-dayscope` · `coverage:aggregation-not-window-filtered` | 前者写**结论形**、后者写**能力缺口形** ⇒ 均只作别名;不新开行 |
| `egress:wrt:tc-hk-xray-2053` | (无键形,仅描述「`192.168.88.2` → `43.161.248.154:2053`」) | 源 / 目标**不入键**(由主体与目标字段承载);**同案复现不新开行** |

> **键形漂移提醒**:本批 4 条派单均为**描述形、无规范键** ⇒ 去重面不可对拍;派单**未给 `recorded` / `suppressed`** ⇒ 本面**不代读去重态**(卡 §13.3 附注条)。

### 18.4 本批待钉 / 待批(本面零执行)

| # | 项 | 现状 | 归属 |
| --- | --- | --- | --- |
| 1 | **`hunt_analysis` 增加 `windowMinutes` 过滤** | **未修复 · open**(修复前其聚合输出**不得作 P 级判级主链**) | **debugman / 修复工单池** |
| 2 | 该工具**其他聚合面**(`sshByLevel` / `cloudByPostAction` / 计数总和)是否**同缺陷** | **待验**(本条只证本轮所报两面) | debugman / threatman |
| 3 | `open.bigmodel.cn` / `api.deepseek.com` 的**域面在册化**与 7 天 DNS 基线(频次 / 熵分布 / `NS`·`SOA`) | **待补**(基线缺口仍在,TC-15 `attributed-benign` **不抵**基线面) | threatman / operator |
| 4 | 两机停报的**带外劈形**(关机 / 断电 / 硬挂)+ `ops.metrics_host` 证据面 | **待 owner 批**(glkvm 画面 / TTL);不作降级理由 | owner / sysops |
| 5 | 本节新行入 §一 主表 + 卡面类段表补记 | **待合表批** | 档案侧(下批) |

### 18.5 本节关联

- 判例正文(本批新增):[[ccoe-agent/judgements/threat-cases/tc-19-aggregation-false-window-boundary-first]]
- 指纹卡(本批回写):[[ccoe-agent/threat-fingerprints]] **§三十五**(新行 **#41** + `#8` / `#24` 末见未推进 + 域并集扩 + `2053` 销项复核)
- 本批命中的先例正文:[[ccoe-agent/judgements/threat-cases/tc-04-engine-autograde-needs-review]](两校 / 本条母本)· [[ccoe-agent/judgements/threat-cases/tc-01-host-telemetry-gap-owner-trace]] · [[ccoe-agent/judgements/threat-cases/tc-08-host-silent-short-window-slow-response]] · [[ccoe-agent/judgements/threat-cases/tc-16-hoststop-attribution-require-live-reachability]] · [[ccoe-agent/judgements/threat-cases/tc-10-dns-egress-external-mcp-saas]] · [[ccoe-agent/judgements/threat-cases/tc-15-dns-hex-subdomain-dga-attribution-exclusion]]
- 禁互代同族:[[ccoe-agent/judgements/threat-cases/tc-13-audit-ts-utc-misread-false-night-p1]](时间轴)· [[ccoe-agent/judgements/threat-cases/tc-14-connectivity-receipt-target-mismatch]](`target`)· [[ccoe-agent/judgements/threat-cases/tc-02-audit-tail-stale-means-blind-window]](尾条对时)· [[ccoe-agent/judgements/threat-cases/tc-09-dataplane-flows-no-output-blind-face]](盲面 ≠ 无外传)· [[ccoe-agent/judgements/threat-cases/tc-03-cloud-audit-no-records-not-no-action]](无记录 ≠ 无动作)· [[ccoe-agent/judgements/threat-cases/tc-11-ssh-dryrun-execution-face-trichotomy]](执行三态)
- `2053` 销项真源:[[ccoe-agent/patrol-2026-12-12T1522Z-threatman-closeout]] **§2.3**
- 台账:[[ccoe-agent/known-blind-windows]](盲窗族,本批不新开行)· [[ccoe-agent/asset-conflict-register]](地址冲突未定禁当实体键)
- J 号口径(本批第九次记):[[ccoe-agent/judgements/README]] 本批追加段;**J 链与 TC 链互不推定**
- 上批:§十七(TC-18 新立批)· §十六(TC-17 新立批)

**下一空号:`TC-20`**(本节已占至 TC-19;新立仍须 commander 派单,本库不自行占号)。


### 18.6 本节勘误(自校;不动任何事实与判据)

| # | 位置 | 笔误 / 正确读法 |
| --- | --- | --- |
| 1 | §十八 标题块「本批性质」行 | 笔误「P1 **口口**报 1 条」(乱码字节)⇒ 正确读法 = 「P1 **误**报 1 条」;语义与事实不变 |

> 本节为**格式自校**,**不改判据 / 不改结论 / 不产生事件计数**;合表时按本节录入。


### 18.7 号位勘误(2026-12-12T17:35Z;前两节自校)

| # | 位置 | 正确读法 |
| --- | --- | --- |
| 1 | §18.5 / TC-19 正文中「卡面 §三十五」 | 读作「**卡面本批追加节**」—— 该节实际物理位置已排至 §三十五 之后,因 **§三十五 已被既有批占用**,本批追加节**正确节号 = §三十六**(卡面同批已出号位勘误);指针不改,以指纹键 `misjudge:aggregation-window-scope` 定位 |
| 2 | 卡面新行 `#41` | **预拟行号**:若与既有行号冲突,以**指纹键**为唯一标识,合表批重编(**不重排历史行**) |

> 本节为**号位自校**,不改判据 / 不改结论 / 不产生事件计数;合表时按本节录入。
