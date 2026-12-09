---
title: RSI 体系定义(rsi-system-definition)
project: herdr-ccoe
type: reference
tags: [reference, rsi, loop, graph, single-source]
source_hc_doc: rsi-system-definition
source_version: 3
migrated_at: 2026-12-09
migration_method: program-export(program 内读 hc doc 值 → 渲染 → 写 brainmd,零手工转抄)
status: ratified
---

# RSI 体系定义(单一事实源)

> 权威:owner 终局定义 2026-12-09；本件是单一事实源，引用时以本件为准
>
> **RSI 体系 = LOOP(递归循环机制) × GRAPH(实际是 DAG 编排) 的递归自进化**
>
> 为什么比之前的『六相环』表述完整:比之前的『六相环』表述完整：环是骨架，递归是灵魂，DAG 是运行时形，自修改热载是进化得以落地的物理基础(改完即生效，进化无延迟)

## 一、LOOP — 递归循环机制

- 六相环不是流程图，是递归结构：每一圈的产物(判例/卡/度量)成为下一圈的输入
- 圈的自我改进(阈值重校/判例升格/机制化)本身又跑在圈上 —— RSI 改 RSI
- 递归深度不设上限
- 收敛靠三件套：落地改动 + 可取数度量 + 下圈目标；收敛靠空转判据
- 发散靠主业配比纪律：元进化占比过半 = 漂移
- 长程度量(owner 2026-12-09 补强)：执行面工单占比随圈递减 —— 赋能化的量化形(机制化替换执行：secrets rotate / schedules 巡检 / 告警建议已自动化，执行面逐步收窄到真判定)

## 二、GRAPH — DAG 编排(LOOP 的运行时形)

- orchestrator 每圈把环实例化为具体任务 DAG：拆解 / 分配 / 依赖序 / 异常节点 / 汇总
- DAG 的节点 = 十六位(十五面 + 编排者)
- DAG 的边 = 派单与回执

## 三、LOOP × GRAPH 的递归自进化

- 观测(observer)、研究(researcher)、架构(architect)、自省(surgeon/self-evolve)、沉淀(librarian+判例账+brainmd)、自修改热载(surgeon 改码 + 子面按需 spawn 即时生效 + 根重启装载)全部成为 DAG 上可被 LOOP 递归改进的节点
- 每个器官既能干活，又能被下一圈改进自己怎么干活

## 四、实证锚

- **dag_evidence**:同日实测：批 0→1→2+3 串行依赖链、三单并行避让(改名/archive/rotate 不抢文件)、硬线 cancel 与异常节点处理，均为 orchestrator 实时构建 DAG 的操作证据
- **self_loading_boundary**:**装载面三类分野(2026-12-09 终验实测,修正本件 v1『根 instructions 属启动期定型』半边;owner 已批改)**:① **根 instructions = 逐轮热载** —— 根进程 10:43 起,而 10:48 才写入 app/agent/instructions.md 的四职责表字串已出现在同一会话的下一轮根 prompt 里 ⇒ 改完下一轮即生效,**不需重启**;② **根工具清单 = 启动期定型** —— registry 启动时装配,改工具集必须重启(验法 = 重启后真调用一次);③ **子面 = 按需 spawn 读最新代码** —— 改名/工具面对派单层即时生效(旧名报 Agent target not available / 工具清单里 self 消失)。⚠ `app/.output/.eve/compile/compiled-agent-manifest.json` 属**另一条装载路径的陈迹(编译产物缓存)**,不是根 prompt 来源,拿它判根 prompt 是否生效 = 判错面 —— 今日多次『改了没生效』疑云(含 C7 翻转复验 exit 126)由此误判放大。判生效先归类,三类三种验法。第①支为单轮实证,建议下圈以『可辨识标记』再验一次坐实。

## 五、CCoE 四职责对位(owner 2026-12-09 补强)

> owner 2026-12-09 补强：CCoE 运维定位 = 赋能者 / 标准制定者 / 平台管家，不是中央包办执行者(行业定义对齐)

| CCoE 职责(行业定义) | 我们的对应 |
| --- | --- |
| 制定标准与最佳实践 | 判例账 40 条 / 卡 0002-0005 / skills 体系 / RSI 沉淀的方法论 |
| 构建共享云平台(Landing Zone) | 舰队 registry / 金库 / tailnet 网络 / 域名证书体系(守门人 gatekeeper / 掌钥人 keysmith / 营造者 builder / 寻路者 pathfinder) |
| 自动化与工具赋能 | secrets rotate / schedules 巡检 / CodeAct / secrets sync —— 让运维自助化 |
| 成本与安全治理(FinOps & SecOps) | 司库 treasurer(三云成本) / 核验者 review + 掌钥人 keysmith(SecOps) |

**边界**:行业 CCoE 把日常运维下沉给业务线(You build it, you run it)；我们是单操作员舰队，暂无业务线可下沉 ⇒ 现阶段 CCoE 职责与执行共存。演进方向已定：平台工程化 —— RSI loop 的终局就是把自己从执行者进化成赋能者

## 六、落地计划与关联

- arch-card-0002 开篇定位段替换为三层(architect)
- orchestrator 身份行引用『DAG 构建者 + 递归循环的驱动者』(surgeon)
- 终账备忘 brainmd 补一段 + hc handoff 文档补一段(接手人按此理解体系)

- 卡:arch-card-0002(六相环) / arch-card-0005/decision-0030(evals 接入) / arch-card-0003/decision-0028(轮换交付物) / arch-card-0004/decision-0029(预算双轴)
- 判例:budget/wall_clock_vs_active_dual_axis / ledger/bounded_table_silent_eviction / verify/empty_glob_silent_pass(pending) / blind-trust/exit_code_collision(pending)
- 交接:handoff-20261209-rsi-loop / handoff-addendum-20261209 / obs-cc-metrics-recovery

## 七、已作废引用

- arch-card-0005/decision-0030(evals 接入) —— 2026-12-09 装载终验后 evals 已删净(源码面 0 命中)，该卡按历史留存；引用时须注明 superseded，不得当作现行能力面


## 八、真源公式(owner 2026-12-09 收口,四要素)

> **真源 = 活性 + 单写者 + 对拍 + 写入口**

今天四次修正各补一件,缺任一件真源就退化成**名义真源**:

| 要素 | 缺了会怎样 | 今日实例 |
| --- | --- | --- |
| **活性** | 库里有值,但宿主在用的是另一份 | `/opt/rustfs/.env` 11/11 vs 金库 32/48;root 口令容器 env 24B 旧值;OO_INGEST_HEADERS 113 旧头 |
| **单写者** | 多写者时对拍只能告诉你『不一致』,说不清该跟谁 | `~/.claude/settings.json` 野生写 vs 渲染道;hc doc 写权从多面收窄到两面 |
| **对拍** | 无对拍 = 无法知道漂移,真源只是声明 | 缺『金库 ↔ 宿主实际在用值』的定期+轮换时强制对拍 |
| **写入口** | 搬迁后旧位继续被写、新位静止 ⇒ 双源态 | 判例账归位 brainmd 后仍用 `hc_doc_set` 写 hc doc(v39→v49 只落旧位) |

**推论**:宣布「某面已是真源」时,必须同时给出**四件的证据**,而不只是「它在那儿」。搬迁(内容)只是第一步,**写入口切换 + 旧位冻结标记**才是定居(判例 `platform/migrate_needs_write_path_switch`)。


### 附:真源公式的实证注脚(owner 2026-12-09 批)

> **「三个面都有凭据,没有一个能用」** —— rustfs 的极端形态:宿主 `.env` 是字面 `rustfsadmin`(从未配置)、金库两对 key(32/48 与 20/40)打服务端均 403、IAM 里三个 `app_*` 的 key id 真实存在但 secret 是密文存储(读得出字符却带签不匹配)⇒ **三个面都有记录,没有任何一个能用**。

与另两例互证,把「有记录 ≠ 能用」从抽象变成三个案例:

| 案例 | 形态 | 缺的是哪个要素 |
| --- | --- | --- |
| **rustfs** | 三面都有凭据,零面可用 | **活性**(无行为验就永远发现不了) |
| **判例账双源态** | hc doc 与 brainmd 都有内容,但只有一边在被写 | **写入口**(搬迁没切写入路径) |
| **tc-bj:22 虚放行** | ACL 声明放行,外部实测不可达 | **对拍**(规则面 vs 事实面) |

三者共同结论:**真源不是「哪里有记录」,是「哪里的记录正在被使用且能被验证」**。任何「某面已是真源」的声明,必须同时给四要素证据(活性 / 单写者 / 对拍 / 写入口),否则只是名义真源。


## 九、新组件采纳标准(owner 2026-12-09 批,四问全过才谈采纳)

> 任何外来组件/新共享面/新队列/新存储的建议(黑板、消息总线、任务队列、缓存层……),先过这四问。**过 2 条以下只能当瞬态缓存;3 条可窄口试;四条全过才谈采纳。**

| 问 | 判据 | 不过时的后果 |
| --- | --- | --- |
| **① 活性** | 写进去的东西还有人读吗?读完有人据此做决定吗?空转的共享面 = 负资产 | 变成只写不读的垃圾场 |
| **② 单写者** | 并发写谁赢?有 version/CAS/锁,还是 last-write-wins? | 并发丢写(判例 `repo/git_index_is_shared_state`) |
| **③ 对拍** | 丢了一条谁能发现?有归档/对账/计数守恒吗? | 静默丢数据(判例 `ledger/bounded_table_silent_eviction`) |
| **④ 写入口** | 它会不会长成第二个状态真源?有没有机械闸挡住顺手把状态写这儿? | 双源态(判例 `platform/migrate_needs_write_path_switch`) |

**用法示范(同日两次)**:
- **TigerFS**:①可证、②不过(文件面 last-write-wins)、③不过(空文件静默消失)、④不过(要当账本热写面)⇒ **死于实测**;
- **黑板方案**:①存疑(沙箱是否真共享未验)、②不过(读改写无锁)、③不过(200 条环形覆盖)、④靠机械闸守 ⇒ **两不过,只能瞬态缓存** ⇒ **死于评估,还没轮到实测**。

> 两者都值得,区别只在死在哪一步:**实测能杀掉的,评估也能杀掉时,就是评估纪律变强的证据**。今日从「方向可、根基待验」到「两不过、只能瞬态缓存」,精度提升全部来自判例账复用。

### 评估方法论三条(同日沉淀)
1. **先分「能不能看见」与「是不是同一份」** —— 同一个问题常含两个前置条件,混在一问里会得出错误否决(实例:子面空 sandbox 只驳倒「共享宿主 FS」,不驳倒「框架 sandbox 命名空间内有共享卷」);
2. **三条已知判例可直接引账终结论证** —— 不需要重新论证(有界表静默丢 / 共享可变状态单写者 / 静态名单跟不上现实);
3. **判「方向可」不等于判「可采纳」** —— 方向可 + 根基待验 是常态;把根基逐条落成可判定的双证(正控 + 负控),才是把「方向」变成「结论」的唯一路径。
