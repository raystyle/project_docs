# 过程记录归档:vuln-db-server docs/ 迁 vault(gov 第四轮,2026-12-06)

**status**: accepted
**来源**: D:\repos\vuln-db-server docs/ 五件过程记录迁出(判据:过程记录=journal/war-story,真源进 vault 不进仓 docs/;正式文档=事实源手写;派生文档=工具产出)

## 迁移清单

| 仓内原路径 | 身份 | vault 归档位 |
|---|---|---|
| docs/self-reflection-3.md | 会话自省日志(第 3 轮,2026-12-01) | vuln-db-server/journal/self-reflection-3.md |
| docs/model-review.md | 模型对照评审(第一轮,结论已吸收 standards.md) | vuln-db-server/journal/model-review.md |
| docs/model-review-2.md | 模型完备性复查(第二轮+三批落地设计) | vuln-db-server/journal/model-review-2.md |
| docs/adr.md | ADR 库化前死拷贝(ADR-014 判例:真源 data/adr.db) | vuln-db-server/journal/adr-legacy-snapshot.md |
| docs/archive/dag-refactor-plan.md | DAG 重构规划(已执行完毕) | vuln-db-server/journal/dag-refactor-plan.md |

**保留在 docs/ 的判定**:bench-python-vs-rust.md(ADR-019 判例:正式基准报告非过程日志);model-review(-2).md 的结论性内容已吸收进 docs/standards.md 与 invariants.md(I8/I9),迁移后活文档零信息损失。

## 活引用改写清单(仓内)

- .claude/rules/docs-sync.md:历史快照豁免行改指 vault 归档
- .claude/skills/self-reflection/SKILL.md:对照报告源改指 vault
- .claude/skills/claude-dev/SKILL.md:决策记录步骤改指 adr_cli add(ADR-014 判例)
- src 侧零活引用(docstring 均为迁移史记录,非活链接)

## 代码边界判定(fork 扫描)

全代码面零迁移级违例;唯一 polish 项 mcp.rs 头架构定位块与 docs/mcp.md 同源双写→代码侧缩为一行引用(已执行,docs/mcp.md 为真源)。

## 边界规则落地

- 新 rule:.claude/rules/doc-boundaries.md(文档三身份 + 代码边界 + 真源判据)
- evo.json:docs-sync 相关边不变;迁移件从 term_rules include 移除(如在内)
