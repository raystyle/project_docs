---
name: backlog-vault-gaps-2026-12-10
title: 立单:金库两缺口(新 Vault 快照备份 / 旧 SOPS 多 recipient 写入器)+ ali-bj 遗留事实
status: open
date: 2026-12-10
tags: [backlog, ccoe-agent, vault, sops, snapshot, raft, ali-bj]
---

# 立单:金库两缺口 + ali-bj 遗留事实(2026-12-10)

> **本页是待办单,不是结论**;两条缺口均**未修**。
> **执行边界**:归档 / 备份 / 远端机动作**不由 curator 执行**(不碰远端机、不动密钥);本页只负责「立单 + 事实行 + 判据」,动作另派。
> **零值纪律**:只键名 / 路径 / 大小,不落任何密钥值。

## 一、两个缺口必须分开看(别混)

| | **A. 新 Vault 快照备份缺口** | **B. 旧 SOPS 多 recipient 写入器缺口** |
| --- | --- | --- |
| 对象 | **新 Vault**(lan-linux,raft **单节点**) | **旧 SOPS 金库**(`~/.ccoe/vault.yaml`,mac 侧) |
| 缺什么 | `vault operator raft snapshot` 的**周期备份 + 出机存放** | **多 recipient 写入器**(现写入器硬编码单 `--age`) |
| 失败后果 | 单节点 + 无快照 = 灾备点为零;Vault 坏了就只剩中心 keys.txt 本地兜底 | 任何写入被前置闸拒 ⇒ **整体写冻结**(fail-closed) |
| 现状 | 尚未起栈 / 尚未定备份周期 | 已知,见 [[ccoe-agent/adr/adr-0011-cross-machine-vault-import]] §5 |
| 关系 | **无因果关系** | **无因果关系** |

> **为何单独立单**:两者机器、存储层、失败模式全不同;写在一起最容易被后人当成一个「金库问题」拍脑袋合修 —— **合修必然修错对象**。

### A. 新 Vault(raft 单节点)快照备份

- [ ] 定备份周期(单节点无 HA ⇒ 频率由可接受丢失窗口倒推,owner 定)
- [ ] `vault operator raft snapshot save` 的**值零回显**执行形(不走 argv、不落明文日志)
- [ ] **出机存放**(异机 / 对象存储;具体落点待 owner 定)
- [ ] 至少一次 **restore 演练**(无演练的快照不算备份 —— #82 同族:不能自证可用的备份不构成灾备)

### B. 旧 SOPS 多 recipient 写入器

- [ ] 写入器支持读现有元数据、逐枚重加密(`agent/lib/vault-core.ts:287` 现为单 `--age`)
- [ ] **闸保留**(不得为让写入跑通而删闸 / 放宽闸 —— 判例 #129)
- [ ] 验收含**多接收者样本库**上的对拍(单收件人态下测不出折叠)
- [ ] 完成后才能解 mac 侧写冻结(进而解 `pier_api_token` 的 mac 补录,见 [[ccoe-agent/research/pier-vault-index]] §3.2)

## 二、ali-bj 遗留事实行(不是「清理」)

- **该机非绿地**:ali-bj 上有**前次 vault 部署遗留**,共 **15 卷**。
- 已知卷:`vault_vault-logs` 含 **49 MB `audit.log`,截至 2026-09-03**;该卷**创建于 2026-07-29**。
- **owner 裁定:归档不删** —— tar 到 `/opt/pier/data/backups/` 或对象存储。
- **动作另派 sysops**;curator 不执行、不碰远端机。
- 措辞纪律:本行写的是**遗留 + 归档**,**不得写成「清理」**(清理含删除语义)。若将来要删,需另开单并先取证。

## 三、状态与验收

- [ ] A 单完成判据:周期在跑 + 出机副本存在 + 一次 restore 演练通过
- [ ] B 单完成判据:多接收者样本库上 import / set 后 recipients 计数不变 + 闸仍在位
- [ ] ali-bj:15 卷清单逐个点名 + 归档包存 `/opt/pier/data/backups/`(或对象存储)+ **原卷未动**

## 四、交叉引用

- 结构档与写冻结:[[ccoe-agent/adr/adr-0011-cross-machine-vault-import]](§5 事实/后果、§5.2 backlog)
- 环境事实与索引:[[ccoe-agent/research/pier-vault-index]]
- 判例:[[herdr-ccoe/reference/case-ledger]] #129(fail-closed 闸)· #118(单 `--age` 写点)· #133(发布端口绑 tailnet IP)· #134(ufw 生效态)
- 三支柱与灾备兜底:[[ccoe-agent/adr/adr-0004-vault-three-pillars]](中心 keys.txt 本地)
- 战役背景:[[ccoe-agent/day-2026-12-10-r8-pier-api-closeout]]
