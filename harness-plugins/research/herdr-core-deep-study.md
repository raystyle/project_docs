---
project: harness-plugins
tags: [research, herdr-core, mcp-tools, deep-study, decision-input]
---
# herdr-core 源码深研:herdr-mcp 工具面完善(2026-12-06)

深度档三面(server.rs/api.rs/types.rs 源读+issues+commits),服务于 herdr-mcp 全能力暴露(0.7.1 已上 35 工具)。

## 源码级关键发现

1. **dispatch 与 discover 永不漂移**:api.rs:75 `methods!` 宏一张表同时生成 dispatch/hello 列表/rpc.discover——我们动态 tools/list 的设计被源码证明为正解
2. **隐藏面**:上游有 home.* 三方法(home.status/leave/block,"unreleased"未进 discover)——按表生成逻辑无暗面,新方法上线即自动出现
3. **wait 是 check-in 语义**(types.rs:612-628):不是阻塞到结束;`ended:false+status` 正常返回;`reason:"message"` 带 from——MCP 桥透传 timeout 勿自造
4. **run 的 wait=true 一次拿输出**(RunResult 挤回输出);timeout 是 wait 的 check-in 秒非 kill 定时
5. **put_begin/chunk/finish/abort 是 between-cores 内部件**(api.rs:139 明言,needs_framed)——客户端 API 只是 terminal.put 单次(≤8MB base64);**桥不暴露四件套**(我们 0.7.1 列了,应撤)
6. **events.subscribe plain 连接可推**(api.rs:606 源证:plain 挂 PlainSub 共享槽,event/heartbeat/missed 通知行推送,15s 心跳)——**v2 直译通知比轮询高一档**
7. **#191(open)**:machine.exec 在客户端 stdin EOF 后被取消不回包——桥长驻 stdin 永不关(已符合);**测试时 echo 单行管道会踩**
8. **server.status 会拉起 core**(非无副作用 ping)——桥勿拿 status 当健康检查
9. **cancel-on-disconnect**:caller 断开即取消 wait——桥 caller 固定 "herdr-mcp"(已符合)
10. **doc.get/set = CAS KV**(≤1MiB,version 冲突带建议,doc 事件可订阅)——跨 terminal 共享状态面,桥自用+agent 面

## 对 0.7.1 的修正裁定(下轮 apply)

- **撤 put_begin/put_chunk/put_finish/put_abort 四工具**(between-cores 内部件,非客户端 API)→ 35 工具改 31
- terminal.run 暂无 wait 默认——加默认 wait:true(一次拿输出,agent 刚需)
- hc_read 已透传 how/complete ✓;hc_wait 透传 timeout ✓(check-in 语义 doc 进工具 description)

## v2 候选(按价值)

1. events 直译通知(源码证明可行,seq/missed/heartbeat 自带可靠性)
2. attach 帧流(hello framed:true → attach channel 二进制帧)
3. doc.get/set(已在 0.7.1!源研确认价值:桥自用记状态)
4. terminal.keys/interrupt(已在 0.7.1)
5. home.* 三方法(上游 released 后自动出现)

出处:server.rs/api.rs:75/139-146/606-631/types.rs:292-379/447-469/612-628/put.rs;issues #191/#443/#274/#293;commits(pipe eof 两轮修)。
