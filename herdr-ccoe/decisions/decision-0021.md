---
adr: true
title: ccoe-cli-node-migration-first-step
status: accepted
date: 2026-12-07
tags: [decision, adr, ccoe, migration, node, vault]
---

# ccoe CLI 迁 Node 项目 + 金库对齐(herdr-ccoe → ai-ccoe 迁移第一步)

## 背景

用户需求原话:把 herdr-ccoe 项目的 ccoe cli、ccoe mcp、金库迁过来,让 eve agent 接入 bash 工具和 ccoe mcp 和 herdr-mcp 管理 ccoe——"得一步一步来",第一步 = 迁 ccoe cli 为 node 项目和金库对齐。ccoe 管理域六面:tailnet、内网、云资产、基础服务、资产、密钥(完整清单 = 金库内 fleet-registry.yaml)。

## 决策

1. **落位**:`/Users/ray/repos/ai-ccoe/ccoe_cli/`(新 git 仓,ccoe_cli 子域从 herdr-ccoe 拆出,decision-0002 子域先行策略的延续)。四 commit:import 基线 → CRLF 归一 → node 化 → lint 基线。
2. **去 Bun 化选型**:
   - 运行:dev = `tsx`(node --experimental-strip-types 实测不支持 NodeNext `.js` 后缀 import,node 26.14 ERR_MODULE_NOT_FOUND——判例入 session memory);build = `esbuild bundle`(CJS 动态 require 用 createRequire banner 接管,sops-age→dotenv 链)+ ssh2/cpu-features external;分发 = **npm bin 形**(`bin.ccoe → dist/cli.js`+shebang),否决 node SEA(实验态)与保留 bun 编译(去 Bun 不彻底)
   - `Bun.spawn` 13 处 → `src/lib/spawn.ts` 复刻层(exited Promise/Web ReadableStream/kill 对齐,ENOENT 同步抛预检);`spawnSync from bun` 11 文件 15 处 → node:child_process(exitCode→status);bun:test 6 文件 → vitest
   - 依赖零替换:citty/zod/ssh2/sops-age/age-encryption/cloudflare/@clickhouse/@aws-sdk 全纯 npm(engines node>=18/10 实锚)
3. **金库对齐 = 整目录拷贝**(decision-0006 形不动):`~/.ccoe` 从 lan-win tar/scp 落 lan-mac,零架构改动——金库天生可移植(刻意不用 OS keychain,全文件态);`CCOE_HOME` env 原生支持异地定位。权限收 0600/0700,临时凭据包双端清。
4. **六域命令面不动**:24 命令(23 实装 + mcp)零语义改动;mcp.ts diff 为空(后续轮接入 eve 的底座)。

## 验收(verify 独立裁决 10/10 PASS)

typecheck 零错;vitest 46/46(源仓 bun test 同为 46,派单 49 为笔误);`node dist/cli.js --help` 23 子命令;secrets/fleet 帮助面;`secrets status` 金库联动全绿(vault/tokenEntry/master true,双云凭据健康);`inventory` 全链实弹(资产 13/服务 48,含 hc spawn/ssh 探针/金库解密在 mac node 下跑通);bun 残留扫描零命中;rumdl lint 7 文件零 issue。

## 备选方案

- node SEA 单二进制:否决——实验态,分发糙
- 保留 bun 仅作 release 编译器:否决——去 Bun 不彻底,双运行时维护面
- 金库换服务器型(OpenBao/Infisical):免重考(decision-0006 已裁,触发器未满足)

## 后果

正向:ccoe CLI 在 lan-mac 纯 node 实跑,金库双机在位(lan-win 原位 + lan-mac 拷贝,secret zero 分机判例);eve agent 接入的底座(ccoe MCP + bash 工具 + herdr-mcp)已备好下一轮入口。
负向/挂账:①双机金库 = 双份真源,轮换须双侧同步(待建单向同步道);②custody.source 元数据是 Windows 路径(装饰性,不影响解析,重种时清理);③npm link 未做(ccoe 未进 PATH,用 node dist/cli.js 直跑);④getpass herdr popup 在 mac 行为未验(非阻塞);⑤ssh2 原生模块 node 版本升级时重验编译。

## 循环启动(下一步)

本决策落地即开下一圈:① eve agent 接入 ccoe MCP + bash 工具 + herdr-mcp 管理(用户明说的第二步)——mcp.ts 底座已就位;② spec 查漏(新仓规则覆盖);③ 金库双机同步道设计(单向 pull 形)。
