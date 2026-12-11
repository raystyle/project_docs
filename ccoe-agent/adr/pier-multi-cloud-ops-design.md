---
name: pier-multi-cloud-ops-design
title: Pier 多云主机+域名操作面集成设计(六云商全栈:tailnet/阿里/腾讯/CF/AWS/DNS 合一)——patch#8-#13 设计注 [draft 2026-12-12 凌晨]
status: draft
date: 2026-12-12
tags: [adr, pier, tailscale, aliyun, tencent, cloudflare, aws, dns, mcp, design]
---

# Pier 多云操作面集成设计(patch#8-#13)

> **触发**:owner 裁示「私网即 tailnet,内网核心+外网云主机」「集成完整的主机和域名操作能力」+ 阿里/腾讯/CF/AWS 四轮 SDK paste。
> **源码研读**:tailscale-mcp(v2.1.1)+ 四云 SDK 现状分析。
> **状态**:设计成案(六族全栈),实施排窗后 roadmap W20 线。

## 六 patch 蓝图

### patch#8 tailnet 工具族(内网核心)

- vendor tailscale-mcp 工具形(lib 无稳定性声明不依赖);**tailscale-rest 2.1.1**(crates.io)
- 本机 CLI + 控制面 devices/DNS/policy/keys/users;OAuth client(vault ts_oauth_*)
- tier 三级+confirm 移植

### patch#9 阿里云 ECS 工具族

- `ali-acs 0.8` spike;TAT=云助手(DERP 救援先例);RAM 子账号(vault ali_*)

### patch#10 腾讯云 CVM 工具族

- DNS:`jh-tencent-api` spike;CVM:`tencent-sdk` spike;SG+TAT:自封装 TC3-HMAC-SHA256
- 子账号(vault tc_*)

### patch#11 Cloudflare 工具族

- **fleet 现状修正**:ccoe-agent 已用官方 cloudflare-rs 7.5.0(cfops 岗)+ vault 有 master_token/R2 CI 凭据;d3fend.cn 在 hichina 非 CF
- 裁定:沿用官方 cloudflare-rs(已验证)+ Bearer 直调补缺;master token 过渡→scoped token

### patch#12 AWS 工具族(fleet 现状已半就位)

**Fleet 现状**(关键——paste 分析缺我们上下文):
- **ccoe-agent awsops 岗已在用官方 AWS SDK v3**(JS 版:@aws-sdk/client-ec2 / lightsail / route-53 / sts)
- **vault 已有**:aws_access_key_id / aws_secret_access_key / aws_region
- **Pier 侧(Rust)**:换 `aws-sdk-rust`(官方 Smithy 生成,唯一全量生产级 SDK)——EC2/Route53/SSM 三 crate 按需依赖,编译体积可控
- SSM RunCommand = 腾讯 TAT/阿里云助手的 AWS 对应物,主机 Shell 执行统一抽象的关键
- 凭据:现 IAM 键(vault aws_*)过渡;region 已在

**工具**:describe_instances / security_group / **SSM RunCommand**(远端 Shell)/ Route53 DNS 记录 CRUD / Lightsail(如有实例)

### patch#13 DNS 操作面(五源合一——终极件)

- 内网:dnsmasq/hosts(W1.3 面)
- tailnet:MagicDNS/Nameserver(tailscale-rest)
- 阿里 DNS:自封装(d3fend.cn 现役在 hichina=万网,阿里体系)
- 腾讯 DNSPod:jh-tencent-api 或自封装
- Cloudflare DNS + AWS Route53:官方 crate
- 一条 Pier 工具族管所有域名记录,不分内外云——「主机和域名完整操作能力」终局

## SDK 选型总表(paste 系列 + fleet 现状综合裁定)

| 云 | Rust SDK | 成熟度 | 裁定 |
| --- | --- | --- | --- |
| AWS | aws-sdk-rust(官方) | **唯一全量生产级** | 直接用(EC2/Route53/SSM) |
| Cloudflare | cloudflare-rs(官方 WIP)+ Bearer 直调 | 中(覆盖我们用面) | 沿用 ccoe-agent 已验形 |
| Tailscale | tailscale-rest + CLI | 高(纯 REST) | crates.io + vendor 工具形 |
| 阿里 | 无 | — | ali-acs spike / 自封装 |
| 腾讯 | 无 | — | 库 spike / TC3 自封装 |
| 内网 | tailscale CLI + dnsmasq | — | 已有 |

## 关键决策

- 凭据全 vault,最小权,scoped 渐进收紧
- tier 三级+confirm(tailscale-mcp 模型)全族统一
- 主机 Shell 执行统一抽象:SSM(aws)/TAT(腾讯)/云助手(阿里)/tailscale SSH(内网)→ 一套工具四后端
- 挂载 Pier /mcp 同骨架(mcp.rs 就位,加工具即扩)
- 每云族先 read 后 write,read 工具先行落地

## 架构总图

```
Pier(单一控制面,内网核心 = 唯一 /mcp 端点)
├─ tailnet(#8)├ 阿里(#9)├ 腾讯(#10)├ CF(#11)├ AWS(#12)
├─ DNS 五源合一(#13)
├─ 主机矩阵:内网(lan-*/wrt)+ 阿里(ali-bj)+ 腾讯(tc-bj/tc-hk)+ AWS/Lightsail + CF(R2)+ 海外(oob)
└─ tier:read 默认 / write 开关 / destructive+confirm
```

## 排程

- W20 线(窗后):#8 一天 / #9+10 spike 各半 / #11 半天(已熟)/ **#12 半天(SDK 官方全量,最快)** / #13 一天
- 前置:夜窗(01:55 opengist 窗)完成

## 关联

- [[ccoe-agent/adr/adr-0013-orchestration-engine-mission-run-workflow]]
- cfops/awsops 岗先例(agent/subagents/)
- Pier fork main 5c5520c
