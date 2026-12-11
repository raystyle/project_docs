---
name: case-ssh-audit-face-stall-probe-unwired
title: 判例卡·审计链活性探针必须走带审计的通道(threatman 薄壳 ssh_exec 误报 P1)
status: active
date: 2026-12-11
tags: [judgement, threat, false-positive, audit, probe, ssh, ccoe-agent]
---

# 判例卡·审计链活性探针必须走带审计的通道(threatman 薄壳 `ssh_exec` 误报 P1)

> **一句话判据**:判「审计写入面死(盲窗)」之前,先问**探针工具自己写不写账** —— 拿不接 `appendAudit` 的薄壳执行工具当探针,「调用成功但台账零增量」是**预期行为**,不是断链证据。
> **编号**:卡号指纹形 `audit:ssh-audit-probe-unwired:face-stall`(threatman 台账侧键形 `ssh-audit-face-stall-2026-12-11T1529Z`);**J 号未占** —— J 号真源在仓内 `ccoe-agent/docs/judgements.md`,本面不臆造([[ccoe-agent/judgements/README]] 维护口径 6 / 7);可复用规则序号 = **规则 16**(已落 [[ccoe-agent/threat-fingerprints]] §四)。
> **窗**:2026-12-11 23:38–23:56 CST / `15:38Z`–`15:56Z`(15 分钟巡检轮)

## 一、事实链

1. **误报提出**:threatman 15 分钟轮报 **P1「本地 SSH 审计面采集停滞(盲窗)」**。核心自证 = 执行 `ssh_exec lan-linux uptime` **成功**、但该命令**未入** ssh-audit JSONL 台账 ⇒ 推定为「执行面活、审计写入面死」。
2. **复核否决**(commander):threatman 自持的 `agent/subagents/threatman/tools/ssh_exec.ts` 是**薄壳工具**(`execFile` 一次一调),**设计上就不接 `appendAudit` 审计写入**;审计写入只发生在 sysops 的 `ssh_read_command` / `ssh_change_with_confirm` 面。⇒ 「自己的薄壳调用成功但不入账」是**预期行为**,不构成断链证据。
3. **空窗取证**:会话日志(`.eve/logs` 当日 dev log)证该窗内**无任何** sysops ssh 工具调用(窗内最后一次为对 `192.168.88.7` 的 `EHOSTDOWN` 失败)⇒ 窗口内是**真·空窗**,不是「有调用未落账」的盲窗。
4. **活体验证闭环**:commander 派 sysops 走**正规通道**执行 `uptime`(read-only,`exit 0`),命令**同秒**落入 audit JSONL(台账尾条即该条,增量 +1)⇒ **采集链完好**,P1 撤回。

## 二、裁定

**P1 不成立(误报),采集链完好,零处置。** 误报根因 = **探针错位**:用「不写审计的薄壳执行工具」去测「审计写入面是否活」。

- 「执行面活」只证**执行面**(`ssh_exec` 路径),不证**审计面**;两面禁互相推定(同族规则 8「断言必须带时点 + 面」)。
- 「台账零增量」在此探针下**不含**写入器状态信息:该工具的**规范行为**就是不写账,零增量是 100% 预期。

## 三、落地(判据规则,供 threatman 后续轮次 + commander 复核直接引用)

- **R1 探针必须走在受测面上**:验证「审计采集链是否活着」时,探针必须走**带审计写入的通道**(sysops 通道),或先确认**探针工具本身接了 `appendAudit`**。用不写审计的薄壳工具做探针,「成功但不入账」**不得**推定为断链。
- **R2 零增量先排空窗,再判写入器死**:「零增量」两形证据面不同 —— ①**空窗**(窗内没有调用)②**盲窗**(有调用但未落账)。区分手段 = 查该窗**会话日志有无 sysops ssh 工具调用记录**;只有坐实「有调用、未落账」才可指向写入器死。
- **R3 活体回填是终裁手段**:判「采集链死」的收口判据是**正规通道一次真实调用 + 同秒落账**(read-only 动作即可),不是再跑一次探针。本次即以此闭环(尾条对时,增量 +1)。
- **R4 已知项勿重复升报**:`lan-ubuntu`(`192.168.88.7`)`EHOSTDOWN` 主机暗停**已有台账记录**(`host-coverage-gap:lan-ubuntu-dark` P1,threatman `state.json` `2026-12-11T10:15Z`;本卡指纹卡面别名行 `host:lan-ubuntu:telemetry-stop-1d`)⇒ 该机不可达**不构成**新发现,勿借本窗复报。

## 四、验收

1. **本窗判定**:`ssh_exec` 调用成功 + 台账零增量 **不采信**为断链证据(复核面已否决,误报撤回)。
2. **采集链状态**:**完好**。sysops 正规通道 `uptime`(read-only,`exit 0`)同秒落账 audit JSONL,尾条对时一致。
3. **证据留存**:该指纹以 `ssh-audit-face-stall-2026-12-11T1529Z` **已入 threatman `findings.jsonl` 台账**(24h 同指纹自动去重,后续轮次不会重复报);本卡是**复核面与后续轮次的判据依据**,不复记账。
4. **判据落位**:指纹行 + 规则 16 已入 [[ccoe-agent/threat-fingerprints]] §四。

## 五、边界(易犯的邻接错误)

1. **与 `cov:ssh-audit-quiet:window`(规则 10)的关系**:那条管「**窗内 0 条**先分安静 / 采集停写 / 面未接」;**本条错在更前面** —— 探针**根本没接在受测面上**,连「面」都没验到。两条串联用:先验探针接线(R1),再分安静与缺面(规则 10)。
2. **「薄壳执行成功」的证明力上限**:只证该机 `sshd` 可达 + 凭据可用 + 命令退出码为 0;**不证**审计写入、不证审计面覆盖、不证该动作被任何消费面记录。
3. **空窗 ≠ 干净 ≠ 断链**:空窗只证「本窗没发生此类动作」;要判「覆盖缺口」仍须按规则 10 取采集器末样本对时 + 全日基线。
4. **不代运维取证**:`ssh_exec` / `ssh_read_command` 的执行与落账验证属 sysops 执行面;本卡只落**结论与判据**,不搬命令输出、不代报台账计数(计数真源 = threatman `findings.jsonl` / `runs.jsonl`)。
5. **零值纪律**:本卡只出现**键名 / 路径 / 资产标识**(主机名、LAN 地址、工具名),不落任何凭据值。

## 关联

- 指纹卡面(本卡行的挂载处):[[ccoe-agent/threat-fingerprints]] §四 · 同族行 `cov:ssh-audit-quiet:window` · 已知项行 `host:lan-ubuntu:telemetry-stop-1d`
- 判例索引(非 J 号不进表,只作同族指针):[[ccoe-agent/judgements/README]]
- 探针设计同族判例(他域,只读指针):[[herdr-ccoe/reference/case-ledger]]「**探针锚点须必然存在**」族(#112 `http/401_not_handler_proof` 同级) —— 同款错法:**拿一张不承载被测语义的面当探针**。
- 口径母本:[[ccoe-agent/patrol-2026-12-11T1206Z-threatman-threat-sweep]](`cov:ssh-audit-quiet:window` 首次立卡轮)
- 开发记录:[[ccoe-agent/devlog]](巡检修复沉淀段)
