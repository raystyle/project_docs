---
adr: true
title: herdr-app 状态报送标准协议(OSC 7501 主 + hc label 辅)
status: accepted
date: 2026-12-09
tags: [adr, herdr, osc, status]
---

# ADR-0002:herdr app 状态报送走双通道标准协议

## 背景

ccoe-agent 需要把会话生命周期状态报给 herdr app(GUI agents 树/hc ls 状态面可见)。eve-ccoe 已趟完整条路(1575 行 herdr-status hook+45 条坑注记,decision-0025 label 路线),要求照方抓药并免疫历史坑。

## 决策

**双通道,OSC 为主 label 为辅**:

1. **OSC 7501(core 原生协议,主通道)**:`ESC ]7501; state=<s>[:kind=permission]:app=<id>:title=<b64> ESC \` 写 `/dev/tty`(O_WRONLY|O_APPEND|O_NONBLOCK)。core 的 ghostty-vt 在 pty 流里解析,`hc ls` 的 agent/status 字段即来。**不需要知道台址**(core 按 pty 归属认台)。
2. **hc label(辅助通道)**:`hc label <台> agent=<id> state=<s>`,硬期限 1500ms;台址从 env(HC_TERMINAL_ID/HERDR_TERMINAL)解析,解析不到就只走 OSC。

**事件映射**:session.started=登记(idle)/ turn.started=working / turn.paused=blocked+kind=permission / interaction.settled(resumes 族)=working / turn.settled=idle(逐 turnId 对账)/ session.ended=移出。

**会话表聚合(互踩免疫)**:进程内 Map<sessionId,{state,openTurns}>,聚合=任一 working→working,否则 blocked,否则 idle;聚合值不变不重写字节。

## 备选方案(否决)

- **纯 label 单通道**(早期 eve-ccoe 形):依赖台址解析,agents 树粒度差——保留为辅不为主。
- **纯 OSC**:label 通道在 OSC 解析面变动时兜底——双保险成本低不删。
- **完整移植 eve-ccoe 1575 行**:子 agent 展示面/30min 僵尸兜底/事件落盘——ccoe-agent 当前无子 agent、单会话低频,刻意减配;出现对应场景再升级(升级点已在 hook 头注释列明)。

## 后果

- 正:GUI 状态可见(实测 t5b agent=ccoe-agent);坑免疫六条内建;装饰面红线(失败静默/硬期限/非阻塞写)。
- 负:env 缺 HC_TERMINAL_ID 时 label 通道哑(OSC 仍活);无僵尸兜底——长哑会话可能挂 working,出现即升级 eve-ccoe 形。
- 坑史全文:eve-ccoe `agent/hooks/herdr-status.ts` 头 119 行注释(本 ADR 的证据母本)。
