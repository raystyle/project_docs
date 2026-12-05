---
project: harness-plugins
tags: [audit, baseline]
---
# audit 缺口②闭环:分支覆盖 baseline(nightly + cargo-llvm-cov,2026-12-05)

## Baseline 数字(首个真实分支覆盖数据)

TOTAL:行 20.86% / **分支 21.96%**(560 总分支,123 覆盖)/函数 18.29%

## 模块分级

| 级 | 模块 | 分支覆盖 | 判读 |
|---|---|---|---|
| 有测 | telemetry 52%/hookctl(有测) | ~50% | 单测锚着的模块 |
| 零测 | main 0%/runlog 0%/services 3% | ~0% | 无单测入口(命令面 = 集成态,靠 e2e) |
| 低 | util 30%/release 22% | ~25% | 部分测 |

## 判读(audit 判例:数字只作 baseline)

- 20% 分支覆盖是**首测数据**,不是灾难——本仓测试策略是 hook/纯函数单测 + flow/lint/ship 集成门(集成门不进 llvm-cov 统计)
- 零测模块(main/runlog/services)是命令面,由 ship 五门(真跑 harness-call lint/graph/flow)+ 状态栏 e2e 把守——**单测盲区 ≠ 无验证**,但 runlog/services 的纯函数段值得下轮补
- 后续:CI 不跑 nightly(成本),baseline 进 vault 即为锚;下轮 audit AB 对照用同命令

## 工具判例

- branch coverage 需 nightly(-Z coverage-options=branch);stable 只给行覆盖
- cargo-mutants --in-place 会重写源文件行尾(CR 副产物)——用默认 scratch 模式,别用 --in-place
