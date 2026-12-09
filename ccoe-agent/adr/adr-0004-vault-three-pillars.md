---
name: adr-0004-vault-three-pillars
title: ADR-0004 金库架构三支柱:age+SOPS+Vault 结合(owner 裁定)
status: accepted
date: 2026-12-10
tags: [adr, vault, sops, age, ccoe-agent, credentials]
---

# ADR-0004 金库架构三支柱:age+SOPS+Vault 结合

## 裁定(owner 原话,四连)

1. 「选择我们的金库是 age sops 和 Vault 结合」(附通用参考方案「个人多机完整方案」四段:主方案/age 私钥场景化/AppRole 简化解释/部署件全集)
2. 「本地是 keys.txt 远程是 vault kv get -field=key secret/sops/age-key」(**分发拓扑终裁**)
3. 与 [[herdr-ccoe/decisions/decision-0032]] 宪法层(owner 2026-12-09 原话)同构:「核心仍是 SOPS + Age,用本地 Docker Vault 做中心分发,配合 Tailscale。」
4. 「这样我们 agent 不接触明文密钥也能使用密钥和部署密钥」(**agent 面设计宪法**)

## agent 面宪法(裁定 4,本 ADR 的第一设计原则)

**明文值永不过 agent 上下文**。agent(ccoe-agent/eve-ccoe/任意子 agent)「使用密钥」与「部署密钥」全程只见键名/路径/长度,不见值:

| 动作 | agent 做什么 | 值在哪流 |
|---|---|---|
| 部署密钥到远程机 | 发起渲染(Vault→AppRole→0600 profile),验「键到位+行为绿」 | Vault KV → 远程机文件,agent 面只有键名回执 |
| 使用密钥跑服务 | 启动包装注入(渲染→env→exec),验 banner/探针 | 0600 文件 → 进程 env,agent 读不到渲染产物内容 |
| 需要解密面的机 | 拉取 age 私钥入进程 env(`SOPS_AGE_KEY` 从 KV),内存持有 | KV → 进程 env,不落盘不回显 |
| 验证 | 键名+len+行为验(401→200/探针两段) | 全程零值投影 |

与既有判例系同源(#110 暴露域分级、cred_env_dump/forbidden_form 零回显、判例 #108 运行值验证)——裁定 4 把这些散判例升格为架构级原则:**不是纪律要求 agent 不看值,是结构上值根本不经过 agent**。

## 三支柱与分工

| 支柱 | 角色 | 我方实况 |
|---|---|---|
| **age** | 密码学身份(私钥/公钥) | **中心面本地 keys.txt;远程机 KV 动态拉**(裁定 2);单主钥,无多接收者管理负担 |
| **SOPS** | 静态加密真源 | ~/.ccoe/vault.yaml 87 键,唯一真源;写入走 sops 官方 CLI,读取走 sops-age 纯 TS 内存解密([[herdr-ccoe/decisions/decision-0006]]) |
| **Vault** | 中心分发副本 | lan-linux2 100.64.0.5:18200(vault.ts),raft 案 A,AppRole per machine + CIDR /32;分发两样:**值副本 + age 私钥**(secret/sops/age-key) |

## 分发拓扑(裁定 2 的执行形)

| 机器 | age 身份 | 形 |
|---|---|---|
| **中心面/Vault 宿主**(lan-mac, lan-linux2) | 本地 keys.txt | 自举链铁律:Vault unseal 要解金库,金库解密要 age 身份——宿主机身份若也在 Vault 里=死锁。**宿主必须本地文件** |
| **远程机**(LAN 其余/云/agent 部署机) | KV 动态拉 | `SOPS_AGE_KEY=$(vault kv get -field=key secret/sops/age-key)`,不落地文件;在线依赖可接受(判据同 decision-0032 §D1 复议条款:可接受 Vault 不可达即不可用的端) |

**等价关系(治理含义)**:私钥入 KV 后,**读 KV `sops/age-key` 路径的权限 = 金库解密权**——该路径的 AppRole policy 面按私钥面治理(仅授给需要自解 SOPS 的机;只消费渲染值的机不给此路径)。单主钥取代多接收者:`updatekeys` 流程退役,远程机解密权管理收敛为 KV policy 一处。

## 落地现状实证(2026-12-10,vaultSyncPlan 只读面)

- KV 面 43 键(39 unchanged + 4 create 待同步:ssh_fleet_private/ssh_fleet_public/ssh_lan_identity_private/ssh_lan_identity_public),**无 age-key 形键**——裁定 2 的落地面 `secret/sops/age-key` 当前缺位,是金库门第一个待办
- 实现件全在:ccoe secrets sync(plan/apply/prune,幂等第二次 created=0)+ AppRole face(vaultFace/vaultToken,base_url 从金库 vault_base_url 键)——**零新代码,只差一键落 KV**

## 与参考方案的偏离

| # | 参考方案说 | 我们做 | 依据 |
|---|---|---|---|
| 1 | Vault 为中心,SOPS 配置进 Git | **主从反转**:金库是唯一真源不进 Git(registry/配置类进仓) | decision-0032 §1.3 三判据 |
| 2 | dev-mode root token | raft + 5 unseal + AppRole;root 已吊销永久态(管理面=金库读 root 或 3/5 重建) | decision-0032 §D5;案 A |
| 3 | 生产用 Vault Transit | 不引(断网硬失败/私钥集中单点) | decision-0032 §D1 定案 |
| 4 | 做法 B 私钥入 KV 动态拉 | **采纳,限远程机**(裁定 2);宿主机必须本地 keys.txt(自举链)——参考方案无此约束因为它不走金库 unseal | 本 ADR 自举链论证 |
| 5 | AppRole:role_id+secret_id 两文件 0600 + login 换短期 token | **同形已定**(decision-0032 §2-A):per-machine role + CIDR /32 双绑;差异:secret_id 内域无 TTL(owner 判据:失控面在主机不在凭据) | decision-0032 §2-A.1 |
| 6 | 开发机 root token 直连 | 中心面本地 keys.txt,不需要 Vault 面(root 已吊销) | 案 A |
| 7 | vault.hcl file storage + 手动 init/unseal | raft 案 A + unseal 分片入金库(owner 零日常),已跑 | 案 A |
| 8 | .sops.yaml path_regex 分 dev(age)/prod(transit) 双规则 | 单 age 规则,不分环境(无 Transit 面);分发差异在**拉取端**不在加密端 | 本 ADR #3 |

## ccoe-agent 落点

1. **金库门两形**:远程部署机默认走值分发(Vault→AppRole→渲染 0600→注入,不持私钥);需要自解 SOPS 的机走私钥拉取形——`SOPS_AGE_KEY` 从 KV 取,内存持有不落盘
2. **agent 面宪法执行**:sandbox.ts 剥离面(OVERCAST_API_KEY/ANTHROPIC_*)维持;金库门工具只出键名/len/回执,渲染与注入走 CLI 面,值不进 agent 上下文(裁定 4)
3. **进程内解密复用 sops-age**:同 ccoe_cli 热路径形(secretKey 显式传;慎用 findAllAgeKeys 自动发现——SSH 私钥转换面)
4. **MAC 缺口承接**:远程机解密链(无论 CLI 还是 sops-age)MAC 不校验——完整性判据只在中心面官方 sops CLI;远程解密结果不作完整性证据

## 风险承接

- Vault 单机 raft 容错 0:金库失=Vault 失=**远程机连私钥也拉不到**(私钥分发面同挂)——灾备兜底=中心面 keys.txt 本地文件仍在
- KV age-key 路径=解密权面:policy 泄露面等同私钥泄露;审计该路径 read 是高危信号
- sops-age 9 星小库已在热路径,升级须过 64 测试基线+活体验收
- 远程机在线依赖:Vault 不可达=该机新进程解不了密(已渲染 0600 值不受影响)

## 修订

- 2026-12-10 初版:三支柱+「age 私钥永不入 Vault」(自举循环论证泛化过度)
- 2026-12-10 修订 1:裁定 2 到场——循环只存在于宿主机 boot 链;**远程机 KV 拉私钥为正形**,私钥入 KV 由「不采」改「采纳(限远程)」;补 AppRole 参考对照
- 2026-12-10 修订 2:裁定 4(agent 面宪法)入档为第一设计原则;补 KV 面实证(43 键无 age-key,落地缺位)+ 第四段参考部署件对照(#7/#8)

## 关联

- [[herdr-ccoe/decisions/decision-0032]](宪法+分发链全规格) · [[herdr-ccoe/decisions/decision-0006]](金库读取形) · [[ai-ccoe/reference/standard-alignment]] · [[ccoe-agent/research/sops-age-precedent]]
