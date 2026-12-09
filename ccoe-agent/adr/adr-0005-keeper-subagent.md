---
name: adr-0005-keeper-subagent
title: ADR-0005 密钥管理者子 agent(keeper)+ ccoe secrets 代码抽离
status: proposed
date: 2026-12-10
tags: [adr, ccoe-agent, keeper, secrets, extraction, herdr-popup]
---

# ADR-0005 密钥管理者子 agent(keeper)+ ccoe secrets 抽离

## 裁定链(2026-12-10,九连)

- 「我是希望 ccoe-agent 集成一个密钥管理者 agent」(裁定 8)
- 「secrets set 应该是一个 herdr app 浮层交互」(裁定 9a)
- 「由 agent 自定义」(浮层参数 agent 定义,裁定 9b)
- 承接 [[ccoe-agent/adr/adr-0004-vault-three-pillars]](三支柱+agent 零明文宪法+四段生命周期)

## 决策

**把 ccoe_cli 的 secrets 域实现抽离进 ccoe-agent,作为 keeper 子 agent 的工具面。**

### 抽离面(源码级盘点,2026-12-10)

| 文件 | 行数 | 职责 |
|---|---|---|
| src/lib/vault.ts | 657 | 金库真源:loadVaultTree/saveVaultEntries/deleteVaultEntries/writeVaultTree(写前闸/快照/YAML 形)/身份链/迁移 |
| src/lib/getpass.ts | 184 | 密录四级梯队:promptHidden/spawnPromptWindow/herdrSpawnSecretPopup/waitForFile |
| src/lib/keystore.ts | 94 | app.key+identity.enc 二次加密(appRoot ~/.ccoe) |
| src/lib/brands.ts | 53 | Secret 红线盒(序列化恒 [REDACTED]) |
| src/core/vault-sync.ts | 425 | Vault KV 同步:vaultFace/vaultToken/vaultSyncPlan/vaultSyncApply(AppRole login+KV v2) |
| 计 | ~1413 行 | +errors.ts 里 ActlError(抽最小面) |

依赖:node:fs/os/path/crypto/child_process/net/readline + age-encryption + sops-age(ccoe-agent 新增两个 npm 依赖,与 ccoe_cli 同版本 ^4.0.2/age-encryption)。

### 抽离纪律

1. **只读复制,不碰 eve-ccoe 仓**(AGENTS.md 红线);ccoe_cli 原件不动,双轨并存
2. **金库位置不变**:`~/.ccoe/vault.yaml` 同一真源,两轨读写同一文件(keystore appRoot/键名契约冻结的既有裁定)
3. **保 8 个写前闸**:多收件人闸(VAULT_MULTI_RECIPIENT_WRITE_BLOCKED)/空树守卫/快照/明文 tmp 即焚/YAML 单引号保 string/身份链/SOPS 官方二进制写/Secret 红线盒
4. 零注释纪律(ccoe-agent tslint hook 拦)+去密录四级梯队中的 spawnPromptWindow(级 3 弹终端窗)——keeper 用 herdr 浮层替代,不引入 WT/xterm 分支
5. 测试面:新写 keeper 域单测(不搬 ccoe_cli 25 测试文件,量级不匹配)

## keeper 子 agent 形态

```
agent/subagents/keeper/
├── agent.ts          # defineAgent({description:"密钥管理者:金库键的增删查/人面录入编排/Vault KV 同步。凭据任务交给它", model: overcast("ds-cx-flash")})
├── instructions.md   # 守则:零明文宪法/闸纪律/浮层流程/先报后动清单
└── tools/
    ├── vault_status.ts   # 状态:路径/身份链/键数/len(零值)
    ├── vault_get_meta.ts # 键名+len+h6(零值投影,maskSecret 形)
    ├── vault_set.ts      # 人面录入编排:发 herdr 浮层→等 0600 回传→saveVaultEntries
    └── vault_sync.ts     # KV 同步 plan/apply(AppRole face)
```

工具只做四件事:**status / list-meta / set(经浮层) / sync**。delete/rotate 不给工具面(敏感写先报 owner,由 owner 在 ccoe_cli 侧执行)。

## 浮层录入流(裁定 9a+9b 的实现形)

```
keeper.vault_set(key, {title, hint})
 1. hc run --bg --name vault-input-N --cwd ~/.ccoe claude   (起录入台,agent 环境)
 2. herdr-app do terminal.peek --terminal <台址>            (浮层,人面对话框)
 3. hc send <台> "读 <0600文件路径> 待写;读 vault-set-prompt.md"  (agent 自定义:标题/提示/键名说明)
 4. 录入台 TTY promptHidden → 0600 文件回传
 5. keeper 读文件 → saveVaultEntries({key: value}) → 即焚
 6. 回执:键名+chars,零值
```

浮层由 **agent 定义**(裁定 9b):vault_set 工具参数 title/hint 由调用方 agent 传;录入台内跑的是一段 agent 自定义的 markdown 提示(vault-set-prompt.md 由 vault_set 动态生成),不依赖缺位的 actl-prompt 插件。

**安全四零**继承:零 argv(promptHidden)/零回显(掩码)/零消息面(文件回传)/零半写(超时即焚)。值全链:人剪贴板→浮层 TTY→0600 文件→saveVaultEntries 加密→金库。keeper agent 本身不见值(读文件的是录入台进程,keeper 只收 chars 回执)——**agent 零明文宪法(ADR-0004 裁定 4)在录入面也成立**。

## 排序

1. 抽离五文件进 agent/lib/(改名 vault-*.ts,去注释,零 eve-ccoe 改动)
2. keeper 子 agent 四工具+instructions
3. 单测(金库闸/同步 plan/Secret 盒)
4. 活体验收:status→set(浮层真录)→get_meta 验 chars→sync plan
5. 提交推送

## 边界

- ccoe_cli 侧不动:双轨并存,secrets 域以 ccoe-agent keeper 为新操作面,ccoe_cli 保留 CLI 直用形态
- 金库写闸全继承,一处不加不减
- keeper 不做 delete/rotate/deleteVaultEntries(先报 owner 红线);sync 只 plan+apply(apply 是 KV 写,属分发面,过 ADR-0004 落地批)

## 关联

[[ccoe-agent/adr/adr-0004-vault-three-pillars]] · [[ccoe-agent/research/sops-age-precedent]] · [[herdr-ccoe/decisions/decision-0032]] · [[herdr-ccoe/decisions/decision-0006]]
