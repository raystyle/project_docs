---
name: research-zotero-precedent
description: Zotero 业务形态/元数据模型/UI 研究对照（rdg-mcp 书架与元数据管理参考）
project: rdg-mcp
status: done
tags: [research, zotero, metadata, ui, precedent]
---

# Zotero 先例研究：业务形态、元数据、UI（2026-12-06）

> 源：zotero/zotero（★16k，JavaScript/ESM）官方 schema API + 7.0
> 发布文档 + 源码（itemTree/collectionTree）。触发：用户裁定
> 「研究参考 Zotero 的业务形态、ui 和资料文档元数据」。

## 一、业务形态（collect / organize / annotate / cite / share）

Zotero 五动词：**收集 → 组织 → 标注 → 引用 → 分享**。我们对照：

| Zotero 动词 | rdg-mcp 现状 | 差距 |
| --- | --- | --- |
| collect（抓取入库） | ✅ 更强（Z-Library/arxiv/llms.txt/GitHub 四源） | 无 |
| organize（组织） | ❌ 只有 entries 平表 | **大**——无 collection/tag/检索保存 |
| annotate（标注） | ❌ 无 | 中——划线/笔记是阅读器核心粘性 |
| cite（引用） | 部分——`@rdg://doc/` MCP 引用 | 低（我们不做 CSL 面向 agent 非论文写作） |
| share | ❌ | 低（单用户 PoC） |

## 二、元数据模型（核心吸收面）

**Zotero 模式：itemType × 字段子集 + creators 数组 + baseField 映射**
（40 个 itemType；journalArticle 32 字段、book 30 字段）：

```
journalArticle: title, abstractNote, publicationTitle, publisher,
  date, volume, issue, pages, series, journalAbbreviation, DOI,
  ISSN, PMID, url, accessDate, language, libraryCatalog, rights,
  extra（自由字段兜底）…
creators: [{creatorType: author|editor|translator…, firstName,
  lastName}]（有序数组，多作者多角色）
```

**设计精髓**（值得抄的）：
1. ** itemType 定字段子集**——不是一张大宽表，是「类型感知」的
   字段集；`document`（通用文档）是逃生型
2. **baseField 映射**——`publicationTitle` 基映射到 `publication`：
   CSL 引用转换与跨类型排序不丢语义
3. **creators 是数组不是字符串**——排序（firstCreator 是列表列）
   与引用（et al. 缩写）都靠结构化
4. **tags 独立多对多**——扁平 + 层级 collection 并存（组织双模）
5. **extra 自由字段兜底**——schema 装不下的进 extra（key:value 行）

## 三、UI 形态（Zotero 7 三栏 + 阅读器）

**主窗三栏**：
1. 左：collectionTree（库/收藏夹树——My Library、分组、标签、
   检索保存 smart collection）
2. 中：itemTree（列表视图非卡片！20+ 可配置列——title/creator/
   itemType/date/year/publicationTitle，列选择器自选）
3. 右：itemPane（**Zotero 7 重设计**：垂直折叠 section + 侧导航
   ——Info/Tags/Notes/Attachments；顶部 header 常显
   title/author/date 摘要，Info 折叠也不丢）

**阅读器**：独立 tab 面——PDF/EPUB 统一 reader（重排版而非
原始视图），标注（高亮/ink/下划线）→ 注入 notes；暗色内容渲染。

**视觉**：Compact/Comfortable 双密度；全暗色模式（含内容面）。

## 四、rdg-mcp 吸收裁定（对照差距清单）

| 吸收项 | 落法 | 优先级 |
| --- | --- | --- |
| **元数据结构化**（本痛点） | entries 表加 `creators TEXT`（JSON 数组）、`date`、`publisher`、`url`、`doi`、`abstract`——Zotero 字段子集；采集面（zlib/arxiv）自带这些 | **P0 已在做** |
| **书名 title** | 已加 title 列 + backfill 任务 | P0 |
| **三栏 UI** | 书架改三栏：左 collection（kind 分组 + 检索保存）、中列表（title/creators/date/kind 列——**列表型非纯卡片**）、右 itemPane（元数据折叠 section） | **P0** |
| **列表列** | title（primary）/firstCreator/date/kind/chunks——Zotero itemTree 形 | P0 |
| 标注/划线 | 挂账（reader 二期） | P1 |
| tag/collection | 挂账（组织面二期） | P1 |
| CSL 引用 | 不做（agent 形态非论文写作） | — |

**形态融合裁定**：微信读书的**阅读体验**（封面/沉浸阅读）×
Zotero 的**组织与元数据**（三栏/列表/结构化字段）——书架页走
Zotero 三栏 + 封面模式可切；阅读器走沉浸式分页。

## 相关

- [[research-landscape-selfhosted-doc-libraries]] 全景
- [[journal-2026-12-06-poc8-ocr]] PoC-18/19 追记