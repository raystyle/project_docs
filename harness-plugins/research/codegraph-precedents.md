---
project: harness-plugins
tags: [research, codegraph, tree-sitter, decision-input, harness-call]
---
# harness-call 内置代码图谱:深度档先例研究(2026-12-06)

用户令:我们自己的插件缺失项目的代码图谱和图搜索能力(服务 evo 流程),研究让 harness-call 内置实现。

## 需求对齐(先盘点)

evo 体系现有三张图全是"文档/运行时账",没有代码结构图:evo.json 边表(手工声明的事实→派生)、code_anchor(ast-grep 模式点查询,无符号级)、遥测(运行时)。缺口:污点反查要代码级(改 telemetry.rs 波及哪些调用者,文档边看不见)、子 agent brief 的波及面要调用账。

## 研究结论(五线,深度档三面走完)

**栈裁定**:tree-sitter crate + 每语言 walk-based extractor(直接 node.kind() 字段匹配,不用 query DSL)+ 保守 resolver(同文件优先>项目内唯一同名>歧义标记不连)+ petgraph 邻接表。语言:rust/javascript/typescript/python/bash/md 六语言 crate。

**淘汰裁定**:
- stack-graphs:**已归档**(2025-09 停更)且 Python 坑密(#497/#402/#408/#440/#464:kwargs/lambda/跨包全炸)——长期依赖禁入,思想可抄
- tree-sitter-graph DSL:2024-12 停更,同停滞态,不采
- SCIP:生产侧 Rust(rust-analyzer scip 子命令)/Python 白嫖可行,但 JS/TS/Shell/MD 无成熟 indexer,双栈=两套真相与"同图时间源不混"纪律冲突——只做未来互导格式
- glean/kythe:万仓亿符号规模问题,我们 10k 节点,纯负债

**先例参照**(只抄思想不抄 GPL):
- briancai/code-analyzer-cli(GPLv3 ★11):最小实现形最佳参照——TreeSitterExtractor trait 四方法(extract_functions/classes/calls/imports)、每语言一文件 10-20KB、resolver 三分类(resolved/ambiguous/unresolved 保守无猜)、CLI 面 map/symbols/definitions/references/call-graph/impact 正对需求
- sdsrss/code-graph-mcp(MIT ★101,2026-11 活跃):深度参照——BLAKE3 Merkle 增量(28ms noop)、sqlite 存图、**盲区披露表极诚实可直接抄**(module::Type::method 不出边/同名歧义丢弃/字符串派发无边);实测 caller 问题 -41% turns

**命令面**:结构化子命令不做自然语言——`harness-call codegraph <index|defs|refs|callers|callees|impact|map> <符号>`;NL 形由 evo skill 层组装(gh-mcp graphify 的 BFS+词面锚依赖 LLM 消费侧,CLI 层不做 NLU)。**收编**:进 `harness-call graph code` 子命令族(deps 反查天然同族),文档边/code_anchor 并立正交(anchor=验收形态在不在,codegraph=符号怎么连)。

**MVP 依赖**:tree-sitter 0.25 + 六语言 crate(各自最新版,不追统一)+ petgraph 0.6 + ignore 0.4;+10-15MB 二进制,+1-2min 编译;存 `.claude/codegraph.json` 或 sqlite(flows.db 同模式)。

## 风险表

1. 语言 crate 版本碎片(0.23-0.25 并存)——锁各语言 crate.io 最新
2. Windows MSVC:全系常态绿(两先例三平台发布),无特殊坑
3. **名字解析精度天花板**(最重要):sdsrss 盲区表照抄披露——module::Type::method 无边/歧义丢弃/动态派发边界,输出标 `unresolved+原因` 不假装全知
4. 首版全量重扫(~2s/10k 节点,139 files/s 实测),Merkle 增量留 v2
5. GPLv3 传染:briancai 只抄思想(trait 形/三分类)不抄代码;MIT 参照可细读

## 待用户裁定

- 采纳 MVP 栈与命令面 → 走 adr 流程落地(implement 可派 evo:impl worktree)
- +10-15MB 二进制体积代价是否接受(单二进制分发原则下)
