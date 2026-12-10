---
name: day-2026-12-10-r8-pier-api-closeout
title: Pier API 贯通战役收官报告(2026-12-10 · R8)
status: closed
date: 2026-12-10
tags: [report, ccoe-agent, pier, api, vault, closeout]
---

# Pier API 贯通战役收官报告(2026-12-10 · R8)

> **口径**:本报告只做**归档与索引**,不重复快照内容、不复述值。凭据面**只出现键名与长度**(`pier_api_token`,**48 chars**);快照只给**路径 + sha256**。
> **事实来源**:owner / commander 2026-12-10 亲核 + operator 实测快照;curator 本面无仓访问、未复跑。

## 1. 结论

- Pier **联邦 API 已贯通**:认证头形 **`X-Pier-Peer-Token`**,`stacks / projects / servers / domains` **四端点全 200**;该令牌**管理员等效**。
- **`pier-map` stack running**,元数据可读、可经 API 管理(写面能力见 §5)。
- 今日战役链(跨机取键 → 头形纠错 → 工具化)**收官**;余项全部转入 §6 待验清单。

## 2. 凭据面

**两套认证并存,别混谈**:

| 面 | 形 |
| --- | --- |
| 面板 UI | 登录页 + 用户名 + **TOTP → session cookie** |
| API | 联邦对等令牌头 **`X-Pier-Peer-Token`** |

- 键:`pier_api_token`,**48 chars**,值零回显;**权限档 = 管理员等效**(泄漏面最高档 ⇒ 只从金库取、只经 env/内存传)。
- 位置:值只在 **lan-win 金库**;**mac 侧缺位**。
- mac 补录被**写冻结**阻塞:3 枚 age recipients × 写入器硬编码单 `--age`(`agent/lib/vault-core.ts:287`)× `saveVaultEntries` 多接收者拒写闸(`VaultMultiRecipientWriteBlocked`)。⇒ **补录前必须先修多 recipient 写入器**;不得删闸 / 绕闸(判例 #129)。
- 收件人面复现形:`grep -o 'age1[a-z0-9]*' ~/.ccoe/vault.yaml | sort -u | wc -l` → **3**;`grep -c 'ENC\['` → **92**。

## 3. 通道修复史(三轮,一句话一轮)

| 轮 | 症状 → 正解 | 判例 |
| --- | --- | --- |
| 1 | `hc run` 0.1.23 **无 `--env`**,写了就把 `--env` 当程序名(`spawn_failed: cannot start "--env"`)→ env 由 `/usr/bin/env` 在**程序位之后**传 | #126 |
| 2 | 本 dev 实例**不热载 `.ts`**(进程 12:44:52 起 / commit b9f049a 12:46:37 落 / 此后三轮旧 argv 逐字节相同)→ 改 `.ts` 必须重启 dev;`.md` 即时生效 | 补记(#95) |
| 3 | 录入台依赖 **env + TTY + `npx tsx`** 三件套(`node --experimental-strip-types` 不认 `.ts` 相对 import) | #127 |

- 代价:三轮修复期间,面板**一次性令牌**差点因关页永久丢失 ⇒ 立「落点先于生成」(#131)。

## 4. 误判与撤回(如实记,不美化)

1. **令牌曾被判死**。依据两处都错:①那张 `api_tokens` 表管的是 `pier_npm_`(npm / CI / 外部集成)那条通道,联邦令牌走 `peer_grants` 一线 —— **表行数 ≠ 另条通道的能力**(#132);②「13 种标准头 × 2 端点全 401」是**假全覆盖**,漏了**产品自定义头族**,而 `X-Pier-Peer-Token` 就是唯一正解 —— **401 不证凭据无效**(#130)。判死结论已撤回。
2. **收件人面曾按单行回显判为「单收件人」**:实为 **3 枚 + 写冻结** —— **回显 ≠ 集合**(#128);错读数已在 ADR-0011 §八 留沿革。
3. **一次性显示窗口**:生成即不可再取,本轮为它耗掉三轮通道修复(#131)。
4. **纪律事故**:operator 调头名矩阵时,**调试标签把令牌前 11 字符带进了 transcript**(未落文件、未进远端日志、值本体未出)。
   - 定性:属 #72 族 —— **调试标签 / 矩阵行标签也是输出面**。
   - 处置:该值**本身仍有效**(§1),但因前缀已进 transcript,按**已污染**对待:**轮换 / 重发前不得在新面复用**;**重发时一并轮换**。
   > 口径校正:本次指令原文沿用判死期的「值已判死」说法,与本轮「联邦令牌有效」结论冲突;本报告按**「有效但已污染」**记,避免双重错事实。
- **共性**:#1 与 #2 同源 —— **取错面**。行动口径:判「没有 / 无效」前先答「查的是哪张表 / 哪个面,它管的是哪条通道」。

## 5. 新资产

### 5.1 `pier_api` 工具(**已入库未生效**)

| 文件 | 角色 |
| --- | --- |
| `agent/lib/pier-core.ts` | 核心(头形、端点、状态回执) |
| `agent/lib/pier-core.test.ts` | 单测 |
| `agent/subagents/operator/tools/pier_api.ts` | 工具面 |

- **action**:`list-stacks` / `create-stack` / `redeploy` / `status` / `domains`
- **写面闸**:必须 **`confirm: true`** 才执行;留痕到 `agent/memory/cloud-audit/`
- **状态**:**已入库未生效,需 dev 重启**(依据 补记(#95))。
- **同批待重启**:`vault_set` 的 `/usr/bin/env` 修复。

### 5.2 快照(已核)

- 路径:`agent/memory/pier-api/pier-map-metadata-2026-12-10.json`
- **3010 B** · sha256 `8a1d7538…92dad` · 权限 **600**
- 结构键:`{fetched_at, endpoint, token_source, auth, http_status, counts, stacks, pier_map, projects, servers, domains}`
- 摘要:`counts = {stacks:1, projects:0, servers:1, domains:0}`;`http_status` **五路全 200**;`pier_map = {name: pier-map, status: running}`;`token_source = "lan-win sops(值零回显)"`

### 5.3 `pier-map` 运行态(operator 实测)

| 项 | 值 |
| --- | --- |
| service id | `9715638f-c94e-4d56-93ef-31b86f785d50` |
| 端口 | `0.0.0.0:8099:80` |
| 镜像/命令 | `caddy:2-alpine`(`file-server --root /srv --listen :80`) |
| 卷 | `/opt/pier/data/pier-map:/srv:ro` |
| healthcheck | `wget -qO- http://127.0.0.1/asset-map.json`(30s / 5s / 3 次 / 5s) |
| label | `pier.service=map` · `pier.service.id=同上` · `pier.catalog.id=docker-compose` · `pier.managed=true` |
| `created_at` | `2026-12-10T12:27:11` |
| `updated_at` | **该端点不返回(端点不提供,不是缺失)** |

### 5.4 API 路径事实(实测)

- 前缀 **`/api/v1`**;裸 `/stacks` `/projects` 是 Web 路由 → **303 到 `/login`**。
- 单栈**只能按 id 取**:`/stacks/pier-map` → **404**。
- `/stacks/{id}/{yaml,compose,services,containers}` **均 404**;compose 原文在**详情对象的 `yaml` 字段**。
- `OPTIONS` 探出的写面:`GET/POST /api/v1/stacks` · `GET/PUT/DELETE /api/v1/stacks/{id}` · **`POST /api/v1/stacks/{id}/deploy`**(redeploy 面) · `GET/POST /api/v1/domains`。
- `/stacks/{id}/redeploy|restart` → **404**(名字不同:redeploy 能力的端点叫 **`deploy`**)。
- 建栈 body 负控:必填 **`{name, yaml}`**(422 逐步确认)。

## 6. 待验清单(重要,不得漏)

| # | 项 | 现状 | 判定点 |
| --- | --- | --- | --- |
| 1 | `POST /api/v1/stacks/{id}/deploy` | **只验了路由/方法存在** | body 形态与真实 redeploy **未执行**;owner 首次 `confirm=true` 时确认 |
| 2 | `create-stack` | 只做**负控**(422 确认必填字段) | **未真建栈** |
| 3 | mac 金库**多 recipient 写入器** | 未修 | ADR-0011 §5 backlog;修好前 mac 侧任何写都不通 |
| 4 | lan-win `ccoe` CLI | `secrets get` / `list` / `decrypt` **全废** | 读取面只剩 `sops -d --extract` |

- 另:dev 重启后需复验 `pier_api` 与 `vault_set` **两条**真链路(写冻结与热载不互相归因)。

## 7. 交叉引用

| 类型 | 位置 |
| --- | --- |
| ADR(结构缺口 + 写冻结 + backlog) | [[ccoe-agent/adr/adr-0011-cross-machine-vault-import]](§5 事实/后果、§八 修订) |
| 环境事实 + 索引 | [[ccoe-agent/research/pier-vault-index]] |
| 判例 | [[herdr-ccoe/reference/case-ledger]] #126 · #127 · #128 · #129 · #130 · #131 · #132 + 补记(#95) |
| 架构宪法 | [[ccoe-agent/adr/adr-0004-vault-three-pillars]] · [[ccoe-agent/adr/adr-0005-keeper-subagent]] |
| 键登记 | [[ai-ccoe/inventory/secrets]] |
| 快照 | `agent/memory/pier-api/pier-map-metadata-2026-12-10.json`(3010 B / sha256 `8a1d7538…92dad` / 600) |
| 战役过程 | [[ccoe-agent/devlog]] R8 正段 + 补记 + 二次勘误 |

## 8. 边界

- 本报告**不含任何值**:只键名 + 长度(48 chars)。
- 快照只引**路径 + sha256 + 字段摘要**,不抄内容(重复即增泄漏面)。
- 未改源码、未动快照;`pier_api` / `vault_set` 的生效判定挂在 **dev 重启**上(§5.1)。
