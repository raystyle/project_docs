---
name: research-lib-lancedb-selection
description: 库选型裁决：lancedb vs zvec（vs sqlite-vec）作为 rdg-mcp/检索面 Rust 部件的对比矩阵与推荐
project: rdg-mcp
status: done
tags: [research, library, selection, lancedb, zvec, vector-db, decision-input]
---

# 库选型裁决：lancedb vs zvec（第 2/2 篇）

> 上级：[[research-lib-lancedb]]（lancedb 能力面）、
> [[research-know-mcp-index-pipeline]]（zvec 实战）。
> 场景：rdg-mcp 或后续检索面项目需要 embedded 向量 + FTS 存储部件时。

## 对比矩阵

| 维度 | lancedb (0.43-beta) | zvec-rust 0.8.1 |
| --- | --- | --- |
| 形态 | 进程内库，Lance 列式目录 | 进程内库，自有 collection 目录 |
| 向量索引 | IVF_PQ/HNSW/RQ/DiskANN，量化多档 | HNSW INT8（FP32 存储 + refiner） |
| FTS | 原生倒排（tantivy 已弃）+ jieba/lindera | 原生 FTS + jieba（引擎内） |
| 混合检索 | execute_hybrid + reranker 插件面 | MultiQuery RRF（引擎内，rerank_rrf(60)） |
| 过滤语言 | DataFusion SQL / 类型化 Expr（完整） | invert 索引 + 简单 filter 字符串 |
| 版本化 | Lance 快照天然版本化（time travel） | 无（schema_version 自管） |
| 生态 | Arrow/DuckDB/Polars/DuckDB 互操作，多 SDK | 封闭（绑定层即 API） |
| 依赖重量 | 重（arrow 59 + datafusion 55 + lance 全家，beta 通道） | 轻（预编译 C 库 vendor，依赖树小） |
| 构建摩擦 | 源码编译慢；版本耦合紧（git tag 钉 lance） | vendor 预编译库零网络；CUDA DLL 随行 |
| Windows 实战 | 未见坑记录（本机无实测） | know-mcp 全套坑已踩平（flush 碎片化、disallowed-methods） |
| 许可 | Apache-2.0 | Apache-2.0（zvec 引擎） |
| 厂商 | LanceDB 公司（商业支持、Enterprise 面） | 阿里（zvec 引擎）+ zvec-ai 绑定 |

## 裁决输入（按场景）

**选 zvec（维持 know-mcp 路线）当**：

- 规模在百万 chunk 级以内、单机、读写单进程
- 追求依赖树小、构建零网络（预编译 vendor）
- 已有 know-mcp 的踩坑判例与守护测试资产
- 不需要 SQL/生态互操作

**选 lancedb 当**：

- 需要**版本化/时间旅行**（索引数据的 snapshot 回滚）——zvec 无此面，
  know-mcp 靠 fingerprint+wipe 重建近似
- 需要 SQL 过滤（join/聚合/复杂谓词）或与 DuckDB/Polars 互操作
- 数据量到 DiskANN 级（亿级向量、磁盘索引）
- 多语言绑定需求（Python/TS 官方 SDK 直接有）
- 接受 beta 通道版本风险与重编译时间

**都不选（第三路）当**：

- 只是「几百条笔记的语义搜索」——SQLite + sqlite-vec 或纯内存暴力
  余弦就够了；know-mcp/rdg-mcp 的场景（万级文件、混合检索）才值得上引擎

## 对 rdg-mcp 当前形态的结论

rdg-mcp（reader 的 MCP 封装）本身**无索引需求**——reader 是无状态
提取面，search 是逐文件正则。向量存储部件只在未来「rdg-mcp 增加语料
索引能力」时才进入决策窗，届时：

1. 若与 know-mcp 共存互补（know-mcp 管代码/文档档案库）——rdg-mcp 不
   自建索引，指路 know-mcp 即可（工具描述里写「归档语料检索用
   know-search」）
2. 若 rdg-mcp 自带轻量索引（如 export 产物再检索）——**首推 zvec**
   （know-mcp 判例直接复用）；lancedb 的版本化优势在「重建也便宜」的
   小规模下不构成决定项
3. lancedb 进入候选的触发条件：跨机器共享索引目录（对象存储直读写）
   或亿级规模——当前都不在 rdg-mcp 视野

## 通用部件抽取（与存储选型解耦）

无论用哪个引擎，可从 lancedb 抄的**纯部件**：

- RRF/rank/normalize_scores 的 Arrow kernel 实现
  （rerankers + query/hybrid.rs，~300 行，zvec 外也能用）
- tokenizer_model.rs 的「词典钉 sha256 下载 + 环境变量离线预置」模式
  （与 reader_rs mirror 模式互证）
- Select 四形态的查询投影 API 设计（Dynamic/Expr 投影对 MCP 工具的
  filter 参数有参考价值）
- Conventional Commits + semantic-release 的 PR 门禁（工程面）
