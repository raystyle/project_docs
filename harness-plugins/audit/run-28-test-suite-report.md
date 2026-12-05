---
project: harness-plugins
tags: [audit, report]
---
# audit run #28 报告卡:本仓测试套件自审(2026-12-05)

| 面 | 结果 | 证据 |
|---|---|---|
| 代码覆盖 | ⚠ llvm-cov 未进工具链,分支无数字 | 31 测试功能全绿 |
| 输入输出 | ✅ 边界有测(glob 八断言/词边界) | lib.rs tests |
| 需求映射 | ❌ 零承载(ADR 验收形态无测试锚) | — |
| 正负覆盖 | ✅ 负例密度尚可(md-guard deny 三态/comment 噪音判定) | hookctl tests |
| 错误枚举 | ⚠ hook 超时分支裸奔(write_timeout 无测试) | — |
| 未知分类 | ✅ 无未分类行为(本轮未发现) | — |
| 混沌 | ✅ 坏JSON→fail-open 实弹;MCP 断端降级 | 本会话实录 |

**Verdict: HOLD(5 缺口)** — ①需求映射零承载 ②llvm-cov 工具链缺 ③mutation 零跑 ④hook 超时分支无测 ⑤MCP 健康探测缺

修复优先级:④⑤(小活,直接影响生产韧性)> ②③(工具链,半天)> ①(流程面,需求锚机制设计)
