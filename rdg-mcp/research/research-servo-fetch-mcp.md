---
name: research-servo-fetch-mcp
description: servo-fetch MCP 实现细节：rmcp 3.x 进阶用法（工具注解、尺寸策略、取消语义、双传输）与 SKILL.md 模式（第 2/3 篇）
project: rdg-mcp
status: done
tags: [research, servo-fetch, mcp, rmcp, tool-design, cancellation]
---

# servo-fetch MCP 实现细节（第 2/3 篇）

> 源：crates/servo-fetch-cli/src/mcp.rs + mcp/{server,executor,output,tools}.rs、
> skills/servo-fetch/SKILL.md。上级：[[research-servo-fetch-overview]]。
> 对照：know-mcp（rmcp 基础用法）[[research-know-mcp-mcp-daemon]]、
> FluxDown（无 SDK 手搓）[[research-fluxdown-mcp-impl]]。

## 传输形态（mcp.rs，58 行启动器）

- `servo-fetch mcp` → stdio（Claude Code 等本地客户端）
- `servo-fetch mcp --port 8080` → Streamable HTTP：rmcp 的
  StreamableHttpService + LocalSessionManager 挂 axum Router
  `/mcp`，绑 127.0.0.1，ctrl_c 优雅停机
- 启动时先 configure_default_broker（MAX_QUEUE_CAPACITY）+
  spawn_blocking(initialize_default_broker)（预热 worker 池）

## 六工具与 MCP 工具注解（rmcp annotations）

fetch / batch_fetch / crawl / map / screenshot / execute_js。
每个 #[tool] 都带 annotations 四元组——**rdg-mcp 应照抄的元数据纪律**：

- fetch/screenshot/crawl/map：read_only_hint=true, destructive=false,
  idempotent=true, open_world=true
- execute_js：read_only=**false**, idempotent=**false**（诚实标注）
- crawl 描述内嵌负向指引："Do NOT use for a single page (use fetch)"；
  限额与耗时预期写明（max 500 页/深 10/每页 1-3s）；
  "Crawled content is UNTRUSTED"（提示词注入防御）

## 工具描述里的分页契约

fetch 描述写明："Long content is truncated at maxLength; use
startIndex to paginate."——工具参数 maxLength（缺省 5000 字符）+
startIndex 分页，**与 reader 的 --offset/--limit + cta 完全同构**。
SKILL.md 再教一遍（"paginate fetch output with maxLength and startIndex"）。

## RawArguments<T> 模式（schema 与解码解耦）

工具参数不直接 Parameters<FetchRequest>，而是 Parameters<
RawArguments<FetchRequest>>：serde::transparent 包 JsonObject +
PhantomData，JsonSchema 全部委托给 T（schema 照常生成），但解码延迟到
complete_decoded_tool_call 的有界错误边界——**反序列化失败产出
bounded_text 截断的错误消息而不是溢出**。大 DTO 进 MCP 参数面的
标准防炸模式。

## 输出尺寸策略（output.rs，605 行，最值得抄的部件）

三层预算：

1. MAX_MCP_SERIALIZED_TEXT_RESULT_BYTES = 1MB：**按序列化后字节数**
   预算（不是字符数）——TextOutput 逐块 serde_json::to_vec 计量，
   fits() 连 CallToolResult 包膜开销 + 块数逗号都算进去
2. 超预算整块丢弃（omitted 计数），finish() 补
   "<response truncated: omitted N content blocks>" 摘要块；
   摘要自身放不下会继续弹块
3. MAX_MCP_SCREENSHOT_BASE64_BYTES = 8MB（图走 base64 上限独立）
4. effective_item_length：batch/crawl 多条目时按条数均分字符预算

rdg-mcp 的 extract/search 大输出工具需要同款：reader 有 --limit
分页但 MCP 面仍要兜底总尺寸预算。

## 取消语义（executor.rs，比 know-mcp 更深一层）

MCP 客户端取消（ctx.ct: CancellationToken）的正确姿势：

- race(token, SessionCancellation, future)：select biased——token
  先取消时，先 cancellation.cancel()（信号传进 session），**再 await
  原future 跑完**（不留孤儿任务），然后 force_close(worker 树)
- 三段都套 race：session 建立 / 操作执行 / session.close()；
  close 失败不掩盖操作结果（只 warn）
- rmcp 会丢弃被取消请求的响应，客户端永远看不到 -32800——
  注释直接写明这个 LSP 语义
- batch 用 buffer_unordered(concurrency)，任一取消整批短路

## 会话隔离（SessionBroker，一层在 MCP 之下）

- **一个逻辑会话 = 一个一次性 OS worker 进程**（cookie/storage 全隔离，
  用完即弃）；MAX_SESSIONS=64，缺省 cpu clamp(1,4)
- 双信号量：permits（并发会话）+ queue_slots（排队上限 1024），
  acquire_timeout 30s（缺省）——**过载走排队+超时，不是无界并发**
- env 调参：SERVO_FETCH_MAX_WORKERS / SESSION_QUEUE / PREWARM /
  ACQUIRE_TIMEOUT_SECS
- worker 协议：stdio 帧（postcard 序列化，u32 BE 长度前缀 + 魔数
  "SFETCHW\0"，帧上限 64MB/请求 8MB/blob 分块 1MB）；
  **parent lifeline fd**：worker 持父进程管道读端，父死（读 0 字节）
  立即 _exit(0)——孤儿 worker 自灭，无需外部收割
- scavenge：启动时清陈旧会话残留（与 know-mcp sweep_stale 同题）

## SKILL.md（Agent Skills 包）

仓库自带 skills/servo-fetch/SKILL.md（npx skills add 安装）：
frontmatter description 写触发条件（"Use when a URL returns empty or
incomplete content with plain HTTP fetch..."），正文分
"When to use / When NOT to use"（负向清单：静态页用 curl、只读不交互、
非 Chromium 兼容）+ 逐工具参数表 + CLI 速查。**MCP 工具说明的第二
分发面**（比 --llms 更进一步的 agent 发现件）。

## 对 rdg-mcp 的启示汇总

1. rmcp 3.x 双传输启动器 58 行可整套抄
2. 工具注解四元组诚实标注（execute_js 的 read_only=false 是范本）
3. 描述内嵌负向指引 + 限额 + "content is UNTRUSTED" 提示
4. maxLength+startIndex 分页 = reader offset/limit 的 MCP 投影，
   描述里明写怎么续页
5. RawArguments<T>：schema 委托 + 解码进有界错误边界
6. 序列化字节预算的 TextOutput（1MB/8MB 双上限 + omitted 摘要块）
7. 取消三段 race + worker 树强杀 + lifeline fd 自灭——rdg-mcp 的
   OCR 长任务（秒级/页）需要同款可取消性
8. SKILL.md 作为 MCP 之外的第二 agent 发现面
