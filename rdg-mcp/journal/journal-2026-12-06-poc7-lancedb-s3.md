---
name: journal-2026-12-06-poc7-lancedb-s3
description: PoC-7 战报：lancedb S3 解耦全绿收官——嵌套 executor 与类型键双根因修复，跨网检索 0.12s，重启持久化验证通过
project: rdg-mcp
status: done
tags: [journal, poc, lancedb, s3, async, tokio, cargo-chef]
---

# PoC-7 战报：lancedb S3 解耦（2026-12-06）

> 用户裁定：「万级规模不够啊」「尽快上 lancedb 用 s3 解耦」。
> **结论：全链路全绿——跨网 ingest 0.15s / search 0.12s（hybrid 命中），
> 容器重启后索引完整（S3 持久化），cargo-chef 三段式构建。**

## 最终验证链（全绿）

| 步骤 | 结果 |
| --- | --- |
| cargo-chef 三段式镜像构建 | ✅ Image Built（cache mounts 生效） |
| 容器启动 + engine ready | ✅ lancedb engine ready uri=s3://… |
| MCP ingest_text | ✅ 0.154s，index_chunks 实时真值 |
| MCP search_content（跨网） | ✅ 0.124s，hybrid 命中 diag5-zebra/p7-real/p7-x |
| **容器重启 → 再检索** | ✅ count:3 同条命中——**S3 持久化终验通过** |
| lance:status 任务（容器内） | ✅ count/keyword/vector 三路 |

## 两大根因判例（本轮最有价值）

1. **嵌套 executor panic**（挂死之谜的真相）：
   `futures::executor::block_on` 在 tokio 运行时内 = LocalPool 嵌套
   executor → EnterError panic → SSE 只出 retry 心跳、响应永不出。
   之前以为是「S3 跨网慢」——错了，是 panic。
   修法：async fn 内直接 await；取 Arc 出 SharedStore（Table clone）
   后 await 在闭包外；worker/upload 两段式（同步段构造 rows +
   await 段）。**判例：tokio 上下文内绝不用 block_on**
2. **SharedStore 类型键不匹配**（"engine not initialized" 的真相）：
   `engine::open` 返回 Arc<Engine>，`insert(Mutex::new(engine))` 存成
   `Mutex<Arc<Engine>>`，三处查询 `get_ref::<Mutex<Engine>>()` 类型键
   不中 → contains/get_ref 均静默 None。
   修法：直接存 `Arc<Engine>`（lance Table 内部自管并发）。
   **判例：SharedStore 是 TypeId 键控——insert 与 get 的类型必须字面一致**

## 次级判例

- protoc zip 的 empty.proto 住 **include/ 目录**——mv 只移 bin 不够，
  要 cp include 到 /usr/local/include（Debian apt 3.21 过老）
- cargo-chef 三段式各阶段文件面不同——跨阶段 COPY 指向真实持有阶段
  （config 从 builder 拷非 chef）
- cache mount 产物显式 mkdir /out 再 cp（层缓存不进镜像）
- lance FTS 静态倒排：add 后 replace(true) 重建（已内置 add_rows 尾）
- LIKE 兜底 SQL 转义（单引号/通配符）
- lancedb::arrow 只 re-export arrow_schema——arrow 55 直依赖；
  IntoArrow 要 arrow RecordBatchReader（BatchIter 适配器）

## 现网状态

- **rdg-mcp-prod @ lan-linux:8791**：lancedb on s3://rdg-mcp-data/index
- rdg-mcp-dev @ 8790（热加载，待用新 Dockerfile 重建）
- cargo-chef + BuildKit cache mounts：业务代码改动只重编 app crate

## 遗留（下轮）

- E:/ebook 全量语料压测（59 PDF）入库与检索延迟
- CPU 真嵌入（Embedder trait 换装）
- dev 容器用新 Dockerfile 重建（带 include 修复）
- SeaORM entry 元数据表 + Bearer 认证
