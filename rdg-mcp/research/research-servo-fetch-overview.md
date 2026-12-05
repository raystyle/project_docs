---
name: research-servo-fetch-overview
description: servo-fetch 项目研究：内嵌 Servo 引擎的网页抓取提取工具的定位、workspace、性能与安全（第 1/3 篇）
project: rdg-mcp
status: done
tags: [research, servo-fetch, rust, browser, web-fetch]
---

# servo-fetch 研究总览（第 1/3 篇）

> 源：github.com/konippi/servo-fetch（v0.15.2，MIT OR Apache-2.0）。
> 研究日期：2026-12-05。对 rdg-mcp 的价值：**形态最同构的先例**——
> 「一个 Rust 引擎 → lib + CLI + MCP + HTTP API 四面」正是 rdg-mcp 要走的路
> （reader 引擎 → 同样四面）。本机 servo-fetch 插件即其 MCP 形态的消费实例。

## 定位

内嵌 Servo 浏览器引擎的自包含抓取器：JS 执行（SpiderMonkey）+ CSS 布局 +
软件渲染截图 + 内容提取（Markdown/JSON/HTML/text/无障碍树），
**无 Chromium 无 API key**。单二进制。

四个消费面（一次构建）：

- CLI（servo-fetch [URL...]、crawl/map 子命令、schema 提取、cookie jar）
- Rust 库（crates.io servo-fetch，async + blocking 双 API）
- Python SDK（PyO3）/ Node SDK（CLI 包装）
- MCP server（stdio 或 Streamable HTTP）+ HTTP API（serve 子命令）

## 与 rdg-mcp 的结构对照

| 维度 | servo-fetch | rdg-mcp（规划） |
| --- | --- | --- |
| 引擎 | Servo 内嵌（依赖巨型，首建数分钟） | reader_rs 库（anydoc/pdf-inspector 轻量） |
| CLI | servo-fetch-cli | reader/rr 已有 |
| MCP | rmcp，stdio+HTTP 双传输 | 待建 |
| HTTP | axum serve 子命令 | 可选 |
| 分发 | crates.io + pip + npm + Docker（cosign/SLSA） | 待定 |

**分层值得照抄**：servo-fetch-types crate 承载 DTO（FetchRequest 等），
CLI 的 MCP/rpc/serve 三面共享同一 DTO 与 tools 业务逻辑 crate
（cli/src/tools.rs 汇入 mcp/tools.rs 与 rpc）——三张皮一套芯。

## 性能与质量基线（README 实测表）

- Apple M3 Pro：静态小页 ~231ms / SPA 重页 ~331ms（Playwright 645/798ms）；
  峰值内存 51-64MB（Playwright 300-328MB）
- 提取质量：词级 F1 0.819 vs Readability 0.728；without[] 去噪 95.0% vs 78.6%
- benchmark 目录带方法学与逐 fixture 原始 JSON——**基准成文入库**的做法
  与 know-mcp 的「性能基线勿回退」同思想

## 安全面（SECURITY.md 摘要）

- 阻断全部私有/保留 IP 段（RFC 6890），页面与其资源都不例外（SSRF 防护）
- 拒绝 file: 等本地 scheme；URL 剥凭据
- 所有输出做终端转义注入消毒（CVE-2021-42574）——MCP 错误信息也不放过
  （tools.rs 测试直接验证错误消息不含 ESC/RTL override/null）
- NetworkPolicy::STRICT 默认（lib::init 可放宽）

## workspace 工程面

- 3 crate：servo-fetch（引擎壳）/ servo-fetch-types（DTO）/
  servo-fetch-cli（CLI+MCP+HTTP）；bindings 在 workspace 外（PyO3 maturin、
  node 包 CLI）
- rmcp 3.7（server + transport-io + transport-streamable-http-server + macros）
- clippy pedantic 全开；profile.release：opt-level "s" + fat LTO +
  panic=abort + strip（体积优先，与 FluxDown 的性能优先相反——按负载定）
- AGENTS.md 协作合同：#[non_exhaustive] 演进策略、Options builder 模式
  （pub(crate) 字段 + builder 加字段不破）、无 async_trait 用 RPITIT、
  wiremock set_body_raw 判例、GitHub Actions SHA 钉（2026-03 trivy-action
  供应链投毒事件后强制）
- nextest CI profile + e2e 重试；Servo 依赖构建 30-40 分钟要预约长命令

## 篇目导航

- [[research-servo-fetch-mcp]]：MCP 实现细节（rmcp 进阶用法）
- [[research-servo-fetch-embed]]：Rust 嵌入调用面（三层 API + worker 隔离）
