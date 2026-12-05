---
project: harness-plugins
tags: [research, vocabulary, flow, loop, graph]
---
# 流程概念体系补全:六静态 + 五动态,对齐 loop+graph 双核心(2026-12-05)

用户裁定:概念不完美,修正补齐到业界最完美状态,且符合 loop(循环)与 graph(图)双核心。

## 完整概念体系(11 概念)

### 静态面(六,已定形)

边界 boundary / 锚 anchor / 覆盖 coverage / 目标 goal / 门 gate / 产物 artifact——见 six-concept-vocabulary.md。

### 动态面(五,本论补齐)

| 概念 | 本仓现形 | 业界最强同形 |
|---|---|---|
| **收敛 convergence** | ship 五门全绿 = flow 收轮;converge 循环(spec-kit 实锤) | spec-kit /speckit-converge:Repeat until convergence reports Converged;数学不动点迭代同形 |
| **回喂 feedback** | 验证结果回改进规则(写作纪律链尾回链首;spec verify 节) | control theory 闭环控制;PDCA Act 节;rustc error-driven 迭代 |
| **传播 propagation** | 改事实源 → STALE 链(派生物全链回看);flow deps 未齐 done 被拒 | Bazel 增量构建(dependency analysis:改一处重建受影响闭包);make 传递依赖 |
| **污点 taint** | harness-call graph deps <路径> 反查影响面(改前闭环第一步) | taint analysis(安全分析);影响面分析 impact analysis |
| **闭环 closure** | deps 传递闭包决定可跑集(flow runnable);规则↔文件双向覆盖图 | GHA needs 闭包;拓扑排序的可达集 |

## 体系整合:loop × graph 双核心怎样串起 11 概念

loop(时间维)与 graph(结构维)正交;11 概念在两维上各就各位:

- **一轮回 = graph 上的一次遍历**:开轮(loop 起点)→ 拓扑序推进节点(graph 传播)→ 每节点过门(gate)→ 产物(artifact)落锚(anchor)→ 全节点收敛(convergence)→ 回喂(feedback)改进下轮输入 → 循环
- **边界/覆盖/污点是 graph 的约束三件套**:边界=本节点可写子图;覆盖=子图 ⊆ 声明;污点=改动的影响子图
- **目标/门/产物是 loop 的执行三件套**:目标=本轮单元;门=过门判定;产物=本轮输出
- 收敛 = loop 的终止条件(graph 全绿);回喂 = loop 的学习(graph 演进)

## 修正项(对既有六概念的升级)

1. 「锚」升维:静态锚(事实源)之上还有**动态锚**(产物回锚——vault 笔记 wikilink 回指来源 graph 节点,backlinks 即动态锚网)
2. 「门」分两类:同步门(lint/hook,编辑与提交时点)与异步门(ship/tlm,发布与运行时点)——业界 required check 是同步 CI 门,我们两类齐
3. 「产物」须有归宿判据:flow 状态(进程内)/vault(跨会话)/测试(可执行断言)/git 提交(不可变)——四归宿,产物无归宿 = 流程债务

## 判定

11 概念齐备且两维正交,体系闭合:static 六(空间)+dynamic 五(时空)+loop×graph 骨架。业界无单系统集齐(spec-kit 缺 graph、Bazel 缺 loop 学习、GHA 缺溯源)——我们的完整性来自组合创新而非单点。
