---
name: journal-2026-12-05-poc1-loco-rmcp-bridge
description: PoC-1 战报：Loco × rmcp Streamable HTTP 桥接验证成功——PRD v3 最高风险点消除，六条验收全绿
project: rdg-mcp
status: done
tags: [journal, poc, loco, rmcp, mcp, bridge, verified]
---

# PoC-1 战报：Loco × rmcp 桥接（2026-12-05）

> 验证目标：[[prd-rdg-mcp-positioning]] v3 的最高风险点——
> 「Loco Router nest rmcp StreamableHttpService」是否可行。
> **结论：可行且简单，PRD v3 架构路线消除最大不确定性。**

## 验收结果（六条全绿）

| # | 标准 | 结果 |
| --- | --- | --- |
| 1 | 一个进程起服务 | ✅ `poc_loco_mcp-cli s`（Loco serve） |
| 2 | Web 页 | ✅ `/` 返回 Loco 欢迎页（fallback 中间件） |
| 3 | REST JSON | ✅ `/api/ping` → `{"app":"poc_loco_mcp","pong":true,...}` |
| 4 | MCP 握手 + 工具列表 | ✅ initialize → 2025-06-18 协议版回显；tools/list 列出 echo + get_status（schema 自动生成，中文 doc comment 进 description） |
| 5 | 工具读 AppContext | ✅ tools/call get_status → `db_connected: true, environment: "development"`——**DI 状态桥接成立** |
| 6 | 中间件共存不打崩 | ✅ request_id/powered_by/catch_panic 全中间件栈在，MCP 流量正常 |

## 桥接形态（核心代码事实）

- **挂载点：`Hooks::after_routes(router: AxumRouter, ctx: &AppContext)`**
  （loco-rs 1.4 官方扩展点，签名 `async fn ... -> Result<AxumRouter>`）
- 代码量：**~15 行**——`StreamableHttpService::new(make_service,
  LocalSessionManager, Config)` + `router.nest_service("/mcp", ...)`
- 生命周期坑与解法：**make_service 闭包要 'static，ctx 是 &借用**——
  先 `Arc::new(ctx.clone())` 再进闭包（AppContext 内部字段全 Arc，
  clone 便宜）
- MCP server 持 `AppContext` 整体，工具直接 `self.ctx.db.ping()`——
  SeaORM/queue/cache/config 全部可达

## 实测细节（判例）

1. **IPv6 绑定坑**：Loco 绑 `[::1]:5150`，`curl http://127.0.0.1:5150`
   连接拒绝——必须 `http://[::1]:5150`（Windows 环境特性，Docker
   Linux 部署应无此坑，但本地开发要记）
2. **Streamable HTTP 响应是 SSE 流**：响应 `Content-Type:
   text/event-stream`，JSON-RPC 回复在 `data:` 行内；Accept 头要带
   `application/json, text/event-stream`
3. **会话管理**：initialize 响应带 `mcp-session-id` 头，后续请求必须
   带同值——LocalSessionManager 是有会话语义（每会话一个 MCP server
   实例 = 每会话一个 AppContext clone，符合 DI 预期）
4. rmcp 3.12.1（Cargo.toml 写 3.11 解析到 3.12.1）features：
   server + transport-streamable-http-server + macros
   ——schemars 是 server feature 传递启用的（`pub use schemars` 有
   cfg 门），import 路径用 `rmcp::schemars`
5. rmcp 3.12 的 `schemars` 依赖是 **v1.0 线**（非 0.8）——
   与 loco 无依赖冲突（Loco 不用 schemars）
6. rmcp 自带 serverInfo.name 是 "rmcp" 硬编码（Implementation::
   from_build_env），后续要自定义名
7. 中文 doc comment 直接进 JSON schema description——UTF-8 无损

## 对 PRD v3 的回灌

- PoC 清单第 1 项（最高风险）**已消除**；剩余 4 项：
  zvec vs lancedb、CPU 嵌入吞吐、S3 checksum 坑、servo-fetch 引入
- Docker 热加载开发回路（用户裁定）成为 PoC-2 候选：
  本 PoC 验证了裸进程形态，容器形态（bind mount 源码 + 增量编译
  重启 / cargo-watch）待做
- 工具面从 2 个玩具工具起步扩到 PRD v3 草案的七组
- Loco `after_routes` 是后续所有三面扩展（REST v3 包膜/中间件
  定制/Web UI）的统一挂载点

## 工程记录

- 代码：poc/poc1-loco-mcp（git 提交随本战报）
- 编译流程遵守 CLAUDE.md 判例：先 cargo build 落依赖再写 .rs
- rumdl 报的 md 问题全在 loco 生成 skill 文档（豁免面）
