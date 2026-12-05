---
project: harness-plugins
tags: [research, telemetry, redaction]
---
# CC 遥测 REDACTED 溯源与补齐(2026-12-05,官方文档实锤)

## 结论:三闸门变量制脱敏(CC 端,默认全关 = 隐私红线)

| 变量 | 放行什么 | 默认 |
|---|---|---|
| OTEL_LOG_USER_PROMPTS | user prompt 文本(prompt_text 字段) | off(REDACTED) |
| OTEL_LOG_TOOL_DETAILS | Bash 命令/MCP server+tool 名/skill 名/工具入参;cost+token 计数器带真实 agent/skill/plugin 名 | off |
| OTEL_LOG_TOOL_CONTENT | 工具输出内容(tool.output span 事件;须 tracing 开) | off |
| OTEL_LOG_ASSISTANT_RESPONSES | assistant 响应文本(未设时回落 USER_PROMPTS 值) | off |
| OTEL_LOG_RAW_API_BODIES | 整 Anthropic API 请求/响应 JSON(含全部对话史;开它 = 默认前三全泄露) | off |
| CLAUDE_CODE_OTEL_CONTENT_MAX_LENGTH | 内容截断上限(默认 60KB UTF-16) | 61440 |

官方原文:Spans redact user prompt text, tool input details, and tool content by default. Set the three variables to include them.

## 落法(补齐)

用户 settings.json env 开闸:OTEL_LOG_USER_PROMPTS 已设=1(待重启验);TOOL_DETAILS/TOOL_CONTENT/RAW_API_BODIES 按隐私边界裁——建议只开前两(命令+入参可见够审计;工具输出量大;API 报文最敏感含全对话史)。

## 隐私边界判据

遥测进 OpenObserve(尾网,自家)——泄漏面可控;但 prompt/命令含敏感(密钥/私仓)风险仍在,RAW_API_BODIES 慎开。CC 端 REDACT 默认是好设计:边界显式开。
