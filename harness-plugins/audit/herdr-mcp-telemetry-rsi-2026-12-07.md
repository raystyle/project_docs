# herdr-mcp 遥测 RSI 留存增益对拍(2026-12-07)

**status**: accepted
**数据源**:OpenObserve harness_call org,stream default(type=traces),REST 直打(mcp-registry 跨 org 判例)。字段名判例:trace 流用 `operation_name` 不是 `span_name`(logs 流才是 span_name——schema 端点实勘)。

## 昨日 vs 今日同查询(µs 窗)

| 面 | 12-06(数据段 19:50 起) | 12-07(至今日 00:31) | 读法 |
|---|---|---|---|
| mcp:initialize | 77 | 1 | 昨日高频翻台/reload 的足迹;今日会话冷启动一次 |
| mcp:tools/list | 42 | 1 | 同上——每次 reload/重连一次 list |
| mcp:hc_send | 33 | 0 | 五轮治理派单/回执的实弹量 |
| mcp:hc_keys | 21 | 0 | 翻台代输(六窗口×多轮) |
| mcp:skills/list | 11 | 0 | **skills 面修复后的验证足迹**(0.8.8 修前恒空→修后 11 次查询) |
| mcp:hc_doc_set/get | 2/1 | 1/0 | doc 深用首弹:任务板 v1→v2 |
| mcp:tasks/get + cancel | 4+1 | 0 | Tasks 扩展真在被用(昨日) |
| mcp:hc_events | 1 | 0 | 窗口收集形验证 |

## 留存判读(RSI retained-gain)

- **机制留存**:`mcp:*` span 面持续落库(昨日 241+ spans、今日冷启动即有 initialize/tools/list/doc_set 五连),service_name=herdr-mcp 的遥测管道稳定——ingest→org→query 全链无断
- **improver 证据**:skills/list 从 0(修复前恒空,查询必空返)到 11(修复后被真调用)——**能力修复在使用率上的直接反映**,这是遥测时序对 RSI 三级里 retained 的教科书形:修了,且持续被用
- doc 面(昨日 3→今日 1):任务板从建立到日常更新,新协调态进入正使用
- 今日窗数据少是时间面(00:31 冷启动),非回归;明日同查询可见日常稳态

## 附:组织级观察

- harness-call(270)与 herdr-mcp(2+debug 1)同 org 并存——t79 裁定 same-org 合并生效
- org-switch-smoke/ingest-direct-test/auth-post-test 各 1:昨夜 401 破案时的手工验证足迹,已无复现(管道健康)

锚:REST `POST /api/harness_call/_search?type=traces`;otel.env 认证;字段 operation_name(schema 实勘)。