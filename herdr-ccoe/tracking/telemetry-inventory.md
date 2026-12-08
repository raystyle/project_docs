---
title: 遥测体系台账(org × 流 × 属主 × 接入面)
tags: [tracking, telemetry, openobserve, fleet]
---

# 遥测体系台账(telemetry-inventory)

**取数**:2026-12-08 23:14 CST(T0=2026-12-08T15:14:20Z) · 取数机 lan-mac · 只读(GET /streams + POST /_search SELECT)· 全量产物 `/tmp/oo-inventory.json`(33.5KB,含每流 age/writes_5min/verdict)。

**一句话**:七 org 共 **63 条流**(logs 8 / traces 6 / metrics 43 / metadata 6);按「近 5 分钟写入条数 + `_search` last_ts」双面判:**40 活写 / 19 静默 / 4 空壳(0 doc)**。

---

## 1. 属主总览

| 属主 | org | 流数 | 活写 | 说明 |
|---|---|---|---|---|
| **CC(Claude Code 会话)** | `cc_telemetry`(共用) | 9 | 9 | 7 条 `claude_code_*` metrics(≈2.76GB)+ `default` logs(122MB/109,958 行)| 
| **eve(ccoe 主 agent)** | `cc_telemetry`(共用) | 3 | 3 | `eve_ops_tools`(logs)+ `eve_traces`(traces)+ 其 metadata 索引 |
| 探针残留 | `cc_telemetry` | 1 | 0 | `probe_ccorg_metric`(1 doc,12-05) |
| **overcast LLM 网关** | `llm_telemetry` | 1 | 1 | `llm_gateway_request`(logs,13.6MB/30,226 行) |
| **gh-mcp 服务** | `gh_mcp` | 26 | 15 | 主力 `mcp_request_duration_*` / `mcp_requests`;旧 `http_client_duration_*` 族已停 3.1~3.2d |
| **vuln-db-server** | `vuln_db_server` | 4 | 3 | traces + `vuln_db_api_requests` 活 |
| **harness 工具 / herdr-mcp** | `harness_call` | 2 | 2 | 仅 traces + metadata(无 logs/metrics) |
| **pve-mcp** | `pve_mcp` | 4 | 2 | `default` logs 422MB/1,080,949 行(1210 条/5min)活;**traces 族停 24.9h** |
| **rdg-mcp** | `rdg_telemetry` | 14 | 6 | metrics 活;**logs+traces 双停 3.4~3.5h** |
| 基础设施(OO 内部) | 各 org | 6 | 6 | `trace_time_index_*` = OO 自身 trace 索引,不属任何业务属主 |

---

## 2. org × 流清单(63 条,last_ts 为北京时,距今按 T0)

### 2.1 `cc_telemetry`(12)

| stream | type | MB | doc_num | 5min写 | last_ts | 距今 | 判读 |
|---|---|---|---|---|---|---|---|
| claude_code_active_time_total | metrics | 50.3 | 69,174 | 103 | 23:14:18 | 2s | 活写 |
| claude_code_code_edit_tool_decision | metrics | 138.1 | 176,642 | 265 | 23:14:18 | 2s | 活写 |
| claude_code_commit_count | metrics | 18.6 | 26,579 | 30 | 23:14:18 | 2s | 活写 |
| claude_code_cost_usage | metrics | 478.8 | 577,584 | 854 | 23:14:18 | 2s | 活写 |
| claude_code_lines_of_code_count | metrics | 111.5 | 150,628 | 210 | 23:14:18 | 2s | 活写 |
| claude_code_session_count | metrics | 20.6 | 28,626 | 44 | 23:14:18 | 2s | 活写 |
| claude_code_token_usage | metrics | 1,944.9 | 2,311,104 | 3,416 | 23:14:18 | 2s | 活写(最大流) |
| default | logs | 122.5 | 109,958 | 128 | 23:14:12 | 8s | 活写(CC 的 OTEL logs 面) |
| eve_ops_tools | logs | 1.75 | 7,652 | 158 | 23:14:18 | 2s | 活写(eve) |
| eve_traces | traces | 0.10 | 9 | 397 | 23:14:18 | 2s | 活写(eve) |
| probe_ccorg_metric | metrics | 0.0003 | 1 | 0 | 12-05 17:43 | 3.2d | 静默(探针残留) |
| trace_time_index_eve_traces | metadata | 0.0006 | 4 | 124 | 23:14:10 | 10s | 活写(OO 内部) |

### 2.2 `llm_telemetry`(1)

| stream | type | MB | doc_num | 5min写 | last_ts | 距今 | 判读 |
|---|---|---|---|---|---|---|---|
| llm_gateway_request | logs | 13.6 | 30,226 | 164 | 23:14:17 | 3s | 活写(overcast 网关) |

### 2.3 `gh_mcp`(26)

活写(15):`mcp_request_duration` 族(→bucket 625MB/1,145,296 · count/sum/min/max · exemplars)、`mcp_requests`(+exemplars)、`http_client_request_duration_*` 族、`default`@traces、`trace_time_index_default`。
静默(8):旧 `http_client_duration` 族 6 条(停在 12-05,3.1~3.2d)+ `default`@logs(9 doc,3.0d)+ `mcp_request_duration_exemplars`(低频,72.7min 属正常)。
空壳(3):`http_client_duration` / `http_client_request_duration` / `mcp_request_duration`(metrics 父名,**doc_num=0**,真数据只在 `_bucket/_count/_sum/...` 子流)。

### 2.4 `vuln_db_server`(4)

`default`@traces(7.44MB/9,108,12s 活写)· `trace_time_index_default`(1.12MB,活写)· `vuln_db_api_requests`(2.53MB/4,538,38s 活写)· `default`@logs(9 doc,3.2d 静默)。

### 2.5 `harness_call`(2)

`default`@traces(0.74MB/1,892,8s 活写)· `trace_time_index_default`(活写)。**无 logs/metrics 面**(仅 span 面)。

### 2.6 `pve_mcp`(4)

`default`@logs(422.9MB/1,080,949,**1210 条/5min** 活写)· `pve_mcp_admin_requests`(metrics,活写)· `default`@traces + `trace_time_index_default`(**停 12-07 22:20,24.9h**)。

### 2.7 `rdg_telemetry`(14)

活写(6):`mcp_tools_calls`、`mcp_tools_duration_ms_{bucket,count,sum,min,max}`(均 13s 内)。
静默(7):**`default`@logs(54.3MB/52,781,停 19:47,3.4h)**、**`default`@traces(停 19:42,3.5h)**、`trace_time_index_default`(同停),加 4 条探针残留(`probe_calls`/`probe2_flush_calls`/`probe3_ticker_calls`/`rdg_probe`,24.6h~2.4d)。
空壳(1):`mcp_tools_duration_ms`(父名,0 doc)。

---

## 3. 接入面(谁把数据推上来)

### 3.1 CC(Claude Code)
- **形态:CC 自带 OTLP exporter 直推**(非 hook、非 sidecar、无常驻进程)。
- 配置位置 = **harness-plugins 插件**:`~/.claude/plugins/cache/harness-plugins/config/<ver>/.claude-plugin/plugin.json` 的 env 块:
  `CLAUDE_CODE_ENABLE_TELEMETRY=1` · `OTEL_METRICS_EXPORTER=otlp` · `OTEL_LOGS_EXPORTER=otlp` · `OTEL_EXPORTER_OTLP_ENDPOINT=http://lan-linux:5080/api/cc_telemetry` · `OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf` · `OTEL_METRICS_TEMPORALITY_PREFERENCE=cumulative` · **`OTEL_LOG_ASSISTANT_RESPONSES=1`** · **`OTEL_LOG_TOOL_DETAILS=1`** · **`OTEL_LOG_USER_PROMPTS=1`**。
- `~/.claude/settings.json` **不含任何 `OTEL_*` 键**(只有 `DISABLE_TELEMETRY=1` / `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` 与 OO 相关 env);hooks 只有 `SessionStart → herdr-agent-state.sh`(不推遥测)。`statusLine` 走 `harness_call` org(与 `claude_code_*` 无关)。
- **风险**:`OTEL_LOG_USER_PROMPTS=1` + `OTEL_LOG_TOOL_DETAILS=1` 会把**提示词原文与工具输出**送 OO(`default` logs 面),凭据形字符串会随之落库 ⇒ 事故放大器;建议至少 logs 面置 0,metrics 保留(成本/用量靠 metrics)。

### 3.2 eve(ccoe 主 agent)
- traces:`app/agent/instrumentation/openobserve.ts:29` 写死 `OTLP_TRACES_URL = http://100.64.0.4:5080/api/cc_telemetry/v1/traces`;app 内**无 MeterProvider**(不产 metrics)。
- logs:`eve_ops_tools` 面由 eve 工具面写入。
- MCP 查询面:`app/agent/connections/openobserve-mcp.ts` → `http://100.64.0.4:5080/api/cc_telemetry/mcp`。
- 取数工具:`otel_query`(七 org 枚举,**必带 streamType**:不传一律当 logs,metrics/traces 流会 400 20002);`openobserve-mcp StreamList`(org 固定 cc_telemetry)。

### 3.3 各服务属主
| 服务 | org | 接入形态 |
|---|---|---|
| overcast(LLM 网关) | `llm_telemetry` | 网关侧 exporter → `llm_gateway_request` |
| gh-mcp | `gh_mcp` | 服务自带 OTel → metrics 为主 + traces |
| vuln-db-server | `vuln_db_server` | traces + 业务 metrics |
| pve-mcp | `pve_mcp` | logs 体量最大 + 管理面 metrics |
| rdg-mcp | `rdg_telemetry` | metrics 活、logs/traces 已停(见 §5) |
| harness 工具 / herdr-mcp | `harness_call` | **仅 span 面** |

---

## 4. 取数纪律(踩过的坑,照此取)

1. **清单只认无 type 过滤的 `GET /api/<org>/streams`**:带 `?type=logs` 只回该类型子集(cc_telemetry 12→2,会漏 55/63 条)。
2. **活性只认 `POST /api/<org>/_search`** + body 时间窗(`GET` 回 405;缺时间窗回 400 `invalid time range`),**`type` 必须与该流真实 stream_type 对齐**(否则 20002)。
3. **StreamList 的 `stats.doc_time_max` 会滞后**(活写流上实测最多 ~29min,diff 全为负且方向一致)⇒ 只当体量参考,不当活性依据;活性看 `_search` 的 last_ts + 近 5min 写入条数。
4. **metrics 父名壳**(`xxx_duration` / `xxx_request_duration`)通常 doc_num=0,真数据在 `_bucket/_count/_sum/_min/_max/_exemplars` 子流 ⇒ 台账里标「壳(0 doc)」,不判死流。
5. **`default` 是通用流名**:7 个 org 里 6 个有 `default`,台账/查询一律用 `org+stream+type` 三元组做键,不许裸名跨 org 混。
6. **单一数据面不作数**:只看 traces 会得出「CC 没用过 cc_telemetry」的错结论(它写在 metrics+logs 面);只看 StreamList 会把活写流判成静默。

---

## 5. 已知异常与待处置(截至 2026-12-08 23:14)

| # | 现象 | 判读 | 处置 |
|---|---|---|---|
| 1 | `rdg_telemetry` 的 logs+traces 双停 3.4~3.5h,metrics 照写 | **exporter 半死**(指标管线健在、日志/链路管线挂) | 派单核查 rdg 侧 collector/exporter 状态(待批) |
| 2 | `pve_mcp` traces 族停 24.9h,logs 1210 条/5min 照写 | tracer 未初始化/采样置零,非整体故障 | 待批后核查 |
| 3 | 19 条静默流(5 条 probe 残留 + gh_mcp 旧 duration 族 6 条 + 各 org `default` 空流) | 历史残留,非故障 | 归档/清流属写面,待批 |
| 4 | 4 条空壳流(metrics 父名) | 服务端结构事实 | 台账标「壳」,不清 |
| 5 | `OTEL_LOG_USER_PROMPTS=1` / `OTEL_LOG_TOOL_DETAILS=1` | 提示词原文与工具输出进 OO = 凭据形字符串落库风险 | 建议置 0(至少 logs 面),待批 |
| 6 | `cc_telemetry` 双属主(CC + eve) | 主 agent 已改 eve-ccoe,org 名仍是 CC 时代名 | **分立方案六步已批**(建 `eve_telemetry` / ingest 切面 / MCP URL 切 / 枚举加 eve 留 cc / 双验收含 CC 无断流 / 清 `probe_ccorg_metric`),待与重划批同窗执行 |

---

## 6. 变更纪律

- **org / 流增删照本表动**:新 org 先入表(§1)再接线;删流/建 org 属写面,须人批。
- 每次变更后更新 §5 与对应行的「距今/判读」,并刷新取数 T0。
- 与本笔记联动:`herdr-ccoe/tracking/tracking-fleet-drift.md`(服务/资产漂移)、`fleet-status` skill §2(读数跳变先查抖动)。

## 7. MCP 组织面(与遥测管道分开记 —— owner 点名不许混)

> 本节记的是「**MCP 组织/聚合面**」:它们决定 agent 侧能看见哪些工具、上游凭据放哪。
> 与 §1~§3 的「**遥测 ingest 面**」(OTLP → OO org)是两回事:**同一个地址/同一台机上可以既有 MCP 面又有遥测面,但不是同一根管道。**

| 网关 | 位 | 端口面 | 定位 | 与遥测的关系 |
|---|---|---|---|---|
| **agentgateway** | lan-linux2(100.64.0.5) | `15021` health/ready · `15020` metrics(`agentgateway_*`)· **`9100` MCP 联邦端点**(mcp.port,GET 回 406 需 `text/event-stream`)· `127.0.0.1:15000`(+`[::1]`)envoy 形 admin(仅 loopback) | **MCP 联邦**:把多个 MCP server 组织成单一端点,给 agent 侧一个入口 | **不是遥测管道**。它自己的 `agentgateway_*` 指标走 `:15020` 的 prometheus 抓取面,**不在七 org 的 OTLP 流里**;台账 §2 查不到它们属正常 |
| **context-gateway** | lan-linux(100.64.0.4) | `3900`(MCP Streamable HTTP;验活 GET `/` 回 406) | **上下文/MCP 聚合**:52 工具,三上游 gh / brainmd / gist;客户端侧零认证,**上游凭据在网关侧 `.env`** | **不是遥测管道**。它提供的是「工具面」(含 brainmd 知识库写读、gist 写删),与 OTLP ingest 无关 |

### 7.1 归因纪律(这次差点混掉的地方)

- **「CC 的遥测管道」与「CC 的 MCP 消费面」是两条独立链路**:遥测 = harness-plugins 插件 env 里的 `OTEL_*` → `http://lan-linux:5080/api/cc_telemetry`(见 §3.1);MCP 消费 = 客户端连哪个 MCP 网关(agentgateway 联邦端点 / context-gateway 聚合面)。**不能用「装了 MCP 网关」去解释「为什么有 claude_code_* metrics」**,反之也不行。
- 台账归因顺序固定为三步:①先看**流在哪个 org**(定属主)→ ②再看**谁在推**(进程/exporter/插件 env)→ ③最后才看**它消费什么**(MCP 网关/HTTP/文件)。跳过②直接用③解释,就会把 MCP 组织面当成遥测管道。
- **待核项(未验,别当结论)**:context-gateway 是否为 CC 侧 MCP 消费的实际组织面(harness 插件是否配了它)—— 本轮只查了遥测面,没查 MCP 面;要定这条得另查插件/客户端配置里的 MCP server 清单。

### 7.2 两面的凭据边界

| 面 | 凭据位置 | 纪律 |
|---|---|---|
| 遥测 ingest | OO root / ingest header(部署面 env:`OO_ROOT_EMAIL` / `OO_ROOT_PASSWORD` / `OO_INGEST_HEADERS`) | 任何面只能引用变量,**禁止 `ps -E` / `ps eww` / `/proc/<pid>/environ` 整行输出**;取 env 只报键名 + 长度 |
| MCP 网关 | context-gateway 侧 `.env`(`GH_MCP_BEARER_TOKEN` / `GIST_API_KEY`,明文 0600,待收金库)`;agentgateway 侧同形 | 客户端侧零认证,攻击面 = 尾网内任一进程(已按「尾网可信但服务最小暴露」基线接受) |
