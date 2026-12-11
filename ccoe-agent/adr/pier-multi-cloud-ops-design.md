---
name: pier-multi-cloud-ops-design
title: Pier 多云主机+域名操作面集成设计(tailnet/阿里/腾讯/CF/DNS 五合一)——patch#8-#12 设计注 [draft 2026-12-12 凌晨]
status: draft
date: 2026-12-12
tags: [adr, pier, tailscale, aliyun, tencent, cloudflare, dns, mcp, design]
---

# Pier 多云操作面集成设计(patch#8-#12)

> **触发**:owner 裁示「私网即 tailnet,内网核心+外网云主机」「集成完整的主机和域名操作能力」+ 腾讯/Cloudflare 补全指令。
> **源码研读**:tailscale-mcp(v2.1.1)+ ali-acs 0.8 示例 + 腾讯选型分析 + CF SDK 现状分析。
> **状态**:设计成案,实施排窗后 roadmap W20 线。

## 五 patch 蓝图

### patch#8 tailnet 工具族(源码级移植 tailscale-mcp)

- **不依赖 tailscale-mcp crate**(lib 无稳定性声明);**依赖 tailscale-rest 2.1.1**(crates.io 稳定)
- 本机面:tailscale CLI;控制面:devices/DNS/policy/keys/users
- 凭据:OAuth client(vault ts_oauth_*);tier 三级+confirm 移植

### patch#9 阿里云 ECS 工具族

- `ali-acs 0.8` spike;TAT=云助手 RunCommand(DERP 救援先例)
- 凭据:RAM 子账号最小权(vault ali_*);unwrap 不照抄

### patch#10 腾讯云 CVM 工具族

- DNS(DNSPod):`jh-tencent-api 0.1` spike;CVM:`tencent-sdk 0.1` spike
- SG+TAT:**自封装 TC3-HMAC-SHA256**(签名层分离,与 tailscale-rest 同构)
- 凭据:子账号(vault tc_*);TAT 先例:DERP 救援

### patch#11 Cloudflare 工具族(paste 分析入档 + fleet 现状修正)

**Fleet 现状**(关键修正——paste 分析缺我们上下文):
- **ccoe-agent 已用官方 `cloudflare-rs 7.5.0`**(cfops 岗:zones/DNS/Workers/安全,token 金库,写面过人面)
- **vault 已有**:cloudflare_master_token + R2 registry CI 凭据(cf_r2_registryci_*)
- **域名现状**:d3fend.cn 在 **hichina(万网)** 非 CF;oohmygh.com 无 NS(直指 IP)
- 即:CF 面现在是 **R2(registry CI)+潜在 Workers 面**,不是 DNS 主面

**选型裁定**(结合 paste 分析与 fleet 现状):
- 沿用**官方 cloudflare-rs 7.5.0**(ccoe-agent 已验证在用,paste 说"WIP 完整度低"但我们的用面 zones/DNS/R2 恰在其覆盖内)
- R2/Workers 扩展面:官方 crate + 缺口 Bearer reqwest 直调(CF 鉴权最简,一行 token)
- 不引入 cloudflare-api 0.1(社区生成版)——两套来源不如一套官方+直调补缺
- 工具:zones/DNS 记录 CRUD/R2 bucket/Workers 部署
- 凭据:现 cloudflare_master_token 过渡→轮换为 scoped API token(vault)

### patch#12 DNS 操作面(五源合一——终极件)

- 内网:dnsmasq/hosts(W1.3 面)
- tailnet:MagicDNS/Nameserver(tailscale-rest)
- 阿里 DNS:自封装签名(d3fend.cn 现役面!)
- 腾讯 DNSPod:jh-tencent-api 或自封装
- Cloudflare DNS:cloudflare-rs(潜在迁移面)
- 一条 Pier 工具族管所有域名记录,不分内外云

## 关键决策(已定)

| 决策 | 裁定 | 依据 |
| --- | --- | --- |
| tailscale-mcp | vendor 移植 | lib 无稳定性声明 |
| tailscale-rest | crates.io | 纯 REST 稳定 |
| 阿里 SDK | spike 后定 | ali-acs 0.8 未验 |
| 腾讯 SDK | DNS/CVM 库 spike;SG+TAT 自封装 | 签名层分离 |
| **CF SDK** | **官方 cloudflare-rs 7.5.0(已验证在用)+ Bearer 直调补缺** | fleet 现状优先于通用分析 |
| 凭据 | 全 vault,最小权,scoped token | 凭据纪律族 |
| tier | 三级+confirm | tailscale-mcp 模型 |
| 挂载 | Pier /mcp 同骨架 | mcp.rs 就位 |

## 架构总图

```
Pier(单一控制面,内网核心)
├─ /mcp(17 工具 + 五族扩展)
│   ├ tailnet(#8)├ 阿里(#9)├ 腾讯(#10)├ Cloudflare(#11)
│   └ DNS 五源合一(#12)
├─ 主机矩阵:内网核心(lan-*/wrt)+ 阿里(ali-bj)+ 腾讯(tc-bj/tc-hk)+ CF(R2/Workers)+ 海外(oob)
└─ tier:read 默认 / write 开关 / destructive+confirm
```

## 排程

- W20 线(窗后):#8 一天 / #9+10 spike 各半 / #11 半天(官方 crate 已熟)/ #12 一天
- 前置:夜窗完成

## 关联

- [[ccoe-agent/adr/adr-0013-orchestration-engine-mission-run-workflow]]
- cfops 岗先例(agent/subagents/cfops)
- Pier fork main 5c5520c
