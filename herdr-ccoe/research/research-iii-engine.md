---
title: iii 引擎研究(多机 agent 编排中控,对照 herdr 生态)
tags: [research, orchestration, agent-fleet]
---

# iii 引擎研究(2026-12-06)

## 是什么

iii-hq/iii(★18,980,活跃:2026-12-06 推送,v0.28.0-rc.3):"More application. Less infrastructure."——**单原语(Function)的活体编排系统**。所有服务/agent/工具连到一个 Engine(WebSocket),每个能力 = 一个 Function,任何 worker 可 call 或 observe。

两算子:`worker.call(a)`(立即执行)+ `worker.observe(a, b)`(a 运行时 b 自动运行,带 JSON filter)。

## 架构(与粘贴材料一致,已核 README/engine)

- **Engine(Rust)**= 中控:活体注册表(每 worker 的 Function/observer)、路由、断连清理(函数注销+在途取消)、config 热重载(只重启变更 worker)
- Worker 经 `ws://engine:49134` 连入;REST 3111;console 3113
- 单实例内置存储即可,Redis 是多机/HA 加固选项(粘贴材料判定正确)
- SDK 四语言(TS/Python/Rust/Go)+ browser SDK

## 坑史(开放 issue 实证,粘贴材料没提的)

| # | 坑 | 教训 |
|---|---|---|
| #2178 | v0.23.0 并发 trigger-provider 重连时 Engine 无响应(串行控制通行) | 中控单点稳定性风险;升级前看这类 |
| #2036 | **容器重启静默降级内建队列**——config worker 破坏性重写源配置 + 队列适配器先于持久配置构建 | 挂 volume 持久化不是万全;重启后验配置真生效 |
| #2640 | 不应答的 worker session 不清 → 补位 worker 等不到名字(已修) | 断连清理是修出来的,老版本别用 |
| #1618 | OTLP 转发跳丢失 resource attributes(已修中) | 遥测接入要看版本 |
| pre-1.0 | 版本锁定(粘贴材料建议正确,latest 红线同源) | pin tag |

## 与 herdr 生态的定位对拍(核心问题:要不要/在哪用)

| 维 | iii Engine | herdr 生态(hc/herdr-app) |
|---|---|---|
| 模型 | 中心化 Engine,worker 全连它 | hc 编排 + 工位本地自治 |
| 调度语义 | Function call/observe(数据面编程) | send/wait 报告回路(会话面协作) |
| 已覆盖 | 跨语言 Function 网格、事件反应式 | agent 工位/跨机派单/文件交付/频道 |

**裁定建议(未定,留用户)**:iii 解决的是"服务/函数互调"层(我们暂无此痛);agent 编排层 herdr 已自持。引入 = 多一个常驻中控 + 19k★ 项目 pre-1.0 的稳定性面(见坑史)。若未来 rdg-mcp 类服务要做跨机函数网格,iii 是候选;当前**不建议替换 hc/herdr 任何面**。

## 部署形(若采用)

粘贴材料的 Docker 形核实无误:49134(ws)+3111(REST)+volume 持久化;`iii project generate-docker` 出 compose。补:引擎 ELv2 许可(engine 非 Apache,商用条款注意)。
