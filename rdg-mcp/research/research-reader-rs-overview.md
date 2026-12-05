---
name: research-reader-rs-overview
description: reader_rs 源码研究总览：定位、模块地图、数据流、依赖选型与发布面（v0.12.0 拆解第 1 篇）
project: rdg-mcp
status: done
tags: [research, reader_rs, rust, architecture]
---

# reader_rs 研究总览（第 1/7 篇）

> 源仓：D:\repos\reader_rs（GitHub raystyle/reader_rs，MIT，v0.12.0，2026-11-26 快照）。
> 研究日期：2026-12-05。目的：拆解其代码与工程细节，供 rdg-mcp（reader 的 MCP 封装）
> 复用其能力面、输出契约与工程实践。

## 定位

Agent 原生文档阅读、搜索与提取 CLI。解决「多格式文档的文本层不稳定、不好解析」问题：
本地文档读文本层，给 agent 稳定可解析的输出（行式标记、grep 语义退出码、JSON 包膜）。

边界（AGENTS.md 五节合同）：

- 只读，不渲染不编辑；图表模型理解归调用方多模态侧（S010 T3 已拒）
- 单二进制单调用无交互无守护进程；机器可读优先于人类美观；错误走 stderr
- 质量承诺面向英文与中文内容
- 仓间分工：ark 管五端安装与版本分发，omc 管舰队治理，reader 专注文本层读取

## 双 bin 入口

Cargo.toml 定义 `reader` 与 `rr` 两个 `[[bin]]` 指向同一个 `src/main.rs`（15 行薄壳，
只调 `reader_rs::run()`）。self update 替换时双名一起换，命令面不感知别名。

## 模块地图（src/，约 4400 行）

| 模块 | 行数 | 职责 |
| --- | --- | --- |
| lib.rs | 937 | clap CLI 定义、run() 分发、页范围解析、帮助面模板 |
| selfupdate.rs | 926 | self update：双通道查新、三步舞自替换、更新锁 |
| mirror.rs | 665 | OCR 模型 pin 表、三级回退下载、latest.json 解析 |
| ocr.rs | 598 | hayro 渲染 + ppocr-rs 推理、引擎构建三级探测、ocr 三子命令 |
| figures.rs | 507 | 图片本体导出四路（PDF XObject / md 引用 / zip 部件 / 图片自身） |
| anydoc.rs | 276 | anydoc 家族出 GFM 后按顶层标题分节、200 行 part 分片 |
| output.rs | 242 | JSON 包膜（ok/data/error + meta）、--filter 点路径裁剪 |
| introspect.rs | 207 | --llms 手册：自活 clap 命令树渲染 markdown/JSON |
| document.rs | 144 | 扩展名分派、TextUnit 统一单元、图片八扩展名单页 |
| batch.rs | 103 | 目录递归批量搜索、text/json 两形态聚合 |
| query.rs | 120 | 全格式转 markdown 后跑 mq 表达式（mq-lang） |
| search.rs | 106 | Matcher（字面/正则/忽略大小写）与 Hit 收集 |
| pdf.rs | 61 | pdf-inspector 薄封装：页提取 + needs_ocr + OCR 回填 |

架构不变量：所有提取路径最终产出 `document::TextUnit`（no/kind/lines/needs_ocr），
search/batch/extract/export 全消费同一单元形态；PDF 直连 pdf-inspector 保页契约，
其余格式走 anydoc 出 GFM markdown 再分节（ADR-0002 双轨）。

## 数据流

文件经 document::extract 按扩展名分派出 Vec&lt;TextUnit&gt;：

- pdf：pdf-inspector::extract_pages_markdown（0 基页切片）
- md：原文直读
- anydoc 家族：anydoc::to_markdown_bytes 后 split_markdown 分节
- 图片：无文本层恒标 needs_ocr，--ocr 时 ocr_image 回填

下游：search 用 Matcher 出 hits；extract 按 offset/limit 分页；query 转 markdown 后
mq-lang eval；figures 四路导出图本体 + 图题对齐；export 聚合落目录。

## 依赖选型

| 依赖 | 用途 | 选型依据 |
| --- | --- | --- |
| pdf-inspector 1 | PDF 布局管线（多栏阅读序、needs_ocr 检出） | S001 双通道核实 |
| anydoc 0.2.4 | Word/EPUB/Office/CSV 家族统一引擎（firecrawl，MIT） | S004 双路线实测、ADR-0002 |
| mq-lang 0.8 | jq 风格 markdown 查询 | S007 |
| hayro 0.7 | PDF 页渲染位图（vello CPU） | S006 PoC 实证 |
| ppocr-rs（git rev 钉死） | PP-OCRv6 原生 CPU 推理 | S008 双优胜出 |
| ureq 3（rustls） | 模型下载与 self update（纯 Rust，守 musl 静态边界） | P0015 |
| lopdf 0.44 | PDF 内嵌位图 XObject 直抽 | D47 |
| zip 8.6 | anydoc zip 直读 + Windows 解 zip 资产 | D47 |
| image 0.25 | 位图传递/解码（已随 OCR 管线在依赖树，零新依赖） | S009 |

关键约束：ppocr-rs 未上 crates.io，git rev 钉死（d07857c3...）；mirror.rs 的 pin 表
抄自该 rev 的 models.json，单测 pins_match_pinned_ppocr_rs_rev 断言 Cargo.toml rev
与 pin 表同步：升 rev 必须重抄表，测试即红。

## 发布面

- 五平台资产：windows-msvc zip、linux-gnu/musl tar.gz、macOS aarch64/x86_64 tar.gz，
  均带 .sha256 边车
- profile.release：strip = symbols + lto = thin（codegen-units=1 不采纳，D35）
- lints：missing_docs = deny（库面公开契约以 /// 为准）；clippy 三连 deny
  （missing_errors_doc / missing_panics_doc / missing_safety_doc）
- 镜像 reader.ohmygh.com（R2 自定义域）：模型 + latest.json + 资产分发，
  READER_MIRROR 可覆盖基址

## 篇目导航

- [[research-reader-rs-cli-contract]]：命令面、--llms、JSON 包膜、退出码、分页 filter
- [[research-reader-rs-extract-pipeline]]：TextUnit、四路提取、分节算法
- [[research-reader-rs-ocr-mirror]]：OCR 管线、三级回退、pin 表
- [[research-reader-rs-self-update]]：双通道、三步舞、更新锁
- [[research-reader-rs-figures-export]]：图片导出四路、图题对齐
- [[research-reader-rs-testing-engineering]]：六层测试、文档即代码、CI
