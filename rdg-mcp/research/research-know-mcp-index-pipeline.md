---
name: research-know-mcp-index-pipeline
description: know-mcp 索引与检索管线：token 预算分块、tree-sitter AST 边界、Qwen3 嵌入、zvec INT8+RRF、增量同步三段流水线（第 3/4 篇）
project: rdg-mcp
status: done
tags: [research, know-mcp, chunking, embedding, zvec, incremental-index]
---

# know-mcp 索引与检索管线（第 3/4 篇）

> 源：crates/know-core/src/{chunker,ast_chunker,embed,zvec_store,sync,walk,reader,ocr,search}.rs。
> 上级：[[research-know-mcp-overview]]。

## 分块（chunker.rs + ast_chunker.rs）

token 预算自适应 CJK（qmd 模式）：

- chars_per_token 启发式：CJK 占比 ≥ 0.5 约 1.4 字符/token，
  纯 ASCII 约 4.0，线性混合。固定 1000 字符预算在中文上溢出嵌入窗
  （700-1300 token）、代码上欠填（~250 token）
- 默认 600 token/chunk（Qwen3 窗口 32K，但短 chunk 在混合检索中
  排名更好）+ 12% overlap
- 切点回吸：预算后半段的最后一个换行；代码围栏内不切
  （inside_fence 状态机）；切完回退 overlap
- **代码走 tree-sitter AST 边界**（rust/typescript/python/go 四语言）：
  预算窗口的最后 25% 内找最高分 AST 断点（定义边界打分 + 距离衰减）；
  语言未知或解析无果则回退正则/换行分块
- **context 头**（embed 时前置，存储分离保显示干净）：代码加
  rel_path [lang]，markdown 加 heading breadcrumb（mq 路径思想）
- N_CTX_PER_SEQ = 1024（chunk ~1000 字符远小于此）

## 嵌入（embed.rs）

- Qwen3-Embedding-0.6B Q8_0，pooling=LAST（Qwen3 recipe）+ L2 归一
- **query 侧套 instruct 模板**（Instruct: Given a web search query...），
  document 侧原文——Qwen3-Embedding 双侧约定
- GPU 自适应：list_llama_ggml_backend_devices 查 CUDA 设备，
  有则 n_gpu_layers=999 全卸载，无则 0 纯 CPU，零配置
- GGUF 大小校验（validate_gguf 钉死 639,150,592 字节）
- embedding_fingerprint = sha256(model + dim + chunk 参数)：
  写进 meta.json，daemon 启动时不匹配即清 collection 重建
  ——防「换模型/改分块参数后旧向量混存」

## 存储（zvec_store.rs）

单 collection "know"，schema：

- text 字段 FTS jieba 分词（中文零配置）
- embedding 字段 HNSW Cosine M=16 efC=200 **INT8 量化索引**
  （存储保 FP32；查询时 refiner 用存 FP32 精确重算恢复 recall）
- 标量字段：kind/path/root/rel_path/title/chunk_index/start_line/
  end_line/lang
- 引擎线程预算：核数/2（min 2）——查询/optimize 不饿死 producer
- **hybrid = 引擎级 MultiQuery + RRF（rerank_rrf(60)）**：
  向量子查询 + FTS 子查询融合，不是应用层拼接
- topk_fetch = top_k*5 封顶 50（为 Rust 侧 path 后过滤 over-fetch）；
  HNSW ef = topk*4 clamp [64,300]
- upsert 每 1024 doc 一批 native 调用；≥10k chunks 后自动 optimize()
  （flat buffer 并入 HNSW）

## 增量同步（sync.rs，760 行）

FileSyncState 每文件记 mtime_ms/size/content_hash/chunk_count：

- 三级判定：mtime+size 快路径 → 内容哈希 → 变更才重嵌入
- 确定性 chunk id：pk = "{locator}-{i}"，locator = sha256(canonical
  path) 前 32 hex——幂等 upsert；文件 shrink 时 surplus 块
  delete-then-upsert（删除必须先于同 pk 范围的新 upsert 落地）
- **三段流水线**（std::thread::scope + bounded sync_channel）：
  Stage A N 个 producer（读+校验+分块，纯 CPU/IO）→ Stage B 单线程
  GPU 批嵌入（唯一持 &mut embedder 的地方，EMBED_BATCH=64）→
  Stage C 单线程有序入库（所有 store 变更按到达序，保删除/插入一致）
- 有界通道给背压：A 卡则 B 满则 C 满
- 文本安全三层：扩展名白名单 + NUL 嗅探 + UTF-8 校验
  （二进制不入库，skipped_binary 独立计数不算失败）
- 删除面：walk 后 state 有而盘上无的文件，按 chunk_count 全删
- sync_state.json 原子写（tmp + rename）

## 文档抽取（reader.rs + ocr.rs，reader_rs 血统）

- TextUnit/split_markdown/200 行 part/ATX 标题分节/围栏不分节：
  与 reader_rs 完全同构（注释明说 same contract）
- 差异：OCR 缓存 know-mcp 自持（KNOW_OCR_CACHE_DIR 或
  %LOCALAPPDATA%/know-mcp/ocr-models，不与 reader 共享），
  模型走 ppocr-rs 原生 HF 源（无 reader 的三级镜像回退）
- [reader] 配置段控制 enabled/ocr/images 三档

## 检索（search.rs）

- **auto 模式路由启发式**：标识符样 token（含 _ 且 >3 字符 / 驼峰 /
  带数字的分段词）或 CJK 占比 ≥ 50% → keyword（FTS 精确 token 胜过
  嵌入）；否则 hybrid。单测钉住：ZVecInitialize/CVE-2024-1234/中文 →
  keyword，自然语言英文 → hybrid
- path_filter 是**后过滤**（over-fetch 后 retain），大小写不敏感子串
- Hit 带 start_line/end_line/snippet（500 字符截断），
  配合 read_file 取精确上下文

## rdg-mcp 视角

- reader_rs 无向量面；know-mcp 展示了「reader TextUnit 进 chunk →
  embed → hybrid 检索」的完整嫁接方式（分节即分块的预处理层）
- auto 模式路由、over-fetch + 后过滤、fingerprint 重建闸、
  确定性 pk 幂等 upsert——这四件是检索面 MCP 的通用模式
- 若 rdg-mcp 保持纯 reader 封装（无索引），本文的大半不适用；
  但「--filter 与 path_filter 的分层裁剪」思想相通
