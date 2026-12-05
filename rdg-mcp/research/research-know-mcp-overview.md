---
name: research-know-mcp-overview
description: know-mcp 源码研究总览：本地代码+文档混合检索 MCP server 的架构、workspace、三消费形态与性能基线（第 1/4 篇）
project: rdg-mcp
status: done
tags: [research, know-mcp, mcp, rust, hybrid-search]
---

# know-mcp 研究总览（第 1/4 篇）

> 源仓：D:\repos\know-mcp（2026-11-27 快照，v0.1.0，Apache-2.0）。
> 研究日期：2026-12-05。目的：rdg-mcp（reader 的 MCP 封装）的**直接先例**——
> know-mcp 已示范「reader_rs 血统内嵌进 MCP server」的完整形态。

## 定位

本地代码搜索 + 文档搜索 MCP server：对归档的代码仓库和文档做
关键字 + 向量语义混合检索，带行号读取，本地推理零外发。

核心架构链路：

walk → read → chunk → embed → store(zvec) → search(hybrid)

一次构建三种消费形态：

- MCP STDIO（know-mcp stdio，Claude Code 等本地客户端）
- MCP HTTP（know-mcp http，127.0.0.1:8765/mcp 多客户端共享）
- CLI 动词（know-mcp register 原生复制自身为 know-cli，
  MCP 工具一对一映射为命令行动词，--json 信封）

## workspace 结构（3 crate，约 5400 行）

| crate | 行数 | 职责 |
| --- | --- | --- |
| know-core（12 模块） | ~3200 | 引擎：chunker/ast_chunker/embed/zvec_store/sync/walk/reader/ocr/search/store/config |
| know-server（6 模块） | ~2100 | 入口：daemon/mcp/client/http/logging/main |
| test-support | 121 | 测试观测：with_phase 阶段时间预算断言 + [phase] 证据日志 |

## 关键设计决策（值得 rdg-mcp 抄的骨架）

- **桥进程极薄，daemon 持有一切**：MCP handler 只做参数校验 + 转发
  admin_request；模型、索引、store 全在 daemon。stdio 桥首调用自动拉起
  daemon（探测-拉起-等就绪，herdr 模式）
- **管理面是自研 JSON-per-line over TCP loopback**（非 JSON-RPC 库）：
  daemon 绑临时端口写 admin.port 文件（原子 rename），客户端读文件连接。
  弃 named pipes 的原因：interprocess crate 的 Stream 读侧在 .NET 客户端
  1ms 内发出数据的情况下 Rust 读侧挂 20s（实测判例）
- **索引懒加载**：daemon 启动毫秒级绑端口（不加载模型）；嵌入模型在首个
  索引/向量检索任务时才加载（一次性 30-60s）；索引 embedder 与查询
  embedder 分离成两个实例（搜索不等索引）
- **授权边界 allowed_roots**：read_file 走 canonical 路径白名单校验；
  manage_index add_root 只能激活边界内目录——MCP 面的安全模型

## 依赖与构建（比 reader_rs 重得多）

- zvec-rust 0.8.1（阿里 zvec 引擎 Rust 绑定，预编译库 vendor 进仓）
- llama-cpp-2 git rev 0364f5da（**必须**：crates.io 0.1.161 早于
  llama.cpp#30323 pooled embedding GPU 拷回 bug 的修复 PR #30445，
  历史元凶；升级勿退回）
- Qwen3-Embedding-0.6B Q8_0 GGUF（639,150,592 字节，validate_gguf 校验）
- rmcp 3.11（官方 Rust MCP SDK）：stdio + streamable HTTP 双传输
- 文档抽取全家桶与 reader_rs 同源同 rev：anydoc 0.2.4 / pdf-inspector 1 /
  hayro 0.7 / ppocr-rs d07857c3（OCR 缓存 know-mcp 自持不共享）
- 构建：Windows 需 CUDA 13.5 显式指定（系统 CUDA_PATH 12.9 炸 MSVC），
  source scripts/env.sh；KNOW_LIB_DIR 经 SetDllDirectoryW 注入 DLL 搜索路径

## 性能基线（CLAUDE.md 勿回退清单）

- 全量索引 14,729 文件 107 分钟（RTX 4060，GPU ~70%，嵌入吞吐物理下限
  ~60 万 chunks @ 92 chunks/s）；增量重扫 11 秒（mtime 快路径全命中）
- 嵌入吞吐守护测试地板 20 chunks/s
- daemon 单例：daemon.lock create_new 原子互斥（锁在模型加载前，
  输家秒退）；陈旧锁 PID 接管。Windows 判活必须
  WaitForSingleObject(0) 而非 OpenProcess（僵尸进程句柄可开）
- 冷启动 READY_TIMEOUT 300s（120s 实测不够）

## 篇目导航

- [[research-know-mcp-mcp-daemon]]：MCP 工具面、daemon 生命周期、CLI 动词
- [[research-know-mcp-index-pipeline]]：分块/嵌入/存储/增量同步/检索
- [[research-know-mcp-pitfalls]]：实测踩坑判例（通道死锁/zvec flush/GPU 空转）
