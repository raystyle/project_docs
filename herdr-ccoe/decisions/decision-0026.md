---
adr: true
title: eve-ccoe-independent-repo-self-managed
status: accepted
date: 2026-12-08
tags: [decision, adr, migration, eve-ccoe, monorepo, self-management]
---

# eve-ccoe 独立仓自管理迁移(2026-12-08,ai-ccoe 降级纯容器)

## 背景

用户裁定:"我们所有的代码和库都迁移到 /Users/ray/repos/ai-ccoe/eve-ccoe 由 eve 自管理进化,外层不再是仓库,清理所有文件"。

## 决策

1. **ai-ccoe = 纯容器**:顶层只留 CLAUDE.md(容器说明:真仓指针+CC 记录在用户级判例)+ .claude(CC 本目录工作面)+ eve-ccoe/。
2. **eve-ccoe/ = 唯一真仓**(HEAD 8a5a5d4):agent(eve-ccoe 运维中心)+ ccoe_cli(core 库)。git 独立,**由 eve 自管理自进化**——迁移当日它自己落的 commit:drift 子命令(实况监听×登记对拍)、oo_query streamType/metrics 面、context-gateway MCP 接入、hc_exec cmd 双形修复。
3. 外层 agent/ ccoe_cli/(~770MB 冗余拷贝+缓存)+ 旧 .git 全清(用户手执 rm——rm -rf 类命令 CC 权限拒,owner 亲跑)。

## 迁移协作实录(owner-agent 分工标杆)

- **eve 侧自为**:仓对拍(diff 0 differ,遗留仅运行态)→ 自删外层 .git(门禁:双仓 SHA 集合 shasum 一致/HEAD tree 双向同/fsck 干净/550 受控文件清单哈希前后同)→ install+build(ccoe_cli 先 agent 后,64/64+typecheck+Diagnostics 0)→ .output/.claude 复制 → 自重启设计(含 hc_run 三坑实录:模板空/cmd 直 exec 不解析 shell/task 追加成参数——t38 死于此)→ 回滚内建。
- **owner 侧裁决**:杀旧 dev(83044+83079 双进程)→ hc run --bg 新台起 eve-ccoe/agent(t3c→t3g,9300 --resume)→ **会话真源修正:.eve/in-process(workflow local world)旧树 4.7M/94 run 合并新树(95 run)**——--resume 只恢复新树自己的 store,历史必须搬;→ 终验(95 run/cwd=eve-ccoe/env 壳 42 键)。

## 坑清单(本役新增)

| 坑 | 避法 |
|---|---|
| `--resume` 不跨目录:workflow store 是路径绑定,迁目录=搬 .eve/in-process | 迁移清单必含 run store 合并 |
| hc run 复合命令三死法(模板空/cmd 当程序名 exec/task 成参数) | 复合命令用 sh -c 全串或另台;hc run 传单命令 |
| dev=TUI 进程=agent 本体:自杀重启必须延迟脚本/外部执刀 | 重启类操作 owner 执刀,agent 设计回滚与报告文件 |
| 项目 .claude 目录是运行态,CC 记忆真源在 ~/.claude/projects(用户级) | 清理别慌:判例 memory 在用户级不会丢;eve 侧 .claude(state)可删 |
| 顶层 CLAUDE.md vs eve 框架 CLAUDE.md(@AGENTS.md include)同名不同物 | 分辨:容器说明 vs 框架文件,后者保留 |

## 后果

正向:单真仓自管理(eve 进化速度显性化);容器-仓两层职责清;770MB 释放;CC 工作面与 eve 仓分离。
负向/挂账:①ccoe_cli 的 .mcp.json/客户端配置在仓根(消费面随仓走,settings env 真源不变);②t32 旧台退役后 t3g 是新家(herdr-app eve-ccoe space 指旧台,下次 space 重建即指新台)。
