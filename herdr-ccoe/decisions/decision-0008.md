---
adr: ADR-0008 → [[decision-0008]]
title: 文档与规则清理:历史使命文档删除、skill 去重、渐进加载重构
status: accepted
date: 2026-12-03
tags: [decision, adr]
---

# 文档与规则清理:历史使命文档删除、skill 去重、渐进加载重构

(原 harness-call adr.db;2026-12-04 迁入 vault,内容零改动)

状态: accepted
日期: 2026-12-03
关联: relates ADR-0009 → [[decision-0009]]

## 背景

2026-12-02/03 消融役后仓里残留三类冗余:①已消融 tools/ 的死引用挂在 `.claude/README.md`;②本地 skill/rules 与 harness-plugins 插件面双源维护(herdr-hc vs 插件 herdr-core/herdr-app/herdr-ops 约 90% 重叠);③完成使命的历史文档(prim-verb-fate 重构原料、PLAN 已收官、v1 视觉规格)无消费者占 docs/ 位置;④rules/herdr-app-ops.md 混装云主机救援判例(与面板纪律无关)。用户令:清理所有文档和 rule、删除冗余无用内容、拆解 rules 与渐进加载文档、清理冲突重复的 skill 和工具、删除死代码与冗余文件、skill 里全是噪音和历史轨迹。

## 决策

1. **历史使命文档删除**(git 历史即归档,不留"已删除"标记——docs-governance 先例"条目失效时删除,不留已废弃标记"):
   - `docs/product/prim-verb-fate.md`(217 行,ADR-0003 → [[decision-0003]] 重构原料已履行,prim 已独立出仓)
   - `docs/planning/PLAN-ai-ccoe-migration.md`(批0-7 收官;活挂账 5 条收编进 REQ-ai-ccoe-integration 遗留节)
   - `docs/product/assets-panel-design.md`(v1 homelab 参照视格,已被 v2 卡片网格形态取代)
2. **skill 去重与渐进加载**:
   - 删 `.claude/skills/herdr-hc/`(独特内容已在 rules/REVIEW.md,重叠面让位插件 herdr:herdr-core/herdr-app/herdr-ops)
   - `docs/product/gpui-mod-guide.md` → `.claude/skills/herdr-mod/references/engine.md`(孤岛文档变按需加载深度参考)
   - rules/herdr-app-ops.md 的云主机救援判例(tc-bj 战役)→ net-ops references/cases.md(域归位);QuickJS 语法节压成指针指向 herdr-mod skill
   - herdr_mods/README.md 与 VIEWS-GUIDE.md 去重:README 只管套件清单,面板表现状化(旧 ccoe-assets/fleet 等七 mod 不存在,实有 8 个界面 mod),铁律单源在 VIEWS-GUIDE
3. **死引用四修**:`.claude/README.md` 的 tools/system-lint、tools/archive-sessions、tools/intent-trace、tools/system-graph 全改指 harness-call 等价命令;"三 hook"表述修正为仓内零 hook;graph 13 边改 6 边实数。
4. **sensitive-data-policy 收敛常驻基线**:迁移期专属(排除清单/脱敏表指向已不存在的 plugins/prim 路径)删除,保留总则 + 扫描方法。
5. **ADR 检索面**:`harness-call adr`(SQLite,.adrs/adr.db,gitignore)与 md 正本并存;md 管叙事,db 管命令面检索(list/search/status/link/export)。

## 后果

- 正:单源原则全面落地(每条纪律只有一处维护);skill 正文 245→~200 行且零轨迹;docs/ 减三文件;`.claude/` 与 docs/ 的全部断链清零(git 历史兜底可溯)
- 正:ADR 从纯 md 升为 md+SQLite 双面,`harness-call adr list/search` 可用
- 负:prim-verb-fate 重建需 git 历史翻查;ADR db 的 status 列灌库时长文溢出(0003/0004/0005 历史遗留,后续 new 走标准形不再发生)
- 验证锚(下轮 refine 对照):`harness-call lint` 六面绿、graph STALE 归零、markdownlint 26 文件零 issue、全仓 grep 无指向已删文件/已删 skill 的活引用
