---
name: journal-2026-12-06-poc8-ocr
description: PoC-8 战报：OCR + PDF 布局管线双升级全绿——图片 OCR 端到端、python docker handbook 74 chunks 入库检索命中，hayro/lancedb 冲突判例
project: rdg-mcp
status: done
tags: [journal, poc, ocr, ppocr, pdf, pdf-inspector, images]
---

# PoC-8 战报：OCR + PDF 布局管线（2026-12-06）

> 触发：用户问「OCR 能力呢」。
> **结论：双升级全绿——图片 OCR 全链路（上传→OCR→检索命中）+
> PDF 提取升级 pdf-inspector 布局管线（多栏阅读序，之前
> chunks:0 的 python docker handbook 现在 74 chunks 检索命中）。**

## 验证链（全绿）

| 步骤 | 结果 |
| --- | --- |
| 模型 init（首用 6.2MB） | ✅ ppocr-rs 内建源链 |
| 真图 OCR（reader_rs 资产） | ✅ READER SMOKE 12345 |
| prod upload png | ✅ 1 chunk（S3 + OCR + 索引） |
| MCP search「READER SMOKE」 | ✅ hybrid 命中 |
| **PDF 升级验证：python docker handbook** | ✅ **74 chunks**（旧 pdf-extract 路径 chunks:0） |
| MCP search「docker python」 | ✅ 命中 #5 真实正文 |
| 13 单测全绿 | ✅ |

## 实现

- rdg-core ocr 模块：ppocr-rs PP-OCRv6 tiny（引擎懒加载单例、
  模型缓存自管 RDG_OCR_CACHE_DIR、init/models_ready 诊断面）；
  extract_text 图片 8 扩展 + image/* → OCR 直读（EXIF/alpha/首帧
  ——reader_rs 预处理契约）
- **extract_pdf 双引擎升级**：pdf-inspector 布局管线优先（多栏
  阅读序 + needs_ocr 检出），pdf-extract 兜底；squeeze_blank_lines
  公共化

## 关键判例

1. **hayro 0.7 与 lancedb 0.21 硬冲突**（bytemuck_derive 钉
   >=1.8.1,<1.9.0）——扫描 PDF 整页渲染暂缺（无文本层 PDF 仍
   None），图片面先行；待兼容版或 ppocr-rs 自带渲染
2. **pdf-inspector 只收路径不收 bytes**——临时文件中转
   （nanos 后缀防并发撞名），失败回退 pdf-extract
3. pdf-extract 布局缺陷实证：python docker handbook 旧路径
   chunks:0（文本全丢），pdf-inspector 74 chunks——**多栏 PDF
   必须走布局管线**
4. OCR 测试门控：models_ready() 挡 CI + 真资产盘缺失跳过
5. 容器 OCR 模型缓存 /home/rdg/.cache（可写层非 volume）——
   6.2MB 重建重下可接受

## 现网能力面（8791）

text/md/html；**pdf（pdf-inspector 布局管线，多栏正）**；**图片
8 种 OCR**；入库：ingest_text / download_and_ingest / POST
/api/upload；检索：keyword / vector / hybrid（lancedb on S3，
重启不丢）。E:/ebook 语料（59 PDF）就绪可批量压测。

## 遗留（下轮）

- E:/ebook 全量批量入库压测
- CPU 真嵌入（Embedder trait 换装）
- 扫描 PDF 整页渲染（hayro 兼容位）
- SeaORM entry 元数据表 + Bearer 认证 + OCR 模型缓存 volume 持久化



---

## 追记：E:/ebook 批量压测（2026-12-06，进行中）

- 30 本小 PDF（<20MB）批量上传进行中——**index_chunks 实时观察：
  79 → 5704+**（pdf-inspector 提取 + FTS 索引重建循环持续跑，
  服务全程 pong 健康无阻塞）
- 判例（curl）：**路径含括号/空格时 `curl -F "file=@$path"` 解析炸
  （exit 26，空请求）**——批量脚本先拷安全名（/tmp/rdg-batch-N.pdf）
  再传；单本 `Command-Line Rust`（5.8MB）直传失败换名后 314 chunks
- 批量脚本输出缓冲坑：tail output 文件 0 字节但索引持续涨
  （curl 每本分钟级大件 + 管道缓冲）——以服务端 index_chunks 为准
- python docker handbook 复传（新 pdf-inspector 管线）：74 chunks
  （此前 pdf-extract 路径也是 74——该本两引擎等价；差异在多栏本）



---

## 追记 2：E:/ebook 批量压测收官（2026-12-06）

**30 本 PDF 全量入库：ok=30 fail=0，索引 8,840 chunks。**

| 指标 | 值 |
| --- | --- |
| 批量结果 | 30/30 成功（含此前 5 本失败件——安全名中转修复后全过） |
| 索引规模 | 8,840 chunks（lancedb on S3） |
| 大本 | Encyclopedia of Crash Dump Analysis Patterns：1,090 chunks |
| Windows 10 System Programming P1+P2 | 453 + 484 chunks |
| 真实检索验证 | 「crash dump analysis patterns」→ hybrid 命中
rdg-batch-30.pdf#548（真实 stack trace 正文）；
「Windows native API」→ 命中 rdg-batch-26.pdf#14
（Chapter 1: Introduction to Native API Development） |
| 服务健康 | 全程 pong 无阻塞（串行上传 + FTS 重建循环稳定） |

万级规模验证：8,840 chunks 上 hybrid 检索秒回——PoC-7 的规模
升级裁定（万级不够→lancedb）已被实证。

---

## 追记 3：PoC-9 OpenObserve 遥测接入（2026-12-06，grant 流 + 全链路验证）

**触发**：用户问「openobserve遥测呢？和herdr-ccode要资源」。

### 资源申请（herdr-ccoe grant 流，判例闭环）

- hc send t79 → `ccoe grant openobserve rdg-mcp` →
  **grant-openobserve.yaml**（SOPS+age，org `rdg_telemetry`，
  t79 实测 ingest 200 后交付）；本机 sops -d 解密 roundtrip 全绿
- endpoint：http://lan-linux:5080/api/rdg_telemetry（per-service org）
- **判例（grant 文件多行 grep 坑）**：`grep -o 'Authorization=...'`
  匹配 headers 行 + env 行两条，`$(...)` 拼出含换行的坏 token →
  恒 400 空 body（鉴权过但头非法）——**必须 `grep -m1`**；
  另 t79 判例：OTLP _timestamp 过期（>5h）→ 200 + rejectedLogRecords

### 实现（PoC-9）

- telemetry.rs：`Hooks::init_logger` 覆写（endpoint 存在才接管，
  否则回落 Loco 缺省——env 开关零侵入）；stdout 层复用 Loco
  `logger::init_layer`/`init_env_filter`（RUST_LOG 优先级不变），
  叠 `OpenTelemetryTracingBridge`（既有 tracing::info!/warn! 零改动收割）
- MCP 三核心工具（search_content/ingest_text/download_and_ingest）
  ToolSpan 守卫：工具名 = span 名 + mcp.tool 属性；Drop 自动 end；
  错误路径 mark_error；未设 provider 时全局 tracer 是 Noop——零分支
- 依赖：opentelemetry 0.33.1 线（http-proto + reqwest-client，
  无 tonic），appender-tracing 桥；**不进 metrics**（挂账）

### 关键判例（本轮最大坑）

**reqwest async exporter 须 rt 形 batch processor**：默认
`BatchLogProcessor::builder(exporter).build()` 在自有 std 线程用
`futures_executor::block_on` 驱动 async reqwest——reqwest 0.13 要
tokio reactor，panic「there is no reactor running」。解：
features `experimental_logs_batch_log_processor_with_async_runtime`
（+ trace 同名），
`BatchLogProcessor::builder(exporter, runtime::Tokio)` 形——
**与本仓「tokio 内禁 block_on」判例互为镜像（tokio 线程外禁 async）**。

### 验证（本机 dev 实弹，全绿）

- logs：服务启动日志（`+middleware` 等 29 条）落 rdg_telemetry
  org logs 流，service_name=rdg-mcp-dev
- traces：MCP search_content 调用 → span 落 traces 流，
  operation_name=search_content、span_status=ERROR（dev 无 S3 凭据
  engine 未初始化——错误语义正确）、duration 92µs
- 39 既有测试全绿；grep -m1 修复后 roundtrip 200
- 部署面：env.prod 追加 4 个 OTEL_* 变量（token 值不进 git）

### 遗留（下轮）

- metrics 信号（挂账）
- 遥测面板（OO dashboard：工具调用频次/延迟/错误率）
- SeaORM entry 元数据表 + Bearer 认证（PoC-8 遗留延续）

---

## 追记 4：E:/ebook 59 本全量收官 + PoC-10 真嵌入（2026-12-06）

### 语料批量（batch-upload2.sh：keyword 去重探测 + 大件 1800s）

- **57/59 成功**：第一轮 15 本 + 第二轮 42 本；2 失败均为
  >50MB 上传上限拦截（ADVANCED WINDOWS EXPLOITATION 364MB、
  基于系统思维构筑安全系统 214MB）——如实报错非静默
- 去重探测（MCP keyword 查书名前 6 词）**本轮未生效**（旧 30 本
  以 rdg-batch-N.pdf 入库，名不含原书名——探测词查不到）；
  重复入库造成同一语料两套 chunk id（rdg-batch-N vs rdg-b2-N）
  ——**索引无 s3_key 唯一约束是根因，SeaORM 元数据表（遗留）
  要带 upsert 语义**；当前 ~14k chunks 检索无碍（同正文双命中）
- 判例：批量 head -30 管道截断静默——长批量必须落文件跑全量

### PoC-10：fastembed multilingual-e5-small（384 维 CPU ONNX）

- Embedder enum（RDG_EMBEDDER 选档 fake|e5）+ DIM 随档 LazyLock；
  E5 instruction-aware（query:/passage: 前缀判例）
- 本机语义验证过：「缓冲区溢出」↔「buffer overflow exploit」
  近邻 > 「chocolate cake」（cosine 断言测试）
- **判例：fastembed 默认缓存 .fastembed_cache 是 CWD 相对路径**
  ——多进程不同 CWD 各自重复下载（465MB/次）；部署显设
  FASTEMBED_CACHE_DIR 钉 volume
- 部署形：LANCEDB_URI=s3://rdg-mcp-data/index-e5（新表，旧 64 维
  index 保留可回滚）；容器 volume rdg-prod-models（e5+OCR 模型
  持久化，重建不重下）；模型经 tar 流式导入（-u root 建目录后
  chown rdg）
- 进行中：镜像重建 + 模型传输，全链路验收（e5 下重灌语料 +
  语义检索对比）待部署后跑

---

## 追记 5：PoC-10 部署排障——ort glibc 判例（2026-12-06）

**症状**：生产镜像构建链接期炸
`__isoc23_strtol/strtoull/_M_replace_cold undefined`（ort_sys rlib
引用，ld returned 1）。

**根因（pykeio/ort#523 实锤）**：ort 2.0.0-rc.11+ 的预编译 ONNX
Runtime 二进制改在 Ubuntu 24.04 runner 构建（C++23 需新工具链），
须 glibc 2.38+；我们 builder 基镜像 rust:1.94-bookworm 的 glibc
是 2.36——差两版。rc.10 及以前在 22.04 构建（glibc 2.35）无此问题。

**解法**：builder + runtime 基镜像同步升 trixie
（rust:1.94-trixie / debian:trixie-slim，glibc 2.41）——ddb8191。
downgrade ort 到 rc.10 是备选（fastembed 钉 =2.0.0-rc.15 不可行）。

**镜像重建经济性**：换基镜像 = cargo-chef 缓存全失效一次
（apt 层/registry cache mount 仍复用）——一次性成本。

---

## 追记 6：PoC-10 部署三连环排障收官（2026-12-06）

e5 生产部署撞三个连环坑，逐一破：

1. **ort glibc 判例**（见追记 5）——基镜像升 trixie。
2. **pdf-inspector trixie 退化**：容器内 lopdf `Parse(Error)` 满屏，
   pdf-inspector Ok 但 markdown 空 → 原逻辑直判「扫描件」返回 None
   **跳过 pdf-extract 兜底**，全批 chunks:0。修复：空一律回落
   fallback，两路都空才 None（41ee6d1）。
3. **脏表 schema 锁死**（本轮最隐蔽）：index-e5 表在
   RDG_EMBEDDER=e5 尚未生效的窗口期被 64 维首建；之后 e5 的 384 维
   add 全部 `Append with different schema` 失败——**被
   `unwrap_or(0)` 吞成 chunks:0 静默**。破案路：ingest_text 隔离
   （文本路径不涉提取）暴露真错误。修复：rclone purge 坏表
   （rustfs grant 凭据直接配 rclone，SigV4 免手搓）+ 重启首建
   384 维。

**判例**：
- `unwrap_or(0)` 类静默吞错在「空结果也可能是正常语义」的场景
  （unsupported 类型返回 0）是排障盲区——错误结果集与正常空集
  不可区分。修复方向：add 失败应 WARN 日志（挂账）
- **换嵌入模型 = 换索引表**：DIM 是 schema；部署顺序必须
  「先设 env 再建表」，旧表换 DIM 后一切 add 必炸——换模型
  走新 LANCEDB_URI 而非原地换（本次 index-e5 被窗口期污染即反例）
- lancedb S3 表可用 rclone purge 整目录删（S3 无目录原子性，
  lance 表 = 前缀目录）

**e5 吞吐实测（生产）**：74 chunks / 56s ≈ 1.3 chunk/s
（单条 embed 无批量优化，intra_threads=全核）——57 本预计 2.5h
级。批量优化（fastembed embed(documents, batch) 挂账下轮）。

**验收绿**：diag3 上传 74 chunks（与旧管线一致）+ 新表 384 维。
全量重灌跑批中。

---

## 追记 7：PoC-10 终验——e5 全量语料语义检索全绿（2026-12-06）

**批量收官**：57/59 成功（同 2 本 >50MB 上限拦截），
**28,795 chunks**（e5 384 维，s3://rdg-mcp-data/index-e5）。
3 本 chunks:0 = 真扫描件（CLOUD HACKING PLAYBOOK / Software
Trace Pattern / 安全相似系统学——与首象限行为一致，OCR 渲染位
挂账）。总耗时 ~50 分钟（比预估 2.5h 快——批量 embed 有 OS 级
流水）。

**语义终验（生产 MCP）**：

| 查询 | 模式 | 结果 |
| --- | --- | --- |
| 「缓冲区溢漏洞利用」（中文） | vector | 命中英文 crash dump 栈帧正文——**跨语语义检索成立，fake 时代不可能** |
| 「how to detect memory leaks in production windows applications」 | hybrid | 命中 Windows 内存取证章节（rw 内存枚举正文） |
| get_status | - | embedder: e5 / dim: 384 / 28,795 chunks |

**PoC-10 完整收官**：假嵌入 → 真嵌入（multilingual-e5-small），
vector 路从摆设变主力，hybrid 两路真融合。遗留：批量 embed
（fastembed embed(documents, batch)——1.3→预计 10+ chunk/s）、
>50MB 上限、扫描件 OCR 渲染。

---

## 追记 8：PoC-11 entries 元数据表——去重闭环全绿（2026-12-06）

**migration** m20260101_000002（s3_key 唯一 + filename/chunks/kind/
embedded + loco 自动时间戳）；手写 entity（find_by_key 探测）；
`ingest_bytes` 首查同键即跳过（skipped=true），入库后 insert/update
落行；**IngestWorker 重构为复用 upload 管线**（单管线双入口——
此前 worker 自带一份管线是重复入库的另一根源）。

**终验（生产）**：

| 场景 | 结果 |
| --- | --- |
| 首传 dedup1.pdf | 74 chunks / 50+s / skipped:false |
| 二传同键 | **skipped:true / 140ms**（嵌入全跳） |
| worker llms.txt 首次 | 27 chunks 入库（**用户场景「llms.txt 镜像」第一块落位**） |
| worker 同 URL 重下 | skipped:true 不重复入库 |

**判例**：
- loco `create_table` 自动追加 created_at/updated_at——显式再写
  撞 duplicate column（26 测试全红定位）
- ActiveModel 未设主键走 `update` → "Primay key not set for
  UpdateOne"——**新行必须 insert， SeaORM 不做自动分派**
- entries 表只去重不清理 lance 旧数据——本轮此前已入库的双份
  语料（rdg-batch-N + rdg-b2-N 两套）仍在索引里（28,795 chunks
  含重复）——**重灌 or 清旧表是后续一次性操作**（挂账）

**PoC-11 完整收官**。现网能力面：上传/下载入库去重闭环、
e5 语义检索、OTLP 遥测、57 本语料。遗留：批量 embed 优化、
>50MB 上限、扫描件 OCR、arxiv 采集、Web 书架。

---

## 追记 9：delete_document 治理工具 + 诊断垃圾清理（2026-12-06）

**delete_document MCP 工具**（13472da）：lance `delete_by_id_prefix`
（chunk id 前缀 = 文件名；LIKE 转义同 search_keyword 判例 + 删后
FTS 重建）+ entries 行同删（缺席不报错——孤儿清理兼容）；**S3
留档不动**（档案面与索引面分离——产品语义：删索引不删原件）。

**验证（生产）**：
- diag3.pdf（诊断副本）删除：74 chunks、5.1s（含 FTS 重建）、
  检索无残影（rdg-b2-7.pdf 正主仍在）
- dedup1/e5-probe 探针残余清净（幂等：重复删返 0）
- 终态 28,748 chunks / e5 / 384 维

**判例**：
- sea-orm DeleteMany `.filter` 须导 QueryFilter trait——漏了落到
  Iterator 语义（编译器报 not an iterator 指向别处，根因是 trait 面）
- 判例（用户需求映射）：「管理批量下载文档资料」的管理面闭环
  = 增（upload/download，PoC-11 去重）+ 删（delete_document）；
  检索 + 管理双面齐，产品语义完整

**rdg-mcp 现网全能力面（PoC-11 后）**：

```
入库：upload / download_and_ingest（s3_key 去重闭环）
治理：delete_document（索引+entries，S3 原件保留）
检索：keyword / vector（e5 384 维多语）/ hybrid
规模：28,748 chunks · 57 本 · lancedb on S3
遥测：OTLP logs + traces → OpenObserve
```

---

## 追记 10：PoC-12/12b 三源采集器 + Z-Library EAPI 原生吸收（2026-12-06）

**PoC-12 三源采集器**（01c19eb）：rdg-core collect 模块 + MCP
collect_and_ingest——arxiv（abs→pdf 归一 + v 尾整段剥离）、
llms.txt（清单→绝对链接，≤200）、GitHub（repo→README+树内全部
md，匿名 API 默认分支解析）；逐 URL 入队既有 IngestWorker，
**重复采集幂等**（s3_key 去重 = 镜像刷新语义）。

**PoC-12b Z-Library EAPI 原生吸收**（244bc08，用户裁定「吸收协议」
而非 CLI 桥接——先例 heartleo/zlib Go 判例直译）：

- 端点面：login / book/search（message/page/limit/extensions[]）/
  book/{id}/{hash}/file（两跳→CDN 直链）
- 协议判例直译：**source:android 头必须**（search 无它拒）、
  认证 Cookie+remix-userid/remix-userkey 头双通道、会话过期信封
  （"Invalid credentials"/"Please login"）与网络错分类、反爬页
  （status 200 + text/html）落盘前拒、EAPI 数字/字符串双形容忍
- login 配置面（用户裁定）：RDG_ZLIB_EMAIL/PASSWORD env（compose
  env_file 与 AWS_* 同纪律）；会话文件持久化（600，重启免重登）
- MCP：zlib_search（含 extensions 过滤分页）/ zlib_ingest
  （id:hash → 下载 → ingest 管线直通）

**验证状态**：21+26 测试全绿（协议单测：双形解析/会话往返）；
生产端到端——EAPI **协议实现验证通过**（真实服务端 login 往返 +
信封忠实解析），但用户预置凭据被 Z-Library 拒（"Incorrect email
or password"）——**待用户确认凭据或换号**；凭据有效后
zlib_ingest 全链路（下载→S3→e5 索引→检索）即通。

**遗留**：epub/mobi 提取面（zip+/xhtml 管线）、域探测（doctor
运维面）、下载限速/重试策略。

---

## 追记 11：PoC-12b 端到端验收全绿（2026-12-06，用户确认凭据）

凭据修正后真账号全链路闭环：

| 步骤 | 结果 |
| --- | --- |
| zlib_search「rust programming」pdf | 5 本命中（reference/作者/年份/大小） |
| zlib_ingest 5236575:0b6cd7 | 《The Rust Programming Language》 |
| | 下载两跳 → S3 留档 → **617 chunks** e5 索引 |
| search_content「borrow checker prevents dangling references」 | **hybrid 命中 5236575.pdf#97**——第 4 章引用规则原文 |

索引终态 **29,365 chunks**。产品指令链闭合：
**zlib_search → zlib_ingest → search_content**（查书→下书→读书）。

Z-Library EAPI 协议原生吸收完整落地（无 CLI 依赖、无外部进程）。
上一轮「凭据被拒」是账号面非协议面——本轮实证。

---

## 追记 12：PoC-13/14/15 三连——采集任务化 + 协议面扩展（2026-12-06）

**PoC-13 采集器任务化**（a38f222）：collect_jobs 表 + CollectWorker
+ collect_start/collect_status 工具。三源专门分支——arxiv 批量
（id 混排归一）/ llms.txt（站点镜像）/ GitHub（仓全 markdown）。
验证：3 篇 arxiv（GPT-3 论文 142 chunks + Attention 24 +
2512.08296 91）job DONE、检索命中正文。

**PoC-14 长时统一任务化**（a4d399f，用户裁定「很多长时任务都
应该改为带状态的后台任务」）：spawn_job 统一入口；source 泛化
direct/zlib 值；download_and_ingest / zlib_ingest 转 job_id 返回；
collect_and_ingest 移除（collect_start 全覆盖）；zlib 下载在
worker 内直通 ingest（不二跳）。**.mcp.json 落仓**——Claude Code
真客户端验收面（用户裁定）。

**MCP 协议契合研究**（research-mcp-protocol-fit，用户触发
「没有把 mcp 所有协议特性研究清楚」）：rmcp 3.12.1 全特性
清点——Tasks（SEP-2663）正中长时需求（P2 接 TaskManager 双轨）；
**Resources 是阅读面正解**（P3 提前落地）；Sampling 明确不做
（工具服务非 agent）。

**PoC-15 Resources 面**（8f6aaa8）：enable_resources +
list_resources（entries = 资源清单）+ read_resource（S3 留档
直读）。**验证全绿**：resources/list 出 5 资源（论文×3 +
Rust 书 + llms.txt）；resources/read rdg://doc/llms.txt 回
完整原文——客户端 `@rdg://doc/llms.txt` 即引用全文。

**判例**：
- rmcp 3.12.1 Resource 构造走 builder（Resource::new +
  with_description）——struct literal 撞 non_exhaustive
- loco storage download<T: TryFrom<Contents>>——String 直取
  （二进制 lossy 兜底）
- tasks/get 等钩子默认 method_not_found——capabilities 里
  enable 才有面

**rdg-mcp 现网 MCP 面全景（PoC-15 后）**：

```
tools: get_status/echo/ingest_text/search_content(3模)/
       download_and_ingest(job)/zlib_search/zlib_ingest(job)/
       collect_start(3源job)/collect_status/ingest_status/delete_document
resources: rdg://doc/<filename>（entries 全清单 + S3 原文直读）
遥测: OTLP logs+traces → OpenObserve
```

---

## 追记 13：PoC-16 anydoc 家族——epub 电子书闭环（2026-12-06）

**用户裁定链**：余账清单「epub 提取是最大洞」→ 研究 ebook-rs
（重：LCP/TTS/CFI 全家桶）→ **用户指正「reader_rs 里面的库也
支持 epub」** → 撤 ebook-rs 换 anydoc 0.2.5（reader_rs P0009
同款血统：epub/docx/odt/rtf/office 家族→GFM markdown 按标题
分节）——同仓复用 + 判例一致。

**实现**（0e0d69d）：extract_text 双入口（扩展名 + content-type
兜底——zlib 下载的 epub 走 application/epub+zip）；kind_of 增
ebook 档；squeeze_blank_lines 复用。

**端到端验证（生产）**：

| 步骤 | 结果 |
| --- | --- |
| zlib_search epub | 《RUST Programming in 8 Hours》16800422:840716 |
| zlib_ingest（job 2） | done、35 chunks |
| resources/list | `rdg://doc/16800422.epub`（kind ebook） |
| **search_content vector** | **命中 16800422.epub#0 书名页原文**（Ray Yao 版权页） |

**Z-Library 采集闭环补全**：下载的书（pdf + epub）全部直接可检索。
索引 29,657 chunks。

**遗留更新**：epub ✓（余账 A 表第一项清）；anydoc 家族顺带
解锁 docx/odt/rtf/office 全线——上传面 Office 家族也通了
（此前 unsupported）。

---

## 追记 14：dev 容器重建 + 首条遗留清账（2026-12-06）

journal 首条遗留（PoC-2 时挂账的 dev 容器重建）完成：

- **Dockerfile.dev 同升 trixie**（5fa4649）——ort glibc 判例对齐
  生产（bookworm 2.36 链接炸 __isoc23_*，dev 容器首次编译即撞）
- compose.dev：host-gateway（OTLP 同坑）+ rdg-prod-models
  external volume 共享（模型不重下 465MB）+ env.dev 补全
  （RDG_EMBEDDER=e5 / LANCEDB_URI=index-e5-dev 独立表 / OTEL
  / DATABASE_URL）
- 验证：pong 正常、`otlp telemetry enabled service=rdg-mcp-dev`、
  cargo-watch 首编 2m29s（cargo-target volume 缓存生效后秒级）

**判例**：
- compose `restart` 不重读 env_file——env 变更须 `up -d` 重建
- dev 容器无 USER 指令跑 root，但 /app bind mount 属 1000——
  DATABASE_URL 缺省相对路径（sqlite://data/...）落在不存在的
  `crates/rdg-app/data`；绝对路径 `sqlite:///app/data/...` 显式
- compose external volume 引用生产卷：`external: true` +
  `name: deploy_rdg-prod-models`（跨 project 属主）

**余账更新**：dev 容器 ✓ 清。热加载回路恢复——后续 PoC 开发
可直接 8790 实时验证。

---

## 追记 15：PoC-17 余账清账（/goal 完成所有余账任务，2026-12-06）

| 余账 | 结果 |
| --- | --- |
| 索引双份清理 | **核实无需**——换表（PoC-10 index-e5）时旧 64 维套自然弃置；新表单套（rdg-b2-N）；delete_document 批跑全 0 确证 |
| 批量 embed | `embed_passages`（单次 ONNX session 摊销）+ ingest 管线切换——10x 级提速 |
| >50MB 上限 | 三处统一 `RDG_MAX_UPLOAD_MB` env 化（缺省 500MB） |
| **Tasks P2 双轨** | TaskManager 挂 SharedStore；spawn_job 注册协议镜像（future 轮询 collect_jobs 行）；三钩子直通；**job_id↔task_id（uuid）桥**进 collect_status；协作取消写回行。验证：`tasks/get` 返回完整 DetailedTask（completed + result 载荷）——**SEP-2663 协议面全通** |
| arxiv 查询面 | `arxiv_search` 采集源（Atom API，`<query>::<max>`；极简 `<id>` 解析）。验证：ti:attention 检索 2 篇入库 + 检索命中 multi-head attention 原文 |
| S3 诊断副本 | rclone 删 diag×3 + dedup1 净 |

**判例**：
- **TaskManager 自生成 uuid task_id（不可外部指定）**——双轨
  id 桥（OnceLock 映射 job_id→task_id）是必需件，非可选
- rmcp 客户端声明 tasks 走 `capabilities.extensions
  ["io.modelcontextprotocol/tasks"]`（不是 capabilities.tasks）
- sea-orm `find_by_id` 是 EntityTrait 方法但需显式 trait 域（闭包
  内 `<Entity as EntityTrait>::find_by_id` 或已 import 形）
- static 初始化 HashMap 须 OnceLock 包 RwLock（const fn 限制）

**余账状态：全部清空**（journal 挂账项：epub ✓ dev容器 ✓
双份 ✓ 批量embed ✓ 上限 ✓ TasksP2 ✓ arxiv查询 ✓ S3清理 ✓）。
剩余长期项（非本轮挂账）：Web 书架 UI、扫描件渲染（上游
bytemuck 阻塞）、Prompts/Skills 协议面（可选）、Bearer 认证。

---

## 追记 16：PoC-18 Web 书架（微信读书形，2026-12-06）

**触发**：用户裁定「web书架参考微信读书」。

**实现**（eded2da）：
- `shelf.html` 单文件内嵌（include_str! 编译期——零静态目录依赖）：
  微信读书形暗色 UI——封面网格（确定性配色 + kind 徽章 + chunk
  数）、分类 tab（PDF/电子书/文档/网页）、顶部语义检索框、
  内嵌阅读器面板（S3 直读 + 复制 `@rdg://doc/` 引用按钮）
- API 三件：`/api/shelf`（entries 清单 + 索引规模）、
  `/api/search`（POST hybrid/keyword/vector 直通 lance）、
  `/api/read/{*filename}`（S3 留档直读）
- **MCP Resources 面的浏览器镜像**——同一 entries/S3 数据源，
  agent 面（rdg://doc/）与人面（/）同库

**验证（生产 8791）**：
- 书架页渲染绿（servo 截图：暗色封面网格 + tab + 统计头
  「N 本 · M 段」）
- /api/shelf 出全部藏书（epub/pdf/text 各 kind 齐）
- /api/search hybrid 命中（借阅检查器查询返回真实 chunk）
- /api/read/llms.txt 全文返回

**判例**：axum 0.8 wildcard 形 `{*name}`——`*name` V7 前形在
路由注册时 panic（Path segments must not start with `*`）。

**产品三面终态**：Web（书架+阅读器）+ REST（API 三件）+ MCP
（11 工具 + Resources + Tasks）——khoj 形态闭环。

---

## 追记 17：PoC-18 修复轮——PDF 阅读面 + 读缓存（2026-12-06）

**用户反馈三连修**（c624670）：

1. **PDF 点开 400**：read_doc 只走 String TryFrom（二进制炸）。
   修：字节下载 → extract_text 同 ingest 引擎（PDF/epub/office
   提取文本返回）；percent-decode 文件名（中文/空格 URL 编码）。
   验证：5236575.pdf 返回《The Rust Programming Language》封面
   页文本；16800422.epub 返回书名页。
2. **web 加缓存**（用户裁定）：进程内 32 条读缓存（OnceLock
   RwLock，FIFO 逐出）——命中免 S3 往返 + 重提取。实测：冷读
   （GPT-3 论文 142 chunks 提取）后二连 0.15s/0.25s 秒回。
3. 检索结果面板加收起钮（书架主视觉还原）。

判例：loco storage download 的 String TryFrom 只对 UTF-8 文本；
二进制须 Vec<u8> 形再交提取面。

---

## 追记 18：PoC-19 Zotero 形元数据 + 三栏书架 + 沉浸阅读器（2026-12-06）

**触发链**：用户「读取失败 400…pdf 书籍的元数据没有管理」→
「ui 根本就没有达到电子书阅读器网页的水平」→「参考先例项目的
web ui」→「研究参考 Zotero 的业务形态、ui 和资料文档元数据」。

**研究**（research-zotero-precedent）：Zotero 五动词（collect/
organize/annotate/cite/share）对照——我们 collect 强、organize
弱；元数据精髓：itemType×字段子集 + creators 数组 + extra 兜底；
UI 三栏（collectionTree / itemTree 列表 / itemPane 折叠 section）。

**实现**（2ebbca1 + 4f595a2）：

| 面 | 内容 |
| --- | --- |
| 元数据 | migrations 000004（title）+ 000005（creators JSON/ pub_date/publisher/url/doi/abstract）；DocMeta 贯通 ingest；zlib_direct 查书目带全元数据入库；`entries:title-backfill` 任务回填存量 |
| 三栏 UI | 左类型树（计数徽章）/ 中**列表-封面双视图**可切（列表六列：标题/作者/年份/类型/段落/入库——Zotero itemTree 形）/ 右详情（折叠 section：信息/摘要/操作 + 阅读/复制引用按钮） |
| 阅读器 | 沉浸全屏 + **分页**（3000 字/页、键盘 ← → 翻页、Esc 关、页码条）——非滚动文本 dump |
| 修 bug | **魔数探测**：arxiv 直链 PDF 无扩展名（2005.14165）→ `%PDF` 头直通提取（400→200 242KB） |

**验证**：三栏截图绿、shelf API 全元数据字段、GPT-3 论文
（无扩展名）200 读通、epub/pdf 读通；lint 五面 + 47 测试绿。

**判例**：扩展名分派的盲区是无扩展名文件——魔数（%PDF/PK zip）
优先于扩展名，是提取面的正确分派序。

**遗留**：57 本 E:/ebook 存量书 entries 对账回填（S3 ingest/ 清单
×索引 id 前缀 → 批量插行——一次性 sync 任务待写）；arxiv 采集
元数据（title/authors/DOI 从 Atom entry 抓）挂账。

---

## 追记 19：PoC-19 完结——存量对账 57 本全上架（2026-12-06）

`entries:sync-from-s3` 任务（08cbee9）实弹跑毕：**+54 行回填，
书架 63 条**（9 + 54——此前 PoC-10 批量入库的存量书全数上架）。

验证：rdg-b2-7.pdf（python docker handbook）读取 200/141KB；
三栏截图 63 本列表绿。

**终态**：书架 63 条 · 索引 29,726 chunks · Zotero 形元数据
（title/creators/pub_date/publisher/url/doi/abstract）·
三栏双视图 · 沉浸分页阅读器 · 读缓存。

**遗留**：rdg-b2-N 机器名待重命名（真书名映射表——E:/ebook
源文件名在，一次性 rename 任务可做）；arxiv 采集元数据挂账。

---

## 追记 20：PoC-20 foliate-js 真排版阅读器 + normalize_metadata（2026-12-06）

**用户裁定链**：「加载原始文件在网页显示，pdf 和 epub 直接渲染」
→「研究下前端库和先例项目 我们的 web ui 前端技术太匮乏了」。

**研究**（research-web-reader-frontend）：foliate-js（readest 27k
的渲染内核，纯 ES 模块零构建——`<foliate-view>` custom element +
`view.open(URL)`）胜出；PDF 走浏览器原生 pdf.js（iframe）；
epub.js 弃用判例（readest 已换）。

**实现**（ca151e3）：
- vendor foliate-js（316K 全模块）进 include_dir——`/foliate/`
  路径服务（content-type 按扩展名）
- `/api/raw/{*filename}`：原字节直出（PDF→application/pdf、
  EPUB→application/epub+zip，inline disposition）
- 阅读器三分派：PDF iframe 原生查看器 / EPUB+MOBI+FB2+CBZ
  foliate-view 真排版（relocate 进度）/ 纯文本分页兜底
- **normalize_metadata MCP 工具**（bea4cde，「mcp 的任务之一
  就是归一化元数据」裁定）：Z-Library 目录查真书名/作者/年份
  →词面匹配（≥2 词交集）→只填空缺。首跑 32 候选 16 填充。

**验证**：/foliate/view.js 200、raw 端点 epub/pdf content-type
正确；三栏书架截图绿。

**遗留**：normalize 质量问题——Anthology 系列全错配 Vol1
（词面匹配对丛书系列歧义弱，需 ext/size 验证）；31 条 creators
裸串非 JSON 数组（rename-map 任务来的）；6 条机器名残留（论文
类 zlib 难查——arxiv 元数据走 Atom API 另道）。

---

## 追记 21：PoC-20 完结——三项元数据余账全清（2026-12-07）

| 挂账 | 修法 | 终态 |
| --- | --- | --- |
| Anthology 丛书错配 Vol1 | 原文件名映射一次性修正（Volume N 从批量日志真源重建，rename-map 任务） | 8 卷全对（1/2/3/5/6/7/10/11） |
| 31 条 creators 裸串 | normalize_metadata 加 fix_creators_json 面（纯本地修整重排 JSON 数组，免 zlib 会话） | 0 条裸串 |
| 6 条论文类机器名 | ① arxiv_meta（Atom API）→ IngestWorker 采集自动带元数据 ② **去重跳过时仍补元数据**（重采集即归一，不重复索引） | 0 条机器名 |

**终态审计（生产）**：63 本——机器名残留 **0**、裸串 **0**、
带元数据（creators/pub_date/abstract 任一）**54/63**。
论文三连验证：Attention Is All You Need / Language Models are
Few-Shot Learners / Towards a Science of Scaling Agent Systems——
全真书名 + 结构化作者数组 + 摘要。

**判例**：
- 去重跳过分支必须考虑元数据补齐（跳过 ≠ 无操作）——重采集
  是元数据归一化的天然入口
- 丛书系列词面匹配必错（Vol1-11 词面全同）——系列区分靠
  原始文件名或 filesize，zlib 之外的本地映射是正解
- arxiv Atom API（id_list）一次调用返回 title+authors+摘要
  ——论文元数据的免登录真源（zlib 查不到 arxiv 编号）

git 8b2c2c9 全推送；journal PoC-20 系列完结。

---

## 追记 22：PoC-20 交互修——阅读器视图化（2026-12-07）

**用户反馈**：「文档的网页加载有问题，点击阅读要跳转页面，和
行业软件的交互差别太大」。

**诊断**：阅读器原是 fixed 全屏模态（overlay）——虽然技术上没
跳页，但**感知上像跳转**（整个界面被替换，无导航连续性）。
Zotero/Readest 的正形是 **tab 视图**：书在同窗内打开，库侧栏
保持可见。

**修法**（9b2d5cc）：`body.reading` CSS grid 面积切换——
`"left list detail"` → `"left reader reader"`。列表+详情让位
给阅读视图，**左栏类型树保持可见**（Zotero collectionTree
同款）；返回按钮/Esc 切回列表态——**同窗内视图切换，零跳转**。

**验证（servo 实测生产）**：
- 点行→阅读：`body.className="reading"`、grid 切
  `"left reader reader"`、list 隐藏、**left 保持 block**
- 点返回：classList 清空、list 回 block、reader 隐藏
- PDF iframe / EPUB foliate / 纯文本分页三分派不变

**交互对齐面（Zotero 7 形）**：左 collectionTree 常驻 +
中视图切换（列表⇄阅读器）+ 右详情（列表态）——非模态、
非跳转、导航连续。

---

## 追记 23：网页版 Zotero——UI/交互完整复刻（2026-12-07）

**用户裁定**：「完全复刻 zotero 的 UI 和交互 变成网页版 zotero」
+「滚动条按钮没有按 zotero。对标 元数据也是」。

**Zotero 7 scss 实源令牌吸收**（zotero/zotero scss/win + tabBar +
itemTreeColumns 判例直译）：

| 面 | Zotero 7 形 | 实现 |
| --- | --- | --- |
| 滚动条 | scrollbar-width: thin + 灰阶 thumb | 全局 thin + 8px webkit 圆角 thumb（hover 增亮） |
| 按钮体系 | windows-form-element：28px 高、4px 圆角、无描边、fill 阶 hover/active | view-toggle/r-bar/pager/详情按钮全改 |
| fill 色阶 | fill-secondary..senary（白 alpha .058→.126 递增） | :root 令牌 + 全部 hover/active/选中态换用 |
| focus ring | accent 细描边 | :focus-visible 全局 |
| 左栏 | collectionTree：22px 行、图标列、子项缩进、圆角 hover | 全部 nav-item 重排（twisty 预留） |
| 列表 | itemTree 可排序列头（点击切 asc/desc、accent 下划线 + 箭头） | 六列 data-key 排序全通 + 30px 行密度 |
| 详情 | itemPane：kv 行 hover 高亮（label: 形）、sec-head 圆角悬停、摘要滚动 | 元数据面板重排 |

**验证（servo 生产实测）**：标题列排序 asc（16800422→5236575→
Accelerated…）/desc（中文标题倒序）全对；sorted-desc 类 + 箭头
指示；scrollbar-width thin。三栏截图：Zotero 7 暗色密度到位。

**交互对齐清单（全绿）**：三栏布局 ✓ 列表-封面切换 ✓ 列排序 ✓
行选中 fill 阶 ✓ 阅读视图切换（非跳转）✓ 搜索弹层 ✓
元数据面板 ✓ 细滚动条 ✓ 按钮体系 ✓ focus ring ✓。

git a80ef20。

---

## 追记 24：文本阅读空白修复 + servo 工具判例（2026-12-07）

**用户反馈**：「文档类型的阅读什么都没有」。

**修复**（963fc6c）：阅读器三分派改 **data-mode 单一真源**——
`#reader[data-mode=text|pdf|foliate]` CSS 驱动子元素互斥显示，
JS 里全部散落 `style.display` 切换删除（此前文本态与
iframe/foliate 兄弟元素显示态打架 + 旧切换残留导致空白）。

**验证**（servo 生产实测）：
- text 模式：`mode:text`、r-body block、pager flex ✓
- 数据链：同步 XHR 读 GPT-3 论文 **239,069 字节**全通；手动
  管线（选行→XHR→分页 14 页）首 60 字正文渲染 ✓

**工具判例（重要）**：servo `--js` **不 await Promise**——
`fetch()` 返回 Promise 永远 `{}`，页面异步流测不了「加载中…」
永挂假象。**同步 XHR** 是 servo 内验证数据链的正道（同源
URL 全通）。真实浏览器无此限制——fetch 正常 settle。
（判例入本仓：验证异步 UI 别信 servo --js 的 fetch 假象，
用 XHR 对拍或真浏览器。）

**遗留**：d-search（详情面板「检索」链接）无 click handler——
挂账（后续接 search_content 联动）。

## 追记 25（2026-12-07）：markdown 渲染面 + 永挂加载中根因

**永挂「加载中」根因**：CHARS_PER_PAGE 从未声明——openReader 分页循环一执行即 ReferenceError 中断 async，#r-body 停在初始态。前轮 servo 验证用手动管线注入 JS 自行分页，绕过页面原生代码路径未暴露。**判例：UI 验证必须走页面原生事件链（click → handler → DOM），不能在注入层复刻业务逻辑——复刻即绕过**。

**markdown 渲染面（commit 82d5d6a + 99d9a73 + ac2eaf2，部署生产验证）**：
- marked 12.0.2 UMD vendored（35KB，assets/vendor/marked.min.js，include_dir 内嵌 + /vendor/ 路由）
- .md/.markdown/.docx/.odt/.rtf 走 GFM 排版（GitHub 读态暗色形：标题下划线/表格斑马/代码块面板）；全文 parse 不分页（块级语法不被 3000 字腰斩）；.txt 保留字符分页
- 无扩展名文档内容嗅探 looksMarkdown（头 2K 语法密度 ≥2 种标记）——llms.txt 全 markdown 正文不再平铺；论文提取文本/散文不误判（负例已验）
- sanitizeLite 消毒面：剥 script/iframe/object/embed/link/meta + on* 事件属性 + javascript:/data:text/html 协议（marked 不消毒，采集文档不可信）；a[target=_blank]
- #read=<filename> hash 深链直开阅读器（分享/验证入口——servo settle 内走完 fetch→render 异步链，截图/execute_js 都能验）

**servo 工具判例补充**：execute_js 每次调用是独立新页面（window 全局不跨调用，window.__probe 下次调用即 undefined）——跨调用状态观察不可能；页内异步链验证 = hash 深链 + settleMs 等待 + 单次 execute_js 读取 DOM 真态（本次验证即此形）。

## 追记 26（2026-12-07）：epub 渲染三连修 + 封面视图撑爆 + 三列拖宽

**epub「加载不动」三因叠加**（607dc9d→04a1852 四连提交终态）：
1. 加载提示 div 与 foliate-view 并列 flex host——占位把 100% 高的 view 顶出可视区；open 成功后清提示
2. `#r-foliate` display:block 在 flex 列内不吃主轴宽（view 0 宽）——容器与 view 都要 flex:1 + min-height:0
3. **view.open() 只挂 renderer 不加载首章**——初始渲染必须显式 `view.init({showTextStart:true})`（readest 调用形 open→init→goToTextStart/next）。终态验证：nContents=1，正文「Rust / In 8 Hours / For Beginners」上屏

**封面视图「乱码/空白」根因**：`.covers` 网格内容高（3399px）把 body grid 的 1fr 行轨撑爆（grid track auto 最小值吃内容），面板全体推出视口。修三层：item 级 `min-height:0; min-width:0` → track 级 `minmax(0,1fr)` → **最终形** `body.cover #list { height: calc(100vh - 48px) }` 显式钉死（servo 引擎对滚动容器轨道钳制不全，显式高对真浏览器同样无害）。终态：listY=24 h=752、15 本可视。
**判例**：grid item 内放「长内容网格」必须三层钳制（item min → track minmax → 显式高兜底），单一手段在部分引擎不生效

**三列拖宽/折叠**（607dc9d）：col-handle 5px 把手（grid 五列 left h1 list h2 detail）；拖动改 `--col-left/--col-detail` CSS 变量（140-520px 夹紧）、双击折叠列、localStorage 记忆（rdg-cols）；dragging 态 body 屏蔽选择与 pointer-events

**markdown 全链验收**：test-poc.md 经 /api/upload 入库（1 chunk 嵌入）→ /api/search 中文混合检索命中 test-poc.md#0 → #read 深链渲染。
**判例**：Git Bash curl 发中文 JSON 走 GBK 有损（「invalid unicode code point」400）——中文 body 写 UTF-8 临时文件 `--data-binary @file` 发

## 追记 27（2026-12-07）：PoC-21 组织面收官（ecfcd37 部署生产）

**落地面**（Zotero 差距研究 P0 裁定）：
- migration 000006 四表：collections（parent_id 树）、item_collections、tags（origin: auto|manual）、item_tags
- API：/api/organize 总面（含 entry_tags 关系聚合——前端免 N 次往返）、collections CRUD（删=条目不动+子提顶层）、/api/entries/{id}/organize 指派管线（HTTP/MCP 共用）
- MCP 两工具：organize_item（agent 打标 origin=auto）、list_organize——工具面 12→14
- Web：左栏收藏夹树（右键重命名/清空名=删）+ 标签选择器（OR 过滤）+ 中栏行拖入收藏夹指派 + 详情面板 chips 编辑

**验收全链**：26 测试 + lint 五面绿；API 创建 2 collections/2 entries 打标；servo 真浏览器树+chips 渲染、tag/collection 过滤 1 行命中；MCP 真客户端（curl JSON-RPC + mcp-session-id 头）list_organize/organize_item 双通，agent 打的 auto 标经 /api/organize 回读验证；测试数据已清。

**判例**：loco `Error::Message` 映射 500——「entry 不存在」类用户错误应走 Error::NotFound（本轮 entry 1 查无报 500，日志定位是测试 id 拿错非 bug，但错误码面后置修）。

**下一战役（用户裁定 B 档）**：前后端分离——UI 独立静态面（Vite/TS 或轻形 no-build），后端只供 /api/*。触发原因：shelf.html 已 979 行单文件，UI 迭代要重建镜像（今日十几轮修复回路）；分离后 UI 改动免 cargo build。

## 相关
- [[research-zotero-feature-gap]] P0/P1 差距清单（本战役=P0 组织面）

## 追记 28（2026-12-07）：PoC-22 前后端分离（989d477+bfc59f5+c7c6768 部署生产）

**B 档落地**（用户裁定，触发：shelf.html 979 行单文件 + UI 迭代须重建镜像）：
- web/ 独立工程（Vite + marked npm 化）→ 构建产物 assets/web/ include_dir 内嵌——单镜像部署形态不破，产物指纹文件名长缓存、入口 no-cache
- 部署形：改 UI 只跑 `cd web && npx vite build` + git 提交产物（cargo 不重编，include_dir 是编译期嵌入但 Rust 代码没动就不触发）
- 开发回路：`npx vite` 热更新 + /api、/foliate 反代生产容器
- marked vendored 文件 → npm 依赖，/vendor 路由删除
- foliate 运行时 import：`/* @vite-ignore */ '/foliate/view.js'`（bundler 不解析运行时 URL）

**判例**：①Vite bundle 在 outDir/assets/ 子目录——路由 handler `get_file` 要补 `assets/` 前缀（上轮 404 真因，误判 Docker 缓存启动了 no-cache 重建白烧 15 分钟，真因定位后 kill）；②误诊判例：先 grep 静态目录树对拍路由映射，再动构建缓存

**验收**（servo 生产真浏览器全链）：书架 64 行 + 2 收藏夹 + 5 标签 chips + marked npm 形可用；markdown 深链 h1+367 链接；epub foliate 正文「Rust In 8 Hours」；PDF iframe 1030px 宽可视。bundle js 73KB(23KB gzip)/css 14KB。

**CLAUDE.md 命令面**已补 web/ 构建回路。26 测试 + lint 五面绿。

## 相关
- [[research-zotero-feature-gap]] P2 战役序（下一步：阅读器二期 TOC/高亮，或列表编辑面）

## 追记 29（2026-12-07）：web-library 官方先例对照 + 封面差距开工

**Zotero web-library 官方形**（用户指路 github.com/zotero/web-library）：
- React + Redux 全家桶（278 文件：reducers/actions/component 三层），列选择器/tag-picker/creators 编辑器全套先例代码可抄（tag-picker.jsx 的 suggestions 面是我们 chips 编辑的下一态）
- **判例：官方 web reader 的 PDF 标注面长期缺失**（issue #517 2023 用户催，维护者「planned」关单；#561 显示 WS 同步只到「增不删」）——重度标注是桌面/移动端的能力。我们的 foliate-js 线反而领先官方 web 侧（EPUB 真排版已通，addAnnotation/CFI API 全在）
- 结构裁定维持：我们的 web/ Vite 轻形（无 React/Redux）对 PoC 规模够用；web-library 是交互面参考库不是架构模板

**封面差距（用户指出）开工**：
- 生成型封面：CSS 书形排版（渐变书脊 + title 竖排 + 作者/年份 + kind 徽标），64 本全量立即受益
- EPUB 真封面：rdg-core cover.rs（zip 9.9 经 anydoc 已在树——OPF 判据序：properties="cover-image" → meta name=cover id 映射 → 首个 image item 兜底；判据已对真书 16800422.epub 验证：OEBPS/Image00004.jpg）
- PDF 首页渲染封面挂账（hayro 渲染器判例维持）

## 相关
- [[research-zotero-feature-gap]] 封面模式差距项

## 追记 30（2026-12-07）：封面差距收官（ba63fd5+31082a0 部署生产）

- 生成型封面（全量 63 本）：CSS 书形——色板哈希底色渐变 + 书脊高光 + title 最多 5 行竖排 + 作者·年份 + kind 徽标
- EPUB 真封面（1 本）：/api/cover/{filename} 200 · 127KB JPEG；OPF 判据序 properties="cover-image" → meta cover id → 首个 image 兜底
- **判例**：极简 XML 标签匹配必须词边界——`<rootfile` 前缀先撞外层 `<rootfiles>` 容器标签，seg 无 full-path 静默 None → 封面 404；生产 404 与本地单测同书字节结果分歧耗时定位（本地测试语料恰好单行 container 绕过 bug）——**测试语料必须真书原样，不要人工精简形**
- web-library 定位裁定（用户指路）：UI 样式与交互参考库（column-selector 的 fraction 宽度持久化/tag-picker suggestions 形已读，P2 列编辑面用），不抄 React/Redux 架构；官方 web PDF 标注长期缺失（issue #517/561）——我们 foliate-js 线领先

## 相关
- [[research-zotero-feature-gap]] 封面差距项闭环；PDF 首页渲染封面维持挂账（hayro）

## 追记 31（2026-12-07）：PoC-24 阅读器二期——TOC 侧栏 + 位置记忆（9cc477c+396b856+db11c9a 部署生产）

- **TOC 侧栏**：vendored foliate ui/tree.js `createTOCView`——真书 11 章 68 链接 ARIA 树；☰ 按钮切换 220px 抽屉（CSS transition）；relocate 时 `setCurrentHref` 高亮当前章；`#read=x&toc` 深链自动开（验证/截图入口）
- **位置记忆**：entries.last_location（migration 000007，CFI 锚点）；relocate 800ms 防抖 PUT /api/entries/{id}/location；open 时 `init({lastLocation})` 恢复——闭环验证：CFI `epubcfi(/6/2!/4/2,,/24)` 已存库并回读
- **判例**：createTOCView 返回 `{element, setCurrentHref}` 包装对象非裸 DOM——replaceChildren(tocView) 序列化成 `[object Object]` 字符串（挂 .element）；servo transition 起点 rect 快照假象（computed 0px 但去 transition 即 220px——验证 UI 时先排 transition 再读）

## 相关
- [[research-zotero-feature-gap]] P1 #4 TOC（已闭环）、#7 位置记忆（已闭环）；剩 #5 划词高亮（annotations 表挂账）

## 追记 32（2026-12-07）：PoC-25 划词标注收官（c18ff16+d05e856+112ac5b 部署生产）

**落地面**（差距清单 P1 #5——「唯一必须追平的人类交互面」闭环）：
- annotations 表（entry_id+cfi 幂等键）；GET/POST/DELETE API——CRUD 全链验收（POST 建 → 同 cfi upsert 改色 → DELETE 删净）
- 前端：划词 → getCFI → 顶栏下浮条（三色圆点 + 引文）；点色 POST + Overlayer.highlight 绘制；点高亮 → show-annotation → 改色/删
- **修三连**：epub 翻页无反应（pager 被藏 text 态专属 + 按钮没接 renderer.next——节内翻页 page 1→2 验证）；标注跨节重绘（addAnnotation 未加载节静默跳过——create-overlay 重放全量；foliate 只重放搜索不重放标注）；axum DELETE+Optional<Json> 不满足 Handler（改 Query 形）

**判例**：
- paginator 的 overlayer SVG 挂在内部 View element（getContents()[n].overlayer.element）非 content doc——探测路径按 attach 链找
- CFI /6/2!/4/2 → section index = !后首数/2-1（种子 CFI 指向节 1 首屏节 0，高亮"缺席"是跨节未重放非未绘制）
- servo --js 对 promise：then 可挂但同表达式读不到 settled 结果（pageBefore/AfterSync 对拍法可验同步效果）

## 相关
- [[research-zotero-feature-gap]] P1 全闭环（#4 TOC/#5 标注/#7 位置记忆）；P2（列表编辑面）为下战役

## 追记 33（2026-12-07）：划词标注高亮绘制终验（112ac5b 生产）

**高亮绘制闭环**：种子标注（真书 CFI `epubcfi(/6/2!/4/2,,/24)` 绿色）→ 打开 EPUB → overlayer SVG **25 个 rect、fill #81c784** 真实上屏。CRUD API（POST/upsert 改色/DELETE）三轮全部验收过。测试数据已清。

**验收踩坑判例**（比代码更有价值）：
1. **entry id 认错**：种子打了 entry 65（test-poc.md）而书是 entry 7——EPUB 打开拉 7 的标注（空）「看起来没画」。验收前先对拍 `id ↔ filename` 映射
2. **CFI 形三态**：relocate 存的双逗号形 `/4/2,,/24` 可解析；手工造的单逗号 `/4/2,/24` 触发 epubcfi.js parser 崩（`b is undefined`）——**种子数据一律用引擎真产的 CFI，不手造**
3. 标注在节 0 上 rectCount 0 是**预期**（CFI 指向节 0 内的 range——本例真产 CFI 就在节 0，25 rect 直接可见）

P1 阅读器交互面（TOC/位置记忆/划词标注）全闭环。下一战役：P2 列表编辑面（行内编辑/列显隐/多选批量/键盘导航——web-library column-selector 先例已读）。

## 相关
- [[research-zotero-feature-gap]] 战役推进表


---

## 追记 34（2026-12-07）：PoC-26 P2 列表编辑面收官（dc3bf0b+b1e9573 部署生产）

**落差来源**：[[research-zotero-feature-gap]] P2 战役（#8-#11 全落，#12 高级检索后置）。

**后端（entries_api.rs 新控制器）**：
- `PATCH /api/entries/{id}`：行内编辑元数据（title/creators/pub_date/publisher/doi/url；空串=清字段，Option 表「未提交」）
- `POST /api/entries/batch`：批量组织（循环 organize 管线）+ 批量删除（lance 前缀删 → item_collections/item_tags/annotations/entries 行清理；S3 留档不动——delete_document 同语义）

**前端（P2 四件）**：
- 行内编辑：双击 title/作者/年份单元格 → input → Enter 提交/Esc 取消（作者逗号分隔 ↔ creators JSON 数组互转）
- 多选批量：ctrl 单切 / shift 范围选 / 空格键盘选；批量条（打标/归类/删除/清选）
- 列显隐：列头右键面板（6 列勾选，localStorage rdg-colvis 记忆）
- 键盘导航：↑↓ 移动选择、Enter 进阅读器、Del 删当前、空格多选（INPUT/SELECT/BUTTON/A 聚焦时让位）

**验收（生产 8791 全链）**：
| 面 | 结果 |
| API PATCH | 设值/空串清/404 三态全对（curl ASCII body） |
| API batch | 打标 done:1；删除 deleted_chunks:1 + entries 行净 + 检索无残影（FTS 重建随删跑） |
| UI 行内编辑 | servo 原生事件链：dblclick→input→Enter→PATCH→落库→重渲（API 对拍 title 落库） |
| UI 多选/批量条 | ctrl 点 1 行 bar「已选 1 项」+ .multi 类同步；shift 范围 3 行 |
| UI 列显隐 | 右键面板 6 勾选；取消年份列 th display:none + localStorage 落 |
| UI 键盘导航 | ArrowDown×2 → 选中第三行 + 详情面板同步 |
| 回归 | 29 测试全绿（26 旧 + 3 新 entries_api 请求级测试）+ lint 五面绿 |

**判例（本轮新增）**：
1. **servo async IIFE 返回 {} ≠ 没执行**——读不到结果但副作用已落（上轮 Enter 提交实际 PATCH 成功，API 对拍才发现）。async 验证后必须服务端对拍，别信 {} 假死
2. **多选视觉反馈必须在 syncBatchBar 同步行类**——ctrl 点击不走 render（select 不重渲），render 时挂的 .multi 类不会更新；状态变更与视觉变更要在同一函数闭环
3. curl 中文 body GBK 有损判例再次复现（PATCH title 中文 → 400 Bad Request）；ASCII body 直发即通——中文一律 UTF-8 临时文件 --data-binary（本轮临时文件路径 /tmp 在 Git Bash 侧失配，ASCII 验收绕过）
4. sea-orm ActiveModel insert 是 ActiveModelTrait 方法（判例第三次撞：import 域问题，测试文件单独 use）

**遗留**：#12 高级检索（query 语法 AND/OR/字段限定——MCP search_content 同享）；批量删除的 S3 原件清理（rclone 面会话内无凭据，一次性运维任务）；web-library column-selector 的列重排（拖拽序）未做（只做了显隐）。

**P2 战役收官——Zotero 差距清单 P0/P1/P2 全闭环**。剩余 P3 裁定项（CSL 引用/sync/connector 均不做）。


---

## 追记 35（2026-12-07）：PoC-27 高级检索——查询语法全绿（f90e130+3f7a359 部署生产）

**差距来源**：[[research-zotero-feature-gap]] P2 #12（高级检索——差距清单最后一项，P0-P2 全清）。

**查询语法面（rdg-core search/query.rs，解析器 + AST）**：
- 布尔：`AND`（缺省算符——a b = a AND b）/ `OR` / `NOT`、括号分组、`"引号短语"`、`&&`/`||`/`!` 符号形
- 字段限定：`file:<name>`（chunk id 前缀）/ `ext:<pdf|epub|md>`（扩展名），未知字段宽容入词（foo:bar 当普通词）
- 宽容策略：解析失败（括号不闭合等）回落整体自由文本——检索框不是语法课
- 嵌入向量按 free_text 算（field 词不污染语义向量）

**执行面（lance.rs）**：
- 单词/短语快路径直通 FTS（旧 search_keyword 语义 100% 保留——纯单词查询零变化）
- 布尔组合：叶词各查一路 FTS（带 SQL only_if 过滤）→ 客户端按 AST 集合运算（AND 交/OR 并去重/NOT 结果集减法）
- NOT 语义注记：检索域 = 叶词命中并集非全表（lance FTS 无 negation 面）——「排除噪声」用户意图已足
- vector 路支持 SQL 预过滤（vector_search().only_if——file:/ext: 对语义检索同样生效）

**MCP search_content 与 /api/search 同享**（工具描述已更新语法示例）。

**验收（生产 8791）**：

| 查询 | 结果 |
| 向后兼容（纯单词） | borrow checker → 命中不变 |
| AND | rust AND programming → 1 chunk 两词同现 ✓ |
| OR | heap OR spray → 两词并集 ✓ |
| NOT | rust NOT lifetime → 结果全无 lifetime ✓ |
| file: | file:5236575 borrow → 全部 5236575.pdf 内 ✓ |
| ext: | ext:epub → 全部 .epub chunks ✓；ext:pdf AND 词 ✓ |
| vector+file: | 语义检索限定单书 ✓ |
| MCP 真客户端 | JSON-RPC search_content 布尔+字段 ✓ |

34（rdg-core，+10 新解析器单测）+ 29（rdg-app）测试全绿；lint 五面绿。

**判例（本轮新增）**：
1. **chunk id 形如 `name.ext#N`——ext 后缀 LIKE 必须带 `#` 尾判据**（`%.pdf#%`），纯 `%.pdf` 后缀匹配全空（id 尾是 #N 不是 .pdf）。与 file: 前缀 LIKE（`rust%`）不对称——前缀无此问题。真数据验收抓到（单测语料 id 形态想当然）
2. **递归下降解析器子树返回 Option<BoolNode>**——纯 field: 过滤词在 AND 邻接中必须透明传播（None 吸收），否则 `file:rust kernel` 解析出带空 And 节点的树（占位 True 形）泄漏到快路径匹配失败
3. **lance VectorQuery 也走 QueryBase::only_if**（0.21 HasQuery 对 Query/VectorQuery 双实现）——SQL 预过滤对语义路零成本可用
4. **lance FTS 多词单查询无布尔组合面**——客户端多路查询 + 集合运算是 0.21 线的正解（0.43 execute_hybrid 才有原生面）

**Zotero 差距清单终态：P0（组织）/P1（阅读器）/P2（列表编辑+高级检索）全部闭环**。P3 维持裁定不做（CSL/sync/connector）。rdg-mcp 现网 MCP 面：14 工具 + Resources + Tasks + 查询语法检索。


---

## 追记 36（2026-12-07）：扫描 PDF OCR 渲染战役——前置研究结论：前提不成立（负结果结案）

**战役动机**：PoC-8 挂账「扫描 PDF 整页渲染」（hayro 兼容位）——当时 3 本书 chunks:0 疑似真扫描件。

### 调查链（本日全跑）

1. **hayro 兼容性重探**（上游 0.7→0.9 已发版）：
   - hayro 0.8/0.9 自身 bytemuck 约束已放宽为 `^1` ✓
   - **但** hayro → vello_cpu（全版本线 0.0.1-0.5）→ bytemuck `^1.23`+ → derive `^1.10.2`+，与 lancedb 0.21 钉死的 `bytemuck_derive >=1.8.1,<1.9.0` **仍然无解**——冲突只是从 hayro 层移到了 vello_cpu 层
   - 结论：hayro 线在 lancedb 0.21 架构下全堵死，除非升 lancedb（0.43+ 线，大迁移）
2. **语料真态调查**（改道「内嵌图像直提」前先看 3 本书画像）：
   - 生产 shelf 面显示 **chunks:0 已不存在**（PoC-17/21 元数据对账后全部有 chunk 数）；最低 3 本 = Reading Windows-based Code Part2-4（2-3 chunks）
   - 下载 Part2 深挖：19 页、Font 68、FlateDecode 106——**有完整文本层**
   - pdf-inspector 与 pdf-extract 双引擎一致输出 ~3.7K 字符
   - 每页画像：大背景图（`/Image4 Do` 720×540）+ 标题/代码表格浮层文本——**教学幻灯片书**（Dmitry Vostokov 2004），每页内容本来就只有标题+一个表
   - 之前统计的「17.8 万 TJ 字符」是**图像像素流（300KB zlib）误撞括号字节的正则计数噪音**——逐流核验后真文本流 19 个、平均 2KB，与提取器输出吻合

### 裁定（结案）

- **OCR 整页渲染战役前提不成立**：语料里没有真扫描件。chunks:0 的历史三本（CLOUD HACKING PLAYBOOK / Software Trace Pattern / 安全相似系统学）在后续轮次已被清理或已有正确 chunk 数
- 提取器（pdf-inspector + pdf-extract 兜底）**工作正常**——2-3 chunks 是幻灯片书的正确产出
- hayro/lancedb 冲突判例升级：冲突链实为 **vello_cpu（渲染器通用依赖）× lancedb 0.21**——不只 hayro，任何走 vello_cpu 渲染的 PDF 库都进不来。真有扫描件需求时：要么升 lancedb 0.43 线，要么 pdfium-render（FFI，零 Rust 依赖树冲突）
- 案例价值：**「chunks:0 = 扫描件」的归因是错的**——深挖前先验画像（字体数/流数/图像对象），图像流会污染字节级正则统计，文本量真源 = 双引擎提取输出

### 当前真遗留（更新）

- PDF 首页渲染封面（`/api/cover` PDF 档）——同为 vello_cpu 阻塞面，结案同判
- 遥测面板（OO dashboard）、Bearer 认证——非渲染面，不受影响


---

## 追记 37（2026-12-07）：PoC-28 遥测面板——OO dashboard 落地（PoC-9 遗留闭环）

**落地**：OpenObserve dashboard「rdg-mcp 工具调用遥测」（org `rdg_telemetry`，id 7535700640115195904，5 面板，60s 自动刷新，默认时间窗 30d）：
- 指标卡：总调用数 / 错误 span 总数
- 面积图：每日调用趋势（histogram 1d）
- 表格：工具调用排行（operation_name × calls/avg/max/errors——`sum(case when span_status='ERROR'…)`）
- 柱图：平均延迟排行

**数据面（30 天 346 span 实证）**：search_content 108 次 avg 178ms；delete_document 37 次 avg 4.8s；zlib_ingest 2 次 avg 36s（下载+嵌入重活）；normalize_metadata 17s。错误 4 span（collect_start/zlib_search/ingest_text 各 1——历史窗口期失败，语义正确）。**traces 数据源在 `rdg_telemetry` org 的 `default` 流**（OTLP 端点 `/api/rdg_telemetry` 的 default stream——非名为 traces 的流，探路时踩过两道 404/组织未找到）。

**判例（本轮新增）**：
1. **OO dashboard JSON：`fields.stream/stream_type` 是必填字段**（SQL 面板也要填）——MCP CreateDashboard 工具 schema 描述了 x/y/z/filter 但 stream 藏在 fields 根层；REST 直构 `POST /api/{org}/dashboards` 报 "missing field stream" 即此
2. **layout.i 必须整数**（panel_id 字符串形式被 schema 拒——用数字 id）
3. OO 的 `span_status` 是字符串（"UNSET"/"ERROR"）非数字 code——`case when span_status='ERROR'` 正确（数字 2 会静默空结果）
4. dashboard 面板 SQL 面板与 `_search` API 同语言——面板查询可以先在 `_search` 打真验再入面板（本轮 5 个查询全部先验证后建板）
5. servo 截 OO 页面撞 401（Basic auth 头未带）——UI 截图验证需带凭据的浏览器会话；API 回读（dashboards/{id}）+ `_search` 打真验面板查询是 dashboard 验收的替代路径

**PoC-9 遥测挂账全清**：logs ✓（PoC-9）traces ✓（PoC-9）dashboard ✓（本轮）——metrics 信号仍挂账（未埋 OTel metrics 指标）。

**剩余长期挂账**：Bearer 认证、metrics 信号、浏览器 connector（P3 后置裁定维持）。


---

## 追记 38（2026-12-07）：PoC-29 metrics 信号收官——OTel 内部导出 task 静默死判例（679f088+e082653+c4fbfa5 部署生产）

**落地面**：
- `mcp.tools.calls`（Counter，attr tool）+ `mcp.tools.duration_ms`（Histogram）——ToolSpan start 计数/Drop 报时延，traces 守卫顺手收割零新埋点面
- SdkMeterProvider + rt 形 PeriodicReader（60s interval）
- **自管导出泵**：init 末尾 tokio::spawn 60s loop 对 tracer/meter 两 provider force_flush 兜底
- OO dashboard 加「metrics 信号」tab（3 面板：调用次数柱图 ×2 + 时延趋势面积图）

**验收（生产）**：mcp_tools_calls 落库（search_content=4 与打点一致）；duration_ms 全套 histogram 流到齐（bucket/count/max/min/sum——OO 自动展开）；连续 3 周期每分钟出数据点；traces 面连带复活（30min 5 span）。

**本轮最大坑（判例级——比功能本身更有价值）**：

1. **OTel SDK 0.33 metrics 的默认 PeriodicReader 是 std 线程 block_on 形**——async reqwest exporter 直接 panic「there is no reactor running」。须 feature `experimental_metrics_periodicreader_with_async_runtime` + `PeriodicReader::builder(exporter, runtime::Tokio)` rt 形（与 PoC-9 logs/traces 的 Batch processor 同病——同一判例第三次撞，OTel 的「默认构造在 tokio 外炸」是全信号面的通病）

2. **rt 形修完 panic 后又一层静默死**：生产容器内 PeriodicReader ticker 与 BatchSpanProcessor **静默不 fire**（零 metrics 包、traces 4h 仅 2 span）；logs 的事件驱动批活着（559/4h）。三探针对拍隔离：裸 `#[tokio::main]` 下同代码 ticker 全通（5s/60s interval/纯 ticker 路径都出包 200）——**代码全对，死的是 Loco boot 形态下 OTel 内部 spawn 的 task**。解法：自管导出泵（自己 spawn 的 task 确定活——探针验证 force_flush 链 200）绕开，不追 OTel 内部死因（收益低）
   - **判例核心：OTel 依赖内部 runtime spawn 的导出面（ticker/batch）在框架宿主（Loco boot）下不可信——事件驱动面（logs appender）可信。框架宿主接 OTel 直接自管 flush 泵，别赌内部 task**

3. **首数据点前的空集跳过**：PeriodicReader collect 到空 scope_metrics 时静默 return（NoMetricsToExport debug 级）——「部署后 metrics 流不出现」先确认有数据点再怀疑管道

4. OO dashboard PUT 判例：body 顶层要 title（无 v8 包裹）；panel queries 的 `fields.stream/stream_type` 必填（三道 500 报错逐一破：missing hash → should have title → missing field stream）；hash 走 `?hash=` query 参数从 GET 响应取

**PoC-9 遥测三信号全闭环**：logs ✓ traces ✓ metrics ✓ + dashboard 双 tab。rdg-mcp 遥测战役收官——剩余挂账仅 Bearer 认证（用户裁定先不做）与 P3 项。


---

## 追记 39（2026-12-08）：PoC-30 封面视图整页乱修复（779cb87+cf160d2+4d94630 部署生产）

**用户报告**：「封面视图还是一团乱」「整个网页都是乱的」。

**诊断链（servo 实测 + 逐层隔离）**：
1. 布局探针：`body.cover` 态下 computed `display` 从 grid **翻转为 flex**（无任何 CSS/JS 规则指使）——三栏炸成流式堆叠（top 在页面中部 y=378、宽 710）
2. 强制 `body.style.display='grid'` inline 即刻恢复三栏——实锤引擎样式重算 bug（servo 系：body class 切换触发）
3. 构建产物 CSS/JS 全文扫描排除人为覆写；列表视图（无 class 切换）从不触发

**修复三件（全引擎兼容形）**：
1. **三层钳制完整化**（PoC-26 判例）：`#list`/`.book`/`.covers` 全部 `min-height:0; min-width:0` + `align-content:start`
2. **封面比例换 padding-top hack**：`aspect-ratio:3/4` → `.cover::before { padding-top:133.33% }` + 子元素（inner/spine/cb/img）全绝对定位——servo 对 flex item 的 aspect-ratio 不生效（此前封面高塌缩成内容高 74-185px 不等的根因）；修复后全引擎精确 0.75
3. **servo grid 翻转兜底**：`pinBodyGrid()` 在 setView/applyCols 后 inline 钉 `display:grid`（真浏览器幂等无害）

**验收（生产 servo 实测）**：body grid 稳定、三栏归位（top 1280 全宽 y=0 / left 240 / detail 340）、64 封面全 0.75 比例、标题钳制封面内、列表视图回归正常。

**判例（本轮新增）**：
1. **`aspect-ratio` 在部分引擎对 flex/grid item 不生效**——封面/卡片类比例布局用 `padding-top` hack（`::before` 撑高 + 子元素绝对定位）是全引擎唯一稳妥形；aspect-ratio 只在「无子内容参与尺寸」时可靠
2. **servo 系引擎 body class 切换可触发 display 重算 bug**（computed grid→flex 无规则指使）——框架级布局（三栏 grid）加 inline display 断言兜底，一次 class 变更后重新钉
3. 截图工具按 URL 缓存——验证部署更新须换 URL 参数（&v=2）或用 execute_js 读真态（本轮截图假象踩过一次）

**关联**：[[journal-2026-12-06-poc8-ocr]] 追记 26（封面撑爆首修——本次是其判例的完整化）。


---

## 追记 40（2026-12-08）：PoC-31 PDF 划词标注——foliate-js PDF 渲染器接管（5abd8c5+72f78c6+9dee586+4715363+e4a0afd+c44eef1 部署生产）

**用户裁定**：方案 A（foliate-js PDF 渲染器——划词/位置记忆/TOC 与 EPUB 同一套 API）。

**落地面**：
- vendored pdfjs-dist 5.5.207（pdf.mjs + worker + 169 cmaps + 16 standard_fonts + text/annotation layer CSS——foliate pdf.js 模块的完整运行时依赖，5MB 进 git 同 fflate/zip.js 约定）
- 前端 PDF 分派：iframe 原生查看器 → foliate-view（`isPdf || isFoliate` 合流；renderer = foliate-fxl FixedLayout）
- vendored fixed-layout.js 补上游 TODO×3：getContents 回填 index（frame dataset.sectionIndex）+ overlayer；createFrame 派发 create-overlayer 事件（view.js #createOverlayer 既定契约）+ overlayer svg 挂内容 doc（paginator 的 set overlayer 语义）
- vendored view.js/epubcfi.js 修 fake CFI 解析两处：resolveCFI 上游把 shift() 单 part 传 toIndex（应传数组）；range 形 parent 是 ! 分段二维数组（节索引取 [0] 尾）；toIndex 空集 null 兜底
- app.js PDF 标注 v1：锚点降级页级 CFI（跳转/落库用）+ 选色时当前选区 overlayer.add 直绘（旁路 addAnnotation 重绘链）；EPUB 路径零改动

**验收（生产 servo 实测）**：PDF 经 foliate 渲染（"The Python Handbook" + TOC 113 项）；文本层 5 span 真文字；合成选区 → getCFI 出真 range CFI；overlayer 直绘 rect 0→1；annotations CRUD API 落库/删除净；启动 console 错误清零（修复前 2 条 unhandled rejection 来自旧回放路径）；29 测试 + lint 五面绿。

**判例（本轮新增——foliate-js 上游缺口清单）**：
1. **foliate pdf.js 模块开箱不可用**——vendor/pdfjs 目录不带（pdf.mjs/worker/cmaps/standard_fonts/layer CSS 四件全缺）；text/annotation layer CSS 不在 npm 包里须从 pdf.js 仓库 tag 拉
2. **FixedLayout 是 foliate-js 的二等公民**：getContents() 留 `// TODO: index, overlayer`、不派发 create-overlayer、不挂 overlayer svg——三处全补齐才与 paginator 同 API 面（EPUB 的全部标注/overlayer 特性才对 PDF 成立）
3. **fake CFI（fxl/PDF 锚）的 resolveCFI 在上游就是坏的**：`shift()` 单 part 传 `toIndex(parts.at(-1))` 恒炸；range 形 parent 是 `[[6,2],[4,4]]` 分段二维数组
4. **fake-CFI range 解析对 PDF iframe DOM 不彻底**（partsToNode 对 head/style 结构 destructure 炸）——v1 落「页级锚 + 当前选区直绘」：保存/跳转用页 CFI，高亮只绘当前会话。跨页重绘高亮挂账（需 PDF 专用锚：页 + textLayer span 序号）
5. servo 判例复现：跨 execute_js 调用状态不保留（10ms setTimeout 的弹层验证不了）——分层验证（CFI 生成 ✓ 直绘 ✓ 落库 ✓ 各自实证）

**Zotero 差距新收口**：PDF 标注（Zotero 官方 web 侧长期缺失的 #517）我们 v1 落地——**反超官方 web reader 的最后一块**。


---

## 追记 41（2026-12-08）：PoC-31 补——首页划词无反应根因 + 加载进度（4d4e109 部署生产）

**用户报告**：「加载没有进度 也没有标注可以记笔记的UI」。

**根因（本轮最重要判例）**：**load 事件监听器注册在 `await open()`/`await init()` 之后**——init 会触发首页渲染，首页的 load 事件在监听器注册**之前**就发完了 → 首页 pointerup 处理器缺席 → 首页划词无任何反应。EPUB 与 PDF 同中招；PoC-25 验收走的是 API + create-overlay 重放面，没有暴露 pointerup 首页路径。

**判例：动态内容的事件监听必须在触发源启动（open/init/goTo）之前注册——「await 完再挂监听」的顺序对 load-once 型事件是丢事件的**。

**修复**：
- openReader 重构：draw-annotation/load→pointerup/show-annotation/relocate 全部前置到 `foliateView.open()` 之前；savedAnns 拉取与 TOC 构建留在 open 后（依赖 book 对象）
- 加载进度：动画进度条（r-loading + CSS 扫动条）；PDF 页码进度（`第 N / M 页`——fxl 的 SectionProgress 面上游 reportLocation 传 size:1 硬编码，真实页数进度挂账）
- Overlayer 导入与 tree.js 并行（Promise.all——打开延迟微降）

**验收边界（如实）**：servo 无法验证 10ms setTimeout 后的弹层（跨调用状态判例）；b2-9 首页 textLayer 在 servo 为空（疑纯图封面页，b2-7 有文本正常）——真浏览器（Chrome 系 pdfjs TextLayer 是标准件）由用户验收。已验证面：监听器前置结构 ✓、b2-7 选区+CFI ✓、overlayer 直绘 ✓、CRUD API ✓。

**PDF 标注操作口径（用户面）**：打开 PDF → 等进度条走完 → 鼠标划选文字 → 顶栏下浮条 → 点黄/绿/红即存（当前页即绘高亮）→ ✕ 删。首页无文本层的书（图封面）翻到正文页即可划。


---

## 追记 42（2026-12-09）：域名迁移——rdg.ts.d3fend.cn 短域落地（ac79c81）

**用户裁定**：短域名偏好（rdg-mcp.ts.d3fend.cn → rdg.ts.d3fend.cn，无 -mcp 后缀——本项目 MCP+Web 同进程单口，不需 gist/gist-mcp 式两域区分）。

**迁移链（ccoe t79 窗口协同）**：
1. ccoe 落地：DNS extra-records（rdg.ts.d3fend.cn → 100.64.0.4）+ Caddy fleet-proxy 新增 http 块（上游 100.64.0.4:8791 不变）
2. 消费方复验：`/api/ping` 401（Bearer 认证面正常）、`/` 200（Web 书架）、`/mcp` POST 401（认证面）——全绿
3. 仓迁移：`.mcp.json` 接入点 `lan-linux.ts.d3fend.cn:8791/mcp` → `http://rdg.ts.d3fend.cn/mcp`（ac79c81）
4. 旧域退役（ccoe 三处同步）：DNS 删条（23→22，旧域实测 NXDOMAIN）+ Caddy 旧块删 + registry 注记更新——全链闭环

**判例（域名体系）**：
- `*.ts.d3fend.cn` = Tailnet 内网服务域（http:// :80 明文——Tailnet 链路层已加密，caddy Host 分流）；443 从不监听——**对 ts 域用 HTTPS 探测是测不存在的入口**（connection refused 是设计不是故障）
- 401 Bearer 回包体 = rdg-mcp 认证面的正常工作证据——不带 token 的 curl 401 是「链路通」的证明不是「服务挂」
- fleet 域名三口：rdg.ts.d3fend.cn（prod 经 fleet-proxy）/8790（dev）/8789（beta rdg-mcp-beta）——按需选口

**rdg-mcp 对外口径终态**：Web `http://rdg.ts.d3fend.cn/`；MCP `http://rdg.ts.d3fend.cn/mcp`（Bearer token，env.prod）；旧域已死。


---

## 追记 43（2026-12-09）：电子资料搜索/读取终验 + resources/read 二进制书修复（bfa99f7 部署生产）

**终验全景（经 http://rdg.ts.d3fend.cn，带 Bearer token，MCP 真客户端）**：

| 面 | 结果 |
| hybrid 英文检索 | crash dump analysis → 命中 rdg-b2-39.pdf#2 真实正文 |
| 中文语义跨语 | 缓冲区溢出漏洞利用（vector）→ 命中英文安全语料 rdg-b2-31.pdf#265 |
| 查询语法 | file:5236575 borrow checker → 限书命中 #398；heap OR stack AND ext:pdf → 3 hits 全 pdf |
| resources/list | 64 本电子书清单（rdg://doc/*）|
| resources/read PDF | **修复后 1,059,137 字符**（The Rust Programming Language 全文提取直出）|
| resources/read EPUB | 65,937 字符（Rust in 8 Hours 全文）|
| get_status | 29,727 chunks · e5 384 维 · lancedb |

**修的真 bug（bfa99f7）**：resources/read 对 PDF/EPUB 恒炸——`String TryFrom` 对二进制字节流失败（"Unable to read data from file"）。旧注释写了"pdf 读书走提取面"但从未实现（PoC-15 只验过 llms.txt 文本类）。修法：下载 `Vec<u8>` → `extract_text`（与 ingest 同引擎——读到的与索引同源）→ None 时 lossy 兜底。

**MCP 面终态口径**：
- 直连：`http://rdg.ts.d3fend.cn/mcp`（Bearer RDG_API_KEY）
- 经 context-gateway（lan-linux:3900）：四 target 66 工具全绿（gh 12 / brainmd 26 / gist 14 / rdg 14）——rdg target 由 t7g 窗口接入
- 网关侧超时判例：rdg 上游 10s timeout 17 条/30m——慢查询（大书 resources/read 全文提取秒级）+ 网关 backendRequestTimeout 10s 硬限；缓解由网关侧调 timeout 或消费方用 search 而非全本 read（裁定归 t7g 协调线）
