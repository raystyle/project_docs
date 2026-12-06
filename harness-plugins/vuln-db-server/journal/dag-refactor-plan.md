# DAG 重构规划(2026-12-02;四目标:结构规范化 / 健壮性 / TaskFlow 范式 / 性能)

> [迁移归档] 原仓内路径 D:\repos\vuln-db-server\docs\archive\dag-refactor-plan.md;2026-12-06 gov 第四轮文档边界建设收归 brain-md vault(项目管理类:计划,已执行完毕)。原文保留不追改。

一个一个改:**ghsa 先拆成 baseline/daily 两条 DAG**(三分法)→ nuclei(同构复用)→ intel → postprocess。
每改一个:本地 lint → 容器 import 验证 → 手动触发实测 → 下一个。daily 全程 paused,不自动调度。

## 现状短板(盘点)

| 维度 | 现状 | 问题 |
|---|---|---|
| 范式 | `with DAG + Operator` 旧形态 | 无类型推断、依赖靠 `>>`、参数模板化弱 |
| 任务粒度 | sync→import→gate 三段但 import 一坨 | 清洗与入库耦在一个 task:失败重试整段重跑;scan 9k 文件的耗时与 push 不可观测分离 |
| 结果传递 | `print` 打日志 | 结果不进 XCom,下游与 UI 看不到入库数 |
| 健壮性 | 只有 retries=2 | 无 execution_timeout(BashOperator git clone 无限挂);无 on_failure 告警;sync 的 `pull || clone` 失败模式含糊(clone 半截后下轮 pull 坑) |
| 性能 | pydantic scan_dir 全量 list 装载 | 9k 文件 + 45k 条规则全在内存;NDJSON 生成器有了,但 scan 本身不是流 |
| 增量 | 无水位 | 每日全量重扫 3.6G mirror;server 侧 source_state 未接(t5g 挂账) |

## 目标形态(TaskFlow + 分层)

**ghsa 三分法结构(2026-12-02 裁定:采集与入库分域,各自基线/增量)**

| 步骤 | 域 | 形态 |
|---|---|---|
| ① 基线采集清洗 | 铜 | 一次性(手动触发):clone mirror → 全量清洗 → 基线入库 |
| ② 增量采集 | 铜 | 定时(每日 03:00):git pull 增量 |
| ③ 清洗入库 | 铜→银 | 初始入库(baseline 链尾)+ 增量入库(daily 链尾,水位过滤) |

两条 DAG(TaskFlow 范式,公共 @task 工厂):

```
source_ghsa_baseline.py(手动;一次性,完成自动 pause)
├── collect_base    @task(bash): git clone --depth 1(已存在则校验 .git 完整性)
├── scan_base       @task: 全量清洗 mirror → jsonl 落盘 + 条数/水位 XCom(orjson)
├── import_base     @task: jsonl 流式 push_stream → {inserted,merged,skipped,failed} XCom
└── gate            @task: integrity → outlets=[Dataset(SILVER_UPDATED)]

source_ghsa_daily.py(schedule 0 3 * * *)
├── collect_incr    @task(bash): git pull --ff-only(半截仓库自愈:失败即重 clone)
├── scan_incr       @task: 水位过滤清洗(since=上轮水位;水位文件在 mirror 域)
├── import_incr     @task: 增量 push_stream → XCom
└── gate            @task: integrity → Dataset(SILVER_UPDATED)
```

水位:`bronze-mirror/ghsa/.watermark`(scan 后写 max modified;本地先例 OSV Update 实体)。
server source_state 接通后(t5g 挂账)切换为 API 水位,scan 任务只换查询不改结构。

公共层不动职责:`vuln_db_common.py`(常量)+ `vuln_db_sdk_helper.py`(SDK 底座);
新增 `vuln_db_tasks.py`:可复用 @task 工厂(三源共享 scan/push/gate 工厂,DAG 文件只剩装配)。

## 各目标落点

**结构规范化**
- task 粒度:清洗(scan)与传输(push)分离 —— 重试域只包网络段,扫描结果可缓存复用
- 结果走 XCom:push 返回 `{inserted,merged,skipped,failed}`,gate 前可断言 failed==0
- `vuln_db_tasks.py` 工厂:`make_scan_task(source, scanner)` / `make_push_task()` / `make_gate_task()`

**健壮性**
- execution_timeout:sync 20m / scan 10m / push 30m / gate 2m
- retries 分级:sync 3×5m(网络抖动) / scan 1×2m(确定性,重试意义小) / push 3×5m
- on_failure_callback:失败 → OpenObserve(OTEL_SERVICE_NAME=airflow workspace;env 门控,缺席零开销,先例 gh-mcp observe.py)
- sync 语义修复:`git pull --ff-only || (rm -rf 半截 && clone)` —— 消掉半截仓库坑

**TaskFlow 范式**
- `@dag(schedule=..., catchup=False, ...)` + `@task` 装饰器;BashOperator 仅 git 段
- 依赖自然推导(scan(push(gate)))替代 `>>` 链
- Dataset outlets 挂在 gate 的 @dag 层

**性能**
- scan:orjson 逐文件解析(server 包 pydantic 只做模型验证,不驱动 IO)
- 水位:mirror 端 `git log -1 --format=%cI` 做 since 快速过滤;真正水位等 server source_state(t5g)
- push:分块生成器(现 ndjson 已流式;补 jsonl 落盘中间态,重试不重扫)

## 顺序与验收

1. **ghsa**:改完 → lint → 容器 import → 手动触发全链 → 验收(scan/push 时长分离、XCom 可见、Dataset 触发 postprocess)
2. **nuclei**:换 scanner 工厂参数即成,半天
3. **intel**:fetch(EPSS 补齐)→ parse → refresh-intel;TaskFlow 化
4. **postprocess**:四步 TaskFlow + 别名表路径进 common 常量;promote 形态按"金层后续演进"裁定保持薄
5. 收尾:删旧范式残留、README/structure.md 更新、system-lint 规则升级(TaskFlow 检查)
