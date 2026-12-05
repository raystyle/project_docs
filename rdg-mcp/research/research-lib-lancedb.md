---
name: research-lib-lancedb
description: 库/部件参考：lancedb Rust embedded 向量库（crates.io lancedb 0.43.x）——API 面、索引类型、hybrid 检索、中文分词与选型对比 zvec
project: rdg-mcp
status: done
tags: [research, library, lancedb, rust, vector-db, fts, hybrid]
---

# 库/部件参考：lancedb（Rust embedded 向量库）（第 1/2 篇）

> 源：github.com/lancedb/lancedb（★12k，Apache-2.0，Rust 核心；
> rust/lancedb crate = lancedb 0.43.0-beta.3，底层 lance 16.0.0-beta.10）。
> 研究日期：2026-12-05。口径：**库/部件选型参考**，非同类项目——rdg-mcp 若需要
> 向量/FTS 存储部件，lancedb 是 zvec 之外的候选。相关：[[research-know-mcp-overview]]
> （know-mcp 用 zvec 的实测）。

## 是什么（Rust 使用者视角）

crates.io 依赖 `lancedb`（默认零 feature 即纯本地无云依赖）。**Embedded 形态：
进程内库（类 SQLite）**，数据落 Lance 列式格式目录；同一 API 面
`db://` + `remote` feature 连 LanceDB Enterprise（服务端集群）。
底层全部转到 lance-format/lance 系列 crate（存储/索引/查询执行真源）。

核心概念：

- Connection：`lancedb::connect(path).execute()`（builder 带 storage_options）
- Table：Arrow schema 定义；向量列 = `FixedSizeList<Float16/Float32>`
- 数据进出全部走 **Arrow RecordBatch**（必须用 lancedb re-export 的 arrow crate
  ——不同版本 arrow 类型不相容，lib.rs 文档显式警告）
- 查询：DataFusion 表达式做过滤（SQL 字符串或类型化 Expr 双形态）
- 自动版本化：Lance 格式天然版本（快照），无需额外基础设施

## API 速写（Rust，from examples/）

```rust
let db = lancedb::connect("data/sample-lancedb").execute().await?;
let table = db.create_table("my_table", record_batch_reader).execute().await?;
table.create_index(&["vector"], Index::Auto).execute().await?;   // IVF_PQ 默认
table.create_index(&["doc"], Index::FTS(FtsIndexBuilder::default()))
    .execute().await?;
// 向量
let results = table.query().nearest_to(&[1.0f32; 128])?.limit(10)
    .execute().await?.try_collect::<Vec<_>>().await?;
// FTS（lance_index::FullTextSearchQuery）
table.query().full_text_search(FullTextSearchQuery::new("hello".into()))
    .execute().await?;
// hybrid：FTS + nearest_to 同挂一个 query 上
table.query()
    .full_text_search(FullTextSearchQuery::new(q.clone()))
    .nearest_to(query_vector)?
    .limit(5)
    .execute_hybrid(QueryExecutionOptions::default())
    .await?;
```

要点：

- **hybrid = `execute_hybrid`**：同 query 挂 FTS + 向量两条件即融合，
  reranker 可换（RRF/normalize）；默认 RRF k=60
- Select 四形态（All/Columns/Dynamic SQL/Expr 类型化投影）——
  reader 的 `--filter` 点路径是其极简子集
- 异步 API 全 tokio；查询返回 RecordBatchStream（流式）
- embedding 注册表：`add_embedding(EmbeddingDefinition)` 可让写入时自动
  调注册的嵌入函数（sentence-transformers/openai/bedrock feature），
  也可完全自管嵌入（know-mcp 模式）
- SQL 面：`db.sql("SELECT ...")`（DataFusion 引擎）

## 索引类型面（vs zvec 的 HNSW 单路）

| 类别 | 类型 | 说明 |
| --- | --- | --- |
| 向量 | IVF_PQ / IVF_HNSW / IVF_RQ 等 | IVF 分区 + 量化；num_partitions 缺省 sqrt(行数)；GPU 建索引（仅 Python 面） |
| 向量 | DiskANN 大规模 | 磁盘型 |
| 标量 | BTree | 高选择性等值/范围 |
| 标量 | Bitmap | 低基数（<1000 唯一值） |
| 标量 | LabelList | List<T> 的 array_has |
| 标量 | FTS 倒排（原生） | **取代 tantivy**（#2998：原生 FTS 与数据同步更好，tantivy 支持移除中） |
| 标量 | NGram | 子串/LIKE/正则 |
| 标量 | FM-Index | 任意子串（非分词） |
| 标量 | ZoneMap / BloomFilter | min-max 裁剪 / 等值 |
| 空间 | RTree | geo feature |
| 插件 | PluginIndexBuilder | index_type + JSON params |

DistanceType：L2（默认）/ Cosine / Dot / Hamming。
ApproxMode：Fast/Normal/Accurate（RQ 索引与 HNSW 预过滤的 ACORN 遍历）。

## hybrid/RRF 实现（rdg-mcp 若自研融合可抄）

- `rerankers/rrf.rs`：RRF = 每列表 rank r（1 起）贡献 1/(k+rank)，row_id
  维度求和排序；k=60 引 Cormack SIGIR09 论文（实测不敏感）
- `query/hybrid.rs`：FTS（score 越大越好）与向量（distance 越小越好）的
  分数语义适配：rank() 转秩 + normalize_scores()（min-max 到 [0,1]，
  invert 处理 distance）——两套分数不可直接比，必须归一
- know-mcp zvec 侧 `rerank_rrf(60)` 与此同源同参数

## FTS 细节

- FtsIndexBuilder = lance InvertedIndexParams 的 re-export；
  base_tokenizer 可选 jieba / lindera（Cargo feature `tokenizer-jieba`
  `tokenizer-lindera`，两者在本 crate 已默认启用）
- **中文路径**：`base_tokenizer = jieba`（#2168 落地）。jieba 词典
  首用时自动下载（tokenizer_model.rs：钉 URL+sha256，64MB 上限，
  LANCE_LANGUAGE_MODEL_HOME 环境变量可离线预置；lindera 日/韩词典
  同机制）——与 reader_rs 的模型三级回退同类问题，但单源无回退
- tokenize() 顶层函数：无表也能用其分词器（轻量复用点）
- FTS 与向量查询同一 DataFusion 计划内融合（预过滤/后过滤统一）

## 版本与依赖重量（选型硬约束）

- 当前 lancedb 0.43.0-beta.3 / lance 16.0.0-beta.10（git tag 钉），
  **beta 通道活跃**；arrow 59.x 全家、datafusion 55、tokio——依赖树很大
- 编译重：lance 源码编译（C++ 无，纯 Rust 但巨型）；edition 2024、
  rust-version 1.98
- know-mcp 选 zvec 的对价：zvec 预编译库 vendor、依赖树小；
  lancedb 换来的是版本化/列存/SQL/生态（Arrow/DuckDB/Polars 互操作）
- 许可 Apache-2.0；厂商支持（LanceDB 公司），Python/TS/Java 官方绑定

## 工程参考（顺带）

- AGENTS.md 的「加一个 Table 方法的六层 checklist」（Rust core →
  PyO3 → pyi → async/sync 双类 → Remote 实现 → 测试）是多语言绑定的
  标准流程模板
- PR 标题强制 Conventional Commits（semantic-release 消费）
- doctest 写成函数壳（`# async fn query(table: &Table)`）只做类型检查
  不跑环境——大型异步库的 doctest 模式
