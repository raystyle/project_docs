---
name: adr-0004-vault-three-pillars
title: ADR-0004 金库架构三支柱:age+SOPS+Vault 结合(owner 裁定)
status: accepted
date: 2026-12-10
tags: [adr, vault, sops, age, ccoe-agent, credentials]
---

# ADR-0004 金库架构三支柱:age+SOPS+Vault 结合

## 裁定(owner 原话)

「选择我们的金库是 age sops 和 Vault 结合」(2026-12-10,附通用参考方案「个人多机完整方案(SOPS+Age / Docker Vault / Tailscale)」两段:主方案+age 私钥场景化建议)。

与 [[herdr-ccoe/decisions/decision-0032]] 宪法层逐字同构(owner 2026-12-09 原话):「核心仍是 SOPS + Age,用本地 Docker Vault 做中心分发,配合 Tailscale 把所有机器连成一个安全私网。」——本 ADR 是该宪法在 ccoe-agent 面的正式接收,非新架构。

## 三支柱与分工

| 支柱 | 角色 | 我方实况 |
|---|---|---|
| **age** | 密码学身份(私钥/公钥) | 本地 keys.txt + SOPS_AGE_KEY_FILE 链;中心面持有,端机不持(decision-0032 §D3:端机只拉明文⇒不需要 recipient) |
| **SOPS** | 静态加密真源 | ~/.ccoe/vault.yaml 87 键,唯一真源;写入走 sops 官方 CLI,读取走 sops-age 纯 TS 内存解密([[herdr-ccoe/decisions/decision-0006]]) |
| **Vault** | 中心分发副本 | lan-linux2 100.64.0.5:18200(vault.ts 域名),raft 单机案 A,AppRole per machine + CIDR /32 绑 tailnet IP;39 键 ⊂ 真源 87 键 |

依赖链单向:**Vault 的 unseal 分片入金库(SOPS+age 保护),age 私钥永不入 Vault**——反方向(Vault 存 age 私钥,参考方案「做法 B」形)会造成循环依赖:金库解密依赖 Vault 在线,而 Vault 启动又要解金库取分片。参考方案的该形不采纳。

## 与参考方案的偏离(均有既有裁定背书)

| # | 参考方案说 | 我们做 | 依据 |
|---|---|---|---|
| 1 | Vault 为中心,SOPS 配置进 Git | **主从反转**:SOPS 金库是真源,Vault 是副本;金库**不进 Git**(防 git 面扩大可解密副本;registry/配置类进仓) | decision-0032 §1.3 三判据;[[ai-ccoe/reference/standard-alignment]] §2 |
| 2 | `VAULT_DEV_ROOT_TOKEN_ID` dev-mode + root token | **不用 dev-mode**:raft 单机 + 5 unseal key + AppRole,root 已 revoke 永久态 | decision-0032 §D5;vault 迁移案 A |
| 3 | 生产/云用 Vault Transit(`hc_vault_transit_uri`) | **不引 Transit**:私钥集中=单点;每次解密在线调 Vault=断网硬失败;消费面吃 env 值 | decision-0032 §D1 定案(三条理由+复议条件写死) |
| 4 | 做法 B:`vault kv put secret/sops/age-key` 存 age 私钥,服务器动态拉 | **age 私钥不入 Vault**:分发的是**值**(Vault KV 明文副本),不是解密权;端机 AppRole 拉值渲染 0600,不需要 age 身份;且我们 Vault unseal 依赖金库,私钥入 Vault=自举循环 | 本 ADR 循环依赖论证;decision-0032 §D3 |
| 5 | 「私钥备份到 Vault KV 作为灾备」 | **不采**:备份走金库自身备份面(~/.ccoe 备份)与密码管理器;Vault 备份私钥=把解密权副本落进我们并不信任为密码学真源的系统 | decision-0006 金库不迁立场;本 ADR 单向链 |
| 6 | 开发机本地 keys.txt,SOPS 默认发现 | **采纳**(唯一照抄项):中心面(lan-mac)本地 keys.txt + SOPS_AGE_KEY_FILE;非 agent 端机不持身份 | decision-0032 §D3 单钥自洽 |

## ccoe-agent 落点(本 ADR 的存在理由)

1. **未来金库门走分发链消费端**:ccoe-agent 各部署机不自解 SOPS——走「Vault 副本 → AppRole per machine → 渲染 CLI → 0600 profile → 进程注入」(decision-0032 §2);agent 机不持 age 身份,符合「端机不需要 recipient」裁定
2. **sandbox env 剥离面维持**:sandbox.ts 已剥 OVERCAST_API_KEY/ANTHROPIC_*(启动期定型);金库门建立后,注入面走启动包装(渲染→注入),不进 agent 可读 env 常驻
3. **进程内解密复用 sops-age**:ccoe_cli 热路径已实证(vault.ts/lan.ts/device.ts/grant.ts 四文件 import decryptSops);ccoe-agent 若需中心面读密,同一库同一形(secretKey 显式传,不依赖 findAllAgeKeys 的 SSH 自动发现——那会把 ~/.ssh/id_ed25519 卷进私钥面)
4. **MAC 缺口承接**:sops-age 不校验 MAC(issue #1 open)——完整性判据只认官方 sops CLI 面;凡「文件未被篡改」要强保证,用 CLI 解密比对,不以库解密成功当证据(判例 #108 族)。见 [[ccoe-agent/research/sops-age-precedent]]

## 风险承接(陈述,非待办)

- Vault 单机 raft 容错 0:金库失=Vault 失(案 A 已知,decision-0032 §7-1)
- audit 无 logrotate(长期跑填盘,待修)
- sops-age 9 星小库:已在热路径,升级须过 64 测试基线 + 活体验收

## 关联

- [[herdr-ccoe/decisions/decision-0032]](宪法层+分发链全规格) · [[herdr-ccoe/decisions/decision-0006]](金库形态维持 SOPS+age,sops-age 读取形) · [[ai-ccoe/reference/standard-alignment]](参考方案逐节差距账) · [[ccoe-agent/research/sops-age-precedent]](库源码研究+热路径修正)
