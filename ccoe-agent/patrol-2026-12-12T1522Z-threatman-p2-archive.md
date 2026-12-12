---
name: patrol-2026-12-12T1522Z-threatman-p2-archive
title: 威胁巡检 P2 台账 · 2026-12-12 23:37 轮(窗 CST 23:22–23:37 / `15:22Z`–`15:37Z`)· 攻击/越权/泄露零证据(限已接线面)· P0/P1=0 仅派单口径(卡面两机 P1 维持)· 6 条 P2 + 1 覆盖缺口全命中先例(唯 `47.112.201.254` 新面孔)· 判例对照四轴出齐 · 0 新指纹行 · 0 新判例号
status: archived
date: 2026-12-12
tags: [patrol, threat, threatman, p2, telemetry, coverage, cloud-audit, fingerprint, judgement, egress, dns, flows, ccoe-agent]
---

# 威胁巡检台账(窗 `2026-12-12T15:22Z`→`15:37Z` / CST `2026-12-12 23:22`–`23:37`;归档 `15:40Z` / CST `23:40`)

> **本页是什么**:commander 派单的 threatman 轮回执归档页(**威胁巡检日志**),兼**判例对照件**(任务 B 四轴)。一条笔记收口:只记**结论 + 判例号 + 关键证据指针**,**不贴大段原文、不复跑探测、不重算台账计数**。
> **归档族选择(为何不新建 devlog / research)**:ccoe 域威胁巡检日志的**既定形** = `ccoe-agent/patrol-<窗起>Z-threatman-*.md`(已在册 20+ 页,本页为第 21 页)⇒ 按「更新旧档优于建新档 / 同族不裂形」**沿族归档**;`devlog` 只留指针(§十)。
> **结论(一句话)**:**攻击 / 越权 / 泄露零证据**成立 —— **但仅在已接线面上成立**;而 **`P0/P1 = 0` 只是派单口径**:卡面 **#8 `lan-ubuntu` / #24 `lan-win` 两行 P1 维持**(规则 11:派单 P2 = 缺面记账 ≠ 降级裁定)。
> **本轮最有价值的两个发现(给下轮用)**:①**`62.234.186.128` 不是「属主待钉」的新面孔** —— 它是在册资产 `tc-bj`,`21116` = 登记在册的 **rustdesk hbbs**(口段 `21115-21119`),`3478` = headscale **内嵌 DERP 的 STUN 口**,两者在**同一台机上并存**(派单「疑自建中继**或** RustDesk」的二选一前提不成立);②**`flows` 面本轮给出了可判读数**(出站 / STUN 三类),这与 **TC-09「`nsm.flows` 零行 = 盲面」** 的长期状态**必须对拍** —— **本面不自行宣布 TC-09 关闭**(见 §六 #2)。
> **唯一无先例项**:`47.112.201.254:3478` —— 全库检索 **0 命中** ⇒ **「无先例,属新面孔」**;但形态 = `3478`/STUN,与 Tailscale 打洞族同形,**新面孔 ≠ 可疑**(规则 7)。
> **事实来源**:commander 派单转述的 threatman 回执(窗 + 6 条 P2 + 1 覆盖缺口 + 结论 + 任务 B 四轴)。curator 本面**未上机、未读 `runs.jsonl` / `findings.jsonl` / `state.json`、未复跑任何探测、未取云 API**;读数一律按**转述**读。判例对照面为本面**实检**(全库检索 + 逐档读)。
> **零值纪律**:全页只出**键名 / 路径 / 资产标识 / 计数 / 时点 / 指纹串 / 判例号**,零凭据值。

## 一、裁定速览

| 项 | 值 |
| --- | --- |
| 巡检窗 | UTC `2026-12-12T15:22Z`–`15:37Z` = **CST `23:22`–`23:37`**(报头写 CST,`ts` 底层 UTC —— **TC-13**;引用必标口径) |
| 派单级别 | **P2 × 6** + 覆盖缺口 × 1(**P0/P1 = 0**,派单口径) |
| 知识层级别 | 条1 → **卡面 P1 维持 ×2**(#8 / #24),不因派单 P2 降级;条2~条6 → **观察项维持**;覆盖缺口 → **P2 待升级观察项 + 待 owner 立项决策** |
| 判例面 | **0 新立**;**四轴对照全部有先例**:轴1 → 在册资产 `tc-bj`(无 TC 正文)· 轴2 → **§31.1 #1 销项**(`egress:wrt:tc-hk-xray-2053`)· 轴3 → **TC-10**(+TC-15 边界)· 轴4 → **TC-01 / TC-08 / TC-16**。下一空号仍 **`TC-19`**(库口径 3:本库不自行占号) |
| 去重面 | 派单未给 `recorded` / `suppressed`,亦未给键形 ⇒ **本面不代读去重态**(§十三.3 附注条 / 规则 20:**先验键形,再读计数**) |
| 原始数据 | `agent/data/threatman/raw/` 系列 parquet + 台账 `runs.jsonl` / `findings.jsonl` / `state.json` —— **本面未读**,仅记可用性(可回放) |
| 引擎 verdict | 若有 P2 verdict = **全日聚合,非本窗读数** ⇒ **规则 21 / 23:不采纳、不入本窗判级**;引用必带「**全日**」二字 |

**禁用措词(本页生效)**:「全窗干净 / 无异常 / 零风险」「窗内无活动」「云侧无动作 / 无新凭据」「无外传 / 无横向 / 无激增」「主机已离线 / 已关机」「该出站已获授权」。
**正确写法**:「**已接线 / 样本内未见攻击·越权·泄露证据;盲窗面已列**(云原生审计 BW-01~03 / `ssh-audit` 尾条 / `flows` 面状态待拍)」(规则 22)。**「窗口干净」四字在本页只允许写作「P0/P1 = 0(派单口径)+ 卡面两机 P1 维持 + 盲窗面已列」。**

## 二、判例对照(任务 B 主件 · 四轴逐条)

> 检索三招全走:**关键词 `search_notes`(每轴 2–3 组)→ 语义 `similar_notes` / 逐档读 → `list_notes` 定域**。检索域不限 `judgements/` —— 安全先例不只在 TC 号链里,也在 `ai-ccoe/inventory/` 与 `herdr-ccoe/tracking/`。

### 2.1 轴1 · `62.234.186.128`(3478 / 21116)自建 DERP / 中继 / RustDesk —— **有先例,且属主档可结**

| 项 | 内容 |
| --- | --- |
| **结论** | **不是新面孔**。`62.234.186.128` = 在册资产 **`tc-bj`**(腾讯云 Lighthouse,tailnet `100.64.0.8`,域名 `hs.d3fend.cn`)= **tailnet 控制锚(headscale + DERP + rustdesk)**。⇒ 派单「属主待钉」**可结**;且「疑自建中继**或** RustDesk」的**二选一前提不成立** |
| **端口逐一对上(关键)** | **`21116` = `rustdesk hbbs`**(登记口段 `21115-21119`:21115 TCP / **21116 TCP+UDP** / 21117 relay / 21118-21119 web)· **`3478` = headscale 内嵌 DERP 的 STUN 口**(容器恢复后实测 `8080/3478/9090` 监听;DERP `region 999`)· 两段均在**公网防火墙放行清单**内(`8443 / 3478 / 21115-21119 / 443 / 80 / ICMP`,8 条) |
| 先例 / 登记面(五处同向) | ① [[ai-ccoe/inventory/network-ip]] 公网 IP:`62.234.186.128 → tc-bj`(LE 2027-01-13) ② [[ai-ccoe/inventory/cloud-resources]]:`tc-bj / 腾讯 / 62.234.186.128 / tailnet 控制锚(headscale/DERP/rustdesk)` ③ [[ai-ccoe/inventory/services]]:`tc-bj / headscale 8080 · registry-caddy 80/443 · rustdesk hbbs 21115-21119` ④ [[herdr-ccoe/reference/asset-inventory]]:`tc-bj = tailnet 控制锚点(headscale+DERP+rustdesk)` ⑤ [[herdr-ccoe/tracking/tracking-tailnet-domains]]:防火墙八规则 + `3478` 监听 + 内嵌 DERP region 999 |
| 立项面(只引用) | [[herdr-ccoe/tracking/tracking-derp-single-point]] —— DERP 单点风险**已立项(owner 批 2026-12-08)**,含「单点 DERP 断 ~7–10 分钟」首次真实故障实证(另见 [[herdr-ccoe/tracking/tracking-fleet-drift]] 事故 A) |
| **判例号** | **无 TC 正文**;在册资产面**不立判例**(库口径 6 + 规则 20)⇒ 按**资产登记**结论引用,**不按判例**引用 |
| **与派单结论的差异** | 派单把它当「**疑自建中继或 RustDesk,属主待钉**」= 待定性观察项;实检 ⇒ **已定性、已登记** ⇒ **不新开指纹行**(在册资产无缺口可记);若要一行,按 **`egress:` 销项条目**(同 §31.4 体例),**不入事件计数** |
| **边界(防误用)** | ①**「在册」只证登记状态,不证授权**(规则 12 双题) ②`21115-21119` 在公网防火墙**放行**是**既有设计**(rustdesk 需公网可达),**非本轮新增暴露** ③`3478` STUN 口放行 = DERP 打洞前提,**不等于**「任意人可中继」 ④**同主机层旧指针并存**:`192.168.88.10 → 62.234.186.128:22` 主动连出(§30.3 #6,疑管理通道,**未定级、不入事件计数**)—— 两者**并记不互消** |

> **给下轮的秒判**:见 `62.234.186.128` 任一端口 ⇒ 先比 **`tc-bj` 登记口段**(`22(仅 tailnet) / 80 / 443 / 3478 / 8443 / 21115-21119`);**命中口段 = 在册服务,不走「新面孔」分支、不升 P1**。

### 2.2 轴2 · `43.161.248.154` / 隧道口未归因流 —— **目标层有先例(已销项),源层待钉**

| 项 | 内容 |
| --- | --- |
| **结论** | **目标层:有先例、且已销项**。`43.161.248.154` = 在册资产 **`tc-hk`**(tailnet `100.64.0.12`,域名 `proxy.ohmygh.com`),端口 **`2053` = 登记在册的 `xray`**(`vless/raw`)⇒「隧道口未归因」在**目标侧已闭** |
| 先例(判例面) | **[[ccoe-agent/threat-fingerprints]] §31.1 #1**:派单键 `egress-unattributed:43.161.248.154:2053:192.168.88.2` → 归因 = **`wrt`(`192.168.88.2`)上 `sing-box`(pid `15869`) = 网关级出站代理** ⇒ 目标为 `tc-hk` xray 在册资产 ⇒ 判 **`attributed-benign`(在册资产) / 销项**;**不入事件计数、不新开判例档** |
| 登记面 | [[ai-ccoe/inventory/network-ip]]:`43.161.248.154 → tc-hk`(LE 2027-03-08)· [[ai-ccoe/inventory/services]]:`tc-hk / edge-caddy 80/443 · xray 2053` · [[herdr-ccoe/tracking/tracking-fleet-drift]]:**登记 `8443` → 实测 `2053`**(vless/raw)端口漂移已留痕 |
| **关键差异(本轴核心)** | 已销项那条的**源 = `192.168.88.2`(`wrt`)**,而本轮只给 `flows.egress.43.161.248.154:2053`,**未给源** ⇒ 两种落法:①源 = `wrt` ⇒ **完全同案,直接沿用销项**,不新开行;②源 ≠ `wrt` ⇒ **目标在册 + 源层未归因** = 组合新面(需取源,按规则 27 归属三层:主机 → 通道 → 身份) |
| **判例号** | 无独立 TC;判据 = **规则 12(在册 ≠ 授权)+ TC-10 三题分答**;销项口径见指纹卡 §31.1 |
| **边界** | ①**「在册资产」不消解「源未归因」**(两题各自回答) ②**端口漂移已记账**:引用端口必带「登记 / 实测」两面(`8443` vs `2053`) ③该链路是**出站代理链**,`flows` 面看到它是**预期形** |

### 2.3 轴3 · `192.168.88.10` 主机身份 / MCP 工具链(honeycomb / datadog / browser-use)—— **有先例(同实例复现,禁判新面孔)**

| 项 | 内容 |
| --- | --- |
| **结论** | **有先例,且是已立判例的卡行**。`.10` = 资产账 **`lan-mac`**(= 宿主 Mac;**主机层三绑定已结**)。派单三域(`honeycomb` / `datadog` / `browser-use`)**在该行域并集内** ⇒ **同实例复现,非新面孔** |
| 规范键 / 卡行 | **`dns-egress:192.168.88.10:mcp-saas`**(P2 观察项;首见 `T1303Z` 轮;**卡 #12**)<br>别名:`dns-newface:mcp-vendor-endpoints:192.168.88.10` · `dns-unattributed-192.168.88.10-mcp-saas` |
| **判例号** | **TC-10** [[ccoe-agent/judgements/threat-cases/tc-10-dns-egress-external-mcp-saas]] —— 外部域出站**只证行为面**,升格闸 =「同指纹 ≥3 次/小时」或「`flows` 非标端口 / 异常体积」;边界引 [[ccoe-agent/judgements/threat-cases/tc-15-dns-hex-subdomain-dga-attribution-exclusion]] 边界③ |
| 主机身份面 | [[ccoe-agent/threat-fingerprints]] **§17.2**:`.10` = 宿主 Mac = `lan-mac`(MAC `d0:11:e5:b4:13:f1`,Apple OUI);资产账记 `.169` 为**过期空条目** ⇒ 三绑定已结,**不再按两名分记** |
| 三题分答(逐题已答) | ①**属主** = 已钉 `lan-mac`(主机层) ②**在册** = 三域**均不在域名登记 / 资产账面**(在册可观测栈 = **自建 `openobserve`**,与 `honeycomb` / `datadog` 类 SaaS **不重叠**)⇒「不在册」**只证未登记**(规则 12) ③**外联** = `rcode=OK` **只证解析**,**未证建连 / 未证外送** |
| 域并集 | 截至本页 **5 枚**,含 `mcp.honeycomb.io` · `mcp.datadoghq.com` · `api.browser-use.com`(上批首见第三域)+ 另两枚(同族台账面)⇒ **本轮三域未扩容** |
| **禁写** | **禁判「新面孔」**(7 天 DNS 基线未建);**禁写「已外联成功 / 已外泄」**;**禁以「反正我们有可观测栈」消掉本项**(在册栈不重叠);**禁以「正常开发域」作清白证据**(域复用为 C2 是行业常态) |
| 升级闸(两条**均带前置债**) | ①同指纹 ≥3 次/小时 —— 受 **TC-12** 采样上限(`100` 行 + `5` 样本截断)约束 ⇒ 截断面「无命中」只能记**不可判** ②`flows` 非标端口 / 异常体积 —— 受 **TC-09** 面状态约束(见 §六 #2) |

### 2.4 轴4 · `lan-ubuntu` / `lan-win` 停报 / 夜间关机 —— **有先例,且是 P1 正式行**

| 项 | 内容 |
| --- | --- |
| **结论** | **有先例,且不是观察项而是卡面 P1 行**。派单「停报约 5h,18:18 / 19:05 CST 起,延续性」= **既有集 B 的延续**,**非新事件、非新面孔** |
| 规范键 / 卡行 | **#8 `host:lan-ubuntu:telemetry-stop-1d`**(P1;别名 8 形,含 `host-coverage-gap:lan-ubuntu-dark`、`telemetry` + `host-stopreport` + `lan-ubuntu` 三联形等)<br>**#24 `defect:chdb-host-stale:lan-win`**(P1;别名 7 形,含 `host-silent:lan-win`、`host-stop-report:lan-win:chdb-metrics` 等) |
| **判例号** | **TC-01**(整机不可达形 / 停报先找属主排障痕迹)· **TC-08**(半活形:三面分开;慢响应只证主机在跑)· **TC-16**(停报归因**必须实测可达**,历史 inventory 回执不得作旁证) |
| 实例锚(两集法 / 新锚) | **#8 两集**:集 A 末样本 `2026-12-10T09:15:55Z`(历史;其连续性**已于 `12-12 18:18:01 CST` 前终止**)· **集 B** 末回程 `2026-12-12T10:18:01Z`(CST `18:18:01`,headscale offline `rx=0` 自该时点)<br>**#24 新锚**:末样本 `2026-12-12T11:05:20Z`(CST `19:05:20`;§32.1 起用,**旧锚 `2026-12-11T19:29:01Z` 段作废**) |
| 停报时长(**现算**,规则 9) | **#8 集 B**:至窗末 `15:37Z` = **`5h18m59s`**(至归档点 `15:40Z` = `5h21m59s`)⇒ 派单「约 5h」**自洽**<br>**#24 集 B**:至窗末 = **`4h31m40s`**(至归档点 = `4h34m40s`)⇒ 派单「约 5h」**对本机偏高**(实 `4h31m40s`)**⇒ 两机分开现算,禁合并计时**(§31.2 / §32.2 补记 A) |
| 根因(已定,**不重跑**) | **主机侧离线**(非采集故障、非 agent 单点)—— §22.1 定案;细分:**#24 = 电源 / 链路(桌面机睡眠或断电形态)**、**#8 = 断电 或 `eth1` carrier down**。历史上 `T1206Z` 轮已判「**关机或脱网,非入侵指纹**」 |
| **「夜间关机」怎么落笔** | ✅ 可写:「**停报起点在傍晚(CST `18:18` / `19:05`),与『下班后关机 / 睡眠』假设相容**」<br>❌ **禁写**「已关机 / 已离线 / 夜间关机已确认」—— 本轮**未取可达面**,形态**未判**(TC-16);且**深夜只定处置优先级,不入级别判据**(TC-05 边界 ⑤) |
| 恢复 / 关单 | 恢复**只认读数**(采集恢复 + `ops.metrics_host` 补齐),**不认「已派人 / 已开单」**;带外劈形(glkvm 画面 / 交换机端口 link)**待 owner 批**;`scanNodeListen` 的 `ok` **不得**作在线 / 恢复证据(假 `ok` 已坐实,常量带 `8011`–`8019`,6 例 / 5 取值) |

## 三、6 条 P2 逐条(派单键形原样 → 规范键 → 判例 → 裁定)

| # | 派单键形(原样) | 规范键(唯一真键 / 卡行) | 判例 | 裁定(一句话) |
| --- | --- | --- | --- | --- |
| 1 | `telemetry.host.stale.lan-ubuntu+lan-win` | **#8** `host:lan-ubuntu:telemetry-stop-1d` + **#24** `defect:chdb-host-stale:lan-win` | TC-01 / TC-08 / TC-16 | **卡面 P1 ×2 维持,不降**(规则 11 第十四实例);集 B 延续、末样本未推进 ⇒ **不刷末见、不新增事件计数**;**两机禁合并计数**(形态不同 `5h18m59s` × `4h31m40s`、锚不同) |
| 2 | `dns.egress.192.168.88.10:mcp-saas-honeycomb-datadog-browseruse` | **#12** `dns-egress:192.168.88.10:mcp-saas` | **TC-10** | **观察项维持(不定性、不升级)**;三域 = **同实例复现**,**禁判「新面孔」**;属主已钉 `lan-mac`;两闸均带前置债 |
| 3 | `dns.egress.192.168.88.12-13:llm-api`(deepseek / bigmodel) | **#11** `dns:192.168.88.12-13:unattributed-src`(别名 `dns-egress:192.168.88.12-13:api.deepseek.com`) | TC-10(+卡 §25.1 归因推进) | **观察项维持**;`.12` = `lan-linux` = **`overcast` LLM 网关宿主**,三域与在册 provider(`bigmodel` / `zyuncs` / `deepseek`)**1:1 对应**;`.13` **仍归因缺面**(DHCP lease / 交换机 FDB 未取)⇒ **禁据「同窗同域」把 `.13` 并入 `.12`**(规则 27) |
| 4 | `flows.egress.192.168.88.10:21116` → `62.234.186.128:21116/UDP`(疑自建中继或 RustDesk,属主待钉) | **`egress:lan-mac:tc-bj-rustdesk-21116`**(候选规范键;源 `.10` = `lan-mac` 已钉) | 无 TC(在册服务) | **属主可结 = `tc-bj` 的 `rustdesk hbbs`(登记口段 `21115-21119`)**;派单「疑…或…」**二选一前提不成立**(两套服务同机并存);**销项级**,不入事件计数;**在册 ≠ 授权**(规则 12) |
| 5 | `flows.stun.47.112.201.254:3478` + `62.234.186.128:3478`(Tailscale 打洞,基线噪声) | **拆两主体**:`62.234.186.128:3478` = **`tc-bj` 内嵌 DERP STUN**(在册,防火墙放行清单独有);**`47.112.201.254:3478` = 全库 0 命中** | 无 TC | 前者 **在册基线**,不新行;后者 **「无先例,属新面孔」**(形态 = `3478`/STUN,与打洞族同形)⇒ **记新面孔 ≠ 可疑**(规则 7),**观察项、不定级**;**源未给 ⇒ 归属三层只到目标层**(规则 27) |
| 6 | `flows.egress.43.161.248.154:2053`(属主闸未归因,腾讯云段) | **目标层** = `tc-hk` xray `2053`(在册);**候选归位**:若源 = `wrt` ⇒ 并入 **`egress:wrt:tc-hk-xray-2053`**(卡 §31.1 已销项) | 无 TC(§31.1 销项口径) | **目标层已销项(`attributed-benign` 在册资产);源层未归因** ⇒ 源 = `wrt` 则完全同案销项,源 ≠ `wrt` 则组合新面;**本批不自行销项**(缺源面) |

### 3.1 覆盖缺口(P2 · 待 owner 立项决策)

| 项 | 内容 |
| --- | --- |
| 派单键形 | `coverage.cloud.native-audit-gap` |
| **规范键(唯一真键,归位)** | **`cloud:native-audit-not-wired`**(卡 **#10**,P2 待升级观察项);派单键形 = **别名**(不新开行) |
| 判例 | **TC-03** [[ccoe-agent/judgements/threat-cases/tc-03-cloud-audit-no-records-not-no-action]](无记录 ≠ 无动作) |
| 缺口内容 | `ActionTrail` / `CloudAudit` / CF `Audit Log` / `CloudTrail` **原生审计 API 未接入** ⇒ **控制台侧写动作不可见** |
| 台账在册 | [[ccoe-agent/known-blind-windows]] **BW-01**(阿里 `ActionTrail`)/ **BW-02**(腾讯 `CloudAudit`)/ **BW-03**(CF `Audit Log`)—— 均 **open(未接线)**;**BW-04**(薄壳探针无独立审计账)另条 |
| **家数第六次不一致(待钉)** | 本轮派单列 **四家**(含 AWS `CloudTrail`),而在册 **三家**(BW-01~03)⇒ **名单仍待钉;禁据数量判覆盖面**;AWS 若正式入册,按台账 §四 维护口径 **补 `BW-05`**(需 commander / owner 钉,**本批不自加行**) |
| 措词钉 | 只能写「**有限覆盖 / 本地落地链无落地记录 / 不可判**」;**禁写**「云侧无写动作 / 无新凭据 / 未放安全组 / 云面无异常」;**不拿盲面凑「三无」**(TC-09 / TC-05 边界 4) |
| **裁定** | **P2 待升级观察项维持**;**标记为待 owner 立项决策项**(接线 = 云侧配置 / 工具面改动 ⇒ **owner 排期 + 批号**,本面零执行);**盲窗登记 ≠ 事件**,不入 P 级事件计数 |

## 四、别名归位(规则 20 即生效;不新增事件计数、不新开行)

| 规范键 | 本轮派单键形 | 归位依据 |
| --- | --- | --- |
| `host:lan-ubuntu:telemetry-stop-1d` + `defect:chdb-host-stale:lan-win` | `telemetry.host.stale.lan-ubuntu+lan-win` | **两台并一键** + **点分面名** = 规则 20 明确违规形;同实例锚 ⇒ **拆回两行、只作别名**;**两机禁合并计数** |
| `dns-egress:192.168.88.10:mcp-saas` | `dns.egress.192.168.88.10:mcp-saas-honeycomb-datadog-browseruse` | **域名清单入键** + 点分面名;域清单属**证据面**,不入键(否则每加一域即裂一个键 ⇒ 去重面结构性不命中) |
| `dns:192.168.88.12-13:unattributed-src` | `dns.egress.192.168.88.12-13:llm-api` | **上游类别名入键**(`llm-api`)= 外观;规范类段 = 性质 `dns`、主体 = 源地址段 |
| `egress:lan-mac:tc-bj-rustdesk-21116`(候选) | `flows.egress.192.168.88.10:21116` | 点分**面名**(`flows`)入键 = 外观;规范类段 = 性质 `egress`(在册,卡 §31.4 首用) |
| `cloud:native-audit-not-wired` | `coverage.cloud.native-audit-gap` | 同面(云原生审计接线);**已有规范键在册 ⇒ 别名归位,不新开行**;`coverage` vs `cloud` 类段之争**不在本批重组**(防抖,见 §六 #9) |

> **键形漂移提醒**:本轮 6 条派单键**全部为点分形**,且 **2 条把「两台并一键」**、**1 条把域名清单入键** ⇒ 若直入台账,24h 去重面**结构上不命中**(`suppressed` 恒 0,卡 §6.6.1 / §十三.3 附注条)。派单**未给 `recorded` / `suppressed`** ⇒ **本面不代读去重态**。

## 五、附注面(派单措辞的边界;不另立条)

| 派单原话 | 本页处理 | 理由 |
| --- | --- | --- |
| 「窗口内无 P0/P1」 | **改写作「P0/P1 = 0(派单口径);卡面 #8 / #24 两行 P1 维持」** | **规则 11**:派单 P2 = 缺面记账,**非降级裁定**(第十四实例);缺面既不作升也不作降 |
| 「攻击 / 越权 / 泄露零证据」 | **采,但加作用域**:「**已接线 / 样本内**未见…;盲窗面已列」 | **规则 22**:「干净」只能写在已接线的面上;云原生审计(BW-01~03)· `ssh-audit` 尾条 · `flows` 面状态均须并列 |
| 「不冒充干净」 | **采,且本页执行** | 派单自陈口径正确;本页据此**逐面写作用域**,不合并成「零风险」 |
| `flows` 三类出站读数 | **采读数,但面状态须与 TC-09 对拍**(§六 #2) | **TC-09**:`nsm.flows` 长期「零行 = 盲面」;本轮**出现可判读数** ⇒ 面可能已部分接线,**但不得自行宣布 TC-09 closed**(需三层判别 + owner 批) |
| 「Tailscale 打洞,基线噪声」 | **采「基线」判,但拆两目标**:`tc-bj` 在册(基线)/ `47.112.201.254` 新面孔(**不因同属 STUN 即并入基线**) | 同形不同主体 ⇒ **不得以「同属打洞族」把新 IP 洗进基线**(规则 7 反向:同形不是清白证据) |
| 「24h 去重」 | **只作台账面行为记账**;本面不代读去重态 | 未给 `recorded` / `suppressed` / 键形 ⇒ §十三.3 附注条 + 规则 20:先验键形,再读计数 |
| 夜间窗(CST `23:22`–`23:37`) | **采「深夜」但只定处置优先级,不入级别判据**;且注意**停报起点在傍晚**(`18:18` / `19:05` CST) | TC-05 边界 ⑤ · TC-13(`ts` 底层 UTC,引用必标口径)· 规则 5(书写侧假 `Z`) |

## 六、待钉 / 待批(本面零执行)

| # | 项 | 现状 | 归属 |
| --- | --- | --- | --- |
| 1 | **`47.112.201.254` 归属**(新面孔;是否 = 公共 DERP / 上游 STUN) | **待查**(全库 0 命中;**未取到任何面**) | threatman / operator |
| 2 | **`flows` 面状态 ↔ TC-09 对拍**(本轮有读数 ⇒ 是否已接线) | **待拍**:须三层判别(库表有无行 → 返回 schema 有无键 → 源声明名)**+ owner 批**方可改 TC-09 状态;**本面不自行关闭** | operator / commander |
| 3 | **轴2 源层**(`43.161.248.154:2053` 的源是否 = `wrt`) | **待钉**(决定「同案销项」还是「组合新面」) | threatman |
| 4 | **`.13` 归因面**(DHCP lease / 交换机 FDB) | **仍缺**(与 `T1303Z` 轮挂账同一笔,未补) | sysops 只读 |
| 5 | **云原生审计家数 / 名单**(四家 vs 三家)+ 接线排期与批号 | **待钉 + 待 owner 立项决策**(第六次) | threatman / operator / **owner** |
| 6 | **#8 集 B 的 `ops.metrics_host` TTL 锚点** | **待钉**(集 A 锚点 `2026-12-12T09:15:55Z` 已到期;禁因计时器降级) | owner / operator |
| 7 | **#8 / #24 本轮可达面实测**(≥2 独立面交叉 + 同窗时点) | **未取** ⇒ 形态未判 | sysops 只读 → commander 派单 |
| 8 | 两机**带外劈形**(glkvm 画面 / 交换机端口 link) | **待 owner 批** | owner / sysops |
| 9 | **`egress:` 类段口径**:`tc-bj` rustdesk / DERP 是否立「在册资产销项条目」;`cloud` vs `coverage` 类段归属 | **待钉**(本批按卡 §31.4 体例只作归位,不入行号) | commander |
| 10 | **合表债**(指纹卡 §四~§三十二 + 未编号 TC-18 追加节) | **仍未并**(需整页重写) | 待 owner 批一次合表批 |

> 其余待批项(**`auto` 审批收紧 · `exitCode` 落盘 · `nsm.flows` 行数分母 · DNS 7 天基线 / 聚合输出面 · `lan-ubuntu` 资产核销 / tailnet key 吊销 / `KNOWN_HOSTS` 摘除 · 492 条假档案删除 · 审计行补 `agent` 字段 · #35 overcast 认证闸门 · #36 `nacos_race.py` 终止** 等)**延续指纹卡 §19.4 / §31.7 原号不变**,本文不重复列。

## 七、落地清单(本批实做)

| # | 动作 | 落点 | 状态 |
| --- | --- | --- | --- |
| 1 | 本轮巡检日志 + 判例对照页(本页) | `ccoe-agent/patrol-2026-12-12T1522Z-threatman-p2-archive.md` | **已写** |
| 2 | 指纹卡回写(§三十三) | [[ccoe-agent/threat-fingerprints]] —— #8 / #24 / #12 / #11 / #10 五行状态 + 轴1 / 轴2 归位 + 两条补记 | **已写** |
| 3 | 盲窗台账核验时点 | [[ccoe-agent/known-blind-windows]] **§十**(BW-01~04 状态不变;家数第六次不一致) | **已写** |
| 4 | 新增指纹行 / 新增判例号 / 新增事件计数 | — | **全部为零**(下一空号仍 `TC-19`) |
| 5 | 判例库索引 | [[ccoe-agent/judgements/threat-cases/README]] | **不加行**(0 新档 ⇒ 索引不说谎) |
| 6 | 代码 / 策略 / 工具面改动 | — | **零**(接线 / `auto` 收紧 / `exitCode` / fail-loud 均仍属待批面) |
| 7 | 资产账 / 服务登记 | — | **未动**(他域;轴1 结论**全由既有登记面支撑**,无需补登 ⇒ 见 §六 #9) |

## 八、验收(下轮怎么用)

1. **见 `62.234.186.128` 任一端口** ⇒ 先比 **`tc-bj` 登记口段**(`80 / 443 / 3478 / 8443 / 21115-21119`;`22` 仅 tailnet);**命中 = 在册服务**,不走新面孔分支、不升 P1。**见 `43.161.248.154:2053`** ⇒ 先取**源**:源 = `wrt` ⇒ 沿用卡 §31.1 销项;源 ≠ `wrt` ⇒ 记组合新面。
2. **见 `192.168.88.10` + `honeycomb` / `datadog` / `browser-use`** ⇒ **直接按 #12 同实例处理**(三域已在并集内),**禁判新面孔**;要升格先看两闸,且两闸**都带前置债**(TC-12 截断 / TC-09 面状态)。
3. **见两机停报** ⇒ 先取**末样本时点**与锚比对:**未推进** ⇒ 同集续期、现算时长;**已推进** ⇒ 新集、旧时长作废(卡 §32.2 补记 A);**两机禁合并计时**;恢复**只认 `ops.metrics_host` 补齐**;`scanNodeListen` 的 `ok`(恒定 `8011`–`8019ms`)**一律不采**。
4. **见 `flows` 面有读数** ⇒ **不要**直接判「TC-09 已解决」:先做**三层判别**,再报 commander;**盲面下仍禁写「无外传 / 无横向 / 无激增」**。
5. **见「云侧无动作」类结论** ⇒ 查 [[ccoe-agent/known-blind-windows]]:BW-01~03 在册且未接 ⇒ 只能写「**有限覆盖 / 无落地记录 / 不可判**」;家数未钉前**不数家数**。
6. **判例检索** ⇒ 搜指纹键词干 → 命中卡行 → 再 `find_related` 扩层;**安全先例不只在 TC 号链**(轴1 真源在 `ai-ccoe/inventory/` + `herdr-ccoe/tracking/`),**J 号链与 TC 库互不推定**。

## 九、边界(本页不做什么)

1. **不代取证 / 不代读台账**:全部读数为回执**转记**;`runs.jsonl` / `findings.jsonl` / `state.json` / 主机面 / 云 API 面**均不在本面可达面**。
2. **不刷级**:条1 → 卡面 P1 ×2 **维持**;其余按观察项维持;**无升降裁定**。
3. **不占号**:0 新判例号、0 新指纹行;立号须 commander 派单 + owner 批(库口径 3)。
4. **不改工具 / 策略 / 资产账**:`auto` 收紧、`exitCode`、fail-loud、云原生接线、`flows` 接线、`KNOWN_HOSTS` 摘除、资产补登**均归** commander 自修改流程 / owner 批 / 对应域;本面**只记账**。
5. **不把「在册」读成「已授权」,也不把「新面孔」读成「可疑」**(规则 7 / 12 双题)。
6. **不贴原始大段**:只留结论 + 关键证据(时点 / 键名 / 路径 / 计数 / 判例号)。
7. **零值**:本页所有主机名 / 内网地址 / 公网地址 / 域名 / 端口 / 时点 / 计数均为资产标识、时长或计数,非凭据值。

## 十、关联

- **命中判例正文**:[[ccoe-agent/judgements/threat-cases/tc-01-host-telemetry-gap-owner-trace]](整机不可达形)· [[ccoe-agent/judgements/threat-cases/tc-08-host-silent-short-window-slow-response]](半活形 / 假 `ok` 边界补条)· [[ccoe-agent/judgements/threat-cases/tc-16-hoststop-attribution-require-live-reachability]](停报须实测可达)· [[ccoe-agent/judgements/threat-cases/tc-10-dns-egress-external-mcp-saas]](出站三题)· [[ccoe-agent/judgements/threat-cases/tc-03-cloud-audit-no-records-not-no-action]](无记录 ≠ 无动作)
- **禁互代同族**:[[ccoe-agent/judgements/threat-cases/tc-09-dataplane-flows-no-output-blind-face]] · [[ccoe-agent/judgements/threat-cases/tc-12-dns-aggregation-cap-sample-truncation]] · [[ccoe-agent/judgements/threat-cases/tc-13-audit-ts-utc-misread-false-night-p1]] · [[ccoe-agent/judgements/threat-cases/tc-15-dns-hex-subdomain-dga-attribution-exclusion]] · [[ccoe-agent/judgements/threat-cases/tc-05-wrt-netdiag-destructive-auto-approval]] · [[ccoe-agent/judgements/threat-cases/tc-17-leftover-job-idle-probe-readonly-attribution]]
- **轴1 / 轴2 资产真源(本批实检)**:[[ai-ccoe/inventory/network-ip]] · [[ai-ccoe/inventory/services]] · [[ai-ccoe/inventory/cloud-resources]] · [[ai-ccoe/inventory/machines]] · [[herdr-ccoe/reference/asset-inventory]] · [[herdr-ccoe/tracking/tracking-tailnet-domains]](防火墙八规则 / `3478` 监听)· [[herdr-ccoe/tracking/tracking-derp-single-point]](DERP 立项)· [[herdr-ccoe/tracking/tracking-fleet-drift]](`8443`→`2053` 端口漂移 / DERP 断实证)
- **卡面 / 台账**:[[ccoe-agent/threat-fingerprints]] **§三十三**(本批回写;前序 §31.1 / §31.2 / §31.4 / §32.1 / §32.2)· [[ccoe-agent/known-blind-windows]] **§十**
- **同轮前序页**:[[ccoe-agent/patrol-2026-12-12T1309Z-threatman-p2-archive]](上一轮,同两机)· [[ccoe-agent/patrol-2026-12-12T0914Z-threatman-p2-archive]] · [[ccoe-agent/patrol-2026-12-12T0817Z-threatman-p2-archive]](BW-01~03 首录)
- **判例库索引(本批不加行;下一空号 `TC-19`)**:[[ccoe-agent/judgements/threat-cases/README]]
- **ts 书写判据卡**:[[ccoe-agent/ts-writing-utc-z-card]](规则 5;与 TC-13 读数侧方向相反,禁互消解)
- **开发记录指针**:[[ccoe-agent/devlog]](本页不复制正文,单一真源 = 本页)

## 十一、终局收口指针(2026-12-12 `15:50Z` / CST `23:50`)—— **本页「本批不自行销项」的待钉项已结;本页正文不改**

> **追加指针,不重写本页**(`status: archived` 保留为当轮快照);**裁定面以收口页为准**:[[ccoe-agent/patrol-2026-12-12T1522Z-threatman-closeout]]。本页 §一 禁用措词与逐条判据**一字未改**。

| 本页待钉项 | 结法(证据已齐) | 落点 |
| --- | --- | --- |
| §六 #1 `47.112.201.254` 归属(本页 §三 #5 记「无先例,新面孔」) | **结:归因到 `192.168.88.99` = `glkvm`**(资产在册 + MAC `94:83:c4:e4:80:37` 双向吻合 + tsnet `100.64.0.14`),形态 = **云 P2P NAT 穿透 keepalive**;**不整体销项** ⇒ **P2 观察 + owner 确认项** | 指纹卡 **#37**;同机另两面 → 同形多目标并入 #37 / TCP 长连另立 **#38** |
| §六 #3 轴2 源层(`43.161.248.154:2053` 的源是否 = `wrt`) | **结:源 = `192.168.88.2` = `wrt`** ⇒ 与卡 §31.1 #1 `egress:wrt:tc-hk-xray-2053` **完全同案**,**销项沿用** | 卡 §34.1 #2 |
| §六 #7 两机本轮可达面实测 | **结:sysops 三视角**(`lan-pve` / `lan-linux` / `wrt`)= `ping` 100% 丢 + ARP `FAILED`/`INCOMPLETE` 无 `lladdr` + PVE 无对应客机 + **换 IP 假设证伪** ⇒ **整机不在网**,非服务层失联;**P1 维持** | 卡 §34.2 |
| §三 #4 `flows.egress.192.168.88.10:21116` | **销项落定**:`tc-bj`(实例 `lhins-a4h9r36u`)rustdesk hbbs;tcops 实例 ID + DNSPod `raystyle.cn`(`recordId 2353913293` / `2353913294`)双证 ⇒ `egress:lan-mac:tc-bj-rustdesk-21116` **候选键转正** | 卡 §34.1 #1 |
| §3.1 覆盖缺口(云审计家数四家 vs 三家) | **继续挂账**(第 6 次,**本轮无新增不一致实例**) | [[ccoe-agent/known-blind-windows]] **§十一** |
| §六 #9 `egress:` 类段口径 | **部分结**:销项条目**可用**(两条已落定并列入 `egress:` 类段销项清单);`cloud` vs `coverage` 类段之争**仍未重组**(防抖,维持原状) | 卡 §34.5 #2 |
| 资产面更正(§六 无此项,本轮新增) | **另立台账**:[[ccoe-agent/asset-conflict-register]](C-01 `lan-mac` 双址 · C-02 `lan-linux2` `.4` vs `.13` · C-04 `glkvm` 备用 `.172`)—— **只登记不覆写** | — |

> **本页 §十(落地清单)不变**:本页仍为「当轮快照 + 判据面」;销项 / 归位 / 资产更正 / owner 决策**全部以收口页与指纹卡 §三十四为准**。
