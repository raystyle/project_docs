# 架构决策记录(ADR)— 已归档(只读)· 库化前快照

> [迁移归档] 原仓内路径 D:\repos\vuln-db-server\docs\adr.md;2026-12-06 gov 第四轮文档边界建设收归 brain-md vault(项目管理类:决策记录,真源已是 data/adr.db——本件为 ADR-014 库化前的历史快照,内容与库中 ADR-001..013 一致)。原文保留不追改。
>
> **本文件 2026-12-04 起停止更新**(ADR-014)。ADR 真源迁入 SQLite 单库
> `data/adr.db`(随 git):新增/状态流转/检索用
> `uv run python tools/adr_cli.py {list|show|add|set-status|search}`;
> lint 门(system-lint adr-seq)已改查库。
>
> **端口时效注**:本篇正文所述 MCP 面 :8002 已于 2026-12-09 撤销(过渡别名期结束),现行统一 :8001/mcp;以下 ADR 正文按原样保留,不作回改。

---

## ADR-001 双实现:Python 主体 + Rust 独立校验器

**日期**:2026-11-27
**状态**:已采纳(rust 分支)

**背景**:追求极致稳定性与性能,同时 ETL 清洗逻辑需要快速迭代。

**决策**:
- Python(pydantic + FastAPI + uv):主体。数据模型、清洗导入器、CLI、API。
- Rust(rusqlite bundled + axum):同构领域层 + REST 面,单二进制。
- 两者直接打开**同一个** SQLite 文件;canonical JSON 字节级对拍。

**理由**:
1. 防篡改的独立校验器:签名链校验逻辑有两份独立实现,同时被攻破的难度指数级提高。
2. 发布形态:Rust 单二进制 5.7MB 可直接交付漏扫引擎侧,零 Python 依赖。
3. 性能:写路径 3-5×,含启动 3-9×(见仓内 docs/bench-python-vs-rust.md)。

**不选的方案**:
- 全 Rust:清洗/解析 YAML/CSV 生态弱,迭代成本高。
- 换数据库(Dolt/数据湖):SQLite 单文件 + WAL 已满足事务与时间旅行需求;
  数据湖适合分析型聚合场景,当前是事务型 CRUD + 版本链,引入即过度设计。
  若未来需要大规模分析(10M+ 规则的交叉统计),再评估 DuckDB 只读附加。

---

## ADR-002 SQLite 单文件 + 版本签名链(不用 Dolt)

**日期**:2026-11-27
**状态**:已采纳

**背景**:Time Travel 能力调研(github 先例:dolthub/dolt "Git for Data")。

**决策**:不引入 Dolt。用 `rule_history` 快照表 + 链式签名实现时间旅行。

**理由**:
1. 部署面:SQLite 单文件拷贝即迁移(WAL checkpoint 后),Dolt 需要 server。
2. 规模:1 万+ 规则 × 平均 2 版,快照表 <100MB,无需存储引擎级版本化。
3. 签名链是 Dolt 没有的能力(防篡改审计),这正是漏扫规则库的合规需求。

**代价**:时间旅行是应用层实现(采样查询 vs 引擎层 AS OF),规模到百万版本级
需要归档分片(见 ADR-005 未决)。

---

## ADR-003 唯一身份键与聚合策略

**日期**:2026-11-27
**状态**:已采纳

**背景**:同一 CVE 在 nuclei 与 aipts 两个数据源都有记录(实测 514 条双源重叠)。

**决策**:
- 身份键顺序:cve_id > cnvd_id > name。
- 导入期允许同 CVE 多源共存(不建唯一索引);`aggregate` 归一后落唯一索引。
- 聚合用 union-find:一条规则同时有 CVE 和 CNVD 时桥接两键(传递闭包)。
- 主记录 = 信息丰富度最高(refs×2 + tags + cwe/cvss×2 + desc + poc×3);
  从记录归档后物理删除。

**理由**:导入幂等(数据源更新重导不炸唯一约束);归一是有意识的发布动作,
在 Airflow DAG 里显式触发,可审计。

---

## ADR-004 别名是一等字段(不混入 tags)

**日期**:2026-11-28
**状态**:已采纳

**背景**:漏洞通用昵称(Log4Shell/永恒之蓝)最初写入 tags,语义混淆。

**决策**:新增 `aliases: list[str]` 列;策展别名表 `data/aliases.json` 通过
`apply_aliases` 写入;FTS 索引第 8 列;与 tags 互斥。

**理由**:tags 是自由词(技术栈/产品缩写),aliases 是受控词表(有唯一 CVE 映射);
混用会污染标签统计,且别名需要可整体替换/回收。

---

## ADR-005 删除语义二分:软删除 / 硬删除

**日期**:2026-11-28
**状态**:已采纳

**背景**:原实现叫 tombstone(墓碑),术语与业务脱节;且没有不可恢复路径。

**决策**:
- `soft_delete`:移出 rules 表,保留 rule_history + verifications + tombstones
  记录;可复活;复活时核验积分取 max(不可回滚倒退)。
- `hard_delete`:连历史/流水/软删记录全部抹除;写账本留审计痕(证明发生过)。
- 软删后 rule_id 序号永不复用(next_rule_id 扫三表取 MAX)。

**理由**:软删覆盖"误删恢复";硬删覆盖"GDPR 式彻底清除 + 数据清理"。
账本行是唯一幸存的痕迹,满足"删除也要可审计"。

---

## ADR-006 CLI 是 API 的客户端(不直连库)

**日期**:2026-11-28
**状态**:已采纳

**背景**:CLI 最初直接 import Database 领域层。

**决策**:CLI 全部走 HTTP(typer + httpx);领域逻辑只在 API 服务进程。

**理由**:
1. 单一写入口:并发写只可能来自一个进程,SQLite 锁竞争可控。
2. Airflow/漏扫引擎/CLI 全部同构调用,行为一致可测。
3. Rust API 是 Python API 的热替换(同 DB 同协议),未来可灰度切换。

---

## ADR-007 原子性设计债的修复边界

**日期**:2026-11-28
**状态**:已采纳(混沌测试驱动)

**背景**:混沌测试发现 update() 中途失败留下幽灵归档(半事务)。

**决策与修复清单**:
1. update():归档 + 行更新同事务(显式 BEGIN,异常 rollback)。
2. verify():流水 + 计分同事务;计数 SQL 原子自增(应用层读改写实测 20 丢 10);
   old 读取移入 BEGIN IMMEDIATE(事务外读 → 并发同版本归档互相覆盖)。
3. aggregate():Python 单事务包裹全合并;Rust 分组小事务(避免嵌套 BEGIN)。
4. restore():墓碑复活 name 冲突显式拒绝 + 记账。
5. export_gold():撤回态同步时重算金层哈希/签名(金层自校验不红)。

**不变量矩阵 I1-I6**(测试强制):唯一性 / 版本链连续+签名 / 核验计分与流水
一致 / 账本单调 / 时间轴无洞 / 软删与存活行不相交。

---

## ADR-008 OSV 作为对外交换格式

**日期**:2026-11-28
**状态**:已采纳

**背景**:需要与业界漏洞库交换;自造格式成本高。

**决策**:导出遵循 OSSF OSV schema 1.9.2;自有字段收进 `database_specific.xred`。
`modified`/`withdrawn` 统一 UTC Z 后缀(RFC3339)。增量导出用 `since` 过滤
(modified 单调)。

**未决**:affected 字段目前输出空数组占位;CPE → package 映射待 ETL 实现。

---

## 未决事项

| 项 | 触发条件 | 方案草案 |
|---|---|---|
| 历史归档分片 | rule_history > 1M 行或库 > 2GB | 按年分片 `rule_history_YYYY`,时间旅行跨片 union |
| DuckDB 分析面 | ~~需要大规模交叉统计~~ **已落地** | `vuln-db analytics`(READ_ONLY ATTACH,7 预置视图 + Parquet 快照) |
| Rust JSONL 流式导入 | ETL 高频推送 | axum Request::body 逐行消费(与 Python 对齐) |
| 别名表策展流程 | 别名 > 100 条 | aliases.json 版本化 + PR 审核 |
| 核验积分权重 | AGENT/HUMAN 重要性差异 | 当前 +1 等价;若需要 HUMAN×2 改 gold_candidates 权重 |

## ADR-009 三工位边界:服务构建 / 数据事务 / 数据业务分仓

**日期**:2026-12-01
**状态**:部分修订(分仓结论由 ADR-012 回归单仓;分层契约与单一写入口铁律不变)

**背景**:vuln-db monorepo 拆为 server/workspace 两仓后,职责重叠面反复返工
(workspace Dockerfile.airflow 一天改 9 次:rust 编译层加了删删了加三轮;
server 仓也曾带着 seed/cli-builder 数据面)。需要硬边界。

**决策**:

| 工位 | 仓库 | 职责(唯一) | 不做什么 |
|---|---|---|---|
| 服务构建 | vuln-db-server | **本仓只维护 server 与 python/rust SDK**;二进制/镜像/API/MCP/密钥(.env)/数据卷(lan-linux 部署) | 不含数据与初始化,不维护 bronze 数据,不维护 ETL/seed 脚本 |
| 数据事务 | vuln-db-server(Store) | 签名链/不变量 I1-I11/账本;写路径唯一实现 | 不经 Store 的写一律违规 |
| 数据业务 | vuln-db-workspace | airflow 在线编排(DAG)· 离线 CLI(vuln-db-seed,消费 server 仓双语言 SDK)· 铜层源数据 | 纯远程接口操作,零本地数据面/编译面;金银铜全部数据维护流程归本仓 |

**金银铜三层数据维护流程**(所有数据初始化都是 workspace 的工作任务):

| 层 | 归属 | 在线流程(airflow DAG) | 离线流程(vuln-db-seed CLI) |
|---|---|---|---|
| 铜(bronze) | 双域(2026-12-02 落地):mirror=/opt/vuln-db/data/bronze(数据面单点,server 部署域);git 基线=workspace 仓 bronze/aipts_poc(4848 文件单一真源,只读挂载) | sync 任务在 mirror 域增量 pull | 离线 CLI 消费 git 基线(只读);镜像/卷互不越界 |
| 银(silver) | server 部署面(/opt/vuln-db/data,bind mount) | 源 DAG:清洗 → SDK push_stream(/import/jsonl)→ Store 签名链 | seed CLI:同管道(pydantic 清洗 → SDK 流式) |
| 金(gold) | 同银(晋级产物) | postprocess DAG:promote(积分门禁)/aggregate/aliases | seed CLI 同命令面(经 API) |

两流程汇合同一条 API 管道,单一写入口铁律不变;账本 actor 区分
(airflow / offline-seed)。

两种入库形态汇合同一条 API 流式管道(/import/jsonl,单一写入口铁律):

```
形态1 离线: pydantic 清洗器 → SDK push_stream(NDJSON)──┐
                                                        ├→ /import/jsonl → Store(签名链/账本)
形态2 在线: airflow DAG(PythonOperator+SDK)──────────┘
```

**落地证据**:
- server:bin vuln-db-rs 三入口(api/mcp/init);密钥 env_file;生产实测
  (管道原型 seed_import.py 实测 4744 条入 lan-linux:4595+118+31+0fail,integrity ok
  —— 该脚本按三工位裁定移 workspace 仓,CLI 形态 vuln-db-seed)。
- workspace:删 vuln-db-cli/ 与 seed/cli-builder 构建面(-2619 行);
  DAG 全量 BashOperator+CLI → PythonOperator+SDK;bronze 以本仓为准。

**理由**:
1. 返工根因是"谁都能构建谁都能写"——边界不清导致两仓各养一套数据通道。
2. 数据业务唯一化(纯远程 API)后,airflow 镜像免 rust 编译(构建时间/体积),
   DAG 语义与 SDK 契约一致(单一消费面)。
3. 事务集中在 server 仓 Store,双语言对拍/不变量矩阵只在一处维护。

**不选的方案**:
- workspace 保留 Rust CLI(ws-cli-builder):编译面进数据业务仓,产物与
  server bin 漂移(实测曾发生),维护双通道。
- server 仓带 seed 服务:服务端不该预置数据(数据初始化是业务动作)。

**修正模式沉淀**(self-reflection-3):
- 跨仓接口改动须附"对拍验证请求",不能只知会(本轮 SDK token 字段加后
  靠 t5h 下轮重建才暴露 401);
- 命令行参数与缺省值相同时,测试测不出参数失效(mcp bind 教训)。

## ADR-010 API↔金银铜分层映射 + 在线/离线事务矩阵

**日期**:2026-12-01
**状态**:已采纳(与 workspace 仓 t5h 对齐;业界对照 OSV.dev/GHSA 消费模式)

**决策**:

| 层 | API 面 | 消费模式 |
|---|---|---|
| 铜 | **无端点**(文件态,仅 sources.* 清洗器读) | workspace 仓 + 运行时 mirror |
| 银 | API 主面(全部 /rules、/import/jsonl、/refresh-intel、/aggregate、/promote、/ledger、/integrity) | 漏扫引擎/面板/agent |
| 金 | 无独立读端点;/promote 唯一晋级口 | **/export/osv 读 silver 全量**;gold db 文件直读(单文件交付形态) |

- MCP 面(:8002)读 **silver**(agent 要最新状态;gold 是漏扫引擎稳定交付物)
- /ledger 只记 silver 写;gold 为 promote 派生镜像(重算即得)
- integrity 门验 silver;金层由 export_gold 构造过程保证(可加 --gold 独立验)
- 未来"仅已核验"消费面:加查询过滤端点,不做独立金库 API

**在线/离线事务矩阵**(workspace 维护;汇合同一 API,actor 区分溯源):

| 事务 | 在线(airflow DAG) | 离线(vuln-db-seed CLI) |
|---|---|---|
| mirror 同步/feed 下载(铜) | source_*/sync、fetch_feeds | 人工/脚本(repo 层) |
| 清洗(铜→银) | task 内 sources.* | 同函数(CLI 内) |
| 入库(银写) | push_stream | push_stream(同端点) |
| 情报批刷/聚合/别名/晋级 | postprocess 等 | **不做**(时效性事务,在线专属) |
| 首库/补数(aipts 基线) | 不进定时编排 | **CLI 本职** |
| integrity/stats 自检 | DAG gate | **CLI check 子命令**(与在线对称) |
| 数据修补(patch/withdraw) | 不做 | 不做(经 MCP/agent 语义面 + HTTP 人工运维) |

## ADR-011 治理基线(业界先例对标,与 workspace 共识)

**日期**:2026-12-01
**状态**:已采纳(调研 dbt/Airflow 官方/Medallion/OpenLineage/cvelint/GX;workspace 侧 docs/governance.md 镜像)

**对标结论**:金银铜分层(≈dbt staging→marts)、每源一 DAG+integrity gate+Dataset
触发(≈Airflow 官方形态)、I1-I11 不变量+混沌+注入(> GX/Soda 通用期望)、
write_ledger+ingest_jobs(≈OpenLineage Job/Run/Dataset 同构)—— 均已达业界水准。

**裁定**(消费层级 / watermark / OSV 清单 / MCP 命名):

1. **MCP 保持读银层**(agent 语义检索要最新状态;对照 OSV.dev API 查活库),
   补 `gold` 标记 + `gold_only` 过滤(search_rules):agent 自选消费层级,
   兼取 Medallion 金层语义 —— 漏扫引擎/导出走金层不变。
2. **watermark 事务性已达标且更强**:游标只在 transition_job→succeeded 推进
   (I10 状态机),set_source_cursor CASE 单调(I11);upsert 幂等 → DAG 重跑安全。
3. **OSV modified 清单**(增量拉取面)排期:lint-rules 之后。
4. MCP 服务名 vuln-db-mcp(workspace .mcp.json);server_info name 协议元数据不变。

**改进项**(Top-4,按收益/成本):

| # | 项 | 落点 | 侧 |
|---|---|---|---|
| 1 | lint-rules 语义质量门(severity↔CVSS 分带/CWE 非空/KEV 配对/区间合法;cvelint 先例) | vuln-db-rs lint-rules + CI | server |
| 2 | freshness SLA 门(silver max(updated_at) 时效断言;dbt source freshness) | DAG gate + seed CLI check | 双侧对称 |
| 3 | OpenLineage 接入(airflow provider env,零代码;单机不建 Marquez) | compose env | workspace |
| 4 | schema breaking 检查(system-lint 对比 git HEAD schema;数据契约兼容性) | tools/system-lint.py | server |

## ADR-012 单仓全栈回归:workspace 并入 server,airflow 进生产

**日期**:2026-12-04
**状态**:已采纳(搬运合并;vuln-db-workspace 仓归档只读)

**背景**:ADR-009 三工位拆仓运行一轮后,两仓交界面成本持续兑现:
workspace DAG 开发强依赖 server 包(sources.* 清洗器 + SDK),additional_context
跨仓构建每次同步两头跑;离线(seed CLI)与在线(DAG)两条入库管道分居两仓,
消费面(.mcp.json/mcp2cli)也要跨仓指路。用户裁定回归单仓"完整 docker compose
服务 + 客户端"开发形态。

**决策**:

1. **全量搬运**:airflow DAG 套件(dags/*.py 逐字零改动)、Dockerfile.airflow、
   requirements、bronze 基线(aipts_poc 4847 文件 + ghsa-sample)、seed CLI、
   治理文档 → 本仓对应目录;vuln-db-workspace 仓只读归档(不删除,历史可溯)。
2. **airflow 进生产链**:lan-linux 一栈部署(API/MCP/Postgres/Airflow);
   原 workspace 单容器 `(scheduler &)+ webserver` 形态拆为
   init/webserver/scheduler 三服务 —— scheduler 崩溃独立拉起(supervision 闭合)。
3. **离线面保留双形态**:vuln-db-seed CLI(宿主跑)是离线入库入口,终局规划接
   **Temporal docker worker** 归入在线编排 —— seed 模块函数与 CLI 双形态保留,
   供 Temporal activity 包装。Temporal 接入另开需求,本期不实现。
4. **分层契约不变**:DAG 只做调度/清洗/远程 API;写路径唯一走 Store;
   bronze mirror 域(bind /opt/vuln-db/data/bronze)与 git 基线(随仓 aipts_poc)
   双域维持;账本 actor 区分(airflow / offline-seed)。

**落地证据**:compose 单文件六服务(vuln-db/vuln-mcp/postgres/airflow-init/
webserver/scheduler,锚点共享 env);system-lint 并入 6 项 DAG 检查共 13 项;
cutover 流程见 runbook 部署节(postgres 全新元库,水位在 mirror 不丢)。

**后果**:

- (+) DAG 清洗器与 server 模型同仓同版本演化,跨仓 additional_context 构建消亡;
- (+) 镜像/编排/数据业务一处 PR 全量走查(告别"一天改 9 次"的双仓拉扯);
- (-) 仓体 +33M(bronze 基线);.gitignore 由整目录忽略改精准忽略;
- (-) docker build context 需 .dockerignore 收口(否则多 GB target/ 进 context)。

## ADR-013 compose 对标官方先例:全服务 healthcheck / AIRFLOW_UID / 日志轮转

**日期**:2026-12-04
**状态**:已采纳(先例:apache/airflow 官方 docker-compose 2.10.5 与 3.x 形)

**背景**:ADR-012 合并后的单仓全栈 compose 对照业界先例审查(官方 airflow
compose 全文、getsentry/self-hosted、immich 发布形),发现编排面治理缺口:
scheduler/webserver 零 healthcheck(restart 救崩溃救不了 hang)、airflow
容器未显式 user(官方 AIRFLOW_UID 形)、postgres 未 pin tag、json-file 日志
无上限(磁盘慢性泄漏)。

**决策**(逐条对照先例,偏离处注明):

1. **全常驻服务 healthcheck**(官方形):webserver `curl /health`、
   scheduler `ENABLE_HEALTH_CHECK` + `curl :8974/health`、vuln-mcp 探活
   (GET 根路径,无 /health 端点的过渡形);lint 拒绝常驻服务缺 healthcheck。
2. **AIRFLOW_UID 形采纳但 fleet 对齐值 1000**(偏离官方缺省 50000):
   = host ray = server 容器 vulndb,三共享卷属主直写零漂移。
   官方 init 的 root chown **不采纳**(会把宿主 repo 属主改漂、破坏 host git;
   官方 chown 是"uid 与宿主不一致"的通用补救,fleet 形态已对齐)。
3. **不设全局 DAGS_ARE_PAUSED_AT_CREATION**(显式拒绝官方缺省):
   postprocess 依赖"落库不 paused"接收 Dataset 触发,全局 True 会杀死
   数据感知链;各源 DAG 已在代码层 is_paused_upon_creation=True。
4. postgres tag 经 `POSTGRES_TAG` 可 pin(OO 判例:未 pin = 舰队偏差);
   全服务 json-file 日志轮转 50m×5(sentry 先例:moby#39102 healthcheck
   CPU 亦提示 interval 不宜过小,现 30s 与官方一致)。
5. compose 顶层 `name: vuln-db` 恢复(合并回归时丢失;卷/网络前缀确定性)。

**后果**: +(hang 可辨、depends_on healthy 链闭合、磁盘有界);
-(.env 增 AIRFLOW_UID/POSTGRES_TAG 两变量;healthcheck 增少量探活开销)。

**验证锚**:lint 负例红(去 healthcheck/name 的 compose 命中 2 findings,
先红后绿实测);cutover 时 `compose ps` 全 healthy 为验收线。
