# 三先例项目×vuln-db-server 三面对照:UI/数据模型/事务模型(2026-12-07)

**status**: accepted
**对照对象**: [[briefr-study]] / [[opencti-study]] / TL-ICScan 研究报告(run #9);loco 为框架层另轮研究,不入本表
**定位差**:本仓=1 万行级生产/账本面(签名链);TL-ICScan=本地聚合工具;briefr=消费/分诊面;OpenCTI=亿级知识图谱

## UI 对照

| 维度 | TL-ICScan | briefr | OpenCTI | vuln-db(现状→吸收中) |
|---|---|---|---|---|
| 技术栈 | Streamlit 单文件(419 行) | React 19+Vite SPA | React+Relay+GraphQL codegen | React 19+Vite+react-query(同 briefr 代) |
| 信息层级 | 四指标卡头部/侧栏筛选 | 分诊工作台+wallboard | 图谱可视化+实体面板 | 三页平铺→run #9 吸收 TL-ICScan 四卡+侧栏 |
| 交互细节 | 排序三态/空态引导/列配置声明形 | 诚实性原则(#915 数据未多源不假装) | i18n/设计系统铁律 | URL 状态同步吸收中(run #9) |
| 纪律门 | 无(单文件无门) | AGENTS.md+verify-local.sh 合并门 | **设计系统优先+两个 CI 机器门** | rules 九域(→十域);无前端 CI 机器门(缺口候选) |
| 生成物治理 | 无 | — | **GENERATED 头禁手改+改源头再生成** | ts-rs bindings 无 GENERATED 头(吸收候选) |

## 数据模型对照

| 维度 | TL-ICScan | briefr | OpenCTI | vuln-db |
|---|---|---|---|---|
| 建模 | pydantic NormalizedCVE(六源清洗) | CVE 聚合+pgvector 语义 | **STIX 2.1 类型层级(实体/关系/sighting)** | pydantic 40 字段+七 facet evidence |
| ID | CVE 键 | CVE 键 | **UUIDv5 确定性(类型+身份键)** | UUIDv7+身份键顺序+dedup_key(等价确定性) |
| 版本历史 | 无 | 无 | **jsonpatch 差分(fast-json-patch)** | **全量快照 rule_history**+链式签名(规模内更简,OpenCTI 形是 10M 级演进项) |
| 关系建模 | 无(平记录) | stack 匹配(Environment 分面) | **关系是一等实体(relationship)** | related 字段(P2 待落)——图谱化非当前需求 |
| 字段治理 | 正则进 field_validator | 评分理由 _RATIONALE | **属性注册表声明式(28KB+36KB)** | pydantic 声明即真源+model.md 派生+lint 数对拍 |
| 评分 | 无(EPSS 原值+徽章) | **可解释分面 P1-P4+六分量加权** | 无统一分(SSVC 生态) | risk 0-100 加权(权重外置)——**briefr 理由机制是高优吸收** |

## 事务模型对照

| 维度 | TL-ICScan | briefr | OpenCTI | vuln-db |
|---|---|---|---|---|
| 写路径 | subprocess 采集直写(负先例) | scheduler 限流写(api_queue+pacing) | **队列解耦(RabbitMQ)+connector 进程** | **单一写入口(API→Store)铁律** |
| 审计 | 无 | 无账本 | work 实体跟踪每次运行 | **write_ledger(actor/batch_id)+签名链**(四家中最重,合规定位使然) |
| 一致性 | upsert+批量 500+复合索引 | SQLite/PG 双后端(行访问不对称坑) | **不变量少,靠分布式锁+游标续跑** | **I1-I11 不变量矩阵+混沌测试** |
| 任务编排 | update_all.sh 脚本 | Procrastinate 持久队列 | **backgroundTask 实体(锁竞选/游标/expected 计数/批 500)** | Airflow DAG(在线)+seed CLI(离线);Temporal 接入待定(ADR-012)——**OpenCTI 形是现成参照** |
| 韧性 | DB 路径 fallback 坑 | **db 损坏→backup 自动恢复** | hang 不死也不红(#7381) | healthcheck(ADR-013)+tlm 遥测线 |
| 排序坑 | — | 无限滚动+排序回归回滚 | **续跑按不可变字段排(updated_at 死循环)** | resign/重扫按 id(已符合,进规则候选) |

## 结论(吸收/确认)

1. **UI**:run #9 已吸收 TL-ICScan 五形态;OpenCTI 的 GENERATED 头+机器门、briefr 的 UI 诚实性是下一个规则级吸收(候选进 frontend-ui/docs-sync)
2. **数据模型**:确认本仓 pydantic+签名链在全量快照档位最简可靠;briefr 评分理由(高优)、OpenCTI jsonpatch(10M 级演进档)记档待裁;TL-ICScan POC 三元组我们 evidence facet 已覆盖(无漏)
3. **事务模型**:确认单一写入口+不变量矩阵是四家中最强审计形态;OpenCTI backgroundTask=Temporal 接入时的参照形;briefr db 自动恢复值得 runbook 吸收;OpenCTI 不可变字段排序坑转译进规则
