---
name: pier-patch-series-provenance
title: Pier patch#1..#7 溯源考证(编号载体 = fork raystyle/Pier 提交链)— 假设 1 已定案
status: active
date: 2026-12-11
tags: [research, pier, patch, fork, provenance, ccoe-agent]
---

# Pier patch 系列溯源考证(2026-12-11 · curator)

> **口径**:只读研究,零仓内写、零凭据值。凡未经本面复跑者标「本面未取 / 未执行」;实测项给命令形与读数。
> **源单**:commander「patch#6/#7 考证」——为「域名管理归位」单做前置:若 patch#7 = 「域名纯登记」方向,方案将直接引用它。
> **更新(2026-12-11 第二版,本轮回写)**:commander 侧已补齐 6 条命令读数(见 **§4.3**),**假设 1 成立定案**。本页只做 `§四` 改写 + `§二/§五/§六` 加指针与状态,`§一/§三` 保持原文不动(沿革纪律)。

## 一、裁定

1. **patch 编号的载体找到了**:不是 commit 标题里的全局编号,而是 **fork `raystyle/Pier`(public fork of `joveptesg/Pier`)主分支提交链**上的合流提交标题 `merge: … (patch#N)`。本地仓 `~/repos/ai-ccoe/Pier` HEAD `78395a4` = 该 fork 上真实存在的提交(`merge: heartbeat failure-cause logging`,2026-12-10,author `raystyle`)。
2. **fork 主分支比本地 HEAD 多 7 个提交**(2026-12-10 一个 + 2026-12-11 六个),全部**无 `patch#N` 标签**:栈 `server_id` 绑定/回读、compose 栈状态按 agent 实况与 `com.docker.compose.project` 标签聚合、`services.name` 原值口径 + unbind 置空、agent deploy 错误 400 化、compose deploy 按 `server_id` 路由到 agent 通道 + 栈名归一。
3. **patch#6 / patch#7 在四个面均无落地物**:仓内(fork + upstream 全分支/全提交/PR/issue)、gist、brain.md(含隐藏笔记未开)。⇒ 这两个编号**当前只存在于已丢的会话上下文/派单口径里**,属「计划编号」而非「已落地件」。**「域名纯登记」方向在 fork 提交链上零证据**(自 agent 系列起无一笔 domains 改动)。

## 二、证据链

> **2026-12-11 更新**:本章 = 本面(curator)首轮可执行的面;`git` 面命令于 2026-12-11 由 **commander 侧复跑**,读数与判读见 **§4.3**(本章表格未改,留作首轮留痕)。

| 面 | 做法 | 结果 |
| --- | --- | --- |
| 本地 | `ls ~/repos/ai-ccoe/Pier`、`which git` | **本面不可执行**:沙箱无 `~/repos`、无 `git` 二进制(cwd `/workspace` 空)。⚠ 首轮 step1(fetch/grep/stash/`.claude`)未跑;已于 2026-12-11 由 commander 侧复跑(§4.3) |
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
| `602d122` 起 7 个 | 12-10/11 | servers `last_heartbeat` RFC3339 / stacks `server_id` 绑定 / 栈状态 agent 实况 + project 标签聚合 / `services.name` 原值 + unbind / agent deploy 400 / deploy 按 `server_id` 路由 | **无任何编号**(逐条 SHA 与族归属见 **§4.3**) |

⇒ 编号只出现在 **#1 / #3 / #4**,且 #1 与 #4 同批合流;#2 从未在标题出现过 ⇒ 编号带**跳号**,说明它是**会话侧计划表**的序号(合流时只提与合流相关的号),不是 commit 序列号。

## 四、定案(2026-12-11 回写;commander 侧读数已补齐)

### 4.1 定案

**假设 1 成立,定案**:patch#6 / patch#7 = **已丢会话里的计划编号**,对应 fork main 领先本地 HEAD 的 **7 个提交中的两个族**(① stacks `server_id` 绑定族 ② deploy 路由族);**本地无未 push 的 patch 工作**;**#7 不是「域名纯登记」既有件** —— 该方向要**新开一刀**。

owner 本轮口径:**「patch#1-6 已六件」** ⇒ 补丁流是**正式机制**,方向是**双向**的(fork 上修 → 反哺上游 PR),不是本地私记。

### 4.2 定案表(原「未决与最大可能性排序」逐条收口)

| 原序 | 假设 | 判定 | 依据 |
| --- | --- | --- | --- |
| 1 | 已丢会话的计划编号 = 12-11 那 7 个无标签提交中的两个族 | **成立 · 定案** | 本地 HEAD 之后恰好只剩这两族未编号工作,且同属「agent 纳管闭环」战役;编号跳号(= 计划序号)已被 #1/#4/#3 证实;`git log 78395a4..origin/main` = 7 个提交(§4.3 读数 1) |
| 2 | 本地尚未 push 的改动(工作树 / `.claude/` 内产物) | **排除** | `git status --porcelain` 仅 `?? .claude/`(未跟踪);`.claude/` 内只有 `state/`(46 项,12-10 22:32 建),`grep "patch"` **零命中**(§4.3 读数 2/3) |
| 3 | patch#7 = 「域名纯登记」方向 | **排除(在「既有件」意义上)** | 7 个提交**无一笔 domains 改动**;上游 domain 相关仅 issue #15/#17。⇒ 若要做,是**未开工的计划项**,按「新开一刀」写方案,引用本页作「无既有件」反证 |
| 4 | patch#6/#7 是 gist / brain.md / GitHub PR | 已排除 | 三面 0 命中;PR 面 upstream 0、fork 0(§二) |

### 4.3 证据链(commander 侧复跑 2026-12-11 · **本面未复跑**)

**读数 1 —— `git fetch origin` 后 `78395a4..origin/main` = 7 个提交**(与本页 §二 compare 的 `ahead_by=7` 一致):

| # | SHA | 提交(摘要) | 族(按标题归,推断) |
| --- | --- | --- | --- |
| 1 | `602d122` | servers `last_heartbeat` RFC3339 | (servers 心跳面色值面) |
| 2 | `93ba79c` | stacks `server_id` 绑定回读 | ① stacks `server_id` 绑定族 |
| 3 | `db7c6bd` | 栈状态按 agent 实况 | ① |
| 4 | `cfdb653` | project 标签聚合 | ① |
| 5 | `fc23f4a` | `services.name` 原值 + unbind | ① |
| 6 | `8cad648` | agent deploy 400 化 | ② deploy 路由族 |
| 7 | `496d9b6` | compose 按 `server_id` 路由 + 栈名归一 | ② |

> 「族」列是**本面按提交标题归的推断**,提交本身不带族标签;`602d122` 属 servers 心跳面,**不落在两族内** ⇒ 7 提交 = 两族 + 1 笔外围色值提交。这条不改变定案(定案的宾语是「编号的类别」,不是逐笔映射)。

**读数 2 —— `git status --porcelain`** = 仅 **`?? .claude/`**(未跟踪)⇒ 工作树**无未提交 / 未 push 的 patch 改动** ⇒ 假设 2 判据为否。

**读数 3 —— `.claude/` 内容盘点**:只有 `state/` 目录(**46 项**,建于 **12-10 22:32**);`grep "patch"` 在该目录**零命中** ⇒ `.claude/` 内无 patch 产物、也无 patch 计划残留。

### 4.4 定案的强度与边界(引用时必须一起引)

1. 定案的是**「编号归属哪一类」**,不是**「#6/#7 → 具体哪两笔 SHA」**:7 个提交无 `patch#N` 标签,**不能反推哪个是 6、哪个是 7**。
2. 定案的证据是**否定式**的(工作树干净 + `.claude/` 无 patch 字样 + 只剩两族未编号工作)+ **机制式**的(编号跳号 = 计划序号;owner 口径 patch#1-6 已六件)⇒ 强度高于首轮的「最大可能性排序」,但仍**不到「逐笔可指认」**。
3. 「域名纯登记」方向仍**零仓内证据**:本定案只排除它「是既有 patch#7」,**不排除**它值得做。
4. 本面(curator)**未复跑任何 git 命令**(沙箱无 `git` / 无 `~/repos`)⇒ §4.3 三笔读数**全部是 commander 侧转述**,引用时须同写这一点(口径同 case-ledger #51)。

## 五、取证命令形(已由 commander 侧于 2026-12-11 复跑;读数见 §4.3,命令形保留供再取证)

```bash
cd ~/repos/ai-ccoe/Pier
git fetch --all --tags && git remote -v && git branch -a && git stash list
git log --all --grep='patch' --oneline
git log --oneline 78395a4..origin/main        # 已复跑:7 个(§4.3 读数 1)
git status --porcelain                         # 已复跑:仅 ?? .claude/(§4.3 读数 2)
grep -rn 'patch#\?6\|patch#\?7' .claude/ docs/ 2>/dev/null | head -40   # 已复跑:.claude/ 零命中(§4.3 读数 3)
git log -p --all --grep='domain' --oneline | head -20
```

> **仍未复跑的三条**:`git log --all --grep='patch'`、`git stash list`、`git log -p --all --grep='domain'`。前两条只补强「无 patch 提交 / 无 stash」,不改变定案;第三条只服务「域名纯登记是否曾开工」的独立诉求 —— 「域名管理归位」单若要引用,建议同批补跑第三条。

## 六、边界

- 未改动任何仓、任何 fork、任何 DAG 节点;GitHub 面全程只读(`get_commit` / `compare` / `search_*` / 只读 curl 到 api.github.com)。
- 零凭据值:本页只出现仓名、分支名、SHA、日期、标题;无 token、无 env 值。
- 未开隐藏笔记(`include_hidden` 未启用)—— 若 owner 有隐藏 patch 笔记,本页「0 命中」结论需按隐藏面复核。
- **patch#6/#7 的定义:已定案(2026-12-11,见 §4.1)** —— 可引用为「计划编号,对应两族未编号工作」;**不可**引用为「已落地的 patch#6/#7 提交」,也**不可**引用为「域名纯登记既有件」。
- 「域名管理归位」单的正确引用形:引用 §4.4-3 作「无既有件」的反证 + §4.4-1 作「无法逐笔指认」的强度限定;方案按「新开一刀」写。
