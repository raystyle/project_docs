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


## 修订 2026-12-08:双役收口(六面子 agent + hc 通信中枢 + core 24/24 全迁)

用户连裁:"做1、2"(六面重划+18 命令 core 迁)→ "hc工具呢?" → "缺失的都要加全,hc-core 是主 agent 的核心工具,它要接受消息给别人发消息"。

### 六面子 agent(替代 4 职能形)

tailnet(mesh 对等/在线判定,只读)/ intranet(主机 ops/路由器/ACL,**唯一全写面 22 件**)/ cloud(三云成本/实例)/ services(chdb/oo/rs/Docker 舦队)/ assets(三清单对拍)/ vault(金库健康,**零写工具,键值永不回显**——活体机密扫描实证)。六面公共底座:hc send/wait/read/events/doc_get(通信回路)。commits:a3bcb11/0b1b434/42fef6a。

### hc-core = 通信中枢(24 导出函数,36 API 归并)

- **收消息两道**:hc_events(事件窗流式收,execFile 超时窗掐断)/ channel(TUI);**发消息**:hc_send→hc_wait→hc_read 三步回路 + hc_run 起新工位;**结构化交接**:hc_doc_get/set(version 乐观锁,经 hc connect JSON-RPC——CLI 无 doc 子命令的补面)/ hc_file_read/write/edit(跨机)
- terminal 补全(keys/interrupt/put/kill/label/keep/rm)+ machine list + file 三件 + templates/hello/serverStatus
- 不封(头注记):attach(交互)/machine admin 四件/分块 put/server 管理/rpc.discover
- 工具层 20 hc_*.ts + 6 ccoe_*.ts = 26 自著 + 7 eve 内建 = **Tools 33**

### core 24/24 全迁(四批)

批A 观测域(5aaa423:assets/runtimes/services/host 四 verb/dist)/ 批B 编排域(d091a25:fleet-core/orchestration/agent-core/tool-core)/ 批C 设备网络(33e304b:mesh-core/key-core/device-core)/ 批D 服务域(c57d418:observe/rs/grant/costs);mcp/herdrmcp serve 型注记不迁。src/core/ 19 模块,93 行桶导出。**行为零变实证**:8 命令改前后 --json diff 空;序列化 parity 坑(未装工具 version/path 用 undefined 不 null);守卫 grep 目标随本体移位。

### final-verify 三合一 ACCEPT(12 PASS)

活体三 turn:tailnet 13 台/eve__task_wait 实调、hc_doc_get 空键正确回报、vault 派单零键值回显(机密扫描);纯度门 core 零 console/exit/citty;patrol 六面路由;旧四名零残留;零进程零碎屑。人裁一项:hc-core 实勘 24 导出(判据 23)——**裁定以 24 为准**。

### 运行态发现(下轮 refine 候选)

① tailnet 探针面 12 host 全 no-reply(ccoe_tailnet_status 数据 vs 资产面 online 不一致——探针侧故障疑点);② ccoe_vault_status 工具返回体不含键名分组(数据缺口,不臆造如实报);③ esbuild INEFFECTIVE_DYNAMIC_IMPORT 信息级提示(动静导入并存)。


## 验收测试记录(2026-12-08,TUI 对话式四组,全过)

用户裁定:"验收测试需要 eve 用 herdr 工具回复我们,对话式的测试"——验收形=对话回路(hc send 派题 → eve 答题 → hc_send 主动回报 t29),非单屏读。另裁:旧 herdr 多路复用器退役(launchd com.herdr.server bootout + plist 改名 .disabled 可逆),窗口系统唯一 = herdr-core(hc)。

- **A 巡检自测**:42 工具合计;口径差判断(assets_online=0 是资产面不做探活;services 43 vs ok 30 差 13 属 skip)——提示词泛化原则活体生效
- **B 通信中枢**:hc_doc_set v0→1 / get 读回一致 / events 3s 窗收事件(含 t29 发送实况)/ machine_list=0(揪出机册空缺口)
- **C 对话回路**:eve 经 hc_send 主动发 B 组结论到 t29(消息原文直达用户)+ doc 落盘 ops-report-b——双向闭环铁证
- **D 跨机执行**:机册接 5 台(lan-linux/win/linux2/ubuntu/pve connected)→ hc_exec --on docker ps 容器名全对 / hc_file_read 跨机读 compose(注释头不误判,补 grep 定位 services:15 行才收结论——单源不判原则第二次活体)
- eve 跑台:t2r(agent-tui,hc 常驻),模型 ds-cx-flash@overcast,每轮 6-10s

判例:**验收测试形 = 对话回路**(测试者与被测 agent 双向消息,非单屏读)——ccoe fleet 的验收标准形。web_search 已禁用(f82353d);提示词去过拟合(8def578):具体实战案例归 skill/vault,系统提示词只放泛化原则(案例会过时,原则不会,且提示词每轮计费)。
