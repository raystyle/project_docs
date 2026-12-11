---
name: adr-0013-orchestration-engine-mission-run-workflow
title: ADR-0013 编排引擎 mission_run workflow(拓扑波次机械编排 + ctx.agent 派单)——设计注 [draft 待审]
status: draft
date: 2026-12-11
tags: [adr, ccoe-agent, orchestration, workflow, mission-dag, blackboard, draft, gate, j-16]
---

# ADR-0013 编排引擎:`mission_run` workflow(设计注)

> **状态口径**:`draft` —— **稿本,待 owner 审;过审前不定稿**(不定稿 = 不得当裁定引用、不得据以开实现单)。过审后状态转 `accepted` 或按意见回改。
> **本注主轴(owner 口径 2026-12-11)**:**J-16 前提置顶**(见 §〇),不是正文里的一条注 —— 「持久层有无」与「容错设计」的先后顺序是本 ADR 的第二分水岭。
> **W19 原文(派单转述,非 vault 真源)**:「编排引擎:`mission_run` workflow(主 agent 侧,DAG 形子 agent 调用默认路径)——use workflow body 读 `mission_dag`→拓扑波次(依赖图机械编排)→`ctx.agent()` 派单(子会话)→黑板汇流→DAG 回写;先 ADR 设计注过审,试运行后才切默认」。roadmap 第十节真源在仓内,curator 本面**未取原文**。
> **事实来源**:**J-16 判例** = 仓内 `ccoe-agent/docs/judgements.md` L252(commander 核实立号;本面未取全文);**eve workflow API 实证** = [[ccoe-agent/research/ssh-mcp-precedent]](node_modules/eve/dist 源码级);**部署形** = [[eve-agent/research-eve-dev-workflow]](`npx eve deploy` = Nitro + Workflows,durable);**dev 态 run store 采样** = [[herdr-ccoe/decisions/decision-0026]](`.eve/in-process`,路径绑定);**根职责/黑板体系** = [[eve-agent/development-lessons]](§5,arch-card-0009)。
> **本面条件**:curator 无仓访问(工位 `/workspace` 空)、无可跑代码 ⇒ 凡未亲测者一律标「转述」,见 §六 分栏。

## 〇、前提:J-16 定性闸(置顶,先于一切容错与实现)

> **为什么它必须在最前面**:本 ADR 后面每一条「机械」条款——重入是否重派、半途失败从哪恢复、回写幂等以谁为准——**都是容错设计**;而**容错设计的形状完全由持久层答案决定**。先定容错、再补持久层 = 把赌注押在框架默认值上;所以**本注在持久层定性未过闸前,只到「设计承诺」为止**。

### 〇.1 现状定性(判例 **J-16**):dev 模式 workflow 零持久层

**引用判例 J-16** —— **「dev 模式 workflow 是进程内纯内存 shim:run 状态不跨进程死存活,重启≠恢复」**(真源:仓内 `ccoe-agent/docs/judgements.md` L252;编号与标题由 commander 侧核实)。

- **本条直接给我们三条硬约束**:
  1. dev 态 run 状态**只在进程内**(纯内存 shim)⇒ 进程死即丢,**没有可依赖的持存**;
  2. **重启 ≠ 恢复** ⇒ 任何「中断后续跑」的容错设计在 dev 态**不成立**,不得作为验收依据;
  3. 因此 **dev 态跑通 `mission_run` 不能证明任何恢复/幂等结论**,只能证明「单次不中断的编排逻辑对」;
- **旁证(转述)**:dev 态 run store 是本机 `.eve/in-process`(workflow local world),**路径绑定**、`--resume` 不跨目录([[herdr-ccoe/decisions/decision-0026]] 坑清单实踩)⇒ 与 J-16 同向:本地形不承担生产语义。

### 〇.2 J-16 之后的真问题:**eve deploy 生产形持久层,到底有没有**

J-16 已把 **dev 形定性为「无持久层」**;剩下待定的就是**生产形**。**先答有无,再答三面;三面缺一不算过闸**:

| 步骤 | 定性面 | 必须回答 | 与容错设计的直接耦合 |
| --- | --- | --- | --- |
| ① | **有无** | deploy 生产形(Nitro + Workflows)的 workflow run **是/不是**持久化的?有没有可依赖的 run 状态持存? | **有** ⇒ 可讨论断点恢复、幂等回写、重入不重派;**无** ⇒ 容错只能在 run 内/会话内做(中断即失败,重跑即从头),不得设计「续跑」 |
| ② | **持存形态** | 存在哪里(框架托管 / 自建 / 外部)?什么粒度(节点/步骤/消息)?生命周期与清理? | 决定「跨进程恢复」存在性,以及恢复粒度是节点级还是步骤级 —— 即 §二 第 5 段幂等的基准面 |
| ③ | **读写面** | 谁能读、谁能写、审计面在哪、权限边界在框架/我们/托管平台谁手里 | 决定黑白名单与写权归属:不由我们控的写面 ⇒ 「单写者」不由我们保证,回写幂等无法靠持久层承担 |
| ④ | **回放语义** | 中断恢复的粒度与确定性:哪些步骤会重放?**副作用是否重放**(重派子会话、重写 DAG、重复外部动作)?幂等要求落在谁身上? | **这一条直接决定 §二 条款 3(回写幂等)是否可验**;回放语义未定 ⇒ 该条不可验 |

> **闸的边界要说清**:J-16 回答的是「dev 形有没有」(答:无);①→④ 回答的是「生产形有没有 + 长什么样」。**J-16 不能让 ①→④ 自动过关**,只能把容错的默认预期压到最低(无持久层真发生时的退化形)。

### 〇.3 未过闸期间的禁令(硬)

1. **只做设计承诺**:**不写实现**、不落 `agent/` 代码、不加默认工具;**也不写「容错实现方案」**——容错先出结论再落,不先落再等持存;
2. **不切默认路径**:子 agent 派单仍走现状(根逐轮手工派单);`mission_run` 即便存在也只能**显式触发**;
3. **不拿 dev 形当生产结论**(被判例 J-16 钉死:重启≠恢复);
4. **不以「先跑通」为由加旁路**:同 [[ccoe-agent/adr/adr-0012-openwrt-host-onboarding]] §三 口径 —— 临时绕道削弱闸 = 拆边界。

### 〇.4 三段闸(顺序不可跳)

| 闸 | 内容 | 交付判据 |
| --- | --- | --- |
| **闸 1** | **定性**:对〇.2 的 ①→④ 全答落档(dev 形定性已由 J-16 完成) | 定性结论入档(仓内 judgements 补条 + 本 ADR 补「定性结论回填」节);**未过 ⇒ 停在 design** |
| **闸 2** | **试运行**:双轨(默认仍手工;`mission_run` 只接显式派单);小图先行(单波/两波) | §二 主链五段跑通 + 重入用例副作用计数 = 1 + run↔节点↔子会话可对账 |
| **闸 3** | **切默认**:默认路径改为 `mission_run` | 闸 1 已入档 + 闸 2 用例全过 + **回退路径在位**(手工路径改开关即回)+ **owner 批** |

> **J-16 落档状态(本面实测 2026-12-11)**:仓内**已立号**(`docs/judgements.md` L252,编号 + 标题经 commander 侧核实);**vault 面 [[ccoe-agent/judgements/README]] 索引行仍缺条,记待补**(按该页维护口径:加档同批加行;本面未取判例全文,故不代写、不复述正文)。

## 一、背景

现状(转述,对齐 [[eve-agent/development-lessons]] §5):**根 = orchestrator(DAG 构建 + 循环驱动)**,子面干活;DAG 编排动作(`mission_dag` 的 add/node 编排)**归 commander(主 agent 侧)**,子 agent 只有 `mission_dag_view`(查自己节点)与 `mission_dag_report`(流转 + 结果摘要)。也就是说——**依赖图驱动的派单今天由「根 agent 逐轮手工决定」完成**:查图 → 判就绪 → 逐个派单 → 收回报 → 回写 → 再判下一轮。

这条链的问题不是「能不能做」,是**每一步都压在根的上下文与自觉上**:

1. **就绪判定靠读**:每波都要把图重新读进上下文,波次边界不机械,容易漏派/重派;
2. **派单靠手**:节点 → 子会话的映射无单一执行面,并行度与预算无统一账;
3. **汇流靠自觉**:子面回报先落黑板还是先落 DAG、两处谁真源,靠面指令约束而非运行机制;
4. **回写不可审计**:一轮里哪些节点写过、写了几次、失败半途停在哪,只留在会话轨迹里。

W19 的方向是**把这三步机械化**:用 eve 的 workflow body 承载「读图 → 波次 → 派单 → 汇流 → 回写」的确定性骨架,根只保留决策与例外处置。

**为什么现在只能到「设计注」**:见 §〇 —— 容错形状依赖持久层答案;dev 形已被 J-16 定为零持久层,生产形尚未定性 ⇒ 本注只到「设计承诺」。

## 二、决策(设计承诺:主链五段)

**裁定:`mission_run` = 一个 eve workflow body(`defineWorkflowTool` 单入口),承载 W19 五段主链;默认路径切换受 §〇.4 三段闸约束。**

| # | 段 | 机制(设计承诺) | 明确不做什么 |
| --- | --- | --- | --- |
| 1 | **读图** | body 起始调 `mission_dag_view`(全图/或指定 graphId)取**一次**图快照:节点 + 依赖 + 状态 + 上游 result 摘要;后续波次以「快照 + 本 run 内回写差分」推进,**不逐波重复全量读图** | 不在 body 内自造图模型(不复制 DAG 状态到本地);不靠语义检索猜依赖 |
| 2 | **拓扑波次** | 机械编排 = **Kahn 拓扑分层**:每波 = 当前入度 0 且上游全 `done` 的节点集合;**有环即拒**(报错退出,不猜、不降级成顺序执行);上游 `failed`/`blocked` ⇒ 下游整枝标 `blocked`,同波其余节点照跑 | 不做条件路由/动态加边(图的形状归 commander,不归 body);不在 body 内改依赖边 |
| 3 | **`ctx.agent()` 派单** | 每节点 → 一个子会话:`ctx.agent(<子面名>)`;派单包 = **节点 id + 该节点验收口径 + 上游 result 摘要**(摘要不超约定行数);并行度 = 同波节点数,受**显式并发上限**约束(超限则同波分批) | 不让子面互派(子面互调 = 无单一编排面);不在 body 里跑业务命令(body 只编排,不干活) |
| 4 | **黑板汇流**(按 W19 原文) | **直接引用既有黑板面**:W19 原文即「黑板汇流」,**本注不重设计黑板形态**(不新开通道、不改五动作/写入门);body 只做**汇流读取**:本轮各节点回报 → 汇总成一份「波次回报」交给主 agent 面 | 不在本注里改黑板数据形/工具面/写入门;不经 body 私存状态充当第二真源 |
| 5 | **DAG 回写** | 每节点收口调 `mission_dag_report`(status = `done`/`failed`/`blocked` + result 摘要);**只写本 run 派出的节点**;回写**幂等**(以节点当前状态为准:已 `done` 不重写、已 `failed` 不静默覆盖);body 自己**不开新节点**(编排归 commander) | 不越权改他节点/他图;不把 result 摘要写成叙事长文 |

**四条约束性条款(承重件,不是风格)**

1. **body 无决策权,只有机械权**:图的形状、验收口径、失败后是否继续都是 commander/owner 的面;body 只执行「按图派单」;需判断处停下上报(`ctx.ask` 三态:`answered` / `cancelled` / **`unavailable`——无人面即拒,不当默认继续**)。
2. **单一编排面**:任时刻只有一个 run 在推一张图;并发 run 同图 = 设计拒绝。
3. **回写幂等是硬要求**:任何「重放即重派」都是缺陷;节点状态机是唯一真相,body 重入必须先读状态再决定。**本条的正确性依赖 §〇.2 ④(回放语义)——闸 1 未过前不可验**。
4. **不做 `ctx.sleep` 轮询**:eve workflow API 实证**无 `ctx.sleep`**;等待形用普通 `await`(带超时)或落 `serve` 形(首单已踩,[[ccoe-agent/research/ssh-mcp-precedent]] 判定表)。

## 三、备选方案

| 方案 | 内容 | 裁定 | 理由 |
| --- | --- | --- | --- |
| **A. 维持手工派单**(现状) | 根逐轮读图 → 判就绪 → 逐个派单 → 回写 | **保留为回退路径** | 不机械化但已跑通;闸 3 要求回退面在位,它就是回退面 |
| **B. workflow body 编排**(本注) | 五段主链入 body,根只决策/例外 | **候选(待持久层定性)** | 唯一能把波次/派单/回写变成机械约束的面;代价是持久层语义成为前置依赖 |
| C. 外部编排器(Airflow / 独立调度服务) | DAG 推给独立服务,agent 当 worker | **否** | 多一个控面 + 凭据面 + 故障域,且与「根即 orchestrator」相悖;他域有**编排面废弃**先例([[harness-plugins/vuln-db-server/decisions/decision-adr-027-airflow-orchestration-retirement]]) |
| D. 子面自编排(子 agent 互派) | 子面拿图自己拉下一波 | **否** | 无单一编排面 ⇒ 越权写、重派、回写冲突无法收敛;`mission_dag_report` 只许碰自己节点是既定纪律 |
| E. 「先把持久层做成再设计」 | 顺序倒置 | **否(但记下理由)** | 设计不依赖持久层**实现**,只依赖其**语义答案**(有无/持存/读写/回放);故设计注可先过审、实现必等闸;**而容错设计不能抢在定性前** |
| F. 「先定容错、持久层后补」 | 反向顺序 | **否(owner 口径明确否定)** | 容错形状由持久层答案决定;先定容错 = 赌默认值,且会把「无持久层」场景下的错误预期固化进验收用例(J-16 已证明 dev 形就是「无」) |

## 四、后果

**正向**

- **波次机械化**:同波节点真并发,波次边界可复现(不再取决于根当轮读图读到什么);
- **派单可审计**:一轮「派了谁 / 结果摘要 / 回写到哪」是 run 的产物,不是会话叙事;
- **根上下文释放**:根不再每波搬全图,只接例外与决策;
- **失败收敛有默认形**:上游 `failed` ⇒ 下游 `blocked`,而不是每个面自己判「要不要继续」。

**负向 / 挂账(不掩盖)**

1. **持存语义依赖(最大项)**:见 §〇。生产形未定性前「重入/恢复/回放」无可写答案,**容错设计整体挂账**;
2. **dev 零持久层已被判例钉死**(J-16):本地跑通不可升格为恢复/幂等结论;
3. **并发上限是新的预算面**:大图一波下去即成本尖峰,必须有显式上限与「超限分批」策略;
4. **黑板双真源风险**:body 的「波次回报」与黑板日志一旦都能被下游当真源即成双真源 ⇒ §二 第 4 段已禁止,需验收用例守着;
5. **调试面变慢**:机械编排的错(拓扑错/派错)比手工错难复现,需 run 级可观测(run id → 节点 → 子会话关联记录)。

## 五、边界

- **不改 `mission_dag` 工具语义**:body 只是调用方;编排权(`add`)仍归 commander,子 agent 仍只 view/report 自己节点;本注**不授权 body 开节点**。
- **不重设计黑板**:黑板形态按 W19 原文与既有面引用,本注不碰其数据形/工具面/写入门。
- **不引入外部编排服务**;不把 DAG 状态搬出既有真源;**不让子面互编排**。
- **不写凭据**:body 只传节点 id / 验收口径 / result 摘要;任何 token/密钥值不进 workflow 入参、不进黑板、不进本档。
- **不改写判例**:J-16 只按编号 + 标题引用;正文真源在仓内,本档不复述、不延伸。
- **不在本档写实现与文件结构**;不改仓内 roadmap / judgements 原文(curator 无仓访问)。

## 六、实测 / 转述 / 推断分栏

| 项 | 归类 | 依据 |
| --- | --- | --- |
| **J-16:dev 模式 workflow 是进程内纯内存 shim,run 状态不跨进程死存活,重启≠恢复** | **判例(仓内已立号)** | 仓内 `docs/judgements.md` L252;编号与标题由 commander 核实,本面**未取全文** |
| vault 面 J-16 档与 judgements 索引行 | **缺条(待补)** | [[ccoe-agent/judgements/README]] 无 J-16 行;本面未代写 |
| `defineWorkflowTool` 恰一入口(execute/task/serve);`ctx.agent(name)` workflow 独有;`ctx.ask` 三态(含 `unavailable` 即拒);**无 `ctx.sleep`**;run durable、ask 挂起可跨进程恢复 | **实测(转述源码级)** | [[ccoe-agent/research/ssh-mcp-precedent]] node_modules/eve/dist(2026-12-10) |
| `npx eve deploy` = Nitro + Workflows,durable | **实测(转述)** | [[eve-agent/research-eve-dev-workflow]] 开发流程 6;本面未复跑 |
| dev 态 run store = `.eve/in-process`,路径绑定,`--resume` 不跨目录 | **实测(实踩判例,转述)** | [[herdr-ccoe/decisions/decision-0026]] 坑清单第 1 条 |
| 生产形持久层有无 / 持存形态 / 读写面 / 回放语义 | **未定性(= 闸 1 未过)** | 本面未取到任何生产形定性件 |
| 根 = orchestrator;黑板体系口径 | **转述** | [[eve-agent/development-lessons]] §5(arch-card-0009);本面未读卡原文 |
| 拓扑波次 = Kahn 分层、有环即拒、失败整枝 blocked | **本注设计选择(未实装、未验)** | §二/§〇.4 闸 2 用例即其验收锚 |
| 闸 2 用例可全过 | **未验(预注册)** | 闸 1 过后跑;不得当已过引用 |

## 七、待办(交接面)

1. **owner 审本稿**(draft):重点 = §〇 前提置顶、J-16 引用形、及「容错不能抢在持久层前」的先后顺序;
2. **J-16 已立号**(仓内 L252)—— 余下两项:**vault 面 judgements 索引行补条**(按 README 维护口径;需 commander 给档形与正文摘要,本面不代写)、以及「生产形持久层 ①→④ 定性」新判例的立号;
3. 闸 1 过后:本 ADR 补「定性结论回填」节(有无 + 三面摘要),状态由 `draft` → `accepted`;
4. 实现单另开(含 run 级可观测需求);本档不承接代码。

## 关联

- 体系口径:[[eve-agent/development-lessons]] · [[ccoe-agent/adr/adr-0003-file-bus-hook-messaging]]
- workflow API 与工具先例:[[ccoe-agent/research/ssh-mcp-precedent]] · [[ccoe-agent/adr/adr-0006-remote-subagent]](workflow 工具首用)
- 持久层旁证:[[herdr-ccoe/decisions/decision-0026]] · [[eve-agent/research-eve-dev-workflow]] · [[eve-agent/research-eve-agent-live-run]]
- 闸/边界同族口径:[[ccoe-agent/adr/adr-0012-openwrt-host-onboarding]] §三 · [[ccoe-agent/adr/adr-0010-selfmodify-constrained]]
- 索引:[[ccoe-agent/adr/README]] · [[ccoe-agent/judgements/README]]
- 他域对照(编排面废弃先例):[[harness-plugins/vuln-db-server/decisions/decision-adr-027-airflow-orchestration-retirement]]
