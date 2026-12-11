---
name: pier-patch-series-provenance
title: Pier patch#1..#7 溯源考证(编号载体 = fork raystyle/Pier 提交链)
status: active
date: 2026-12-11
tags: [research, pier, patch, fork, provenance, ccoe-agent]
---

# Pier patch 系列溯源考证(2026-12-11 · curator)

> **口径**:只读研究,零仓内写、零凭据值。凡未经本面复跑者标「本面未取 / 未执行」;实测项给命令形与读数。
> **源单**:commander「patch#6/#7 考证」——为「域名管理归位」单做前置:若 patch#7 = 「域名纯登记」方向,方案将直接引用它。

## 一、裁定

1. **patch 编号的载体找到了**:不是 commit 标题里的全局编号,而是 **fork `raystyle/Pier`(public fork of `joveptesg/Pier`)主分支提交链**上的合流提交标题 `merge: … (patch#N)`。本地仓 `~/repos/ai-ccoe/Pier` HEAD `78395a4` = 该 fork 上真实存在的提交(`merge: heartbeat failure-cause logging`,2026-12-10,author `raystyle`)。
2. **fork 主分支比本地 HEAD 多 7 个提交**(2026-12-10 一个 + 2026-12-11 六个),全部**无 `patch#N` 标签**:栈 `server_id` 绑定/回读、compose 栈状态按 agent 实况与 `com.docker.compose.project` 标签聚合、`services.name` 原值口径 + unbind 置空、agent deploy 错误 400 化、compose deploy 按 `server_id` 路由到 agent 通道 + 栈名归一。
3. **patch#6 / patch#7 在四个面均无落地物**:仓内(fork + upstream 全分支/全提交/PR/issue)、gist、brain.md(含隐藏笔记未开)。⇒ 这两个编号**当前只存在于已丢的会话上下文/派单口径里**,属「计划编号」而非「已落地件」。**「域名纯登记」方向在 fork 提交链上零证据**(自 agent 系列起无一笔 domains 改动)。

## 二、证据链

| 面 | 做法 | 结果 |
| --- | --- | --- |
| 本地 | `ls ~/repos/ai-ccoe/Pier`、`which git` | **本面不可执行**:沙箱无 `~/repos`、无 `git` 二进制(cwd `/workspace` 空)。⚠ 原单第 1 步(step1 fetch/grep/stash/`.claude`)未跑 |
| brain.md 全文 | `search_notes` 三组关键词:`patch#6 patch#7` / `patch#7` / `patch#6` / `补丁 patch 系列 上游 fork PR` | 严格形两查均 **0 命中**;宽查命中的全是 brain.md fork、PoC-7、patch.crates-io 等**他域同词**,无 Pier patch 编号。vault 实存 `ccoe-agent/` 32 篇内无 patch 族笔记 |
| gist | `list_gists(scope=mine)` 全 9 条 + `search_gists` 关键词(patch/pier, mine + public) | 9 条全是 `raw/dbg/one/final/elic/stick.txt` + `mcp-smoke*`,**无一与 Pier patch 相关**;public scope 0 条。注意:Opengist 无内容检索,只按标题/描述/主题过滤 |
| GitHub | `get_commit(joveptesg/Pier, 78395a4)` | 命中,author **raystyle**(非上游作者 joveptesg),2026-12-10,`crates/pier-agent/src/main.rs` +6/-1 → 证明本地 HEAD 已在 public 面可达 |
| GitHub | `get_commit(joveptesg/Pier, main)`、`get_commit(raystyle/Pier, main)` | upstream main 停在 `967dff7`(2026-12-05,joveptesg);fork main 到 `496d9b6`(2026-12-11,raystyle)⇒ **补丁链在 fork,不在 upstream** |
| GitHub | fork 元数据 + `branches` | `fork=true parent=joveptesg/Pier public=true`;分支仅 **3 支**:`main` / `fix/agent-heartbeat`(ca1795c) / `fix/deploy-server-routing`(496d9b6) — **无 patch6/patch7 分支名**。与本地「main + 2 个 fix 分支」吻合 |
| GitHub | `search_pull_requests(repo:joveptesg/Pier)`、fork open_issues、upstream issues 全量 19 条 | **0 个 PR**(直推,不是 PR 形态);fork open_issues=0;上游 issue 中 domain 相关仅 #15「Cant use domain」(closed)、#17「LE DNS challenge」(open),**均非 patch 编号件** |
| GitHub | `search_commits` 关键词(all-containers / agent-offline / patch / author:raystyle / repo:raystyle) | **0 命中** ⇒ 提交搜索不索引 fork / 非默认分支,不能用来枚举;最终靠 compare API 取数 |
| GitHub compare | `78395a4...496d9b6` | `status=ahead ahead_by=7 behind_by=0` ⇒ 本地 HEAD 是 fork main 的祖先,欠 **7 个提交** |

## 三、patch 编号实证(仅这些有编号)

| 提交 | 日期 | 标题 | 覆盖 |
| --- | --- | --- | --- |
| `5f35f16` | 12-10 | `ci(release): 加 musl-static pier-agent job` | 无编号(老 glibc 主机纳管前置) |
| `9f48c45` | 12-10 | `feat(agent): read-only mode + all-containers contract` | body 明写 Patch #1 / Patch #4 |
| `3518d2d` | 12-10 | `merge: agent read-only mode + all-containers contract (patch#1 + patch#4)` | **patch#1 + patch#4**,O2 合流;含 migration 76/77 `servers.read_only`、九条写面 403、未鉴权先 401 |
| `2a10978` | 12-10 | `fix(agent): periodic heartbeat push; core marks silent agents offline` | patch#3 本体 |
| `b304515` | 12-10 | `merge: agent heartbeat push + core agent-offline sweep (patch#3)` | **patch#3** |
| `ca1795c` | 12-10 | `fix(agent): surface reqwest source in heartbeat failure logs` | 12-10 诊断轮产物(无编号) |
| `78395a4` | 12-10 | `merge: heartbeat failure-cause logging` | **本地 HEAD** |
| `602d122` 起 7 个 | 12-10/11 | servers `last_heartbeat` RFC3339 / stacks `server_id` 绑定 / 栈状态 agent 实况 + project 标签聚合 / `services.name` 原值 + unbind / agent deploy 400 / deploy 按 `server_id` 路由 | **无任何编号** |

⇒ 编号只出现在 **#1 / #3 / #4**,且 #1 与 #4 同批合流;#2 从未在标题出现过 ⇒ 编号带**跳号**,说明它是**会话侧计划表**的序号(合流时只提与合流相关的号),不是 commit 序列号。

## 四、未决与最大可能性排序

| 排序 | 假设 | 依据 | 反证 / 缺口 |
| --- | --- | --- | --- |
| **1(最可能)** | patch#6/#7 是**已丢会话里的计划编号**,对应 fork 上 12-11 那 7 个无标签提交中的两组(①stacks `server_id` 绑定 + 状态聚合族 ②deploy 按 `server_id` 路由族),**从未以 #N 命名落盘** | 本地 HEAD 之后恰好只有这两组未编号工作,且都属「agent 纳管闭环」同一战役;编号跳号(=计划序号)已被 #1/#4/#3 证实 | 编号与提交的**一一映射无任何书面锚**;不能反推哪个是 6 哪个是 7 |
| 2 | patch#6/#7 是**本地尚未 push 的改动**(工作树 / `.claude/` 内产物) | 原单提到本地有未跟踪 `.claude/` 目录 | 本面无仓访问,**未执行**;只能由有仓面的人跑 §五 命令 |
| 3 | patch#7 = 「域名纯登记」方向 | 派单假设;Pier 侧 `domains` 表已有 `dns_status/dns_ips` 面(`crates/pier-core/src/api/domains.rs`),`POST /api/v1/domains` 现存形态会连带写 Traefik 配置 ⇒「只登记不代理」确实是可开的一刀 | **fork 自 agent 系列起无一笔 domains 改动**;上游 domain 相关仅 issue #15/#17。⇒ 若成立,它是**未开工的计划项**,不是既有件 |
| 4(几乎可排除) | patch#6/#7 是 gist / brain.md 笔记 / GitHub PR | — | 三面均已实测 0 命中;PR 面 upstream 零 PR、fork 零 PR |

## 五、有仓面者可直接复跑的取证(本面未执行)

```bash
cd ~/repos/ai-ccoe/Pier
git fetch --all --tags && git remote -v && git branch -a && git stash list
git log --all --grep='patch' --oneline
git log --oneline 78395a4..origin/main        # 应为 7 个(见 §三)
git status --porcelain                         # 未提交改动 = 假设 2 的判据
grep -rn 'patch#\?6\|patch#\?7' .claude/ docs/ 2>/dev/null | head -40
git log -p --all --grep='domain' --oneline | head -20
```

## 六、边界

- 未改动任何仓、任何 fork、任何 DAG 节点;GitHub 面全程只读(`get_commit` / `compare` / `search_*` / 只读 curl 到 api.github.com)。
- 零凭据值:本页只出现仓名、分支名、SHA、日期、标题;无 token、无 env 值。
- 未开隐藏笔记(`include_hidden` 未启用)——若 owner 有隐藏 patch 笔记,本页「0 命中」结论需按隐藏面复核。
- patch#6/#7 的**定义**仍为未决:**不引用为已落地事实**;「域名管理归位」单若要用「域名纯登记」,应按「新开一刀」写方案,引用本页作为「无既有件」的反证,而非引用 patch#7。
