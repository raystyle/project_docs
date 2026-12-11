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
> **零值纪律**:全页只出现**键名**与**路径**,不落任何凭据值、不落长度以外信息。主机名 / LAN 地址 / 域名 / 端口 / MAC 为资产标识,非敏感值。
> **末次更新**:2026-12-11 · 同日 **T1303Z 轮**(窗 `12:48Z`→`13:03:38Z`)归档批:**新增 1 行** `dns-egress:192.168.88.10:mcp-saas`(外部 SaaS 域出站先分「在册 / 不在册」)+ `host:lan-ubuntu:telemetry-stop-1d` 改末见并加补记(**本轮派单记 P2 = 缺面记账,非降级裁定**)+ `dns:192.168.88.12-13:unattributed-src` 只改末见(加派单键形 alias);**同轮后回写批(`13:07Z`,sysops 核实结论回)**:**`host:lan-ubuntu:telemetry-stop-1d` P1 确认成立** —— 判定收敛为**主机不可达(整机不在网络上)**,证据补强为**三面同向**(SSH `EHOSTDOWN` / 同 L2 ICMP 100% 丢 + `nc` 22·9100 全 exit=1 + `neigh` FAILED / tailscale offline)+ 虚拟化面排除;末见改 **T1303Z 本轮**;新增 **规则 13**(同 MAC 复用 ≠ 可达备路);判据列**未变**(只补证据,不改判据);**再后(`13:10Z`,glkvm 带外核实回)**:**`host:lan-ubuntu:telemetry-stop-1d` 状态列补「glkvm 带外核实:无法判(状态面 401),待 owner 裁定凭据面」** —— 带外面在线但 `/api/atx`·`/api/info` **401** / `/api/health` **404**(该厂牌无此口)/ glkvm **无 SSH profile** ⇒ 「已关机」与「宕机冻结」两形相容、**末级形态未判**;**P1 判级不撤,判据列未动**;前批为 **T1206Z 轮**(`host:lan-ubuntu:telemetry-stop-1d` **P2 → P1** + `nsm-flows` / `cloud-native-audit` 加 alias + 新增 `cov:ssh-audit-quiet:window`);再前为 **T1109Z 轮**(新增 4 行 + `tool:hunt-analysis-telemetry-schema-mismatch` 复现)与「轮次追查定案批次」

## 一、指纹行

| 指纹 | 级 | 一句话判据 | 误判边界 | 首见 | 末见 | 状态 | 证据页 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `coverage:telemetry-host-gap:glkvm` | P2 | **先证期望集,再比差**:期望集是**名单**(可枚举)时才能用差集判缺口;上报数 < **硬编码计数** 不构成缺口证据 | 上报数 < 期望数 只在期望集为真名单时成立;缺口台数/台名**必须用名单差集**得出(计数差会把「编外在上报」误算成「缺台」) | 2026-12-11(16:51–17:07 CST 轮) | 同(定案批次) | **根因已定(期望集错配),修复待 owner 批** | [[ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces]] §一 / §六.1 |
| `coverage:cloud-audit-tail-stale` | P2 | **先问写入者形态**:`tail` 落后只在**存在定时写入者**时指向链路滞后;事件驱动落盘的文件,空档本身是**合法安静** | 「`tail` 落后」≠ 链路坏;「空档」≠ 丢数据。前置判据 = 该文件有没有定时写入者(crontab / timer) | 2026-12-11(同上) | 同(定案批次) | **closed(误报,threatman 已撤回)** | [[ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces]] §一 / §六.1 |
| `ssh:cred-materialized-in-cmdline:registry-basic-auth` | P2 | 审计**命令串里出现凭据键名形**(经 `$(cat …)` 内联拼串) = 凭据已 materialize 到命令行面(`ps`/shell 历史/审计日志三面同时留痕) | 命中**不等于泄露到外部**(需外联/异常目标证据);凭据敏感度定**处置优先级**,不定**事故级别** | 2026-12-11(同上) | 同 | **open**(处置待 owner 批,未执行) | [[ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces]] §一 / §六.1 |
| `audit:sandbox-fs-write-not-merged` | **P1 观察项**(commander 已采纳) | 沙箱副本与主文件的**条目级差集 > 0** ⇒ 审计写入落副本、未回灌主链(盲区比例只能用差集/主链口径算) | **副本存在 ≠ 盲区**(可能完全重叠)⇒ 必须做**条目级差集**;存在性与计数差都不作数 | 2026-12-11(同上) | 同 | **根因已定,修复待 owner 批** | [[ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces]] §六.2 |
| `tool:hunt-analysis-telemetry-schema-mismatch`(threatman 侧键形 alias:`tooling:hunt-analysis:telemetryCount=0`) | P2 | 聚合步读 `row["count"]` 而**落盘字段集无 `count`** ⇒ 读数**恒 0 且非真空 0**(构造性恒盲) | 「恒 0」与「真 0」不可区分 ⇒ 见 0 先查**字段在不在**;需再查该值是否进过判级主链(已查:未采信) | 2026-12-11(同上) | 2026-12-11(**19:09 CST 轮复现**) | **修复待 owner 批**;**判级已切直采为真源 ⇒ 不再污染判级**(绕行已生效,原「未采信」由判断升为机制) | [[ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces]] §六.2 · [[ccoe-agent/patrol-2026-12-11T1109Z-threatman-p2-newfaces]] §一 #2 / §4.1.2 |
| `defect:cloud-audit-write-actions-classified-as-read` | P2 | **读/写分类只认正向枚举**:动作在**只读动作枚举集内**才算 `read`,**不在集内一律按写计**(未知从严);**禁**用「动词前缀白名单」做兜底(前缀兜底 = 漏判入口) | 反向不成立:「不在写名单里 ⇒ 就是读」是错的。新增动作落在枚举外 ⇒ 必须落写桶,**该桶多计是设计,不是误报**;判「分类坏了」= 写语义动作出现在 `read` 桶,不是桶里数字大小 | 2026-12-11(§六 追查批次) | 2026-12-11(修复落地) | **closed / fixed(修复日期 2026-12-11)** | [[ccoe-agent/devlog]] §「2026-12-11 巡检修复沉淀」一 · 判据依据 #71 / #78 / #107 |
| `host:lan-ubuntu:telemetry-stop-1d`(threatman 侧键形 alias:`telem-host-stale:lan-ubuntu` / `host-metric-stale:lan-ubuntu`) | **P1**(2026-12-11 T1206Z 轮升;**T1303Z 轮后 sysops 核实确认成立**) | **三面分开归属再判形态**:采集面(指标停)/ 可达面(22 / 9100 双口)/ 虚拟化面(`qm`/`pct` 同名)—— 多面同向且**台账在册** ⇒ 判「关机或脱网 + 资产台账未核销 + 离线节点 tailnet key 仍在册」 | ①`qm`/`pct` 无同名**只证「非 pve 虚机」不证销号**(lan-ubuntu 是资产账 §1 在册独立机,同账 glkvm 亦非 pve 虚机);②**旧存活旁证不能继承**(同机 16:51 CST 的 ARP/RST「活着」已过期);③**静默时长不能继承**(见 §二 规则 9);④双口不通才指向主机不在,单看指标停只能证采集面停;**⑤(2026-12-11T13:07Z 补)缓存条目不等于存活**:网关 / 邻居表里的 `STALE`、`Flags 0x0`(解析未完成)类条目均**不证可达**;同 MAC 复用多地址**也不证备路**(见 §二 规则 13) | 2026-12-11(**19:09 CST 轮**) | 2026-12-11(**T1303Z 本轮·sysops 核实回写 `13:07Z` + glkvm 带外核实回写 `13:10Z`**;上一末见 T1206Z) | **P1 确认成立(2026-12-11T13:07Z 回写)—— 形态判定:主机不可达(整机不在网络上),非 agent / 采集器单点故障**。证据 **五面同向**:①SSH 22 `EHOSTDOWN` `192.168.88.7:22`(×2)②同 L2 `lan-linux`(`.12`)`ping` **100% loss** + `nc` 22 / 9100 **均 exit=1** + `ip neigh` 对 `.7` **FAILED**(双网卡,同表 `.4` / `.8` / `.88` REACHABLE = 探测面自证)③网关 `wrt`(`.2`)ARP 有 MAC(**MAC 值只记于 patrol 页**)但 **Flags `0x0` 解析未完成**④tailscale `100.64.0.6` **offline**,`last seen` 1d(与末样本 `2026-12-10T09:15:55Z` 同量级)⑤排除:PVE `qm list` 8 台无同名(**非虚机被关**)。**本轮 P2 = 缺面记账,非降级裁定**(该缺面已由 sysops 补齐闭合)。**glkvm 带外核实(2026-12-11T13:10Z 补):无法判(状态面 401),待 owner 裁定凭据面** —— 带外 PiKVM/kvmd 在线(`192.168.88.99`,443/80,nginx 301,`/api/auth/check` UnauthorizedError),但 `/api/atx`·`/api/info` **401**、`/api/health` **404**(该厂牌无此口)、glkvm **无 SSH profile**(`ssh-profiles.json`);`.7` 的 `neigh` 双面复核 FAILED + 网关 `dhcp.leases` 无 `.7` 残留(静态 IP 或租约已清)⇒ **「已关机」与「宕机冻结」两形仍相容,末级形态未判**;取证面三选一(custodian 发 kvmd 只读凭据 / 增 glkvm 只读 SSH profile / 转物理面)待 owner。闭合二选一(资产核销 **或** tailnet key 吊销,不并做),待 owner 批;**零处置不变**,不作入侵定性 | [[ccoe-agent/patrol-2026-12-11T1109Z-threatman-p2-newfaces]] §一 #1 / §4.2 · [[ccoe-agent/patrol-2026-12-11T1206Z-threatman-threat-sweep]] §一 #1 / §4.1 · [[ccoe-agent/patrol-2026-12-11T1303Z-threatman-p2-observation]] §一 #1 / §三.1 / **§三.5(核实回写)** / **§三.6(glkvm 带外)** |
| `tooling:nsm-flows:no-output`(threatman 侧键形 alias:`cov-flows-empty:window`) | P2(待升级观察项) | **源声明 ≠ 取数面**:返回对象**无 `flows` 键**,或**窗内 0 行而库表有行** ⇒ 出向隧道/横向扫描不可判;判三层(库表有无行 / 返回 schema 有无该键 / 源声明名),三层证据面不同 | **「无输出」/「窗内 0 行」≠「无数据」**(库表侧 nsm.flows 714 万行且新鲜,见资产账 §4)⇒ 不得写成「无出向流量」;亦叠加「空 ≠ 干净」 | 2026-12-11(**19:09 CST 轮**) | 2026-12-11(**T1206Z 轮复现,形态=窗内 0 行**) | **待升级观察项**(补 flows 面,待 owner 批) | [[ccoe-agent/patrol-2026-12-11T1109Z-threatman-p2-newfaces]] §一 #3 / §4.1.3 · [[ccoe-agent/patrol-2026-12-11T1206Z-threatman-threat-sweep]] §一 #2 / §4.3 |
| `cloud:native-audit-not-wired`(threatman 侧键形 alias:`cov-cloud-local-only`) | P2(待升级观察项) | **审计面要分层**:工具调用面(经 agent 的动作,JSONL) ≠ 云控制面原生面(ActionTrail/CloudAudit/CloudTrail)—— 前者零条**不构成**「云上无动作」证据 | 「窗内 0 条」与「扩窗 N 条」都只在**已接线面**成立 ⇒ 新 accesskey / 安全组放开 / **根账号登录**在原生面未接线时是**不可判**,不是「查过没有」;原生面缺面**不会**因「本地落地链新鲜」而消失 | 2026-12-11(**19:09 CST 轮**) | 2026-12-11(**T1206Z 轮复现**) | **待升级观察项**(接线待排期 / owner 批) | [[ccoe-agent/patrol-2026-12-11T1109Z-threatman-p2-newfaces]] §一 #4 / §1.1 边界 / §4.1.4 · [[ccoe-agent/patrol-2026-12-11T1206Z-threatman-threat-sweep]] §一 #3 / §4.3 |
| `dns:192.168.88.12-13:unattributed-src`(threatman 侧键形 alias:`dns-egress:192.168.88.12-13:api.deepseek.com`) | P2(待升级观察项) | **未归因 ≠ 可疑**:三面(`ip neigh` / 遥测清单 / tailnet 端点)钉不住属主 ⇒ 只证**归因缺面**(DHCP lease / 交换机 FDB),不证恶意也不证清白 | **查「正常开发域」不构成清白证据**(域复用为 C2 是行业常态),也不构成恶意证据 ⇒ 只能记未归因观察项;归因亦不许单面定(同「不用单源定活死」族) | 2026-12-11(**19:09 CST 轮**) | 2026-12-11(**T1303Z 轮复现**;目标域仍为 `api.deepseek.com`,A+AAAA `OK`) | **待升级观察项**(补 DHCP lease / 交换机 FDB 后再判;**属主仍未钉**,本轮归因面一张未补 ⇒ 不升、不定性) | [[ccoe-agent/patrol-2026-12-11T1109Z-threatman-p2-newfaces]] §一 #5 / §4.1.5 · [[ccoe-agent/patrol-2026-12-11T1303Z-threatman-p2-observation]] §一 #3 / §三.3 |
| `dns-egress:192.168.88.10:mcp-saas` | P2(观察项) | **外部域出站先分「在册 / 不在册」**:出站解析成功(`rcode=OK`)只证**行为面**;判据 = ①源属主钉没钉 ②目标域在不在登记面(资产账 / 服务登记);两面都只证**登记状态**,不证**授权状态** | ①「不在册」不等于「未授权外联」(只证未登记),「已登记」也不等于清白;②**解析成功 ≠ 建连 ≠ 数据外送**,禁写成「已外联成功 / 已外泄」;③人机主工位跑 MCP 客户端解析 `mcp.*` 外部域属**预期形候选**(降可疑先验,但不作定论);④在册可观测栈 = **自建 openobserve**,与 `honeycomb` / `datadog` 类 SaaS **不重叠** ⇒ 不可用「反正我们有可观测栈」消掉 | 2026-12-11(**T1303Z 轮**) | 同 | **观察项**(**无同指纹先例,新面孔**);属主候选 = lan-mac(资产账 §7 #12 实测 `.10`),待 DHCP lease 面收敛;**四域归属 / 授权待 owner 认领** | [[ccoe-agent/patrol-2026-12-11T1303Z-threatman-p2-observation]] §一 #2 / §三.2 |
| `cov:ssh-audit-quiet:window`(threatman 侧键形:`cov-ssh-quiet:window`) | P2(观察项,建议按「合法安静」记账) | **窗口静默先分两形**:①**合法安静**(该窗确实无此类事件)②**覆盖缺口**(采集器停写 / 面未接);区分面 = **采集器末样本对时** + 全日基线,不是窗内计数 | **「窗内 0 条」本身不构成覆盖缺口**;「白天窗 + 全日有量 + 无人登录」⇒ 合法安静,不升 P1。反向也错:拿「平时有 2509 条」反推本窗「丢数据」——缺证据 | 2026-12-11(**T1206Z 轮**) | 同 | **观察项**(若要闭合为缺口,先给采集器末样本对时证据) | [[ccoe-agent/patrol-2026-12-11T1206Z-threatman-threat-sweep]] §一 #4 / §4.3 |

## 二、可复用规则(从指纹里提出来的行为约束)

1. **命令行禁拼凭据**(2026-12-11 随本轮归档沉淀):禁 `$(cat <secret-file>)` 内联进 shell 串,**凭据只走 env 通道 / 文件通道**。理由:命令行面同时落到 `ps`、shell 历史、审计日志,**三面都不受产物清理逻辑管辖**。
   - **registry basic auth 正形(2026-12-11 补记)**:取数面走 **env / file 通道**,投递面走 **stdin**(如 `docker login --password-stdin`)或进程内变量扩参 —— **不进 argv 字面、不拼远端 shell 命令串**、不把 `$(cat …)` 内联进 curl/shell 串。依据判例 **#76** `cred/temp_file_is_also_a_value_sink`(值可达面两个:①输出面 ②**临时文件 / 命令行参数 / 远端命令串**)+ #72 + #126 + #85(stdin 通道不转发会静默写 0 字节 ⇒ 改 stdin 必须同时验字节数)。
   - 正形载体:[[ccoe-agent/adr/adr-0004-vault-three-pillars]] 第 5 条(`sops exec-env` = 使用面终裁)· 先例证据包:[[ccoe-agent/research/devops-precedent-benchmark-2026-12-11]] §2(SOPS exec-env 零明文注入 / Vault Agent `env_template`+`exec` / Docker secrets tmpfs)。
   - 同族判例:#72(值不进输出面)· #126(`hc run` 无 `--env`、argv 吃旗标)· 本域 [[ccoe-agent/devlog]] R8(`pier_api_token` 不进 argv / 日志 / 输出面)。
2. **空 ≠ 干净**(遥测面早已定调;本条指纹是它在审计面的复用,但需叠上图 2 的前置):见 [[ccoe-agent/patrol-2026-12-10T0652Z-telemetry-introspect]] §3.1。
3. **差集判据 > 存在性/计数差**(2026-12-11 新增):审「有没有丢」一律做**条目级差集**(副本 vs 主文件、期望名单 vs 实际上报);「文件存在」「行数少了」都不作数。
4. **见 0 先查字段**(2026-12-11 新增):聚合面读数为 0 时,先确认**字段名在落盘 schema 里存在**,再谈异常。
   - **扩展(2026-12-11 19:09 CST 轮)**:同款适用于「**无字段**」形态 —— 源声明了某面但返回对象**无该键**时,先查**库表有无行**(有行 = 数据在、出口不在);三层顺序 = 库表行 → 返回 schema 键 → 源声明名。见指纹 `tooling:nsm-flows:no-output`。
   - **再扩展(2026-12-11T13:10Z 待批口径,未落判据)**:同款亦适用于「**端点不在**」形 —— 拿到 `/api/health` **404** 先查**该厂牌有没有这个口**(端点面缺失 ≠ 设备故障)。见 [[ccoe-agent/patrol-2026-12-11T1303Z-threatman-p2-observation]] §三.6。
5. **ts 书写**:带 `Z` 的时间戳差整 8h ⇒ 先怀疑 CST 墙钟被加 `Z`,不是时钟漂移 —— [[ccoe-agent/ts-writing-utc-z-card]](三实例合并,含本域文件名样本)。
6. **枚举给白名单,不给黑名单**(2026-12-11 修复落批新增):分类器 / 闸门类判据一律写成**「正面列举合法集 + 集外按最严归类」**,不写「前缀 / 禁名 + 兜底」。理由:黑名单与前缀兜底**必然跟不上新增实体**(#71 静态名单债),而漏判是**静默**的;正向枚举的错法是**多计**,多计在审计面可被发现,漏判不能(#78 口径失真 / #107 断言极性)。
7. **归因缺面 ≠ 可疑**(2026-12-11 19:09 CST 轮新增):源地址 / 样本钉不住属主时,先把「已接线的归因面」列清再点「缺的面」;**缺面存在 ⇒ 只记未归因**,不归因、不升级。反向同理:命中「正常域」也不是清白证据。理由:归因缺面是**结构性负债**(LAN 地址台账本就陈旧,见资产账 §7 #12),把它读成威胁事件会把负债伪装成情报。
8. **存活性 / 干净性断言必须带「时点 + 面」**(2026-12-11 19:09 CST 轮新增):断言「活着 / 干净」时必须同时给①哪一面②哪个时点。理由:同一台机上一轮 ARP/RST 旁证「活着」、本轮已 22/9100 双口不通 —— **旧旁证到期即失效**;同理「窗内 0 条」只在已接线面那个窗口内成立。
9. **时长量一律现算**(2026-12-11 T1206Z 轮新增):停报 / 过期 / `last seen` 这类「N 小时」写进结论前,必须用**当前引用时刻**减末样本重算,**不搬上一轮的字符串**。理由:同一末样本 `2026-12-10T09:15:55Z`,在上一轮窗末是 `25h53m`,在本轮窗末是 `26h50m` —— 数字也会「过期」,与规则 8 同族(旁证不继承,数也不继承)。
10. **「窗内 0 条」先分安静与缺面**(2026-12-11 T1206Z 轮新增):0 条 = ①合法安静 ②采集停写 ③面未接,三形处置完全不同;区分只认**采集器末样本对时 + 全日基线**,不认窗内计数。见指纹 `cov:ssh-audit-quiet:window`。
11. **分级不靠单轮派单,靠「面凑齐了没」**(2026-12-11 T1303Z 轮新增):同一指纹跨轮可升,也可因「面不齐」而**不动**;缺面时**既不升也不降**,状态保持上次判定的级别并标明缺哪面。理由:本轮 lan-ubuntu 派单按 P2 记,而卡内为 P1 —— 若把「本轮没拿到双口面」读成「降到 P2」,等于用**缺证据**当**反证**(同族:#107 假绿 / 规则 8 旁证不继承)。
12. **「不在册」与「已登记」都只证登记状态**(2026-12-11 T1303Z 轮新增):外部域出站判据 = ①属主钉没钉 ②域在不在册;两题**各自单独回答**,不互相推定。理由:未登记 ≠ 未授权,已登记 ≠ 清白;把两题折叠成一题,等于把「台账陈旧」读成「情报」。见指纹 `dns-egress:192.168.88.10:mcp-saas`。
13. **同 MAC 复用 ≠ 可达备路;缓存条目 ≠ 存活**(2026-12-11 T1303Z 轮后回写新增):网关 ARP 表里**同一 MAC 出现在多个 LAN 地址**时,别名地址**不构成 fallback**,除非该别名**单独验通**;`neigh` 表里的 `STALE`(缓存老化)与 `FAILED`(解析失败)与 `Flags 0x0`(解析未完成)**三个不同级**,不得混用、不得用前两者当「还活着」的旁证。理由:同 MAC 只证「**同一网卡曾被两条地址记录过**」,不证「该地址当前有主机应答」—— 与规则 8(断言必须带「时点 + 面」)同族;把它当备路,等于把「历史缓存」读成「多一条链路」。实例见 [[ccoe-agent/patrol-2026-12-11T1303Z-threatman-p2-observation]] §三.5 旁证(`.7` 与 `10.10.10.13` 同 MAC,`nc` 别名 22 exit=1 ⇒ 否决备路;`lan-linux2` 的 `STALE` 不作证据)。

## 三、本页不做什么

1. **不记原始数据**:计数、`tail` 时间戳、日志片段、副本条目数一律回 threatman 台账;本页只在判据里引用「口径」不引用「数值」。
2. **不立 J 号**:判断是否有同指纹判例的责任在本页的检索口径(三组关键词 + 四层范围:本域 `judgements/` → 本域全目录 → 他域 case-ledger → 逐档读);**新开 J 号须 commander 派单 + 回仓内 `ccoe-agent/docs/judgements.md` 正文面走号**,本页不臆造。
3. **不派单、不处置**:本页只记状态与待办流转,执行面归 sysops / custodian / operator / debugman。
4. **不改台账计数口径**:`findings.jsonl` 归 threatman(本轮起建,下轮起 **24h 同指纹去重**);本页不搬其数、不重算其率,也不另写去重规则。
5. **不代运维取证**:`EHOSTDOWN` / `ping` / `nc` / `neigh` / 网关 ARP / `tailscale status` / `qm list` / 带外 `/api/atx`·`/api/streamer` 均为 sysops 执行面;本页只落**结论与证据摘要**,不搬探测命令输出,不把「运维形态」写成「入侵形态」。

## 关联

- 证据页(最新轮):[[ccoe-agent/patrol-2026-12-11T1303Z-threatman-p2-observation]](P0/P1 = 0 + 3 条 P2:2 有先例 / 1 新面孔;窗 `12:48Z`→`13:03:38Z`;**§三.5 = sysops 核实回写**(#1 P1 确认成立·主机不可达 + 10.10.10.13 同 MAC 旁证);**§三.6 = glkvm 带外核实回写**(状态面 401 ⇒ 末级形态无法判 + 取证面三选一))
- 证据页(上轮):[[ccoe-agent/patrol-2026-12-11T1206Z-threatman-threat-sweep]](1 条 P1 主机静默 + 3 项覆盖缺口;窗 `11:51:51Z`→`12:06:51Z`)
- 证据页(再前):[[ccoe-agent/patrol-2026-12-11T1109Z-threatman-p2-newfaces]](5 条 P2 观察项;窗 `10:54:50Z`→`11:09:50Z`)
- 证据页(前轮):[[ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces]](§一 首轮判断 / §六 追查定案)
- 修复记录:[[ccoe-agent/devlog]] §「2026-12-11 巡检修复沉淀」(cloud-audit 分类器 closed + registry basic auth 正形 + 两处待核)
- ts 书写判据卡:[[ccoe-agent/ts-writing-utc-z-card]]
- 口径母本:[[ccoe-agent/patrol-2026-12-10T0652Z-telemetry-introspect]] · 开发过程:[[ccoe-agent/devlog]]
- 资产 / 归因面(本批依赖):[[herdr-ccoe/reference/asset-inventory]] §1 十三台 / §2.1·§2.3 可观测栈(自建 openobserve)/ §4 nsm.flows 实况 / §7 #12 地址陈旧(`.10` 实测属 lan-mac)/ §7 #16 登记矛盾 / §8 缺口
- 静默状态机:[[herdr-ccoe/decisions/decision-0028]](`expected_silent` 必带 `expires_at`)· 实况:[[herdr-ccoe/tracking/telemetry-inventory]] §2.1.1
- 同族台账:[[herdr-ccoe/tracking/tracking-fleet-drift]] · [[herdr-ccoe/tracking/telemetry-inventory]] · 同族判例账:[[herdr-ccoe/reference/case-ledger]]
