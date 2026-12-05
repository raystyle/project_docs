---
project: harness-plugins
tags: [research, rsi, evo]
---
# RSI(递归自进化)概念研究:先例对照与体系定形(2026-12-05)

用户点题:自省/递归自进化/RSI 概念在我们体系隐含未显式。先例主源 lobehub/awesome-rsi(1.2k stars,RSI 研究地图)+ 形式化论文(Gödel Machine 2006/STaR 2022/Darwin Gödel Machine 2025)。

## RSI 关键分层(awesome-rsi 定形,学界共识)

1. **self-refinement 自我精炼**:改进本轮输出,系统无持久变化——例:一次自纠错
2. **persistent self-improvement 持久自改进**:权重/记忆/技能/提示/harness/代码的改动带到下一轮——例:STaR 微调、skill 沉淀
3. **recursive self-improvement 递归自改进**:产生改进的机制本身是被改进对象——例:Gödel Machine(改自己的改码逻辑)、STOP(LLM 写脚手架改进脚手架)
4. **RSI substrate 基底**:暴露自身结构为可改对象,但不自动成环——例:插件体系本身

**证据三级**(区分吹与实):task gain(单任务分高)/ retained gain(改动跨任务留存)/ improver gain(改进机制更强,资源受控对照)

## 我们体系的 RSI 定位(逐层对号)

| RSI 层 | 我们已有 | 证据级 |
|---|---|---|
| self-refinement | 单轮内 lint 红→修(每轮 flow 的节点修正) | task gain |
| persistent self-improvement | evo 循环本体:refine 改代码留存(仓)/spec 规则留存(.claude/rules)/memory 判例留存/brain-md vault 知识留存 | retained gain(ship 五门+STALE 证据) |
| **RSI(机制被改进)** | **evo 插件本身被自己管**:md-guard 是自己流程的产物(md-governance 先例研究→herdr-ccoe 狗粮→引擎化);gov 消融自己的本地工具;**evo.json 的规则改规则** | improver gain 的雏形 |
| RSI substrate | Claude Code 插件面+hooks+skills——结构自暴露可改 | — |

## 定形结论

我们的 evo 循环 = harness-level persistent self-improvement(awesome-rsi 的 Harness-level RSI 类目),且已有第 3 层(真 RSI)的实际案例:md-guard 从判例到引擎就是『改进机制被改进』。缺的不是实现,是**词汇与自觉**:

1. 词汇:RSI 术语未进规则块——补『递归自进化纪律』
2. 自觉:RSI 证据三级未用于自评——每轮 evo 收轮时问一句:这轮是 task/retained/improver 哪级?(防止把 task gain 吹成 RSI)
3. 安全面(awesome-rsi Safety 节):自进化系统的坏状态阻断——我们的对应物 = md-guard deny 流程外写 + fail-open 红线(改自己的机制时不能把门改坏)



## 追补(同日):验收/评估/性能/AB对照

四概念业界同形与缺口已盘(验收=acceptance criteria 散在 adr;评估=evals+RSI 三级未分;性能=benchmark 零承载;AB=gov 对拍未推广)。定形进规则块;16 概念=structure×time×evidence 三维正交。
