---
adr: true
title: eve-ccoe-mcp-federation-architecture
status: accepted
date: 2026-12-07
tags: [decision, adr, eve, mcp, federation, ops-center, herdr]
rename_note: "原名 eve-ops,2026-12-09 改名批 4 更名(eve-ops → eve-ccoe);历史引用见此"
---

# eve-ccoe AI 运维管理中心 + 十 MCP 联邦架构(2026-12-07 四步落地)

## 背景

用户蓝图原话:"我们所有的mcp brain-md · clickhouse-mcp · gh-mcp · herdr-mcp · opengist · openobserve-mcp · pve-mcp · rustfs-mcp · servo-fetch,接入我们定制的eve agent,我们的agent就是一个AI运维管理中心,其他agent靠herdr-mcp和它通信"+"ccoe-mcp 要带skill ext"+"三件搭建成远程docker服务的mcp""都搭建到lan-linux上"。按步骤分四步落地,每步 impl→verify 独立裁决。

## 决策(四步四形)

1. **ccoe-mcp 二开**(步骤1):SDK 1.x→v2(@modelcontextprotocol/server@2.4.0,server.tool 已删改 registerTool);skills ext 官方形 `loadSkills('./skills')+attach`(SEP-2640,skill:// URI);serve 双形(stdio 默认兼容 + --http <port>);三运维 skill(fleet-status/vault-hygiene/incident-escalation)。verify 8/8。
2. **eve-ops 中心**(步骤2):/Users/ray/repos/eve-ops;overcast 网关(ds-cx-flash)+ 中文运维指令;`agent/connections/` 逐服务一文件(defineMcpClientConnection,description 写给模型);bash 工具内置默认。verify 6/6(eve__search×4→ccoe-mcp__service_health 实调,43 服务三态)。
3. **lan-linux 三容器**(步骤3):ch-mcp(官方镜像 9201,原生 Bearer+/health,backend chdb mcp_admin)/ gist-mcp(上游仅 stdio→supergateway 4.4.0 桥 9202,双层鉴权)/ servo-mcp(原生 HTTP 9203+Caddy 门面,二 bind 127.0.0.1 硬编码→sidecar 共享 netns+Host 重写)。token 48hex×3 入金库(ch_mcp_auth_token/gist_mcp_api_key/servo_mcp_bearer)+ settings env。verify 8/8(真调:chdb 26.8.9/gistadmin/example.com 渲染)。
4. **herdr-mcp Node 迁移**(步骤2.5):rust-script 形迁 ccoe_cli `herdrmcp` 命令域;31 ToolDef 原文;**hc connect 常驻桥**(懒启动/断线重连/120s 超时);write/admin env 双门禁(12/24/31 三态);skills 保真(ops/chat);9204 常驻台(WRITE=1)。verify 全 PASS。第 10 连接已挂 eve-ops。

## 架构终态(用户蓝图落地)

```
eve-ops(运维管理中心,lan-mac)
├─ 十 MCP 连接:brain-md·ccoe-mcp·herdr-mcp·openobserve·pve(直连) + gh·rustfs(远程) + ch·gist·servo(lan-linux 容器 9201-9203)
├─ bash 工具(官方沙盒)
└─ 其他 agent ⇄ herdr-mcp(9204,hc 台面全桥)⇄ eve-ops(通信正道)
```

## 坑清单(实勘,全部有出处)

| 坑 | 避法 |
|---|---|
| eve connections 只吃 Streamable HTTP/SSE,无 stdio | stdio 服务必须 HTTP 化(ccoe-mcp --http/supergateway 桥/Caddy 门面);herdr-mcp 走 HTTP 9204 |
| SDK v2 删了 server.tool(),zod v4 连带(hc.ts z.record 补 key 型参) | v2 迁移先查 breaking changes 面 |
| servo-fetch 二进制 bind 127.0.0.1 硬编码 + rmcp Host 白名单只认 localhost | Caddy network_mode:service: 共享 netns + header_up Host 127.0.0.1 |
| supergateway 桥无 Mcp-Session-Id(无会话头 tools/list 仍 200) | 行为差异记录,客户端兼容面留意 |
| ghcr servo-fetch 无版本 tag(仅 latest) | GitHub release 二进制自建镜像 pin |
| eve manifest 缓存:eve build 后改 connections 源码,url 不刷 | npx eve info 触发 discovery 重编 |
| MCP HTTP 401 无 WWW-Authenticate(servo 口) | 客户端兼容性,非判据 |
| herdr-mcp 同桥串行化:hc_run wait=true 长等会队头阻塞 | tasks 面(SEP-2663)是正解,后续批 |

## 后果

正向:用户蓝图四句全部落地;十 MCP 全活体验证;运维中心可查资产/查库/抓网页/派单工位;子 agent 架构(A 形起步)已有预研。
负向/挂账:①openobserve-mcp 401 未修(客户端 token 面与 gh-mcp 同病,治法同);②eve-ops 三个连接 token 靠 settings env 注入,跨机分发未自动化;③ccoe-mcp/herdr-mcp 两个 920x 常驻台跑在本机 hc(t2h/t2k),重启纪律待定(是否注册 launchd);④tasks 长任务面未迁;⑤金库键入册未同步 lan-win 真源(双机漂移挂账延续)。

## 验证锚(下轮 refine 对照)

- 十连接 manifest 齐(jq .connections = 10,url 全实指)✓ 2026-12-07
- 四连接活体(后台轮询中):ccoe service_health/clickhouse run_query/herdr hc_ls/servo fetch——结果落本决策后续批注
- 三容器 20 docker ps(16+4)✓;401 负面全 ✓
- 子 agent 架构方向:A 形(写面集中)起步→C 形(approval 门)演进;巡检不 fan-out(全局读面主 agent 一轮跑)

## 循环启动

新代码三个仓位(ccoe_cli herdrmcp+skills / eve-ops / lan-linux srv 三目录)→ spec 查漏下轮覆盖;子 agent 生成器(fleet-registry→subagents 目录,exception 逐字防呆)是新 adr 候选。


## 验证锚补注(2026-12-07 晚,四连接活体实测)

后台轮询窗口内 stream 实录:eve-ops 会话实际调用 `herdr-mcp__*` 前缀工具(eve__search 返回 hc_doc_get/hc_exec/hc_events 等签名,模型进 herdr-mcp 面)——**跨 agent 通信链(eve→herdr-mcp→hc 台)实证打通**。

## 子 agent 架构预研收编(同一 verify agent 的运维环研究,要点)

- **运维环映射**:定时巡检=eve schedules(cron,root-only,须纯只读——"needs approval fails the session"判例;ccoe-mcp 13 工具全只读恰好零死锁);告警推送=schedule handler to(channel);值班表电子形
- **三层形**:schedules/(patrol.md 每时 service_health 全量,正常静默)→ 主 agent(值班调度员,持升级出口)→ subagents/(每服务一,deferred 不撑工具列表;fleet-registry 条目机械生成 instructions——exception 字段逐字入册防呆:ccoe-oo pin 不可逆迁移/ch-gateway caddy pin/vuln-db init 容器 Exited(0) 正常态/qh 手搓非 ghcr)
- **巡检不 fan-out**:正常态全局读主 agent 一轮(能力饱和判据);子 agent 只接异常深查/修复评估
- **粒度**:每服务一个成立;fleet-proxy 双节点合一;edge-nodes(tc-bj/tc-hk/pi/oob)起步一个——但其 hc core 存在性未证(修复手走 ssh,tools 面不同构,需实勘)
- **基建缺口已闭**:研究时 herdr-mcp stdio 挂不进 eve——本决策步骤 2.5 已落 HTTP 9204 并挂第 10 连接(研究结论的最新事实已超前)
- 升级出口收主 agent 单点(子 agent 不带 hc send,防并发升级同工位)


## 架构判据补遗(eve HTTP-only 的类型级证据)

- **eve connections 只开 HTTP 门**:`McpClientConnectionDefinition` 类型唯 `url` 字段,无 command/args(dist 类型文件实证)——stdio 在 eve client 类型面上不存在,非配置技巧。设计因:eve 是常驻服务端框架(durable session/多实例),stdio 子进程生命周期绑 server 进程,HTTP 端点才可重连/跨机/多 agent 共享
- **双形各司其职**:stdio 服务 CC/harness 侧(`.mcp.json` 消费面);`--http` 服务 eve agent(9200/9204)。直连少一跳,server 进程独立于 eve 存亡(重启 eve 巡检不断桥)
- 一句话判例:不是我们选了 HTTP,是 eve 只开 HTTP 这扇门,而门已修好


## 交接:子 agent 落地圈(用户已裁 A 形,待 impl 开工)

**用户裁定:deploy 写面 = A 形(共享主 agent herdr-mcp 9204 WRITE 档)**——软边界起步,后续可平滑升级 B 形(只读+approval 门),不互斥。

### 待落地清单
1. scaffold 接线:主 agent 十连接已含 9200/9204,零改
2. skills 拷入:ccoe_cli/skills/ 三件 → eve-ops agent/skills/ 原样(eve 兼容 Agent Skills 标准)
3. 4 职能子 agent(agent/subagents/<role>/):observer(只读 never) / deploy(A 形经 9204,写面靠 instructions 约束) / resource(grant/secrets/costs) / security(key/mesh/routeos/openwrt/services)
4. 生成器:fleet-registry.yaml → agent/skills/services/<service>.md,exception 逐字防呆(ccoe-oo pin 不可逆 / vuln-db init Exited(0) 正常态 / qh 手搓 / caddy pin)
5. patrol schedule:agent/schedules/patrol.md,cron 每时,service_health 全量只读,正常静默
6. 边缘节点实勘:tc-bj/tc-hk/pi/oob 的 hc core 存在性(edge-nodes 执行手定形)

### 交接锚
- 产物:ccoe_cli(9 commit,HEAD 7807cf2)/ eve-ops(6 commit,HEAD adca3f5)/ lan-linux srv 三目录 / 金库 47 键 / decision-0022 + 补注
- 研究 agent 存有完整交付 brief(职能矩阵/authored tool 示例/sandbox 档位),可 SendMessage 索取
- 常驻面重启纪律(launchd)挂账未裁


## 第一阶段收官:ccoe/herdr 原生工具化(2026-12-07 深夜,verify 终验 ACCEPT)

用户裁定原话:"我们不需要ccoe-mcp 给eve封装原生ccoe tool" + "我们也可用封装原生的herdr tool,不需要mcp" + "先慢慢来集成 ccoe/herdr 主 agent 接受需求,然后按 ccoe 功能分职能子 agent"。

### 落地

- **12 原生工具薄壳**(agent/tools/ + lib/ccoe-cli.ts execFile --json):ccoe_inventory/service_health/tailnet_status/vault_status/panel_snapshot/db_query + hc_ls/get/read/send/run/exec;db_query **自带 guardSql 只读守卫**(动词白名单+OUTFILE/DUMPFILE 拒,acrossai#293 判例移植——CLI ch query 服务端无读限,守卫必须在调用方;活体验证 CREATE 被拒零副作用,chdb 全库扫描零测试残留)
- **两 MCP 连接退役**(根+子 agent 的 ccoe-mcp/herdr-mcp),终态八远程连接(brain-md/gh/pve/rustfs/openobserve/ch/gist/servo)
- **框架发现**:eve declared 子 agent 零继承是全维度(connections+tools)——原生工具给子 agent 用必须目录内 re-export(observer 6/deploy 8/resource 4/security 3)
- **920x 常驻台退役**(t2h/t2k kill+rm):原生化后零服务器依赖
- 活体:ccoe_inventory 查 13 资产 12 在线、deploy hc_ls 报 3 台、守卫拒 CREATE;patrol/inventory-diff schedule 改口原生工具名
- commits:b1d3d46/b0f0687/78d8107/decc516/c5adefc(HEAD)

### 第二阶段待开(用户已定方向与节奏)

按 **ccoe 功能域六面**重划职能子 agent(现 4 职能形 → tailnet/内网/云资产/基础服务/资产/密钥),映射 ccoe 24 命令域;节奏"慢慢来"——逐域落逐域验。

### 判例沉淀

- authored tool 薄壳 = A 形软边界正载体:approval 可挂,守卫可内嵌(db_query 实证)
- eve 子 agent 零继承覆盖 tools 面——re-export 是挂载正道
- "CLI 自带只读"不可信,守卫在调用方
