---
name: adr-index
title: ccoe-agent ADR 索引(ADR-0001..0013)
status: active
date: 2026-12-11
tags: [adr, index, ccoe-agent, accepted, proposed]
---

# ccoe-agent ADR 索引

> **真源**:本目录 `ccoe-agent/adr/`(vault 面);仓内同内容件在 `ccoe-agent/docs/adr/`。
> **纪律**:新增 ADR 时**本页补一行**;**不改历史行**(修订走该 ADR 自己的「修订/沿革」节)。
> **状态口径**:`accepted` = owner 已批,可直接引用;`proposed` = 拟议,不得当裁定引用;**`draft` = 稿本待 owner 审,过审前不定稿、不得据以开实现单**(2026-12-11 补)。
> **链接形**:文件列用裸 wikilink(不带 `\|` 别名)—— 表格内的别名形不会被图谱解析。

| # | 文件 | 标题 | 状态 | 日期 | 结论(一句) |
| --- | --- | --- | --- | --- | --- |
| 0001 | [[ccoe-agent/adr/adr-0001-builtin-tools-and-real-bash]] | 初始工具全用 eve 内置集成,零自定义声明;bash 走真机 | accepted | 2026-12-09 | —(见原文) |
| 0002 | [[ccoe-agent/adr/adr-0002-herdr-status-protocol]] | herdr-app 状态报送标准协议(OSC 7501 主 + hc label 辅) | accepted | 2026-12-09 | —(见原文) |
| 0003 | [[ccoe-agent/adr/adr-0003-file-bus-hook-messaging]] | 子 agent 消息传递 = 文件总线 + hook 通知 | accepted | 2026-12-09 | —(见原文) |
| 0004 | [[ccoe-agent/adr/adr-0004-vault-three-pillars]] | 金库架构三支柱:age + SOPS + Vault 结合 | accepted | 2026-12-10 | —(见原文) |
| 0005 | [[ccoe-agent/adr/adr-0005-keeper-subagent]] | 密钥管理者子 agent(keeper)+ `ccoe secrets` 代码抽离 | accepted | 2026-12-10 | —(见原文) |
| 0006 | [[ccoe-agent/adr/adr-0006-remote-subagent]] | 远程机直连操作员子 agent(remote)——ssh-mcp 先例 | accepted | 2026-12-10 | —(见原文) |
| 0007 | [[ccoe-agent/adr/adr-0007-team-personas]] | 团队人格化体系(专业运维术语人员定位) | accepted | 2026-12-10 | —(见原文) |
| 0008 | [[ccoe-agent/adr/adr-0008-curator-subagent]] | 档案管理员子 agent(curator)——context 网关 MCP 直连 | accepted | 2026-12-10 | —(见原文) |
| 0009 | [[ccoe-agent/adr/adr-0009-cloudops-aliyun]] | 阿里云子 agent(cloudops)——阿里面拆解集成 | accepted | 2026-12-10 | —(见原文) |
| 0010 | [[ccoe-agent/adr/adr-0010-selfmodify-constrained]] | 约束自修改工具(只许工具改 `agent/` 文件) | accepted | 2026-12-10 | —(见原文) |
| 0011 | [[ccoe-agent/adr/adr-0011-cross-machine-vault-import]] | 跨机金库取键:每机 local scope 缺口与 import 面 | **proposed** | 2026-12-10 | —(见原文) |
| 0012 | [[ccoe-agent/adr/adr-0012-openwrt-host-onboarding]] | OpenWrt / ImmortalWrt 主机纳管 = 3+1 混合形 | accepted | 2026-12-10 | **容器面 compose 自治**(Pier 不 deploy)、**注册面只读**、**九写面 403**、**日志通道暂不开** |
| 0013 | [[ccoe-agent/adr/adr-0013-orchestration-engine-mission-run-workflow]] | 编排引擎 `mission_run` workflow(拓扑波次机械编排 + `ctx.agent()` 派单)——设计注 | accepted | 2026-12-11 | **J-16 前提置顶**:dev 模式 workflow 零持久层 → 须先定性 deploy 生产形持久层有无(+持存/读写/回放三面),定论直接决定容错;owner 三问裁 ①同意 / ②略放宽(允许 if-then 分支式设计预案)/③立 J-17(号预留);闸 1 定性须**受控探针实测**→闸 2 试运行→闸 3 切默认 |

## 索引外口径

- **0011 是 proposed**:跨机 import 面仍是 backlog,未获 owner 裁定前不得当 accepted 引用。
- **0013 已 accepted(2026-12-11 过审)**:W19 前置件;§〇 = J-16 定性闸(置顶),§〇.3.1 = 分支式设计预案(owner 裁 ② 放宽),§〇.4.1 = 闸 1 探针验收锚(排 W19.1),§〇.5 = J-17 号预留。**accepted ≠ 可开实现单**:闸 1 未过不落实现、不切默认。J-16 索引行已在 [[ccoe-agent/judgements/README]] 补(正文真源仓内 `docs/judgements.md` L252)。
- **0012 的主档在仓内**:`ccoe-agent/docs/adr/openwrt-host-onboarding.md`(untracked);方案全文见仓内 `docs/research/openwrt-host-onboarding.md`,结论见 ADR-0012。
- 索引行只写「编号/标题/状态/一句结论」;**裁定细节、验收用例、边界一律回原文**,不在索引页复述。

## 关联

[[ccoe-agent/devlog]] · [[ccoe-agent/backlog-vault-gaps-2026-12-10]] · [[ccoe-agent/judgements/README]] · [[herdr-ccoe/decisions/README]](他域的同类索引,分工不同)
