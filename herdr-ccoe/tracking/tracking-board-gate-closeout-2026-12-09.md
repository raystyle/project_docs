---
adr: false
title: 2026-12-09 晚 黑板闸/语义图 收工终验账
date: 2026-12-09
tags: [board, gate, semantic-graph, closeout, eve-ccoe]
---

# 2026-12-09 晚:黑板两闸 + semantic_graph 收工终验

前置:18:09:42 重建(bundle 重打)+ 18:09:52 重启(pid 10074, `eve dev --resume`)。本账是**重启后**的 live 复测,不是执行面自报转述。

## 三项 live 判据(全部经独立数据面复测)

| 项 | 判据 | 实测 | verdict |
| --- | --- | --- | --- |
| B1 | semantic_graph imports > 0 | `node agent/lib/graph-compile.mjs app` → `{files:300, modules:224, calls:175}`, `moduleKinds[0]={kind:imports,n:224}`;`semantic-graph.test.ts` 12/12 pass(含该断言 `imports 为 0 = 那一趟没跑`) | ✅ |
| B2 | 两闸新码进包 | 产物 `app/.output/server/_chunks/node-server.mjs`(mtime 18:09:42,1,585,287 B)逐标记 grep -c:`board/G2:state-word`=1、`board/A3:secret-shape`=1、`isPathShape`=2、`stripPathShapes`=2、`STATE_KEY_CTX_RE`=2、`looksLikeSecret`=3(备证 `board/G4:clear-disabled`=1) | ✅ |
| C | A3 路径形放行 + 32hex 拒 | **活体写面**(board post → `projectOrThrow`)双跑:负控 `9f86d081884c7d659a2feaa0c55ad015` → `BoardGateError [board/A3:secret-shape]` 拒写、0 落库;正控裸绝对路径 + file:line 锚 → `ok:true, id=27, len=171, keyHash6=78754d` | ✅ |

负控不可省的理由:正控只证「那条路径通」,负控才证「那条路径被挡住」;本次两项同一闸门、同一活体入口,故并跑。

## 测试面
`node --test 'agent/**/*.test.ts'` → **tests 156 / pass 156 / fail 0**(duration 6724ms)。

## 未复现项(unverified,不采信)
- 「瘦身终态 1,199 行 / 118,596 字节」:仓内按**精确字节** `find -size 118596c` 与**精确行数** `wc -l` 两口径 **0 命中**;扩到 `~/repos ~/.ccoe ~/.eve ~/.local ~/Library/Application Support` + `~` maxdepth 6 仍 **0 命中**;`git status --short` 为空(改动在 HEAD 9450175)。⇒ 记 unverified,待给路径/口径后定点复取,不按已交付计。

## 黑板清场态
- `bb:env:final-verify-6d785cb:verifier` / `bb:env:a3hex-1:verifier`:清前有值,**本次 get 均 null** ⇒ 已清(owner 侧 admin clear 落实,我方独立读到空)。
- 残留知会:`bb:msg:a3-live-probe` id=27(本次 A3 正控落库,1 条;属 bb:msg 面 ⇒ 24h TTL / 下次 admin clear 一并清,不是 kv 键)。
- owner 报 `bb:env` 剩 2 键(stageb-r3 / t-verify-a)为测试期残留,归清场批,本面未动。

## 三件待裁:owner 预答(2026-12-09 晚,记录在案)
1. **push**:暂不 push —— 今日变更面大,先跑一晚观察,明早 owner 批。
2. **A3 git 短 SHA 族**:不扩 —— 段长判据成本大于收益,今日路径白名单(裸绝对路径 / file:line 锚)已够用,遇到再说。
3. **verifier 白名单加 sort/uniq/cut/tr/find 只读形**:开单排明天 —— 今日测试面已够大。

## 自省(本圈一句)
三项终验 = 真纵深(改的是 live 写面与产物,复测须在重启后);三项互不依赖 ⇒ 已并行(executor 取仓内/产物证据 + 根面同时打 A3 正负控),不拆。唯一空转风险点是「瘦身数值」——无锚点的数字不该进验收表,下次要数先要锚。


## 补记·瘦身两数的口径(t29 答复,2026-12-09 收工后)

原报「1,199 行 / 118,596 字节」是**聚合口径,不是单文件** ⇒ 本账前文「find 精确字节/精确行数 0 命中」不构成否定,是检索面用错了(拿单文件口径去找聚合量)。

- 1,199 行 = 三类 23 份文档的 `wc -l` 之和:根 instructions(98)+ 七 skill(550)+ 十五面 instructions(551)。
- 118,596 字节 = 同 23 份的 `stat` 字节和。
- 基准 6d785cb 侧对应 1,693 / 158,163。
- **结案真指标 = 非空行 824(−30.5%)**(已交付数,非本次实测)。

明早复取命令(口径写死,避免第二次试错):
`wc -l app/agent/instructions.md app/agent/skills/*/SKILL.md app/agent/subagents/*/instructions.md`
`stat -f %z <同 23 份> | 求和`
> 注:七 skill ×1 + 十五面 ×1 + 根 ×1 = 23 份;若实测文件数不符,先查 skill / subagent 目录是否有新增或改名,不先怀疑数值。

**状态**:口径已澄清且已入账;两数本身**仍未由我方复算** ⇒ 保持 `unverified → 待明早按聚合口径复取`,不因解释成立就转成已验。

## 收工
十五小时窗关闭。本账为交接锚点,明早窗口从本账 + [[tracking-librarian-ledger]] 接。
