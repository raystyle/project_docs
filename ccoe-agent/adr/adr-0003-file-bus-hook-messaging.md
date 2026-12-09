---
adr: true
title: file-bus-hook-messaging-pattern
status: accepted
date: 2026-12-09
tags: [adr, architecture, messaging, watch-agent, board]
---

# ADR-0003:子 agent 消息传递 = 文件总线 + hook 通知(事件驱动)

## 背景

研究 eve 热载引擎(watchAgent,官方源码 `packages/eve/src/embed/watch-agent.ts`)时发现其机制——chokidar 文件监听→变更事件→回调——正是子 agent 间消息传递的天然骨架。watchAgent 本体是 dev 服务器私有件不可直接复用,但其模式可自建。

## 决策

**ccoe-agent 的子 agent 消息面 = 文件总线 + hook 通知**:

- 子 agent 写文件(`write_file` 落总线目录,各面一文件)
- 根 agent 侧 hook(chokidar 监听)感知变更→注入下一 turn 上下文
- 事件驱动,非轮询;跨进程天然成立(每个子 agent 独立进程写文件)

## 依据(三形对拍)

| 形 | 判定 |
| --- | --- |
| A. chokidar 文件总线(watchAgent 同款机制自建) | ✅ 选:跨进程/语言无关/持久留痕/与热载同款心智 |
| B. eve-ccoe 黑板(SQLite+turn pull) | 先例全验证(G1-G6 闸/四态变动提示/15 面实装)——闸与提示**经验直接继承**到 hook 侧 |
| C. hc_send(herdr 台消息面) | 已有但需台管理;boot 期掉消息坑 |

## 与 eve-ccoe 黑板的关系

eve-ccoe 黑板是本模式的 **pull 形**(turn 开始拉);本决策是 **push 形**(变更即通知)。闸(G1-G6:前缀/状态词/凭据形态/单写者/clear 双闸/保留)与变动提示四态(首拉 N/新增 N/键变 M/无变动/pull-failed 不伪装)在 hook 注入面同样适用。

## 后果

- 正:实时性(变更→下 turn 即见);零依赖(chokidar 是 node 生态标准件);审计天然(文件即日志)
- 负:文件写并发须原子写(临时文件+rename);总线目录要 gitignore;hook 感知≠模型可见——须走 instructions 注入面(eve 无 hook→模型上下文直通道,官方明确「hooks can't add text to the model's context; use defineInstructions」)
- **实现注意**:通知要进模型上下文,须用 `defineInstructions` 动态指令(`agent/instructions/` 目录的 .ts 形)读总线文件——hook 只负责触发 turn 边界,内容注入走动态指令面

## 关联

[[ccoe-agent/devlog]] · eve-ccoe 黑板先例(arch-card-0009/判例 G1-G6)· watchAgent 源码研究(2026-12-09 晚)。
