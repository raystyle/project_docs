---
adr: ADR-0009 → [[decision-0009]]
title: docs 三分离退役:ADR 入 SQLite、REQ 并 skill、product 并 rule/skill
status: accepted
date: 2026-12-03
tags: [decision, adr]
---

# docs 三分离退役:ADR 入 SQLite、REQ 并 skill、product 并 rule/skill

(原 harness-call adr.db;2026-12-04 迁入 vault,内容零改动)

状态: accepted
日期: 2026-12-03
关联: relates ADR-0008 → [[decision-0008]]

## 背景

docs/ 三分离(requirements/planning/product + decisions)是 2026-11-13 迁移期立的形;2026-12-03 用户裁定全面退役:AHR 类叙事性 md 文档对 agent 的可发现性为零(无渐进加载机制,agent 不会主动读),历史使命文档堆积(PLAN 收官、重构原料、v1 规格),与 rule/skill 的单源原则冲突。

## 决策

1. **ADR 全量入 SQLite**(`harness-call adr`,.adrs/adr.db 进 git):单源,命令面(list/search/show/status/link/export)取代 md 正本 + README 索引人工对账;md docs/decisions/ 目录删除。
2. **REQ/PLAN 按消费者拆解**:
   - 纪律性内容 → rules/(herdr-app-ops.md)
   - 过程性知识 → skills/(herdr-mod references/engine.md、net-ops references/cases.md)
   - 决策叙事 → ADR db
   - 历史使命文档删除(prim-verb-fate / PLAN-ai-ccoe-migration / assets-panel-design 已于 ADR-0008 → [[decision-0008]] 役删除)
3. **docs/product 三文件**:sensitive-data-policy 的扫描方法 → 新 rule sensitive-scan.md;dev-system-notes(自省落盘)移 `.claude/memory/dev-system-notes.md`(evo/reflect skill 的落盘契约,非叙事)。
4. **ADR-0009 → [[decision-0009]] 编号改为 ADR-0008 → [[decision-0008]]-0009 合并视角**:ADR-0008 → [[decision-0008]] = 文档与规则清理,ADR-0009 → [[decision-0009]] = 本 ADR(docs 退役终态)。
5. **孤岛与冗余清理**:.lycheeignore、.adrs/flows.db、ccoe_cli/scripts/statusline.py(零消费)删除;.markdownlint.yml 保留(pre-commit 门禁在用);catalog/codex-models.json 保留(3 个活调用点);**.reference/cases 片段归档整体退役**(14 case / 408 文件 / 8.4M,结论已消化进 ADR/rules/skills;先例研究 agent 转纯检索+结论输出,整仓快照模式保留);CLAUDE.md 全重写(69→26 行,.reference 索引表归位 .reference/README.md)。

## 备选方案

- 保留 docs/ 三分离只做增量清理——否决:三分离的检索面(agent 主动读)从未成立,文件只增不减。
- ADR md + db 双源——否决:双源编号撞车已实证(0006 两义),SQLite 事务单源 + export 出 md 才是正形。

## 后果

正:文档总量 ~40 文件 → 精简到 rule/skill/ADR db 三面,全部有渐进加载消费者(rules 常驻、skill 按需、adr 按号读);编号不再撞车。
负:人读 ADR 需 `harness-call adr show` 或 export(git 历史仍可翻 md 原文);ADR lint 面(adr_structure relations)需从 .claude/evo.json 撤下(md 目录已不存在)。
验证锚:下次 refine 对照——evo lint 全绿无 adr_structure 面、全仓 grep 无 docs/decisions|docs/product|docs/requirements 活引用。

## 追记(2026-12-03 深夜裁定)

本地子 agent 全退役(与插件 skill 冲突):reviewer 让位 code-review / evo:refine skill(规则并入 rules/review-rules.md,REVIEW.md 删除);precedent-researcher 让位 context:gh-research skill(整仓快照按点名)。`.claude/agents/` 目录清空。

