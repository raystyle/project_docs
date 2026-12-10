---
name: pier-vault-index
title: Pier API 环境事实 + vault/pier 索引交叉引用(2026-12-10)
status: active
date: 2026-12-10
tags: [research, index, pier, vault, ccoe-agent, cross-reference]
---

# Pier API 环境事实 + vault/pier 索引交叉引用

> **口径**:本页两段职责 —— ①**环境事实**(以后查现成);②**索引**(vault 面 / pier 面 / 判例面的交叉引用表)。
> **事实来源**:commander / owner 2026-12-10 亲核实测;curator 本面无仓访问、未复跑 —— 凡未复跑者在分栏中注明。
> **零值纪律**:只记**键名 + 长度 + 公钥前缀**,不记任何值(接 #72 / #76)。
> **纠错记录(两次,均同源)**:①初版据 `vault_status` **单行回显**写「单收件人」→实为 **3 枚 + 写冻结**(§3.2);②同日晚据 `api_tokens` **行数**判「令牌已死」→实为**联邦对等令牌、有效**(§3.3)。两次错都是「取错面」:回显不是集合,旁表不是通道。

## 一、Pier 服务环境事实(2026-12-10)

| 项 | 事实 |
| --- | --- |
| 宿主 | **lan-linux**(tailscale `100.64.0.4`) |
| TLS | **自签证书** |
| 面板端口 | **8000** |
| 域名 | **pier.ts.d3fend.cn** |
| API base | **`/api/v1`** |
| **API 认证形** | **联邦对等令牌头 `X-Pier-Peer-Token: <token>`**(不是 `Authorization: Bearer`) |
| **面板 UI 认证形** | 登录页 + 用户名密码 + **TOTP → session cookie** |
| `GET /api/v1/projects`(无 token) | **401** `{"error":"Unauthorized"}` |
| `GET stacks / projects / servers / domains`(带 `X-Pier-Peer-Token`) | **全 200** |
| `/api/projects` / `/api/health` | **404** |
| `/projects` | **303** |
| `/api/v1/auth/login`(GET) | **405** |

**两套认证并存,别混谈**:面板 UI = 登录 + TOTP 的 **session cookie**;API = **联邦对等令牌头**。拿 UI 登录方式去试 API(或反过来)必然失败。

**判读纪律**

1. **401 不证 handler 存在**(#112),**也不证凭据无效**(#130) —— 只证明「这条路径 / 这个头形不接受它」。
2. **头形是硬前置**:同一枚值,带 `Authorization: Bearer` **永远 401**,带 `X-Pier-Peer-Token` 则四端点全 200。鉴权矩阵必须覆盖**产品自定义头族**(`X-<Product>-…`);只扫标准族得到的「全覆盖」是**假全覆盖**(#130)。
3. **`/api/v1` 才是 API 面**:`/api/projects`、`/api/health` 的 404 是路径缺 `/v1` 段;`/projects` 的 **303** 是跳转形。
4. **自签 TLS** ⇒ 探活带 `--resolve` 或 `-k`;不带 SNI 打到 https 得 `000` 是**探法缺 SNI**(#113 附带)。

**与既有 pier 研究的一处待对拍**:[[work/ccere-agent/research-pier-paas]] 同日更早记「面板默认 8443 / 8000=coolify 面板(将废)」;今日实测**面板在 8000** ⇒ 按 #55 先判「同一改造半途」、不判「两套设计」;对拍判据 = 该机 8000 进程归属 + `/opt/pier/.env` 面板段端口。**本页不改那份研究笔记**(非本域,只引用)。

## 二、`ccoe` CLI 的机器面(实测)

**lan-win PowerShell:有,但残缺**

| 动词 | 实测 |
| --- | --- |
| `ccoe secrets get` | **`Unknown command get`** |
| `ccoe secrets list` / `secrets decrypt` | **`NOT_IMPLEMENTED`** |
| npm shim `ccoe.cmd` | 指向**已不存在**的 `D:\repos\herdr-ccoe\cli\dist\cli.js`(仓已改名 `ccoe_cli`)⇒ **shim 是死的** |
| 能跑的真二进制 | `ccoe_cli\dist\ccoe.exe` |

⇒ **lan-win 侧金库读取面只剩 sops 直读**:

```powershell
sops -d --extract '["pier_api_token"]' C:\Users\ray\.ccoe\vault.yaml
```

**mac:无 `ccoe` 命令** ⇒ 「让对端自己 `ccoe secrets set` / `get` 一下」的派单不成立(#91 同族)。

## 三、键面与 mac 金库写面(零值)

### 3.1 `pier_api_token`:键名、长度、性质

- **键名**:**`pier_api_token`**(小写 + 下划线,名形符合 `vault_set` 入参 schema `^[a-z][a-z0-9_]{2,47}$`)
- **长度**:**48 chars**;值零回显
- **性质**:**联邦对等令牌**(面板 Settings → 联邦页签发),**不是** npm/CI 令牌(后者是 `pier_npm_` 前缀,见 §3.3 / 判例 #132)
- **权限档**:**管理员等效** —— 泄漏面最高档;**只从金库取、只经 env / 内存传**,不进 argv / 日志 / 输出面
- **录入面**:首次入 **lan-win**(`ccoe secrets set`,**local scope**);**mac 侧缺位**且写冻结(§3.2)
- **登记面**:[[ai-ccoe/inventory/secrets]] 同日「补记·2026-12-10」段(key 名 + len + 接收人面勘误)

### 3.2 mac 金库写冻结(2026-12-10 实测,可复现)

| 项 | 读数 | 取数形 |
| --- | --- | --- |
| age recipients | **3 枚**(`age1ezhu3…` / `age1kxhhr…` / `age1wsgck…`,只记前缀) | `grep -o 'age1[a-z0-9]*' ~/.ccoe/vault.yaml \| sort -u \| wc -l` → **3** |
| 数据键 | **92** | `grep -c 'ENC\['` → **92** |
| 写入器 | 硬编码**单 `--age`** | `agent/lib/vault-core.ts:287` |
| 前置闸 | `countSopsAgeRecipients > 1` → 抛 `VaultMultiRecipientWriteBlocked` | `saveVaultEntries` 前置 |

⇒ **3 枚 × 单 `--age` × >1 拒写闸 = mac 金库整体写冻结(任何键)**;fail-closed,盘面零改动;不是 2026-12-10 引入的偏差。

- 回执口径:「被闸拒 + 盘面零改动」。原文:「拒写:/Users/ray/.ccoe/vault.yaml 的 sops 元数据含 3 枚 age recipients,本写入形只有单个 --age;重写会把 3 枚塌回 1 枚且不报错(盘面未改)」
- 唯一正解:**补多 recipient 写入器**(闸保留);不得删闸 / 放宽闸(#129)。

### 3.3 `pier_api_token`:联邦对等令牌,**有效**(2026-12-10 owner 亲定)

| 项 | 事实 |
| --- | --- |
| 用途 | **联邦对等**(Pier 联邦面),不是 npm registry / CI / 外部集成 |
| 认证头形 | **`X-Pier-Peer-Token: <token>`** |
| 错误头形对照 | 同值带 `Authorization: Bearer` **永远 401** |
| 实测(带对头) | `GET stacks / projects / servers / domains` → **全 200** |
| 权限档 | **管理员等效**(泄漏面最高档,只从金库取、只经 env / 内存传) |
| 值位置 | **lan-win 金库有**;**mac 侧缺位**,且 mac 写冻结(§3.2)⇒ 跨机搬运仍阻塞 |

> **沿革(只作历史,不得当事实引用)**:**曾误判死** —— 2026-12-10 早先据 `api_tokens` count=0 + 「13 种标准头 × 2 端点全 401」判其不可用;两处都是**取错面**:`api_tokens` 管的是 `pier_npm_` 那条通道(判例 #132),头名矩阵漏了自定义头族(判例 #130)。**该判死结论已撤回。**

## 四、跨机取键:现状与用法

- **无解的部分**:存量 `vault_sync` 只有「本机 SOPS → Vault KV」单向,无远端机 → 本机 SOPS 的拉取面。结构诊断与 backlog 见 [[ccoe-agent/adr/adr-0011-cross-machine-vault-import]]。
- **能用的形**(stdin 导入,零临时文件 / 零 argv):

```bash
<远端读取命令> | npx tsx scripts/vault-import-stdin.ts --key pier_api_token
# 演练:同上加 --dry-run  →  DRY pier_api_token <- 48 chars
# 回执:OK <key> <- NN chars
```

- **但 mac 当前只能演练、不能落库**(§3.2 写冻结:真写被闸拒、盘面未改)。
- **不要**用录入台 `scripts/vault-input-entry.ts` 干这件事(它要 env + TTY + `npx tsx` 三件套,#127)。

## 五、索引交叉引用

| 面 | 笔记 | 为什么要连过去 |
| --- | --- | --- |
| 金库三支柱(架构宪法) | [[ccoe-agent/adr/adr-0004-vault-three-pillars]] | age/SOPS/Vault 分工、录入面四级梯队、agent 零明文 |
| keeper 八工具 + vault_sync | [[ccoe-agent/adr/adr-0005-keeper-subagent]] | `vault_sync` 的 43 键 / 4 create 已知漂移 |
| 跨机取键缺口 + 写冻结 + backlog | [[ccoe-agent/adr/adr-0011-cross-machine-vault-import]] | 结构面母档(§5 事实/后果;§八 修订沿革) |
| 战役收官报告 | [[ccoe-agent/day-2026-12-10-r8-pier-api-closeout]] | 七节 + 待验清单 + 快照指针 |
| 判例:自定义头族 | [[herdr-ccoe/reference/case-ledger]] **#130** | `X-Pier-Peer-Token`;401 不证凭据无效 |
| 判例:一次性显示窗口 | 同上 **#131** | 落点先于生成 |
| 判例:台账≠另一条通道 | 同上 **#132** | `api_tokens` ≠ `peer_grants` |
| 判例:单行回显≠收件人集合 | 同上 #128 | 本页第一次错的根源 |
| 判例:fail-closed 闸是承重件 | 同上 #129 | 闸拦住「静默 3→1」 |
| 判例:`hc run` 无 `--env` | 同上 #126 | 通道形坑 |
| 判例:录入台三件套 | 同上 #127 | env + TTY + `npx tsx` |
| 判例:`.ts` 冷载 / `.md` 热载 | 同上 补记(#95) | 在役未生效修复的口径 |
| 判例:CLI 写点单收件人 | 同上 #118 | 与写冻结同源(对拍已收敛) |
| Pier 先例研究 | [[work/ccere-agent/research-pier-paas]] | 拓扑/端口/成熟度(外部项目,只引用) |
| 金库键登记 | [[ai-ccoe/inventory/secrets]] | 键名/len 零投影真源 |
| 分发架构宪法 | [[herdr-ccoe/decisions/decision-0032]] · [[herdr-ccoe/decisions/decision-0006]] | 统一分发链 / 形态维持 |
| 域名与 MagicDNS | [[herdr-ccoe/runbook-headscale-change]] | `pier.ts.d3fend.cn → 100.64.0.4` 追加记录 |

## 六、待补 / 待验

- [x] 键名真名 —— `pier_api_token`(len=48 chars)
- [x] 令牌性质与头形 —— **联邦对等 / `X-Pier-Peer-Token` / 管理员等效**
- [ ] **mac 侧补录该键** —— 被 §3.2 写冻结阻塞;**前置 = 多 recipient 写入器**
- [ ] 多 recipient 写入器(mac 写冻结唯一正解;闸保留)
- [ ] 一次性值录入纪律落地:**落点先就绪再让 owner 点生成**(#131)
- [ ] lan-win `ccoe` 面修:①npm shim 路径;②`secrets get/list/decrypt` 缺口
- [ ] Pier 面板端口 8000 vs 8443 对拍(§一)
- [ ] `vault_import` 立项 —— 写入器未建前不可用(ADR-0011 §三)
- [ ] dev 重启后复验 `vault_set` 浮层 + `pier_api` 工具(与写冻结不互相归因)
- [x] 今日战役报告 —— [[ccoe-agent/day-2026-12-10-r8-pier-api-closeout]](快照已落盘)

## 七、实测 / 推断分栏

| 项 | 归类 | 依据 |
| --- | --- | --- |
| 100.64.0.4 / 自签 TLS / 面板 8000 / 域 pier.ts.d3fend.cn | **实测(转述 commander)** | 派单口述 |
| API base `/api/v1`;无 token `GET /api/v1/projects` → 401 | **实测** | 响应原文 |
| 头形 `X-Pier-Peer-Token` → stacks/projects/servers/domains 全 **200** | **实测(owner 亲定)** | 同值 Bearer 永远 401,换头 200 |
| `pier_api_token` = 联邦对等令牌、管理员等效 | **实测(owner 亲定)** | 面板联邦页签发 + 端点行为 |
| 早先「判死」结论作废 | **实测(撤回)** | `api_tokens` 不代表该通道(#132)+ 头族漏项(#130) |
| mac 金库 recipients = **3 枚**、数据键 **92**、整体写冻结 | **实测(commander 亲核)** | `sort -u \| wc -l` → 3;`grep -c 'ENC\['` → 92;真写被闸拒 |
| `ccoe` CLI 在 lan-win 残缺、mac 无 | **实测** | 四个动词回包 + shim 路径 |
| 8000 是 Pier 面板(coolify 已让位) | **推断** | 与 pier 研究笔记冲突,待对拍 |
