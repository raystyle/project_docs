---
name: research-reader-rs-ocr-mirror
description: reader_rs OCR 兜底管线与镜像源链：hayro+ppocr-rs、三级回退下载、pin 表钉死、ocr 三子命令与档位三级（第 4/7 篇）
project: rdg-mcp
status: done
tags: [research, reader_rs, ocr, ppocr, mirror, download]
---

# reader_rs OCR 与镜像源链（第 4/7 篇）

> 源：src/ocr.rs、src/mirror.rs。上级：[[research-reader-rs-overview]]。

## OCR 管线总览（ocr.rs）

needs_ocr 页经 hayro 渲染为位图，ppocr-rs 原生 CPU 内核跑 PP-OCRv6。
tiny 档约 0.8 秒/页量级（S008 实测双优：质量与速度都胜过前任 pure-onnx 管线）。

- ocr_pages(path, page_nos, offline)：PDF 页级兜底。hayro Pdf 解析后逐页
  page_png 渲染，image crate 解码转 RgbImage，engine.recognize 出行级文本
  （空行滤除）
- ocr_image(path, offline)：图片文件整图 OCR。ImageReader 内容嗅探解码
  （多帧动图只取首帧）、EXIF 方向应用、alpha 合成白底后 recognize
- page_png：RenderSettings 2 倍缩放 + 显式白底——hayro 默认透明底会染黑位图
  （S006 踩坑 3）；此函数与 figures 整页渲染共用（D47 抽出）
- blend_alpha_on_white：out = (c * a + 255 * (255 - a)) / 255。
  透明像素直接丢 alpha 会按 0 处理染黑（与 hayro 同款坑）；
  无 alpha 格式补 a=255 走同路径结果不变
- ocr_options：threads 取 available_parallelism 自适应（P0017 用户裁定）

## 引擎构建三级探测（build_engine）

offline 为真：直接 ModelStore::resolve_pair(Offline)，未就位即报错
（错误信息带「去掉 --offline」CTA）。

在线：先零网络 Offline 探测（标记有效走快路径）→ 未就位 prefetch_pair
三级回退预取（mirror 模块）→ 预取凑齐再 Offline 解析 → 链败回退
ppocr-rs 原生 load_from_store（自带 HF 下载与 3 次重试，兜 pin 表漂移）。

## 档位三级（resolve_size，纯函数）

env READER_OCR_MODEL_SIZE（A/B 跑批器通道，最高）> 设置文件 model-size
（ocr switch 写入）> 默认 tiny。设置文件非法回退 tiny 并 stderr 提示；
env 非法直接报错。

路径不变量（值得抄的设计）：

- cache_dir：READER_OCR_CACHE_DIR（测试门控）> 平台缓存目录/reader/models
  （Windows %LOCALAPPDATA%，mac ~/Library/Caches，linux XDG_CACHE_HOME）
- settings_path 在缓存目录的兄弟位（with_file_name("model-size")）：两个不变量——
  测试指临时目录时设置文件也跟临时目录（hermetic，不泄开发者真机档位）；
  models 目录可整删而档位偏好不丢

## 镜像源链（mirror.rs）

### pin 表（静态钉死）

PACKAGES 两档四包（tiny-det / tiny-rec / small-det / small-rec），每包 4 件
（model.safetensors / config.json / inference.yml / preprocessor_config.json）
带字节数与 sha256，值抄 ppocr-rs models.json @ 钉死 rev。
单测 pins_match_pinned_ppocr_rs_rev 读 Cargo.toml 断言 rev 一致——升级依赖
必须重抄表。tiny 全家约 6.2MB，small 约 31MB。

### 三级回退下载（download_file）

源序：镜像（{mirror}/models/{repo}/{rev}/{file}）→ HF 直连
（huggingface.co/{repo}/resolve/{rev}/{file}）→ GitHub Releases models-v6 tag
（资产名扁平 {包名}-{rev 前 12}-{文件名}，恒 prerelease 防遮蔽 /releases/latest）。

- 逐源经 .part 临时件：bytes + sha256 双校验通过才 rename 落盘（原子）
- 下载器自建父目录（空缓存首用时包目录不存在，fs::write 对缺失目录 os error 3，
  ocr init 首版实测踩中）
- 并发写不经 ppocr-rs 私有锁：单件 rename 原子，最坏并发方多做一次全量哈希
- ureq 双 agent：探活 10s 全局；下载连接 15s + 收体 300s
  （大件慢链不断，坏链快速失败）
- FILE_LIMIT 64MB（ureq 3 默认 10MB 上限坑，M009）

### 只读判定

assess_file（Ok/Missing/Corrupt）与 assess_package 纯只读不写文件——
ppocr-rs 的 verify() 有建目录/取锁/写标记副作用，诊断场景禁用。

### latest.json

Tauri v2 形状（version + platforms map，条目 url/sha256/signature 可选），
self update 镜像通道共用；signature（minisign）解析不验，首轮不上保留字段。

## ocr 三子命令

- init [--size] [--offline]：逐件有效跳过、缺损重下（--offline 只校验），
  末尾 ppocr-rs verify() 全量校验补 .ppocr-rs.complete 标记（终检闸，
  pin 表漂移当场红）；不健康退出码 2
- doctor：只读诊断（两档四包判定 + 档位来源 + 镜像探活仅信息不改判定——
  内网机离线可用即健康）；healthy = 当前档双包完整；不健康退出码 1
- switch tiny|small：写设置文件并提示；env 已导出时警告本设置不生效；
  目标档未就位提示 init 不改退出码；恒 0

输出走 OcrOutcome{lines, healthy}：stdout 稳定行（ocr_init: 前缀 + ASCII token，
如 download mirror|huggingface|github、verdict ok）——lib.rs 的 emit_ocr 逐行打出，
退出码按 code_when_unhealthy 区分「操作失败 2」与「诊断发现 1」语义。

## MCP 封装视角

- OCR 是重操作（下载模型 + 秒级推理），MCP 工具应把它做成显式 opt-in 参数
  而不是自动兜底；needs_ocr 标记保留的语义（OCR 结果仍不可靠）必须透传
- 模型预取/诊断（init/doctor）适合做成 MCP 的管理工具或启动时 health check
- 三级回退 + pin 表 + 双 agent 超时这整套下载基建可整体复用
