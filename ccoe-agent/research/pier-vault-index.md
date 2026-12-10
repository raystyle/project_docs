---
name: pier-vault-index
title: Pier API 环境事实 + vault/pier 索引交叉引用(2026-12-10)
status: active
date: 2026-12-10
tags: [research, index, pier, vault, ccoe-agent, cross-reference]
---

# Pier API 环境事实 + vault/pier 索引交叉引用

> **口径**:本页两段职责 —— ①**环境事实**(以后查现成);②**索引**(vault 面 / pier 面 / 判例面的交叉引用表,避免同一个事实散落三处)。
> **事实来源**:commander 2026-12-10 派单口述实测;curator 本面无仓访问、未复跑 —— 凡未复跑者在分栏中注明。
> **零值纪律**:本页只记**键名 + 长度**,不记任何值(接 #72 / #76)。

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

**判读纪律(照这些码不要推过头)**

1. **401 不证 handler 存在**(#112):catch-all 前置鉴权下,不存在的路径与存在的路径可以同码。要证 API 面存在,只能拿**凭据**打一次真调用看是否分化(值走 stdin / 不进 argv)。
2. **`/api/v1` 才是 API 面**:`/api/projects`、`/api/health` 的 404 是路径缺 `/v1` 段,**不是「无此能力」**;`/projects` 的 **303** 是跳转形(反代/登录跳),同样不证 handler。
3. **自签 TLS** ⇒ 探活要么带 `--resolve`,要么 `-k`;不带 SNI 打到 https 会得 `000`,那是**探法缺 SNI** 不是链路故障(接 #113 附带)。

**与既有 pier 研究的一处待对拍**:[[work/ccere-agent/research-pier-paas]] 研究时(同日更早)记「面板默认 8443 / 8443 被 coolify 占 / **8000=coolify 面板(将废)**」;今日实测**面板在 8000** ⇒ 两种解释:**(a)** coolify 已让位、Pier 接管 8000(同一改造已走完);**(b)** 研究笔记写的是安装前拓扑。按 #55 先判「同一改造半途」、不判「两套设计」;对拍判据 = 该机 8000 上的进程归属 + `/opt/pier/.env` 面板段端口。**本页不改那份研究笔记**(非本域,只引用)。

## 二、`ccoe` CLI 的机器面(实测)

- **存在**:lan-win PowerShell(owner 在那里跑 `ccoe secrets set`)
- **不存在**:mac 侧无此命令

⇒ **任何「让对端自己 `ccoe secrets set` 一下」的派单都不成立**:录入面不可假设对端有 CLI(与 #91「内网/默认可用是待验断言」同族)。这也是本次跨机取键改走脚本 / 拟议工具面(`vault_import`)的直接因由。

## 三、键面(零值)

- **键名**:**`pier_api_token`**(小写 + 下划线,名形符合 `vault_set` 入参 schema `^[a-z][a-z0-9_]{2,47}$`)
- **长度**:**48 chars**;值零回显(本页与登记页均不落值)
- **录入面**:首次入 **lan-win**(`ccoe secrets set`,**local scope**,仅该机金库);mac 侧经 stdin 导入件补录,见 §四
- **登记面**:已在 [[ai-ccoe/inventory/secrets]](零值投影口径)同日「补记·2026-12-10」段登记(key 名 + len,无值)
- 唯一真源 = 金库;键名以金库实键为准

## 四、跨机取键:现状与用法

- **无解的部分**:存量 `vault_sync` 只有「本机 SOPS → Vault KV」单向,无远端机 → 本机 SOPS 的拉取面。结构诊断与 backlog 见 [[ccoe-agent/adr/adr-0011-cross-machine-vault-import]]。
- **现在能用的形**(stdin 导入,零临时文件 / 零 argv):

```bash
<远端读取命令> | npx tsx scripts/vault-import-stdin.ts --key pier_api_token
# 演练:同上, 加 --dry-run(只报长度、不写盘)
# 回执:OK <key> <- NN chars
```

- **不要**用录入台 `scripts/vault-input-entry.ts` 干这件事:它要求 env + TTY + `npx tsx` 三件套(判例 #127),而跨机搬运不需要人面。

## 五、索引交叉引用

| 面 | 笔记 | 为什么要连过去 |
| --- | --- | --- |
| 金库三支柱(架构宪法) | [[ccoe-agent/adr/adr-0004-vault-three-pillars]] | age/SOPS/Vault 分工、录入面四级梯队、agent 零明文 |
| keeper 八工具 + vault_sync | [[ccoe-agent/adr/adr-0005-keeper-subagent]] | `vault_sync` 的 43 键 / 4 create 已知漂移在此 |
| 跨机取键缺口 + backlog | [[ccoe-agent/adr/adr-0011-cross-machine-vault-import]] | 本页的结构面母档(§五 收件人面事实与风险分写) |
| 判例:`hc run` 无 `--env` | [[herdr-ccoe/reference/case-ledger]] #126 | 通道形坑(argv 被当程序名) |
| 判例:录入台三件套 | 同上 #127 | env + TTY + `npx tsx` |
| 判例:`.ts` 冷载 / `.md` 热载 | 同上 补记(#95 · 2026-12-10) | 在役未生效修复的口径 |
| 判例:CLI 写点单收件人 | 同上 #118 | 收件人面折叠风险(未来形) |
| Pier 先例研究 | [[work/ccere-agent/research-pier-paas]] | 拓扑、端口占用、成熟度(外部项目,只引用) |
| 金库键登记 | [[ai-ccoe/inventory/secrets]] | 键名/len 零投影真源(`pier_api_token` 已登) |
| 分发架构宪法 | [[herdr-ccoe/decisions/decision-0032]] · [[herdr-ccoe/decisions/decision-0006]] | 统一分发链 / 形态维持 |
| 域名与 MagicDNS | [[herdr-ccoe/runbook-headscale-change]] | `pier.ts.d3fend.cn → 100.64.0.4` 追加记录在此 |

## 六、待补 / 待验

- [x] Pier token 键名真名 —— **`pier_api_token`**(2026-12-10 commander 补齐;len=48 chars)
- [ ] Pier 面板端口 8000 vs 8443 的对拍(见 §一 待对拍)
- [ ] `vault_import` 工具立项(ADR-0011 §三,待 owner 批)
- [ ] 收件人面:多接收者样本库上验一次「折叠」(单收件人态下不可验,见 ADR-0011 §5.2 第 2 条)
- [ ] dev 重启后复验 `vault_set` 浮层 / `vault_import` 真链路

## 七、实测 / 推断分栏

| 项 | 归类 | 依据 |
| --- | --- | --- |
| 100.64.0.4 / 自签 TLS / 面板 8000 / 域 pier.ts.d3fend.cn | **实测(转述 commander)** | 派单口述 |
| API base `/api/v1`;`/api/v1/projects` 无 token → 401 `{"error":"Unauthorized"}` | **实测(转述 commander)** | 响应原文 |
| `/api/projects` `/api/health` 404、`/projects` 303 | **实测(转述 commander)** | 响应码原文 |
| `ccoe` CLI 在 lan-win 有、mac 无 | **实测(转述 commander)** | owner 实操 + mac 侧无该命令 |
| 键名 `pier_api_token`、len=48 chars | **实测(转述 commander)** | 派单补齐的键名 + 实测长度 |
| 8000 是 Pier 面板(coolify 已让位) | **推断** | 与 pier 研究笔记「8000=coolify」冲突,待对拍;本页不落定论 |
