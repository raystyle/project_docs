---
name: adr-0011-cross-machine-vault-import
title: ADR-0011 跨机金库取键:每机 local scope 缺口与 import 面(proposed)
status: proposed
date: 2026-12-10
tags: [adr, ccoe-agent, vault, sops, cross-machine, backlog, proposed]
---

# ADR-0011 跨机金库取键:local scope 缺口与 import 面

> **状态口径**:`proposed`。结构性诊断已在 2026-12-10 战役中实测成立;「agent 工具面补 `vault_import`」是**拟议**,**未获 owner 裁定前不得当 accepted 引用**。
> **事实来源**:commander 2026-12-10 亲核实测(含命令与原文片段)。curator 本面无仓访问、未复跑;凡未复跑者在「实测 / 推断分栏」中标明来源。
> **本档已修订一次**:初版 §5.1 曾误记「单收件人=现役事实」,同日由 commander 亲核推翻并更正为**3 枚收件人 + 写冻结**;沿革见 §八(不抹去错读数,保留来源与教训)。

## 一、缺口(结构性)

**金库是每机一份 `local scope`,彼此不同步。** 今日实景:token 落在 **lan-win**(`ccoe secrets set`,local scope),而 eve 运行面在 **mac**,mac 侧金库缺这个键 ⇒ **跨机取一个键,存量工具里无解**。

既有工具 `vault_sync` 的**方向是单向的**:「**本机 SOPS 金库 → Vault KV 副本**」。`apply=false` 实测输出:

```
source=43 / drift: 4 create, 39 unchanged
```

该输出报的是**本机键往 KV 补**(43 个源键、4 个待 create、39 个已一致)**没有「远端机 → 本机 SOPS」的拉取面**。

> 交叉对拍:`source=43 / 4 create` 与 [[ccoe-agent/adr/adr-0005-keeper-subagent]] 「vault_sync 活体:43 键 diff 对拍(4 create 待同步:ssh_fleet/ssh_lan 四件)」**吻合** ⇒ 属既有已知漂移,不是本次战役新增。

## 二、权宜形(已落库;但今日被闸拦下)

`scripts/vault-import-stdin.ts`(commander 2026-12-10 新增):

- **输入形**:stdin **单行** → `saveVaultEntries` 写**本机 SOPS**
- **用法**:`<远端读取命令> | npx tsx scripts/vault-import-stdin.ts --key <keyname>`
- **回执形**:只回 `OK <key> <- NN chars`(**只长度,不见值**)
- **`--dry-run`**:只报长度、不写盘
- **拒收**:短于 4 字符 或 **含空白** → 拒收
- **安全性质**:零临时文件、零 argv 传值、零回显 —— #76 / #72 的**结构性**回避
- **今日活体(部分通)**:`--dry-run` 正常(`DRY pier_api_token <- 48 chars`);**真写被多接收者前置闸拒写**(见 §5.1 末条原文)⇒ 在本仓当前金库态下,**该脚本只能演练、不能落库**。这是闸在工作,不是脚本坏了。

## 三、拟议正道(backlog,待 owner 批)

agent 工具面缺一枚 **`vault_import`**:

| 项 | 拟议形 |
| --- | --- |
| 输入 | 远端机 + 键名(**不含值**) |
| 内部 | 远端解密 → **本机进程内** sops 重加密 → 写本机 SOPS |
| agent 回执 | `OK <key> <- NN chars`(chars 回执,**永不回值**) |
| 使用者 | **custodian** 自主调用,不再靠人手跑脚本 |
| 前置(三条,缺一不可) | ①远端须有读取面(age 身份或 KV,见 [[ccoe-agent/adr/adr-0004-vault-three-pillars]] 裁定 2/5);②进程内复用 sops-age、显式 secretKey;③**多 recipient 写入器先落地** —— 否则它和 `vault-import-stdin.ts` 一样会被闸全部拒写(见 §5.2 第 1 条) |

## 四、现状与「在役未生效」修复

- `vault_set` 的 `/usr/bin/env` 形态**已入库**,但**本 dev 实例不热载 `.ts`**,**需 dev 重启才活**。
- **重启前任何人不要再派 `vault_set` 弹浮层** —— owner 面前不会有窗口,派单只会空等超时。
- 依据:`case-ledger` 补记(#95 · 2026-12-10)`.ts` 冷载 / `.md` 热载;进程 12:44:52 起、commit b9f049a 12:46:37 落、此后三轮仍复现旧 argv。
- **另一条独立限制**:即使 dev 重启,`vault_set` **写库仍会被 §5.2 的闸拒**(写冻结与热载是两回事,不要互相归因)。

## 五、收件人面与写面:现役事实(实测)与后果

### 5.1 事实(commander 亲核,可复现)

| 项 | 读数 | 取数形 |
| --- | --- | --- |
| age recipients | **3 枚**(`age1ezhu3…` / `age1kxhhr…` / `age1wsgck…`,只记前缀) | `grep -o 'age1[a-z0-9]*' ~/.ccoe/vault.yaml \| sort -u \| wc -l` → **3** |
| 数据键 | **92** | `grep -c 'ENC\['` → **92**(与 `vault_status` 的 `dataKeys: 92` 一致) |
| 写入器 | **硬编码单 `--age`** | `agent/lib/vault-core.ts:287` |
| 前置闸 | 多接收者拒写:`countSopsAgeRecipients > 1` → 抛 `VaultMultiRecipientWriteBlocked` | `saveVaultEntries` 前置 |

⇒ **结论:3 枚收件人 × 单 `--age` 写入器 × >1 拒写闸 = mac 金库当前整体写冻结,任何键都写不进去**。这是 **fail-closed**:只拒绝、不落半截,**盘面零改动**。

- **不是本单引入的偏差**:三件各自都是**既有结构态**;2026-12-10 的跨机录入只是**第一次把这个冻结撞出来**。
- **活体证据(今日)**:`scripts/vault-import-stdin.ts` 先 `--dry-run` 得 `DRY pier_api_token <- 48 chars`;真写被闸拒,原文:「拒写:/Users/ray/.ccoe/vault.yaml 的 sops 元数据含 3 枚 age recipients,本写入形只有单个 --age;重写会把 3 枚塌回 1 枚且不报错(盘面未改)」。
- **关于 `dataKeys: 92`**:这个数是**读对的**;错的是**收件人集合**(`vault_status` 单行回显只报一枚)—— 两件事分开看,别因为一处错把整份读数推翻。

### 5.2 后果与修法(风险已落地为现状,不是未来形)

1. **风险已发生为「写不动」**:原先记的「扩接收者后才会折叠」**不成立** —— 库**已经**是 3 枚,单 `--age` 写链**今天**就能把 3 枚**静默塌成 1 枚**(另两枚失去解密权且不报错)。没发生过的唯一原因是**闸**。
   - **修法只有一条**:补**多 recipient 写入器**(读现有元数据、逐枚重加密),**闸保留**;不是放宽闸、也不是加白名单绕道。
2. **#118 对拍项收敛**:#118 记的「元数据 recipients = 3 + CLI 侧无多接收者写面」与今日实测**一致**;**不存在「2026-12-10 把 3 折叠成 1」的事**(闸拦住、盘面未改)。先前「单收件人=现役事实」是**错读数**,来源 = `vault_status` **单行回显只报一枚** ⇒ 已立判例 `vault/status_single_line_is_not_recipient_set`(见 §八)。
3. **写冻结的连带影响**:写入器补好前,任何「补键 / 轮换 / 导入」在 mac 侧**全部不可执行**。派单不得把「写不进去」当偶发;正确回执口径 = 「被闸拒 + 盘面零改动」,而不是「脚本坏了」。
4. **KV 副本会落后**:导入成功后若未跑 `vault_sync`,`apply=false` 的 `create` 计数 +1 是**预期**,不是新故障。
5. **值唯一落点**:链上任何一环出现临时文件,即退化为 #76 违规形;回执只许 chars。

## 六、边界

- 不碰**删除 / 轮换 / 隔离**(owner 红线先报后动,同 ADR-0005 边界)。
- 不把「跨机取键」做成「agent 面拿值」:ADR-0004 的**值永不过 agent 上下文**是架构级约束,本 ADR 不开口子。
- 本次只落文档,不改源码(仓内 `scripts/` 不动)。
- **不得以「先让导入跑通」为由删闸 / 放宽闸**(闸是承重件,判例 `vault/fail_closed_gate_is_load_bearing`)。

## 七、实测 / 推断分栏

| 项 | 归类 | 依据 |
| --- | --- | --- |
| 金库每机 local scope;token 在 lan-win 而 eve 面在 mac | **实测(转述 commander)** | 派单口述 + mac 侧缺键事实 |
| `vault_sync` 只有 SOPS→KV 单向、无远端→本机面 | **实测(转述 commander)** | `apply=false` 输出 `source=43 / drift: 4 create, 39 unchanged` |
| mac 金库 recipients = **3 枚** | **实测(commander 亲核)** | `grep -o … \| sort -u \| wc -l` → 3 |
| mac 金库数据键 = **92** | **实测(commander 亲核)** | `grep -c 'ENC\['` → 92;与 `dataKeys: 92` 一致 |
| 写入器硬编码单 `--age` | **实测(代码位)** | `agent/lib/vault-core.ts:287` |
| 多接收者被前置闸拒写 | **实测** | 真写回执原文(`VaultMultiRecipientWriteBlocked`) |
| **mac 金库整体写冻结**(任何键) | **结论(由上三行实测)** | fail-closed,盘面零改动 |
| 旧「单收件人」读数 = 错读数 | **实测(纠错)** | `vault_status` 单行回显只报一枚 ⇒ 判例 `vault/status_single_line_is_not_recipient_set` |
| 多 recipient 写入器**未建** | **事实(缺位)** | 仓内无该形;写冻结即其缺位证据 |
| 导入成功后 KV 侧 `create` 计数 +1 | **推断** | 由单向 sync 语义推出 |

## 八、修订

- **初版(2026-12-10,curator)**:§5.1 记为「mac 金库 = `recipient = age1wsgckl…` 单收件人、`dataKeys: 92`⇒ 单收件人写是现役事实」。
  - **错因**:直接采信了 `vault_status` 的**单行回显**(它只报一枚),未取**集合面**。
- **修订 1(2026-12-10,commander 亲核,当天)**:收件人实为 **3 枚**;因写入器单 `--age` + 多接收者拒写闸 ⇒ **整体写冻结**;「单收件人是现役事实」这句**作废**,风险从「未来形」改为「当下就写不动」。#118 对拍项收敛(两边一致,无折叠事件)。
  - 同批立两条判例:`vault/status_single_line_is_not_recipient_set` · `vault/fail_closed_gate_is_load_bearing`。

## 关联

[[ccoe-agent/adr/adr-0004-vault-three-pillars]] · [[ccoe-agent/adr/adr-0005-keeper-subagent]] · [[ccoe-agent/research/pier-vault-index]] · [[ccoe-agent/day-2026-12-10-r8-pier-api-closeout]](战役收官报告) · [[ai-ccoe/inventory/secrets]](键名登记补记) · [[ccoe-agent/devlog]] · `case-ledger` #118 / #126 / #127 / #128 / #129 / #130 / #131 / #132 / 补记(#95) · [[herdr-ccoe/decisions/decision-0032]]
