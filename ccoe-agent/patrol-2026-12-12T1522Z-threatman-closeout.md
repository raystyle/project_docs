---
name: patrol-2026-12-12T1522Z-threatman-closeout
title: 终局收口页·威胁巡检 2026-12-12 23:22–23:37 CST 轮(窗口 15:22Z–15:37Z)· 4 件销项/归位 + 2 行补记 + 4 新行 + 1 新台账 + 4 项 owner 决策 · 0 新判例号(下一空号 TC-19)
status: archived
date: 2026-12-12
tags: [patrol, threat, threatman, closeout, settlement, egress, stun, telemetry, asset, owner-decision, ccoe-agent]
---

# 终局收口页·威胁巡检窗 `2026-12-12T15:22Z`–`15:37Z` / CST `23:22`–`23:37`(归档 `2026-12-12T15:50Z` / CST `23:50`)

> **本页是什么**:同一窗口的**终局销项 / 补记页**。证据到齐后把台账里的「待钉 / 待取源」项**逐条结掉或归位**,并把**资产面更正**与**owner 决策清单**一次挂清。
> **与台账页分工(禁互代)**:台账页 = **当轮快照 + 逐条判据**(归档时证据未齐,页内明写「本批不自行销项」);本页 = **证据到齐后的裁定面**(销项 / 归位 / 补记 / 挂账)。⇒ 两页**同窗不同功**:引用**判据**回台账页,引用**裁定**回本页;两者冲突时**以本页裁定为准,并回台账页补指针**(已补,见 §十)。
> **为何不重写台账页**:台账页已 `status: archived` 且体量超 100KB,知识层既定口径为「**追加式覆盖、不整页重排**」(卡内 §十九 / §二十一 先例);避免长表搬运出错。
> **裁定一句话**:4 件待钉项中 **3 件销项 / 归位闭合**、**1 件(glkvm 云 P2P)归因到主机层但授权面待 owner 确认**;两机 P1 **不动**;新线 3 条(配置缺陷 1 / 暴露面评估 1 / 工具面补缺 1)**分开挂账**,不计入本轮威胁事件。
> **事实来源**:commander 派单转述的 **threatman / sysops / tcops / aliops 回执**。curator 本面**未上机、未复跑探测、未取云 API、未读运行台账**;读数一律按回执转记,**规则 8(断言须带「时点 + 面」)全程适用**。
> **零值纪律**:全页只出**键名 / 路径 / 资产标识 / 实例 ID / recordId / 计数 / 时点 / 指纹串 / 判例号**,零凭据值。

## 一、裁定速览

| 项 | 值 |
| --- | --- |
| 窗口 | UTC `15:22Z`–`15:37Z` = **CST `23:22`–`23:37`**(报头写 CST、`ts` 底层 UTC —— **TC-13**;引用必标口径) |
| 本批性质 | **终局收口**(销项 / 归位 / 补记 / 挂账),非新巡次 |
| 销项 / 归位 | **4 件中 3 件闭合**(`21116` rustdesk 销项 · `2053` 源层补齐销项 · `3478` 的 `tc-bj` 侧归位),**第 4 件归因到主机层、授权面待 owner** |
| 行回写 | **2 行**(`#8` / `#24`)**只补记不刷级**,P1 ×2 维持(规则 11 第十四实例口径不变) |
| 新增指纹行 | **4 行**(`#37`–`#40`):glkvm 云 P2P keepalive / glkvm 未归因 TCP 长连 / headscale DERP 占位符 / tcops Lighthouse·SWAS 工具面缺口 |
| 新增台账 | **1 份**(`ccoe-agent/asset-conflict-register`,资产冲突待核) |
| 判例号 | **0 新立**;**下一空号仍 `TC-19`**(库口径 3:本库不自行占号) |
| owner 决策项 | **4 项**(glkvm 云远程属主确认 / 云原生审计接面立项 / tc-bj RustDesk 限源评估 / 可选两项) |
| 禁用措词 | 「全窗干净 / 无异常 / 零风险」「无外传」「该出站已获授权」「glkvm 已关机」——一句话:只能写「**已接线 / 样本内未见…;盲窗面已列**」(规则 22) |

## 二、裁定·销项与归位(主件)

### 2.1 `flows.stun.47.112.201.254:3478` + `62.234.186.128:3478` —— **不整体销项**(拆两主体)

| 主体 | 裁定 | 依据(回执转记) |
| --- | --- | --- |
| `62.234.186.128:3478` | **归位 = 在册基线,不新行**(维持台账 §33.2 口径) | `tc-bj` = tailnet 控制锚(headscale + **内嵌 DERP** + rustdesk);`3478` = **embedded DERP 的 STUN 口**,在公网防火墙放行清单内 |
| `47.112.201.254:3478` | **归因闭合到主机层:→ `192.168.88.99` = `glkvm`**;落**新行 `#37`**;**P2 观察 + owner 确认项** | 资产在册 + **MAC `94:83:c4:e4:80:37` 双向吻合** + tsnet `100.64.0.14`;**形态** = 云 P2P NAT 穿透 keepalive(UDP `3478`/`3479`、`UNREPLIED`、周期刷新);**疑似** GL.iNet GoodCloud / AstroWarp —— **推断未实证** |

**保留的待确认项(唯一升格口)**:「**glkvm 的云远程访问是否 owner 本人启用**」—— 属主**未答**则维持 P2;**若确认非本人启用 ⇒ 升 P1**(规则 12:资产在册 ≠ 该云服务被授权启用)。

**同机另两个面(分开记,禁并入上条)**

| 面 | 形态 | 处置 |
| --- | --- | --- |
| → `47.112.18.104:3479`(**3 条**) | **同形态**(UDP / keepalive) | **同指纹多目标**,并入 `#37`;**不按目标数计事件** |
| → `120.76.178.211:28883`(TCP) | **`ESTABLISHED`、14.6k 包 / 967KB、未归因** | **另立行 `#38`**(不同形:**长连有双向字节**,与 UDP keepalive 不同面) |

**两项外部佐证**:①`aliops` 已证实 **`47.112.201.254` 非自有资产**(第三方阿里云租户)⇒ 目标侧不归我方可控面;②glkvm 的**带外身份**与 `#8` 的带外取证路径同源(登录门 401 旧账仍在,§6.6.7)。

### 2.2 `flows.egress.192.168.88.10:21116` → **销项闭合**

| 项 | 内容 |
| --- | --- |
| 目标 | `62.234.186.128` = **`tc-bj`(实例 `lhins-a4h9r36u`)自建 `rustdesk hbbs`**;自 **`2026-12-07`** 起**资产 / 服务 / 防火墙三账在册** |
| 发起侧 | `192.168.88.10` / `192.168.88.170`(**同 MAC**)= **`lan-mac`(TC-10 在册)上的 RustDesk 客户端**;两址同机(见冲突台账 **C-01**),**不作为两台计** |
| 证据 | **tcops 实例 ID** + **DNSPod `raystyle.cn` A 记录**(`recordId 2353913293` / `2353913294`) |
| 落法 | 入 `egress:lan-mac:tc-bj-rustdesk-21116`(**候选规范键**,`egress:` 类段已在册);**销项 · `attributed-benign`(在册服务)**;**不入事件计数、不新开行号** |
| 边界 | ①「在册」**只证登记状态,不证授权**(规则 12);②`21115-21119` 公网放行是**既有设计**(rustdesk 需公网可达),**非本轮新增暴露** —— 暴露面评估另挂 owner(见 §五 #3) |

### 2.3 `flows.egress.43.161.248.154:2053` → **源层补齐,销项闭合**

| 项 | 内容 |
| --- | --- |
| 目标层 | `43.161.248.154` = **`tc-hk`(实例 `lhins-94fpho0b`)`xray`**;**`2026-12-07` 端口轮换 `8443`→`2053` 已在册**([[herdr-ccoe/tracking/tracking-fleet-drift]]) |
| **源层(本批新证)** | **`192.168.88.2` = `wrt`**(immortalwrt **网关透明代理客户端**) |
| 裁定 | 与指纹卡 **§31.1 #1** `egress:wrt:tc-hk-xray-2053`(**`attributed-benign`**)**完全同面** ⇒ **沿用销项、完全同案**,**不新开行、不新开判例** |
| 边界 | 端口引用**必带两面**(登记 `8443` / 实测 `2053`),否则口段比对会假阴(卡 §33.3 补记 A 附带义务) |

### 2.4 `telemetry.host.stale.lan-ubuntu` + `lan-win` → **P1 维持 + L2 实证补记**

| 项 | 内容 |
| --- | --- |
| 实测形(sysops 三视角:`lan-pve` / `lan-linux` / `wrt`) | `ping` **100% 丢包** · ARP **`FAILED` / `INCOMPLETE` 且无 `lladdr`** · **PVE 上无对应运行客机** · **「换 IP 在线」假设已证伪**(`10.10.10.x` 仅历史残留) |
| 定性 | **整机不在网**(关机 / 断电类),**非服务层失联**;**停报时刻 CST `18:18` / `19:05` 与「下班后关机 / 睡眠」形态相容** |
| 级别 | **`#8` / `#24` 两行 P1 维持不动**(不升不降;规则 11 第十四实例) |
| 禁写 | 「**已关机 / 已断电**」仍是定论缺失 —— 关机 / 断电 / 硬挂三形**未被本轮劈开**(带外 glkvm 画面仍待 owner 批)⇒ 只能写「**整机不在网(L2 三视角实测)**」;禁以 `scanNodeListen` 类 `ok` 作恢复证据(假 `ok` 已坐实) |
| 两集纪律 | 末样本 **未推进**(`#24` `11:05:20Z` / `#8` `10:18:01Z`)⇒ **不刷末见、不新增事件计数**;两机**禁合并计时** |

## 三、裁定·新线登记(非本工单威胁,分开挂账)

### 3.1 `198.51.100.1:3478` STUN —— **配置 bug,不是外联**(落新行 `#39`)

- **形态**:全舰队多台(`.2` / `.4` / `.10` / `.12` / `.88`)以 **`sport=41641`** 持续向 **`198.51.100.1:3478`** 发 STUN,包量**十几万**。
- **定性**:`198.51.100.0/24` = **RFC 5737 `TEST-NET-2`,不可路由占位地址**;且与 **DERP map `Region 999`「headscale Embedded DERP」的 `IPv4 = 198.51.100.1`** **逐值吻合** ⇒ 判 **headscale 内嵌 DERP 的 STUN 配置占位符未替换 = 配置缺陷**。
- **处置**:建议**开修复线**(`tc-bj` headscale 配置);**修复 = 服务面变更 ⇒ owner 批 + 变更窗**,本面零执行。
- **禁写**:「异常外联 / 外传 / 可疑」—— 目标不可路由,无实际对端;本条危害是**污染 flows 基线 + 抬高判读噪声**,不是安全事件。

### 3.2 tcops 两项(工具 / 暴露面面)

| # | 项 | 处置挂账 |
| --- | --- | --- |
| 1 | **RustDesk `21115-21119` 公网暴露 + `raystyle.cn` 同机** | **建议评估安全组限源**;属**写面** ⇒ **须 owner 批**,本面零执行;**不复用「在册即安全」的读法** |
| 2 | **工具面缺 Lighthouse / SWAS API**(`lhins-` 实例 CVM 查不到) | 落**新行 `#40`**(P3 观察);建议补 `tc_lighthouse` 工具(**工具面改动 ⇒ commander 自修改流程 + owner 批**);本条**只证取数面缺位,不证资产不存在** |

### 3.3 云审计家数不一致 —— **第 6 次,继续挂账**

派单列 **四家**(阿里 `ActionTrail` / 腾讯 `CloudAudit` / CF `Audit Log` / AWS `CloudTrail`),在册 [[ccoe-agent/known-blind-windows]] **三家**(BW-01~03)⇒ **名单仍待钉,禁据数量判覆盖面**;本轮**不新开 BW 行**(AWS 若正式入册按台账 §四 口径补 `BW-05`,需 commander / owner 钉)。

## 四、落地(本批实做)

| # | 动作 | 落点 | 状态 |
| --- | --- | --- | --- |
| 1 | 终局收口页(本页) | `ccoe-agent/patrol-2026-12-12T1522Z-threatman-closeout.md` | **已写** |
| 2 | 指纹卡收口批(销项 2 + 归位 2 + 行回写 2 + **新行 4** + owner 决策表) | [[ccoe-agent/threat-fingerprints]] **§三十四** | **已写** |
| 3 | 资产冲突待核台账(**新建**) | [[ccoe-agent/asset-conflict-register]]:C-01~C-04 + R-01~R-03 | **已写** |
| 4 | 盲窗台账核验回写 | [[ccoe-agent/known-blind-windows]] **§十一**:BW-01~04 状态不变 / 家数第 6 次 / tcops 工具面候选面**只挂指针不取号** | **已写** |
| 5 | 台账页回指(补指针,不改正文) | [[ccoe-agent/patrol-2026-12-12T1522Z-threatman-p2-archive]] **§十一** | **已写** |
| 6 | 开发记录指针 | [[ccoe-agent/devlog]] | **已写** |
| 7 | 新增判例号 / 新增事件计数 | — | **均为零**(下一空号 `TC-19`) |
| 8 | 代码 / 策略 / 工具面 / 资产账改动 | — | **零**(限源 / 修复线 / 工具补缺 / 资产并账**均属他域待批面**) |

## 五、owner 决策清单(挂账/更新;本面零执行)

| # | 项 | 现状 / 前置 | 若判「否 / 不批」的后果 | 归属 |
| --- | --- | --- | --- |
| 1 | **glkvm 云远程访问是否 owner 本人启用**(GoodCloud / AstroWarp 类) | **待确认**(归因已到主机层,授权面未答) | **升 P1**(云 P2P 通道非本人启用 = 带外设备自带第三方面);同时影响 `#38` 长连归因走向 | **owner** |
| 2 | **云原生审计 API 接面立项** | 已在 [[ccoe-agent/known-blind-windows]] **§十** 在册(BW-01~03 全 open);**家数 6 次不一致未钉** | 云控制面**建 / 改 / 删、accesskey 变更、安全组放开、根账号登录**继续不可判 ⇒ 只能写「有限覆盖」 | **owner**(接面 = 云侧配置 + 工具面改动) |
| 3 | **`tc-bj` RustDesk 限源评估**(`21115-21119` 公网暴露 + `raystyle.cn` 同机) | **待评估 / 待批**(写面) | 暴露面**维持现状**(既有设计,非本轮新增) | **owner** → operator / tcops 执行 |
| 4 | **可选两项**:①headscale DERP 占位符修复(`#39`)②`tc_lighthouse` 工具补缺(`#40`) | ①污染 flows 基线 ②云资产清点缺一面 | ①噪声继续抬高判读成本 ②`lhins-` 实例继续「查不到」 | **owner / commander 排期** |

## 六、验收(下轮怎么用)

1. 见 `47.112.201.254` / `47.112.18.104` 的 **UDP `3478`/`3479` 周期流** ⇒ 直接按 **`#37`(glkvm 云 P2P keepalive)** 处理,**不新开行、不判新面孔**;要升格只走「owner 确认非本人启用」一条门。
2. 见 `120.76.178.211:28883` ⇒ 走 **`#38`**:只到**主机层**(glkvm),目标 / 通道 / 身份三层各自回答;**禁与 `#37` 合并**。
3. 见 `198.51.100.1:3478` / `TEST-NET-2` 段 STUN ⇒ **配置面**(`#39`),**不判外联**;修复前该段流量**不得计入 flows 基线分母**。
4. 见 `lhins-` 实例「查不到」 ⇒ 先判**工具面 API 缺位**(`#40`),**不判资产不存在**;**不得**据此写「云面已清点完整」。
5. 引用两台停报 ⇒ **只认末样本 / 末回程两集**,禁合并计时(`#8` 集 B `10:18:01Z` / `#24` `11:05:20Z`);写「整机不在网」可以,**写「已关机」不行**(带外未劈)。
6. 引用**任何主机地址** ⇒ 先查 [[ccoe-agent/asset-conflict-register]]:**冲突未定的地址禁当实体键**(C-01 / C-02);`.4` / `.10` 必须带段名(R-01 / R-02)。

## 七、边界(本页不做什么)

1. **不代取证**:主机面 / 云 API / DNSPod / 交换机面均为回执转记;本面**未复跑、未取台账**。
2. **不刷级**:`#8` / `#24` P1 **维持**;`#37` / `#38` / `#39` / `#40` 按各自级别入册,**无升降裁定**。
3. **不占号**:0 新判例号;新指纹行**只入卡面**(`TC-19` 仍空)。
4. **不改他域**:资产账地址字段、安全组、headscale 配置、`tc_lighthouse` 工具、`wired` RustDesk 口段**均不在本面写权内**。
5. **不把「在册」读成「已授权」,也不把「新面孔」读成「可疑」**(规则 7 / 12 双题)。
6. **不重写台账页**:本页只做裁定面,台账页只补指针(追加式)。

## 八、关联

- **同窗台账页(判据 / 逐条快照)**:[[ccoe-agent/patrol-2026-12-12T1522Z-threatman-p2-archive]](§3.1 覆盖缺口 · §六 待钉 10 项 —— 本批结掉其中 3 项)
- **指纹卡(本批 §三十四)**:[[ccoe-agent/threat-fingerprints]] —— 新行 `#37`–`#40` · 销项 `egress:lan-mac:tc-bj-rustdesk-21116` / `egress:wrt:tc-hk-xray-2053` · 行回写 `#8` / `#24` · 类段 `egress` / `defect` / `coverage` 均在册
- **资产冲突台账(新建)**:[[ccoe-agent/asset-conflict-register]](C-01 `lan-mac` 双址 · C-02 `lan-linux2` `.4` vs `.13` · C-04 `glkvm` 备用 `.172`)
- **盲窗台账**:[[ccoe-agent/known-blind-windows]] §十(立项决策挂账)· **§十一**(本批核验回写)
- **判例正文(命中,均不新开)**:[[ccoe-agent/judgements/threat-cases/tc-01-host-telemetry-gap-owner-trace]](整机不可达)· [[ccoe-agent/judgements/threat-cases/tc-08-host-silent-short-window-slow-response]](假 `ok` 边界)· [[ccoe-agent/judgements/threat-cases/tc-16-hoststop-attribution-require-live-reachability]](停报须实测可达)· [[ccoe-agent/judgements/threat-cases/tc-10-dns-egress-external-mcp-saas]](出站三题)· [[ccoe-agent/judgements/threat-cases/tc-03-cloud-audit-no-records-not-no-action]](无记录 ≠ 无动作)
- **禁互代同族**:[[ccoe-agent/judgements/threat-cases/tc-09-dataplane-flows-no-output-blind-face]] · [[ccoe-agent/judgements/threat-cases/tc-12-dns-aggregation-cap-sample-truncation]] · [[ccoe-agent/judgements/threat-cases/tc-13-audit-ts-utc-misread-false-night-p1]] · [[ccoe-agent/judgements/threat-cases/tc-17-leftover-job-idle-probe-readonly-attribution]]
- **资产 / 服务真源(只引用)**:[[ai-ccoe/inventory/network-ip]] · [[ai-ccoe/inventory/services]] · [[ai-ccoe/inventory/machines]] · [[herdr-ccoe/reference/asset-inventory]] · [[herdr-ccoe/tracking/tracking-tailnet-domains]] · [[herdr-ccoe/tracking/tracking-fleet-drift]] · [[herdr-ccoe/tracking/tracking-derp-single-point]]
- **前序销项批**:[[ccoe-agent/patrol-2026-12-12T1522Z-threatman-p2-archive]] §2.2(`tc-hk` 轴先例) · 指纹卡 §31.1(`egress:wrt:tc-hk-xray-2053` 首立) · §31.4(`egress:` 类段)
- **开发记录指针**:[[ccoe-agent/devlog]]

> **【勘误 `2026-12-12T15:52Z`】**§七 边界 #4 中「`wired` RustDesk 口段」为**笔误**,应读作「**`tc-bj` RustDesk 口段(`21115-21119`)**」;语义与事实不变。
