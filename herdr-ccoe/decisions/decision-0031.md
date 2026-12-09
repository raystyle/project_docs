---
adr: true
title: tigerfs-no-production-and-experiment-face-ban
status: proposed
date: 2026-12-09
tags: [decision, adr, tigerfs, postgres, storage-seam, no-production, loopback-trust, credentials]
source_note: "由 owner 2026-12-09 三批（批1 卡号与镜像 / 批2 「不投产」三段措辞 / 批3 §5 制度句）+ 同日追加批（§8 三条：loopback trust 入账 / 多机清单＝预案 / H6 修正）逐条批准后落盘；hc 侧同文 arch-card-0006；采纳事实记 §10，不靠 status 位（沿 decision-0028 §15 / 0029 §14 / 0030 §15 实践）"
---

<!-- 状态：owner 于 2026-12-09 三批全过（批1 卡号与镜像 / 批2 「不投产」三段措辞 / 批3 §5 制度句），同日追加批裁 §8 三条（loopback trust 入账 / 多机清单＝预案 / H6 修正）。按 decision-0028 §15、0029 §14、0030 §15 的既有实践，frontmatter 与 hc 0_meta 一律保留 status: proposed，采纳事实记 §10，不靠 status 位。 -->

# TigerFS 作落点的红线段：判「不投产」、实验面五条禁令与接缝纪律

> 本卡边界：不改代码、不派单、不碰凭据值（全篇只点键名与机制，不落任何值）、不动 tracking/ 索引与 decisions/README 索引【归 librarian】、不写 case-ledger【归 review 追加面】。
> hc 侧同文：arch-card-0006【version 1】；brainmd 镜像：herdr-ccoe/decisions/decision-0031.md。
> 取证面：本面无一等执行工具。标 [exec 锚] ＝ executor/owner 面实测转引，本面未复核原始输出；标 [转引] ＝ researcher 证据包内容；标 [gh 复核] ＝ 本面只读检索所得；标 [裁] ＝ owner 裁决。

## §0 时间锚与 H2 两分句纪律

- 卡生成时刻：2026-12-09T03:10:38Z【brainmd_current_datetime】。
- 裁决时刻：2026-12-09（owner 三批 + 追加批，同轮）【裁】。
- 90 天钟：观测锚取 §2 最近 push；计量单位只认**功能提交**，见 §2 推断纪律。

### H2-a 判 refuted 的是「可作热写落点」假设

「热写落点」假设的成立要件是三条同时成立：并发写安全、崩溃或杀进程后一致可复读、与既有写入面共存。三条里任一条没有一手证据，假设即判 **refuted**——是 refuted，不是「待定」，也不是「部分成立」。把未证读成待定，会让假设在下一次讨论里以「还没否掉」的形复活。**故：refuted 的是「可作热写落点」这个假设。**

### H2-b 判 verified 的是观察子句

被证实的只是那次实验里**实际被观测到的那一句**：单机、单次、无并发压力的观测记录。原始日志在 researcher 证据包，本面未复核；本卡只承接其判性，不放大其范围。**故：verified 的是观察子句。**

### H2-c 硬纪律（与 verify/empty_glob_silent_pass 同族）

**把观察子句读成「并发安全已验证」＝ 误读。**

理由：verify/empty_glob_silent_pass 的失败形是「分母为空 ⇒ 绿是空集绿」；本条的失败形是「断言范围被偷偷扩写 ⇒ 一句观测被读成一句全称断言」。两者同属**验证语义的分句纪律**——一条绿色或一句成立，只能覆盖它实际覆盖的那一格，不得外延；而外延通常发生在转述链上（卡 → 派单 → 实现 → 复盘），每一跳都合理，合起来就成了一个没人签过字的新结论。

落地形：本卡全篇只允许两句写法——**refuted 假设**、**verified 子句**。任何一处（含引用本卡的下游文档）出现「并发安全已验证」「TigerFS 已验证」形，该处结论一律作废重判。

## §1 决策项【一句话】

**本卡不回答「TigerFS 好不好用」，只回答：它可不可以作落点、作到什么程度、红线画在哪、什么条件下红线才可能解开。**

判定：**不投产。**

## §2 事实底座【本面只读复核】

| 锚 | 值 | 来源 |
|---|---|---|
| 上游 | timescale/tigerfs ——「Mount PostgreSQL as a filesystem. Build apps with files, explore databases with ls and cat. Every write is logged and undoable.」 | [gh 复核 2026-12-09T03:10Z] |
| 语言 / 许可 | Go / MIT | 同上 |
| 热度 | ★ 726 | 同上 |
| 最近 push | 2026-11-03 | 同上 |
| 本仓引用面 | 仓内 grep tigerfs 0 命中 ⇒ 零引用写入 | [转引 owner 面实测] |

**推断纪律（本卡新增）**：**push 时间不等于功能提交时间。** §4-5 的 90 天钟只认功能提交；拿 pushed 时间戳当计量单位，两个方向都会错——既可能把「只是 tag 或 CI 的推送」读成「仍有功能提交」而误留红线，也可能把「功能提交早于最近一次 push」读成「已停更」而误解红线。判这条必须看 commit 内容，不看推送戳。

**旁证不入判**：README 里「Every write is logged and undoable」是**产品叙述**，不是并发安全证据；它属 H2-b 的观察子句语境，不得反推 H2-a。

## §3 判「不投产」≠ 判「不用」【核心分句】

**「不投产」＝ 红线判**：钉的是**落点**——TigerFS 不得出现在任何生产链、生产库、生产回退路径上。
**「不用」＝ 能力判**：说的是**手上的可用性**——实验面照常可用、可测、可试错、可再取证。

两者混为一谈会出两种方向相反的事故：

1. **把「不投产」读成「不许碰」** ⇒ 实验面被自我封锁，证据再也不会增长，§4 的解除条件**永远无法被满足**；红线于是从「暂不投产」退化成「永不评估」，这既不是 owner 的裁，也不可逆。
2. **把「不用」读成「已投产」** ⇒ 有人拿实验架的观察子句去接生产（正是 §0-c 那条误读的执行形），出事时才发现红线本来就在。

**故：本卡的红线只钉在落点上，不钉在手能不能碰。** 也正因为这条分句，§5 的禁令写的是「不进什么」，不是「不许做什么」。

## §4 红线解除条件（退出条件 5 条）

红线不靠时间、不靠默认、不靠沉默解除。**五条同时成立**才允许重开「投产」议题；缺一条即维持不投产。

| # | 条件 | 判据（机读或可复核） | 现状 |
|---|---|---|---|
| 1 | **并发安全有一手证据** | 维护者确认的并发写路径论述 + 可复跑的测试或 issue 结论；**不接受 README 叙述与单次观测** | 未满足【H2-a：refuted】 |
| 2 | **崩溃一致性有实测** | kill -9 与掉电后复读一致；「undoable」承诺能真回放 | 未满足 |
| 3 | **落点隔离可机读** | 实验实例的监听面被断言钉在 loopback；非本机连接必须 TLS 且显式裁过（§8-1、§8-2） | 部分具备：现状只监听 loopback【exec 锚】，但无回归断言 |
| 4 | **回退不需要 TigerFS 在场** | 关掉 TigerFS 后原真源仍可读；任一实验产出可退回文件或 PG 原生表 | 未验 |
| 5 | **上游 90 天内仍无功能提交 ⇒ 红线不解除 ⇒ 实验面永不自动升级为投产** | 以上游**功能提交**为准（非 push 戳，见 §2），90 天窗滚动计算 | 契约已立，计时器未启动 |

**第 5 条附则【owner 明令加句】**：**升投产必须重过退役闸门 + 实测，不得靠时间漂移自动转正。**

附则的理由：所有「等它稳定一段时间再说」的口头约定，都会在无人记得起点的情况下变成「已经在用了」。故第 5 条写成**反向**——时间流逝只在**维持**红线这一侧有效（无功能提交 ⇒ 红线继续），**永不在解除侧生效**（时间过了 ≠ 自动可投产）。转正只有一个入口：**重过退役闸门 + 实测**，且用的就是今天判不投产的同一套判据。

## §5 接缝纪律

### §5.1 实验面禁令五条

| # | 禁令 | 判据（怎么查） | 失效形（怎么坏） |
|---|---|---|---|
| 1 | **不进生产链** | 任何生产服务的连接串 / publish / mount 面不出现 TigerFS | 「先接通再说」把实验实例挂进生产容器 |
| 2 | **不进 CI 门** | 任何 CI job 不依赖 TigerFS 在场 | 守卫测试在 TigerFS 缺席时红 ⇒ 门被实验面绑架 |
| 3 | **不承载唯一真源** | 任一数据集关掉 TigerFS 后仍可读 | 只有挂载点里那一份，卸挂即失 |
| 4 | **不作回退路径** | 回滚方案文本里不出现「退到 TigerFS」 | 事故时退路是一个实验面组件 |
| 5 | **macOS 不作落点** | 方案内不出现 macOS 安装 / 挂载形（含 macFUSE 类安装包） | 开发机先跑通，再「顺手」当服务端 |

### §5.2 制度句【owner 批，硬条款，形同第 6 项约束且强度更高】

> **禁止把 TigerFS 指向任何既有生产库(含 OpenObserve 的 PG)。**

**理由句【owner 原话】**：**「最容易出事的不是今天的决策，是半年后某个想省事的深夜。」**

这条以**制度句**而不是**提醒**的形存在，正是因为这个理由：提醒只对读到的人生效，制度句对没读到的人也生效；而那个深夜的「省事」不会先去翻本卡的坑清单——它会直接改一个连接串，然后把一个实验架的写入面接到生产库上。禁令 1 到 5 管的是**链**，这条管的是**库**：链断了还能重建，库被实验面写过就不再能推定干净。

注：本条是 §5.1 之外的第 6 项约束，与禁令五条**同批生效**；它不进禁令清单的编号，是因为它的适用面比「实验面」宽——**任何面都不许**。

## §6 验证锚【可执行】

1. **监听见**：任一实验实例的 5432 只出现在 127.0.0.1（docker port 或 ss 输出断言），无 0.0.0.0、无 tailnet 地址。
2. **解耦见**：关掉 TigerFS 后原真源仍可读（一读一验，不需建环境）。
3. **零引用见**：仓内 grep tigerfs 0 命中 ⇒ 该键当前无消费方，写入属零引用写入。
4. **90 天可见**：以上游功能提交时间戳算窗，不看 star、不看 push 戳、不看 README。
5. **分句见**：任何转述本卡的文本必须能分开报 refuted 与 verified 两句；出现「并发安全已验证」即判越读、结论作废（§0-c）。

## §7 坑清单

| 坑 | 避法 |
|---|---|
| 「不投产」被读成「不许碰」⇒ 证据永不再增长，红线退化成永不评估 | §3 分句 + 实验面显式保留可用性 |
| 观察子句被读成全称断言（卡 → 派单 → 实现 → 复盘，每跳都合理） | §0-c 硬纪律 + §6-5 分句见 |
| 拿 push 时间戳算 90 天 | §2 推断纪律：只认功能提交 |
| README 的 logged and undoable 被当并发证据 | §2 旁证不入判 |
| 「等稳定再说」被时间漂移自动转正 | §4-5 反向时钟 + 附则：只走重过闸门 + 实测 |
| 实验实例被「先接通」挂进生产 | §5.1-1 判据落在连接串 / publish / mount 面 |
| loopback trust 被当成「已经要口令了」 | §8.1：隔离靠监听面不靠口令；开 publish 前必须处理 trust |
| 一个 role 口令铺到多机 ⇒ 无法按端吊销 | §8.2-3：按端吊销须每机一 role / 一口令（DDL），属预案 |
| 「每台挂载机各一份凭据」被当成现状 | §8.3 H6 修正：现状只有 lan-linux 本机一个消费方 |

## §8 拓扑与凭据面实况【owner 裁 3 + H6 修正，追加批】

### §8.1 loopback trust 实况【owner 点名入账】

| 项 | 实读 / 实测 | 来源 |
|---|---|---|
| pg_hba.conf | 1) local all all trust；2) host all all 127.0.0.1/32 trust；3) host all all all scram-sha-256 | [exec 锚：owner 面实读] |
| 行为验 | 127.0.0.1:5432 **无口令可连** | [exec 锚] |

**卡内口径（不改弱）**：**当前拓扑（仅 publish 到 loopback）可接受，但必须点名——隔离靠的是「只监听 loopback」这一条监听面，不是口令。**

这与「容器 env 不是凭据真源」同族：那条防的是「以为 env 就是真源」，这条防的是**半年后有人把 publish 开到 tailnet 时，不知道 loopback trust 还开着**。前者信错真源，后者信错边界——同属「安全从一个没人点名的地方来」。

### §8.2 多机必做清单 ＝ 预案，不是待办【owner：多机今天不做】

TigerFS 已不投产，多机**本圈不做**。清单挂账，不入本圈执行：

1. 若要远端就近连，**必须改 publish 面 + 启用 TLS**——TigerFS 对非 localhost 强制 sslmode=require。
2. **是否显式删掉 loopback trust、是否强制 sslmode=require**，须**单独裁**（本卡不预裁，避免把预案写成决定）。
3. **多机共用一个 role 口令 ＝ 无法按端吊销** ⇒ 要按端撤销，须**每机一 role / 一口令（DDL 动作）**。

### §8.3 H6 修正：「每台挂载机各一份凭据」在现状下不成立

先前口径（每机各一份）由 owner 推翻，本卡按推翻后的写法：

- publish 只在 loopback ⇒ **只有 lan-linux 本机能连** ⇒ 凭据的分发面在多机方案落地前**只有一个消费方**。
- 为一个消费方去设计「每机一份」的分发与吊销，是给不存在的拓扑建制度。
- 补记：仓内 grep tigerfs **0 引用** ⇒ 该键属**零引用写入**，按金库纪律须 owner 显式背书——**已由 owner 批**（见 §10 追加批-3）。

### §8.4 键名与环境变量口径【owner 已批】

| 面 | 值 | 说明 |
|---|---|---|
| 金库键名 | **tigerfs_pg_password**（小写全称蛇形） | owner 口径是「**不用简称**」而不是「必须大写」；金库层小写全称是正形，与 openobserve_root_email ↔ OO_ROOT_EMAIL 同形 |
| env 名 | **TIGERFS_PG_PASSWORD** | — |
| 遗留键 | **不再新增第 4 个大写遗留键** | 大写遗留键只减不增 |
| 录值方式 | **owner 人工录一次** | 本卡不落任何值；值只在金库与运行面 |
| 长期解 | 非交互 stdin 入口 ⇒ **记入 surgeon 队列** | **不进本圈** |

## §9 连带改动与待补

| # | 改动 | 面 | 人批 |
|---|---|---|---|
| 1 | 本卡落盘：hc arch-card-0006 + brainmd decisions/decision-0031.md | architect 面 | **owner 三批全过**【裁】 |
| 2 | decisions/README 索引加本卡 | **librarian** | 本面**不写** |
| 3 | 判例沉淀（分句纪律同族于 verify/empty_glob_silent_pass；loopback trust 边界） | **review 面追加** | 本面**无写权** |
| 4 | 多机必做清单三条 | 预案挂账 | **本圈不执行** |
| 5 | 非交互 stdin 录值入口 | **surgeon 队列** | 不属本圈 |

**待补（落盘后仍开的口子）**：
1. §4-2 崩溃一致性**无实测**，卡内只作条件不作结论。
2. §4-3 的「无回归断言」：监听面目前靠惯例，没有机读守卫。
3. 上游功能提交未逐条核（§2 只给 push 锚）⇒ 90 天钟**尚无起点判定**，第 5 条目前是契约态。

## §10 采纳记录【owner，2026-12-09，逐条】

**批 1｜卡号与镜像**：hc **arch-card-0006**（新建，schema arch-card/1，键名照 0005 的 0_meta / 2_body_md 惯例）+ brainmd **herdr-ccoe/decisions/decision-0031.md** 镜像。不新增第 4 个编号、不跳号、不自创。

**批 2｜「不投产」三段措辞照写，不弱化**：
1. 判「不投产」≠ 判「不用」——落 §3。
2. 退出条件 5 条，第 5 条「上游 90 天内仍无功能提交 ⇒ 红线不解除 ⇒ 实验面永不自动升级为投产」，并加句「升投产必须重过退役闸门 + 实测，不得靠时间漂移自动转正」——落 §4-5 与附则。
3. 实验面禁令五条（不进生产链 / 不进 CI 门 / 不承载唯一真源 / 不作回退路径 / macOS 不作落点）——落 §5.1。

**批 3｜制度句入 §5 接缝纪律**：「禁止把 TigerFS 指向任何既有生产库(含 OpenObserve 的 PG)。」+ owner 理由句原话「最容易出事的不是今天的决策，是半年后某个想省事的深夜。」——落 §5.2；理由句用于解释**为什么用制度句而不是提醒**。

**追加批｜owner 裁 3 + H6 修正**：
1. loopback trust 实况点名入账（§8.1）：当前拓扑可接受，但隔离靠监听面不靠口令。
2. 多机必做清单 ＝ **预案不是待办**（§8.2）；多机今天不做；按端吊销须每机一 role / 一口令（DDL）。
3. **H6 修正**（§8.3）：现状下「每台挂载机各一份」**不成立**，凭据分发面只有一个消费方；零引用写入已由 owner 显式背书。
4. 键名 tigerfs_pg_password / env TIGERFS_PG_PASSWORD；不再新增第 4 个大写遗留键；owner 人工录一次，非交互 stdin 入口记 surgeon 队列长期解（§8.4）。

**§0 分句纪律**：owner 验收「refuted 的是『可作热写落点』假设 / verified 的是观察子句」，并要求把「把观察子句读成『并发安全已验证』＝ 误读」写成硬纪律，与 verify/empty_glob_silent_pass 同族——落 §0-a / §0-b / §0-c。

---

本卡边界重申：不改代码、不派单、不碰凭据值（全篇只点键名与机制）、不写 case-ledger、不写 decisions/README 索引、不移不改他人文档。凡属代码面、schema 面、surgeon 面动作，本卡只出规格与判据。

## §11 addendum【落盘后追加，2026-12-09；§0–§10 正文一字未改】

> 本节由 architect 面在接到 researcher 证据包 research-tigerfs-heatwrite【v1，as_of 2026-12-09】后追加。追加形＝**只增不改**：凡与正文不一致处一律写「更正为」，正文原句保留以便追溯。本节两侧（hc arch-card-0006 的 3_addendum 键 / 本笔记尾部）逐字一致。

### §11.1 90 天起点判定闭合（闭合 §9 待补 3）【转引 research-tigerfs-heatwrite v1】

| 锚 | 值 |
|---|---|
| last functional commit | 96d41a9fc6 ＝ **2026-06-02** |
| 末次 commit | fc7d11175f ＝ 2026-11-03，**chore(ci)**（非功能） |
| 近 90 天提交数 | 1（即上面那条 chore(ci)） |
| 提交总量 / 分布 | 584；2026-02-01 至 06-30 ＝ 380；2026-06-01 至 12-09 ＝ 9 |

**判定**：距 2026-12-09 已 **190 天**无功能提交 ⇒ §4-5「上游 90 天内仍无功能提交 ⇒ 红线不解除」的**维持侧成立**。

**更正为**（§4-5 现状列）：「契约已立，计时器未启动」→「**已判定：维持侧成立（190 天 ＞ 90 天），红线不解除**」；§9 待补 3「90 天钟尚无起点判定」→ **闭**（不再是契约态，有实测锚）。

**边界（必须同读）**：此更正**不构成投产的任何许可**，方向恰好相反——它把红线钉在「已成立」侧。§4-5 附则不变：升投产必须重过退役闸门 ＋ 实测，不得靠时间漂移自动转正。

### §11.2 与 research-tigerfs-heatwrite v1 逐条比对与更正清单

共比对 **14 组**（证据包 hypotheses H1–H4 ＋ anchors 全 13 个子集 ＋ unverified ＋ verdict_shape），逐条列下：

| # | 比对项（证据包出处） | 卡内现表述 | 判定 | 更正为 / 结论 |
|---|---|---|---|---|
| 1 | anchors.activity | §2 最近 push 2026-11-03；§4-5 现状「契约已立，计时器未启动」；§9 待补 3 | **更正（闭合）** | 见 §11.1：190 天无功能提交 ⇒ 维持侧成立、待补 3 闭 |
| 2 | hypotheses.H2 | §0-a「refuted 的是『可作热写落点』假设」＋§4-1 | **更正（术语，防误读）** | 证据包 H2 标签为「verified 但需改期待」，其内容是**负面锚**（无 advisory lock、无内容级乐观检查、同文件并发写＝last-write-wins、CAS 仅 rename）。**更正为**：H2 一律记作「verified 的是『无锁 ＋ last-write-wins』这一**机制现状**」，**不得**简写为「H2 verified」或「并发已验证」。与 §0-a **不冲突**：两者层级不同——证据包判「机制现状」，本卡判「能否当热写落点」 |
| 3 | hypotheses.H3 | §4-2 判据「『undoable』承诺能真回放」，现状「未满足」 | **更正（强度）** | H3 已 verified：.history/ ／ .savepoint/ ／ .undo/(id｜to-id｜to-savepoint)/.apply **机制存在**。**更正为**：§4-2 缺的**不是机制**，是**崩溃 / 掉电后的一致性实测**——机制存在 ≠ 崩溃一致性 |
| 4 | anchors.write_path | §4-2 现状「未满足」 | **更正（升级为反向锚）** | row.go:239-241 **Fsync 是 no-op**，数据靠 Flush 落库；只支持 offset 0 起写 / off==0 整体替换；nfs memFile.Lock/Unlock **空实现** ⇒ §4-2 由「未办」升为「**有反面证据**」，不只是「未验」 |
| 5 | anchors.test_shape | §0-c 硬纪律 | **增强（给出机器锚）** | crud_test.go:372 TestCRUDConcurrentOperations ＝ 并发 INSERT（5 goroutine），**无同路径并发写文件测试**；release-process.md:7 无 PGHOST/TEST_DATABASE_URL 时 DB 测试**静默跳过**。⇒ 这是「把观察子句读成并发安全已验证＝误读」的**实证锚**，且「静默跳过」与 verify/empty_glob_silent_pass **同族**（空集通过） |
| 6 | anchors.concurrency ＋ 代码实勘 | §0-a／§4-1 | **增强（不冲突）** | 三条负面锚：docs/spec.md:3430 No filesystem-level locking；:3437-3452 No additional locking in TigerFS / **Last write wins per column**；query.go:195 裸 UPDATE … WHERE pk；UpdateColumnCAS **仅用于 rename**；全仓 pg_advisory **0 命中**。⇒ §0-a 的 refuted 有代码级支撑 |
| 7 | anchors.open_pits ＋ anchors.deploy | §5.1-5「macOS 不作落点」判据「含 macFUSE 类安装包」 | **更正（机制写错）** | macOS **不走 macFUSE**：README.md:15 ＝ **FUSE on Linux ／ NFS on macOS**。**更正为**：判据写「方案内不出现 **macOS 内建 NFS 挂载形**」。并补三条当期 open 缺陷：#37 macOS-NFS 的 .export/* 恒 0 字节（open/reopened 2026-05-20）、#34 macOS 26.4.1 loopback NFS mount EADDRNOTAVAIL（open 2026-05-14）、#74 fchmod after O_CREAT → ENOENT（v0.7.0 回归，根因 fb74bade，2026-09-21 起 0 回应）⇒ 该禁令由「判断」升为「**有当期 open 缺陷支撑**」 |
| 8 | anchors.deploy | §5.1-1／§4-3 | **增强** | 容器需 --device /dev/fuse ＋ **--cap-add SYS_ADMIN**；docker-compose 样例 **privileged: true**（timescaledb-ha:pg18）；docs/spec.md:103-106 **不支持非特权 K8s / Fargate / Cloud Run**；Min PG 12＋。⇒ §5.1-1「不进生产链」的失效形补一格：**它只能以特权容器进**，任何「顺手放进现有编排」都必然带 SYS_ADMIN |
| 9 | anchors.maturity_wording | §2「旁证不入判」 | **增强（现场实证）** | README.md:456「TigerFS is early, but the core idea is stable」；README.md:463「**ACID concurrent writes**」**宣传语**——与 docs 的反向锚正相反。⇒ 同一份 README 同时承载宣传语与早期声明，正是「旁证不入判」的现场实例 |
| 10 | hypotheses.H1 | §2 上游引用 | **口径补充（非更正）** | 卡内引的是 **GitHub 仓库简介**（gh_search_repositories 返回）；证据包引的是 **README.md:3 原文**「A versioned filesystem backed by PostgreSQL, and a filesystem interface to PostgreSQL. **Built for agents.**」。**更正为**：引用取 README.md:3 原文；「为多智能体协作设计」是**转述**，不必再写成原文 |
| 11 | hypotheses.H4 | 卡内无对应表述 | **无冲突（卡外新事实）** | H4：todo/doing/done ＝ recipe **非内建**；--user-id verified 但为 **mount 级身份**；.log/.by/user_id 过滤 verified。卡未涉身份面 ⇒ 不动红线任何一条 |
| 12 | anchors.license | §2 Go／MIT | **一致（并加固）** | LICENSE:1 MIT；LICENSE:3 Copyright (c) 2026 Timescale, Inc. d/b/a Tiger Data；全仓 BUSL ／ Business Source **0 命中** ⇒ MIT 非仅凭仓库标签 |
| 13 | anchors.export ／ append ／ history ／ authors ／ issues ／ releases | 卡内无对应 | **无冲突** | export 仅 csv/tsv/json/yaml（**无 jsonl/ndjson**，ADR-006 列将来项）；文件级**无 durable append**，真 append 仅 data-first .import/.append（行 INSERT，PK 冲突即失败）；history 需目标库有 timescaledb 扩展；authors n=584（Mike Freedman 572 / dependabot 11）；issues open 3 ／ closed 3、open PR 12（9 bot）／ merged 47；releases 0.7.0 ＝ 2026-06-02（与「自 2026-06-02 起无功能提交」**互证**）。以上**均不动红线** |
| 14 | unverified（资源占用/吞吐、releases 官方列表、Discussions、#74 fix 分支） | §9 待补 | **一致** | 卡未就这四项作任何断言 ⇒ 无夸大、无需更正；§11.4 另行点名「证据包未覆盖项」 |

**总判定**：共 14 组 —— **更正 5 处**（#1 90 天起点闭合、#2 术语防误读、#3 强度、#4 升级为反向锚、#7 macOS 机制）、**口径补充 1 处**（#10）、**增强 4 处**（#5 #6 #8 #9）、**一致 1 处**（#12）、**无冲突 3 处**（#11 #13 #14）。无一处需要推翻「不投产」判定；#1 #2 #4 #5 #6 #7 全部**同向加固**红线（#2 加固的是分句纪律）。

### §11.3 全撤已执行【2026-12-09】

**2026-12-09 全撤已执行（容器 / 卷 / 挂载 / 二进制清理）**——owner 拍选项 A，steward 执行。⇒ 本卡的「不投产」**不是纸面标签，已由行动闭合**：判死 → 撤净。

**反证责任**：将来任何「TigerFS 已稳、可评估」的主张，必须从 §4 五条**重新开始**，并先解释三条既有反向锚为何失效——①190 天无功能提交；②#74 自 2026-09-21 起 0 回应；③Fsync no-op ＋ 无同路径并发写测试。三条不解，讨论不得进入「要不要投产」。

### §11.4 证据包未覆盖项（不得当作 package 背书）

证据包明示「零执行、零写库」「unverified：资源占用/吞吐、releases 官方列表、Discussions、#74 fix 分支」。故正文两句**仍只由 owner 面 exec 锚支撑，本节不升格**：① §8.1 pg_hba trust 实况与 127.0.0.1:5432 无口令可连；② §8.2「TigerFS 对非 localhost 强制 sslmode=require」。要升格须单独实测，不得以「证据包已核实」引用。

### §11.5 新增待补（本节之后仍开的口子）

1. §4-1 若要落「同 row 并发 ＝ last write wins per column」为判据，须做复现实验——证据包只到代码与文档实勘，**未跑**。
2. #74（fchmod after O_CREAT → ENOENT）与「190 天无功能提交」同向，构成维持红线的**第二条独立理由**；本卡未把它写进 §4-5 条文，仅登记备查。
3. 全撤的执行清单与证据（容器 / 卷 / 挂载 / 二进制逐项）归 **steward 侧记录**；本卡只登记「已执行」这一事实，不复述清理细节。
4. §11.2-#2 的防误读条款需 review 面沉淀为判例（「证据包的 verified 标签 ≠ 用途判定」），本面无写权。
