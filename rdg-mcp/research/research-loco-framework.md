---
name: research-loco-framework
description: 库/框架参考：Loco（loco-rs，Rust on Rails）——rdg-mcp 框架底座裁定的依据：Hooks/AppContext/路由/Axum 0.8 内核/llms.txt 文档面
project: rdg-mcp
status: done
tags: [research, loco, rust, axum, framework, rails]
---

# 库/框架参考：Loco（rdg-mcp 框架底座）

> 源：github.com/loco-rs/loco（Rust on Rails，一人框架）+ loco.rs
> 官网文档（llms.txt / skills/ 结构）。研究日期：2026-12-05。
> 用户裁定：**rdg-mcp 按 khoj 的形态，用 Loco 做一站式**——
> 一个常驻进程同时挂 Web / API / MCP 三张路由面。

## 是什么

Rails 约定式全栈 Rust 框架，内核 **Axum 0.8**（文档明说「Loco 是
在 Axum 上预接好决策，不是替代」）。SeaORM 数据层、YAML 配置
（模板渲染 + 环境分档）、background worker（Redis/PG/SQLite 三
队列后端）、scheduler（cron + 英语式调度）、mailers、Storage API
（本地/S3/Azure/GCS）、cache（Redis/内存/DB）、JWT/API Key/OAuth2
认证、Tera 视图、SPA 静态服务（embedded_assets 进二进制）。

**对 rdg-mcp 的一句话价值**：五层里「常驻服务骨架」整层免自建——
配置/DB/worker/scheduler/storage/auth/路由/middleware 全是现成的，
我们只写业务（下载/提取/检索/阅读四芯）。

## 核心抽象（rdg-mcp 怎么用）

- **Hooks trait**（app.rs）：boot / routes / connect_workers /
  register_tasks / initializers / seed——应用生命周期即约定点
- **AppContext**：所有 handler 共享的依赖注入容器（db、queue、
  storage、cache 可经 SharedStore 扩展）——rdg-mcp 的
  嵌入引擎/zvec store/servo 客户端作为自定义状态挂进 ctx
- **路由**：AppRoutes::with_default_routes().add_route(...) +
  prefix/nest_routes；**中间件 LIFO**（app_routes.rs 有成文注释）
  ——monitoring（/api/_health）默认带
- **worker**：DownloadWorker 式 BackgroundWorker trait，
  perform_later 入队（Queue 后端可换），**下载/索引长任务全走这**，
  正好消化 CPU-only 慢嵌入（后台队列 + 进度可查）
- **scheduler**：RSS 拉取/定时重扫的现成载体（替代 know-mcp 的
  schedule 手搓）
- **Storage API**：S3 driver 连 rustfs（endpoint override）——
  但 rdg-mcp 文档本体存储是否走 Loco Storage 还是直用 aws-sdk-s3
  待裁定（Loco Storage 封装了 S3/Azure/GCS 三云，接口偏通用上传，
  可能不如直 SDK 面全）
- **CLI/task**：cargo loco task 形态的一等公民任务（索引重建等
  运维任务载体）

## MCP 怎么挂（关键问题）

Loco 本身无 MCP 集成（搜索确认无官方 MCP 模块），但 Axum 0.8 内核
给出两条现成路：

1. **rmcp StreamableHttpService nest 进 Router**（servo-fetch 同款）：
   Loco AppRoutes::to_router 产出 AXRouter，MCP 作为
   nest_service("/mcp", StreamableHttpService) 挂上——与普通
   controller 路由共存，共享 middleware（认证可复用 Loco 的
   JWT/API Key！）与 AppContext（经 Router state 拿 ctx）
2. tower-mcp（awesome-axum 在册的 axum 0.8 原生 MCP 实现）——
   备选

**推荐路 1**：servo-fetch 的 mcp.rs 58 行启动器已验证该模式；
Loco 提供 state 注入与认证中间件，MCP 面自动获得 Bearer 保护。

## llms.txt 与 skills/（文档面先例）

loco.rs 文档站本身就是「llms.txt 式镜像」的最佳实例（用户明确把
这类镜像列为 rdg-mcp 资料形态）：

- /llms.txt：全站导航索引（Tutorials/How-to/Reference/Explanation
  四层 Diátaxis 结构），每行标题 + 一句话 + URL
- **skills/loco/**（SKILL.md + doctrine.md + api-index.md）：
  面向 coding agent 的第二文档面——SKILL.md 做路由器（哪个任务读
  哪个文件）、doctrine 讲惯用法、api-index 是 rustdoc 生成的全符号
  索引。**rdg-mcp 自己的文档面 + 入库网页镜像的生成形态都可以
  参照这个结构**

## 工程面参考

- 生成器哲学（batteries included）：cargo loco generate
  model/controller/worker——rdg-mcp 的脚手架体验来源
- cargo loco doctor：启动前诊断（DB/queue/依赖连通性）——
  rdg-mcp 的 health-check 先例
- boot_test 请求级测试基建 + per-test DB 清理（Drop）
- AGENTS.md：snipdoc 文档注入、多语言 README 机器同步
- 版本与活跃度：crates.io loco-rs、README 案例多、文档站成熟；
  axum 0.8 + edition 2024

## 风险与对价（裁定要诚实记录）

- 框架耦合：SeaORM/Redis 等 Rails 式栈进来（rdg-mcp 数据面
  未必全用：元数据表用 SeaORM 合理，向量检索仍走 zvec/lancedb
  独立面，两数据源并存）
- 单二进制体积与编译时间上升；LLM 栈（loco 本身不含 AI 面，干净）
- know-mcp 血统的 daemon/admin-socket/WMI 三件套**不再需要**
  ——Loco 自身就是常驻服务（这正是选它的根本原因：手搓 daemon
  层整层删掉）

## 对 rdg-mcp 的映射结论

fork know-mcp 的裁定（PRD v2 ③）**被本裁定修订**：不再 fork
know-mcp workspace，而是 `loco new` 起步，know-mcp 的
chunker/embed/zvec_store/reader 血统作为 **lib crate 引入**
（从 know-core 抽取无 daemon 依赖的检索内核），Loco 承载
应用骨架。详见 [[prd-rdg-mcp-positioning]] v3。
