---
name: research-reader-rs-testing-engineering
description: reader_rs 测试与工程体系：六层测试、夹具现造策略、文档即代码体系、CI 门禁、版本分支模型（第 7/7 篇）
project: rdg-mcp
status: done
tags: [research, reader_rs, testing, ci, docs, engineering]
---

# reader_rs 测试与工程体系（第 7/7 篇）

> 源：tests/（约 3000 行）、Cargo.toml、AGENTS.md、docs/README.md、ROADMAP.md。
> 上级：[[research-reader-rs-overview]]。

## 六层测试体系（G005/G006 规范，D31-D34 建成）

| 层 | 载体 | 断言面 |
| --- | --- | --- |
| 单元 | src 内 mod tests | 纯函数核（分节、filter、判新、档位三级、pin 表） |
| 集成 | tests/cli.rs（2080 行） | CLI 冒烟 + 正负例 + --llms 漂移守卫 |
| 冒烟 | tests/smoke.rs | 全格式活体（现造 pdf/md/csv/epub + anydoc 官方语料九族） |
| 回归 | tests/regress.rs、snapshot.rs、corpus.rs、mirror.rs、materials.rs | insta 全量输出快照 + external 样本 sha256 + mirror API 直测 |
| 验收 | tests/accept.rs（cucumber BDD） | Gherkin 场景驱动（harness = false 自管输出与退出码） |
| 属性 | proptest（内嵌 lib.rs） | 页范围解析 roundtrip/shrink 反例 |

关键策略：

- 夹具现造优先：测试 PDF 用 lopdf 现造、EPUB 用 rbook builder、docx 用 zip 现造
  最小 OOXML——不进仓的二进制资产只有两类例外（Word COM 现造的 legacy.doc
  CI 无 Word 不能现造；GDI+ 现造的 ocr-text.png/tiny.jpg 门控资产）
- corpus.rs：anydoc 官方 fixtures 71 件全量逐件快照（含 malformed 负例与 abuse
  滥用件；stderr 绝对路径归一 &lt;repo&gt; 保快照跨机稳定）
- materials.rs：E:\研究资料 全语料 gated 基线（manifest 钉 sha256，盘缺失整体跳过
  CI 免跑——真语料门控测试的范例）
- mirror.rs 用独立 test target：READER_MIRROR env 变更需隔离（本机一次性 HTTP
  服务 + 合成 pin）
- insta 禁静默 accept：diff 必人工审

## 文档即代码体系（dev-evo，2026-09-16 迁移）

- AGENTS.md 五节合同（Commands / Must / Must not / Read first / 环境）
- docs/adr：架构决策（rejected 也入册；ADR-0002 anydoc 双轨、ADR-0003 OCR
  管线、ADR-0004 镜像三级回退等 6 篇）
- docs/requirements：REQ 登记（draft 到 implemented 带 trace；D 号即 REQ 号
  口径，历史 D01-D47 留档）
- docs/research + poc：S 编号研究档案（六态标注：实证到直觉，规范 G002）
  + PoC 原型产物（s006-ocr、s010-chart-geometry）
- docs/diary：一天一篇过程留痕（一事一提交钩子）
- docs/guide（G 编号元规范）与 guides（任务导向）双目录并存裁定
- docs/aidoc：库 API 投影（cargo aidoc 生成物进 Git，漂移门禁
  cargo aidoc --check --strict；missing_docs deny 强制 /// 完整）
- 旧四原语（PRD/GOAL/PLAN/TODO/INDEX）已清退，知识融入 ADR-0006

## 文档门禁四件（.tools/，uv run --script 载体）

- md-char-scan.py：G004 禁字机检（emoji/破折号/Unicode 箭头/智能引号）
- md-heading-scan.py：标题括号规范
- md-ref-scan.py：仓内引用断链扫描（豁免清单文件）
- md-replace.py：中文与反斜杠路径安全的字面替换（Windows 侧禁 sed 批改中文）

## CI 与门禁（ci.yml 三系统矩阵）

- cargo fmt --check + clippy -D warnings + test --locked + test --doc
- 文档四件 + PEVO 骨架合规自检（PEVO_CHECK_ALLOW 豁免正则在册制）
- Windows 优先验证；五端 4 机测试矩阵（WSL/lan-win/lan-ubuntu/lan-linux/lan-mac）
- 发布走 R008：tag 触发 release.yml（五平台资产 + sha256 边车）+ 镜像腿
  （mirror job 与 mirror-models 周更）

## 版本流程（D45 版本分支模型）

- 版本工作落 dev/v&lt;版本&gt; 分支承载与验收，全绿后 fast-forward 合并 main 打
  tag 发布；main 唯一发版源，发版窗口冻结
- 版本载体唯一权威 Cargo.toml（Cargo.lock 是生成投影随封版重生；CHANGELOG 是
  历史记录非载体；载体外版本号即第二真相发现即清理）
- semver 判据成文：文档批与修复取 patch、能力新增取 minor、契约破裂取 major

## 工程纪律亮点（rdg-mcp 可直接继承）

- missing_docs deny + clippy 三连 deny：契约注释与代码强制同步
- 「单一真源」反复出现：版本号只在 Cargo.toml、--llms 自活 clap 树渲染、
  is_supported 与分派共用真源、pin 表与 rev 同步单测钉住——反第二真相纪律
- 夹具现造 > 资产进仓：可再造的都不进仓，进仓的都带来源与 sha256 说明
- 退出码语义分级（操作失败 2 / 诊断发现 1）与错误信息带「下一步 CTA」
- 事实性断言标六态：文档里每个论断带证据等级，实证滥用即未完成
