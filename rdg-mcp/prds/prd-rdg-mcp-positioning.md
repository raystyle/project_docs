---
name: prd-rdg-mcp-positioning
description: rdg-mcp 产品定位 PRD（v3）：khoj 形态 + Loco 框架一站式（Web/API/MCP 三面同进程）——技术底座从 fork know-mcp 修订为 Loco
project: rdg-mcp
status: active
tags: [prd, rdg-mcp, loco, khoj, mcp, architecture]
---

# rdg-mcp 产品定位（PRD v3）

> 用户裁定累积（2026-12-05）：
> ① 定位：「做一个文档书籍资料下载、管理、阅读和搜索 mcp，用
> rustfs s3 存储文档，向量和关键字搜索文档资料，用浏览器和特定工具
> 管理批量下载文档资料」
> ② CPU-only，无 GPU
> ③ know-mcp 是我们的原型（v2 落档，**v5 被 ④ 修订为「检索内核
> 血统来源」**）
> ④ 「我们想这个 rdg-mcp 是一个 linux 上常驻的 mcp 服务，各个
> agent 远程接入就行」
> ⑤ 资料形态：论文（arxiv 爬取）+ 下载的网页 markdown
> （llms.txt 式文档站本地镜像）+ 书籍（微信读书为部分产品原型）
> ⑥ 「我们按照 khoj 的形态，用 loco 做 mcp、api 和 web 的路由
> 一站式」（本版主裁定）
> 研究依据：[[research-landscape-selfhosted-doc-libraries]]、
> [[research-landscape-deep-dives]]、[[research-loco-framework]]、
> [[research-lib-rustfs-mcp]] 及此前 24 篇。

## 一句话定位

**自托管文档资料库的 agent 门面**（Linux 常驻、远程接入）：
下载 → rustfs S3 → 提取 → 混合检索 → 阅读。**应用形态 = khoj
（内容源多面 + AI 检索的常驻服务），实现底座 = Loco（一个进程
挂 Web/API/MCP 三张路由面）**。

## 架构总图（v3：Loco 一站式）

```text
agent（远程 MCP 客户端）          人（浏览器）
        │ Streamable HTTP /mcp         │ Web UI（Loco Tera/SPA）
        ▼                              ▼
┌─ Loco 常驻进程（Linux, systemd/docker）─────────────┐
│  Axum 0.8 Router                                     │
│  ├─ /mcp：rmcp StreamableHttpService                 │
│  │   （nest_service 挂载，共享 Loco 认证中间件）      │
│  ├─ /api/v1/*：REST（rc v3 契约风格）                 │
│  └─ /：Web UI（书架/阅读/统计，微信读书意象）          │
│                                                      │
│  AppContext（DI）                                    │
│  ├─ SeaORM（Postgres/SQLite）：元数据                 │
│  │   entry（wallabag 字段面：双 URL+hash/mime/       │
│  │   reading_time/http_status）+ bookmark/highlight  │
│  │   （omnivore 锚：quote+prefix/suffix+percent）    │
│  ├─ Storage → rustfs S3：文档本体桶                   │
│  │   （aws-sdk-s3 直连或 Loco Storage，防 CRC32      │
│  │   checksum 坑——Linkwarden 判例）                  │
│  ├─ 检索内核（know-mcp 血统 lib crate：chunker/      │
│  │   embed/zvec_store/reader）                       │
│  │   向量库 zvec vs lancedb 仍开放（二审）            │
│  └─ BackgroundWorker 队列：下载任务/索引任务/         │
│      OCR/镜像爬取（CPU 慢活全后台）+ Scheduler（RSS） │
└──────────────────────────────────────────────────────┘
```

## 与 v2 的差异（本裁定改了什么）

| 项 | v2（fork know-mcp） | v3（Loco 一站式） |
| --- | --- | --- |
| 应用骨架 | know-mcp daemon（admin.socket 自研 JSON 管理面 + WMI/锁三件套） | **Loco（Hooks/AppContext/路由/中间件/worker/scheduler 全现成）** |
| MCP 挂载 | rmcp stdio + 手写 HTTP 桥 | **rmcp StreamableHttpService nest 进 Loco Router**（servo-fetch 同款，PoC 验证点） |
| 三面 | MCP + CLI（无 Web） | **MCP + REST API + Web UI 同进程**（khoj 形态） |
| 元数据 | sync_state.json | **SeaORM 迁移化数据库** |
| know-mcp 关系 | fork workspace | **抽检索内核为 lib crate 引入**（daemon 部分弃） |
| 长任务 | daemon 内线程 | **Loco BackgroundWorker 队列**（SQLite/PG 后端免 Redis） |
| 远程接入 | 未明确 | **Linux 常驻 systemd/docker，Streamable HTTP + Bearer** |

## 数据面裁定

- 元数据：SeaORM（entry/bookmark/highlight/tag/queue 表；
  wallabag Entry 字段面 + omnivore highlight 锚模型）
- 文档本体：rustfs S3（与 rustfs-mcp 官方 MCP 并挂互补——桶运维
  指路它，rdg-mcp 只做资料语义；AWS_* 标准环境变量组）
- 向量/FTS 索引：zvec（本地目录）vs lancedb（S3 直读写）
  ——[[research-lib-lancedb-selection]] 二审开放，PoC 实测定
- 嵌入：Qwen3-0.6B 起步（Khoj 判例：考虑 gte-small 级小模型
  CPU 默认 + cross-encoder 精排二段）；全量重建 fingerprint 闸

## 五层落位（Loco 语境）

1. 下载层：BackgroundWorker DownloadWorker 式任务（直链 reqwest
   分段 + arxiv 抓取器 + llms.txt 镜像爬虫 + RSS scheduler）
2. 存储层：rustfs S3（S3 checksum middleware 坑防御）+ SeaORM 元数据
3. 提取层：reader 血统（14 格式 + OCR）——worker 内跑
4. 检索层：know-mcp 内核 lib（chunk→embed→zvec/lancedb→hybrid）
5. 阅读层：read_document 工具（行号/页节/上限）+ Web UI 书架；
   划线 = omnivore 锚模型存 SeaORM

## MCP 工具面草案（v3 微调）

| 组 | 工具 | 备注 |
| --- | --- | --- |
| 下载 | download_add/list/pause/resume/remove | worker 队列语义 |
| 抓取 | web_fetch / web_crawl / web_map / mirror_site | mirror_site：llms.txt→逐页 markdown 镜像入库；arxiv 吸收进 download_add（URL 形态识别） |
| 资料 | library_add(入库管线)/library_list/library_stat/library_remove | 入库=存S3+提取+索引一条龙 |
| 检索 | search_content / build_index / index_status | know-mcp 语义 |
| 阅读 | read_document | 行号+页节+截断 |
| 划线 | highlight_add/list/remove + notes | omnivore 锚模型 |
| 导出 | export_figures / export_document | reader 能力 |

输出契约：v3 风格包膜 + 工具注解四元组 + 9 值错误码 +
TextOutput 字节预算；全部工具共享 AppContext。

## PoC 清单（实现前必验）

1. **Loco Router nest rmcp StreamableHttpService**（最高风险点：
   AppContext state 与 rmcp service 的桥接）
2. zvec vs lancedb(S3) 检索对比（CPU + rustfs 端点）
3. CPU 嵌入吞吐（Qwen3 Q8/Q4 vs gte-small 级小模型）
4. aws-sdk-s3 连 rustfs 的 checksum 行为（Linkwarden 判例复现）
5. servo-fetch 作为库引入 vs exec CLI（抓取层形态）

## 非目标

- 不做 BT/eD2K/HLS；不做编辑/多用户/云同步；不嵌浏览器引擎
- 不重复 rustfs-mcp 的桶运维面（并挂互补）
- 不追求 GPU 路径（架构按 CPU 设计）

## 工程基线

- loco new 起步（SaaS/REST 模板裁剪），cargo loco generate 脚手架
- 依赖边界：aws-sdk/嵌入引擎/zvec 封底层 crate（rc 铁律）
- cargo loco doctor 做 health-check；boot_test 做请求级测试
- CPU 性能基线勿回退清单（首版就要立）
- 文档面参照 loco.rs 的 llms.txt + skills/ 双面结构
