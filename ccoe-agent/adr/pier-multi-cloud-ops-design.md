---
name: pier-multi-cloud-ops-design
title: Pier 多云主机+域名操作面集成设计(tailnet/阿里云/腾讯云/DNS 四合一)——patch#8-#11 设计注 [draft 2026-12-12 凌晨]
status: draft
date: 2026-12-12
tags: [adr, pier, tailscale, aliyun, tencent, dns, mcp, design]
---

# Pier 多云操作面集成设计(patch#8-#11)

> **触发**:owner 裁示「私网即 tailnet,内网核心+外网云主机」「集成完整的主机和域名操作能力」+ 腾讯云补全指令。
> **源码研读**:tailscale-mcp(v2.1.1,186 工具,Rust)+ owner paste 的 ali-acs 0.8 / 腾讯云选型分析。
> **状态**:设计成案,实施排窗后 roadmap 新 W 线(W20 多云主机+DNS 操作面)。

## 四 patch 蓝图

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
- 工具:describe_instances/security_group 规则/RunCommand(云助手)/实例生命周期
- 凭据:RAM 子账号最小权限(vault ali_*),缺键报盲窗不 panic
- paste 示例警示:unwrap() 无兜底不照抄

### patch#10 腾讯云 CVM 工具族(paste 选型分析入档)

- **选型结论采纳**(稳定性排序):
  - DNS(DNSPod):`jh-tencent-api 0.1`(专用库最省心)——仍需 spike 验证
  - CVM 查询/启停:`tencent-sdk 0.1`(lvillis,异步+TC3 签名完整)——spike 验证
  - 安全组+TAT RunCommand:**自封装 TC3-HMAC-SHA256 签名**(签名层稳定,官方文档清晰)
- 设计哲学认同:「签名层与业务调用分离,不依赖单一大库」——与 tailscale-rest 同构
- 凭据:子账号最小权(vault tc_*),缺键报盲窗
- TAT 先例:fleet 已用 TAT RunCommand 做 DERP 救援,面已验证

### patch#11 DNS 操作面(四源合一——终极件)

- 内网:dnsmasq/hosts 层(现 W1.3 的 A 记录面)
- tailnet:MagicDNS/Nameserver(tailscale-rest)
- 公网阿里:自封装签名(ali-dns 0.0.1 弃)
- 公网腾讯:DNSPod(jh-tencent-api 或自封装)
- 一条 Pier 工具族管所有域名记录,不分内外云——「主机和域名完整操作能力」

## 关键决策(已定)

| 决策 | 裁定 | 依据 |
| --- | --- | --- |
| tailscale-mcp 集成形 | vendor 移植非 crate 依赖 | 其 lib 无稳定性声明 |
| tailscale-rest | crates.io 依赖 | 纯 REST 客户端稳定面 |
| 阿里 SDK | spike 验证后定 | ali-acs 0.8 未验,ali-dns 0.0.1 不用 |
| 腾讯 SDK | DNS 用 jh-tencent-api、CVM 用 tencent-sdk,均 spike;SG+TAT 自封装 TC3 | paste 选型分析:签名层分离最稳 |
| 凭据 | 全走 vault,OAuth/RAM/子账号最小权 | 凭据纪律族 |
| tier | 三级+confirm 移植 | tailscale-mcp 安全模型精良 |
| 工具挂载 | Pier /mcp 同骨架 | mcp.rs 已就位,加工具即扩 |

## 架构总图

```
Pier(单一控制面,内网核心)
├─ /mcp(现有 17 工具 + 扩展)
│   ├ tailnet 族:本机 CLI + 控制面 REST(#8)
│   ├ 阿里族:ECS/SG/云助手(#9)
│   ├ 腾讯族:CVM/SG/TAT(#10)
│   └ DNS 族:内网+tailnet+阿里 DNSPod+腾讯 DNSPod 四源(#11)
├─ 主机矩阵:内网(lan-*/wrt)+ 阿里(ali-bj)+ 腾讯(tc-bj/tc-hk)+ 海外
└─ tier:read 默认 / write 开关 / destructive+confirm
```

## 排程

- W20 新线(窗后):#8 一天 / #9+10 spike 各半天+实施 / #11 一天
- 前置:夜窗(01:55 opengist 窗)完成后启动
- 与 w20-post-window 图合并排期

## 关联

- [[ccoe-agent/adr/adr-0013-orchestration-engine-mission-run-workflow]](mission_run 派单这些任务)
- Pier fork main 5c5520c(tailnet-first patch#7 已合)
