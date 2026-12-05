---
name: research-fluxdown-mcp-impl
description: FluxDown MCP 实现细节：无 SDK 手搓 JSON-RPC、12 工具面、工具描述写法、安全与测试模式（第 2/2 篇）
project: rdg-mcp
status: done
tags: [research, fluxdown, mcp, jsonrpc, tool-design, security]
---

# FluxDown MCP 实现细节（第 2/2 篇）

> 源：native/api/src/mcp.rs（832 行，含测试）。上级：[[research-fluxdown-overview]]。
> 与 know-mcp 的 rmcp 路线对照：[[research-know-mcp-mcp-daemon]]。

## 无 SDK 手搓路线

mcp.rs **不依赖任何 MCP SDK**（对比 know-mcp 用 rmcp 3.11 宏），
纯 serde_json 手写 JSON-RPC 2.0。全部分发逻辑：

- 方法面仅 4 个：initialize / ping / tools/list / tools/call
  （无 resources/prompts；无 notifications/initialized 响应——
  无 id 的通知直接回 202 空体）
- 传输：MCP Streamable HTTP 规范（2025-06-18）的**无状态子集**，
  单端点 POST /mcp；请求回 application/json 单条响应；不推 SSE、
  无 Mcp-Session-Id（每个请求自包含）
- initialize 回显客户端 protocolVersion（不识别回退 2025-06-18），
  capabilities 只声明 tools
- MCP 2025-06-18 起移除 JSON-RPC 批量：非单对象直接 -32600

**取舍判断**：工具少（12）、纯请求/响应、无会话时手搓比拖 SDK 轻；
要 stdio、resources、订阅、会话则上 rmcp 划算。rdg-mcp 若走
「reader 库内嵌 + stdio」应选 rmcp；若走「已有 HTTP 服务挂 /mcp 端点」
手搓子集完全够且零依赖。

## 工具面设计（12 工具，三层：任务/队列/RSS）

| 组 | 工具 |
| --- | --- |
| 任务 | download_add / download_list / download_get / download_pause / download_resume / download_pause_all / download_resume_all / download_remove |
| 队列 | queue_list |
| RSS | rss_list / rss_add / rss_remove |

**工具描述写法（LLM 优化，值得逐句抄）**：

- download_add：先讲清接受什么（HTTP/FTP/磁力/torrent URL），再讲
  「只有 url 必填，其余字段覆盖全局默认仅对本任务生效」，最后讲
  返回值怎么用（"Returns { taskId } — pass it to download_get,
  download_pause..."）——**把工具间数据流写进描述**
- download_list：结尾写 "Call this first to discover task IDs
  before using any per-task tool"——引导 agent 的调用顺序
- download_remove：deleteFiles 参数描述写明默认 false 与语义
  （"drops the task but keeps the data"）——危险参数默认安全
- 状态枚举进 schema（enum: all/pending/downloading/...）

## 参数面与 DTO 的关系（安全关键设计）

DownloadAddArgs 是 MCP 专属窄结构，**不直接反序列化管理 API 的
CreateTaskRequest**：MCP schema 未声明的字段（HTTP method/body、
站点凭据、torrent 字节、ignore_tls_errors）在 into_create_task()
里硬编码安全默认，且 `deny_unknown_fields` 拒绝未知字段——
注释明说「拒绝未知字段，而不是把整份建任务 DTO 反序列化后静默执行」。
**MCP 面是管理 API 的能力子集**，不是透传。

rss_add 例外：args 与 RssSourceDto 同为 camelCase 直接反序列化
（DTO 本身就窄），引擎归一默认值（间隔 0 → 30 分钟）。

## 结果包装

tool_result：结构化载荷 to_string_pretty 后放 content[0].text，
isError 标错误位。注释：「用文本内容（而非仅 structuredContent）
保证所有 MCP 客户端都能显示」——兼容性优先于规范新特性。
返回值最小确认形态：{ paused: taskId } / { removed: taskId,
deletedFiles } / { tasks, count }——动词过去分词 + 回显参数。

## 鉴权与暴露

- 复用管理 API 同一把 token（Bearer 或 X-FluxDown-Token），
  HTTP 层统一校验（401/403 不进 handle_mcp）
- 桌面默认关：Settings → API Service 显式开 MCP endpoint（自动
  生成 token）；服务器模式默认开
- MCP 与 aria2 JSON-RPC「同构不同皮」：都走 ApiHost，方法集各自
  独立派发，不共享

## 测试模式（无引擎测协议层）

FakeHost 实现 ApiHost trait（记录调用序列的内存假宿主），
直接测 handle_mcp 的 JSON-RPC 分发与工具逻辑——**协议层测试
不需要真引擎**，与 know-mcp 的 mocked endpoint 测 remote 同思想。
sample_task 手写全字段（DTO 无 builder 的代价，顺带可见 TaskDto
的完整字段面：BT 做种参数 12 个字段等）。

## 对 rdg-mcp 的直接启示

1. rdg-mcp 若做「reader 引擎 + HTTP MCP 端点」形态：手搓子集
   （~400 行）零 SDK 依赖是可行路线；rmcp 适合 stdio 形态
2. 工具描述三要素模板：接受什么 → 什么必填什么默认 → 返回值
   怎么用（含工具链衔接）；引导调用顺序的句子直接抄
3. MCP 参数面收窄 + deny_unknown_fields + 危险字段硬编码安全默认
   ——reader 的 figures/export 落盘类工具同理
4. 无状态子集（无会话无 SSE）对纯工具服务足够，规范 2026-07-28
   的无状态方向印证
5. ApiHost + 路径常量 + openapi.json 的「契约单一真源」三件套
   值得 rdg-mcp 在任何 HTTP 面上复用
