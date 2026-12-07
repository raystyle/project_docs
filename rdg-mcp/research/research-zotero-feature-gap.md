---
name: research-zotero-feature-gap
description: Zotero 7 完整功能与交互清单 vs rdg-mcp 现状差距对照（优先级裁定）
project: rdg-mcp
status: done
tags: [research, zotero, gap-analysis, ui, poc20]
---

# Zotero 完整功能交互清单 vs rdg-mcp 差距对照（2026-12-07）

> 补全 [[research-zotero-precedent]]（那份覆盖业务形态/元数据/UI 三栏；本份穷尽功能+交互面）。
> 源：zotero.org/support 14 文档页 + zotero/zotero + zotero/reader 源码 + schema.json 40 itemType。

## 一、已达标面（无需动）

| Zotero 面 | rdg-mcp 现状 |
|---|---|
| collect 四源 | ✅ 更强：zlib/arxiv/llms.txt/github + MCP 工具面 |
| 三栏 + 列排序 + 列宽拖动/折叠 | ✅ PoC-20（含 localStorage 记忆） |
| 统一 reader（PDF/EPUB） | ✅ iframe + foliate-js 真排版（open→init 修复后） |
| 去重 | ✅ s3_key 唯一判重（比 Zotero 词面匹配更准） |
| 深链/分享面 | ✅ #read= / #view= hash |
| MCP Resources（rdg://doc/） | ✅ 我们独有——Zotero 无 agent 面 |

## 二、差距清单（按用户价值 × 实现成本排序）

### P0——组织面（Zotero 核心，平表撑不住了）

| # | 差距 | Zotero 形 | rdg-mcp 落法（最小形） |
|---|---|---|---|
| 1 | **collections 层级组织** | 树形 collection，item 属多个（playlist 语义） | `collections` 表（id/name/parent_id）+ `item_collections` 多对多；左栏树 + 拖入即加 |
| 2 | **tags 多对多 + 标签选择器** | tag 独立多对多，左栏底部选择器过滤 | `tags` 表 + `item_tags`；MCP normalize_metadata 自动打标（我们独有优势：agent 自动组织）|
| 3 | **检索保存（smart collection）** | advanced search 存左栏动态视图 | 顶栏检索条件存 localStorage 起步（saved_searches 表后置） |

### P1——阅读器交互（标注是 Zotero 粘性核心）

| # | 差距 | 现成积木 |
|---|---|---|
| 4 | **TOC 侧栏**（跳章导航） | foliate-js ui/tree.js `createTOCView` + `view.goTo(href)` 零成本已 vendored |
| 5 | **划词高亮 + 笔记标注** | vendored view.js `addAnnotation/showAnnotation/CFI` 全 API 在；缺：划词弹层 UI + `annotations` 表（id/item_id/cfi/text/color/note） |
| 6 | 标注列表侧栏 + 跳转 | 依赖 #5 的表；filter/跳转纯前端 |
| 7 | 阅读位置记忆 | foliate `view.getCFI` → entries.last_location（一次 column + open 时 goTo） |

### P2——列表编辑面

| # | 差距 | 说明 |
|---|---|---|
| 8 | 行内编辑（点击改 title/creators） | 中栏单元格双击进编辑态 |
| 9 | 列显隐/重排（column picker） | 列头右键勾选 |
| 10 | 批量操作（多选+批量删/加 tag） | shift/ctrl 多选 + 批量面 |
| 11 | 键盘导航（↑↓/Enter/Del/字母跳转） | 中栏列表键盘面 |
| 12 | 高级检索（条件构建器） | /api/search 扩 query 语法（AND/OR/字段限定）——MCP search_content 同享 |

### P3——不做或后置（裁定）

| 面 | 裁定 | 理由 |
|---|---|---|
| CSL 引用/Word 插件/Quick Copy | **不做** | agent 形态非论文写作（前轮裁定维持） |
| sync/groups/mobile/web library | 不做 | 自托管单机 PoC；MCP 就是我们的 remote 面 |
| browser connector | 后置 | MCP download_and_ingest 已覆盖；真插件是新战役 |
| 40 itemType schema | **不做宽表** | kind（pdf/ebook/text/html/image）够用；`extra` JSON 兜底字段思想可借（entries 加 extra TEXT） |
| webpage snapshot | 后置 | servo-fetch 引擎可做但非核心 |
| RSS feeds | 后置 | collect 面已有 arxiv search；RSS 监控是 scheduler + 新任务型 |
| related items / notes（standalone） | P2 后段 | 依赖 annotations 表先立 |
| duplicate detection（词面合并） | 不做 | s3_key 唯一已防重；词面合并误报是 Zotero 负先例 |

## 三、与 Zotero 的本质分岔（定位声明）

Zotero 是**研究者手动库**（浏览器 connector 抓 → 人工组织 → 写作引用）；rdg-mcp 是**agent 自动库**（MCP 采集/检索/归一化 → 人类只在 web 面阅读验收）。所以：
- Zotero 的 collect 半自动 → 我们的 collect 全自动（工具面 12 个）
- Zotero 的 organize 纯手动 → 我们该走 **agent 半自动**：normalize_metadata 已有词面归一化，扩展为自动打 tag/自动归类（这是超越 Zotero 的机会点，不是追平点）
- annotate（划线笔记）是唯一必须追平的**人类交互面**——阅读粘性所在

## 四、推荐战役序

1. **PoC-21 组织面**：collections + tags 两表 + 左栏树真数据化 + 标签选择器 + MCP 自动打标
2. **PoC-22 阅读器二期**：TOC 侧栏（零成本积木）→ 划词高亮（annotations 表 + CFI）→ 阅读位置记忆
3. **PoC-23 列表编辑面**：行内编辑 + 多选批量 + 键盘导航

## 相关

- [[research-zotero-precedent]] 业务形态/元数据/UI（P0 吸收面已落地）
- [[journal-2026-12-06-poc8-ocr]] 追记 18-26（PoC-18~20 战报）
