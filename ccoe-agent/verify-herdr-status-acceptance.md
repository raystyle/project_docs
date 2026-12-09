---
title: 状态协议验收(含子 agent 场景+两枚验证事故)
date: 2026-12-09
tags: [verify, herdr, status, subagent]
---

# 状态协议验收(R2)

> 决策 [[ccoe-agent/adr/adr-0002-herdr-status-protocol]];坑史 [[ccoe-agent/research-herdr-status-pitfalls]]。全部判据=hc ls 运行值采样,非屏面/自报。

## 一、三场景实测(全过)

| 场景 | 判据 | 实测 |
| --- | --- | --- |
| 纯根 turn | working→idle 翻转 | ✅ 3 拍采样:working×2→idle,turn 2→3 |
| 子 agent 派出(probe) | 派出期 working、收口干净落 idle、不误报 | ✅ 1s 密采样:t+1~4s working(date 实跑)→t+5s idle,turn 4→5 单调 |
| 装饰面红线 | 无冻结/无拖 turn | ✅ 快速任务(probe 一条 date)收口即 idle,无挂 working |

## 二、验证事故两枚(比通过更有价值)

### 事故 1:假「全链通」
- 声明「重启后 hook 装载」——实况:**没重启**。kill 前进程 80393(21:41)一直活着,keys 打的 ctrl+c/npm run dev 被活 TUI 当消息吃掉(eve 甚至试图执行 npm run dev,exit 1 端口自占)。
- `agent=ccoe-agent` 字段出现=**eve 框架内置 OSC 上报**,与我的 hook 无关——指标骗过了验收。
- 真相链:进程 lstart(21:41)< hook 文件 mtime(22:02)⇒ 装载不可能;dev 日志 grep 到 14:01:46 `reload failed`(热加载吃的是中间态坏文件,报 `defineHook() unknown key(s)`;修好后**不重读**——内容未再变不触发 watch)。
- 判例:#107 假绿(自报≠验证)、#109(指标只认运行值)的双重复刻。

### 事故 2:重启方法错形
- 试图用 keys 重启活 TUI 内的程序=喂消息;**重启前必须 kill 进程并验死**(lsof 端口空),再 keys。
- 正形(已固化):`kill <pid> → lsof 确认 0 → keys 'npm run dev'`。

## 三、新坑两条(入 devlog)

1. **热加载失败无重试**:中间态文件触发 reload failed 后,修好文件不会自动重读——需 touch(强制 mtime 变)/再改/重启三选一。推论:**改 hook 后必须看 dev 日志有无 reload failed,绿 typecheck≠装载**。
2. **热加载分两形**:新文件(subagents/probe 新目录)首次加载正常即用;已存在文件的**修复**不重读。验收分别对待。

## 四、probe 测试子 agent

- `agent/subagents/probe/`(agent.ts+instructions.md)——测试专用,随时可删。
- 派单验证热加载新子 agent:免重启,目录发现+工具列表刷新即用。
