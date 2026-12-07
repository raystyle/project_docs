---
adr: true
title: ai-ccoe-monorepo-core-library-architecture
status: accepted
date: 2026-12-08
tags: [decision, adr, monorepo, core-library, ccoe, herdr, eve]
---

# ai-ccoe monorepo:core 库 + 双消费者架构(2026-12-08)

## 背景

用户四连裁定演进:"为什么是 2 个仓库,不是直接原生内置 ccoe 库" → "改啊" → "ccoe 直接变成库,cli 引用 agent tool 引用" → "hc 命令的封装也是一样的方法" → "hc 库直接集成 hc 命令"(撤桥方案)。前形态:ai-ccoe(ccoe_cli)与 eve-ops 两独立仓,agent 12 工具经 execFile 子进程跑 CLI。

## 决策

1. **monorepo 单仓**:/Users/ray/repos/ai-ccoe 为单 git 仓——ccoe_cli 历史为根,agent(原 eve-ops,21 commit)经 `git subtree add --prefix=agent` 并入(merge ab8e2a6),两线历史全保。workspaces 不引入(双构建链异构),agent 经 `file:../ccoe_cli` 符号链接活链消费。
2. **ccoe 本体 = core 库**:`src/core/`(inventory/services/panel/costs/mcp-guard)——纯参数对象入/数据对象出,零 console/零 process.exit/零 citty(纯度门 rg 实证)。双消费者:commands/* citty 打印壳(CLI 行为零变,58 测试全绿对拍)与 agent tools defineTool 薄壳。exports 二分:`"."→core 桶`、`"./cli"→cli.ts`。
3. **hc-core 直集成**:agent/agent/lib/hc-core.ts 六函数(hcLs/hcGet/hcRead/hcSend/hcRun/hcExec),每函数 execFile `hc <子命令> --json` 一次一调(用户裁定撤常驻桥方案);工具薄壳零命令行拼装。herdrmcp 的 HcBridge 独立不消重(MCP 服务语义与工具面两线分离)。
4. **渐进迁移台账**:6/24 命令已迁样板(inventory/host-tailnet/secrets-status/panel/ch-query/guardSql),18 未迁保持 CLI 形逐命令迁(台账在 src/core/inventory.ts 头注释)。

## 验收(verify 终验 ACCEPT,八项)

零子进程铁证(eve 活体调 ccoe_inventory/hc_ls,pgrep -P 空+全机无 dist/cli.js);库纯度门三方(core 零 console/exit/citty;agent lib 零 console);行为对拍零变(secrets/tailnet/inventory 信封同);58/58 测试;CLI --help 24 子命令兼容;两线 git 历史可达;git status 干净。偏差两条(声称 25 实为 24;台账位置在 inventory.ts 非桶头)——口径修正,非缺陷。

## 备选方案(否决)

- 双仓+file: 依赖(改造前形态):否决——用户裁定单仓
- ccoe 双入口(CLI 优先+库导出层):被"core 本体即库"替代——更干净,打印壳与工具壳都是薄消费者
- hc 常驻 JSON-RPC 桥(HcBridge 复用):用户否决——"直接集成 hc 命令"最简形,execFile 一次一调
- NPM workspaces:否决——eve 与 CLI 构建链异构(tsc NodeNext vs eve esbuild),硬合碰依赖冲突

## 后果

正向:单仓单真源(ccoe core);agent 工具零子进程(巡检低延迟);db_query 守卫在工具层+core mcp-guard 双保险;CLI 行为零变(舰队其他消费面不破)。
负向/挂账:①18 命令未迁 core(逐命令渐进,台账在);②esbuild 4 条 INEFFECTIVE_DYNAMIC_IMPORT 提示(动静导入并存,非阻断);③. mcp.json 根未跟踪件(在役客户端配置,归仓裁定待定)。

## 架构终态(全案收官形)

```
ai-ccoe/(monorepo,单 git)
├─ ccoe_cli/(运维 CLI 真源)
│   ├─ src/core/ ←库本体(纯函数,零打印)
│   └─ src/commands/* + cli.ts ←CLI 打印壳(行为零变)
└─ agent/(eve-ops 运维中心)
    ├─ agent/lib/{ccoe-cli,hc-core}.ts ←库适配层
    ├─ agent/tools/ 12 薄壳(ccoe_* import core;hc_* import hc-core)
    ├─ 4 职能子 agent · 17 skills · 2 schedules
    └─ 零 MCP 连接(前轮已全撤,纯原生工具面)
```

## 循环启动

新结构(ccoe_cli/core + agent/lib 双库面)→ spec 查漏下轮覆盖;第二阶段(按 ccoe 功能域六面重划职能子 agent)排队;18 命令 core 迁移逐批。
