---
name: day-2026-12-12-opengist-opt-night-window
title: opengist 迁 /opt 夜窗 2026-12-12:迁移/域名层3 绿,凭据轮换阻断于 rustfs 生成通道
status: open
date: 2026-12-12
tags: [report, ccoe-agent, devlog, opengist, night-window, migration, cred-rotation, vector]
---

# opengist 迁 /opt 夜窗 2026-12-12:迁移/域名层3 绿,凭据轮换阻断于 rustfs 生成通道

> **口径**:本页是**知识层归档**,不是台账。事实 = 夜窗执行记录(commander 派单原文),curator 本面**未复跑**、无仓/主机访问。
> **时间面**:窗 = **2026-12-12 02:00–02:35 CST**(= `2026-12-11T18:00Z`–`18:35Z`);页名与 `date` 按 **CST 日历日**记,与仓内 `T…Z` 命名并存的既有习惯一致(参 [[ccoe-agent/ts-writing-utc-z-card]]:标注时区,不混写)。
> **凭据红线**:全段只出**键名 / 路径 / 长度 / 回执形**,零值。

## 0. 抬头:六块结论

| # | 块 | 结论 | 一句话 |
| --- | --- | --- | --- |
| 1 | opengist 迁 `/opt` | **绿** | 零 diff、停机 11s / 18s、端口与域名行为不变 |
| 2 | 域名层 3(`host.docker.internal` + `host-gateway`) | **绿** | 三栈 recreate 后 OTLP 三端点入站 200 齐 |
| 3 | 凭据轮换(W2-1) | **红,零改动中止** | rustfs 侧无「零 argv / 零落盘」新键生成通道 |
| 4 | Pier 收编 | **未启动** | 前置 = 轮换绿;明文键未清不宜收编 |
| 5 | vector→ClickHouse「持续超时」 | **自愈结论(不成立)** | 单次 5.5 分钟 WARN 爆发,近 24h 0 条 |
| 6 | 收尾 | **完成** | 一次性 schedule 已删、审计落账 |

## 1. 迁移(绿):opengist 栈 `/home/ray/build/opengist` → `/opt/opengist`(lan-linux)

| 项 | 实测 |
| --- | --- |
| 搬法 | `cp -a`,**零 chown** |
| 完整性 | **246 文件** sha256 两侧对拍 **0 差** |
| 停机 | opengist **11s** / gist-mcp **18s** |
| compose 项目名 / 网络 | **`opengist_default` 未变** |
| Image ID | `sha256:a6f90c5ce5f6…` **不变** |
| 入口 | `:6157` 与 `gist.ts.d3fend.cn` **302 → `/-/all`** |
| gist-mcp | `9202` → **401**(鉴权面在,非 5xx) |
| 日志 | `panic` / `permission denied` **0 条** |
| 回滚位 | 旧目录保留 `/home/ray/build/opengist.pre-move-20261211T181133Z`(**48h 后清理**) |

**坑(可复用判据)**:**该 app 不注册 `HEAD` 路由** ⇒ `curl -I` 会拿到 **假红 404**;**验收一律用 `GET`**。
> 与「`404` 先查该口存不存在」同族口径:先确认**方法/路由在不在**,再判服务死活。

## 2. 域名层 3(绿):容器内主机名收口到宿主网关

- **在役 `.env` 实证** = `/opt/gh-mcp/.env`(依据:**`working_dir` label**,不是按目录名猜)。
- **五处 `.env`** 主机部统一改 **`host.docker.internal:5080`**。
- **三处 compose 加 `extra_hosts: host-gateway`**:

| 栈 | 在役 compose 路径 |
| --- | --- |
| gh-mcp | `/opt/gh-mcp/compose.yml` |
| pve-mcp | `/home/ray/srv/pve-mcp/docker-compose.yml` |
| vuln-db | **实为** `/home/ray/repos/vuln-db-server/docker-compose.yml`(`/home/ray/srv/vuln-db` **只有 `.env`**) |

- 备份:**8 份** `.bak-domain3-20261211T181500Z`。
- 验收:三栈 **recreate 后 openobserve 三端点 POST 200 入站证据齐**。
- **遗留(建议标记废弃)**:`/home/ray/srv/gh-mcp/compose.yml` 候选副本**无 `extra_hosts`**,若将来误用 ⇒ **OTLP 静默失败**。

## 3. 凭据轮换(红,零改动中止)

**W2-1 阻断点**:rustfs 侧**无「零 argv / 零落盘」新键生成通道**。

| 候选通道 | 实测 |
| --- | --- |
| lan-linux2 `rc` CLI | `rc admin service-account create` **强制 secret 进 argv** ⇒ 违约 |
| admin HTTP API | **无 alias、无端点轨迹**(取不到可用的调法) |

**整链零写(如实记)**:

- `compose` **L32 / L33** 明文 AWS 键**原样未动**;
- **`vault.yaml` 未动**;
- **`.env` 未动**。

**基线勘误**:

- restic 快照 **6 张**:`{cd932513, ff6b5c78, 563e389a, 8fff484e, f9c8a836, acaebce6}`;
- `d9627301` **已不在册**;
- `acaebce6` = **18:11:18 UTC** 落在**停机窗内** ⇒ **非计划 backup**,机制**待查**。
- `vault.yaml` 真源 = **`lan-linux:/home/ray/.ccoe/vault.yaml`**(sha256 `a733f786…`);**sops 双端就位**。

**续跑选项(二选一,均待批)**:

| 选项 | 承担 | 形 |
| --- | --- | --- |
| (a) | **custodian** | 用 rustfs **管理 IAM** 建 service-account,**值盲交回** |
| (b) | **owner 供 admin API 端点 + SigV4 形态** → **sysops** | `-K -` **stdin 自建** |

**挂账**:已挂 **roadmap W2.2**(deps **W13.2**)。

## 4. Pier 收编(未启动)

- **未启动**,前置 = **轮换绿**;**明文键未清不宜收编**。
- 栈条目 **`c4813fed`** status **`created`** 仍在;**镜像未 push 本地 registry**。

## 5. vector→ClickHouse 取证(自愈结论):「持续超时」不成立

| 项 | 事实 |
| --- | --- |
| 真实形 | **12-10 19:12:53–19:18:25 CST** 单次 **5.5 分钟**、**12 条 WARN** 的自愈爆发 |
| 近 24h | **0 条** |
| 误读源 | `systemctl status` 尾部**固定的历史 WARN** |
| 端点 | `http://100.64.0.4:8123`(**明文面**);`ping` **0% 丢包**;`/ping` **200** |
| 侧证 | 同实例 **8443** 面同期 **30s `SOCKET_TIMEOUT`**(peer `172.26.0.3`) |
| 倾向 | **CH 写路径瞬时阻塞**;事件窗服务端日志**已轮转入 `.gz`** ⇒ **未定案** |
| 定因所需 | **CH 认证面**(`system.errors` / `query_log`)或**解压 `log.0.gz`** |

**vector 侧建议(本轮未动)**:`timeout_secs` 提到 **30** + **gzip** + **显式 `batch.max_bytes`**;长期 sink 收到 **ch-gateway `9443`**。

> 口径提醒:**`systemctl status` 尾部 WARN 是历史残留,不是当前状态**;与「窗口 0 行 ≠ 干净」「尾部固定行 ≠ 现刻」同一条根。

## 6. 收尾

- `agent/schedules/opengist-window.md` **已删**(一次性窗,**owner 令**)。
- custodian **金库基线采集任务超时未归,已停**;**轮换续窗时重采**。
- 审计落 **`agent/memory/ssh-audit/2026-12-12.jsonl`**。

## 7. 挂账与下一步(本页只记账,不派单、不自行动手)

| # | 项 | 归属 | 状态 |
| --- | --- | --- | --- |
| 1 | W2-1 rustfs 新键生成通道(选项 a / b 择一) | custodian / owner 供形 → sysops | **红,阻断中**;roadmap W2.2(deps W13.2) |
| 2 | 明文 AWS 键清除(compose L32/L33) | 待轮换绿后 | 未动 |
| 3 | `acaebce6` 停机窗内备份的机制 | 待查 | 未定案 |
| 4 | `/home/ray/srv/gh-mcp/compose.yml` 候选副本 | 建议**标记废弃** | 未处理 |
| 5 | Pier 收编 | 前置 = 轮换绿 | 未启动 |
| 6 | vector sink 三参数优化 | 建议,未动 | 观察 |
| 7 | CH 认证面 / `log.0.gz` 解压定因 | 待批 | 未执行 |
| 8 | 旧目录 `opengist.pre-move-20261211T181133Z` 清理 | **48h 后**(≈ 2026-12-13 18:11Z 之后) | 定时点已记 |

## 8. 交叉引用与边界

| 类型 | 位置 |
| --- | --- |
| devlog 指针 | [[ccoe-agent/devlog]](末节) |
| 资产面 | [[herdr-ccoe/reference/asset-inventory]](opengist `6157` / ch-gateway `9443-9444` 在册) |
| 时标纪律 | [[ccoe-agent/ts-writing-utc-z-card]] |

**边界**:

- 本页**不含任何凭据值**(compose 行号 / 键名 / 路径 / sha256 前缀 / 长度除外);
- **未复跑**任何命令,**未改**任何主机文件、`vault.yaml`、`.env`、compose;
- 「倾向」「建议」「未定案」三词保留原文语义,**不得在引用时升级为结论**。
