---
title: 术语表(glossary-terminology)
project: herdr-ccoe
type: reference
tags: [reference, glossary, single-source]
source_hc_doc: glossary-terminology
source_version: 3
migrated_at: 2026-12-09
migration_method: program-export(program 内读 hc doc 值 → 渲染 → 写 brainmd,零手工转抄)
definition_authority: owner(改表须批)
daily_maintenance: librarian
terms: 20
deprecated_names: 11
status: 生效
---

# 术语表(单一事实源)

- 状态:生效(owner 2026-12-09 定稿口径,逐字)
- 单一事实源:**本表自身**(hc doc `glossary-terminology`)
- 引用形式:`术语取 glossary-terminology:<term>`,例:`术语取 glossary-terminology:eve-ccoe`
- 纪律:定义只在本表维护,他处只引用不复述;改动本表须 owner 批

## 一、核心术语

| 术语 | 正称 | 英文 / 出处 | 释义(定稿口径) | 单一事实源 |
|---|---|---|---|---|
| `eve` | eve(本智能体) | eve 框架 | 本智能体;eve 框架的 agent 总称,**非 EVE-NG 等外部代号** | `glossary-terminology:eve` |
| `ccoe` / `CCoE` | 云计算卓越中心 | Cloud Center of Excellence | 企业 IT 架构中负责云战略、治理与最佳实践的核心团队 | `glossary-terminology:ccoe` |
| `eve-ccoe` | eve-ccoe | eve = 本智能体 + CCoE = 云计算卓越中心 | 以 eve 智能体为核心的云卓越中心 | `glossary-terminology:eve-ccoe` |
| `orchestrator`(编排者) | 编排者 | orchestrator | 根面。= **DAG 构建者 + 递归循环的驱动者**(终局定位,owner 定稿) | `glossary-terminology:orchestrator` |
| `十六位` | 十六位 | 1 根 + 15 面 | 根 `orchestrator` + 十五面子 agent(逐条见 §二) | `glossary-terminology:sixteen` |

## 二、十六位逐条(根 1 + 面 15)

| # | 层 | 英文名 | 中文名 | 单一事实源 |
|---|---|---|---|---|
| 0 | 根 | `orchestrator` | 编排者 | `glossary-terminology:orchestrator` |
| 1 | 面 | `observer` | 观测者 | `glossary-terminology:observer` |
| 2 | 面 | `executor` | 执行者 | `glossary-terminology:executor` |
| 3 | 面 | `gatekeeper` | 守门人 | `glossary-terminology:gatekeeper` |
| 4 | 面 | `pathfinder` | 寻路者 | `glossary-terminology:pathfinder` |
| 5 | 面 | `builder` | 营造者 | `glossary-terminology:builder` |
| 6 | 面 | `steward` | 管事 | `glossary-terminology:steward` |
| 7 | 面 | `curator` | 清册官 | `glossary-terminology:curator` |
| 8 | 面 | `treasurer` | 司库 | `glossary-terminology:treasurer` |
| 9 | 面 | `registrar` | 登记官 | `glossary-terminology:registrar` |
| 10 | 面 | `keysmith` | 掌钥人 | `glossary-terminology:keysmith` |
| 11 | 面 | `surgeon` | 自体医师 | `glossary-terminology:surgeon` |
| 12 | 面 | `researcher` | 探源者 | `glossary-terminology:researcher` |
| 13 | 面 | `architect` | 架构者 | `glossary-terminology:architect` |
| 14 | 面 | `librarian` | 资料管理员 | `glossary-terminology:librarian` |
| 15 | 面 | `review` | 核验者 | `glossary-terminology:review` |

## 三、旧名作废映射(改名批 3)

**旧名不作兼容别名:框架对未知名硬失败。** 见到旧名一律替换为新名,不保留、不双写、不做别名层。

| 旧名(作废) | 现名 | 单一事实源 |
|---|---|---|
| `monitor` | `observer` | `glossary-terminology:observer` |
| `exec` | `executor` | `glossary-terminology:executor` |
| `net` | `gatekeeper` | `glossary-terminology:gatekeeper` |
| `tailnet` | `pathfinder` | `glossary-terminology:pathfinder` |
| `infra` | `builder` | `glossary-terminology:builder` |
| `services` | `steward` | `glossary-terminology:steward` |
| `assets` | `curator` | `glossary-terminology:curator` |
| `cloud` | `treasurer` | `glossary-terminology:treasurer` |
| `record` | `registrar` | `glossary-terminology:registrar` |
| `vault` | `keysmith` | `glossary-terminology:keysmith` |
| `self` | `surgeon` | `glossary-terminology:surgeon` |

本映射共 11 条;未被映射的面(`researcher` / `architect` / `librarian` / `review`)无旧名记录。

## 四、已删能力

| 能力 | 状态 | 说明 | 单一事实源 |
|---|---|---|---|
| `evals` | 已删 | 2026-12-09 装载终验后删净。按 owner 裁「不预写历史能力」:本表不为其保留接口或条目;将来若按 B' 重接,再同批加回 | `glossary-terminology:evals` |

## 五、维护与命名纪律(owner 2026-12-09)

**维护分工**:owner(改动本表须 owner 批) / librarian(新增术语登记 / 交叉引用校准 / 与全库漂移对拍;漂移时以本表为准并回改笔记)

**命名纪律**(owner 正名令(CC 侧同批执行) —— 服务简写不入语言面;键名契约除外):

1. **服务简写一律不出现在语言面**(派单/回执/卡/判例/文档/回复)。两个字母的服务缩写今后只在**键名契约**里出现(如 OO_ROOT_EMAIL / OO_ROOT_PASSWORD / OO_INGEST_HEADERS —— 那是外部契约,改了断运行时)。
2. **otel** = 协议与管道面:OTLP 协议、遥测采集链路、otel_query 工具、启动横幅 otel=ready、OTLP headers。
3. **openobserve** = 服务本体:容器 / 端口 / 流 / org / 凭据轮换 —— 凡指那个服务,一律全称。
4. **两者不互换**:『otel 401』是错的(被拒的是服务)⇒ 应写『openobserve 401』;『openobserve 采集』是错的(采集协议是 otel)⇒ 应写『otel 采集』。
5. 历史文本不回改:已落的卡/判例原文里的旧简写是当时事实(时间性原则)。

**对错示例**:

| 错 | 对 |
| --- | --- |
| otel 401,客户端 token 面 | openobserve 401,客户端 token 面 |
| openobserve 采集链路断了 | otel 采集链路断了 |
| OO 的 org 有八面 | openobserve 的 org 有八面 |
| OO 凭据轮换 | openobserve 凭据轮换(键名仍为 OO_ROOT_*) |

**备注**:

- 命名易混注:`CCOE_INFRA_DIR` / `CCOE_HOME` 等**大写环境变量前缀是接口约定**,与术语 `CCoE` 无关,视觉相近但**不得改**,改了断运行时(owner 2026-12-09 确认)。


- **命名豁免(2026-12-09 补,owner 面)**:`CCOE_*` 大写前缀(如 `CCOE_INFRA_DIR` / `CCOE_HOME`)是**环境变量接口约定**,不是术语使用,不在命名纪律管辖内;外部专名同理(`HashiCorp Vault`、桶名 `vault`、mod 名 `exec` 等按原义保留)。
