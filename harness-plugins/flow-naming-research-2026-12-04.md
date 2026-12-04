---
project: harness-plugins
tags: [research, flow, naming]
---
# flow 命名对照研究:evo 五流程 vs 业界标准

用户疑点:adr/spec/refine/gov/ship 不太专业。研究三道(GitHub/Web/实证)对照结论:

## 业界标准流程词汇

| 我们的流程 | 业界标准词 | 先例 |
|---|---|---|
| adr | **ADR / RFC / Design Doc / Decision Record**——业界最成熟的词,零偏差 | Nygard ADR(2011)/ npryce/adr-tools 5.8k stars(doc/adr/ 九条自吃狗粮)/ rust-lang/rfcs(FCP 生命周期)/ adr.github.io(AKM 体系) |
| spec | **Spec / RFC / convention**——spec-driven development 是 AI agent 时代新热词 | gemini conductor 3.8k stars(Context→Spec&Plan→Implement)/ specscore(spec/features/plans)/ Rust std 的 ACP |
| refine | **Refactoring / Review / Tech-debt reduction**——Fowler 词汇,refine 是合理变体 | rust-lang/rfcs README 明言 refactoring 走普通 PR 不走 RFC(= 我们的 refine 定位一致) |
| gov | **Governance / Audit / Hygiene**——governance 是标准词,缩写 gov 常见于 org 面 | - |
| ship | **Release / Preflight / Readiness gate / Cut a release**——ship 是行业口语,release gate 是正式词 | git-cliff 12k / conventional-changelog 8.5k(conventional commits 生态) |

## 判定:五个词全部在业界词汇表内,没有生造词

- 最强的对齐证据:npryce/adr-tools 用 ADR 记录自己的工具决策(doc/adr/0001-record-architecture-decisions.md)——与 evo 决策笔记进 vault 同构
- Conductor 的 track(spec.md + plan.md + implement + review + revert)与 evo 循环(adr→spec→refine)结构同构,词汇面 spec/plan/implement/review 完全重叠
- Rust RFC 生命周期(pre-RFC→FCP→active→implemented→postponed)比 evo adr 流程细,但核心词一致

## 可收紧的两点(非必须)

1. flow 节点名 research/pitfalls/implement/record vs Conductor 的 spec/plan/implement/review——record 语义偏弱(业界叫 decision/log),可考虑改 decision
2. ship 若要正式化可叫 release-gate,但 ship 保留口语性也是业界常态(很多公司 CI 就叫 ship/preflight)

## 结论

命名专业度达标;真正的问题是**流程名与业界的一致性没写进文档**(没人知道 adr=RFC 同类、refine=refactoring)。修法:各 SKILL.md 首节加一行业界对照(如 refine 首节加 Refactoring/Fowler 词源),不改名。
