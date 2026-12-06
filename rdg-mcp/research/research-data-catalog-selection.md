---
name: research-data-catalog-selection
description: 数据/文件管理面选型：Polars vs DuckDB vs SQL Catalog（rustfs S3 目录服务语境）——控制面归 SQL、数据面归 S3 的分层裁决
project: rdg-mcp
status: done
tags: [research, polars, duckdb, catalog, s3, selection, metadata]
---

# 数据/文件管理面选型：Polars vs DuckDB vs SQL Catalog

> 触发（用户裁定 2026-12-06）：「我们的 s3 有目录服务，研究是否用
> polars 还是 duckdb 或其他方案管理数据和文件」。
> 语境：rdg-mcp 元数据层——entry（资料条目）/highlight（划线）/
> tag/进度 等结构化数据放哪、怎么跟 S3 文件对齐。研究日期：2026-12-06。

## 候选与定位差异（本质不同，先分清再选）

| 方案 | 本质 | S3 访问 | 适用 |
| --- | --- | --- | --- |
| **Polars**（Rust） | 列式 DataFrame **计算引擎**（无存储/无事务/无目录） | lazy scan 直读 S3 parquet | 大批量分析、ETL、批量导出 |
| **DuckDB**（C++，Rust 绑定） | 嵌入式**分析 SQL 库**（httpfs 直查 S3 parquet/CSV） | httpfs extension + AWS_* env | 交互式查询/报表/临时分析 |
| **SQL Catalog**（SeaORM/SQLite/PG） | **事务化系统库**（ACID、schema 迁移、索引、并发） | 不直查 S3（存元数据，文件引用） | **系统元数据主库**（本项目的真实需求） |
| LanceDB | 向量+检索存储（Lance 列式，S3 直读写） | 原生 s3:// | 检索面（PoC-7 已裁） |
| LakeCatalog（Iceberg/Delta） | 数据湖表格式 + 时间旅行 | 原生 | 多引擎共享大数据集（本项目过重） |

## 关键判定：rdg-mcp 需要的是「系统库」不是「分析引擎」

元数据需求拆解：entry 增删改查（单行事务 ACID）、highlight 高频
小写入（并发）、tag 外键关系、任务态共享、检索向量（lancedb）——
全是 **OLTP 形态**。Polars/DuckDB 是 OLAP 工具——当主库是反模式
（无事务、无并发写、无 schema 演进）。

## 裁决

1. **元数据主库：SeaORM + SQLite（起步）→ PG（多机时）**——
   Loco 内建，entry/highlight/tag 全走；数据可导出
2. **检索引擎：lancedb（PoC-7）**——S3 直读写与文档同面
3. **Polars 定位**：批量面（整库导出 parquet/批量重嵌入预计算），
   作为导出/分析工具按需引入，不做主库
4. **DuckDB 定位**：agent 分析面——「用 SQL 查资料库」MCP 工具
   （duckdb-rs + httpfs 直查 S3 parquet 导出物），晚于 lancedb 一轮
5. **Iceberg/Delta 拒绝**：单用户资料库不需要多引擎湖表

## 落位图（数据面全景）

```text
rustfs S3（目录服务 = 单一数据面）
├─ ingest/    文档本体（原字节留档）
├─ index/     lancedb collection（向量+FTS）
└─ export/    parquet 导出（Polars 产，DuckDB 可查）

SeaORM SQLite/PG（元数据控制面，本地卷）
├─ entry / highlight / tag / ingest_jobs
└─ s3_key 外键关联 S3 对象

何时用哪个：「这本书状态」→SeaORM；「找内容」→lancedb；
「统计聚合」→DuckDB 查 parquet；「批量搬/重嵌入」→Polars
```

## 工程判据（防跑偏）

- 别用 DataFrame 当数据库：Polars 内存态、无并发写、重启即失
- 别用 DuckDB 当主库：单写者、checkpoint 重、无迁移面
- **S3 目录服务正确用法：数据面归 S3（lancedb/parquet/原文件），
  控制面归 SQL（元数据）**——两层 s3_key 关联，互不越界
