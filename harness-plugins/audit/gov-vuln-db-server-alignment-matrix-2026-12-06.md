# vuln-db-server 全量对齐矩阵(gov run #6,2026-12-06)

**status**: accepted
**commit 锚**: 83af8e0(evals.json 落地)/ d593788(SKILL 回炉)/ flow#6 全绿
**派单**: harness-plugins t7g 重新对齐目标 + 三约束(先全映射后动手 / 消融前对拍 / 插件增强需求回报不直改)

## 结论:五面零消融候选,全部"保留"或"已对齐"

### A 面 tools/ 七件

| 对象 | 裁定 | 理由 |
|---|---|---|
| system-lint.py | 保留(已对齐) | 13 项全仓业务门(13/13 裁定表已另档);与 harness-call lint 五门互补分工(repo-gates.md 声明,doc_gates_echo 纳管) |
| adr_cli/adr_import | 保留 | ADR 库真源(ADR-014);插件无库管理语义 |
| grant_exec/grant_smoke | 保留 | 私钥边界仓部署纪律(密钥面不入 README 清单属正确隐式约定) |
| seed_import+pyproject | 保留 | ADR-012 仓管道;dev:uv-tool 是用法知识非部署锚 |

### B 面 skills 三件(全部保留+evals.json 对齐)

- **model-evolution**:保留——双语言对拍/签名链十一步插件无对应语义;eval 判决曾 case2 fail,回炉补步骤 0(改事务前置查 invariants)+步骤 10(文档再生成)后 2/2 pass
- **verify**:保留——绑定仓命令面(pytest/cargo/integrity 双验),与 evo:verify agent 防假证据语义重叠约三成但产出物不同,消融成本>收益(裁定)
- **self-reflection**:保留——三源分析+修正模式战史表是仓资产;eval 判决曾 case2 fail(触发缺口:"沉淀一下"不命中),description 补触发语+transcript 源后 2/2 pass

### C/D/E 面

- rules 九域+evo.json:已对齐(声明式;lint.relations 六门;adr_governance retired 防回潮)
- settings.local.json:已对齐(3 条权限面,无 hooks)
- README/runbook 命令面:已对齐(三命令分工,doc_gates_echo 强制)

## rs 脚本面:不迁(判据已立)

13 项输入形态(regex/sqlite/pydantic 反射/ast/yaml)无一需要 codegraph 符号原语;pydantic 反射(#3)在 rs 中不可实现。未来判据:需调用链影响分析的检查才进 .claude/scripts/*.rs(本轮 probe.rs 脚手架已验 script new 可用)。

## eval 体系:从"有"到"跑过门过"

- 首轮 3 judge(3×3=9 case):verify 3/3 pass;model-evolution 1 fail(SKILL 缺步骤);self-reflection 1 fail(触发缺口)
- 修 SKILL 正文(非改考题)后复跑:7/7 全 pass(两 skill 复跑 2+2,verify 首轮 3 沿用)
- 判例:eval fail 修 skill 不修 evals.json(改考题=作弊);触发缺口属 skill description 面

## 约束执行单

①13 项先全映射再动手 ✓(round3-verdict 先归档,本轮复核引用);②消融前对拍:本轮零消融,判例已固化记忆;③插件增强需求:本轮零跨仓改动,rs 原语无缺口(不需要)
