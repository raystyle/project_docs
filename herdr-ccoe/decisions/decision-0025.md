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


## 修订 2026-12-08 晚:终道纠正——core 原生协议是 OSC 7501(第九圈,双仓研究)

用户追问"herdr-core 好像用了 agent 自己的标准协议"——双仓 gh 研究(herdrdev/herdr-core 源码 + vercel/eve 全仓)推翻本文"core 无协议"初判:

- **正道 = OSC 7501**:`crates/herdr-core/src/status.rs` 源码直证——"Status facts from OSC 7501, kept per terminal exactly as reported"。协议 = stdout 转义序列 `\x1b]7501;state=working:app=eve:title=<base64>:kind=<k>:progress=<n>\x1b\\`,ghostty-vt 在终端输出流解析,**零 socket 零 env 零集成成本**。**node 实验台验证**:hc 台里 node 进程写一行,core 秒收 `{app:"probe-eve", state:"working", title:"test"}`
- 语义面:state(idle/working/done/blocked/error)+ kind(permission/question/auth,仅 blocked)+ progress(0-100)+ app/title/msg(base64);turn 计数 = state 离开 working 即 +1;新查看者首画重放
- eve 上游无 7501 支持(全仓零命中)——我们自建 hook 落地

**第九圈落地(agent/hooks/herdr-status.ts 终版,commit 0817b44 前序)**:双通道设计——**OSC 7501 主通道 + label 辅通道**(保险)。关键工程判例:
- **载体判定**:hook 跑在 eve dev 主进程(in-process world),fd 0/1/2 指向 TUI pty=core 的 VT 输入——但 OSC 写 **`/dev/tty` 而非 process.stdout**(stdout 被重定向到日志时,绝不能把转义字节灌进日志;拿不到 controlling terminal 静默退 label 单通道)
- 五事件映射:session.started→idle(僵尸自愈)/turn.started→working/turn.paused→blocked+kind=permission(kind 仅 blocked 下 core 认,working 带 kind 被丢——实测)/interaction.settled→working(eve 无 turn.resumed,用最近跳)/turn.settled→idle
- label 通道台解析:HC_TERMINAL_ID→HERDR_TERMINAL→动态发现→兜底;OSC 通道零解析(pty 归属天然认台)

**终态验收(用户亲见)**:`hc get t32` 的 `status = {app:"eve", state:"idle", title:"eve-ccoe"}`(core 原生,随 turn 动)与 labels 双存。**Monitor/hc_events/巡检现在都能吃 eve 三态**——`until [ "$(hc get t32|jq -r .status.state)" = idle ]` 即等活形。eve 成为 hc 生态里状态最完整的 agent(claude-code 仅进程级识别,无生命周期)。

**判例补**:旧 herdr 的 pane.report_agent+18 家 hook 集成是"多路复用器世代遗产";core 世代答案 = 让 agent 自己往 stdout 写 OSC 7501——比 hook 集成薄一个数量级。新 agent 接入 herdr-core 的最薄形:一行转义序列。
