---
project: harness-plugins
tags: [audit, gap-analysis, industry]
---
# 业界对照差距分析(run #33 续,2026-12-05)

以已研先例(github/spec-kit、Bazel、GH Actions、conductor、spec-kitty、awesome-rsi、Chaos Mesh)对照本体系:

## 业界有、我们缺

| # | 业界先例物 | 是什么 | 我们的缺口评估 | 值得补 |
|---|---|---|---|---|
| 1 | spec-kit preset/bundle/catalog 三级分发 | 组织级标准打包:规则集→预设→目录(私有 registry 空气隔离安装) | 我们只有 marketplace 单级;多仓共用规则集无打包形 | 低(单操盘手舰队不需要 org 级分发) |
| 2 | Bazel 远程缓存/分布式执行 | 跨机器构建缓存共享 | lint/test 每机全跑;但 33 测试 2s,成本不值得 | 否 |
| 3 | GHA workflow_dispatch/cron 触发器 | 定时/事件触发流程 | 流程全手动开轮;**定时自省轮(refine/spec 周期)业界是 cron 驱动**——我们有 CronCreate 道但没惯例 | 中:可建 cron 例行(如每周一 30 天 spec 周期回验) |
| 4 | spec-kit converge 的自动收敛判定 | 程序判定"实现收敛到 spec"(非 agent 自评) | 收敛=flow done(agent 报);**无人验 agent 报的真**——但 lint 六门+code_anchor 是程序验,半覆盖 | 中:flow done 可挂轻验(done 前跑相关门) |
| 5 | chaos 持续演练(Chaos Mesh Schedule) | 定时自动注入,非一次性 | 混沌是一次性实弹;舰队级定时演练无 | 低(lan 规模) |
| 6 | rsi_eval 评估框架 | RSI 方法的基准评估(跨轮 retained gain 量化) | RSI 三级是自评口径,无量化基准;evs(SLO 漂移)可代理 | 中:tlm 的 SLO 对比即 retained gain 量化道 |
| 7 | spec-kit living specs(spec 活文档随代码演进) | spec 是活文件非快照 | 我们的 rules 是活的(spec skill 回验),vault 决策笔记是快照不回更 | 低(决策快照是 ADR 本义) |

## 我们有、业界缺(反向确认优势,不列行动)

门禁双时点(编辑 deny + 发布门)/ 概念词表 16 条闭环 / flow 文件边界(strict deps 同构)/ 遥测混沌集成(span 留痕对拍)。

## 结论

真缺口就 3 个中优先级:③定时自省轮惯例(cron 驱动 spec/refine 周期)④flow done 挂程序验(agent 报完成前门自动跑)⑥RSI retained gain 量化(tlm SLO 道)。其余为低优先级或形态差异非缺口。



## 用户裁定(2026-12-05)

①org 级分发(preset/bundle/catalog):不需要——单操盘手舰队形态,marketplace 单级足够。
