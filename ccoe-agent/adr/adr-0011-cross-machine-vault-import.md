---
name: adr-0011-cross-machine-vault-import
title: ADR-0011 跨机金库取键:每机 local scope 缺口与 import 面(proposed)
status: proposed
date: 2026-12-10
tags: [adr, ccoe-agent, vault, sops, cross-machine, backlog, proposed]
---

# ADR-0011 跨机金库取键:local scope 缺口与 import 面

> **状态口径**:`proposed`。结构性诊断两段已在 2026-12-10 战役中实测成立;「agent 工具面补 `vault_import`」是**拟议**,**未获 owner 裁定前不得当 accepted 引用**。
> **事实来源**:commander 2026-12-10 派单口述实测(含命令输出原文片段)。curator 本面**无仓访问、未复跑**;凡本面未复跑者在「实测 / 推断分栏」中标明来源(接 [[herdr-ccoe/reference/case-ledger]] #51 verified 标签须带客体)。

## 一、缺口(结构性)

**金库是每机一份 `local scope`,彼此不同步。** 今日实景:token 落在 **lan-win**(`ccoe secrets set`,local scope),而 eve 运行面在 **mac**,mac 侧金库缺这个键 ⇒ **跨机取一个键,存量工具里无解**。

既有工具 `vault_sync` 的**方向是单向的**:「**本机 SOPS 金库 → Vault KV 副本**」。`apply=false` 实测输出:

```
source=43 / drift: 4 create, 39 unchanged
```

该输出报的是**本机键往 KV 补**(43 个源键、4 个待 create、39 个已一致)**没有「远端机 → 本机 SOPS」的拉取面**。

> 交叉对拍:`source=43 / 4 create` 与 [[ccoe-agent/adr/adr-0005-keeper-subagent]] 「vault_sync 活体:43 键 diff 对拍(4 create 待同步:ssh_fleet/ssh_lan 四件)」**吻合** ⇒ 属既有已知漂移,不是本次战役新增;不要把同一现象记成两件事(接 #55 双源矛盾先判半途)。

## 二、权宜形(已落库,可复用)

`scripts/vault-import-stdin.ts`(commander 2026-12-10 新增):

- **输入形**:stdin **单行** → `saveVaultEntries` 写**本机 SOPS**
- **用法**:`<远端读取命令> | npx tsx scripts/vault-import-stdin.ts --key <keyname>`
- **回执形**:只回 `OK <key> <- NN chars`(**只长度,不见值**)
- **`--dry-run`**:只报长度、不写盘
- **拒收**:短于 4 字符 或 **含空白** → 拒收
- **安全性质**:零临时文件(不落 0600 中转件)、零 argv 传值(值不进 `ps` / 审计面)、零回显 —— 即 #76「临时文件也是落值处」与 #72「值不进输出面」的**结构性**回避,不是靠纪律

## 三、拟议正道(backlog,待 owner 批)

agent 工具面缺一枚 **`vault_import`**:

| 项 | 拟议形 |
| --- | --- |
| 输入 | 远端机 + 键名(**不含值、不含值外执行串**) |
| 内部 | 远端解密 → **本机进程内** sops 重加密 → 写本机 SOPS |
| agent 回执 | `OK <key> <- NN chars`(chars 回执,**永不回值**) |
| 使用者 | **custodian** 自主调用,不再靠人手跑脚本 |
| 前置 | ①远端须有读取面(age 身份或 KV,见 [[ccoe-agent/adr/adr-0004-vault-three-pillars]] 裁定 2/5);②进程内复用 sops-age、显式 secretKey(同 ADR-0004 落点 3);③收件人面:现役单收件人(见 §五 事实段),**扩接收者后**本写链才成为风险 |

## 四、现状与「在役未生效」修复

- `vault_set` 的 `/usr/bin/env` 形态**已入库**,但**本 dev 实例不热载 `.ts`**,**需 dev 重启才活**。
- **重启前任何人不要再派 `vault_set` 弹浮层** —— owner 面前不会有窗口,派单只会空等超时。
- 依据:`case-ledger` 补记(#95 · 2026-12-10)`.ts` 冷载 / `.md` 热载;进程 12:44:52 起、commit b9f049a 12:46:37 落、此后三轮仍复现旧 argv。

## 五、收件人面:现役事实(实测)与写链风险(潜在)—— 两件分开记

### 5.1 事实(先读这一节,别把风险误读成已发生的事故)

- **mac 金库 `vault_status` 实测**:`recipient = age1wsgckl…`、**单收件人**;**`dataKeys: 92`**。
- ⇒ **「单收件人写」是本仓现役事实,不是 2026-12-10 跨机录入引入的偏差。** 今天的 import 既没有改变收件人面,也没有「把收件人弄坏」。后来人不得把 5.2 的潜在风险写成「2026-12-10 弄坏了收件人面」。
- 与 #118 的对拍口径:#118 记的是「`~/.ccoe/vault.yaml` 元数据 recipients = 3 + CLI 侧无多接收者写面」的**另一时点读数**;本节是 mac 金库 `vault_status` 的**今日读数**。两个读数是否同一机、同一时刻,本面**无法确认**(无仓访问)⇒ 若同一库既 3 又 1,则**恰好是 #118 预言的现实化**(任何一次单 `--age` 写都会抛回单收件人),**归因不在本单**。此句为待对拍提示,不是结论。

### 5.2 风险(潜在 / 未来形,与 #118 同批)

1. **折叠风险是「未来形」而非「今日形」**:今天库里就是单收件人,所以 import 走单 `--age` 写链**不产生新偏差**;真正的风险是 —— **一旦用 `sops updatekeys` / rotate 把收件人扩到多枚,任何走单 `--age` 的写点(含 import / set)会把整库重加密回单收件人**,另几枚当场失去解密权。⇒ 必须与 #118「set 前加闸(元数据 recipients ≠ 1 时拒写整库)」**同批修**,而不是单独修 import。
2. **待验项(机读形)**:import 前记录元数据 recipients 计数 → import 后回读对拍;且须在「人为造一个多接收者态」的样本库里验一次(单收件人态下测不出折叠 —— 这正是 #82「负控须自证敏感」在写链上的形态:没有多接收者样本,绿不证明安全)。
3. **KV 副本会落后**:import 只写本机 SOPS、`vault_sync` 未跑 ⇒ 下一次 `apply=false` 的 `create` 计数 +1 是**预期**,不是新故障。
4. **值唯一落点**:import 链上任何一环出现临时文件,即退化为 #76 违规形;回执只许 chars。

## 六、边界

- 不碰**删除 / 轮换 / 隔离**(owner 红线先报后动,同 ADR-0005 边界)。
- 不把「跨机取键」做成「agent 面拿值」:**值永不过 agent 上下文**是 ADR-0004 的架构级约束,本 ADR 不开口子。
- 本次只落文档,不改源码(仓内 `scripts/` 不动)。

## 七、实测 / 推断分栏

| 项 | 归类 | 依据 |
| --- | --- | --- |
| 金库每机 local scope、彼此不同步;token 在 lan-win 而 eve 面在 mac | **实测(转述 commander)** | 派单口述 + mac 侧缺键事实 |
| `vault_sync` 只有 SOPS→KV 单向、无远端→本机面 | **实测(转述 commander)** | `apply=false` 输出 `source=43 / drift: 4 create, 39 unchanged` |
| `vault-import-stdin.ts` 的用法 / 回执形 / `--dry-run` / 拒收规则 | **实测(转述 commander)** | 脚本作者口径 + 用法原文 |
| mac 金库 `recipient = age1wsgckl…` 单收件人、`dataKeys: 92` | **实测(转述 commander)** | `vault_status` 输出 |
| 单收件人写路径是现役事实,本次 import 未引入偏差 | **结论(基于上两行实测)** | 同上 |
| KV 侧 `create` 计数会因 import +1 | **推断** | 由单向 sync 语义推出;本面未跑 `apply=false` |
| 「扩接收者后 import/set 会折叠回单收件人」 | **推断(条件性)** | 由 #118 的写链事实外推;**需先在多接收者样本库上验一次**,单收件人态下不可验 |

## 关联

[[ccoe-agent/adr/adr-0004-vault-three-pillars]] · [[ccoe-agent/adr/adr-0005-keeper-subagent]] · [[ccoe-agent/research/pier-vault-index]] · [[ai-ccoe/inventory/secrets]](键名登记补记) · [[ccoe-agent/devlog]] · `case-ledger` #118 / #126 / #127 / 补记(#95) · [[herdr-ccoe/decisions/decision-0032]]
