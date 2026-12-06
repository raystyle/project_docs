# vuln-db-server system-lint 13 项逐项裁定表(gov 第三轮,2026-12-06)

**status**: accepted
**派单**: harness-plugins 窗口 t7g 第三轮(补 eval 体系两缺口)
**结论**: **13/13 保留,零消融**——三个疑似重叠项逐一实证考察,插件面均不覆盖。上轮"仓专属保留"裁定经重裁成立。

## 逐项裁定

| # | 检查项 | 判定 | 理由 |
|---|---|---|---|
| 1 | docs-ref(README 提及 docs/ 文件存在) | 保留 | 实测 README 3 处提及全为**裸文非链接形**(`](docs/` 链接形零命中);markdown_links 只查链接形不覆盖——防文档漂移的唯一守卫 |
| 2 | adr-seq(ADR 库编号+状态) | 保留 | data/adr.db 是仓决策真源(ADR-014 库化);SQLite 查询超出插件 relations 声明形能力 |
| 3 | model-count(model.md↔pydantic 字段数) | 保留 | 内容级对拍;graph 时间边是弱代理(ADR-019 判例:内容一致时时间 STALE 是噪声);pydantic introspection 是 Python 原生优势 |
| 4 | openapi(端点≥20 非空) | 保留 | 存在性已由 graph dst-missing warn 覆盖;≥20 下限防**空 regen 产物**(graph 时间边不查内容空态);与 `vuln-db schema --openapi` 构成生成-校验闭环 |
| 5 | tests 双语言非空 | 保留 | 仓专属双语言阈值(rust≥6);插件面无代码测试门 |
| 6 | aliases 表结构 | 保留 | 策展表仓专属结构假设(与 aliases.py 校验器互锁) |
| 7 | dag-syntax(ast 可解析) | 保留 | alint 为语言无关结构/存在性/命名/内容规则,**无 Python ast 检查**;DAG 本地无 airflow 不可 import,ast 是唯一解析门 |
| 8 | dag-structure(三段式+schedule) | 保留 | 业务门:写库 DAG 必带 integrity gate |
| 9 | no-server-import | 保留 | 业务门:事务边界(写路径走 API/SDK) |
| 10 | dataset-outlets | 保留 | 业务门:Airflow Dataset 编排契约 |
| 11 | seed-baseline 三件套 | 保留 | 业务门:预置基线单一真源 |
| 12 | dag-timezone(北京时区) | 保留 | 业务门:cron 语义 |
| 13 | docker 部署面 | 保留 | 业务门:lan-linux 实测教训固化(对照 apache/airflow 官方 compose 形) |

## ③ rs 脚本面评估结论:不迁

判据 = 检查项的输入形态决定工具链:
- 13 项输入形态:regex 文本(#1/#9/#12)、SQLite(#2)、pydantic introspection(#3)、JSON(#4/#6)、文件存在性(#5/#11/#13)、yaml(#13)、Python ast(#7/#8/#10)——**无一需要 codegraph 符号/调用图原语**(DAG import 检查用 regex 已足:Python import 是声明式,不需调用图)
- pydantic 反射(#3)在 rs 中不可实现;迁 rs = 重写全部生态依赖,收益零
- 未来判据:新增检查若需"改 X 符号的调用方回看"类**调用链影响分析**,才进 .claude/scripts/*.rs 吃 codegraph;届时 system-lint 与 rs 脚本分工 = 业务门(Python 生态)vs 代码图分析(rs+codegraph)

## ① eval 体系落地(同轮)

- 三 skill(verify/model-evolution/self-reflection)各落 evals.json(格式对齐 evo 插件 spec 形:id/prompt/expected_output)
- 首轮 skill-eval 实跑(evo:skill-eval workflow,3 judge agent 并发)——判决记录见本仓会话留痕
- lint skills 面(project_skills_shape)对新 evals.json 全绿
