---
name: adr-0005-keeper-subagent
title: ADR-0005 密钥管理者子 agent(keeper)+ ccoe secrets 代码抽离
status: accepted
date: 2026-12-10
tags: [adr, ccoe-agent, keeper, secrets, extraction, herdr-popup]
---

# ADR-0005 密钥管理者子 agent(keeper)+ ccoe secrets 抽离

## 裁定链(2026-12-10,十三连)

- 「我是希望 ccoe-agent 集成一个密钥管理者 agent」(裁定 8)
- 「secrets set 应该是一个 herdr app 浮层交互」(9a)
- 「由 agent 自定义」(浮层参数 agent 定义,9b)
- 「把 ccoe secrets 代码抽离出来 变成 agent 的内置工具」(10)
- 「包括 vault 对不同应用 role 和 SECRET 的管理分发」(11)
- 「lan-xxx 各端机器应该都带初始的 VAULT_TOKEN 和 sops/age/keys.txt,可以操作 vault 录入密文,可以本地加密解密 token,agent 只是帮助自动操作」(12)
- 「可以管理 role 去远程分发」(13a)
- 「keeper 应该要本地检查是否注入了和 bash ssh 远程检查是否注入了」(13b)
- 承接 [[ccoe-agent/adr/adr-0004-vault-three-pillars]](三支柱+agent 零明文宪法)

## 落地(2026-12-10,commit adc6c1a,GitHub 已推)

**lib 八件**(agent/lib/,抽离自 ccoe_cli 只读复制,零 eve-ccoe 改动):
vault-core(读链 sops-age/写链 sops CLI/闸/快照/身份链)/vault-errors/vault-brands(Secret 红线盒)/vault-keystore(app.key+identity.enc)/vault-getpass(promptHidden+0600 回传)/vault-approle(AppRole login+KV v2 REST)/vault-sync(SYNC_KEYS 43+diff+plan/apply)/vault-role-admin(建 role/签发/销毁/隔离;VAULT_MGMT_TOKEN 门)

**keeper 八工具**(agent/subagents/keeper/tools/):

| 工具 | 面 | 写? |
|---|---|---|
| vault_status | 体检(路径/身份链/快照/sops bin) | 读 |
| vault_list | 键名+len 清单 | 读 |
| vault_set | herdr 浮层人面录入(title/hint agent 自定义) | 金库写 |
| vault_sync | KV 同步 dry-run/apply | KV 写 |
| vault_check | 注入验证:本地+hc exec 远程逐机(VAULT_TOKEN/SOPS_AGE_KEY/keys.txt/sops/vault.yaml/AppRole) | 读 |
| approle_ls | 列 role/CIDR/policy/secret 数 | 读 |
| approle_grant | create(名形闸+/32 双绑+policy 收窄)/issue(守卫 ≥3 拒;值直入金库键)/destroy | Vault 写 |
| approle_distribute | role_id/secret_id/KV 值落远端 0600(hc stdin,值不进对话) | 远端写 |

**scripts/vault-input-entry.ts**:浮层录入台(TTY promptHidden;0600 回传即焚)

## 验收记录(全绿)

- typecheck 0 错;26/26 测试绿(6 新闸测:Secret 盒 REDACTED/mask/recipient 计数/多收件人拒写+盘面零改动/身份链/首建 undefined)
- 真金库活体:vault_status(92 top 键,sops bin 在,custody 在)+vault_list 91 数据键零值投影全通
- 热载实战:34 次 reload failed→根因 authored-modules 缓存旧 entry(`createOpenAICompatible from "ai"`)→修 import+内容变更→01:25 缓存全新→失败停涨。**新判例:缓存不随源码修好自动换,须内容再变更触发重编译**(与「热载失败不重试须 touch」同根)

## 未完(下一批,待 owner)

- vault_set 浮层活体:链路代码绿,需 owner 人在 GUI 前真录一次
- approle 面:须 VAULT_MGMT_TOKEN 注入(generate-root 或 admin AppRole)
- vault_sync 活体:43 键 diff 对拍(4 create 待同步:ssh_fleet/ssh_lan 四件)
- age-key 入 KV(ADR-0004 第一待办):keeper vault_set 直接可录 sops/age-key

## 边界(恒)

- 删除/轮换/隔离不在 keeper 工具面(owner 红线先报后动)
- 金库 ~/.ccoe/vault.yaml 双轨真源不变(ccoe_cli/keeper 读写同一文件)
- 值永不进 keeper 对话(结构性:录入走浮层回传,分发走 hc stdin,签发直入金库键)
- ccoe_cli 原件零改动

## 关联

[[ccoe-agent/adr/adr-0004-vault-three-pillars]] · [[ccoe-agent/research/sops-age-precedent]] · [[herdr-ccoe/decisions/decision-0032]] · [[herdr-ccoe/decisions/decision-0006]]
