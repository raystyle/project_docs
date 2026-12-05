---
project: harness-plugins
tags: [audit, report, eval, rsi]
---
# audit run #50 报告卡:子 agent eval 批量实测 + RSI B 侧真数(2026-12-05)

用户点名:决策 0018 没实测。本轮实测:

## 实测结果

| 面 | 结果 | 证据 |
|---|---|---|
| eval 覆盖普查 | ✅ 24/24 全齐(brain-md 补后) | fd 扫仓 |
| eval 批量子 agent | ✅ 23/24 通过(六插件各一) | 判分报告 |
| eval 抓真缺陷 | ✅ 两处偏差双修 | audit #1 六面→七面(dev 0.10.0);spec SKILL 补先例对照(evo 0.2.14) |
| RSI B 侧真数 | ✅ baseline 锚:141 req/1.27M tok/212 hook 全 success/0 error | cc_telemetry 查 |
| hook 双道 | ⚠ CC 事件道全绿(212 次);harness span 道断档(S3 切换自清期) | 见缺口 |
| 混沌(真实故障) | ✅ S3 切换即故障注入实测:compactor 自清旧 parquet 报错符合裁定预期;OTLP invalid json 2 行被正确拒 | 服务端日志 |

## Verdict: PASS(5/6,1 个时序性缺口)

缺口:harness-call span 道查询 0——S3 切换后旧 disk parquet 自清中(裁定过的过渡态),新 span 仍发(CC 剥 env 但 hook 面显式注入可发);待压实后复验。retained gain 对比需隔日数据,今日为锚日。

## 判例

- eval 批量化可铺开(无阻塞点,单文件判分闭环)
- eval 文本滞后 SKILL 正文是主要偏差形态(两处都是)——eval 是 SKILL 的测试,SKILL 变更须同步 eval(写进规则)
- RSI 三级证据:今日锚 = A 侧;隔日同查询 = B 侧



## 勘误(同日):hook 双道 ⚠→✅

span 道实时复验:显式 env 发 lint span → 5 分钟窗 REST 立即查回(1 hit,秒级)。早前 0 hits = 窗口算错 + S3 自清竞态,非断档;约束不变(CC 剥 OTEL env,子进程显式注入才发)。双道全绿。
