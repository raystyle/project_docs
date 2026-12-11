---
name: adr-0013-orchestration-engine-mission-run-workflow
title: ADR-0013 编排引擎 mission_run workflow(拓扑波次机械编排 + ctx.agent 派单)——设计注,受 J-16 持久层定性闸
status: proposed
date: 2026-12-11
tags: [adr, ccoe-agent, orchestration, workflow, mission-dag, blackboard, proposed, gate]
---

# ADR-0013 编排引擎:`mission_run` workflow(设计注)

> **状态口径**:`proposed` —— **设计注,未过审、未实现、未切默认**。不得当裁定引用;可当「设计承诺 + 前置闸」引用。
> **W19 原文(派单转述,非 vault 真源)**:「编排引擎:`mission_run` workflow(主 agent 侧,DAG 形子 agent 调用默认路径)——use workflow body 读 `mission_dag`→拓扑波次(依赖图机械编排)→`ctx.agent()` 派单(子会话)→黑板汇流→DAG 回写;先 ADR 设计注过审,试运行后才切默认」。roadmap 第十节真源在仓内,curator 本面**未取原文**。
> **事实来源**:**eve workflow API 实证** = [[ccoe-agent/research/ssh-mcp-precedent]](node_modules/eve/dist 源码级);**部署形** = [[eve-agent/research-eve-dev-workflow]](`npx eve deploy` = Nitro + Workflows,durable);**dev 态 run store 采样** = [[herdr-ccoe/decisions/decision-0026]](`.eve/in-process` workflow local world,store **路径绑定**);**黑板/根职责** = [[eve-agent/development-lessons]](§2/§5,arch-card-0009 / 写入门 G1–G6)。
> **本面条件**:curator 无仓访问(工位 `/workspace` 空)、无可跑代码、无 node ⇒ 凡未亲测者一律标「转述」,见 §七 分栏。

## 一、背景

现状(转述,对齐 [[eve-agent/development-lessons]] §5):**根 = orchestrator(DAG 构建 + 循环驱动)**,子面干活;DAG 编排动作(`mission_dag` 的 add/node 编排)**归 commander(根/主 agent 侧)**,子 agent 只有 `mission_dag_view`(查自己节点)与 `mission_dag_report`(流转 + 结果摘要)。也就是说——**依赖图驱动的派单今天由「根 agent 逐轮手工决定」完成**:查图 → 判就绪 → 逐个派单 → 收回报 → 回写 → 再判下一轮。

这条链的问题不是「能不能做」,是**每一步都压在根的上下文与自觉上**:

1. **就绪判定靠读**:每波都要把图重新读进上下文,波次边界不机械,容易漏派/重派;
2. **派单靠手**:节点 → 子会话的映射无单一执行面,并行度与预算无统一账;
3. **汇流靠自觉**:子面回报先落黑板还是先落 DAG、两处谁真源,靠面指令约束而非运行机制;
4. **回写不可审计**:一轮里哪些节点写过、写了几次、失败半途停在哪,只留在会话轨迹里。

W19 的方向是**把这三步机械化**:用 eve 的 workflow body 承载「读图 → 波次 → 派单 → 汇流 → 回写」的确定性骨架,根只保留决策与例外处置。

**为什么现在只能到「设计注」**:workflow run 的**持久层在生产形(deploy = Nitro + Workflows)上怎么持存、谁能读写、回放语义是什么**,本面**没有定性**(§五 J-16 闸)。而这条主链的每一个「机械」判断(重入是否重派、半途失败从哪恢复、回写幂等以谁为准)**在语义上全部由持久层决定**。持久层未定性就写实现 = 把赌注押在框架默认值上。

## 二、决策(设计承诺:主链五段)

**裁定:`mission_run` = 一个 eve workflow body(defineWorkflowTool 单入口),承载 W19 五段主链;默认路径切换受 §五 三段闸约束。**

| # | 段 | 机制(设计承诺) | 明确不做什么 |
| --- | --- | --- | --- |
| 1 | **读图** | body 起始调 `mission_dag_view`(全图/或指定 graphId)取一次图快照:**节点 + 依赖 + 状态 + 上游 result 摘要**;后续波次以「快照 + 本 run 内回写差分」推进,**不逐波重复全量读图** | 不在 body 内自造图模型(不复制一份 DAG 状态到本地);不靠 `similar_notes`/语义面猜依赖 |
| 2 | **拓扑波次** | 机械编排 = **Kahn 拓扑分层**:每波 = 当前入度 0 且上游全 `done` 的节点集合;**有环即拒**(报错退出,不猜、不降级成顺序执行);`failed`/`blocked` 上游 ⇒ 下游整枝标 `blocked`,同波其余节点照跑 | 不做条件路由/动态加边(图的形状归 commander,不归 body);不在 body 内改依赖边 |
| 3 | **ctx.agent() 派单** | 每节点 → 一个子会话:`ctx.agent(<子面名>)`,派单包 = **节点 id + 该节点的验收口径 + 上游 result 摘要**(摘要不超约定行数);并行度 = 同波节点数,受**显式并发上限**约束(超限则同波分批) | 不让子面互派(子面互调 = 无单一编排面);不在 body 里跑业务命令(body 只编排,不干活) |
| 4 | **黑板汇流** | 子面回报走**既有黑板三件套**(五动作工具 + turn 起 pull hook + 面指令),body 只做**汇总读**:本轮各节点的 state/产物指针 → 汇总成一份「波次回报」;写黑板仍受**写入门 G1–G6**(前缀/状态词/凭据形态/单写者/双闸 clear/保留) | 不新开第二条黑板通道(不经 body 私存状态当第二真源);不绕过 G1–G6 闸 |
| 5 | **DAG 回写** | 每节点收口调 `mission_dag_report`(status = `done`/`failed`/`blocked` + result 摘要);**只写本 run 派出的节点**;回写**幂等**(以节点当前状态为准:已 `done` 不重写、已 `failed` 不静默覆盖);body 自己**不开新节点**(编排归 commander) | 不越权改他节点/他图;不把 result 摘要写成叙事长文(摘要归下游可读即可) |

**四条约朿性设计条款(承重件,不是风格)**

1. **body 无决策权,只有机械权**:图的形状、验收口径、失败后是否继续,都是 commander/owner 的面;body 只执行「按图派单」。凡需要判断的地方,body 停下上报(`ctx.ask` 三态:`answered` / `cancelled` / **`unavailable`——无人面即拒,不当默认继续**)。
2. **单一编排面**:任时刻只有一个 run 在推一张图;并发 run 同图 = 设计拒绝(不是加锁“尽量避”).
3. **回写幂等是硬要求**:durable run 可能跨进程恢复/重入,**任何“重放即重派”都是缺陷**;节点状态机是唯一真相,body 的重入必须先读状态再决定。
4. **不做 `ctx.sleep` 轮询**:eve workflow API 实证**无 `ctx.sleep`**;等待形用普通 `await`(带超时)或落 `serve` 形(首单已踩,[[ccoe-agent/research/ssh-mcp-precedent]] 判定表)。

## 三、备选方案

| 方案 | 内容 | 裁定 | 理由 |
| --- | --- | --- | --- |
| **A. 维持手工派单**(现状) | 根逐轮读图 → 判就绪 → 逐个派单 → 回写 | **保留为回退路径** | 不机械化但已跑通;run 级故障时它就是回退面(§五 闸3 要求回滚路径在位) |
| **B. workflow body 编排**(本注) | 五段主链入 body,根只决策/例外 | **候选(待 J-16 闸)** | 唯一能把波次/派单/回写变成机械约束的面;代价是持久层语义成为前置依赖 |
| C. 外部编排器(Airflow / 独立调度服务) | 把 DAG 推给独立服务,agent 当 worker | **否** | 多一个控面 + 凭据面 + 故障域;且与「根即 orchestrator」相悖。他域已有**编排面废弃**先例([[harness-plugins/vuln-db-server/decisions/decision-adr-027-airflow-orchestration-retirement]],真源裁 2 服务) |
| D. 子面自编排(子 agent 互派) | 子面拿到图自己拉下一波 | **否** | 无单一编排面 ⇒ 越权写、重派、回写冲突全无法收敛;`mission_dag_report` 只许碰自己节点是既定纪律 |
| E. 「先把持久层做成再设计」 | 顺序倒置 | **否(但注意)** | 设计不依赖持久层**实现**,只依赖其**语义承诺**(持存/读写/回放三问);所以设计注可先过审,实现必须等闸——这正是 §五 的结构 |

## 四、后果

**正向**

- **波次机械化**:同波节点真并发,波次边界可复现(不再取决于根当轮读图读到什么);
- **派单可审计**:一轮「派了谁 / 结果摘要 / 回写到哪」是 run 的产物,不是会话叙事;
- **根上下文释放**:根不再每波搬全图,只接例外与决策(对齐 §5「根上下文是稀缺资源」);
- **失败收敛有默认形**:上游 `failed` ⇒ 下游 `blocked`,而不是每个面自己判「要不要继续」。

**负向 / 挂账(不掩盖)**

1. **持久层语义依赖(最大项)**:见 §五。未定性前,「重入」「恢复」「回放」三条都没有可写的确定答案;
2. **dev 态 run store 是路径绑定的**:`.eve/in-process` 是目录本地 store,迁目录/换机器 = 搬 store 或丢 run([[herdr-ccoe/decisions/decision-0026]] 坑清单实踩:`--resume` 不跨目录)⇒ **本地形不能当生产形语义**;
3. **并发上限是新的预算面**:同波并发 × 子会话成本,需要有显式上限与“超限分批”策略,否则大图一波下去就是成本尖峰;
4. **黑板双真源风险**:body 的「波次回报」与黑板日志一旦都能被下游当真源,就会出现第二真源 ⇒ §二 条款 4 已禁止,但**需要有验收用例守着**;
5. **调试面变慢**:机械编排的错(拓扑错/派错)比手工错更难复现,需要 run 级可观测(run id → 节点 → 子会话的关联记录),否则排障退回看轨迹。

## 五、前提闸:J-16 定性(**本 ADR 的承重前提**)

> **J-16 现状(本面实测)**:vault 全局检索**无 J-16 条目**(亦无 J-04 / J-12 条目;[[ccoe-agent/judgements/README]] 记载「J-04 及以后未见引用」)。J 系正文真源在**仓内** `ccoe-agent/docs/judgements.md`,curator 本面**无仓访问、未取原文**。
> ⇒ 本注对 J-16 的处理是:**按派单给定编号引用,只占位与定义闸的判据面,不代写判例正文、不冒充已有条目**。J-16 立号与正文由 commander/owner 在仓内落;vault 落档按 [[ccoe-agent/judgements/README]] 维护口径(加档同批加行)。

### 闸 1(J-16 定性)——未过闸,本注只到「设计承诺」

**J-16 要定性的对象**:「**eve deploy 生产形 workflow 持久层**」,**三问三答,缺一不算过闸**:

| # | 定性面 | 必须回答的问题 | 为什么它是本 ADR 的承重件 |
| --- | --- | --- | --- |
| ① | **持存形态** | run 状态存在**哪里**(框架托管 store / 自建 / 外部)?承载什么粒度(节点?步骤?消息?)?生命周期与清理? | 决定「跨进程恢复」是否存在,以及 dev 形 `.eve/in-process`(路径绑定)能否类比生产 |
| ② | **读写面** | 谁能**读**、谁能**写**、审计面在哪、权限边界在谁手里(框架 / 我们 / 托管平台)? | 黑板与 DAG 回写的「单写者」是否能被持久层保证;不由我们控的写面 = 边界不在我们手里 |
| ③ | **回放语义** | 中断后恢复的**粒度与确定性**:哪些步骤会重放?副作用是否重放(⇒ 重派、重写、重复外部动作)?幂等要求落在谁身上? | §二 条款 3(回写幂等)与条款 2(单编排面)的正确性**全部由这条决定**;回放语义未定 = 这两条无法验证 |

**未过闸期间的禁令(硬)**

1. **只做设计承诺**:可写 ADR、可写验收口径、可写 run 级可观测需求;**不写实现**、不落 `agent/` 代码、不加默认工具;
2. **不切默认路径**:子 agent 派单仍走现状(方案 A);`mission_run` 即便存在也只能**显式触发**;
3. **不拿 dev 形当生产结论**:`.eve/in-process` 的本地行为**不得**用于推断生产形回放语义(路径绑定 store 是**反例**);
4. **不以「先跑通」为由加旁路**:同 [[ccoe-agent/adr/adr-0012-openwrt-host-onboarding]] §三 口径 —— 以临时绕道削弱闸视为拆边界。

### 闸 2(试运行)——过闸 1 后才开

- **双轨**:默认路径仍为方案 A;`mission_run` 只接显式派单(指定 graphId);
- **规模**:小图先行(单波 / 两波),不做大图一次到位;
- **验收用例(最低集,写在实现前)**:
  1. 无依赖单节点 → 直接一波 `done`,回写 1 次;
  2. 链式三节点 → 三波,顺序正确,每节点 result 摘要可见;
  3. 菱形(两并一合)→ 合节点在其两上游 `done` 后才派;
  4. 上游 `failed` → 下游 `blocked`(不是 `failed`、不是静默完成);
  5. **有环图 → 报错拒跑**(不得猜测执行);
  6. **重入用例**:run 中途中断后恢复 → **已 `done` 节点不重派、不重写**;副作用计数 = 1;
  7. 并发超上限 → 同波分批,不丢节点;
  8. 黑板回报只走三件套,body 无私存状态充当第二真源(以写入门 G1–G6 日志为证)。
- **过闸判据**:1–8 全过 + run 级可观测(run↔节点↔子会话能对账)+ 无重复副作用事件。

### 闸 3(切默认)——试运行过后才谈

- 前置:闸 1 定性结论**已入档**(J-16 正文 + 本 ADR 补记)、闸 2 用例全过、**回退路径在位**(方案 A 随时可回,且有明确判据回退);
- 批权:**owner 批**(默认路径变更不得由 curator/子面自裁);
- 切后仍保留**显式 A 模式**(回退不是拆代码,是改一个开关)。

## 六、边界

- **不改 `mission_dag` 工具语义**:body 只是调用方;编排权(`add`)仍归 commander,子 agent 仍只 view/report 自己节点;本注**不授权 body 开节点**。
- **不引入外部编排服务**;不把 DAG 状态搬出既有真源。
- **不让子面互编排**;不新开黑板通道;不绕过写入门 G1–G6。
- **不写凭据**:body 只传节点 id / 验收口径 / result 摘要;任何 token/密钥值不进 workflow 入参、不进黑板、不进本档(键名与长度亦不落)。
- **不在本档写实现与文件结构**:目录/函数级设计留实现单;**不在本档改仓内** roadmap / judgements 原文(curator 无仓访问)。
- **本档不裁定 J-16**:J-16 定性是判例面动作,本档只定义「它必须回答什么」与「未答前的禁令」。

## 七、实测 / 转述 / 推断分栏

| 项 | 归类 | 依据 |
| --- | --- | --- |
| `defineWorkflowTool` 恰一入口(execute/task/serve);`ctx.agent(name)` workflow 独有;`ctx.ask` 三态(含 `unavailable` 即拒);**无 `ctx.sleep`**;run durable、ask 挂起可跨进程恢复 | **实测(转述源码级)** | [[ccoe-agent/research/ssh-mcp-precedent]] node_modules/eve/dist 实证(2026-12-10) |
| `npx eve deploy` = Nitro + Workflows,durable | **实测(转述)** | [[eve-agent/research-eve-dev-workflow]] §开发流程 6;本面未复跑 |
| dev 态 workflow store = `.eve/in-process`(local world),**路径绑定**,`--resume` 不跨目录 | **实测(实踩判例,转述)** | [[herdr-ccoe/decisions/decision-0026]] 坑清单第 1 条 |
| 生产形持久层的持存形态/读写面/回放语义 | **未定性(缺口)** | 本面未取到任何生产形定性件 ⇒ **J-16 未落档** |
| 根 = orchestrator;黑板三件套 + 写入门 G1–G6 | **转述(体系口径)** | [[eve-agent/development-lessons]] §5(arch-card-0009);本面未读卡原文 |
| 「workflow 节点 retry/timeout 预算归编排器所有」类对照 | **转述(索引级)** | [[harness-plugins/research/subagent-dynamic-workflow-precedents]] 摘要面;未读全文 |
| 拓扑波次 = Kahn 分层、有环即拒、失败整枝 blocked | **本注设计选择(未实装、未验)** | 本注 §二/§五 闸2 用例即为其验收锚 |
| §五 用例 1–8 可全过 | **未验(预注册)** | 过闸 1 后跑;不得当已过引用 |

## 八、待办(给下游/交接面)

1. **J-16 立号 + 正文**(仓内 `docs/judgements.md`;commander/owner 面)→ 落 vault 时同批补 [[ccoe-agent/judgements/README]] 索引行;
2. 本 ADR 过审后:补「闸 1 结论回填」节(持存/读写/回放三答摘要),状态由 `proposed` 改 `accepted`;
3. 实现单另开(含 run 级可观测需求);本档不承接代码。

## 关联

- 体系口径:[[eve-agent/development-lessons]] · [[ccoe-agent/adr/adr-0003-file-bus-hook-messaging]](文件总线/hook 前身)
- workflow API 与工具先例:[[ccoe-agent/research/ssh-mcp-precedent]] · [[ccoe-agent/adr/adr-0006-remote-subagent]](workflow 工具首用)
- 持久层旁证:[[herdr-ccoe/decisions/decision-0026]](store 路径绑定)· [[eve-agent/research-eve-dev-workflow]](deploy 形)· [[eve-agent/research-eve-agent-live-run]]
- 闸与边界同族口径:[[ccoe-agent/adr/adr-0012-openwrt-host-onboarding]] §三(口头约定不算边界)· [[ccoe-agent/adr/adr-0010-selfmodify-constrained]]
- 索引:[[ccoe-agent/adr/README]] · [[ccoe-agent/judgements/README]]
- 他域对照(编排面废弃先例):[[harness-plugins/vuln-db-server/decisions/decision-adr-027-airflow-orchestration-retirement]]
