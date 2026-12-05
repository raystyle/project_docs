---
name: research-landscape-deep-dives
description: 同类项目深研（深度层）：Khoj 架构坑史 + wallabag/Linkwarden/Omnivore 稍后读三连——可抄件与死因判例
project: rdg-mcp
status: done
tags: [research, khoj, wallabag, linkwarden, omnivore, deep-dive, annotation-model]
---

# 同类项目深研（Khoj + 稍后读三连）

> 广度层见 [[research-landscape-selfhosted-doc-libraries]]。
> 本文两路深研（gh-mcp 三线）结论合成，2026-12-05。

## Khoj（★38k，Django+FastAPI）

架构：Django（ORM/admin/migration）+ FastAPI routers 混合挂载；
内容源抽象 `processor/content/{pdf,markdown,docx,org_mode,notion,github}`
每格式一 provider，全继承 TextToEntries ABC（process(files,user,regenerate)
一方法），产出统一 Entry（raw/compiled/heading/uri/file_source）。

- 分块：RecursiveCharacterTextSplitter 256 token、overlap=0；
  **heading 前置到非首块（截 100 字符）**；**行号写进 URI**
  （`file://...#line=N`）——行号锚点做法可直接抄
- 嵌入：三态推理（本地 sentence_transformers/HF/OpenAI 端点），
  **默认 gte-small 小模型 CPU 友好**；cross-encoder mxbai-rerank-xsmall
  二段精排；SearchModelConfig 是**数据库表**——模型配置数据化，
  运行时可换模型触发定向重建
- 检索：**纯 bi-encoder 向量，无 FTS/BM25**；Postgres 存嵌入
- 调度：schedule 定时全量重扫（默认 60 分钟）+ ProcessLock 表单飞锁

坑史判例：

- **#88（32 评论）词序打乱的查询搜不到**——纯向量无关键词检索的
  结构性缺陷。**反向验证 rdg-mcp 选混合检索（FTS+向量+RRF）正确**
- **#1208/#296/#199 配置面爆炸**（Django admin + env + config 三处）
  是最大实践坑——rdg-mcp 应单配置文件 + 少开关
- configure.py 自注「yucky hack」：混合 sync/async 栈的连接管理税
  ——rdg-mcp 单 tokio 栈免疫

可抄：provider ABC + 统一 Entry；行号锚；小模型默认哲学（CPU-only
约束下）；cross-encoder 精排；置信阈；模型配置数据化。
不可抄：Python 全栈、纯向量、多用户认证体系。

## wallabag（★13k，PHP/Symfony）

- 正文提取：Graby + php-readability + **ftr-site-config 站点规则库**
  （社区维护的按站定制提取规则——值得评估引入）
- Entry 字段面（src/Entity/Entry.php，981 行）：**双 URL（given_url
  原始 + url 终态）各带 sha1 防重复索引** + reading_time + http_status
  + headers/mimetype/language/published_at——抓取元数据极全，抄
- 标注模型（Annotation.php）：text + quote + **ranges 数组**
  （Annotator.js W3C Web Annotation 形态）
- SiteCredential 实体（加密存储站点登录凭据按站点注入）+
  TaggingRule（规则自动打标签）
- API v2 客户端 token 认证；检索靠数据库全文（已知弱项）

## Linkwarden（★20.6k，Next.js monorepo）

- 保存管线（apps/worker archiveHandler）：**Playwright 一次访问产
  四格式**——Readability JSON（+DOMPurify）、Monolith 单文件 HTML、
  截图+PDF、预览图；SSRF 前置检查 + BROWSER_TIMEOUT 5 分钟
  AbortController
- 存储：Prisma/PG 元数据 + **S3 可选存档文件**（@aws-sdk/client-s3）
  ——与 rdg-mcp 形态最接近的同类
- 检索：Meilisearch 独立服务
- **关键坑判例（s3Client.ts 24 行 middleware hack）**：AWS SDK
  v3.729+ 的 DeleteObjects 发 CRC32 checksum，**部分 S3 兼容服务
  （rustfs 同类）拒收**——需剥 x-amz-checksum-* 头回退 Content-MD5。
  **rdg-mcp 连 rustfs 必踩同坑**，aws-sdk-s3 要配 checksum 策略或
  middleware 剥头

## Omnivore（已停运，遗产仓）

- **死因**：2024-11 云服务关闭（issue #4459 被收购）+ 自托管依赖
  GCP 服务长期未解决——免费云成本结构压垮。教训：**自托管可行是
  硬需求，rdg-mcp 的单二进制自托管路线正是解药**
- 架构遗产：content-fetch **Chromium 微服务**（puppeteer-parse）+
  API + web 三件套——rdg-mcp 用 servo-fetch 库内嵌达成同等能力
- **高亮模型（packages/api/entity/highlight.ts）**：quote +
  **prefix(5000)/suffix(5000) 上下文锚** + patch +
  highlightPositionPercent + anchorIndex——**比 wallabag ranges 更
  健壮**（前缀后缀锚定不依赖 DOM 位置，文本重排后仍可定位），
  **rdg-mcp 划线数据模型抄这个**；HighlightType 含 REDACTION（涂黑）
- LibraryItem 统一实体（文章/PDF/订阅一表）

## 映射汇总（rdg-mcp 各层抄谁）

| 面 | 抄谁 | 要点 |
| --- | --- | --- |
| 保存管线 | Linkwarden | SSRF 检查 + 超时 + 单次访问多产物（md+html 双存）；servo-fetch 替 Playwright |
| S3 客户端 | Linkwarden 判例 | **checksum 剥头坑**，连 rustfs 必处理 |
| 高亮划线 | Omnivore | prefix/suffix 上下文锚 + percent 双定位 |
| Entry 元数据 | wallabag | 双 URL+hash 防重、reading_time、http_status |
| 站点凭据/规则 | wallabag | SiteCredential 加密 + TaggingRule 自动标签 |
| 提取规则库 | wallabag | ftr-site-config 社区规则（评估引入） |
| 嵌入/检索 | 不抄（know-mcp 更强） | 混合检索已被 Khoj #88 反向验证 |

三仓皆非 Rust、皆无 MCP——「Rust 单二进制 + MCP 原生 + agent 优先」
生态位判定在深研后仍然成立。
