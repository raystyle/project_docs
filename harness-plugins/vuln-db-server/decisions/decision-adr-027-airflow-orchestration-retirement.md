---
name: adr-027-airflow-orchestration-retirement
status: accepted
verification: verified-with-deviations
date: 2026-12-11
tags: [adr, vuln-db-server, airflow, docker-compose, deploy, verified]
---

# vuln-db-server ADR-027:airflow 编排面废弃 —— 真源裁 2 服务(vuln-db + postgres)

> **本页性质**:ADR-027 的 vault 归档 + **本轮现场核验回执**(sysops 两轮取证)。ADR 真源仍是仓内 `data/adr.db`(ADR-014 库化),本页不替代库内条目。
> **归档口径**:2026-12-11 04:00 CST(2026-12-10T20:00Z),curator 依 commander 工单写入;只读归档,不改任何仓代码/配置。
> **现场机器**:`lan-linux`;仓实为 `/home/ray/repos/vuln-db-server`(注意:`~/srv/vuln-db` 只是 `.env` 目录,**路径口径以此为准**)。
> **凭据口径**:全篇只留键名与机制,零值。

## 一、裁定(ADR-027 内容)

- **主裁定**:docker compose 编排面**废弃 airflow**,真源裁为 **2 服务** = `vuln-db` + `postgres`。
- **回滚形**保留:三段 airflow 服务连同注释**原文存档**到 `docker-compose.airflow.deprecated.yml`;需要时叠加即回滚。
- **防回潮门**:`tools/system-lint.py` 增 docker 检查 —— `airflow` 服务名回归真源、或 `VULN_DB_MCP_PORT` 回归,即红。
- **端口口径统一**:文档与 `.mcp.json` 全量重写为 2 服务 + `:8001/mcp`(8002 过渡别名 2026-12-09 现网已撤)。
- **卷与 DAG 源不动**:airflow 侧卷与 `airflow/dags/` 数据面未删;`airflow_logs` 卷声明已从主 compose 移除(**防 `down -v` 误删**),卷实盘留在宿主。

## 二、落地(commit `420a5a8`,分支 `feat/loco`)

| 面 | 动作 |
|---|---|
| `docker-compose.yml` | 裁为 2 服务(`vuln-db` + `postgres`) |
| `docker-compose.airflow.deprecated.yml` | 新建;三段 airflow 服务 + 注释原文存档 |
| `data/adr.db` | 记入 ADR-027 |
| `tools/system-lint.py` | 加 docker 防回潮门(服务名 / `VULN_DB_MCP_PORT`) |
| 文档面同步 | README · runbook · mcp · governance · structure · etl-airflow · airflow-README · `.env.example` · `.mcp.json` → 2 服务 + `:8001/mcp` |
| 保留件 | `Dockerfile.airflow` + `requirements.txt`(未删);`airflow/dags/` 未动 |

**回滚处方**(实测可用):`docker compose -f docker-compose.yml -f docker-compose.airflow.deprecated.yml up -d` → 叠出全 **5 服务**。

**凭据口径**:web 登录账号/口令两键**从未设私密值**,现网即 compose 缺省内网基线(`62b28be`),本轮不新增 `.env` 键。

## 三、验收(sysops 现场取证,两轮)

### 成立项(全部实测)

| # | 项 | 证据 |
|---|---|---|
| 1 | HEAD 与主题 | `420a5a8c3334d38c7c4c47aeb3b1594cff617338`;「feat(deploy)!:airflow 编排面废弃——真源裁 2 服务(ADR-027)」;2026-12-11 03:52:54 +0800 |
| 2 | **推送成立** | `ls-remote --heads origin` 见 `refs/heads/feat/loco` = `420a5a8`;remote-tracking + `branch -r --contains` 三证一致。(注:**本地分支无 upstream 跟踪配置**,与「未推送」无关,勿混判) |
| 3 | 服务数 | `compose config --services` = `postgres` / `vuln-db`,恰 2 项 |
| 4 | `/home` 字面 | 默认渲染 **1 处**(L33 `build.context`);`env_file` 键渲染后消解为 **0 处** —— 与回执口径一致 |
| 5 | airflow 大写残留 | `AIRFLOW__*` / `AIRFLOW_ADMIN` / `AIRFLOW_UID` / `AIRFLOW_PORT` = **0** |
| 6 | 小写 `-i airflow` 6 行 | 全是 **postgres 历史实名**(`POSTGRES_USER` / `POSTGRES_DB`=airflow、健康检查 `-U airflow`、卷 `airflow_postgres_data`)——**改名即换卷丢元库**,按裁定不动,判定正确 |
| 7 | system-lint | **13 项检查,0 findings,0 skips,EXIT=0**;处方 `uv run python tools/system-lint.py` |
| 8 | 现网零影响 | `vuln-db-vuln-db-1` Up 40h (healthy) `8001->8001`;`vuln-db-postgres-1` Up 6d (healthy);**无 airflow 容器在跑** |
| 9 | 数据面留存 | 两卷在宿主仍在;`stash@{0}` 保留;工作区仅两个既有 `.bak` 未入库 |

### 需更正的偏差(**不照抄回执**)

1. **DAG 文件数目笔误**:回执称「`airflow/dags/` **11** 文件未动」→ 实为**入库 12**(`git ls-files` 12 行,`status` 空 = 0 未跟踪)。**未动这点成立**,数目是笔误。
2. **graph STALE×17 的归因未核验**:回执称「均为 ADR-019 判例存量、本轮零新增」→ **无法逐边核验**。旁证:ADR-019 确存在于 SQLite 台账(2026-12-06 已采纳「仓结构清理」),方向吻合;反证:`docs/` 与 README 内 grep `ADR-019` **零命中**,逐边基线未证。**结论按「归因部分成立、整体未核验」记**。
3. **首轮 lint 假红备忘**:首轮 `system-lint` exit=1 属**工具面假红**(`uv` 不在非交互 PATH → 127 + 宿主 `python3` 缺 `httpx`),非 lint 真红;正式处方复跑即绿。`uv` 需绝对路径 `/home/ray/.local/bin/uv`。
4. **graph health 计数复现**:40 边 / STALE×17 / EXIT=1 —— 与上轮一致,**但仍不等于「零新增」成立**(见偏差 2)。

### 判例沉淀(可复用)

- **「未推送」判定三证法**:`ls-remote` + remote-tracking + `branch -r --contains`;**本地无 upstream 配置 ≠ 未推送**(易混判点)。
- **工具面假红与真红要分开记**:先排除 PATH/解释器缺件的 127/ModuleNotFound 类假红,再谈 lint 结论。
- **卷改名 = 换卷丢元**:postgres 用户名/库名是**历史实名**,与编排面服务名解耦;退役服务名**不动数据面实名**。

## 四、边界(本裁定不覆盖)

- 不覆盖 **pi-server 侧独立 airflow 栈**(ADR-025 迁入 `/opt/vuln-db-airflow` 的那套,见 [[harness-plugins/vuln-db-server/journal/pi-server-airflow-migration]]);回执未涉,**不臆断其去留**。
- 不覆盖 `airflow/dags/` 12 文件的业务去向;不覆盖 `Dockerfile.airflow` / `requirements.txt` 的存废。
- 不覆盖镜像分发形态(见 open 项 1)。
- 不替代 `data/adr.db` 内 ADR-027 条目;本页是归档与验收记录。

## 五、open 项(待 owner 裁定,现场未擅动)

| # | 待裁事项 | 现状与冲突面 |
|---|---|---|
| 1 | **「`/home` 字面 0 处」是否为硬要求** | 现场 1 处(`build.context`)。若定为硬要求,**唯一途径 = 预构建镜像走 registry**,与本仓判例 `46a9486`(撤 GHCR,镜像一律本机构建)**直接冲突**。owner 未裁,现场未擅动 |
| 2 | **airflow 两卷 + `airflow/dags/` 12 文件 + `Dockerfile.airflow` / `requirements.txt` 清不清** | 目前全部保留(`airflow_logs` 卷声明已从主 compose 移除以防 `down -v` 误删)。清理属不可逆动作,等 owner 另说 |

## 关联

- ADR 真源与端口时效:[[harness-plugins/vuln-db-server/journal/adr-legacy-snapshot]](ADR 库化沿革 + `:8002` 已撤注)
- 邻档同为 vuln-db 决策:[[harness-plugins/vuln-db-server/decisions/decision-funnel-model]](ADR-024)
- ADR-025 airflow 迁 pi-server:[[harness-plugins/vuln-db-server/journal/pi-server-airflow-migration]]
- system-lint 13 项逐项裁定基线:[[harness-plugins/audit/gov-vuln-db-server-round3-verdict-2026-12-06]]
- 域内索引目录:[[harness-plugins/vuln-db-server/decisions/README]](vuln-db-server 域 ADR 索引;本页 ADR-027 已收录为其中一行);域外对照 [[ccoe-agent/adr/README]](ccoe-agent 域索引,两域互不混档)

## 附:遗物清场执行(2026-12-11)

> **本节性质**:ADR-027 正文(裁定 / 落地 / 验收 / 边界 / open 项)**一字未改**;本节只追加遗物清场的执行回执。
> **执行面**:`lan-linux`,仓 `/home/ray/repos/vuln-db-server`,分支 `feat/loco`。

### 一、owner 裁定原文三条

1. **`/home` 字面 0 处不是硬要求** —— 验收门 = `env_file` / secrets / data 面的 `/home` 归零;`build.context` 一处无害;**不追 registry 化**(P3 双轨不倒逼单仓);判例 `46a9486`(撤 GHCR、镜像一律本机构建)成立。
2. **airflow 遗物清**:归档后删。
3. **decisions 索引页**:批。

### 二、已删(不可逆动作,已推送)

| 对象 | 动作 |
|---|---|
| 卷 `vuln-db_airflow_logs` | 删除;删前实测**零容器引用**(含 `exited`) |
| `airflow/dags/` **12 件** | 删除(含此前偏差 1 已更正的 12 数目) |
| `docker/Dockerfile.airflow` | 删除 |
| `docker/requirements.txt` | 删除 |

- commit **`fd6676d`** 已推 origin **`feat/loco`**。
- 上述对象删前**均已归档**(见 §四)。

### 三、未删(红门 · 待 owner 裁)

- 卷 **`vuln-db_airflow_postgres_data`**:**未删**。
- 冲突证据:实测 `vuln-db-postgres-1` 以 **rw** 挂 `/var/lib/postgresql/data`,即**现网元库**。
- owner「清两卷」口径与此冲突 ⇒ **按红线停手,不擅动**。
- **处置原则(判例级)**:**owner 裁定与现场证据冲突时,按红线停手报 commander,不按裁定的字面执行。** 数据面不可逆动作遇现场反证,先停不先做。

### 四、归档件(`/srv/pier-residue/`)

| 归档件 | sha256 | 条目数 |
|---|---|---|
| `vuln-db_airflow_logs-20261210T200318Z.tar.gz` | `f8e3181ccad19edcf8b45ebc0dc481d35ffbbd4afd361314da41e66653ed2631` | 84 |
| `vuln-db_airflow_postgres_data-20261210T200318Z.tar.gz` | `78270af3eae8bc55f3c8ca1c971098575de6b58d8031b79a5a98721edf832ce3` | 1561 |

- `/srv/pier-residue/MANIFEST` 本轮**新建**。
- **口径警示**:`postgres_data` 那份是**运行中 `:ro` 热拷**,**跨文件非事务一致**,**只作留证,不可当可恢复备份**。

### 五、存档件处置(`docker-compose.airflow.deprecated.yml`)

- 文件**保留**;头注**追加**「回滚面失效声明」:`airflow/dags/` / `Dockerfile.airflow` / `requirements.txt` 已清,**原 `rollback: up -d` 已不可执行**。
- **原头注一字未改**(只追加,不覆盖)。
- 事实口径:§一「回滚形保留」的**可执行性已失效**,该文件现仅存**文档史料价值**;ADR-027 主裁定(真源 2 服务)不受影响。

### 六、验证

| 项 | 结果 |
|---|---|
| `system-lint` | 13 项检查 **0 findings**,EXIT=0 |
| `compose config --services` | 仍 **2 项**(`postgres` / `vuln-db`) |
| 两容器 | **未重启**:Up **40h** / **6d** healthy |
| graph health | **40 边**,**STALE 17→9**,仍 **exit=1**(删档副作用) |

- **遗留待裁**:边表有 **12 条悬空边**指向已删 DAG 源,是否修剪**待 owner 裁**;`health` 只判新旧**不判存在性**。

### 七、判例沉淀(3 条)

1. **owner 裁定与现场证据冲突时,按红线停手报 commander,不按裁定的字面执行** —— 本例:裁定说清两卷,证据说其中一卷是现网元库。
2. **`git add -A` 在含 `.env.bak` 的工作区等于凭据外泄** —— 脏工作区清理必须**定向 add**,`.env*` 靠 `.gitignore` 收口。
3. **删源件会让 graph 面 STALE 变化且产生悬空边** —— `health` 只判新旧不判存在性,**删档类变更后必须核对边表是否指向已删源**。
