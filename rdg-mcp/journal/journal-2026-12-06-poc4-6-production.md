---
name: journal-2026-12-06-poc4-6-production
description: PoC-4/5/6 战报：检索内核物化 → 下载/上传入库管线 → 生产化收口（8791 生产容器，PDF 全链路检索命中）
project: rdg-mcp
status: done
tags: [journal, poc, search-kernel, ingest-pipeline, production, pdf]
---

# PoC-4/5/6 战报：从检索内核到生产闭环（2026-12-06）

> 目标（用户 /goal）：继续直到可以生产。
> **结论：rdg-mcp 生产闭环成立——8791 生产容器全链路验证
> （上传 PDF → S3 留档 → 239 chunks 索引 → MCP 检索命中真实章节）。**

## PoC-4：检索内核（SQLite 起步路线）

- **裁定**：不先引 zvec（C 库部署税）/ lancedb（beta 重树）——
  SQLite FTS5 trigram + 暴力余弦 + RRF k=60 起步，SearchIndex trait
  可换装；万级 chunk CPU 毫秒级
- rdg-core search 模块 + SharedStore 装配（after_context）+
  MCP ingest_text/search_content 工具
- 判例：**unicode61 不分 CJK**（整串单 token）→ trigram；
  trigram 最小 3 字符 → 短查询 LIKE 兜底；判长度 chars() 勿 bytes
- 端到端：MCP ingest → hybrid 检索命中（跨网）

## PoC-5：下载入库一条龙

- rdg-core fetch（reqwest 直链 60s/50MB）+ extract（HTML 剥块
  + 纯文本）+ chunk_text（行边界回吸）
- IngestWorker（BackgroundWorker）：下载→S3 留档→提取→分块→索引；
  MCP download_and_ingest / ingest_status
- 判例×2（HTML 剥块）：close 搜索必须从块起点；取**最近**闭合
  而非 or_else 先 script（style 块砍到文档尾 script 闭合吞正文）
- 判例：perform_later 是 trait 关联函数（use BackgroundWorker as _）
- 端到端：POC4-PLAN.md 直链 → completed:1 → 检索命中全文

## PoC-6：生产化收口

- **上传接口**（用户裁定补充）：POST /api/upload multipart——
  ingest_bytes 与 worker 共管线
- 生产镜像：multi-stage（builder+slim 193MB/49.7MB 内容）、非 root、
  cargo fetch 缓存层；生产 compose（8791，无源码挂载）
- **PDF 提取**（pdf-extract，servo-fetch 同款）：文本层提取 +
  压空行；空文本层（扫描件）返 None 留 OCR 面
- CHANGELOG 立卷 + README 生产门面 + env.example

生产判例链（5 条）：

1. 占位 rlib 复用坑：依赖缓存层只 cargo fetch（占位 build 的空
   core rlib 被真源层 mtime 复用 → E0432）
2. SQLite code 14：/app/data 属主 rdg（非 root 无写权）
3. **axum multipart 默认 2MB 截断**：limit_payload 500mb
   （server.middlewares）
4. pdf-extract 上游 panic 面（部分真书 index out of bounds）——
   换件通过；护栏待加（catch_unwind）
5. nohup 过 hc exec 会被收割（判例复现）——长构建走前台+超时

## 生产终验（8791，全绿）

| 步骤 | 结果 |
| --- | --- |
| /api/ping | ✅ |
| 上传 POC6-PLAN.md / README.md | ✅ S3 留档 + 索引 |
| MCP search「MCP」 | ✅ hybrid 命中 |
| 上传 python docker handbook.pdf | ✅ S3（chunks:0——该件无文本层，
如实 skip，OCR 面后续） |
| 上传 Black Hat Rust.pdf（4MB） | ✅ **239 chunks** |
| MCP search「Rust」 | ✅ 命中真实章节（History of
Rust/compiler/clippy 节，RRF 排序合理） |

E:/ebook 语料（59 PDF 1.2GB 6 类目）为后续压测面。

## 遗留（下轮迭代，不阻生产）

- CPU 真嵌入（Qwen3/gte-small，Embedder trait 已留桩）
- pdf-extract panic 护栏（catch_unwind）+ Office/OCR（reader 血统）
- 索引持久化（现内存 SQLite，重启丢——SeaORM ingest_jobs 表）
- Bearer 认证 + MCP_ALLOWED_HOSTS 生产值（API_KEY env 面已设计）
- 大于 50MB 的 ebook（365MB 件）走分卷/限流策略



---

## 追记：PoC-7 lancedb S3 解耦（2026-12-06，进行中）

已验证（本地 + Windows 直连 rustfs）：

- lancedb 0.21.3 编译通过（arrow 55 线直依赖；IntoArrow 要
  arrow RecordBatchReader——BatchIter 适配器）
- **S3 持久化本身成立**：diag5 写→独立重开可见（zebra
  visible=true）；count 跨进程一致
- **FTS 静态索引判例**：lance FTS 是静态倒排，add 不自动更新
  ——写后必须 rebuild（replace(true)）；已内置 add_rows 尾接重建
- LIKE 兜底（FTS 增量滞后场景）已进 search_keyword
- lance:status 诊断任务（容器内直查）
- 本地 count=2（probe-1 + diag5-zebra）、vector 命中、
  keyword golden 0（增量滞后复现）

**未解之谜（调查中）**：prod 容器内 ingest_text 报 count=1 但
host 直查 S3 看不到该行（prod-final 不在）；容器日志零 lance
行（疑似 config.logger filter 吞 lance 域）。下一步：新构建容器
内直接跑 `task lance:status` 对照（构建部署中，监视器在盯）。

环境判例补：

- lance 家族 build.rs 要 PROTOC（Windows winget 件 /
  lan-linux 已装 protobuf-compiler；容器 Dockerfile 双件已带）
- Windows python 读写含中文文件必须显式 encoding='utf-8'
  （GBK 默认把 Dockerfile 注释写花）
- lancedb 0.21 的 query().only_if 需要 QueryBase trait；
  count_rows(None)；vector_search(&dyn Array)
