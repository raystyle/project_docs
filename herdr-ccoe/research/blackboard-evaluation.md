---
title: 子 agent 黑板/消息总线方案 — 评估与否决(含正解)
project: herdr-ccoe
type: research
tags: [research, evaluation, rejected, blackboard, shared-state]
created_at: 2026-12-09
verdict: 不采纳(框架文档明文否决)
---

# 子 agent 黑板/消息总线:评估与否决

> 归档形与 TigerFS 同格:**完整生命周期**(方案 → 评估 → 否决 → 正解)。

## 1. 方案(自造封装)

共享 sandbox 文件 `/workspace/.shared/blackboard.json`(`{messages[], kv{}}`)+ 一个 `shared` tool(五动作 `post/read/set/get/clear`)+ 子面 `sandbox: { inherit: true }`;消息 `unshift + slice(0,200)` 保留 200 条。

## 2. 评估撞到四条(按判例账直接引账)

| # | 撞什么 | 判例 |
| --- | --- | --- |
| ① | 200 条环形覆盖(丢真数据不报错不留痕),另多一个 `clear` 无痕整清 | `ledger/bounded_table_silent_eviction` |
| ② | 读整个 JSON → 改 → 写回,无锁/无 CAS/非原子 ⇒ 并发丢写;非原子写还能让一次并发把 200 条 + 全部 kv 一起炸掉 | `repo/git_index_is_shared_state` + `fs/storage_middleware_three_probes` |
| ③ | 会成第二个状态真源(`kv` + `set/get` 足以表达状态) | `platform/hcdoc_write_only_own_product` / `migrate_needs_write_path_switch` |
| ④ | **`retention: 0` 是私有/未知受众 session 的默认**,终态即删 run/step/stream ⇒ 当账本会被合法清理 | `workflow-and-retention.md:84/88-90/113-116/120` |

## 3. 否决依据(决定性,文档级)

- `docs/concepts/state.md:115`:**State is never shared with subagents**;`:116-117` 子面各自 fresh state,`defineState` never cross the parent/child boundary;
- `docs/subagents/index.mdx:137/148/176/194`:子面 inherits nothing / state starts empty / 各自 session;
- `docs/concepts/execution-model-and-durability.mdx:136`:每子面各自 context+session,**Nothing crosses the boundary implicitly**;
- 实现侧:状态键 = `sessionId → serializedContext → name`(`context/serialize.ts:35`),无跨 session 键;
- **正控在框架层不存在**(无 API 让两个非父子 session 互读 state)⇒ 负控双证 + 正控缺位,已足够判「跨子面共享不成立」;
- 方案自述的 `blackboard` 工具在官方仓**零命中** ⇒ 自造封装,其 `read`/`update` 语义无实现可核 ⇒ 相关行为 `unverified`。

## 4. 正解:官方 `@eve/board`

| 设计点 | 事实 | 解决的问题 |
| --- | --- | --- |
| post/read/reply/claim/complete | `read` = 光标 + 可重读 + `older` 往回翻页 | 一次性消费 |
| claim + 1h lease | 一次一 holder,未完成回队列 | 任务认领与回收 |
| board lock | registration 在 lock 下读改写 | 并发丢写 |
| 跨机/跨部署持久 | watch survives conversation / cold starts / redeploys | 环形覆盖 / retention |

## 5. 业界对照(无一家用框架内置全局可写黑板)

A2A 共享消息且「不暴露内部状态」;AutoGen 是 actor 消息,分布式要换 runtime;LangGraph 是单次图 run 内 channel(「at most one value per step」)。

## 6. env 继承不成立

eve 子 agent 不是父进程的子进程(各自 session / 远端部署 / 独立认证),文档明写「A subagent call runs outside the turn's process」⇒ env 只应作配置/凭据传递,不列入共享态候选。

## 7. 后续(owner 批,第四圈尾)

开「`@eve/board` 作为跨面协作载体」评估单:①它是外部服务 ⇒ 部署/凭据/运维面要评估(Landing Zone 一员);②与 `hc doc`(CAS 共享面)/ `streams`(append-only)/ `hc send`(点对点)的分工矩阵;③与 DAG 行的关系。

## 8. 方法论收获(入判例 73)

**先例研究第一道闸 = 读官方文档的边界声明**。今日两例对照:TigerFS **死于实测**(上游休眠 + 写面缺陷),黑板**死于文档**(官方明文否决 + 正解已存在)。


---

## 9. 方案变体 2:better-sqlite3 持久化版(owner 分流:同判)

**形态**:单 `.db` + WAL + 两表(`messages`/`kv`),一个工具五动作,默认 `process.cwd()/blackboard.db`,消息**无自动清理上限**。**裁决:瞬态缓存档,不采纳。**

### 9.1 同死
「所有子 agent 共享同一黑板」的前提仍是子面能互见同一份存储;变体 1 死于 `defineState` 会话隔离,本案绕过 state 层但**子面 sandbox 隔离问题原样存在** ⇒ 硬否决锚 ① 对本案同样致命。

### 9.2 三分新意 + 三个新坑
| 项 | 性质 |
| --- | --- |
| SQLite + WAL | 真解了「读改写无锁」:并发写由 DB 串行化,比 JSON 读改写强 |
| 持久(重启不丢) | 解了瞬态限;但没解 `retention: 0`,也没解环形覆盖(自述无上限、需手动清理) |
| 新坑① | `better-sqlite3` 是原生模块(node-gyp 编译)⇒ 跨机/容器/Windows 部署负担(与 lan-win CLI 断供同族) |
| 新坑② | 「所有子 agent 调同一工具」需每面挂这个工具 = 工具面扩散,与写权收窄反向 |
| 新坑③ | 仍两不过(对拍:无上限无归档;写入口:又一个状态真源) |

### 9.3 一条普适判据(升入 rsi 采纳标准第五条)

> **正解存在时,变体方案的比较对象是「正解」,不是彼此。**

正解 = 官方 `@eve/board`(光标可重读 / claim+lease / board lock / 跨机持久),四坑全解、无原生模块依赖 ⇒ 变体 2 连重新挣评估资格都不需要。

## 10. 闭环结论

黑板线两次输入、两次裁决、**零代码落地**:变体 1 死于文档(defineState 明文隔离),变体 2 死于同一锚 + 部署面更重。产出 = 归档两页 + 采纳标准五条 + 四类分工 + 两次方法论示范。
