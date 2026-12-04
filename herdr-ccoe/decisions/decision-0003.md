---
adr: ADR-0003 → [[decision-0003]]
title: prim 原语层放开重构(消费方可断,按优化空间重塑)
status: accepted
date: 2026-11-13
tags: [decision, adr]
---

# prim 原语层放开重构(消费方可断,按优化空间重塑)

(原 harness-call adr.db;2026-12-04 迁入 vault,内容零改动)

状态: accepted
日期: 2026-11-13
关联: relates ADR-0004 → [[decision-0004]]

## 史注

本 ADR 初稿曾裁定"永久 porcelain 冻结 + 单一 seam"(以 evo skills 消费方稳定为前提)。**用户裁定推翻该前提:消费方可以断,要的就是优化空间**——初稿方案作废,本稿按放开重构重立。

## 背景

批5a/5b 已迁 prim 十一入口(Python 包,CONTRACT.md 为 ai-ccoe 时代的契约)。消费方 evo skills 全在自有生态(project-evo),可随重构同步重写。hc 核心(32 OpenRPC 方法)已在位:terminal.run 父子树/send/wait/read/keys、machine.*、file.*、doc.*、events.subscribe。问题是:**去掉接口冻结约束后,原语层的最优形态是什么**。

## 决策

1. **放开重构**:原语层按优化空间重塑,不承诺旧接口兼容;evo skills 随新面重写。
2. **重构判据(三问每动词)**:hc 原生覆盖了吗(→ 退役或直通)?prim 独有语义还成立吗(门控/拒投/四态信封/CTA/streams/tasks/shares 的领域语义——→ 保留)?动词/入口组织还有更优形态吗(→ 重塑)。
3. **形态选项开放评估**:Python 瘦身独立包 / TS 化溶进 ccoe 命令树 / 混合(TS 收编 hc 覆盖面,Python 留独有域)——由动词级命运表(见后果)定夺。
4. **保留的纪律**(与初稿一致的存活项):门控/审计/CTA/四态是 prim 自有语义,不因换引擎丢弃;`--json` 信封纪律与"程序化消费走命令面不走 import"保持;动词退役在 help/CTA 可见(kubectl 废弃可见化)。
5. **验收基线变更**:金样不再是"不可 rebaseline 的冻结面",而是重构的**回归参照**——重构后按新契约再生金样,旧金样归档为迁移证据。

## 后果

- 批5c 从"引擎置换"升格为"**原语层重构**":动词级命运表(退役/直通/保留/重塑)→ 新契约(CONTRACT v2)→ 实现 → evo skills 重写 → 新金样。
- 短期成本:evo skills 全部断,需一次性重写对齐(project-evo 侧工程)。
- 长期收益:无冗余双轨(hc 已有的不养第二份)、单一最优形态、skills 可能大幅简化(薄包装 verbs 的 skill 可消失)。
- 风险:重构期新旧并存窗口要短;命运表裁定要有证据(hc 方法实测),不拍脑袋。
