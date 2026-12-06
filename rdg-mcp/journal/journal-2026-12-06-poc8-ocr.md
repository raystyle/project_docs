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
