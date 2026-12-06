# vuln-db-server 治理报告:第二轮 AB 验收闭环(2026-12-06 13:39Z)

**status**: accepted
**commit 锚**: ff53141(第三役消融)/ 0c0864b(复核轮)/ flow#3 → flow#4(本轮)
**派单**: harness-plugins 窗口 t7g,turn 89

## AB 验收对照(核心交付)

A = 上轮基线(flow#1 ff53141 + 复核 flow#3),B = 本轮实测(flow#4,2026-12-06 13:38Z),同输入同命令:

| 门 | A 基线 | B 实测 | 判定 |
|---|---|---|---|
| harness-call lint | exit=0,五面绿(skills/memory/evo/relations/alint) | exit=0,五面绿,逐面一致 | 无回归 |
| harness-call graph health | exit=0,42 边,STALE×12(先存回看欠账) | exit=0,STALE×12,逐边一致 | 无回归 |
| python tools/system-lint.py | exit=0,13 项 0 findings | exit=0,13 项 0 findings | 无回归 |

**结论:三门零回归,"看起来没问题"→"测过没问题"。** 仓态 0c0864b 后零变更(feat/loco ahead 3),消融态保持。

## 盘点矩阵终态(承接 flow#3 复核)

零迁移、零消融(tools/ 无 system-graph/intent-trace 等重合实现;hooks/statusline 不存在;settings.local.json 仅 3 条 permissions.allow)。七项仓专属保留:

- system-lint.py(13 项业务门:ADR 库/模型对拍/DAG 面/docker 面)
- adr_cli.py + adr_import.py(决策真源 data/adr.db)
- grant_exec.sh + grant_smoke.py(ccoe 凭据面)
- seed_import.py + pyproject.toml(离线 seed CLI)

## 流程纪律执行单

1. 开轮登记:flow start gov → run #4 ✓
2. AB 验收:B 面三门实跑(非采信自述)→ 数字对照无回归 ✓
3. 本报告落 vault(harness-plugins org audit 面)✓
4. 留痕链:hc send t79 回执 + t7g 回报,双向 ✓
5. 子 agent 纪律:盘点派 verify agent(只读),写操作收自做,并发 1 ≤5 ✓

## 边界遵守

harness-plugins 仓本体零改动;仓特有门全保留;遥测零跨 org(本轮无遥测查询)。

## 残留与移交

- STALE×12(airflow DAG/文档连带)归 [[decision-0019-external-contribution-loop]] 的 adr 常态轮域,非治理域
- xvd-vendors.yaml 可选边 warn:py-service.md 明示可选态,不阻门
- herdr 0.8.6 reload 验证已完成:hc_ls 4 机 7 终端实弹健康;hc_doc_set 排除名单为 CC 会话级缓存,下会话起验
