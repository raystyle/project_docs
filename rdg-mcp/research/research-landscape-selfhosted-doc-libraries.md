---
name: research-landscape-selfhosted-doc-libraries
description: 同类项目全景图（广度层）：自托管文档资料库/稍后读/个人 RAG 头部项目清点与 rdg-mcp 生态位判定
project: rdg-mcp
status: done
tags: [research, landscape, self-hosted, rag, read-it-later, weread, khoj, wallabag]
---

# 同类项目全景图（广度层清点）

> 研究日期：2026-12-05。rdg-mcp 需求画像（用户裁定累积）：自托管文档
> 资料库 MCP——下载（直链/arxiv/网页镜像）→ rustfs S3 → reader 血统提取 →
> 混合检索（CPU-only）→ Linux 常驻远程接入；产品原型微信读书（保存/书架/
> 阅读/划线/统计/AI 问书）。本篇是广度清点；头部深研见
> [[research-landscape-deep-dives]]（Khoj/wallabag/linkwarden/omnivore）。

## 头部同类清点（星数级排序）

| 项目 | ★ | 技术栈 | 与 rdg-mcp 的关系 |
| --- | --- | --- | --- |
| infiniflow/ragflow | 95k | Go+Python | 纯 RAG 引擎/知识库问答面，无阅读层；重部署（ES+MinIO+Redis），CPU 嵌入慢——rdg-mcp 的「检索面放大版」，形态过重 |
| paperless-ngx/paperless-ngx | 49k | Python/Django | 文档管理标杆（扫描/OCR/归档/标签），但面向发票单据办公文档，无嵌入检索无阅读器；其「标签+归档+全文」组织学可抄 |
| khoj-ai/khoj | 38k | Python/Django | **最贴合的个人文档库**：markdown/PDF/Obsidian/Notion 多源 + 嵌入检索 + AI 面板；重 Web 应用形态（非 MCP-first）——深研中 |
| wallabag/wallabag | 13k | PHP | 稍后读标杆：保存 URL → 正文提取 → 标注高亮标签 + API；阅读层直接同类——深研中 |
| linkwarden/linkwarden | ~10k+ | Next.js/TS | 现代稍后读：多格式存档（PDF/截图/全内容）+ Meilisearch + 集合组织——深研中 |
| omnivore-app/omnivore | 已停运 | TS/Next.js | **最像微信读书的形态**（保存/阅读器/高亮/订阅/newsletter）但已 shutdown——死因与遗产值得深研 |
| Mintplex-Labs/anything-llm | 高 | JS/Electron | 桌面 all-in-one 聊天+文档；形态不同（桌面应用非服务） |
| freestylefly/mcp-server-weread | 585 | Node | 现成微信读书 MCP（书架/笔记/划线 API 包装）——rdg-mcp 的 MCP 工具面参照 |
| teng-lin/weread-omni | 721 | TS | 微信读书全能 SDK/CLI（41 操作，墨水屏 API 逆向）——阅读层产品功能清单的来源 |
| drunkdream/weread-exporter 等 | 2.4k+ | Python | 书籍导出（Canvas hook 转 markdown/epub）——下载层「书源」技术路线参照 |
| cooderl/wewe-rss | 9.6k | TS/已归档 | 公众号 RSS 化（基于微信读书）——订阅源管线参照 |

## rdg-mcp 的生态位判定（广度结论）

**没有任何单一项目同时覆盖 rdg-mcp 的五层**。最接近的组合是：

```text
omnivore（产品形态，已死）+ khoj（检索面，重）
+ wallabag/linkwarden（保存+标注面）
+ know-mcp（我们的技术底座，Rust/MCP-first）
```

**生态位**：现存头部全是 Web 应用形态（浏览器面向人），**MCP-first
（agent 面向）的自托管文档资料库是空位**——rdg-mcp = know-mcp 技术底座
（Rust 单二进制/嵌入式检索）+ omnivore 式产品面（保存/阅读/标注）
+ MCP 原生门面（远程接入），这是所有头部项目都没站的位。

形态差异要点（为什么不能直接用现成的）：

- ragflow/khoj：多租户 Web 应用、Python 栈、重部署；rdg-mcp 是单用户
  常驻服务、Rust、MCP-first
- wallabag/linkwarden：无嵌入检索（关键词/Meilisearch），提取层浅
  （readability 级，无 OCR/PDF 深提取）；存储非 S3-first
- omnivore：形态最全但已死（商业失败），且 TS 全栈自建阅读器渲染——
  rdg-mcp 的阅读面走「提取文本层」路线不需要浏览器渲染
- 微信读书生态（weread-omni/exporter/wewe-rss）：产品功能参照与
  内容源技术路线，全部非自托管库形态

## 技术部件映射（现成库怎么拼）

| rdg-mcp 层 | 同类项目用的 | 我们的裁决/先例 |
| --- | --- | --- |
| 正文提取 | readability/postlight-parser | reader 血统（pdf-inspector/anydoc）+ servo-fetch（JS 页） |
| 全文检索 | Elasticsearch（ragflow）/ Meilisearch（linkwarden）/ Whoosh（wallabag） | zvec FTS（know-mcp 已验）vs lancedb（二审开放） |
| 嵌入 | ragflow 内置多模型/khoj 可配 | Qwen3-0.6B（know-mcp 已验，CPU 缓解待实测） |
| 标注高亮 | wallabag annotations/omnivore highlights | 待定（数据模型参照深研结论） |
| 存储 | MinIO（ragflow）/S3 兼容 | rustfs S3（已裁） |
| agent 门面 | 无（全 Web/API） | rmcp 常驻 + Streamable HTTP（空位即卖点） |
