# 舰队 drift 追踪(2026-12-08)

来源:assets 三面对拍(registry / ccoe_inventory / 实况监听)+ 6 台节点复采。方法:机器侧 `ss -lntp` + `/proc/net/tcp[6]` 与 `services.yaml` 登记面集合比对。

> 跨机共享说明:`hc_doc` 是各 core 本机共享、不跨机路由,故本清单以 vault 为跨机真源(t79 在 lan-win 读取,我侧 context-gateway brainmd 读)。

## 已解决

- **tc-hk xray 端口**:登记 8443 → 实测 2053(vless/raw)。【2026-12-08 核实纠正】tc-hk 运行时与配置均已是 2053(config.json inbound 2053,bak-port8443 为改前备份,进程 12-08 04:30:20 重启,8443 tailnet CLOSED);但 services.yaml **当时仍登记 8443**——原句"已由 t79 修 services.yaml"不实,且探活面 fail=0 是假绿(探活连公网 addr,云侧接 SYN 即判 ok)。同句"49 条目全复验"亦不实:49 是更早快照的条目数(与下条"brain 幽灵条目…49 条目"同口径),现役 lan-mac 副本 50 条(ok 46 / fail 0)。已按实况把 services.yaml 的 xray 条目改 8443→2053 并复验。属改 net-ops skill 拓扑源时漏改 services.yaml 的实职疏漏。
- **services.yaml brain 幽灵条目**:lan-win 副本尾行管道分隔坏行已修,49 条目解析全过。实测行为是**静默跳过**而非硬失败。

## 未决

- **openwrt dns 归属错**:53 口实测为 AdGuardHome(pid 25176),dnsmasq 实听 5335。note 需改归属并单列 dnsmasq:5335。
- **ch-gateway 9444 未登记**:caddy 发布 9443-9444 双口,services 仅记 9443。复测仍成立。
- **8 台资产不在 hc 机器册**:tc-bj / tc-hk / ali-bj / oob-server / pi-server / glmkvm / openwrt / lan-mac;机器册仅 5 台。tc-bj/tc-hk/oob-server 已有 hc 二进制可优先。
- **pi-server 入册前置**:有 `hc 0.1.22` 二进制但无任何 agent 进程/配置(`~/.config/hc`、`/etc/hc-agent` 均不存在,无 systemd 单元)。须升 0.1.23 + 起 `herdr server` / `herdr-core serve`(含 hold socket),才谈入册。不是补一条登记就完事。
- **vector 8682/9598 只登记 ali-bj**:tc-bj/tc-hk/oob-server/pi-server 同一采集器也在听 lo 同端口。建议改口径:节点自有采集器不入服务册。
- **glmkvm 无遥测面**:Buildroot 设备无 vector(arm64 未装),`ccoe_panel_snapshot` 12 节点缺它。降级为人工巡检资产或补 vector。
- **assets.online 字段陈旧**:lan-mac `online=null` 但面板判 live(load1 5.27);`assets_online=12` 这个数偏低。
- **ali-bj 零容器空载**:docker 在跑但 `docker ps -a` 为空,仅 vector + tailscaled;在册仍按 2 条服务算。退役候选。
- **6 服务面 + 2 sidecar 未入册**:
  - `context-gateway`(lan-linux:3900,MCP Streamable HTTP 52 工具)
  - `servo-mcp`(:9203→9303)、`servo-mcp-auth`(caddy sidecar)
  - `gist-mcp`(:9202→8000)
  - `ch-mcp`(:9201)
  - `vuln-db-airflow`(pi-server `100.64.0.9:8090`,tailnet-only)
  - `opengist-restic`(备份 sidecar)
  - 注:context-gateway/servo-mcp/gist-mcp/ch-mcp 由 eve 侧与 t29 起,属主登记由 eve 做并报 t29 报备。

### exception 备案

- **context-gateway**:网关仅绑尾网 `100.64.0.4:3900`,客户端零认证且 52 工具含 brainmd/gist **写删面无 approval 闸门**;攻击面 = 尾网内任一进程;按「尾网可信但服务最小暴露」基线**接受**,变更时须复核。上游凭据 `GH_MCP_BEARER_TOKEN` / `GIST_API_KEY` 现为网关侧 `.env` 明文 0600、非金库挂载,待收金库(键名建议 `context_gateway_gh_bearer` / `context_gateway_gist_key`)。

## 容量告警(非漂移)

- **glkvm**:load1 8.4–8.6 持续,1GB 内存仅剩 157MB free,**随时 OOM**。非 ccoe 服务面,t79 侧不做主动巡检改造,记录在案;处置需减容器或加内存。
- **pi-server**:根分区 74%(228G/309G)。

## 方法学(三层论,缺一不可)

**`failCount=0` 不等于登记端口在听。** 探活走登记面,登记错则探活在错的世界里自洽。

1. **纪律**:改端口 = `services.yaml` + `registry` + `skill` 拓扑源**三处同步**(防新增漂移)。
2. **探活**:登记口补 TCP connect(防登记口静默死;仅证明登记口通不通)。
3. **对拍**:机器侧枚举真实监听 vs 登记面集合比对(抓存量漂移 + 漏登记 + 退役残留)。

落地形态:**对拍做成 deploy 后置动作(post hook)为主位**,定时巡检退为兜底抓存量。fleet 纪律原文见 `herdr-ccoe/.claude/rules/ccoe-cli-fleet.md`(t79 侧 0d62ea3)。

## 待 owner 裁决

1. brainmd 写面闸门 A/B/C(卡住判例沉淀与决策索引补全)
2. 探活补 TCP connect + 实况对拍接进 deploy post
3. pi-server 升 0.1.23 + 起 agent 后入册
4. 其余 7 台批量入册(machine 册 admin 级)
5. 遥测独立 org:A 新建 / B stream 前缀
6. registry 入 git 私仓真源(提案待出,含 sources 三列 + clone_root)
7. glkvm 容量处置


## eve 对接管续(2026-12-08 深夜轮,判例互换收)

**协作判例沉淀(双方共认)**:
- hc doc = 各 core 本机共享不跨机路由(eve 实证 version 1 本机可读/t79 侧 null)——跨机共享走 vault
- 三层防线定形:三处同步纪律 + TCP connect(必要不充分)+ 实况对拍(ss vs 登记面);落地 = deploy post hook 主位、定时巡检兜底(规则 0d62ea3)
- YAML 坏行宽松解析器下静默跳过非硬失败(eve 判重我判轻,实测定案)
- **七 org 实测口径(eve 全验,覆盖我记忆面误差)**:llm_gateway_request 归 llm_telemetry 非死历史(23576 行/30d);流数 gh_mcp 26(23 metrics)/rdg 14/vuln 4/pve 4/harness 2(traces/metadata);percentile_cont 可用、quantile 方言 ParserError
- oo_query streamType 洞(eve 侧独立实现):不发 type 服务端按 logs 面,metrics/traces 流"看得见查不到"(20002)——ccoe-mcp 侧无此洞(lib ooSearch 带 type URL 参数);长期收编方向定案:**防呆上提 ccoe-cli lib 共核**(ooSearch 本就在 lib,MCP 是薄包装),eve 七 org 口径表出来后提需求 t79 做上提
- 双面互检价值:两实现查同流不一致即暴露数据路径错——收编时保留 REST 直打兜底道

**eve 接管差距终态(配平完成)**:pi-server ssh 实测通(ubuntu 面,勿 grant 过度授权)/ registry git 私仓真源提案 eve 出 / org 枚举 eve 自派 / brainmd MCP 需求作废(context-gateway 已接)/ drift 真源 = vault 本笔记。


## lib 上提契约定案(2026-12-08,eve 七条 + t79 前置验证)

**前置验证结论(panel 语义实勘)**:panel 唯一消费点 llmGateway(),两处 ooSearch 硬编码正确流名(llm_telemetry/llm_gateway_request/logs),被顶层 Promise.all 直取无 catch——**panel 现状就依赖"流在所以不抛"**,防呆上提只是把抛错时机提前不改变语义;opt-out(strictStreamCheck)不需要;真正的必须项 = **枚举失败降级放行**(防呆查询自身失败时放行到服务端,否则网络抖放大成 panel 炸)。

**契约七条(eve 定)**:①assertOoOrg 七 org 白名单,非法附清单(含"default 不是遥测 org 实测 0 流勿用")②ooStreams 按传入 org 枚举绝不回落 default③streamsInSql 解析 FROM/JOIN 取 (schema,name) 对排除字面量/注释/子查询④流不存在按 (name, stream_type) 对报错附该 org+type 可用清单(比对键必须是配对,不能裸 name——同名流不同 type 各有解析判例:gh_mcp default 在 traces 2777 行/logs 9 行)⑤枚举失败降级放行(防呆不作新单点)⑥ooSearch 第 5 参 type 默认 logs 向后兼容⑦guardSql 三消费面全过(panel 现在不过,硬编码常量补守卫零成本)。

**纪律**:防呆层任一失效必须有 REST 直打兜底道(带 type/org 不经客户端校验)——流名闸/org 闸/type 闸错判都伪装成"流不存在",REST 直打唯一证伪通道(eve 侧 --raw 开关,t79 侧 ooSearch 本就是 REST 直形)。

**七 org 实测口径表(eve type 闸全验后)**:cc_telemetry 10 流(m8/l2,主 eve_ops_tools@logs+claude_code_*@metrics)· llm_telemetry 1 流(l1,主 llm_gateway_request)· gh_mcp 26 流(m23/t1/l1/md1,主 mcp_requests@metrics+default@traces)· vuln_db_server 4 流(主 vuln_db_api_requests@metrics)· harness_call 2 流(仅 traces+metadata,无 logs/metrics——span 面)· pve_mcp 4 流(主 pve_mcp_admin_requests@metrics)· rdg_telemetry 14 流(m10/l2/t1/md1)。metadata 面不开第四 streamType(OO 内部 trace 索引,稀释工具面)。


## Infisical 统一接管金库(2026-12-08 用户裁定,eve-ccoe 执行中)

**裁定**:用户决定 Infisical 线(lan-linux2:8080)统一接管现有 SOPS+age 金库——推翻 ADR-0006"SOPS+age 维持"裁定,触发器由 Infisical 能力满足(动态凭据/ACL/操作者面)。

**t79 立场(已交底 eve)**:协助不阻塞,三件——①金库全景交底(~/.ccoe 多机副本,60+ 键,唯一消费 CLI = ccoe_cli vault.ts loadVaultTree,消费点散 costs/openobserve/observe/fleet);②决策轨迹须留:ADR-0006 翻案要在 vault 落新决策(更新 0006 或另立);③迁移设计稿先行:Infisical 项目结构映射现有键 + loadVaultTree 兼容层 + 双轨灰度期——金库是真源,断 loadVaultTree 即炸 fleet,一把梭哈不可接受。

**待 eve**:迁移设计稿(vault 评审)→ 双轨灰度 → 切换。旧 SOPS+age 副本在切换验证前不撤。


## ssh/机器接入面三机统一(2026-12-08,t29/t3x 派单,t79+t29 分工收口)

**三键正形(三机一致)**:`id_ed25519`(人机)/ `id_ed25519_fleet`(自动化,omc/actl 同物异名实勘定名)/ `github_id_ed25519`(repo,真源 lan-win)。设备键(immortalwrt/routeos)= 目标侧认钥约束注记,非家族;rasa_geelib 遗留清档 .archive/。

**落地**:win(fleet 改名+config 5 处+HashKnownHosts+备份 .archive/config.bak-20261208)/ mac(8 处替换+omc 归档+14 Host 全绿)/ lan-linux(2 处+glkvm 实弹通)。fleet 命令全链实弹(19+5+6 容器)。

**两册边界定案(判例)**:ssh config 管"怎么连"(fleet.ts:44 别名消费+BatchMode),hc machine 册管"hc 管辖面"——不合并,连接层与 agent 运行时解耦(tc-bj 失联时 ssh 面全死带外道可救的价值);8 台不在册零影响,按需单台入。

**待办**:③known_hosts 重置渲染脚本(t29 备,金库 ssh_host_fingerprints TOFU 键 owner TTY 面后)④config 模板入 ccoe_cli/infra/(角色代称形,跟 t3x registry 迁移同窗)。


**注记(ssh 统一案,t3x 修正)**:fleet.ts 锚点两仓差异——herdr-ccoe = commands/fleet.ts 单体(sshJson L44-46);ai-ccoe/eve-ccoe = core/fleet-core.ts(L44/L46 真消费点)+ commands/fleet.ts citty 薄壳重构形。两仓同源不同构,引用锚须标明属仓。lan-linux 侧 omc→fleet 兼容软链一周期(在飞过渡)。

## 未决补记(2026-12-08 目录改名轮,eve 记)

- **glkvm tsaddr 两册口径不一致(登记漂移苗头,未收口)**:资产册 `glkvm.tsaddr` 仍写 `100.64.0.7`,而服务登记 `glkvm-tailnet` 条目 note 记「2026-12-08 节点重建后新 IP 100.64.0.14,旧 0.7 已作废」。改名轮终验时 `assets` 13/13 在线、`glkvm-tailnet` probe ok,**是靠名形归一(normTailnetName)兜底**才没塌成 fail;一旦某条消费路径只走 tsaddr 强键(如 tailnet 对齐、探活首目标优先序),就会指向已作废 IP。处置:**下轮按 tsaddr 强键对拍收口**,以源机 `tailscale status --json` 实况为准定改哪一册;标识字段(tsaddr)改动属须回 t29 报备项,不在自走面。口径提醒:`assets_online: null` = 取数失败,`0` = 真离线,两者不许混读。

- **本笔记实名待对齐**:上文「未决 / 容量告警」两节仍用旧名 `glmkvm` / `openwrt`;资产册实名已入册为 `glkvm` / `immortalwrt`(域名 `glkvm.ts.d3fend.cn` / `openwrt.ts.d3fend.cn` 保留不改)。属队列里的「别名对齐」项,本笔记随该轮一并换名,本轮不动。



## 事故与带外能力记档(2026-12-08,eve 记;t29 交底)

### 事故 A · 单点 DERP 断 ~7-10 分钟(立项的首次真实故障实证)

- 现象:12:24:15→12:31:19 UTC,云面前门 `hs.d3fend.cn`(62.234.186.128:443 = tc-bj)对 `/derp` 与 `/machine/map` 同时 502;5 台云机全经单点 DERP d3fend(region 100)中继 → LAN↔云全断(含 rustdesk);LAN 直连面同期完全正常。自愈后 `derp-100 connected; connGen=4`,5 台 ping 全通(via DERP 9~88ms,无一条 direct)。
- 根因(t29 交底):改 tc-bj headscale `listen_addr` `0.0.0.0:8080` → `100.64.0.8:8080` 并重启 → registry-caddy 在容器网络内够不到 8080 → DERP 与控制面全断。已回滚 `0.0.0.0:8080`,relay 恢复。云防火墙无 8080 放行 ⇒ 公网不可达,安全由防火墙层兜。与我方 12:22:19 的 extra-records 写入无关(该假设已撤销)。
- 判例(已入册 code 面 pitfalls):改服务监听绑定前先枚举所有 upstream 消费方(本机反代 / 容器网络 / tailnet / 云防火墙),逐个确认新绑定仍可达;绑定变更必伴重启,而 DERP、控制面这类全网单点动它=动全网;变更后从消费方视角验证,回滚命令预先备好。
- 对「单点 DERP」立项:本事件即首次真实故障实证。另核 region 999(embedded)虽已启用播发,但 advertised IPv4 仍是上游模板占位 `198.51.100.1`(RFC 5737),netcheck 测不出延迟 ⇒ 999 当前不构成兜底。优先级:**第二 DERP 节点 > 启用/修正 999**。
- 告警口径教训:此类故障在探活面只表现为「connect 超时 / unknown」,易与探针执行位故障混淆;正确观测面是 `hs.d3fend.cn/derp`(502 vs 426)与 `/machine/map` 的 5xx。unknown 大面积同现时先问是不是单点前门,再怀疑探针。

### 带外救援能力 · 腾讯云 TAT(待排期接入,仅记档)

- 腾讯云 Lighthouse 无 RunShell action;实例内执行命令要走 TAT 服务的 RunCommand 接口,前提是实例已装 TAT 客户端。
- 价值:SSH 全断时的带外救援道(本次事故里 tc-bj 只能等自愈,正是因为缺旁路执行面)。
- 定位:给 ccoe 云面工具接一条 tat.RunCommand 能力;需先核每台云机 TAT 客户端在位与否,再谈命令面与审计。未排期。

### oob 三条退役(owner 裁定,登记面待对拍同步)

- `dns_oob`(53/9999)停+禁用;`poc-web`(8080)停+禁自启 ⇒ services 面这 3 条 fail 属预期态,不是故障。登记面对拍时按退役处理(移除或标 probe 豁免),headscale「8080 改私网」指令同时撤销(单点风险 > 暴露收益)。

### Infisical 副本迁移落地(同日,同批)

- 项目:`ccoe` / slug `ccoe-main` / id `7f2cec79-9720-43e5-8f10-280e98933686`(旧 DB 手工行 `13316576-…` 已按正道清掉;根因是缺 project 级 membership 行 + 缺 env root folder,非缓存)。全库备份 `/opt/infisical/backup/infisical-full-20261208-122407.sql.gz`(193513B)。
- 迁移结果:SOPS 金库 53 键 = 迁出 33 + rdg_api_key(lan-linux 文件)1 = **34 枚写入 prod**,逐键长度对拍 match 34 / mismatch 0,幂等复跑 updated=34;20 枚留守(infisical_* 自举 6 / ssh_fleet 2 / ssh_host_fingerprints / age 公钥 5 / hosts+lan_hosts / mesh_map+mesh_peers / aws_region / nsm)零混入。**SOPS 一字节未动,仍是唯一真源**。
- 口径:env 用 prod(这批全是生产在役凭据);键名原名直传(便于两侧逐键对拍);automation identity 以 member 角色即可写,无提权。
- 域名面:`infisical.ts.d3fend.cn` 已提级(headscale extra-records 热载 + fleet-proxy 反代 `100.64.0.5:8080`,零重启;实探 200/23472),登记面 domain 已入册。



### 事故 A 取证补记(2026-12-08,eve;只读取证,证据链闭合)

- **重启窗口与故障时长逐秒吹合**:headscale `container kill signal=15` 12:24:15.427Z → `die exitCode=0` → `start/restart` 12:24:15.604Z;回滚那次 12:31:14.954Z 号令同理。`execDuration=419s` = 502 窗口宽度 ⇒ **坏配置的在线时长就是故障时长**。
- **错误绑定实锤在日志里**:`12:24:16.7639Z INF listening and serving HTTP on: 100.64.0.8:8080`(错误绑定);`12:31:16.7936Z … on: 0.0.0.0:8080`(回滚生效);`12:31:23.86Z GET /derp status=426`(DERP 健康恢复)。12:24:16→12:31:14 区间 **零 http request 日志** → 与「容器网络够不到 8080」一致。
- **extra-records 假设已证据性排除**:写入时刻 12:22:23.399Z(同 inode),其前后 `12:22:13.747Z GET /derp/latency-check 200` 与 `12:22:34.220Z POST /machine/map 200` 日志连续、无 banner/无重启间隙;`extrarecords.go:146 file watcher error channel closing` 在**两次**关停时各出现一次(回滚那次当时并无写入)⇒ 那是关停期 watcher 竞态噪声,不是故障源。
- **前门拓扑**:443 = registry-caddy(docker-proxy, caddy:2) → headscale:8080;headscale 自己不听 443。故 hs.d3fend.cn 的 502 是 Caddy upstream 失败页。这也直接推出加固方向:若要再绑私网,必须让 registry-caddy 走**同一 docker 网络内的服务名**,不能靠宿主 tailnet IP。
- **主机层干净**:dmesg 无 oom-killer / 无盘满 / 无 ext4 错;`/` 40G 用 31%。`RestartCount=0 / ExitCode=0 / OOMKilled=false` ⇒ 人为/编排重启,非崩溃非 OOM。
- **oob 三条实况与裁定一致**:`dns-oob` `is-enabled=disabled / is-active=inactive`;`poc-web` `Exited(0)` 且 `RestartPolicy=no`、无 compose labels;本机 53/9999/8080 均 closed、`ss` 空。**但有个残留口子**:`dns-oob.service` 的 vendor preset 仍为 `enabled`(`list-unit-files` 显示 disabled/enabled),将来跑 `systemctl preset-all` 会被重新置 enabled → 硬保障需 `systemctl mask`(待批)。
- **可观察性缺口**:本次 7 分钟全靠用户侧报障才发现——探活面只有 TCP,`hs.d3fend.cn/derp` 需要一条 **426 断言**才能提前发现(建议项,未做)。



### 技术结论封案 · headscale 8080 为何必须绑 0.0.0.0(2026-12-08,t29 实测定论;入档备查)

- 实测拓扑:registry-caddy 是**容器网络**客户端,其 upstream 指向 `172.19.0.1:8080`(**docker 网桥网关**);而 headscale 是**host 网络**模式。
- 因此:headscale 一旦改绑 `127.0.0.1:8080` 或 `100.64.0.8:8080`,网桥网关的 8080 就**无人听** → Caddy upstream 失败 → `/derp` 与 `/machine/map` 同时 502 → 单点 DERP 断、全云机 relay 断。**与 12:24 事故同型,不是偶发。**
- 真要收私网的唯一正解(本次不移):把 headscale 也改成容器网络模式,让 caddy upstream 走**服务名**;隔离才成立。
- 裁定:为一个单点 DERP 做这个改造**不值得**(动 DERP = 动全网),所以**封案不动**。
- 现状即安全且稳:headscale 绑 `0.0.0.0:8080` + 云防火墙**无 8080 放行规则** ⇒ 公网不可达,安全由防火墙层兜底。
- 判例联动:`bind_change/upstream_enum`(改绑定先枚举消费方)。本结论是该判例的反向注记 —— **有些绑定看上去是改宽了,实际是消费方拓扑决定的唯一可行面**;收窄前必须先改拓扑,否则就是给自己造断网。



### tc-bj 8080 本机 ACL 定案(2026-12-08,owner 定案;t29 实施并活验)

- 模型:**0.0.0.0 监听 + iptables 分面收口**(与「收窄监听绑定」互斥的方案——绑定面由消费方拓扑锁死,收口放在 ACL 层)。
- 规则概要:放行 `established` / loopback / `172.19.0.0/16`(registry-caddy 容器网桥)/ `100.64.0.0/10`(tailnet),**DROP 其余**。
- 持久化:`/etc/iptables.rules` + `iptables-restore.service` 开机恢复。
- 活验:DERP `200` / tailnet `pong 8ms` / **公网直打 DROP**。
- 意义:「0.0.0.0 监听」不再等于「公网暴露」——暴露面判定必须**分层看**(监听面 + 云防火墙 + 主机 ACL),单看 ss 会误判。这条与三面可达口径互补。
- 待办(我,下轮):登记面 `headscale-serve`(8080)条目的 note 补一句『本机 ACL:三面放行 + 拒公网』。

### 挂账 · oob-server 本机零防线(同款方案可复制)

- 事实:oob-server 侧服务在公网面有监听,但**无主机层 ACL**(只有云侧端口状态),风险形态与 tc-bj 8080 事故前同型。
- 可复制方案:同上(0.0.0.0 监听 + iptables 分面 + 开机 restore)。
- 触发条件:owner 要收时再做;**未排期,仅记档**。



### 事故 B · rustdesk 注册道断(2026-12-08,eve;删除合并防火墙规则所致)

- 现象:rustdesk 注册/NAT 打洞不可用;TCP 面看着正常,易误判为远端问题。
- 断因:**删除云防火墙里一条合并规则 `UDP 21116,21117`**。该规则承载的是 hbbs **注册道**(UDP 21116),TCP 只是中继面。已补回 UDP 21116/21117 规则,外源实弹验证包达 hbbs(13.215.113.48→21116 tcpdump 抓到),描述标 restore;TCP 面不变。
- 前提错在哪:B 案的裁定前提句是「rustdesk 全走 TCP」——**该断言未经逐口反证**,而事实是注册/打洞必走 UDP 21116。责任链在裁定侧(前提句未被质疑),执行侧的「实存是合并规则、四元组匹配不上 → 停手回报」判断当时是对的。
- 判例(已入册 code 面):`port_rule/proto_enum` —— 删端口/ACL 规则(尤其合并规则)前按**协议×端口**逐口枚举监听(`ss -ulnp` + `ss -tlnp`);**只验 TCP 不能推断 UDP 该关**;同口 tcp+udp 双协议是常态。另加一面:**规则的前提句本身也要能反证**(「某服务全走 TCP」这类断言必须逐口验过才能当裁定前提)。
- 登记面待办(我,同批):全部 rustdesk 条目 note 补「注册走 UDP 21116,勿删 UDP 面规则」。
- 方法论增量:防火墙规则不是「端口集合」,是**协议×端口的承载面**;合并写法(`21116,21117`)会掩盖协议差异,删除前必须拆到协议维度看。


## GUI 迁仓 herdr-gui(2026-12-08)+ mod 取数机制研究

**迁仓**:herdr_mods(九 ccoe-* mod + sync.sh)/ herdr_layouts(ccoe-main.json)/ skill herdr-mod / 两条 GUI 规则 → 独立仓 D:\repos\herdr-gui(b89074d);herdr-ccoe 侧出仓(0accd3a,45 文件 -117443 行);新工位 t80 已开,交底完毕。ccoe 二进制定位(~/.config/herdr-app/data/ccoe.json)不变,数据面 mod 消费链无恙。

**herdr mod 远程取数机制(第一手结论,三形态)**:
1. **本地数据道**:exec(coeBin, [子命令, "--json"])——coeBin 从 ~/.config/herdr-app/data/ccoe.json {"bin":…} 解析,缺/坏回退源仓常量(ccoe-asset-views L46-51)
2. **远程执行道**:exec 第 3 参 `{ on: space.machine }`——命令在目标机用户真实环境跑(AGENTS L922 官方形);files 类 location() 推导 on(终端地址前缀 machine/ 段 or space.machine,main.js:9)后全链 {on} 远程
3. **MCP 桥道**:监测 tab 走 mcp2cli → ccoe-mcp panel_snapshot --output json(用户裁定 2026-12-02:mod 不直 exec cli,走 mcp2cli 桥)

**硬约束判例**:herdr exec 无 env 选项(传了被静默忽略,herdr.d.ts 实证)——配置走 mcp2cli 配置名路由或 CLI 参数;fetch 可用(AGENTS L1100)但 fs 限定 fs/promises + home/.config 范围;watchFolder 无 on= 路由(引擎缺口,轮询兜底);竞态 = 每 await 后 key() 比对;节流 = AT_ONCE 6(机器核心 16 并发上限官方注释)。

**用户裁定进行中**:ccoe cli → HTTP api(接口设计时 herdr-gui mod 消费面对齐,勿改两遍)。
