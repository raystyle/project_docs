---
name: threat-fingerprints
title: threatman 指纹判据卡(知识层一行一指纹;逐轮证据回 patrol 页)
status: active
date: 2026-12-11
tags: [index, threat, fingerprint, p2, ccoe-agent]
---

# threatman 指纹判据卡

> **分工(防堆叠)**:`findings.jsonl` 台账 = **逐轮原始发现**(执行面,threatman 自持);本页 = **知识层指纹行** —— 一条指纹一行:一句话判据 + 误判边界 + 关联 + 状态。**本页不复述计数与时间序列**,那些回各轮 patrol 页。
> **加行纪律**:①新指纹才加行;②同指纹复现 = 只改该行 `状态` / `末见`,并回该轮 patrol 页补一段;③**判据变了才动判据列**,并标「补记」——不改历史事实。④加行同批把首见轮次写进「证据页」列,索引不得说谎。
> **零值纪律**:全页只出现**键名**与**路径**,不落任何凭据值、不落长度以外信息。

## 一、指纹行

| 指纹 | 级 | 一句话判据 | 误判边界 | 首见 | 末见 | 状态 | 证据页 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `coverage:telemetry-host-gap:glkvm` | P2 | 主机指标**上报数 < 登记数**时,先去旁证存活(`ssh` 只读 `uptime`/`load` 类),再判面 | 采集面缺口 / exporter 半死 / 主机真挂 —— **三者证据面不同**,缺台本身不证失联 | 2026-12-11(16:51–17:07 CST 轮) | 同 | **open**(sysops 只读核查中) | [[ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces]] |
| `coverage:cloud-audit-tail-stale` | P2 | 审计文件**`tail` 时间戳落后于巡检时刻** = 审计落地链滞后;**窗口零记录一律标注「采集沉寂,不等于干净窗」** | 零记录 ≠ 无事件、≠ 干净、≠ 链路健康;判链活着的锚是**新条目推进**,不是文件存在 | 2026-12-11(同上) | 同 | **open**(落地链健康核查中) | [[ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces]] |
| `ssh:cred-materialized-in-cmdline:registry-basic-auth` | P2 | 审计**命令串里出现凭据键名形**(经 `$(cat …)` 内联拼串) = 凭据已 materialize 到命令行面(`ps`/shell 历史/审计日志三面同时留痕) | 命中**不等于泄露到外部**(需外联/异常目标证据);凭据敏感度定**处置优先级**,不定**事故级别** | 2026-12-11(同上) | 同 | **open**(处置待 owner 批,未执行) | [[ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces]] |

## 二、可复用规则(从指纹里提出来的行为约束)

1. **命令行禁拼凭据**(2026-12-11 随本轮归档沉淀):禁 `$(cat <secret-file>)` 内联进 shell 串,**凭据只走 env 通道 / 文件通道**。理由:命令行面同时落到 `ps`、shell 历史、审计日志,**三面都不受产物清理逻辑管辖**。
   - 正形载体:[[ccoe-agent/adr/adr-0004-vault-three-pillars]] 第 5 条(`sops exec-env` = 使用面终裁)· 先例证据包:[[ccoe-agent/research/devops-precedent-benchmark-2026-12-11]] §2(SOPS exec-env 零明文注入 / Vault Agent `env_template`+`exec` / Docker secrets tmpfs)。
   - 同族判例:#72(值不进输出面)· #126(`hc run` 无 `--env`、argv 吃旗标)· 本域 [[ccoe-agent/devlog]] R8(`pier_api_token` 不进 argv / 日志 / 输出面)。
2. **空 ≠ 干净**(早在测面定调,本条指纹是它在审计面的复用):见 [[ccoe-agent/patrol-2026-12-10T0652Z-telemetry-introspect]] §3.1。

## 三、本页不做什么

1. **不记原始数据**:计数、`tail` 时间戳、日志片段永远回 threatman 台账。
2. **不立 J 号**:判断是否有同指纹判例的责任在本页的检索口径(三组关键词 + 四层范围:本域 `judgements/` → 本域全目录 → 他域 case-ledger → 逐档读);**新开 J 号须 commander 派单 + 回仓内 `ccoe-agent/docs/judgements.md` 正文面走号**,本页不臆造。
3. **不派单、不处置**:本页只记状态与待办流转,执行面归 sysops / custodian / operator。

## 关联

- 首轮证据页:[[ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces]]
- 口径母本:[[ccoe-agent/patrol-2026-12-10T0652Z-telemetry-introspect]] · 开发过程:[[ccoe-agent/devlog]]
- 同族台账:[[herdr-ccoe/tracking/tracking-fleet-drift]] · 同族判例账:[[herdr-ccoe/reference/case-ledger]]
