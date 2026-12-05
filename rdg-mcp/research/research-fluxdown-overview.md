---
name: research-fluxdown-overview
description: FluxDown 项目研究：Rust 多协议下载管理器的架构（engine/daemon/agent 分层、ApiHost 多 API 面）与工程实践（第 1/2 篇）
project: rdg-mcp
status: done
tags: [research, fluxdown, rust, architecture, mcp, downloader]
---

# FluxDown 研究总览（第 1/2 篇）

> 源：github.com/zerx-lab/FluxDown（AGPL-3.0，Rust 核心 + GPUI 桌面 +
> Kotlin/Swift 移动端 + React Web）。研究日期：2026-12-05。
> 对 rdg-mcp 的价值：**「Rust 应用挂 MCP 面」的同类先例**（第三个，
> 前两个是 know-mcp 的 rmcp 路线）；其 ApiHost 多 API 面架构是
> 「一份宿主契约喂 REST/JSON-RPC/MCP 三张皮」的成熟示范。

## 定位

多协议下载管理器（IDM 开源替代）：HTTP/FTP/BitTorrent/eD2K/HLS/DASH，
动态分段加速，浏览器扩展接管，RSS 自动化。Rust+Tokio 引擎，五端
（Windows/macOS/Linux/NAS/Android + iOS）。

## 架构分层（rdg-mcp 直接可借鉴的骨架）

```text
GPUI 桌面 / React Web ──WebSocket /rpc──> fluxdown-agent（UI 网关/桌面壳）
浏览器扩展 ──Native Messaging──> fluxdown_nmh ──> agent
CLI ──HTTP API──> agent ──鉴权 JSON-RPC──> fluxdownd（下载核心守护）
fluxdownd ──> fluxdown_engine（纯引擎，无 UI 无 FFI 依赖）
移动端 ──UniFFI──> fluxdown_mobile（嵌入式 agent/daemon 或远程 /rpc）
```

关键设计：

- **daemon 拥有下载**（引擎、数据库、队列、RSS、插件、webhook）；
  **agent 拥有集成**（UI 网关、云账号、浏览器捕获、托盘）——
  与 know-mcp 的「桥薄 daemon 重」同构，但分了两个守护进程
- **native/protocol：传输无关 DTO/method/event 唯一 wire 契约**
  （camelCase）；native/api 暴露 REST/aria2/MCP 三张 API 皮，
  **全部只依赖 ApiHost trait，不依赖引擎**——lib.rs 有内存宿主
  最小示例（doctest）
- 引擎经 EventSink/HostSelection 与宿主解耦；一个数据目录同时
  只允许一个引擎写（与 know-mcp daemon.lock 同题）
- CLI 双模式：默认连 HTTP API，`--local` 内嵌引擎（独立下载
  不需要服务在跑——**「库模式与守护模式同一 CLI」的先例**）

## API 面（同端口四协议）

| 端点 | 协议 | 受众 |
| --- | --- | --- |
| /api/v1/* + openapi.json | REST | 管理面 |
| /jsonrpc（HTTP/WS） | aria2 兼容 JSON-RPC | aria2 生态客户端 |
| /mcp | MCP Streamable HTTP 子集 | AI agent |
| /rpc（WS） | 自有 UI 协议 | GPUI/Web 网关 |

routes.rs 把全部路径做成**常量 + 辅助函数**，server 与 Rust 客户端
共用同一份防漂移（注释明说「如未来 MCP server」也用它）——
路径契约单一真源的手法，与 reader_rs 的 is_supported 同思想。

## 安全模型（auth.rs 六条，本地 HTTP 服务的范本）

1. 桌面仅监听 127.0.0.1（硬编码永不 0.0.0.0）；服务器模式才全网卡
2. 浏览器来源门禁：变更端点要自定义头触发 CORS 预检且不回 ACAO；
   /jsonrpc 与 /download* 服务端校验 Origin（只放行扩展源+同源，
   防 text/plain 简单请求与 WS 绕过预检）；回环监听时校验 Host
   防 DNS 重绑定；用户可显式放弃（local_server_cors_allow_all）
3. /jsonrpc 以「能否解析为合法 JSON-RPC」为准入（不校验 Content-Type，
   与真实 aria2 一致）
4. 可选 token（桌面），常量时间比较
5. 管理 API（/api/v1 与 /mcp）强制 token：Bearer 或 X-FluxDown-Token；
   headless 服务器 token 未设置前一律 403（首启向导完成前不开放）
6. 脚本接管入口下载弹确认框；aria2/管理 API 不弹（靠 2/4/5 条保护）

TokenCell：RwLock 包 Arc<str> 的热替换 token 持有者——headless
「首启设置密钥」「重新生成」不重启进程，全部读点共享同一份状态。

## 工程实践亮点

- MCP 端点桌面默认关（Settings 显式开+自动生成 token）、服务器默认开
- clippy 严苛面：unwrap_used/expect_used/todo/unimplemented/
  undocumented_unsafe_blocks/wildcard_imports 全 deny
- [patch.crates-io] 的 fork 治理：每条 fork 注释写全「上游状态 +
  本地补丁清单 + 上游合入后删除本条」；third_party 补丁副本有
  vendor-patches.py refresh 与 CI 漂移检查
- profile 决策成文：dev 下第三方 O1（macOS 链接器 16MB eh_frame 上限）、
  librqbit 单独 O3（BT 数据面 dev 提速 5 倍）、release fat LTO +
  strip、**不设 panic=abort**（engine 靠 catch_unwind 恢复 task panic）
- 多语言 README（en/zh-CN/ja）、i18n 目录、glama.json（MCP server
  目录收录）

## 篇目导航

- [[research-fluxdown-mcp-impl]]：MCP 无 SDK 手搓实现细节与工具面设计
