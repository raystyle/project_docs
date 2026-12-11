---
name: pier-multi-cloud-ops-design
title: Pier 多云主机+域名操作面集成设计(tailnet/阿里云/DNS 三合一)——patch#8/#9/#10 设计注 [draft 2026-12-12 凌晨]
status: draft
date: 2026-12-12
tags: [adr, pier, tailscale, aliyun, dns, mcp, design]
---

# Pier 多云操作面集成设计(patch#8/#9/#10)

> **触发**:owner 裁示「私网即 tailnet,内网核心+外网云主机」「集成完整的主机和域名操作能力」。
> **源码研读**:tailscale-mcp(v2.1.1,186 工具,Rust)+ owner paste 的 ali-acs 0.8 示例。
> **状态**:设计成案,实施排窗后 roadmap 新 W 线(W20 多云主机+DNS 操作面)。

## 三 patch 蓝图

### patch#8 tailnet 工具族(源码级移植 tailscale-mcp)

- **不依赖 tailscale-mcp crate**(其自述:lib 无稳定性保证,兼容面是协议非 Rust API)
- **依赖 crates/tailscale-rest 2.1.1**(纯 REST 客户端,稳定,控制面 API 全覆盖)
- 工具形借鉴其 `tools!` 宏模式(toolset/tier/idempotent/severs_local 标注)
- 本机面:execFile tailscale CLI(status/ping/netcheck/serve/funnel)
- 控制面:devices/DNS/policy/keys/users(15+11+5+7 工具族起步)
- 凭据:OAuth client 形(vault ts_oauth_*)——短命 token 优于长命 API key
- tier 分级移植:read 默认/write 开关/destructive+confirm(其安全模型精良,照抄语义)

### patch#9 阿里云 ECS 工具族

- `ali-acs 0.8` spike 先行(质量未验证;RunCommand=云助手 TAT 走得通,DERP 救援先例)
- 工具:describe_instances/security_group 规则/RunCommand(TAT)/实例生命周期
- 凭据:RAM 子账号最小权限(vault ali_*),缺键报盲窗不 panic
- paste 示例警示:unwrap() 无兜底不照抄

### patch#10 DNS 操作面(三源合一——终极件)

- 内网:dnsmasq/hosts 层(现 W1.3 的 A 记录面)
- tailnet:MagicDNS/Nameserver(tailscale-rest)
- 公网:阿里 DNS(paste 的 ali-dns 0.0.1 未验证,自封装签名更稳)
- 一条 Pier 工具族管所有域名记录,不分内外——「主机和域名完整操作能力」

## 关键决策(已定)

| 决策 | 裁定 | 依据 |
| --- | --- | --- |
| tailscale-mcp 集成形 | vendor 移植非 crate 依赖 | 其 lib 无稳定性声明 |
| tailscale-rest | crates.io 依赖 | 纯 REST 客户端稳定面 |
| 阿里 SDK | spike 验证后定 | ali-acs 0.8 未验,ali-dns 0.0.1 不用 |
| 凭据 | 全走 vault,OAuth/RAM 最小权 | 凭据纪律族 |
| tier | 三级+confirm 移植 | tailscale-mcp 安全模型精良 |
| 工具挂载 | Pier /mcp 同骨架 | mcp.rs 已就位,加工具即扩 |

## 排程

- W20 新线(窗后):patch#8 一天 / #9 spike+半天 / #10 一天
- 前置:夜窗(01:55 opengist 窗)完成后启动
- 与 w20-post-window 图合并排期

## 关联

- [[ccoe-agent/adr/adr-0013-orchestration-engine-mission-run-workflow]](mission_run 派单这些任务)
- Pier fork main 5c5520c(tailnet-first patch#7 已合)
