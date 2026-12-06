---
adr: ADR-0020
title: hc-mcp:Rust 完整 MCP 薄层桥 + 插件形部署(三道选 B)
status: accepted
date: 2026-12-06
tags: [decision, adr]
---

# hc-mcp:Rust 完整 MCP 薄层桥 + 插件形部署

## 背景

hc(herdr-core)原生已是 JSON-RPC API(`hc connect` stdin/stdout,35 方法 + `hc schema` 73KB 自描述),但非 MCP 协议——外部 agent(不装 herdr 插件的 CC/rdg-mcp 等工位)无法直接接入。用户令:用 Rust 做完整 MCP 薄层,以 Claude Code 插件形式安装部署。研究真源:[[research-hc-as-mcp]]。

## 决策

1. **选 B 道自写 Rust 薄层**(否决 A 道 mcp2cli 配置绑定):核心理由 = attach 的 framed connection 门槛——hc 帧协议(首帧 paint + 活字节流,DATA/RESIZE/CLOSE 帧)≠ MCP stdio 信封,帧转换必须写代码;Rust 桥可把 attach 活流做成差异化能力,配置道够不到。
2. **工具面 ~12**:hc_run/ls/read/send/wait/kill/exec/file_read/write/edit/machine_list/events;tools/list 走 rpc.discover 动态生成(免疫 schema 漂移)。
3. **权限分级**:默认只读(read/ls/wait),写面(send/run/kill)per-project enable——hc bypassPermissions 判例延伸。
4. **部署形**:harness-plugins 插件(.mcp.json 注册,gh-mcp 同形;远机 = ssh box hc connect 子进程转发)。
5. **执行域**:harness-plugins 仓 t7g 工位,完整仓内 adr 流程(rmcp 先例 → 坑 → 实现 → 其仓决策);本仓验收。

## 备选方案

- A. mcp2cli YAML 配置绑定:否决(attach 帧转换够不到;但可作 B 道落地前的临时过渡)
- C. 上游 herdr-core 加 --mcp 原生形:否决为本轮(挂账——hc schema 已为机器消费设计,上游顺手事;独立桥先跑,验证工具面后再推上游)

## 后果

正向:跨生态可达性(任何 MCP client 不装 herdr 插件即可派单);attach 活流面(read 的 -f 等价物进 MCP);插件市场分发渠道现成。
负向:多一个 Rust 二进制的构建/发布面(cross-compile 或 ghcr 分发待 t7g 定);hc 协议升级时桥要跟(动态 tools/list 缓解大部分);写面权限管理是插件配置面新负担。


## 补充裁定(2026-12-06,t7g 提名,用户侧确认)

**MCP 名 = herdr-mcp**(域前缀形,与 gh-mcp/openobserve-mcp 同族;不叫 hc-mcp)。插件归属(独立小插件 vs 并入 context)由 harness-plugins 侧研究轮裁定后回报,herdr-ccoe 只验收。
