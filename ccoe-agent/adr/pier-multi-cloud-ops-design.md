---
name: pier-multi-cloud-ops-design
title: Pier 完整公私网 PaaS 设计(ccoe_cli 能力清单 + 六云族 + Vault 面七 patch)——patch#8-#14 设计注 [draft 2026-12-12 凌晨]
status: draft
date: 2026-12-12
tags: [adr, pier, tailscale, aliyun, tencent, cloudflare, aws, vault, dns, mcp, paas, design]
---

# Pier 完整公私网 PaaS 设计(patch#8-#14)

> **触发**:owner 裁示「私网即 tailnet,内网核心+外网云主机」「集成完整的主机和域名操作能力」+ 定调「看看 ccoe cli 和 ccoe agent,就知道我要在 Pier 里封装什么能力。我要 Pier 成为完整的公私网 PaaS」。
> **能力真源**:herdr-ccoe 仓 ccoe_cli(24 命令 × ~90 子命令,lan-win D:\repos\herdr-ccoe)+ ccoe-agent 十岗。
> **状态**:设计成案(七 patch),实施排窗后 W20 线。

## ccoe_cli 能力清单 → Pier PaaS 化映射(核心真源)

实测 `ccoe.exe` 全命令面(24 命令):

| ccoe 命令 | 子命令面 | Pier 化 | 状态 |
| --- | --- | --- | --- |
| **host**(21 子命令!) | map/list/get/verify/tailnet/health/cloud/derp/sync/adopt/add/edit/ssh-config/exec/send/capture/sessions/kill/put/deploy/env/file | **主机全生命周期**=patch#8-12 主机矩阵+Pier agent 部署 | ❌ 核心缺口 |
| **services** | 逐口扫描聚合 | services 资产面 | ◐(yaml 手维→自动化) |
| **fleet** | status/versions/deploy | 多机群发部署 | ❌(Pier stacks 单机,补群发) |
| **secrets** | status/decrypt/set/list/push/export/import | vault 单源面=patch#14 | ❌ |
| **ch** | deploy/health/query/sync-templates/certs/app | chdb 数据面运维 | ❌ |
| **observe** | deploy/health/streams/retention/adopt-creds | openobserve 面 | ❌ |
| **rs** | creds/deploy/health | rustfs 面 | ◐(Pier s3 部分有) |
| **mesh** | status/sync/trust/watch/verify | tailnet mesh | ◐(patch#8 部分) |
| **grant** | chdb/rustfs/openobserve | 凭据分发 | ❌ |
| **panel** | 面板数据道 | dashboard | ✅ |
| **inventory** | 三清单总账(资产/服务/数据) | 总账 | ◐ |
| **dist** | images/login/fleet/pkgs | 镜像分发 | ◐(registries 部分) |
| **costs** | 云成本 | 成本面板 | ❌ |
| spaces/dispatch/agent/tool/runtimes/key/mcp/mcp-guard/serve/observe/openwrt/routeos/assets | herdr/agent 专属面 | 不入 Pier(域不同) | N/A |

## 七 patch 蓝图

### patch#8 tailnet 工具族(内网核心)

- vendor tailscale-mcp 工具形;tailscale-rest 2.1.1(crates.io)
- 本机 CLI + 控制面 devices/DNS/policy/keys/users;OAuth client
- tier 三级+confirm 移植

### patch#9 阿里 / #10 腾讯 / #11 CF / #12 AWS(主机矩阵)

- AWS:aws-sdk-rust(官方全量,EC2/Route53/SSM)——最快落地
- CF:cloudflare-rs 7.5.0(ccoe-agent 已验)+ Bearer 直调
- 阿里:ali-acs 0.8 spike + TAT;腾讯:库 spike + TC3 自封装
- **主机 Shell 统一抽象**:SSM(AWS)/TAT(腾讯)/云助手(阿里)/tailscale SSH(内网)→ 一套工具四后端(=ccoe host exec 的多云化)

### patch#13 DNS 五源合一

- 内网 dnsmasq + tailnet MagicDNS + 阿里(hichina 现役)+ DNSPod + CF/Route53
- 一条工具族管所有域名记录

### patch#14 Vault 面(vaultrs 参考,新增)

**Fleet 现状**:Vault 生产在役(vault.ts.d3fend.cn:8200 健康 200,lan-linux2,Pier 栈 running);W2 KV/AppRole 已 done;AppRole 全家(mcp/s3/sops/snapshot)在金库;ccoe secrets 命令族已有(7 子命令)。

**vaultrs 评估**(jmgilman/vaultrs 0.8,★164,活跃):
- async Rust Vault 客户端,rustls 默认;**KV v1/v2、AppRole auth、PKI、Transit、SSH secrets、sys health/policy/seal/wrapping** 全覆盖
- 与 fleet 完美契合:我们的用面 = KV2 + AppRole + health,vaultrs 全有
- **选型裁定**:Pier 用 vaultrs(vault 面 SDK;区别于 SOPS 金库 = 加密真源,vaultrs 面向 Vault HTTP API)
- 工具族:vault_status(health)/kv_list/kv_get(值零回显,键名+元数据)/kv_set(写面 tier)/approle_list/policy_list
- 凭据:AppRole(vault_approle_mcp_*)(比 token 形可轮换)
- 安全红线:**KV get 返回值不进 MCP 工具输出**(只键名/版本/元数据)——凭据纪律族在 MCP 面的延伸;值操作走 vault_sync 通道

### Pier PaaS 终图(公私网完整)

```
Pier(单一控制面,内网核心 = 唯一 /mcp 端点)
├─ 已有:容器/栈/镜像/域名/registry/备份/告警/系统/反代(17 工具)
├─ patch#8 tailnet │ #9 阿里 │ #10 腾讯 │ #11 CF │ #12 AWS(主机矩阵+Shell 统一)
├─ #13 DNS 五源 │ #14 Vault 面(vaultrs)
├─ ccoe 命令族的 PaaS 化:services 扫描/fleet 群发/inventory 总账/grant 分发/costs
└─ tier:read 默认 / write 开关 / destructive+confirm
```

## SDK 选型总表

| 面 | Rust SDK | 裁定 |
| --- | --- | --- |
| AWS | aws-sdk-rust(官方) | 直接用 |
| Cloudflare | cloudflare-rs + Bearer | 沿用已验 |
| Tailscale | tailscale-rest + CLI | crates.io |
| **Vault** | **vaultrs 0.8** | **新增;KV2/AppRole/health 全覆盖 fleet 用面** |
| 阿里 | spike/自封装 | 待验 |
| 腾讯 | spike/TC3 自封装 | 待验 |

## 关键决策

- 凭据全 vault(AppRole 优先),最小权,scoped 渐进
- **vault_kv_get 值零回显**(MCP 面红线)
- tier 三级+confirm 全族统一
- 主机 Shell 四后端统一抽象
- 每族 read 先行

## 排程(W20 线,窗后)

- #8 一天 / #9+10 spike / #11 半天 / #12 半天 / #13 一天 / **#14 半天**(vault 在役+vaultrs 成熟)
- ccoe 命令族 PaaS 化(services/fleet/inventory/grant)与 #8-14 穿插
- 前置:夜窗完成

## 关联

- [[ccoe-agent/adr/adr-0013-orchestration-engine-mission-run-workflow]]
- ccoe_cli 真源:lan-win D:\repos\herdr-ccoe\ccoe_cli(src/commands 24 文件)
- cfops/awsops 岗先例;ccoe secrets 命令族先例
- Pier fork main 5c5520c
