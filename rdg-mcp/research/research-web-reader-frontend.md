---
name: research-web-reader-frontend
description: Web 阅读器前端技术研究——foliate-js/pdf.js/readest 选型与嵌入方案
project: rdg-mcp
status: done
tags: [research, frontend, reader, foliate-js, pdf-js, readest]
---

# Web 阅读器前端技术研究（2026-12-06）

> 触发：用户裁定「研究下前端库和先例项目 我们的 web ui 前端
> 技术太匮乏了」+「加载原始文件在网页显示，pdf 和 epub 直接渲染」。

## 先验盘点（星空级）

| 项目 | ★ | 技术 | 对我们的意义 |
| --- | --- | --- | --- |
| **mozilla/pdf.js** | 54k | 纯 JS | PDF 渲染事实标准；浏览器原生 PDF 查看器就是它——**iframe 直链即可** |
| **readest** | 27k | Next16 + foliate-js + Radix + Tailwind | 商业级阅读器全栈先例（AI/S3/dnd 全家桶） |
| **foliate**（桌面） | 8.9k | GTK | 桌面形态参考 |
| **foliate-js** | 1.2k | **纯 ES 模块零构建** | **readest 的渲染内核**——EPUB/MOBI/AZW3/FB2/CBZ 全格式 |
| futurepress/epub.js | 7k | JS | 老牌但 API 陈旧（spinePos bug 族）；readest 已弃用换 foliate-js |

## 核心选型裁定：foliate-js + 原生 PDF

**foliate-js**（johnfactotum/foliate-js）命中我们全部约束：

1. **纯 JavaScript、原生 ES 模块、无构建步骤**——`import './view.js'`
   即用，与我们 include_str! 单文件服务形态完美契合（vendor 几个
   .js 文件进 assets/，无 npm/webpack 依赖链）
2. **格式全覆盖**：EPUB + MOBI + KF8(AZW3) + FB2 + CBZ +
   PDF（experimental，走 PDF.js）
3. **API 即 custom element**：
   ```js
   import './foliate-js/view.js'
   const view = document.createElement('foliate-view')
   await view.open('/api/raw/book.epub')  // URL 直开！
   ```
   relocate 事件给进度；goTo(CFI) 定位；paginator 分页重排
4. **readest 同款内核**——27k 星项目的渲染选择，久经检验
5. TOC/metadata/搜索全从书内解析——**EPUB 自带 OPF 元数据可
   反哺 entries 归一化**

**PDF**：浏览器原生（Chromium 内置 pdf.js）——`<iframe
src="/api/raw/x.pdf">` 即得完整阅读器（缩放/目录/搜索/打印全免
费）。需要统一观感时再升级显式 pdf.js embed。

**安全判例**（foliate-js README 铎示）：EPUB 含脚本内容，
blob: URL 同源无法 sandbox——**必须 CSP 阻断 book 内脚本**
（`Content-Security-Policy: script-src 'self'`）。我们的库
内容全部来自采集（不可信源）——CSP 是硬要求。

## 落地方案

```
书架阅读器改造：
1. /api/raw/{filename} 已落（原字节 + content-type + inline）
2. PDF → iframe src=/api/raw/x.pdf（原生查看器）
3. EPUB/MOBI/FB2 → foliate-view.open(/api/raw/x.epub)
   vendor foliate-js 模块文件进 assets/foliate-js/
4. CSP 头进 shelf 页响应
5. EPUB OPF 元数据回读 → entries 归一化（书内真源）
```

## 相关

- [[research-zotero-precedent]] 组织与元数据面
- [[journal-2026-12-06-poc8-ocr]] 追记 19-20