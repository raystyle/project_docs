---
name: prd-rdg-mcp-positioning
description: rdg-mcp 产品定位 PRD：文档书籍资料的一站式 MCP——下载（FluxDown/servo-fetch 模式）→ S3 存储（rustfs）→ 提取（reader 血统）→ 混合检索（know-mcp 血统）→ 阅读与批量管理
project: rdg-mcp
status: active
tags: [prd, rdg-mcp, mcp, architecture, positioning]
---

# rdg-mcp 产品定位（PRD）

> 用户裁定 2026-12-05（原话）：「我要做一个文档书籍资料下载、管理、阅读和搜索
> mcp，用 rustfs s3 存储文档，向量和关键字搜索文档资料，用浏览器和特定工具
> 管理批量下载文档资料」。
> 本 PRD 是五层研究（[[research-reader-rs-overview]]、
> [[research-know-mcp-overview]]、[[research-lib-lancedb-selection]]、
> [[research-fluxdown-overview]]、[[research-servo-fetch-overview]]、
> [[research-rustfs-cli]]）汇成的定位快照。

## 一句话定位

**本地/自托管文档资料库的 agent 门面**：一个 MCP server，让 agent 完成
「下载文档书籍资料 → 存进 rustfs S3 → 提取文本层并索引 → 向量+关键字
混合搜索 → 带行号阅读」的完整资料工作流。机器可读优先，单二进制 Rust。

## 五层架构（每层都有研究先例支撑）

```text
agent（Claude Code 等 MCP 客户端）
  │
  ▼
MCP 门面层（rmcp：stdio + Streamable HTTP 双传输）
  │  先例：servo-fetch mcp.rs（58 行启动器可抄）、know-mcp（rmcp 宏 +
  │  schemars doc comment）、FluxDown（无 SDK 手搓子集，若挂已有 HTTP 面）
  │
  ├─▶ 下载层：批量下载管理
  │    直接 URL 下载（多线程分段）；网页渲染抓取（SPA/动态页，servo-fetch
  │    引擎）；RSS/订阅源自动收集；批量队列与并发控制
  │    先例：FluxDown（下载引擎 + 队列 + RSS + 12 工具 MCP 面）、
  │    servo-fetch（fetch/crawl/map/batch 四工具）
  │
  ├─▶ 存储层：rustfs S3
  │    文档本体进桶（书籍/论文/资料文件）；元数据与提取文本索引；
  │    生命周期管理（rc ilm 模式）；凭据 alias 双形态（持久 + env 临时）
  │    先例：rustfs/cli（alias/v3 契约/退出码/SDK 封 crate 铁律）
  │
  ├─▶ 提取层：reader_rs 血统
  │    14 格式文本层（PDF 布局管线/anydoc GFM）+ OCR 兜底（PP-OCRv6）
  │    + figures 图片本体导出 + 分节 TextUnit
  │    先例：reader_rs 全部 7 篇研究；know-mcp 的 reader.rs 内嵌实例
  │
  ├─▶ 检索层：混合搜索
  │    Qwen3-Embedding + zvec（HNSW INT8 + jieba FTS + RRF）；
  │    auto 模式路由（标识符/中文 → keyword，自然语言 → hybrid）
  │    先例：know-mcp 全部 4 篇（管线/坑/性能基线直接复用）
  │
  └─▶ 阅读层：带行号读取
       reader 管线读桶内文档（S3 流式取回 + 本地缓存）；
       read_file 模式（行号 + 页/节范围 + 2000 行/256KB 上限）
       先例：know-mcp read_file（roots 白名单）；reader extract 契约
```

## 关键定位裁定（待用户确认的分叉）

1. **与 know-mcp 的关系**：know-mcp 已做「归档代码+文档混合检索」。
   rdg-mcp 的差异化 = 下载层（know-mcp 无）+ S3 远端存储（know-mcp
   本地目录）+ 阅读面（know-mcp 只有 read_file）。两条路：
   a) rdg-mcp 复用 know-core crate（fork 或依赖），只加下载+存储+阅读层
   b) rdg-mcp 独立实现，know-mcp 保持代码检索定位，rdg-mcp 专注
   「资料库」（书籍/论文/文档，非代码）——推荐 b，检索层仍可抄 know-mcp
   实现但产品面不重叠
2. **MCP 形态**：纯 stdio（简单起步）还是 daemon + stdio/HTTP 双形态
   （know-mcp/FluxDown 模式，嵌入模型与索引常驻）——有嵌入模型与 S3
   连接，daemon 形态几乎必然，但 MVP 可先 stdio 每次冷加载
3. **下载引擎自建 vs 复用**：直接 URL 下载 reqwest 自建（分段/重试/队列
   参照 FluxDown 思路但不嵌 BT/eD2K）；网页渲染抓取引入 servo-fetch
   作为库依赖（避免浏览器引擎进依赖树）或 exec 其 CLI/连其 MCP
4. **检索存储**：zvec 索引落本地盘（伴随 S3 数据），lancedb 的「S3 直读」
   能力暂不需要（见 [[research-lib-lancedb-selection]] 裁决）

## MCP 工具面草案（第一版意象）

| 组 | 工具 | 对应层 |
| --- | --- | --- |
| 下载 | download_add / download_list / download_pause/resume / download_remove | FluxDown 12 工具面裁剪 |
| 抓取 | web_fetch / web_crawl / web_map | servo-fetch 工具投影 |
| 资料 | library_list / library_stat / library_remove（S3 桶内对象管理） | rc ls/stat/rm 语义 |
| 检索 | search_content（mode auto/keyword/vector/hybrid + path_filter） | know-mcp 语义 |
| 阅读 | read_document（行号 + 页/节范围 + 上限截断） | reader 契约 + know-mcp read_file |
| 索引 | build_index / index_status | know-mcp 语义 |
| 图片 | export_figures / export_document（一键导出） | reader figures/export |

输出契约：v3 风格包膜（schema_version + type + status 含 partial +
pagination.continuation_token），工具注解四元组，错误码 9 值分级
（rc 模式），TextOutput 序列化字节预算（servo-fetch 模式）。

## 非目标（第一版）

- 不做 BT/eD2K/HLS 流媒体（FluxDown 的协议面裁掉，纯 HTTP/FTP 直链）
- 不做编辑/渲染（reader 边界继承：只读）
- 不做多用户/云端同步（单用户 agent 门面）
- 不自建浏览器引擎（servo-fetch 依赖或 exec，不内嵌 Servo）

## 工程基线（直接继承）

- Rust workspace 多 crate：types（DTO）+ core（业务）+ server（MCP/CLI）
  （servo-fetch 三 crate 模式）
- 依赖边界铁律：S3 SDK/嵌入引擎封底层 crate，工具层只见 trait（rc 铁律）
- missing_docs deny + clippy 三连（reader_rs 基线）
- 性能基线勿回退清单（know-mcp 模式）：全量索引吞吐、增量重扫、
  检索延迟都要成文 + 守护测试
- 测试：FakeHost 假宿主测协议层（FluxDown/servo-fetch 模式）；
  wiremock 测 HTTP 面；docker compose 起 rustfs 测 S3 面（rc 模式）
