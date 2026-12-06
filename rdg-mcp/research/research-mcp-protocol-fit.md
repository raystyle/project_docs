---
name: research-mcp-protocol-fit
description: MCP 协议全特性 × rdg-mcp 契合面清点（rmcp 3.12.1 实测面）
project: rdg-mcp
status: draft
tags: [research, mcp, rmcp, protocol, task]
---

# MCP 协议全特性 × rdg-mcp 契合面清点（2026-12-06）

> 触发：用户指出「我们实际上没有把 mcp 所有的协议和特性研究清楚，
> 到底什么和我们项目契合」。对 rmcp 3.12.1（我们锁定版）实源清点
> + 契合判定。

## MCP 协议特性全景（rmcp 3.12.1 ServerHandler 面）

| 特性 | 协议面 | rmcp 支持 | **rdg-mcp 契合度** | 判定 |
| --- | --- | --- | --- | --- |
| **Tools** | tools/call | ✅ 宏路由（已用） | 核心面 | 已用 |
| **Tasks（SEP-2663）** | tasks/get/update/cancel | ✅ TaskManager 完整 | **高**——长时采集/下载/入库全任务化 | 见下 |
| Progress 通知 | notifications/progress | ✅ send_progress | 中——工具内进度流（分块计数） | 可选增 |
| Resources | resources/list/read | ✅ 完整 | **高**——「读资料」面：`rdg://library` 每本书一个 resource；比 tool 返回大文本更对（客户端可订阅分页读） | 未用，建议接 |
| Resource 订阅 | subscribe/listen | ✅ | 低——资料库非实时流 | 后置 |
| Prompts | prompts/list/get | ✅ 宏路由 | 中——预设检索模板（如「论文检索：{query}」） | 后置 |
| Completions | completion/complete | ✅ | 低——参数自动补全 | 不做 |
| **Sampling（反向）** | sampling/createMessage | ✅ | **无**——服务端不该调 LLM（我们是工具服务非 agent） | 明确不做 |
| Elicitation | elicitation | ✅ | 低——CLI 式确认面 | 不做 |
| Skills | list/get_skill | ✅ 3.12 新 | 中——**操作手册分发**（怎么用这套检索库的 skill 文档） | 可选增 |
| Roots | roots/listen | ✅ | 无 | 不做 |
| 结构化输出 | Tool output schema | ✅（schemas） | 中——结构化命中而非文本块 | 后置 |

## 核心裁定建议：Tasks 扩展（SEP-2663）正中我们需求

**为什么契合**（vs 我们的 collect_jobs 自建）：

1. **协议原生**：客户端（Claude Code 等）自动获 task 句柄并轮询
   `tasks/get`——**不需要我们自己暴露 collect_status 工具**；
   状态机（working→completed/failed/cancelled + input_required）
   规范化，agent 拿到统一语义
2. **用户裁定对齐**：「很多长时任务都应该改为带状态的后台任务」
   ——TaskManager 就是干这个的官方面
3. **免轮询工具**：当前 collect_status 是我们自己造的轮询协议；
   Tasks 是 MCP 规范的轮询协议，客户端原生支持
4. TTL/取消/进度消息免费获得

**代价/边界**：
- 客户端须声明 tasks capability（不声明则返 task 句柄会被拒——
  rmcp reject_undeclared_task 判例）；老客户端回退 = 需双轨
- TaskManager 内存态：**重启丢任务状态**（我们 collect_jobs 表是
  持久态）——对采集任务，跨重启续查有价值

**融合方案（推荐）**：SQLite jobs 表（持久真源）+ TaskManager
（协议面）。spawn 时 job 行落库（既有 collect_jobs），task_id 写
进 job 行；tasks/get 读 TaskManager（运行态），进程重启后
tasks/get 404 → collect_status 工具兜底读表。长时工具返回
CreateTaskResult（客户端已声明 tasks 时）。

## 分阶段落地

1. **P1（本轮）**：collect_jobs 表已落（PoC-13/14）——保持；
   长时工具（zlib_ingest/download_and_ingest/collect_start）双轨：
   返回 job_id 文本（现状，兼容所有客户端）
2. **P2**：接 TaskManager——ServerHandler 三钩子（get_task/
   update_task/cancel_task）实现；工具在客户端声明 tasks 时返
   task 句柄（同 task_id），否则回落 job_id 文本
3. **P3（可选）**：Resources 面——`rdg://library/{id}` 读源文
   （阅读面原生化）；Skills 面——库使用手册

## 相关

- [[research-loco-framework]] 框架底座
- [[journal-2026-12-06-poc8-ocr]] PoC-13/14 战报（追记）
