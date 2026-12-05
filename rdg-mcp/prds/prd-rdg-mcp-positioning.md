---
name: prd-rdg-mcp-positioning
description: rdg-mcp 产品定位 PRD（v2）：know-mcp 为原型的文档资料库 MCP——CPU-only、rustfs S3、五层架构与迭代式原型演进
project: rdg-mcp
status: active
tags: [prd, rdg-mcp, mcp, architecture, positioning, know-mcp-prototype]
---

# rdg-mcp 产品定位（PRD v2）

> 用户裁定 2026-12-05：
> ① 定位原话「做一个文档书籍资料下载、管理、阅读和搜索 mcp，用 rustfs s3
> 存储文档，向量和关键字搜索文档资料，用浏览器和特定工具管理批量下载」
> ② **硬件 CPU-only，无 GPU**
> ③ **know-mcp 是我们的原型**
> 依据研究：[[research-reader-rs-overview]]、[[research-know-mcp-overview]]
> 系列、[[research-lib-lancedb-selection]]（二审）、[[research-fluxdown-overview]]、
> [[research-servo-fetch-overview]]、[[research-rustfs-cli]]。

## 一句话定位

**自托管文档资料库的 agent 门面**：一个 MCP server，让 agent 完成
「批量下载文档书籍资料 → 存进 rustfs S3 → 提取文本层并索引 →
向量+关键字混合搜索 → 带行号阅读」。**演进路线 = know-mcp 原型上
长出三层新能力**（下载、S3 存储、阅读），不是从零新建。

## 与 know-mcp 的关系（裁定③落档）

**know-mcp = rdg-mcp 的原型（prototype）**，具体含义：

- **fork 起步**：rdg-mcp workspace 从 know-mcp（crates/know-core +
  know-server 结构）fork 而来，保留其检索层（chunker/embed/
  zvec_store/sync/search）、daemon 骨架、MCP 面与测试基建
- **产品面收窄转向**：原型做「归档代码+文档混合检索」；
  rdg-mcp 转向「资料库」（书籍/论文/文档），砍代码面
  （AST chunker/tree-sitter 语言面可不迁移），强化文档面
- **新增三层**：下载层（新）、S3 存储层（替换本地目录 walk）、
  阅读层（read_file 扩展成 reader 全管线）
- **可回灌**：rdg-mcp 对 know-core 的通用改进（CPU 嵌入调优、
  OCR 缓存、分块参数）可回灌 know-mcp 上游
- 判例资产全继承：[[research-know-mcp-pitfalls]] 的 12 条实测坑、
  daemon.lock/WMI/锁三件套、性能守护测试

## CPU-only 硬约束（裁定②落档）

**约束面与不变面**：

| 层 | CPU-only 影响 | 处置 |
| --- | --- | --- |
| 检索嵌入 | **重创**：Qwen3-0.6B GPU 92 chunks/s → CPU 预估 5-15 chunks/s（know-mcp 实测 llama-cpp CPU 模式可用但慢） | 全量索引从「107 分钟」变「小时级到天级」；见下面缓解节 |
| OCR | 无影响 | PP-OCRv6 本来纯 CPU（1-5 秒/页） |
| zvec/lancedb | 无影响 | 建索引/查询均 CPU 原生 |
| servo 抓取 | 无影响 | 软件渲染本来就是 CPU |
| 下载 | 无影响 | 网络 IO 为主 |

**嵌入层 CPU 缓解策略**（候选，待实测裁定）：

1. 换小模型：Qwen3-Embedding-0.6B → 更小档（若有 0.3B/多语小模型）
   或 GGUF Q4 量化（Q8→Q4 减一半算量）
2. 增量优先：mtime/哈希快路径（know-mcp 已有）成为第一道防线——
   下载入库后只嵌入新文件，全量重建是罕见事件
3. keyword 模式零嵌入：auto 路由让标识符/中文查询直接走 FTS
   （know-mcp resolve_mode 已实现），大部分 agent 查询可绕开向量
4. 后台慢索：索引任务在 daemon 后台跑（know-mcp 已是），
   前台查询先只搜已就位部分
5. **性能基线重立**：know-mcp 的 92 chunks/s 地板守卫不适用 CPU，
   需实测 CPU 吞吐后另立「CPU 吞吐勿回退」清单

## 五层架构（原型继承 + 新增标注）

```text
agent（Claude Code 等 MCP 客户端）
  ▼
MCP 门面层【继承 know-mcp rmcp 面，扩工具】
  ├─▶ 下载层【新增】直接 URL 批量下载（分段/重试/队列）
  │    + 网页渲染抓取（SPA）+ RSS 收集
  │    先例：FluxDown（队列/工具面）、servo-fetch（fetch/crawl/map）
  ├─▶ 存储层【新增】rustfs S3：文档本体进桶 + alias 凭据面
  │    先例：rustfs/cli（SDK 封 crate 铁律/流式分页）
  ├─▶ 提取层【know-mcp 已有】reader 血统 14 格式 + OCR
  ├─▶ 检索层【know-mcp 已有】嵌入 + 混合搜索 + 增量索引
  │    向量库选型开放裁定：zvec（本地索引）vs lancedb（S3 直读写）
  │    ——CPU-only + S3 架构下已重审，见 [[research-lib-lancedb-selection]]
  └─▶ 阅读层【know-mcp read_file 扩展】reader 全管线 + 行号 + 页/节范围
```

## 关键定位裁定汇总（含新裁定）

1. ~~与 know-mcp 的关系~~ → **已裁（③）**：fork 原型起步
2. MCP 形态：MVP 沿 know-mcp 现成 daemon + stdio/HTTP（原型已带）
3. 下载引擎：reqwest 自建直链下载；网页抓取 servo-fetch 引入方式
   （库依赖 vs exec CLI vs 连其 MCP）待 PoC
4. 向量库：zvec vs lancedb 二审开放（[[research-lib-lancedb-selection]]），
   lancedb 的 S3 直读写在「索引与文档同数据面」诉求下重新入局
5. 嵌入模型与量化档：CPU-only 下 Q8 → Q4 与小模型候选待实测

## MCP 工具面草案（第一版意象，随原型演进）

| 组 | 工具 | 来源 |
| --- | --- | --- |
| 下载 | download_add/list/pause/resume/remove | 新增（FluxDown 面裁剪） |
| 抓取 | web_fetch / web_crawl / web_map | 新增（servo-fetch 投影） |
| 资料 | library_list / library_stat / library_remove | 新增（S3 桶管理） |
| 检索 | search_content + build_index + get_status | **know-mcp 原样** |
| 阅读 | read_document（行号+页/节+截断） | know-mcp read_file 扩展 |
| 图片 | export_figures / export_document | 新增（reader figures） |

输出契约：v3 风格包膜 + 工具注解四元组 + 9 值错误码 +
TextOutput 字节预算（四家先例综合，[[research-rustfs-cli]] 等）。

## 非目标（第一版）

- 不做 BT/eD2K/HLS（纯 HTTP/FTP 直链 + 网页抓取）
- 不做编辑/渲染；不做多用户/云同步；不自嵌浏览器引擎
- 不追求 GPU 路径（即使未来有 GPU 也按可选加速处理，架构按 CPU 设计）

## 工程基线

- fork know-mcp workspace（types + core + server 结构沿用）
- 依赖边界铁律：S3 SDK/嵌入引擎封底层 crate（rc 铁律 + know-mcp 已然）
- CPU 性能基线重立（全量索引吞吐/增量重扫/检索延迟，勿回退清单）
- 测试继承 + FakeHost 测协议层 + docker compose 起 rustfs 测 S3 面
