---
title: hc MCP 桥研究(hc connect 协议 → MCP server 映射)
tags: [research, mcp, herdr-core]
---

# hc 能不能变成 MCP server?(2026-12-06)

## 现状(实勘 hc 面)

- `hc connect` = **stdin/stdout JSON-RPC API 通道**(非 MCP 协议;`initialize` 方法报 unknown_method)——原生 35 方法:`terminal.*`(run/ls/get/read/send/keys/wait/kill/rm/label/keep/put/interrupt/attach)、`machine.*`(add/exec/list/…)、`file.*`(read/write/edit)、`doc.*`、`server.*`、`events.subscribe`、`rpc.discover`
- `hc schema` = 完整 JSON Schema 自描述(73KB,rpc.discover 同源)——**工具定义可机器生成,零手写**
- 远机接入:`ssh box hc connect`——MCP 桥天然跨机(mcp2cli 判例同构)

## 可行性判定:**可行,薄桥可成**

三条实现道:

| 道 | 形 | 代价 | 判 |
|---|---|---|---|
| A. **mcp2cli 绑定**(既有插件 dev:mcp2cli) | YAML 配置把 hc 的子命令 CLI 形绑成 MCP 工具 | 零代码,纯配置 | **首选**——但 hc CLI 是"终端体验形"(attach 交互面),MCP 需要的是 read/send/wait/exec 的**子集**,mcp2cli 逐命令绑即可 |
| B. 自写 MCP server(hc connect 桥) | Python/TS server:initialize/tools/list/tools/call → 转发 hc connect 原生 JSON-RPC(35 方法一比一) | ~200 行(schema 自动生成 tools 形) | 中期——工具面最全(events.subscribe/doc.* 等 CLI 没有的) |
| C. 原生(上游) | herdr-core 加 --mcp 形 | 看上游意愿 | 挂账——hc 已有 schema 自描述,加 MCP 是顺手事 |

## 建议工具面(MCP 暴露子集,~12 工具)

- `hc_run`(bg 形)/ `hc_ls` / `hc_read` / `hc_send` / `hc_wait` / `hc_kill` / `hc_exec`(machine.exec)/ `hc_file_read|write|edit`(file.*)/ `hc_machine_list` / `hc_events`(events.subscribe)
- 不暴露:attach(交互面,agent 用不了)、keys(可用但低频)
- 收益:CC 等外部 agent 不装 herdr 插件也能派单——**跨生态可达性**(rdg-mcp/其他项目工位直接 MCP 接入)

## 风险面

- 并发写同台:多 MCP client 同时 send 同一工位 = hc 面本身有序(单 daemon),安全
- 权限:hc 有 bypassPermissions 判例——MCP 桥默认只读工具(read/ls/wait),写面(send/run/kill)建议 per-project enable
- schema 漂移:hc 升级加方法 → 桥的 tools/list 用 rpc.discover 动态生成即免疫

## 结论

先走 A(mcp2cli 配置道,半天内可用),跑通后若 events/doc 面有需求再上 B。C 是上游演进方向(herdr-core 的 `hc schema` 已经为机器消费设计好了)。


## 修正(2026-12-06,attach 判定纠错)

"不暴露 attach(交互面)"的原判据不准:attach = 流通道(首帧 paint + 活字节,DATA 帧即按键),MCP agent 可消费(read 是快照形,attach 是活流形)。真实门槛 = attach 需 **framed connection**(报错实证),MCP stdio 信封 ≠ hc 帧协议——**帧转换要写代码,只能在 B 道做**,这是它归"中期"的真实原因。mcp2cli(A 道)够不到它,但 12 工具子集(run/ls/read/send/wait/kill/exec/file_*/machine_list/events)覆盖 95% agent 场景,attach 缺席无伤。
