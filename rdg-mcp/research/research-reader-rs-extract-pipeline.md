---
name: research-reader-rs-extract-pipeline
description: reader_rs 格式分派与提取管线：TextUnit 统一单元、PDF/anydoc/markdown/图片四路、GFM 分节算法与 part 分片（第 3/7 篇）
project: rdg-mcp
status: done
tags: [research, reader_rs, pdf, anydoc, markdown, parser]
---

# reader_rs 格式分派与提取管线（第 3/7 篇）

> 源：src/document.rs、src/pdf.rs、src/anydoc.rs、src/query.rs。上级：[[research-reader-rs-overview]]。

## TextUnit 统一单元（document.rs）

所有格式归一到同一单元形态，下游 search/extract/export 不感知格式差异：

- no：1 起序号（PDF 页码 / 其余格式节序）
- kind：UnitKind 三值，决定输出节头
  （Page：PDF 页与图片；Section：标题节；Part：无标题分片）
- lines：按阅读序的文本行
- needs_ocr：Option&lt;String&gt;，Some(原因) 表示文本层不可靠
  （扫描件、编码问题、乱码、空提取、图片）

分派顺序（extract 函数）：扩展名小写后依次判 pdf / md|markdown / 图片八扩展 /
anydoc::Format::from_extension，都不中给带全支持面列表的错误。is_supported 与
分派共用同一真源（目录批量遍历用）。

## PDF 路（pdf.rs，61 行薄封装）

- pdf_inspector::extract_pages_markdown：多栏阅读序 + needs_ocr 检出
- 外部 --pages 是 1 基 HashSet，pdf-inspector 要 0 基有序切片，
  换算是「减一 + sort + dedup」三步
- needs_ocr 页带 ocr_reason；--ocr 开启时收集 bad 页走 ocr::ocr_pages 回填 lines
  （OCR 文本非空才覆盖；needs_ocr 标记保留——OCR 结果仍属不可靠）

## anydoc 家族路（anydoc.rs）

先字节后路径双判定格式（from_bytes 魔数嗅探优先，from_path 兜底），
anydoc::to_markdown_bytes 出 GFM markdown，再进本地分节管线。

markdown 原文（.md）跳过引擎直接进同一条分节管线——节语义与 anydoc 家族完全一致
（P0016 决策：md 是一等公民不是特例）。

## GFM 分节算法（split_markdown，约 20 行核心）

- 按顶层 ATX 标题行分节（行首 1-6 个 # 后跟空白或行尾；7 个 # 不算标题）
- 代码围栏（``` 开合）内的 # 行不分节（in_fence 状态机）
- 节内行原样保留（表格、列表、代码块保形）；行尾空白 trim；空行丢弃（行号紧凑）
- 全文无标题：整篇一个单元走 part 分片

分片预算 PART_LINE_BUDGET = 200 行（对齐 PDF 页约 40-60 行的量级）：

- 无标题整篇：按 200 行切 part
- 有标题但单节超 200 行：该节切 part，单元号全局连续（短节仍是 section）
- 天花板注记：不处理 ~~~ 围栏与行内转义 #（罕见），升级路径是引解析器

## query 路（query.rs）

to_markdown 统一转 markdown：md 原文直读、PDF 走 pdf-inspector、anydoc 家族走
统一引擎；mq_lang::parse_markdown_input 后 DefaultEngine::eval 跑表达式；
非匹配节点产空渲染，过滤空串得干净结果（S007 PoC 实证）。图片专属指路错误
（无文本层，提示改用 extract --ocr）。

## MCP 封装视角

- TextUnit 就是 MCP 工具返回的自然粒度：content blocks 按 unit 分块，
  needs_ocr 直接映射为块级 annotation
- 分节算法极轻（状态机 + 行预算），MCP 服务若需重组或二次分块可直接移植
- PDF 页码 1 基 / 引擎 0 基的换算坑在 pdf.rs 里已有标准写法
- anydoc 魔数优先识别意味着扩展名不可信场景已兜住——MCP 层不必再做格式探测
