---
name: pier-vault-index
title: Pier API 环境事实 + vault/pier 索引交叉引用(2026-12-10)
status: active
date: 2026-12-10
tags: [research, index, pier, vault, ccoe-agent, cross-reference]
---

# Pier API 环境事实 + vault/pier 索引交叉引用

> **口径**:本页两段职责 —— ①**环境事实**(以后查现成);②**索引**(vault 面 / pier 面 / 判例面的交叉引用表,避免同一个事实散落三处)。
> **事实来源**:commander 2026-12-10 亲核实测(含命令与原文片段);curator 本面无仓访问、未复跑 —— 凡未复跑者在分栏中注明。
> **零值纪律**:本页只记**键名 + 长度 + 公钥前缀**,不记任何值(接 #72 / #76)。
> **纠错记录**:本页 2026-12-10 修订一次 —— 初版曾据 `vault_status` 单行回显写「单收件人」,实为 **3 枚**;详见 §三 3.2 与判例 `vault/status_single_line_is_not_recipient_set`。

## 一、Pier 服务环境事实(2026-12-10)

| 项 | 事实 |
| --- | --- |
| 宿主 | **lan-linux**(tailscale `100.64.0.4`) |
| TLS | **自签证书** |
| 面板端口 | **8000** |
| 域名 | **pier.ts.d3fend.cn** |
| API base | **`/api/v1`** |
| `GET /api/v1/projects`(无 token) | **401** `{"error":"Unauthorized"}` |
| `/api/projects` / `/api/health` | **404** |
| `/projects` | **303** |
| 面板认证形 | **登录页 + 用户名密码 + TOTP → session cookie**(不是 token 直入) |
| `/api/v1/auth/login`(GET) | **405** |

**判读纪律(照这些码不要推过头)**

1. **401 不证 handler 存在**(#112),也**不证凭据有效与否** —— 今日实测:`GET /api/v1/projects` **带 token 与不带 token 同为 401**(13 种头名 × 2 个域名端点全 401)⇒ 401 在这条路径上是**统一鉴别门**,不是「token 错」的判据。
2. **`/api/v1` 才是 API 面**:`/api/projects`、`/api/health` 的 404 是路径缺 `/v1` 段;**`/projects` 的 303** 是跳转形(登录跳),同样不证 handler。
3. **自签 TLS** ⇒ 探活要么带 `--resolve`,要么 `-k`;不带 SNI 打到 https 会得 `000`,那是**探法缺 SNI** 不是链路故障(接 #113 附带)。

**与既有 pier 研究的一处待对拍**:[[work/ccere-agent/research-pier-paas]] 研究时(同日更早)记「面板默认 8443 / 8443 被 coolify 占 / 8000=coolify 面板(将废)」;今日实测**面板在 8000** ⇒ 两种解释:**(a)** coolify 已让位、Pier 接管 8000;**(b)** 研究笔记写的是安装前拓扑。按 #55 先判「同一改造半途」、不判「两套设计」;对拍判据 = 该机 8000 进程归属 + `/opt/pier/.env` 面板段端口。**本页不改那份研究笔记**(非本域,只引用)。

## 二、`ccoe` CLI 的机器面(实测)

**lan-win PowerShell:有,但残缺**

| 动词 | 实测 |
| --- | --- |
| `ccoe secrets get` | **`Unknown command get`** |
| `ccoe secrets list` / `ccoe secrets decrypt` | **`NOT_IMPLEMENTED`** |
| npm shim `ccoe.cmd` | 指向**已不存在**的 `D:\repos\herdr-ccoe\cli\dist\cli.js`(仓已改名 `ccoe_cli`)⇒ **shim 是死的** |
| 能跑的真二进制 | `ccoe_cli\dist\ccoe.exe` |

⇒ **lan-win 侧金库读取面只剩 sops 直读**:

```powershell
sops -d --extract '["pier_api_token"]' C:\Users\ray\.ccoe\vault.yaml
```

**mac:无 `ccoe` 命令** ⇒ 任何「让对端自己 `ccoe secrets set` / `get` 一下」的派单都不成立(与 #91「内网/默认可用是待验断言」同族)。

## 三、键面与 mac 金库写面(零值)

### 3.1 `pier_api_token`:键名与长度

- **键名**:**`pier_api_token`**(小写 + 下划线,名形符合 `vault_set` 入参 schema `^[a-z][a-z0-9_]{2,47}$`)
- **长度**:**48 chars**;值零回显
- **录入面**:首次入 **lan-win**(`ccoe secrets set`,**local scope**)
- **登记面**:已在 [[ai-ccoe/inventory/secrets]] 同日「补记·2026-12-10」段登记(含接收人面勘误)

### 3.2 mac 金库写冻结(2026-12-10 实测,可复现)

| 项 | 读数 | 取数形 |
| --- | --- | --- |
| age recipients | **3 枚**(`age1ezhu3…` / `age1kxhhr…` / `age1wsgck…`,只记前缀) | `grep -o 'age1[a-z0-9]*' ~/.ccoe/vault.yaml \| sort -u \| wc -l` → **3** |
| 数据键 | **92** | `grep -c 'ENC\['` → **92** |
| 写入器 | 硬编码**单 `--age`** | `agent/lib/vault-core.ts:287` |
| 前置闸 | `countSopsAgeRecipients > 1` → 抛 `VaultMultiRecipientWriteBlocked` | `saveVaultEntries` 前置 |

⇒ **3 枚 × 单 `--age` × >1 拒写闸 = mac 金库整体写冻结(任何键)**;fail-closed,盘面零改动。**不是 2026-12-10 引入的偏差**,是既有结构态。

- 回执口径:「被闸拒 + 盘面零改动」。原文:「拒写:/Users/ray/.ccoe/vault.yaml 的 sops 元数据含 3 枚 age recipients,本写入形只有单个 --age;重写会把 3 枚塌回 1 枚且不报错(盘面未改)」
- 唯一正解:**补多 recipient 写入器**(闸保留);不得删阑/放宽闸。

### 3.3 `pier_api_token` 判死(不建议按 `/api/v1` 用途重发)

| # | 证据 |
| --- | --- |
| 1 | `pier.db` 只读直查 `api_tokens` **count = 0**(库在 `20261210` 重建,台账清空) |
| 2 | 面板认证 = 登录页 + 用户名密码 + **TOTP → session cookie**;`/api/v1/auth/login` **GET = 405** |
| 3 | token 家族是 **`pier_npm_` 前缀**(UI 文案:Bearer tokens for the npm registry, CI runners, and external integrations) |
| 4 | `GET /api/v1/projects` **带 token 与不带 token 同为 401**(13 种头名 × 2 个域名端点全 401) |
| 5 | lan-win `vault.yaml.bak-20261208` / `.stale-mirror-20261208` 里**该键不存在** |

⇒ **判死**:该值**不可用于 `/api/v1`**;**重发前先定用途**(若用途是 npm registry / CI / external integration,那 `pier_npm_` 家族才是对的口);重发时**一并轮换**(理由见 devlog 同日事故)。

## 四、跨机取键:现状与用法

- **无解的部分**:存量 `vault_sync` 只有「本机 SOPS → Vault KV」单向,无远端机 → 本机 SOPS 的拉取面。结构诊断与 backlog 见 [[ccoe-agent/adr/adr-0011-cross-machine-vault-import]]。
- **现在能用的形**(stdin 导入,零临时文件 / 零 argv):

```bash
<远端读取命令> | npx tsx scripts/vault-import-stdin.ts --key pier_api_token
# 演练:同上, 加 --dry-run(只报长度、不写盘)  →  DRY pier_api_token <- 48 chars
# 回执:OK <key> <- NN chars
```

- **但在 mac 当前金库态下「只能演练、不能落库」**(§3.2 写冻结);真写会被闸拒、盘面未改。
- **不要**用录入台 `scripts/vault-input-entry.ts` 干这件事:它要求 env + TTY + `npx tsx` 三件套(判例 #127),而跨机搬运不需要人面。

## 五、索引交叉引用

| 面 | 笔记 | 为什么要连过去 |
| --- | --- | --- |
| 金库三支柱(架构宪法) | [[ccoe-agent/adr/adr-0004-vault-three-pillars]] | age/SOPS/Vault 分工、录入面四级梯队、agent 零明文 |
| keeper 八工具 + vault_sync | [[ccoe-agent/adr/adr-0005-keeper-subagent]] | `vault_sync` 的 43 键 / 4 create 已知漂移在此 |
| 跨机取键缺口 + 写冻结 + backlog | [[ccoe-agent/adr/adr-0011-cross-machine-vault-import]] | 本页的结构面母档(§5 事实/后果分离;§八 修订沿革) |
| 判例:`hc run` 无 `--env` | [[herdr-ccoe/reference/case-ledger]] #126 | 通道形坑(argv 被当程序名) |
| 判例:录入台三件套 | 同上 #127 | env + TTY + `npx tsx` |
| 判例:单行回显≠收件人集合 | 同上 **#128** | 本页错的根源(vault_status) |
| 判例:fail-closed 闸是承重件 | 同上 **#129** | 闸拦住「静默 3→1」 |
| 判例:`.ts` 冷载 / `.md` 热载 | 同上 补记(#95 · 2026-12-10) | 在役未生效修复的口径 |
| 判例:CLI 写点单收件人 | 同上 #118 | 与写冻结同源(对拍已收敛) |
| Pier 先例研究 | [[work/ccere-agent/research-pier-paas]] | 拓扑、端口占用、成熟度(外部项目,只引用) |
| 金库键登记 | [[ai-ccoe/inventory/secrets]] | 键名/len 零投影真源(`pier_api_token` 已登) |
| 分发架构宪法 | [[herdr-ccoe/decisions/decision-0032]] · [[herdr-ccoe/decisions/decision-0006]] | 统一分发链 / 形态维持 |
| 域名与 MagicDNS | [[herdr-ccoe/runbook-headscale-change]] | `pier.ts.d3fend.cn → 100.64.0.4` 追加记录在此 |

## 六、待补 / 待验

- [x] Pier token 键名真名 —— **`pier_api_token`**(len=48 chars)
- [ ] **多 recipient 写入器**(mac 写冻结的唯一正解;闸保留)—— ADR-0011 §5.2
- [ ] `pier_api_token` **先定用途再重发**,且**重发同批轮换**
- [ ] lan-win `ccoe` 面修:①npm shim `ccoe.cmd` 路径;②`secrets get/list/decrypt` 缺口
- [ ] Pier 面板端口 8000 vs 8443 对拍(§一)
- [ ] `vault_import` 工具立项 —— **写入器未建前不可用**(ADR-0011 §三)
- [ ] dev 重启后复验 `vault_set` 浮层(注:即使重启,写库仍被闸拒,两者不互相归因)

## 七、实测 / 推断分栏

| 项 | 归类 | 依据 |
| --- | --- | --- |
| 100.64.0.4 / 自签 TLS / 面板 8000 / 域 pier.ts.d3fend.cn | **实测(转述 commander)** | 派单口述 |
| API base `/api/v1`;`/api/v1/projects` 无 token → 401 `{"error":"Unauthorized"}` | **实测(转述 commander)** | 响应原文 |
| `/api/projects` `/api/health` 404、`/projects` 303 | **实测(转述 commander)** | 响应码原文 |
| 带 token 与不带 token **同为 401**(13 头名 × 2 端点) | **实测(commander 亲核)** | 矩阵逐行结果 |
| mac 金库 recipients = **3 枚**、数据键 **92** | **实测(commander 亲核)** | `sort -u \| wc -l` → 3;`grep -c 'ENC\['` → 92 |
| **mac 金库整体写冻结**(fail-closed、盘面零改动) | **实测** | 真写被闸拒 + 回执原文 |
| `pier_api_token` 不可用于 `/api/v1`(判死) | **结论(由 §3.3 五条证据)** | api_tokens count=0 + 401 双形 + 家族前缀 + 备份不存在 |
| `ccoe` CLI 在 lan-win 残缺、mac 无 | **实测(commander 亲核)** | 四个动词回包 + shim 路径 |
| 8000 是 Pier 面板(coolify 已让位) | **推断** | 与 pier 研究笔记「8000=coolify」冲突,待对拍 |
