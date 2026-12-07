---
adr: true
title: skill-review-skill-two-defect-focal-review
status: accepted
date: 2026-12-07
tags: [skill, review, overfitting, noise-trail, evo]
---

# SKILL 病灶审查做成 skill:两类慢性病为审查焦点

## 背景

用户连续两次会话内纠正 async skill(async 0.14.1→0.14.2:hc 使用域过拟合 + 点火默认后台),提出把"SKILL 的 review 流程"做成技能,主查**过拟合**(单次会话裁定写死成永久规则)与**无用噪音历史轨迹**(工位名/票据号/版本号/死引用烂在正文)。

## 决策

新建 `plugins/evo/skills/skill-review/`(evo 0.5.8),审查焦点 = 两病 + 两个健康面(触发面/自重),判据全机械可复核:

- **过拟合三判据**:时间(三个月后上下文还在吗)/ 替换(错了能从正文本身发现吗)/ 单例(单事件归纳却影响行为选择)
- **噪音锚清单**:工位名(t7x 类)/ 票据号(run 号、issue 号)/ 版本日期 / 死引用(Glob 当场验)/ 计数锚
- **finding 四件套**:定位 + 逐字原文 + 病(引判据)+ 改(具体重写)——不引原文的 finding 无效
- **修法次序**:属性化 > 判例外移 > 删除
- **审改一体 + 自反铁律**:skill-review 自己先过 90 行/一遍读自重面

## 备选方案

- **Nosmoht/review-claude-config 形**(7 维加权判分 + 多视角 Agent 分派 + 确定性 merge 脚本 + 收敛检查):否决——609 行 SKILL 自身就是过重病灶,审查形追程序确定性把 skill 写成引擎;取其 finding 四件套与 evidence-citation 谓词。
- **纯 lint 硬门**(term_rules/relations 扩):部分吸收——噪音锚里可正则化的(工位名 t7x)可后续进 term_rules,但过拟合三判据需要语义判断,lint 判不了;先 skill 面后门面。
- **人工 review 惯例**:否决——不可复用,判据不可机械复核。

## 后果

**positives**:两病有程序化判据;单会话反复修补(最强过拟合信号)有了例行审查入口;28 skill 全量首审已在跑(fork ×5 并发分批,finding 四件套直接可落改)。

**negatives**:语义判据仍需 agent 执行(LLM 判断,非纯机械)——判据写法把主观性压到"引判据条目 + 引原文"的二元可对拍;噪音锚中死引用的 Glob 验证只覆盖仓内路径,仓外引用(vault/arXiv)不验。

**关联**:[[runbook-herdr-mcp-rematerialize]](判例沉淀归位的正例:出处住 vault 不住 SKILL);[[subagent-dynamic-workflow-precedents]](adk-python checklist 先例)。