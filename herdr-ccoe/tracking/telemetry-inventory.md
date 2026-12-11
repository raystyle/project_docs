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
| **CC(Claude Code 会话)** | `cc_telemetry`(共用) | 9 | 9 | 7 条 `claude_code_*` metrics(≈2.76GB)+ `default` logs(122MB/109,958 行)| |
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

> **已更新(2026-12-09)**:下表「判读」= T0=2026-12-08T15:14:20Z 的快照,已被 §2.1.1 更新(CC 遥测腿 stale、eve 两腿已迁出)。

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
| probe_ccorg_metric | metrics | 0.0003 | 1 | 0 | 12-05 17:43(= `09:43:01.703Z` UTC) | 3.2d | 静默(探针残留) |
| trace_time_index_eve_traces | metadata | 0.0006 | 4 | 124 | 23:14:10 | 10s | 活写(OO 内部) |

#### 2.1.1 更新快照(2026-12-09 取数;锚逐条用 OO `_timestamp`)

- **CC 遥测腿 stale since `2026-12-08T15:49:45.093Z`**:7 条 `claude_code_*` metrics 的末条 `_timestamp` **全部同一微秒 `1796744985093000`**(= `2026-12-08T15:49:45.093Z`;同微秒 = 该批为一次批量 flush,见 [[decision-0028]] §14-1);同腿 `default`@logs 末条 `2026-12-08T15:47:59.407Z`(早于 metrics 末条 **105.686s**)。
- **eve 两腿已迁 `eve_telemetry`**:新 org 首条 `2026-12-08T16:26:33.648Z` / `2026-12-08T16:26:40.502Z`(traces / logs,序同 [[decision-0028]] §2 的 R4/R6);旧腿末条 `eve_traces`@traces `2026-12-08T15:49:50.789Z`、`eve_ops_tools`@logs `2026-12-08T15:49:51.378Z`。⇒ §2.1 表里 `eve_ops_tools` / `eve_traces` 两行 = **迁移前的历史流**,不再代表 eve 当前写入面。
- **窗口巡检(2026-12-10 watchman 轮;本层新取数 T0 = `2026-12-10T04:08:24Z`,窗 `03:53:24Z`→`04:08:24Z`,上窗 `03:38`→`03:53` 同形)**:`cc_telemetry` org 内 **13 条流窗口内全部 0 行 / 0 error / 0 warn** ⇒ 状态记 **`degraded`/`unknown`**,**不得记绿**(空 ≠ 干净;两窗同为 0 ⇒ **非新发**)。逐腿事实:
  - **CC 4 条 metrics 腿**(`claude_code_token_usage` / `claude_code_cost_usage` / `claude_code_session_count` / `claude_code_active_time_total`)末条 **`2026-12-09T18:44:27.865Z`**,静默约 **9h24m**;该族为 **CUMULATIVE 定时导出** ⇒ 静默 = **producer 侧停**,不能用「夜间无会话」解释。恢复后唯一生产者 = session `243a4b3f…`(`windows` / `glm-5.3[1m]`),`12-09T02:49`→`18:44` 共 **32,988 点**。
  - **P2「4/7 腿到账」**:`claude_code_code_edit_tool_decision` / `claude_code_commit_count` / `claude_code_lines_of_code_count` 三腿末条仍 **`2026-12-08T15:49:45.093Z`**(与轮换断点逐微秒相同,见 [[decision-0028]] R3),同批另 4 腿已跑到 `12-09T18:44`。恢复期该会话零 Edit/commit 动作 ⇒「无此类事件」与「仍未验证到账」**两解不可区分** ⇒ 记「**4/7 腿到账、3 腿不可判**」,**不得写已恢复**。
  - **`default`@logs** 末条 **`2026-12-09T08:15:06.332Z`**(静默 **19h53m**),且早于 metrics 停 **10h29m**;12-08 那次断流 logs 与 metrics 仅差 **105.686s**(本条首段;[[decision-0028]] §14-1),本次形状不同 ⇒ 只能判「窗口内无事件」或「logs 通道单独失效」,**不可区分**,随 P1 一并定级。
  - **org 级 ingest 轴不可判**:`cc_telemetry/eve_probe`@logs 锚距今 **27h44m**(末条 `2026-12-09T00:23:34.569Z`)、`cc_telemetry/probe_ccorg_metric`@metrics 末条 **`2026-12-05T09:43:01.703Z(UTC)/ 17:43:01.703+08:00`**(`_timestamp=1796463781703582`;`staleMin 6901`;距本窗约 **4.8 天**)⇒ 本轮 **`org_ingest = unknown`**(非绿;[[decision-0028]] §9)。
    - **时区标注订正(2026-12-10,两独立来源实测)**:原记 `probe_ccorg_metric` 末条 `2026-12-05T17:43:01.703Z` —— 实测该流末条 `_timestamp=1796463781703582` = **`2026-12-05T09:43:01.703Z`(UTC)**,毫秒位完全一致 ⇒ **同一时刻**;即 `17:43…Z` 是 CST(+08) 值被误加 `Z` 后缀,**原记 `17:43:01.703Z` 为时区标注错误,已订正**(非数据错误)。订正形 = `2026-12-05T09:43:01.703Z(UTC)/ 17:43:01.703+08:00`;全仓同类 `17:43:01.703Z` 写法一并订正(本轮实见处:§2.1 表 `probe_ccorg_metric` 行北京时 `17:43`,已加注 UTC 等值)。
  - **观测盲区**:eve 两腿已迁 `eve_telemetry`,而本巡检连接的 org 固定 `cc_telemetry` ⇒ **结构性看不到**;`eve_ops_tools`@logs / `eve_traces`@traces 在 `cc_telemetry` 内自 `12-08T15:49` 起零新样本属 **`expected_silent`**(迁移所致,非故障)。取数活证见 §4-8。
- **历史错误面(近 7d,**迁移前**基线;非当前诊断依据,引用必须同写此标注)**:①`eve_traces` 3332 span = `ERROR 10 / UNSET 3321 / OK 1`,10 条 ERROR 全在 `2026-12-08T15:03–15:38Z`,类型 `ACTION_RESULT_FAILED`(`read_file` 路径不存在、`hc_send` 目标终端 `not_found`)与 `GenerationSteeredError`,**无连接/鉴权/超时/丢弃类**;②`eve_ops_tools` = `completed 8984 / failed 104 / interrupted 5 / 空 outcome 100`,失败率 **1.15%**(`interrupted` 按判例 `case-ledger:codeact/interrupt_is_not_failure` #78 **单列不混算**);③`default`@logs 近 7d **110,989 行**,非空 severity 仅 **14 行且全 INFO**,`match_all('error')` **44 行全部早于 12-09**。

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
- **结构事实(2026-12-09 更新):插件 env 段(endpoint/exporter)与 ambient headers 是两个不同真源** —— `~/.config/harness-plugins/otel.env` **只有 1 个键 `OTEL_EXPORTER_OTLP_HEADERS`**(无 endpoint、无 `OTEL_METRICS_EXPORTER`/`OTEL_LOGS_EXPORTER`);CC 的 endpoint/exporter 在 `plugins/config/.claude-plugin/plugin.json` 的 `env` 段 ⇒ 「改一处就全好了」不成立(见 [[decision-0028]] §1.1)。
- `~/.claude/settings.json` **不含任何 `OTEL_*` 键**(只有 `DISABLE_TELEMETRY=1` / `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` 与 OO 相关 env);hooks 只有 `SessionStart → herdr-agent-state.sh`(不推遥测)。`statusLine` 走 `harness_call` org(与 `claude_code_*` 无关)。
- **风险**:`OTEL_LOG_USER_PROMPTS=1` + `OTEL_LOG_TOOL_DETAILS=1` 会把**提示词原文与工具输出**送 OO(`default` logs 面),凭据形字符串会随之落库 ⇒ 事故放大器;建议至少 logs 面置 0,metrics 保留(成本/用量靠 metrics)。

### 3.2 eve(ccoe 主 agent)
- traces:`app/agent/instrumentation/openobserve.ts:29` 写死 `OTLP_TRACES_URL = http://100.64.0.4:5080/api/cc_telemetry/v1/traces`;app 内**无 MeterProvider**(不产 metrics)。**已更新(2026-12-09):本行为迁移前形态 —— eve 两腿现写 `eve_telemetry`(见 §2.1.1;锚同 [[decision-0028]] R6);此处代码行未核是否已改。**
- logs:`eve_ops_tools` 面由 eve 工具面写入。
- MCP 查询面:`app/agent/connections/openobserve-mcp.ts` → `http://100.64.0.4:5080/api/cc_telemetry/mcp`。
- 取数工具:`otel_query`(七 org 枚举,**必带 streamType**:不传一律当 logs,metrics/traces 流会 400 20002);`openobserve-mcp StreamList`(org 固定 cc_telemetry)。
- 巡检工具面(watchman):`patrol_window` / `run_script`;三修验证实况与**遗留缺陷(待改)**见 §4.1(该三项不改本节结论)。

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
7. **判活性禁 `WHERE _timestamp >= ...`**:该谓词被**静默忽略**(两个不同阈值同得 2345012 全量),字符串形报 20008 ⇒ **窗口只能由 `timeRangeSec` 承载**;取回 `max(_timestamp)` 后在客户端与阈值比(见 [[decision-0028]] §8)。
8. **本轮活证(2026-12-10 watchman 轮)**:带 `type=logs` 枚举 `cc_telemetry` 只回 **3 条**(漏流),无 type 过滤才见全 13 条 ⇒ 第 1 条再证;窗口只由 `start_time`/`end_time` 承载 ⇒ 第 7 条再证;活性只认 `_search` 的 `max(_timestamp)`,不认 `StreamList` 的 `doc_time_max` ⇒ 第 3 条再证(且本巡检连接的 org 固定 `cc_telemetry`,跨 org 判活本就不能用 StreamList,见 [[decision-0028]] §11)。

### 4.1 巡检工具面三修验证通过(watchman `patrol_window` / `run_script`;2026-12-10T04:43Z 一轮全绿)

> **收尾记录**:三轮修复于 `2026-12-10T04:43Z` 一轮验证全绿。本节只记实测面与遗留缺陷,**不改 §4 既有八条纪律**(第 1/3/7 条在此仅作再证)。

- **`patrol_window(15)`**:logs 三流(`default` / `eve_ops_tools` / `eve_probe`)**全部 `ok:true`**,`queryFailed:[]` 空;**判级字段由 schema 探测得出**(`default`→`status`,另两流→`severity`)⇒ 「判级字段 = `status` 全域适用」为**错**,须按流 schema 取;三流窗口内 `windowRows` / `errs` / `warns` 均**实测 0**(0 ≠ 干净,见 §5.1)。
- **metrics 8 条**:**8/8** 均带非 null `lastTs` + `staleMin`(修前 4 条 null);30d 回看窗修复生效。三锚零偏差:
  - `token_usage` / `cost_usage` / `session_count` / `active_time_total` = `2026-12-09T18:44:27.865Z`(`staleMin 599`);
  - `code_edit_tool_decision` / `commit_count` / `lines_of_code_count` = `2026-12-08T15:49:45.093Z`(`staleMin 2214`);
  - `probe_ccorg_metric` = `2026-12-05T09:43:01.703Z`(`staleMin 6901`)—— 与时区订正同锚(§2.1.1)。
  - ⇒ 三锚与 §2.1.1 逐微秒一致 ⇒ §5-8 / §5-9 的「4/7 腿到账、3 腿不可判」**未被工具面推翻**(工具面只证取数面通了,不证 producer 侧恢复)。
- **`run_script("agent-performance.ts", ["15"])`**:`ok:true / code:0`,stdout 四行为「工具错误面 0 组 / 时长面 0 服务 / 慢事件>30s 0 条」;`scripts/patrol/` 现存 1 个脚本 `agent-performance.ts`。cwd 派生路径修复生效(修前解析到 `/Users/scripts/patrol` 报 ENOENT)。
- **`eve_traces` 追踪面(一句)**:本轮 15min 窗 `GetLatestTraces` 回 `hits:[]`(`total:0`)⇒ **窗口空**;空只证「该窗无 span」,不证追踪链路健康(同 §5.1 判例,不作绿证)。
- **遗留工具面缺陷(待改)**:①`streamsTotal=13` 而明细只展开 11 条(logs 3 + metrics 8),`eve_traces` / `trace_time_index` 未展开且 summary 未注明 ⇒ 文案「13 流(logs 3/metrics 8)」自相矛盾;②logs 三流只给计数、**不给 `lastTs` / `staleMin`** ⇒ 「0 行」无法区分「无事件」与「通道停写」,需与 metrics 对齐;③`agent-performance.ts` stdout 未打印所查 org / 流 / 窗口起止 ⇒ 「0 组」不可区分「真无错误」与「读错面」。

---

## 5. 已知异常与待处置(截至 2026-12-08 23:14)

| # | 现象 | 判读 | 处置 |
|---|---|---|---|
| 1 | `rdg_telemetry` 的 logs+traces 双停 3.4~3.5h,metrics 照写 | **exporter 半死**(指标管线健在、日志/链路管线挂) | 派单核查 rdg 侧 collector/exporter 状态(待批) |
| 2 | `pve_mcp` traces 族停 24.9h,logs 1210 条/5min 照写 | tracer 未初始化/采样置零,非整体故障 | 待批后核查 |
| 3 | 19 条静默流(5 条 probe 残留 + gh_mcp 旧 duration 族 6 条 + 各 org `default` 空流) | 历史残留,非故障 | 归档/清流属写面,待批 |
| 4 | 4 条空壳流(metrics 父名) | 服务端结构事实 | 台账标「壳」,不清 |
| 5 | `OTEL_LOG_USER_PROMPTS=1` / `OTEL_LOG_TOOL_DETAILS=1` | 提示词原文与工具输出进 OO = 凭据形字符串落库风险 | 建议置 0(至少 logs 面),待批 |
| 6 | `cc_telemetry` 双属主(CC + eve) | 主 agent 已改 eve-ccoe,org 名仍是 CC 时代名 | **分立方案六步已批**(建 `eve_telemetry` / ingest 切面 / MCP URL 切 / 枚举加 eve 留 cc / 双验收含 CC 无断流 / 清 `probe_ccorg_metric`),待与重划批同窗执行;**2026-12-09 更新:`eve_telemetry` 已建,eve 两腿已迁入(见 §2.1.1)** |
| 7 | `cc_telemetry` 13 条流窗口内全 0 行 / 0 error / 0 warn(窗 `2026-12-10T03:53:24Z`→`04:08:24Z`,上窗同形) | **空,不是干净** ⇒ 记 `degraded`/`unknown`,不得记绿 | 按 §2.1.1 逐腿对锚;先补锚(§13-7 sentinel 未落地) |
| 8 | **CC 腿二次静默**(末条 `2026-12-09T18:44:27.865Z`):4 条 metrics 腿静默 ~9h24m;`default`@logs 末条 `12-09T08:15:06.332Z`(静默 19h53m,形状与 12-08 那次不同) | CUMULATIVE 定时导出静默 = **producer 侧停**;logs 面「窗口内无事件」与「logs 通道单独失效」不可区分 | 复验只认新样本到账;producer 侧重启/会话面归 operator/sysops,本面只记账 |
| 9 | **4/7 腿到账、3 腿不可判**(`code_edit_tool_decision` / `commit_count` / `lines_of_code_count` 仍 `2026-12-08T15:49:45.093Z`) | 恢复期会话零 Edit/commit ⇒ 两解不可区分;**不得写已恢复**;[[decision-0028]] §13-8 ③「CC 腿到账」未过 | 待出现 Edit/commit 型会话后复验 |
| 10 | **`org_ingest = unknown`**:锚 `eve_probe` 27h44m 过期、`probe_ccorg_metric` ≈4.8d 过期(末条 `2026-12-05T09:43:01.703Z` UTC) | 轴不可判,**非绿**;`probe_ccorg_metric` 未按 [[decision-0028]] §13-7 改造为 sentinel 心跳 | sentinel 改造属代码/凭据面,待批;落地前该轴只能记 `unknown` |

### 5.1 已证伪(勿再走这条死路;2026-12-09)

- **假设「org 级零摄入」→ 不成立**:`cc_telemetry/eve_probe`@logs 有 1 条 `_timestamp=2026-12-09T00:23:34.569Z` ⇒ 该 org 接受过写。**强度上限(引用时必须同写)**:`_timestamp` 是客户端事件时刻 ⇒ 只证「通道接受过写」,不证「写发生在那一刻」。
- **假设「凭据失效」→ 不成立**:org passcode 在 OTLP 面 `POST /api/cc_telemetry/v1/logs` 带**非法 body** → **400(认证已过)**(与 root Basic 同形;`Bearer`/`Basic(passcode)` 两形 401 = 认证被拒;假口令 401 作阴性对照;`observe streams` 200)。
- ⇒ **摄入面健康**;上述两个假设均不成立。判活请走 producer 腿末条(§2.1.1),不要拿 org 级计数当结论(依据见 [[decision-0028]] §3)。
- **假设「窗口内 0 行 = 干净」→ 不成立(2026-12-10)**:该窗 13 条流全 0 行、0 error、0 warn,而 CC 腿末条停在 `2026-12-09T18:44:27.865Z`、`default`@logs 停在 `12-09T08:15:06.332Z` ⇒ 「全 0」是**生产面/取数面静默**,不是健康;只能记 `degraded`/`unknown`(同 [[decision-0028]] §9「两轴分开,任一轴 unknown 不许判绿」)。
- **假设「org 级 ingest 可判」→ 本轮不成立**:判它要先有**未过期**的锚;`eve_probe` 距本窗 **27h44m**、`probe_ccorg_metric` **约 4.8 天** ⇒ 锚过期即 `unknown`。且本条的强度上限在过期锚上更弱:只证「某历史时刻通道接受过写」,不证此刻在写,**不得用来越权补绿**。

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
| MCP 网关 | context-gateway 侧 `.env`(`GH_MCP_BEARER_TOKEN` / `GIST_API_KEY`,明文 0600,待收金库);agentgateway 侧同形 | 客户端侧零认证,攻击面 = 尾网内任一进程(已按「尾网可信但服务最小暴露」基线接受) |

## 8. 关键度分级与遥测覆盖(定位升级:本笔记 = **运维命脉面台账**,不是清点文档)

**覆盖判据(可证形)**:「有」= 七 org 里存在该服务的对应流且**活写**(§2 有 last_ts);「无」= 七 org 里**找不到对应流**(可证,不代表该服务没有未接入的指标端点);「部分」= 有流但面不全或已停写。

### 8.1 P0(命脉:挂了影响全网或全 agent)

| 服务 | 位 | 遥测覆盖 | 依据/备注 |
|---|---|---|---|
| **headscale**(控制面) | tc-bj 62.234.186.128:443 | **无** | 七 org 零流;**且无 `/derp` 426 断言探针**(今日 7~10min 断网就是靠人报障才发现的) |
| **headscale-derp-stun** | tc-bj:3478/udp | **无** | 同上;单点 DERP 的 relay 健康无任何指标面 |
| **vault** | lan-linux2:18200 | **无** | 只有 audit 文件落盘,无指标/日志流进 OO |
| **openobserve**(本体) | lan-linux:5080 | **部分** | 它是台账载体本身;自身 health/**自监控指标未成流** ⇒ 盲区最深的一个(载体死了没人报) |
| **fleet-proxy@lan-linux** | lan-linux:80 | **无** | caddy admin `127.0.0.1:2019` 有本地指标面,**未接入 OO**;今天 2a 的域名面全靠人工 curl |
| **fleet-proxy@lan-linux2** | lan-linux2:80 | **无** | 同形(六个 tailnet 域名走它) |
| **overcast**(LLM 网关) | lan-linux:8317 | **有** | `llm_telemetry/llm_gateway_request` 活写(3s 内) |

### 8.2 P1(核心:挂了影响大半个域)

| 服务 | 位 | 遥测覆盖 | 依据/备注 |
|---|---|---|---|
| **gh-mcp** | lan-linux:8080 | **有** | `gh_mcp` 15 流活写 |
| **rdg-mcp** | lan-linux:8791 | **部分** | metrics 活;**logs+traces 双停 3.4~3.5h**(§5-1) |
| **pve-mcp** | lan-linux:8766 | **部分** | logs 1210 条/5min、admin metrics 活;**traces 停 24.9h**(§5-2) |
| **chdb**(http/mtls/native) | lan-linux:8123/8443/9440 | **无** | 无 CH 指标流;查询失败/慢只能到机器上看 |
| **rustfs-s3 / console** | lan-linux2:9000/9001 | **无** | 对象存储无指标流 |
| **brain**(brain-md) | lan-linux2:3000 | **无** | 知识库无指标流(它写的是文档,不是遥测) |
| **agentgateway** | lan-linux2:15021/15020/9100 | **部分** | `:15020` 有 `agentgateway_*` 指标面(§7),但**未入七 org**,需抓取/转发才能上表 |
| **context-gateway** | lan-linux:3900 | **无** | 无指标/日志流 |

### 8.3 P2(辅助)

opengist/gist、quake-mcp、gist-mcp、servo-mcp、ch-mcp、vuln-db、garage 系、sing-box 系、rustdesk 系、pikvm、pve-web、falco、dns/dnsmasq → 当前无专流(不阻工;但 falco 本身是告警面,建议列入下一批补覆盖)。

---

## 9. 遥测缺口清单(P0/P1 优先,按关键度排)

| 优先级 | 缺口 | 现状 | 补法方向(待立项) |
|---|---|---|---|
| **P0-1** | headscale `/derp` 健康断言(426 vs 502) | 完全无探针,今日断网全靠人报 | 巡检加一条 HTTP 断言探针(期望 426;今天是 502 + `/machine/map` 5xx);告警口径写进 fleet-status |
| **P0-2** | headscale / DERP 的 relay 与节点连接指标 | 无 | 服务侧 exposer → 新流(或 prom 抓取转 OTLP),至少要有 `relay connected / connGen / 在线节点数` |
| **P0-3** | openobserve 自监控 | 无自监控流(载体盲区) | OO 自身 `healthz` + 存储/查询指标入库(可用另一个轻网关或外部探针推,不能自己推自己就上主机探针) |
| **P0-4** | vault 健康 | 只有 audit 文件 | `sys/health`(seal 状态/standby) 与 `sys/metrics` 成流;seal 即全 agent 断凭据,必须报警 |
| **P0-5** | fleet-proxy ×2 | 无指标入库 | caddy admin `:2019/metrics` → 抓取转 OTLP;至少 upstream 健康与 5xx 计数(今天 rdg 502 就是这样漏的) |
| **P1-1** | rdg_telemetry logs/traces 停写 | 停 3.4~3.5h,metrics 健在 | 查 rdg 侧 collector/exporter(半死形态) |
| **P1-2** | pve_mcp traces 停写 | 停 24.9h,logs/metrics 活 | tracer 初始化/采样面核查 |
| **P1-3** | agentgateway 指标未入库 | `:15020` 有面未上表 | 抓取转发到新 org;MCP 网关挂了的发现手段目前只有探活 |
| **P1-4** | chdb 指标 | 无 | CH 自带 `system.metrics` / prometheus 端点 → 成流(慢查询/失败率最小集) |
| **P1-5** | rustfs / brain / context-gateway | 无 | 各自 `/health*` + 最小指标集;brain 至少请求数与错误率 |

---

## 10. agent 遥测健康流清单(每个 org 至少要有心跳/错误流)

| 属主/org | 心跳面 | 错误面 | 判定 |
|---|---|---|---|
| CC(`cc_telemetry`) | `claude_code_session_count` / `active_time_total` 活写 | `code_edit_tool_decision`(决策面,非错误) | **有**(无专职错误流;可接受) |
| eve(`cc_telemetry` → **已迁** `eve_telemetry`,见 §2.1.1) | `eve_traces` 活写 + `eve_ops_tools` | span status / 工具失败事件 | **有** |
| `llm_telemetry` | `llm_gateway_request` 活写 | 同流内看 error 字段 | **有** |
| `gh_mcp` | metrics 15 流活写 + traces | `mcp_requests` 可算错误率 | **有** |
| `vuln_db_server` | traces + `vuln_db_api_requests` | 同流 | **有** |
| `harness_call` | 仅 traces 面(8s 内) | span status | **部分**(无 logs/metrics,仅 span 心跳) |
| `pve_mcp` | logs/metrics 活 | traces 停了 | **部分** |
| `rdg_telemetry` | metrics 活 | logs/traces 停 ⇒ 错误面缺 | **部分** |

## 11. 索引行（本轮新增｜只指路，不重复正文结论）

> **口径**：本节是**索引**，不是台账正文：**索引行不重复正文结论** —— 结论、判据、阈值、分级一律以 `decisions/` 卡正文为真源，本节只记「哪张卡 / 卡里有哪些可机读锚」；新增卡**不引起本台账 §1~§10 正文变更**（正文未动）。

- **`decision-0030`**（`herdr-ccoe/decisions/decision-0030.md`）— evals 接入 RSI verdict。卡内**机器锚**（指路用，定性与层序见卡 §7/§8）：初始提交 `d6eb5ac`（2026-12-07 20:23:02 Initial commit from eve）树里**无 `evals/`**；**三处接线同源**（`package.json:7` 的 `#evals/*`、`package.json:13` 的 `eval` 脚本、`tsconfig.json:12` 的 include，三者 git blame 全命中 `^d6eb5ac`，与 `node_modules/eve/dist/src/setup/scaffold/create/project.js` 的生成器字符串同源）；**无删除史**（`git log --all` 带 pathspec `*evals*` 为空、`git ls-files` 过后 grep eval 为空、两份 `.gitignore` 均未忽略 evals）。
- **`decision-0029`**（`herdr-ccoe/decisions/decision-0029.md`）— 预算双轴：判读粒度（段 / 任务）与阈值承载面。结论与规格见卡正文，本行不复述。

## 12. 属主辨析:`cc_telemetry` 内 `org=default` 的 `claude_code_*` 腿 = CC Windows 机队,不是 darwin 上的 commander(2026-12-11 记账)

> **本节是防误判条,不改 §1~§11 任何结论**;口径来源 = commander 侧读数 + owner 本轮口径(debugman 巡检单),**本面未复跑**。

- **事实(记账形)**:`cc_telemetry` 内带 **`org=default`** 标签的 `claude_code_*` 遥测,属主是 **CC(Claude Code)Windows 机队**:resource 侧特征 `os_type=windows` / `arch=amd64` / `terminal=ghostty` / `service=claude-code`,体量量级 **2.4M token 点**。
- **另一套(不得混判)**:commander 跑在 **darwin arm64 · eve 1.10.0**(eve dev 主 agent);它与上面那条腿**是两套东西**,不是同一实例的两种视图。
- **巡检纪律(三条)**:
  1. 见到 `claude_code_*` 腿**不得**判成「commander 的会话遥测」,也**不得**拿它的 token / cost / session 数给 darwin 侧任何结论当证据(崩溃/OOM、会话长度、成本一律算)。
  2. 判属主**只看 resource 属性组 `os_type × arch × terminal`(加 `service`)**,**不看 org 名** —— org 名 `cc_telemetry` 是 CC 时代的历史命名(§5-6 已记双属主成因)。
  3. 要判 darwin 侧,只能取 eve 自己的腿(`eve_telemetry` 面 / `.eve/logs` dump);**取不到就记 `unknown`,不跳属主借数**(同 §5.1「空 ≠ 干净」同一条纪律)。
- **为何要单开一节**:同一 org 名 + 同一腿名前缀(`claude_code_*`)+ 同一仪表盘,但**两套实例的世界**;不点名属主就会把 Windows 机队的 2.4M token 点当成 commander 的会话体量,进而把 OOM 归因做反。
- **同族**:§5-6(`cc_telemetry` 双属主的历史成因)、§2.1.1(eve 两腿已迁 `eve_telemetry` ⇒ 本连接结构性看不到主 agent 面)、case-ledger #135(把本条列为反例 2)、#128(取数面取错)、#94(结构/名字推不出实际归属)。
- **配套落点**:OOM 判例 vault 面 = [[herdr-ccoe/reference/case-ledger]] #135;本台账只记属主辨析,**不复述判例正文**。
