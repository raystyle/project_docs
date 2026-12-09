---
title: herdr 状态协议坑史与研究(eve-ccoe 经验浓缩)
date: 2026-12-09
tags: [research, herdr, osc, status, pitfalls]
---

# herdr 状态协议:坑史与研究底稿

> R2 研究面。源:eve-ccoe `agent/hooks/herdr-status.ts`(1575 行,头 119 行注释=坑史母本)+ decision-0025。决策面 [[ccoe-agent/adr/adr-0002-herdr-status-protocol]]。

## 一、协议本体(两通道)

| 通道 | 形 | 认台方式 | 角色 |
| --- | --- | --- | --- |
| **OSC 7501** | stdout 侧转义序列 `ESC]7501; state=working:app=eve:title=<b64> ESC\`,写 `/dev/tty` | core 的 ghostty-vt 按 **pty 归属**(不需要知道台址) | 主 |
| **hc label** | `hc label <台> agent=<id> state=<s>` | env HC_TERMINAL_ID → 动态发现(hc ls 比 cwd/父进程链) | 辅(树/筛选用) |

字段语义(实测):`kind` 只在 blocked 下被 core 认(working 带 kind 被丢);`msg` 任何 state 都不丢(base64);字段序无关;省略即清空(status 对象整体替换不粘滞);status_ms 只在 state 变化时跳。

## 二、坑史(全部实测,按危害排)

1. **多会话互踩(中心坑)**:终端状态是单值,写入是会话级——同进程多会话并行谁最后写谁赢。修:进程内会话表+聚合(任一 working→working;否则 blocked;否则 idle),去重键=聚合值。
2. **idle 冻结(对账缺失)**:任意一条 turn.settled 被当「turn 面归零」证据,迟到/重复/跨 turn 的 settle 把 openTurns 抹平→门5 放行 idle→同一 turn 还在跑但**零 working 重写路径**→冻结到下个 turn.started。修三件套:逐 turnId 对账(不在 openTurns 只更新时钟不落 idle)/ turn.started 覆盖不累加 / 落 idle 前二次复核(activeTurn 更晚/queue 非空/未收口子 agent)。
3. **门5 自愈缺口**:「children 清空+无在飞工具调用」的间隙把 still-working 翻 idle,同 turn 内无 working 重写路径。修:openTurns 计数(turn.started 记入/settled 记出),名下有未收口 turn 一律按 working 算;settledGate 兜新增 publish 路径。
4. **await sleep 硬否**:turn.settled 里 await sleep 阻塞整条 hook 管道(turn 等 hooks 跑完才继续)。将来做延迟复核只能是 `setTimeout().unref()` 的 pendingIdle 形。
5. **僵尸兜底≠活性判据**:30min 阈值当活性判据会误杀长 turn(父等子期间会话级事件不来,被当死)。活性=心跳(工具调用/子 agent 起收都 touchSession);阈值只收彻底哑死的孤儿。
6. **OSC 写 stdout 污染日志**:必须写 `/dev/tty`;拿不到 controlling terminal = OSC 不可达,静默退 label 单通道。
7. **阻塞写挂 turn**:tty 缓冲满/被 XOFF 停住时阻塞写把 turn 拖在装饰面——O_NONBLOCK 硬要求,EAGAIN 即丢这跳。
8. **装饰面红线**:一切失败静默(不抛/不拖 turn/不刷屏);label 调用硬期限 1500ms;诊断只走 debug env。
9. **session.started 的 reset 形**会作废整条 turn 面(idle 冻结的起点之一)——登记时须处理。
10. **session.ended 只在 turn 失败终止时送达**(过期/重置/关闭都不跑 hook)——只当补充不当主收口。

## 三、ccoe-agent 减配裁剪(刻意不做,带升级条件)

| 减配项 | eve-ccoe 有 | 升级条件 |
| --- | --- | --- |
| 子 agent 展示面(task.started/child.opened/msg 承载+父会话归属+同父折 +N) | ✅ | 加第一个子 agent 时 |
| 僵尸 30min 兜底+心跳 | ✅ | 出现挂 working 不落的现象 |
| 事件流持久化(.eve/logs writeStatusEvent 复盘面) | ✅ | 需要状态面复盘时 |
| label 动态发现(hc ls+cwd/父进程链) | ✅ | env 台址不稳定的部署形 |

## 四、验收证据(2026-12-09)

- hook 装载(重启 dev)后:`hc ls` t5b **agent 字段 npm→ccoe-agent**(OSC 通道 pty 认台活体)。
- turn 事件链:消息进来 working→回应后 idle(屏面 Done + hc ls turn 推进)。
