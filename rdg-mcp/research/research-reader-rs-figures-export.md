---
name: research-reader-rs-figures-export
description: reader_rs figures 图片本体导出四路与 export 一键提取：PDF XObject 直抽、图题对齐启发式、manifest 结构（第 6/7 篇）
project: rdg-mcp
status: done
tags: [research, reader_rs, figures, pdf, images, export]
---

# reader_rs figures 与 export（第 6/7 篇）

> 源：src/figures.rs（507 行）与 lib.rs 的 run_export。上级：[[research-reader-rs-overview]]。
> 定界（S010）：只负责提取存储与文本对齐，图表理解归调用方 Agent 的多模态侧。

## FigureOut 元数据形态

kind（page / pdf-image / md-ref / zip-asset / file）+ anchor（定位回文档的锚）+
caption（图题候选，Option）+ context（图题后 2 行上下文）+ file/bytes/format。
行式输出：figure: kind | 锚 | 图题或- | 落盘路径 | 字节数B。

## PDF 路：内嵌位图 XObject 直抽优先

走查页 Resources/XObject 的 /Subtype /Image：

- XObject 两种形态：引用（共享资源树）或 Resources 内联字典（论文 PDF 常见）
- Resources 可继承自 Parent（沿 Pages 树上溯，跳数上限 32 防环）；
  只认引用形态的 Resources，内联字典放弃该页内嵌图（v1 口径）
- DCTDecode：原字节即 JPEG 直抽（论文插图的正确本体）
- FlateDecode：解压原始像素按色彩空间重组（DeviceRGB 3 通道 / DeviceGray 1 通道）
  再编 PNG；CMYK / Indexed / JPX / CCITTFax / LZW 等 v1 跳过（如实不计）
- 64MB 上限防解压炸弹（width * height 也校验）
- 页有内嵌图就不出整页渲染；页无内嵌图且 needs_ocr（扫描页）才回退
  hayro 整页渲染 PNG（扫描书形态：整页位图即图本体）

图题对齐：页 markdown 文本层找第一个「图N-M / 表N-M」形态行（is_caption_line
启发式，兼容全角横线、页码前缀、编号分隔 - — – . ．），取图题 + 后 2 行非空上下文；
扫描页无文本层 caption 为 None。

## markdown 路

正则解析 ![alt](path) 引用：远程引用不抓取（单调用零网络）；相对路径按 md 所在
目录解析；悬空跳过不算错误；alt 非空即图题。

## anydoc 家族路：zip 直读

anydoc 公开 API 丢弃 assets（S010 实证），故 zip 直读内嵌图片部件原字节：
扩展名命中图片面即导出；锚统一正斜杠（zip 部件路径规范形态，Windows 反斜杠
会跨机漂）；legacy 二进制容器族（.doc/.ppt/.xls/.xlsb 等 OLE/BIFF）v1 无图可导
如实返回空。

## 图片文件路

本体即自身，原字节复制，kind = file。

## 落盘名清洗（sanitize）

只换路径分隔与 Windows 非法字符（/ \ : * ? " &lt; &gt; | 换 _），
保留 CJK——全 ASCII 化会把中文书名变全下划线且互相撞名（D47 首验踩到）。

## export 一键提取（run_export，lib.rs）

输出目录（缺省 &lt;文件名&gt;-export/）：

- text.md：连续全文（extract text 同形态）+ text.json：units 全量（机器用）
- pages/p0001.md：逐单元 markdown（needs_ocr 提示行保留）
- images/：图本体（figures 同源四路）
- manifest.json：对齐索引——units（no/kind/needs_ocr/行数/page_file）与
  figures（锚/图题/文件）+ counts

设计闭环：导出目录可直接 reader search 二次复用——pages/ 是 markdown（支持格式），
命中行带 pages/p0012.md 前缀即回原文档定位。这就是「导出即建可检索语料库」。

## MCP 封装视角

- 图本体文件路径是 MCP 返回 FileContent/图片 attachment 的天然来源；
  caption + context 对齐元数据让调用方多模态模型带着上下文识图
- XObject 直抽（DCT 原字节）保真度高于整页渲染——MCP 面图片质量承诺
  应区分这两路
- export 的 manifest.json 可作为 MCP「深度索引」工具的产物格式直接沿用
- 图题启发式（图N-M/表N-M 行）对中文论文文档命中率高的实证经验可复用
