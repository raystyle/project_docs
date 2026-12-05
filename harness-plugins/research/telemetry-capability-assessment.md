---
project: harness-plugins
tags: [research, telemetry, assessment]
---
# CC 原生遥测分析能力评估(2026-12-05,2h 窗实测)

## 能力面(全生命周期遥测闭环后的实测)

**metrics 四族**:claude_code_{token_usage, cost_usage, session_count, active_time_total}——token/成本/会话/活跃时长的 counter 族,趋势分析面。

**logs 事件 12+ 类(2h 实测分布)**:hook_execution 65 / api_request 45 / tool_decision+tool_result 36 / plugin_loaded 36 / user_prompt 13 / mcp_server_connection 12 / assistant_response 10——事件全景:请求、工具、hook、插件、MCP、对话。

**分析能力矩阵**:
| 场景 | 查询 | 实测 |
|---|---|---|
| 对话历史检索 | str_match(prompt_text) 全文 | 19ms 命中(比 ctxs 1.5s+ 快两个量级) |
| 意图/命令审计 | tool_decision + TOOL_DETAILS(命令+入参) | 事件级带字段 |
| token/成本趋势 | api_request 聚合(input_tokens/cost_usd) | counter 族 |
| hook 健康 | hook_execution 起止对账 | 65/65 平衡 |
| MCP 健康 | mcp_server_connection | 12 连接 |
| 分面 | project/service_name 标签过滤 | 按仓/按 agent |

**边界**:traces 面走 REST(MCP type 缺口);TOOL_CONTENT/RAW_API_BODIES 关(红线)——工具输出内容与全对话史不在遥测。

## 程序化(mcp2cli 道,已建)

绑定 openobserve(org cc_telemetry),invoke --args-json 嵌套形,structuredContent.hits 提取;CI/cron/脚本零 MCP 会话。典型:RSI retained gain 量化(token 趋势)、loop AB 的 B 侧数字、错误率监控。判例入 tlm references/mcp2cli.md。
