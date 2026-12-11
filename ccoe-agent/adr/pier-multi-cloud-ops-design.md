---
name: pier-multi-cloud-ops-design
title: Pier 完整公私网 PaaS 设计(ccoe_cli 能力清单 + 六云族 + Vault/SOPS + 持久会话九 patch)——patch#8-#16 设计注 [draft 2026-12-12 凌晨]
status: draft
date: 2026-12-12
tags: [adr, pier, tailscale, aliyun, tencent, cloudflare, aws, vault, sops, rmux, dns, mcp, paas, design]
---

# Pier 完整公私网 PaaS 设计(patch#8-#16)

> **触发**:owner 裁示「私网即 tailnet,内网核心+外网云主机」「我要 Pier 成为完整的公私网 PaaS」+ Vault 结合 SOPS + russh+RMUX 持久会话层。
> **能力真源**:herdr-ccoe ccoe_cli(24 命令 × ~90 子命令)+ ccoe-agent 十岗。
> **状态**:设计成案(九 patch),实施排窗后 W20 线。

## ccoe_cli 能力清单 → Pier PaaS 化映射(核心真源)

实测 `ccoe.exe` 全命令面:host(21 子命令,主机全生命周期)/ services / fleet / secrets / ch / observe / rs / mesh / grant / panel / inventory / dist / costs。herdr 专属面(spaces/dispatch/agent/tool/runtimes/key)不入 Pier。

## 九 patch 蓝图

### patch#8 tailnet 工具族(内网核心)

- vendor tailscale-mcp 工具形;tailscale-rest 2.1.1(crates.io)
- 本机 CLI + 控制面;OAuth client;tier 移植

### patch#9 阿里 / #10 腾讯 / #11 CF / #12 AWS(主机矩阵)

- AWS:aws-sdk-rust(官方);CF:cloudflare-rs(已验)+Bearer;阿里:TAT spike;腾讯:TC3 自封装
- **主机 Shell 统一抽象**:SSM(AWS)/TAT(腾讯)/云助手(阿里)/tailscale SSH(内网)→ 一套工具四后端

### patch#13 DNS 五源合一

- 内网 dnsmasq + tailnet MagicDNS + 阿里(hichina 现役)+ DNSPod + CF/Route53 → 一条工具族

### patch#14 Vault 面(vaultrs)

- vaultrs 0.8:KV2/AppRole/health;vault_status/kv_list/kv_get(值零回显)/kv_set/approle_list
- 凭据:AppRole;MCP 红线:值不进工具输出

### patch#15 SOPS 金库面(rops)

- rops 0.1.7 library crate(age 后端,SOPS 兼容):sops_status/list/set(stdin 值)/to_vault/from_vault
- **SOPS=冷源(age 文件真源 116 键),Vault=热端(KV2 运行时),Pier=管道+面板**——vault_sync 推拉通道
- = ccoe secrets 七子命令的 PaaS 化(#14+#15 合体)

### patch#16 持久会话层(russh + rmux-sdk,新增——paste 选型入档)

**rmux 评估**(Helvesec/rmux 0.11.0,★2720):
- Rust 异步终端复用引擎,90+ tmux 命令语义,**原生 Windows**(无 WSL——fleet 有 lan-win/wrt!)
- **rmux-sdk 0.11 crates.io**:typed SDK(create sessions/控制 panes/read output/wait_for_terminal_state)
- 本地 daemon 架构(会话驻留宿主机);**remote access 未验证**(README 自述 "remote access has not been validated")——paste 的「SSH 隧道 + 本地 SDK 连远端 daemon」正是绕过此限制的正解,但依赖该未验证面
- Web sharing + Claude teammate mode(遥相呼应我们的多 agent 架构)

**选型裁定**(paste 架构采纳+fleet 现状修正):
- **Paste 架构采纳**:RemoteSession 抽象层(russh + rmux-sdk 双接口);模式 1(SSH 隧道→Unix socket 转发→本地 SDK 连远端 daemon)起步
- **核心原语**:ensure_session(detached 重入)/run_and_wait(send+expect+timeout)/snapshot/断线重连(russh 重连+会话仍在——RMUX 的本质优势)
- **fleet 现状修正**:今晚 tmux_run 工具(libtmux SSH engine 桥)已落并 dogfood 验证——patch#16 是它的** Rust 原生升级**(去 Node 依赖,入 Pier 进程),tmux_run 保留为过渡
- **与 ccoe host 命令族对齐**:host exec/send/capture/sessions/kill 的持久会话化(21 子命令的核心块)
- **多机批量**:连接池+标签+tokio 并发(=ccoe fleet deploy 群发的底座)
- 审计:命令/输出/时戳落 SQLite(复用 pier.db)
- tier:session 生命周期操作全 write 档;kill destructive+confirm

**注意点**(paste 提示+补充):daemon 预部署(fleet 已有 pier-agent 分发通道);socket 权限;RMUX remote 面未验证→ spike 先行(w20 图内独立验证节点);版本锁定(0.11 wire 兼容)

### PaaS 终图(公私网完整,九层)

```
Pier(单一控制面,内网核心 = 唯一 /mcp 端点)
├─ 已有 17 工具(容器/栈/域/registry/系统)
├─ #8 tailnet │ #9-12 主机矩阵四云 │ #13 DNS 五源
├─ #14 Vault(vaultrs)│ #15 SOPS(rops)——冷热双库管道
├─ #16 持久会话层(russh+rmux-sdk,RemoteSession 抽象)
├─ ccoe 命令族 PaaS 化(services/fleet/inventory/grant/costs)
└─ tier:read 默认/write 开关/destructive+confirm
```

## SDK 选型总表

| 面 | Rust SDK | 裁定 |
| --- | --- | --- |
| AWS | aws-sdk-rust(官方) | 直接用 |
| Cloudflare | cloudflare-rs + Bearer | 沿用已验 |
| Tailscale | tailscale-rest + CLI | crates.io |
| Vault | vaultrs 0.8 | KV2/AppRole |
| SOPS | rops 0.1.7 library | age 后端兼容 |
| **持久会话** | **russh + rmux-sdk 0.11** | **RemoteSession 抽象;rmux remote 面 spike 先行** |
| 阿里/腾讯 | spike/自封装 | 待验 |

## 关键决策

- 凭据全 vault(AppRole),值零回显全族;tier 统一;read 先行
- SOPS=冷源/Vault=热端/Pier=管道
- 主机 Shell 四后端统一抽象(SSM/TAT/云助手/SSH);持久会话 = rmux 升级 tmux 桥
- tmux_run(Node/libtmux)保留过渡,Patch#16 落地后 Rust 原生替代

## 排程(W20 线,窗后)

- #8 一天 / #9+10 spike / #11 半天 / #12 半天 / #13 一天 / #14 半天 / #15 半天 / **#16 一天(含 rmux remote spike)**
- ccoe 命令族 PaaS 化穿插;前置:夜窗完成

## 关联

- [[ccoe-agent/adr/adr-0013-orchestration-engine-mission-run-workflow]]
- ccoe_cli 真源:lan-win D:\repos\herdr-ccoe;tmux_run 工具(9a03724)过渡先例
- vault_sync 通道(W2.1);Pier fork main 5c5520c
