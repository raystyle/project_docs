---
name: pier-multi-cloud-ops-design
title: Pier 完整公私网 PaaS 设计(ccoe_cli 能力清单 + 六云族 + Vault/SOPS 双面八 patch)——patch#8-#15 设计注 [draft 2026-12-12 凌晨]
status: draft
date: 2026-12-12
tags: [adr, pier, tailscale, aliyun, tencent, cloudflare, aws, vault, sops, dns, mcp, paas, design]
---

# Pier 完整公私网 PaaS 设计(patch#8-#15)

> **触发**:owner 裁示「私网即 tailnet,内网核心+外网云主机」「我要 Pier 成为完整的公私网 PaaS」+ Vault 结合 SOPS 指令(rops 参考)。
> **能力真源**:herdr-ccoe ccoe_cli(24 命令 × ~90 子命令)+ ccoe-agent 十岗。
> **状态**:设计成案(八 patch),实施排窗后 W20 线。

## ccoe_cli 能力清单 → Pier PaaS 化映射(核心真源)

实测 `ccoe.exe` 全命令面(24 命令):host(21 子命令,主机全生命周期)/ services / fleet / secrets / ch / observe / rs / mesh / grant / panel / inventory / dist / costs。spaces/dispatch/agent/tool/runtimes/key 等 herdr 专属面不入 Pier。

## 八 patch 蓝图

### patch#8 tailnet 工具族(内网核心)

- vendor tailscale-mcp 工具形;tailscale-rest 2.1.1(crates.io)
- 本机 CLI + 控制面 devices/DNS/policy/keys/users;OAuth client;tier 移植

### patch#9 阿里 / #10 腾讯 / #11 CF / #12 AWS(主机矩阵)

- AWS:aws-sdk-rust(官方全量,EC2/Route53/SSM);CF:cloudflare-rs(已验)+Bearer;阿里:TAT spike;腾讯:TC3 自封装
- **主机 Shell 统一抽象**:SSM(AWS)/TAT(腾讯)/云助手(阿里)/tailscale SSH(内网)→ 一套工具四后端

### patch#13 DNS 五源合一

- 内网 dnsmasq + tailnet MagicDNS + 阿里(hichina 现役)+ DNSPod + CF/Route53 → 一条工具族管所有域名记录

### patch#14 Vault 面(vaultrs)

- vaultrs 0.8(KV v1/v2、AppRole、health/policy/seal 全覆盖 fleet 用面)
- 工具族:vault_status/kv_list/kv_get(值零回显)/kv_set(tier)/approle_list/policy_list
- 凭据:AppRole(vault_approle_mcp_*)
- **MCP 面红线:KV get 值不进工具输出**(只键名/版本/元数据)

### patch#15 SOPS 金库面(rops 参考,新增——Vault 结合 SOPS 指令落地)

**Fleet 现状**:金库 = SOPS+age(单源 `~/.ccoe` vault,116 键,ccoe vault-core loadVaultTree/saveVaultEntries 在役);W3 SOPS 零明文已 done;W2 Vault KV/AppRole done。即:**SOPS 是静态真源金库,Vault 是动态 API 库,双库并存**。

**rops 评估**(gibbz00/rops 0.1.7,★105,MPL-2.0):
- 纯 Rust SOPS 替代:CLI + **library 双 crate**(crates/lib + crates/cli)
- YAML/JSON/TOML;**age 0.11 + AWS KMS** 加密后端;aes-gcm
- 下载量 319k(crates.io 稳定在用)
- **限制**:无 PGP/Azure/GCP(我们不用);无 Vault 后端(SOPS 上游亦无——Vault 是运行时库,SOPS 是静态文件,正交)

**选型裁定(结合指令)**:
- **Pier 侧用 rops library**(crates/rops):金库文件加解密 = SOPS 兼容(age 后端,fleet 现役 sops 文件直接读写)
- **Vault 结合 SOPS 的架构**:SOPS 文件(静态真源,age 加密)→ loadVaultTree 读入 → **vault_sync 推 KV2 到 Vault**(运行时分发)→ 各消费端 AppRole 拉取。即「SOPS 是冷源,Vault 是热端,Pier 是管道+面板」
- 工具族:sops_status(金库键计数/完整性)/sops_list(键名 only)/sops_set(写面 tier,值经 stdin 零 argv)/sops_to_vault(推 KV2,值不回显)/vault_to_sops(冷备份回写)
- 与 ccoe secrets 七子命令(status/decrypt/set/list/push/export/import)全对齐——**ccoe secrets 命令族的 PaaS 化就是 patch#14+#15 合体**
- 安全红线同 #14:值零回显全族统一

### 凭据体系终图

```
age identity(~/.ccoe,SOPS 加密真源,116 键)
  ↕ rops(Pier 内嵌 library)
Pier /mcp(面板+工具:status/list/set/to_vault/from_vault)
  ↕ vaultrs
Vault KV2(运行时热端:AppRole 消费端——mcp/s3/sops/snapshot/chdb/rustfs/oo)
  ↕ grant 工具族
各服务(ccoe grant 命令族 PaaS 化)
```

## SDK 选型总表

| 面 | Rust SDK | 裁定 |
| --- | --- | --- |
| AWS | aws-sdk-rust(官方) | 直接用 |
| Cloudflare | cloudflare-rs + Bearer | 沿用已验 |
| Tailscale | tailscale-rest + CLI | crates.io |
| Vault | vaultrs 0.8 | KV2/AppRole/health |
| **SOPS** | **rops 0.1.7(library crate)** | **age 后端,SOPS 兼容,Pier 内嵌金库读写** |
| 阿里 | spike/自封装 | 待验 |
| 腾讯 | spike/TC3 自封装 | 待验 |

## 关键决策

- 凭据全 vault(AppRole 优先),最小权,scoped 渐进
- **值零回显全族**(SOPS 面+Vault 面 MCP 工具输出只键名/元数据)
- tier 三级+confirm 全族统一;主机 Shell 四后端;每族 read 先行
- **SOPS=冷源(age 文件真源),Vault=热端(KV2 运行时),Pier=管道+面板**——双库分工,不合并

## 排程(W20 线,窗后)

- #8 一天 / #9+10 spike / #11 半天 / #12 半天 / #13 一天 / #14 半天 / **#15 半天(rops library + vault_sync 通道已有 W2.1 实战)**
- ccoe 命令族 PaaS 化与 patch 穿插;前置:夜窗完成

## 关联

- [[ccoe-agent/adr/adr-0013-orchestration-engine-mission-run-workflow]]
- ccoe_cli 真源:lan-win D:\repos\herdr-ccoe\ccoe_cli;ccoe secrets 命令族先例
- vault-core.ts(loadVaultTree/saveVaultEntries)= vault_sync 管道先例(W2.1 实战)
- Pier fork main 5c5520c
