---
name: journal-2026-12-06-poc8-ocr
description: PoC-8 战报：OCR 能力接入全绿——ppocr-rs PP-OCRv6 tiny 图片面端到端（上传→OCR→检索命中），hayro/lancedb bytemuck 冲突判例
project: rdg-mcp
status: done
tags: [journal, poc, ocr, ppocr, pdf, images]
---

# PoC-8 战报：OCR 能力接入（2026-12-06）

> 触发：用户问「OCR 能力呢」。此前 OCR 面留空（扫描 PDF 如实
> 返回 None，图片文件完全不支持）。
> **结论：图片面全链路全绿——上传图片 → 生产容器内 OCR →
> lancedb 索引 → MCP hybrid 检索命中。**

## 验证链（全绿）

| 步骤 | 结果 |
| --- | --- |
| 模型 init（首用下载 6.2MB） | ✅ models ready（ppocr-rs 内建源链） |
| 真图 OCR（reader_rs 资产） | ✅ 识别出 READER SMOKE 12345 |
| 生产容器 upload（png） | ✅ 1 chunk（S3 留档 + OCR 提取 + 索引） |
| MCP search「READER SMOKE」 | ✅ hybrid 命中 tests-ocr-text.png#0 全文 |
| 13 单测 | ✅（含门控 OCR 冒烟 + 真资产 gated） |

## 实现

- rdg-core ocr 模块：引擎懒加载单例（OcrEngine 进程级复用）、
  init_models 预下载、models_ready 诊断；缓存自管
  （RDG_OCR_CACHE_DIR / 平台缓存 rdg-mcp/ocr-models）
- extract_text 集成：图片扩展（png/jpg/bmp/gif/webp/tiff/tif 8
  种 + image/* content-type）→ ocr_image_bytes（EXIF 方向、
  alpha 白底合成、首帧语义——reader_rs 预处理契约）
- 引擎不可用/空识别如实 None（不硬失败，调用方 skip）

## 关键判例

1. **hayro 0.7 与 lancedb 0.21 硬冲突**：lancedb 钉
   bytemuck_derive ">=1.8.1, <1.9.0"，hayro 要 1.25/1.10——
   cargo 无法同时满足。**当前取舍**：hayro 剔除（扫描 PDF 整页
   渲染暂缺——无文本层 PDF 仍 None），图片面先行；待 hayro
   兼容版或 ppocr-rs 自带渲染路径后补扫描 PDF
2. 容器模型缓存在 /home/rdg/.cache（可写层非 volume）——
   重建重下 6.2MB 可接受，持久化后置
3. OCR 测试门控形：models_ready() 挡 CI（无模型跳过）+ 真资产
   盘缺失跳过——know-mcp materials.rs 判例同形

## 现网能力面（8791）

text / md / html（提取）；pdf（文本层 + 无文本层 None 留 OCR
渲染位）；**图片 8 种（OCR）**；入库通道：ingest_text /
download_and_ingest / POST /api/upload；检索：keyword / vector /
hybrid（lancedb on S3，重启不丢）。
