---
adr: true
title: eve-herdr-core-state-integration-label-route
status: accepted
date: 2026-12-08
tags: [decision, adr, eve, herdr-core, integration, label, rsi]
---

# eve ↔ herdr core 状态集成(路线 B:terminal.label 形,RSI 第八圈自走落地)

## 背景

用户需求:"研究下eve agent不支持herdr core的状态"。实勘定位:hc 台里 claude-code 台自动识别(agent=claude-code),eve 台只被认作 zsh——herdr-app agents 树不显 eve、状态不可辨。

## 研究结论(协议全解密)

1. **herdr agent 状态协议** = `pane.report_agent_session`(会话身份)/`pane.report_agent`(working/blocked/idle),unix socket JSON-RPC;终端注入 HERDR_ENV/HERDR_SOCKET_PATH/HERDR_PANE_ID 三 env;18 家内置集成(pi/claude/codex/kimi/grok/cursor...),**无 eve**
2. **致命坑**:pane.report_agent 是**旧 herdr 多路复用器方法**——herdr-core socket 实测 unknown method(schema 36 方法无此面);claude 集成 hook(v11)只在旧 socket 活时工作,我们退役旧 herdr 后它也是死的。t29 显示 agent=claude-code 是 core 进程级探测,非 hook
3. **core 等价物**:terminal.label——core 一等公民,事件流 label 变化有通知,herdr-app 树/筛选天然吃

## 决策(路线 B,用户裁定"做 让eve自进化")

1. **不做旧协议桥**(pane.report_agent core 不收,等上游);**做 terminal.label 映射**:eve 原生 hooks(lifecycle 事件,env 直达进程)→ herdr-status hook → `hc label <本台> agent=eve state=working|idle|blocked`
2. eve 自走 RSI 第八圈落地(agent/hooks/herdr-status.ts,commit 1cdc15d):turn 生命周期→label;session.started 起手 idle 自愈(解僵尸 working);顺手挂 herdr.space/tab 领养标签(窗口树定位)
3. 连带清理:skill 面精简(19→5 实战)后的 5 处悬空引用改述 + patrol 死引用(b5d3223)

## 验收(实测)

t32 label 终态:`{agent:"eve", state:"working"(随 turn 动), where:"eve-ccoe / 1", herdr.space/tab 领养标签}`——eve 在 herdr 生态从"无名者"变一等公民:agents 面可辨/状态可查/窗口树可定位/事件流有身份。

## 后果与挂账

正向:RSI 体系又一圈纯自走(研究→决策→实现→验证全链 eve 自己);herdr 侧无需任何改动;claude integration hook 装了但连死 socket(待上游 core 原生协议,或给 t7g/harness-plugins 报需求)。
挂账:①上游需求"herdr-core 增 report_agent 协议面"待报 t7g;②旧 herdr integration 体系(18 家)在 core 世代的兼容缺口是生态问题,值得上游知悉。

## 判例

- **agent 状态集成在无原生协议时的正形**:terminal.label 映射(事件流/树/筛选三面通吃),不是造桥硬发不存在的 method
- eve hooks 系统(env 直达进程)比 claude shell hook(python3+mktemp)更近一层——新 agent 集成的最薄形
- RSI 大圈拆棒 + compaction 死亡续棒判例(eve 自己攒的)在本圈再次生效
