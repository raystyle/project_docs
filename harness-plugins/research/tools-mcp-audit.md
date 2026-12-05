---
project: harness-plugins
tags: [research, audit, tools, mcp]
---
# 全工具面 + MCP 梳理(2026-12-05)

对 11 概念体系与命名/边界/门禁标准的全量对账。

## harness-call 单二进制(config 插件)

### 命令面(7)
| 命令 | 概念归属 | 边界 | 门 |
|---|---|---|---|
| 渲染(无参 statusline) | 产物展示 | 读 state/sessions | — |
| hook <name> | 门禁执行入口 | dispatch 表 | hook_dispatch_parity |
| trace | 溯源(读流程) | 读 session jsonl | — |
| graph [health\|deps] | 锚+污点 | 读 evo.json 边表 | STALE=0 |
| lint | 覆盖+门(同步门) | 全仓读 | 六面绿 |
| flow <start/next/done/fail/status> | 目标+闭环+收敛 | .claude/flows.db | deps 门 |
| release <plugin> <ver> | 产物(版本四面) | 四文件写 | version_documented |

### hook 面(8,全注册 plugin.json)
| hook | 事件 | 概念 | 声明源 |
|---|---|---|---|
| bash-fix | PreToolUse(Bash) | 边界(环境注入) | 引擎内置 |
| md-guard | PreToolUse(Edit*) | 覆盖(md 白名单) | 各仓 evo.json md_governance |
| flow-guard | PreToolUse(Edit*) | 边界(流程写域) | 各仓 evo.json flows write |
| tool-hint-post | PostToolUse(Bash) | 回喂(提示) | hints.json |
| tool-hint-fail | PostToolUseFailure | 回喂(修复指路) | hints.json |
| comment-hint | PostToolUse(Edit*) | 回喂(注释纪律) | hints.json |
| runtime-detect | SessionStart | 覆盖(环境清单) | runtimes.json |
| session-archive | SessionEnd | 产物(transcript 镜像) | — |

## MCP 注册面(mcps 插件,4 server)

| server | 形态 | 工具数 | 概念归属 | 宿主 skill |
|---|---|---|---|---|
| gh-mcp | 远程 http(LAN) | 18 | 参照(先例研究) | gh-research |
| openobserve-mcp | 远程 http(LAN) | 5 | 产物(遥测查询) | tlm |
| servo-fetch | 本机 stdio | 6 | 参照(网页检索) | search-fetch |
| brain-md | 远程 http(lan-linux2) | 18+2res | 产物(vault) | brain-md skill |

## LSP 面(config 插件,6)
typescript / python(ty) / rust / go / pwsh / markdown(rumdl)——覆盖读流程的编辑时点。

## 梳理判定

1. **全覆盖**:11 概念每个至少一个工具承载(收敛=flow 收轮/回喂=四 hint hook+spec verify/传播=STALE/污点=graph deps/闭环=runnable/锚=evo.json 边/边界=flow-guard+md-guard/覆盖=lint/目标=flow/门=lint+hook+ship/产物=vault+flow+测试)
2. **命名合规**:三类三风格(流程单词/工具 kebab/产品域前缀)——全绿
3. **配置化**:hint/runtimes/md_governance/flows 全声明式,引擎零硬编码——符合
4. **缺口 1**:LSP 无 rust-analyzer workspace 内 typescript 判例的等价声明(CLAUDE.md 全局已记);非本插件债
5. **缺口 2**:brain-md RAG 系工具默认关(similar/related)——技术债已记 skill,不算缺口
6. **缺口 3**:gh-mcp 工具 18 个中 graph_build/query/list 三件套要求 [graph] extra;装机判例在 skill,但注册面无健康探测(其他三原语有 HEALTH_PROBES)——brain-md/gh-mcp MCP 无 SessionStart 健康点名,agent 撞墙才发现
7. **缺口 4**:概念归属表未进任何 skill 正文——工具与概念的映射只在此笔记;建议进 evo README 或 CLAUDE.md(每会话必备面)

## 建议动作(轻)

- 缺口 3:runtime-detect 的 runtimes.json 补 MCP 健康探针面(curl MCP 端点握手)
- 缺口 4:CLAUDE.md 加一行概念↔工具映射(或 evo README 依赖面)
