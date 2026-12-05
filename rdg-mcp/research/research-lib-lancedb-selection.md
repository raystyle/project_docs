---
name: research-lib-lancedb-selection
description: 库选型裁决（2026-12-05 二审）：CPU-only + rustfs S3 架构下 lancedb vs zvec 重新对决——S3 直读写触发条件成立，列为待实测裁定
project: rdg-mcp
status: active
tags: [research, library, selection, lancedb, zvec, vector-db, decision-input]
---

# 库选型裁决：lancedb vs zvec（二审版）

> 一审版基于「rdg-mcp 是 reader 封装、无索引需求」的旧定位，结论是
> 「首推 zvec、lancedb 不进视野」。2026-12-05 用户两裁定推翻一审前提：
> ① rdg-mcp 定位是文档资料库 MCP（存储层 = rustfs S3）；
> ② **硬件 CPU-only**。本篇为二审重写。
> 依据：[[research-lib-lancedb]]（能力面）、
> [[research-know-mcp-index-pipeline]]（zvec 实战）、
> [[research-rustfs-cli]]（S3 层）。

## 触发条件复盘

一审写明「lancedb 进入候选的触发条件：跨机器共享索引目录
（对象存储直读写）或亿级规模」。新定位下**前者成立**：

- rdg-mcp 文档本体存 rustfs S3
- zvec collection 是本地目录 → 文档在 S3、索引在本地盘，
  **两个数据面**（备份/迁移/多机一致性自己扛）
- lancedb 的 collection 可直接开在 `s3://` 路径
  （object_store crate + endpoint override 连 S3 兼容端点，
  rustfs 即此类）→ **索引与文档同一数据面**

## 对比矩阵（CPU-only + S3 架构版）

| 维度 | lancedb 0.43-beta | zvec-rust 0.8.1 | CPU-only/S3 下的权重 |
| --- | --- | --- | --- |
| 索引存放 | 本地目录 **或 S3 直读写** | 仅本地目录 | **决定性**（单/双数据面） |
| 向量索引 | IVF_PQ/IVF_HNSW/RQ/DiskANN | HNSW INT8+refiner | 平手（建索引均 CPU） |
| FTS | 原生倒排 + jieba/lindera | 原生 FTS + jieba | 平手 |
| 混合检索 | execute_hybrid + reranker 面 | MultiQuery RRF | 平手（RRF 同参数） |
| 过滤 | DataFusion SQL/Expr | 简单 filter 字符串 | lancedb 胜（元数据面富） |
| 版本化 | Lance 快照 time travel | 无 | lancedb 胜（索引可回滚） |
| 二进制形态 | **纯 Rust，无 C 库无 DLL** | 预编译 C 库（zvec DLL 随行坑） | **lancedb 胜**（Windows 部署） |
| 依赖树 | 重（arrow 59 + datafusion 55 + lance 全家，beta） | 轻 | zvec 胜 |
| 编译 | 源码编译慢 | vendor 预编译零网络 | zvec 胜 |
| know-mcp 判例 | 无（需自己踩） | 全套坑已踩平 + 守护测试 | zvec 胜 |
| CUDA 相关 | 无（本来 CPU） | know-mcp 裁的 CUDA DLL 随行在 CPU-only 下消失 | 中性 |

## 二审结论（待实测的开放裁定）

**不预裁死，改为「原型对实测」后定**：

1. **候选 A（lancedb）**：索引开在 rustfs S3（s3://bucket/index），
   单数据面；纯 Rust 无 DLL；代价是重依赖树 + beta 版本风险 +
   S3 直读写的查询延迟要实测（每次查询拉远端索引块？本地缓存
   行为如何？object_store 的 S3 兼容端点语义）
2. **候选 B（zvec + 本地索引）**：know-mcp 路线原样复用（判例资产
   全继承）；索引落本地盘 + 文档在 S3，双数据面（需明确备份故事
   与重建成本：全量重嵌入在 CPU 上很贵，见 PRD 的 CPU 约束节）
3. **混合候选 C**：lancedb 本地目录模式起步（不依赖 S3 直读写），
   部署形态验证后再切 s3://（lancedb 换后端只改 URI）——
   规避 zvec 的 DLL 与 lancedb 的 S3 未知性，保留双路

**实测清单**（裁定输入，用 dev 语料 + 本机 CPU）：

- CPU 嵌入吞吐（两候选共享同一瓶颈，与库无关但定全量索引可行性）
- lancedb s3:// 查询延迟 vs 本地目录（rustfs 端点）
- lancedb S3 模式下的写入/compact 行为（对象存储最小操作单元）
- zvec Windows 无 CUDA DLL 的部署面（只剩 zvec_c_api.dll 一个）

## 与一审结论的关系

一审的「zvec 胜」判决在「本地索引可接受」的前提下仍成立；
新架构把「索引也进 S3」变成合理诉求后，一审的关键否决项
（lancedb 的 S3 直读写「不在视野」）失效，故重审。
一审其余事实（能力面对比表）仍有效，见 [[research-lib-lancedb]]。
