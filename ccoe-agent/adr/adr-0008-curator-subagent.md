---
name: adr-0008-curator-subagent
title: ADR-0008 档案管理员子 agent(curator)——context 网关 MCP 直连
status: accepted
date: 2026-12-10
tags: [adr, ccoe-agent, curator, context-gateway, mcp]
---

# ADR-0008 档案管理员(curator)+ context 网关直连

## 裁定链(2026-12-10)

- 「做档案管理 直接操 context mcp」(第四岗开工)
- 「gist 代码片段笔记」(gist 定位=片段知识载体,与 brain.md 文档分工)
- 承接 [[ccoe-agent/adr/adr-0007-team-personas]](curator=档案管理员已留名)

## 落地(commit 8dd8b86)

**连接件**(agent/subagents/curator/connections/context-gateway.ts):
- `defineMcpClientConnection` from "eve/connections"(目录约定:agent/connections/ 或**子 agent 目录下 connections/**——子 agent 目录也是 agent root)
- url=CONTEXT_GATEWAY_URL(默认 context-gateway.ts.d3fend.cn/mcp)+ auth getToken 读 CONTEXT_GATEWAY_BEARER
- 工具白名单 44 枚:brainmd 24/gh 12/gist 7(写面 gist create/update 在列,外发纪律在 instructions)

**curator 三件**(agent/subagents/curator/):agent.ts(description 派单判据)+instructions.md(宪法:单一真源/先查后写/删走回收站/域前缀;能力面三库分工;时间用 brainmd_current_datetime 不猜)+connections/(自家 MCP)

**启动包装**(scripts/dev-with-vault-env.sh):金库→loadVaultTree→export CONTEXT_GATEWAY_BEARER/OVERCAST_*→exec npm run dev——**ADR-0004 分发链首次真跑**(值金库→进程 env,不进对话)

## 验收(金标准,root 交叉验真)

1. 首轮:Bearer 缺位→连接工具装载失败→root 精准定位「CONTEXT_GATEWAY_BEARER env 缺位,凭据分发缺口」
2. 注入重启(dev-with-vault-env.sh):根侧 43 工具全活
3. **关键迁移**:connections 从根目录移进 curator 自家目录(根卸挂,知识面专归档案管理员)——子 agent 目录也是 agent root 的框架实证
4. 终验:curator **自调**网关(eve__tool 全名寻址,43 工具挂载,结构化返回),15 笔记两轮独立读取 path 全一致;root 侧 eve__search「No entries named context-gateway__」证明代跑路径物理不存在

## 判例(两新)

1. **connection 工具面默认只挂根**:子 agent 要用须把 connections/ 放进自己目录(eve discoverSubagents→discoverAgentRoot 递归)
2. **Bearer 注入是进程级**:热载不重读 env,须重启 dev 服;启动包装(金库→env→exec)是 ADR-0004 值流的落地形

## 班子终态(四岗)

| 岗 | 代码名 | 面板 |
|---|---|---|
| 运维主管 | (root) | 编排 |
| 操作员 | operator | herdr 25 工具+3 SKILL |
| 密钥管理员 | custodian | 8 工具 |
| 运维工程师 | sysops | 6 工具 |
| 档案管理员 | curator | context 网关 43 工具 |

## 余项

- 目录归拢(research-*/verify-*/day-* 根平铺 vs 子目录不齐)——敏感写待 owner 点头
- watchman(值班监控员)留岗未建

## 关联

[[ccoe-agent/adr/adr-0007-team-personas]] · [[ccoe-agent/adr/adr-0004-vault-three-pillars]] · [[ccoe-agent/adr/adr-0005-keeper-subagent]]
