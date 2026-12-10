---
name: runbook-vault-unseal
title: Vault 解封 SOP(Shamir 3/5 · lan-linux2)
status: active
date: 2026-12-10
tags: [runbook, ccoe-agent, vault, unseal, shamir, disaster-recovery]
---

# Vault 解封 SOP(Shamir 3/5 · lan-linux2)

> **口径**:本页是**可执行 SOP**,不是研究笔记。实例事实由 commander 交叉验证后提供;值的形体与实例实际形态以本页 §0 为准。
> **零值纪律**:全文**只出现键名**,不出现任何 key 值 / 片段 / 哈希(#72 / #76)。
> **待填项**:持有人分配等**不由本文代填**,见 §2 空位表(标「待 owner 定」)。

## 0. 实例事实(处置前先对一眼)

| 项 | 事实 |
| --- | --- |
| 宿主 | **lan-linux2**(tailnet `100.64.0.5`) |
| 镜像 | `hashicorp/vault:1.21.4` |
| 存储 | **raft 单节点**(`node_id=lan-linux2`) |
| 编排 | compose project `vault`(`/opt/vault/compose.yml`),**host 网络**,`restart: unless-stopped` |
| 密封 | **Shamir 3/5**(`seal-status`: `type=shamir`、`t=3`、`n=5`);**无 auto-unseal**(KMS / transit 均未配) |
| 后果 | **主机或容器一重启,总线即停在 sealed**,必须 3 把 key 到场 |
| 监听 | 明文 http **只绑 tailnet `100.64.0.5:18200`**(cluster 口 `18201`) |
| 域名 | `vault.ts.d3fend.cn` 由**同机 Caddy fleet-proxy**(`/opt/fleet-proxy/Caddyfile`)反代 |
| 反代路径 | **不经 lan-linux 的 edge-traefik**(故障分界时勿往那边找) |
| 钥匙位置 | 5 枚 key 在 **mac SOPS 金库**:`vault_unseal_key_1..5`;另有 `read_token` / `write_token` / `vault_approle_role_id` / `vault_approle_secret_id` |

## 1. 触发判据(怎么发现它 sealed 了)

三个判据任一命中即触发本 SOP(推荐三条都取,互相交叉):

| 判据 | 形 |
| --- | --- |
| health 端点 | `curl -s http://100.64.0.5:18200/v1/sys/health` → `sealed:true`,HTTP **503** |
| seal-status | `curl -s http://100.64.0.5:18200/v1/sys/seal-status` → `type=shamir`、`t=3`、`n=5`、`sealed=true` |
| CLI | `vault status` → **ExitCode 2**(密封态专用退出码) |

**反例纪律(最常见误判)**:**容器 `running` ≠ Vault 可用**。`restart: unless-stopped` 会帮你把容器拉起来,但**不会自动解封**;因为无 auto-unseal,重启后它就是一个跑着的密封进程。报活必须取上面三判据,不取容器态。

典型触发场景:主机重启 / 容器重建 / docker daemon 重启 / 宿主 OOM 杀进程。

## 2. 谁持有(3/5 语义 + 持有人分配)

### 2.1 已确定的事实

- 5 枚 key `vault_unseal_key_1..5` **现全部存于 mac SOPS 金库**(主副本)。
- **3/5 语义**:任取 **3 枚**即可开。
- ⇒ **不能把 5 枚打包在一处**:一处失守 = 全部失守,等于把「3-of-5」降级成「**1-of-1**」——闸门形同虚设。
- ⇒ (推论)持有人必须 **≥ 3 名互不相同的可信任人**,且任一人失联时仍能凑齐 3 枚。

### 2.2 持有人分配 —— **待 owner 填(本文不代填)**

| 序号 | 键名 | 持有人 | 存放形(离线介质 / 位置) | 备注 |
| --- | --- | --- | --- | --- |
| 1 | `vault_unseal_key_1` | **待 owner 定** | 待 owner 定 | |
| 2 | `vault_unseal_key_2` | **待 owner 定** | 待 owner 定 | |
| 3 | `vault_unseal_key_3` | **待 owner 定** | 待 owner 定 | |
| 4 | `vault_unseal_key_4` | **待 owner 定** | 待 owner 定 | |
| 5 | `vault_unseal_key_5` | **待 owner 定** | 待 owner 定 | |

**其他待 owner 定的空位**:

- [ ] **离线副本策略**:除 mac 金库主副本外,是否另存离线介质、存哪里、轮换与校验周期
- [ ] **值班 / 联络人**:10 分钟目标由谁承担、响应窗口怎么定
- [ ] **双人以上在场规则**:是否需要「两个不同的人分别取 key」(与 2.1 的独立性推论对齐)

> **why 这段故意留白**:持有人姓名、介质位置都是**人的安排**,不是技术推导;编造一个「看起来合理」的分配,会在真事故时把人引向错误的人。

## 3. 10 分钟恢复流程(可执行步骤序)

> 时限栏是**目标值**,非实测;目的在于让每步都有时间预算意识。

| # | 步骤 | 要点 | 目标 |
| --- | --- | --- | --- |
| 0 | **前置** | 在 tailnet 内、能打到 `100.64.0.5:18200` 的机器上操作;`VAULT_ADDR=http://100.64.0.5:18200` | 30s |
| 1 | **确认 sealed** | 跑 §1 三判据,把**原文**截下(回执与事故条目要用) | 1min |
| 2 | **取 3 把 key** | 从 mac SOPS 金库取 `vault_unseal_key_1..3`(或任选 3 枚)**一次一枚**;提取方式见下表 | 3min |
| 3 | **三次 unseal** | 每取到一枚就跑一次 `vault operator unseal`;回显应为 `Seal Progress: 1/3 → 2/3 → 3/3` | 2min |
| 4 | **校验** | `vault status` → `Sealed false`、`HA Mode active`(单节点 `standby:false`);health 端点 **200** 且 `sealed:false` | 1min |
| 5 | **抽查一个受保护读** | KV 读(用 `read_token` / approle 形),**只报键名与条数/长度**,不打印值 | 2min |
| 6 | **记录事故条目** | 写 devlog(或 incident 页):发现时刻 + 判据原文 / 重启原因 / 用了哪 3 枚(**编号,不记值**)/ 恢复耗时 / 抽查结果 / 后续项 | 1min |

### 3.1 取 key 的可行形(值零回显)

| 机器 | 形 | 状态 |
| --- | --- | --- |
| **lan-win** | `sops -d --extract '["vault_unseal_key_1"]' C:\Users\ray\.ccoe\vault.yaml` | **实测可用**(该机金库读取面只剩这个形) |
| **mac** | 无 `ccoe` 命令;直读 sops **可能**报 `identity did not match any of the recipients`(判例 #114:本仓 vault.yaml 直读不可行,需走 CLI / 库解密面) | **形待验证**;若直读失败,改走金库库面取 |

**三条铁律**:

1. **值不进 argv / 不进日志 / 不进聊天**——管道喂 stdin,或交互提示录入。
2. **一次一枚**,不要一次把 3 枚拼成一行命令。
3. **不留临时文件**;若必须中转,`0600` + 用完即焚 + 核无残留(#76)。

### 3.2 unseal 命令形

```bash
export VAULT_ADDR=http://100.64.0.5:18200
# 单枚喂入(管道形,值不进 argv):
<取 key 命令> | vault operator unseal -
```

- 若该版本不支持 `-` 读 stdin:**退回交互提示录入**(键值不进 shell 历史、不进 argv),不要改写成 `vault operator unseal <key>`。
- 每次成功回显 `Seal Progress: n/3`;第 3 枚后应直接报 `Sealed false`。
- 阈值达不到时(少于 3 枚)状态不变,**不具备部分开门风险**;重试前不必紧张,但不要反复刷。

## 4. 回退与边界

- **unseal 不动数据**:它只解除解密障;中途失败 / 重试 / 换机重跑都**无损坏风险**。
- **绝不要 `vault operator init`**:会生成新 root 与新 key set,旧数据不可用(等于换库);误操作是不可逆事故。
- **不要在 sealed 状态下做 raft 快照**:snapshot 需可服务态;先在 §3 恢复到可用,再谈备份。
- **不要在解封窗口里改 seal 配置 / 迁移存储**:先恢复可用,加固另开窗口。
- **反代故障不阻断解封**:域名面(`vault.ts.d3fend.cn`,同机 Caddy fleet-proxy)只是入口;若 Caddy 异常,**直连 `100.64.0.5:18200` 继续**。
- **不要顺手补/轮换 key**:mac 金库当前**写冻结**(3 枚 recipients × 单 `--age` × >1 拒写闸),任何写入会被闸拒;解封只用**读面**(读面不受冻结影响)。闸是承重件,不得为让写入跑通而删闸(#129)。

## 5. 后续项(backlog)

### 5.1 auto-unseal(KMS / transit)—— **待 owner 定**

- **收益**:重启自愈(无需人肉 3 枚到场),RTO 下降;不再依赖「人刚好在 tailnet 内且能取 key」。
- **代价**:①引入对云 KMS 的**强依赖**(断云 / 凭证失效 = 解不开);②**seal 信任链变化**(根信任从 Shamir 分片迁移到 KMS 权限模型,谁能调 KMS 谁就能解);③需重新评估 3/5 的灾难恢复语义(自动解封后,分片降为 **KMS 不可用时的兜底**)。
- **候选路线**(未选):云 KMS(如阿里云 KMS)或同集群 transit —— 后者的**自举问题**在单位 raft 下不成立(transit 需另一个已解封 Vault)。

### 5.2 与另两条缺口分界

- **新 Vault 快照备份缺口**(raft snapshot 周期 + 出机)与**旧 SOPS 多 recipient 写入器缺口**是**两回事**,均未修,见 [[ccoe-agent/backlog-vault-gaps-2026-12-10]]。

## 6. 交叉引用

| 类型 | 位置 |
| --- | --- |
| 三支柱 / age 与录入梯队 | [[ccoe-agent/adr/adr-0004-vault-three-pillars]] |
| 写冻结与多 recipient backlog | [[ccoe-agent/adr/adr-0011-cross-machine-vault-import]](§5) |
| 两缺口立单 + ali-bj 遗留 | [[ccoe-agent/backlog-vault-gaps-2026-12-10]] |
| 环境事实与索引 | [[ccoe-agent/research/pier-vault-index]] |
| 判例 | [[herdr-ccoe/reference/case-ledger]] #114(sops 直读不可行)· #76(临时文件也是落值处)· #72(值不进输出面)· #129(fail-closed 闸) |
