---
adr: true
title: infisical-experiment-stage1
status: accepted
date: 2026-12-08
tags: [decision, adr, vault, infisical, experiment]
---

# infisical-experiment-stage1(自托管 Infisical 第 1 段试验立项)

## 背景

迁移收官(2026-12-08,见 [[decision-0026]])后恢复金库线:在 lan-linux2 上以自托管形部署 Infisical,作为"新金库第 1 段"试验面。

[[decision-0006]](2026-12-03)裁定金库形态维持 SOPS+age,并明确否决当期的服务器型方案(OpenBao/Infisical/Vault),同时留了三条迁移触发器(决策 4):①需要短期动态凭据(TTL token、按会话发云密钥);②需要按路径 ACL(agent 只能取某几组);③出现第二个操作者。[[decision-0021]] 备选段重申该裁定"免重考,触发器未满足"。

本次立项的性质因此必须写清:**这是对 0006 决策 4 触发器的实证评估,不是对 0006 的推翻,也不是金库迁移的开工令。**

## 决策

1. **试验非替换**。SOPS+age(`~/.ccoe` 单文件 vault.yaml + age 身份链)仍是唯一现役凭据源,本试验期内不动、不迁、不并行双写。Infisical 是新增的并行试验面,试验失败/否决时直接下掉,现役面零回滚成本。
2. **试验目标 = 三项能力实证**,逐项对应 0006 决策 4 的触发器:
   - 自托管多租户(项目/环境/机器身份分层是否可用、是否值这份运维代价);
   - 动态凭据(TTL token / 按会话签发是否落地可用);
   - 按路径 ACL(agent 只能取某几组凭据,是否比现役 grant/secrets set 面更细)。
3. **试验结论出来才谈是否重开 [[decision-0006]]**。结论形:三项能力逐项"满足/不满足触发器 + 代价(运维/备份/secret zero 存放)";若不满足,本 ADR 记为否决性结论并下掉实例,0006 维持不动。
4. **部署位**:lan-linux2 的 `/opt/infisical`,compose 形(backend `infisical/infisical:v0.167.23` + `postgres:16.16-alpine` + `redis:7.4.12-alpine`,双 volume `pg_data`/`redis_data`),绑定 `100.64.0.5:8080`(仅 tailnet IP,不暴露 0.0.0.0)。
5. **secret zero 纪律**:Infisical 自身的 `ENCRYPTION_KEY`/`AUTH_SECRET` 是新的根秘密链,其留档只经现役金库(`grant`/`secrets set`,隐藏输入),不进 git、不进明文文件、不回显值。

## 实施状态(滚动)

- 2026-12-08:`/opt/infisical` 的 compose 与 `.env` 已就位(键齐:ENCRYPTION_KEY/AUTH_SECRET/DB_*/REDIS_URL/SITE_URL,均非空),`docker compose config -q` 通过;但**镜像两次拉取失败**(docker hub 大层 TLS handshake timeout),从未成功启动过——零容器、零 volume、无 DB 迁移痕迹。阻塞项=镜像落地(后台长超时重试 + 从可拉取舰队机 `docker save | ssh | docker load` 平移)。
- 8080 空闲,与 brain:3000 / rustfs:9000-9001 / caddy:80:2019 不冲突;资源面充裕(848G 磁盘空闲、14Gi 可用内存)。

## 备选方案

- **直接改 0006 为迁移开工**:否——三项触发器仍是"待实证"而非"已满足",先验再裁,避免运维代价先付。
- **配 registry mirror / 改 dockerd 以解拉取**:否——会重启 docker daemon,冲击同机 pin 面(brain / rustfs / fleet-proxy),代价与收益不配;改走镜像平移。
- **同机再起 Mongo 栈(0006 原文所述形态)**:不必——现版本 compose 只需 PG + Redis,按实测形不按旧文描述。

## 后果

- 正向:触发器从"纸面三条"变成可实测三问;试验面隔离在单机单 compose,失败成本=一次 down。
- 负向/挂账:新增一个 7×24 服务面(备份、升级、secret zero 轮换都在待建清单);试验期内**两套凭据面并存**,须守"现役只读、试验只试验"的纪律,不出现双写。
- 收口条件:三项能力结论落纸 → 重开 0006 或不重开(二选一),不留中间态。

## 实施状态补充(2026-12-08 09:41Z,第 1 段已起)

三镜像齐备后 `compose up -d` 成功,**实证 running**:

- `infisical-backend v0.167.23` / `infisical-db (postgres:16.16-alpine)` / `infisical-redis (redis:7.4.12-alpine)` 全 running,restart=0(57s 与 2m8s 两次取样)。
- 监听仅 `100.64.0.5:8080`(`0.0.0.0:8080` 暴露计数 0);`/api/status` 200 `{"message":"Ok","redisConfigured":true}`。
- PG 初始化完成、迁移跑完:public schema **801 表**,`infisical_pg_data` 159M。
- 镜像落地路径:backend 一次成功(digest `5d634283…`);postgres 首轮 600s 超时 → 断点续传 2m28s 成功(digest `a0aa83bb…`)。**未改 daemon.json、未重启 docker**,同机 pin 面零影响。
- 资源:backend 1.04GiB / 15.35GiB;磁盘 845G 可用。
- 非致命:`emailConfigured:false`(SMTP 未配,587 ECONNREFUSED);`inviteOnlySignup:true`(首启 bootstrap 需写操作,待 owner 定口径)。

### 风险登记:ENCRYPTION_KEY 形态偏差

现值形态 = **base64(32B / 44 字符)**;上游文档口径 = **16-byte hex(32 字符)**。v0.167.23 接受并正常初始化 crypto 模块,但:

- 跨版本升级若收紧校验,会**直接阻断启动**;
- 轮换该键会使既有密文不可解(**不可逆**)。

处理原则:升级前先复核该键形态;不擅自轮换。此条同时建议记入金库对应条目 note(金库写需 owner 批)。

### 待办(阻塞下一步)

1. 首启 bootstrap(建管理员账号/首个 org)——写操作,待 owner 口径。完成后才能做 ENCRYPTION_KEY/AUTH_SECRET 的端到端加解密往返验证(boot 级 ok 已验)。
2. SMTP 配置(若要邀请/告警邮件),值从现役金库取。
3. 对外暴露面维持 tailnet-only;域名化/证书/反代另立单。



## 试验观察面(2026-12-08 日间轮;owner 评价 + 本轮实测体验)

> 本节只记**观察**,不改本 ADR 的 decision 段与 0006 的状态;三条触发器的结论仍待逐项落纸。

### owner 原话(要点)

「商业化气息太浓,没有 HashiCorp Vault 好用。」—— 评的是**产品形态**,不是我们的用法错误。

### 支撑该判断的实测证据(本轮亲测)

1. **路径级 ACL / 角色 / IP 白名单被 plan 卡在社区版之外**:项目级成员只有粗粒度角色(admin / member 等),路径条件、时间条件、IP 白名单属企业面 ⇒ 直接对应 0006 触发器②(按路径 ACL)在社区版**不成立**。
2. **API 面版本混杂、死路由多**:v1/v2/v3 并存且大量 404/500 —— `/api/v2/workspaces`、`/api/v3/projects`、`/api/v1/workspace/{id}/environments` 均死;建项目实际在 `/api/v1/projects`(`POST /api/v1/workspace` 404),而文档侧多处指向 workspace;`DELETE /api/v3/secrets/raw/{name}` query 形 422,必须走 batch body 形。
3. **登录形混乱**:username 与 email 两条登录面并存;UCS 只吃驼峰 `clientId/clientSecret`(snake_case 422)。
4. **机器身份只有 UCS 一条可用道**:K8s / GCP / Azure / AWS / OIDC Auth 全属企业面或无对应身份面;SSO / LDAP / SCIM 同理 —— 排除表已写进 `app/agent/lib/infisical-core.ts` 文件头,防止后来人重复评估。

判读:**「核心能力留企业版」的形态明确**。社区版实际可用面 ≈ 「多项目多环境的静态密钥存储 + 一条 UCS 机器身份」,比现役 SOPS 多出的主要是**分发便利**,而不是 0006 触发器要的「动态凭据 / 细粒度 ACL」。

### 换底的架构冗余(本试验的实际收获之一)

- **SOPS 唯一真源,Infisical 只是分发副本** ⇒ 换底成本被压到「重写 API 层」:34 键同步逻辑、8 个工具面、cron 全复用。
- 接缝已经是对的:`ccoe_cli/src/core/infisical-sync.ts` 里**纯逻辑**(键表 / 读取作用域 / `buildSyncDiff` / diff 面)与**传输面**(token 解析 / apply / prune)分离 —— 换后端只替换传输面那几个函数 + `infisical-core` 的 API 层。
- 这也正是 sync-infisical「案 2」的价值:**它验证的是「单向幂等同步」这个与后端无关的机制**,不是验证 Infisical 这个产品。

### 挂账:HashiCorp Vault 自托管作为替代(未立项、不预研、不排期)

- 依据(t3x 侧记录):Vault community(MPL)单机够用;**KV v2 引擎 + AppRole 机器身份 + policy ACL 均在社区版**,恰好补上 Infisical 社区版的三个短板(路径级 ACL / 机器身份单一 / API 面混乱)。
- 触发条件:**owner 表态要换时再立项**。本 ADR 不做任何动作。

## 实施状态(第 2 段,2026-12-08 日间轮)

- bootstrap 完成(前节待办①已闭环);项目 `ccoe`(slug `ccoe-main`,id `7f2cec79-9720-43e5-8f10-280e98933686`)按 **API 原生形**重建(3 env + 3 root folder + membership),当初的 DB 手工行已清(根因 = 缺 project 级 membership 行 + 缺 env root folder);全库备份 `/opt/infisical/backup/infisical-full-20261208-122407.sql.gz`(193513B)。
- 分发副本:**SOPS 53 键 = 迁出 34(33 SOPS + `rdg_api_key` 文件) + 留守 20**,逐键长度对拍 `match 34 / mismatch 0`,幂等复跑 `updated=34`;`--env` 口径 = **prod**(生产在役凭据不放 dev)。
- 域名:`infisical.ts.d3fend.cn` 提级(headscale extra-records 热载 + fleet-proxy 反代 `100.64.0.5:8080`,**零重启**;实探 200 / 23472),登记面 domain 已入册。
- 同步器:`ccoe vault sync-infisical` 三档(dry-run diff 面 / apply 幂等 / prune 显式)已落并经真跑验收;`rdg_api_key` 归 `unmanaged` 类(永不被 prune)。
- 仍挂:SMTP 未配;`ENCRYPTION_KEY` 形态偏差未处置(升级前必复核);对外暴露维持 tailnet-only + 反代域名。



### 挂账补充 · Vault 的 TS 生态道(2026-12-08,owner 供线;并入上面「试验观察面 → 挂账」节,同样**不立项**)

- 情报:hashicorp 官方有 **vault-client-typescript**(`github.com/hashicorp/vault-client-typescript`,**MPL-2.0**),仍在维护但活跃度一般、star 少;官方主力是 **Go / Python SDK**,TS 属**二线维护**。
- 对换底评估的实际影响:若走 Vault,TS 侧有官方 SDK 可用但**成熟度一般**;真正的备选是**直接打 HTTP API** —— Vault 的 REST 面非常稳定,**KV v2 就是 CRUD**,而我们 `infisical-core` 这种**薄 HTTP 层**的写法可以平移,**不强依赖 SDK**。
- 判读:换底成本清单里「SDK 成熟度」这一项**不构成阻塞** —— 主路 = 薄 HTTP 层 + REST,SDK 只当作可选项(有则用、无则自己封一层)。这也反向印证了当前的接缝设计是对的:把能力压在 **API 层**而不是某个客户端库上,换底才是「重写传输面几个函数」而不是「换一套依赖生态」。
- 状态:仍为**未立项 / 不预研 / 不排期**,触发条件 = owner 表态。



### 勘误 · Vault 许可证口径更正(2026-12-08,以 blob 级实读为准)

- **上文「试验观察面 → 挂账」节里写的「Vault community(MPL)单机够用」应读作本勘误**:Vault 自 **1.15.0** 起为 **BUSL-1.1**(Business Source License),**不是 MPL-2.0**。
- 证据:`github.com/hashicorp/vault` 主分支 `LICENSE`(blob `9017076a38c3`,92 行)——`Licensor: International Business Machines Corporation (IBM)`、`Licensed Work: Vault Version 1.15.0 or later`、`Change License: MPL 2.0`、`Change Date: Four years from the date the Licensed Work is published`。
- Additional Use Grant(原文要点):允许 production use,前提是不将 Vault 作为托管/嵌入形态提供给第三方与 IBM 付费版竞争;并明写 `Hosting or using the Licensed Work(s) for internal purposes within an organization is not considered a competitive offering`。
- 三条判读(定稿):
  1. **内部自托管被覆盖**——单 org 内部凭据面、不对外卖托管 ⇒ 落在 Grant 内,合规可用;
  2. **它不是 OSI 开源许可**——不得对外宣称「开源 / MPL-2.0」;
  3. **产品形态红线**——将来若把 Vault 嵌进对外产品/托管服务即触发商业许可;另「四年 Change Date」意味着 1.15+ 任何版本都需等四年才转 MPL。
- 处理方式说明:本 ADR 为共享文档且仍在滚动更新,故以**勘误节**而非改写原行方式更正(保留口径变迁轨迹,避免整篇重写带来的覆盖风险);**冲突时以本节为准**。



### 指针 · Vault 转换预研(2026-12-08 立项预研,结论=暂缓)

- 完整预研与决策卡:[[research-vault-conversion-2026-12-08]](`herdr-ccoe/research/`)。
- 结论:**暂缓迁移**;保持 Infisical 作分发副本;任一触发即重开此案:
  - **T1** 第二个操作者出现(0006 触发器③)
  - **T2** 需要短期/动态凭据(AWS STS 或 DB 临时账号;0006 触发器①)
  - **T3** 需要「按路径 + 按来源 IP」双重最小权限(0006 触发器②)
  - **T4** Infisical 社区版升级受阻,或 `ENCRYPTION_KEY` 形态成为升级硬红线
  - **T5** 单机依赖风险不可接受 —— 注意:**BUSL 版 Vault 也需 3 节点才谈容错**,届时成本按三节点计
- 两条高价值事实(预研实取):**KV v2 API = 标准 REST CRUD**(薄 HTTP 层可行,不需 SDK);**AppRole `secret_id_bound_cidrs` / `token_bound_cidrs` 在 BUSL/社区版即存在**(源码 `builtin/credential/approle/path_role.go` L67/L468 双证)——这正是 Infisical 需企业版才给的 IP 白名单。
- 许可口径以本笔记「勘误」节为准:BUSL-1.1,非 MPL-2.0。



## 收官(2026-12-08 当日收口)

### 结论

**Vault 上线 + Infisical 退役 + 回滚道保留**,一天内走完“评价→预研→部署→34 键平移→副本退役”的整个换底周期。

1. **Vault 已上线**:`hashicorp/vault:1.21.4`(BUSL-1.1,内部自用)/ raft 单机 / tailnet-only(`100.64.0.5:18200` + cluster `18201`)/ KV v2 装 **34 键**(33 SYNC_KEYS + `rdg_api_key`,逐键长度对拍 0 mismatch)/ AppRole `eve-ccoe-automation`(policy `vault-sync`,双向 CIDR 实测生效)/ 审计 file 已挂。
2. **unseal 采案 A**:Shamir 5/3,5 分片与初始 root 全入金库(`vault_unseal_keys_1..5`)⇒ **完全无人值守自愈**(重启后可由脚本从金库取 3 份解封);代价 = **金库失 = Vault 失**(见 [[research-vault-conversion-2026-12-08]] 风险登记页眉)。
3. **root 不留活**:初始 root 已 `revoke-self`(同 token 再打 403);金库 `vault_root_token` 已删;灾难恢复口 = `generate-root`(需 3/5 分片)。
4. **Infisical 已退役**:`docker compose stop`(**只停不删**)——卷 `infisical_pg_data`/`infisical_redis_data`、镜像、最后全库备份(`/opt/infisical/backup/infisical-full-20261208-122407.sql.gz`,193513B)全留;登记面标 `retired: true`。
5. **回滚道保留且已验证**:`ccoe secrets sync-infisical --dry-run` 实测可用(Infisical 面传输道未拆);回滚 = `cd /opt/infisical && docker compose start`(或按备份恢复)。fleet-proxy 的 infisical site block 同时保留 ⇒ 域名面 502 为**预期态**。

### 三条触发器的状态更新(对应上文「决策」厘 2,**按本 ADR 自身编号**:①动态凭据 ②按路径 ACL ③第二个操作者)

| # | 触发器 | 今日状态 |
|---|---|---|
| ① | 动态凭据(TTL token / 按会话发云密钥) | **能力有、未启用**:Vault 的 database secrets engine 与 AWS STS 均可发短期凭据;但当前无真实需求(仍是静态密钥 + 34 键分发),不启用 |
| ② | 按路径 ACL | **已覆盖并实测**:policy `secret/data/*` glob + AppRole `secret_id_bound_cidrs`/`token_bound_cidrs`;双向 CIDR 实测(非白名单源地址 → `unauthorized by CIDR`)。**此项在 Vault 社区/BUSL 版即具备,而 Infisical 将此归企业版** —— 这是本次换底最实际的收益 |
| ③ | 第二个操作者 | **未触发**(仍单操作者);但 Vault 已具备按人授权面(policy + role),需要时可直接落 |

### 对 [[decision-0006]] 的影响(建议,待 owner 定)

今天是**分发副本换底完成**,不是推翻 0006 的三条触发器逻辑:**SOPS+age 仍是唯一真源**,变的只是“副本后端”(Infisical → Vault)。因此建议:**不重开 0006**,但在 0006 补一行“分发副本后端 = Vault(2026-12-08)”,保持真源裁定与副本实现分开记账。

### 误差与边界(与风险登记同源,不重复正文)

- 单机 raft **容错 0**:可靠性全压在周快照 + 外拉 rustfs + 季度恢复演练(首次演练安排部署后一周内)。
- **无 auto-unseal**:重启需解封,但分片在金库 ⇒ 可脚本化(无人值守);该自动化脚本尚未写,属排队项。
- `saveVaultEntries` 写盘期间有 `plain-<pid>.yaml` 短暂窗口(库既有行为);`ccoe secrets` 缺 `delete`/`list` 子命令。
- 反代为整站透传(域名仅解析到 tailnet IP,非公网暴露)。
