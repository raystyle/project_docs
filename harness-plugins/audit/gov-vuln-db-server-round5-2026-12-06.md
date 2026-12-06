# vuln-db-server gov 第五轮:spec-ignite + lint-completeness(十步样板收官,2026-12-06)

**status**: accepted
**派单**: harness-plugins t7g(按新十步 ⑧⑩ 执行)
**工具链**: harness-call-codegraph 0.1.1 本轮新装(cargo install 自 D:/repos/harness-plugins;index 1254 文件/16896 defs/81769 calls;cache .claude/codegraph.json)

## ⑧ spec-ignite(符号簇 × 九域覆盖)

一方符号簇 24 个(codegraph map,滤 .venv/dist)。对照 .claude/rules/ 九域 paths:

**缺口 3 簇 → 新增第十域 deploy-ops.md**:

| 缺口簇 | 原覆盖 | 判定 |
|---|---|---|
| docker-compose*.yml + docker/ + .env.example | 零(ADR-013 纪律无 rule 承载) | 补 |
| .github/ci.yml | 零 | 补(同域:CI 门对齐纪律) |
| airflow/README.md + Cargo.toml/lock | 零(部署编排面文档) | 补(同域) |

其余 21 簇全被九域 paths 盖(tests/src/vuln_db→py-service+model-parity;store→store-parity;cli/domain→model-parity;airflow dags+sources+bronze→sources-dag;sdk→sdk-parity;frontend→frontend-ui;app/src→api-surface;tools→repo-gates;docs→docs-sync)。

**graph code refs 抽验**:sync_derived 双语言同构符号(defs 命中 derive.rs#207 + derive.py#L171,19 refs 跨文件)——符号级检索面实弹可用。

## ⑩ lint-completeness(双向)

**项目侧三验**:
1. 造红验证 4 门(每门红一次→恢复绿):
   - system-lint docker 门:去 compose 顶层 name → ✗ 1 findings ✓
   - term_rules 正名门:standards.md 注入 rule_id → 带行号红 ✓
   - docs-ref 门:README 引 ghost 文件 → ✗ 1 findings ✓
   - markdown_links 门:README 追加 ghost 链接 → 不可解析红 ✓
2. 门覆盖面:13 项 system-lint + lint 五面,对照 spec 缺口(零覆盖簇 3→0)
3. recipe 一键复跑:`uv run python tools/system-lint.py && harness-call lint && harness-call graph health` 落 runbook 体系一致性节

**evo 侧核**:lint 五面本仓全绿 ✓;relations 六门结构齐(retired 面含五迁出件防回潮)✓;四轮产物 map 进回看面(gov-vuln-db-server-*.md 四份 audit 档 + journal 五件)✓

## 顺手:STALE 欠账清一轮

- evo.json→README(67ec291 新欠账):README/structure.md 零内容漂移,commit 后时序自清
- requirements→Dockerfile 运维动作边:裁掉(ADR-019 后果节推迟裁定本轮收口——pip 依赖演进是 compose up 动作非 git 派生,deploy-ops 规则已承载该纪律)
- 净结果:STALE 11→9(提交后),余账全为 ADR-019/ADR-015 记档噪声(derive-cases fixture 实测一致/DAG 公共层 import 零漂移/py-only 无对拍义务)

## 验收数

- spec 缺口清单:3 簇(24 簇中);补全 rules 数:+1 域(deploy-ops.md,九→十域)
- 门造红验证:4 门红过(docker/term_rules/docs-ref/markdown_links)
- STALE 消减:11→9
