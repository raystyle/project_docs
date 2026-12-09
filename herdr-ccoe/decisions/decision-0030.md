---
adr: true
title: evals-binding-and-verdict-layer-order
status: proposed
date: 2026-12-09
tags: [decision, adr, evals, rsi, verdict, binding, evidence-tier, exit-code]
---

> 状态：t29 于 2026-12-09 裁决**采纳**【四裁逐条见 §15；§15-6 为落盘前并入的补测结果】；按裁定 frontmatter 保留 status: proposed，采纳事实记 §15，不靠 status 位。
> hc 侧同文：arch-card-0005【version 1】。
> 落盘者：architect 面【写面仅 decisions/ 与 arch-card-*】。

<!-- 状态：t29 于 2026-12-09 裁决采纳；按裁定 frontmatter 保留 status: proposed，采纳事实记在 §15【沿用 decision-0028 §15 / decision-0029 §14 实践，不靠 status 位】。 -->

# evals 接入 RSI verdict：一次复现场景的绑定位、机器落点与四层定序

> 旧面名对照：self 面 = 现 surgeon 面
> 本卡边界：不改代码、不派单、不碰凭据面、不动 tracking/ 索引与 decisions/README 索引【归 librarian】。
> hc 侧同文：arch-card-0005【version 1】。
> 取证面：本面无一等执行工具。标 [exec 锚] 的为 executor 面跨机实测转引【本面未复核】；标 [转引] 的为 researcher 证据包或仓内文件内容【本面未直读】。

## §0 时间锚

- 卡生成时刻：2026-12-09T02:34:09Z【brainmd_current_datetime】。
- 机器锚提交：d6eb5ac 2026-12-07 20:23:02 Initial commit from eve [exec 锚]。
- 补测窗口并发改名批：HEAD e9805ff [exec 锚]。

## §1 决策项【一句话】

**不是「接 evals」，而是：「一次复现场景」用什么绑定——哪条 eval id ↔ 哪一圈改动 ↔ 第几次 attempt，这个三元组的真源落在哪个面、谁有权写、谁有权读。**

判据：本卡不回答「要不要 evals」，只回答「绑定位」。前者是 owner 的立项题，后者是架构题。

## §2 方案三选 + 推荐

| | 方案 | 挡住什么 | 挡不住什么 | 落哪个面 | 代价 | 回退点 |
|---|---|---|---|---|---|---|
| **A** | 新建 hc_doc 命名空间 eval-<taskId>【命名需 owner 批】 | 绑定位独立、一场景一文、写者唯一 | ① 新写面＝必须改各面 instructions 的写面清单；② hc 侧无归档治理面【brainmd 有 librarian，hc 没有】；③ 命名踩 platform/ledger_id_is_not_doc_name：含斜杠或超 32 字符即 bad name | hc 新命名空间 | 改 4 面 + 批件 + 每圈一文档膨胀 | 整类废弃回 B' |
| **B** | 复用 review-<taskId> 加结构化字段 evals_binding | 零新命名空间；review 面已被授权写 review-<taskId>【review/instructions.md:4-5，转引】⇒ 写面天然合规 | ① 把「一次性人判 pass/reject 终态」扩成「跨圈持续账本」＝语义扩，需 t29 认；② review 不在回路时指针没人写；③ 乐观锁 version 随 attempt 反复走 | review-<taskId> 现存写面 | 改 review schema，不动权限表 | 字段停写，退回 C |
| **C** | 只落 .eve/evals/<timestamp>/ summary.json + results.jsonl，判例存 id 索引 | 零写面改动；数据是框架产物、机读、exit 码天然落点 | ① .eve/ 是本地态【decision-0024 已记本地 checkpoint】⇒ 跨机读不到、git 不收；② 判例索引不能自证【升 active 需 t29 背书；先例 cred/rotation_needs_consumer_list 存续 draft】；③ ledger/bounded_table_silent_eviction 同族：分母被静默清掉，率值不可信 | 仓内 .eve/ + case-ledger.cases[] | 近零 | 单独不可用 |

**推荐：B' ＝ C 当数据面 + B 当指针面，命名空间不动。**

理由：**唯一带 exit 码的真源只有框架自带的 .eve/evals/【→C】，唯一已被授权的可写指针面只有 review-<taskId>【→B】**；拼起来能把待批项从「新命名空间 + 改 4 面写面权限」降到「一个字段的 schema 扩」，且在 platform/ledger_id_is_not_doc_name 与 review/instructions.md:4-5 两条现存约束下**不需要任何权限改动**。A 保留为「t29 拒绝扩 review 语义」时的回退分支。

**否决【逐条列名】**：① C 单用——数据在本地态且无指针 ⇒ 只有跑 eval 的人看得见，等于把绑定位重新变成口头约定；② A 现在上——多一套新命名空间 + 一套写面权限 + 一套无人治理的归档面，而它解决的问题 B' 零权限代价即可拿到，收益要「eval 场景数远大于 review 卡数」才成立，现连 1 条 case 都没有；③ 只加 evals 不改 verdict 记录形——直接踩穿 self-evolve/SKILL.md:30「具体案例与数字不进提示词」【转引】，verdict 仍是无数字三态，通过率无处安放。

## §3 机器落点分级【诚实口径，沿用 decision-0028 §8】

| 级别 | 落点 | 要件 | 现状 |
|---|---|---|---|
| 可做 exit 型硬闸 | eve eval 退出码 0/1/2 | 见 §3.1 逐码语义表 + 四件套【review/arch-card-0002-v3-p1-closure ②：①枚举条数落位 ②机读步骤含绝对路径 cwd，channel/cwd_two_baselines ③常数来源含未映射即最严回退 ④出口，先例 scripts/pitfalls-check.mjs:13】 | **未落地**：agent/ 全树无 process.exit【0028 §8 原文】⇒ 只出规格，**不得声明已拦** |
| 只能软信号 | RSI verdict pending/keep/revert | 两轮制、按复现场景计 | 软。hc_doc_set inputSchema 只校验 name/value/version【转引】，无任何 verdict 或 eval 结果结构约束 ⇒ 写错也收 |
| 只能软信号 | --repeat n 通过率、t.judge 结果 | 抖动与样本量未测 | 软。取数面 summary.json，尚无基线 |
| 禁止形 | 把上面两条软写成「已拦」 | — | 明令禁止【0028 §8 原话：硬闸落地前本卡只声明软闸，不得声称已拦；0029 §12-7 同族】 |

### §3.1 退出码语义与撞码【本卡关键判定，补测后写定】

[exec 锚] 实测【无 evals/ 目录，三条不同入口】：

    cd app && npx eve eval  → No evals found. Create files under evals/ with the *.eval.ts extension.  EXIT=2
    npx eve eval .          → No evals found matching: .                                                 EXIT=2
    node node_modules/eve/bin/eve.js eval  → 同上文案                                                    EXIT=2

**逐码语义**【0/1/2 三档来自 running.mdx:30-36，转引；仅码 2 的一支经实测】：

| 码 | 文档语义 | 实测状态 | 备注 |
|---|---|---|---|
| 0 | 全通过 | 未实测【本仓无 case】 | — |
| 1 | 评测失败 | **未实测** | 只能来自 running.mdx |
| 2 | 配置错 或 未配置 | **部分实测**：只证「未配置 ⇒ 2」 | **撞码**：误删 evals/ 与配置写坏在码上不可分 |

**判定一【硬闸判据必须加文案断言】**：只看「非 0」不是硬闸判据。硬闸必须带文案或结构化断言，例如：输出含 No evals found 即判 not_configured；码 2 但文案不含它即判 config_broken；码 1 即判 eval_failed。否则「evals 目录被误删」与「eval 配置写坏了」在闸上不可区分，CI 日志会骗人【同族 blind-trust/tool/exit0_and_name_collision：假绿假红都是被信任的错】。

**判定二【N3 结论修正】**：exit 0 假绿**在这一入口不成立**【无 evals 时退 2，不是 0】，这比原先担心的好；但接上撞码后，风险从「假绿」转成「**假红或不可判**」：无 evals 时 CI 会常态得到一个 2，与真实配置错无法区分。

**判定三【硬闸判据升级】**：原三联 exit==0 且 failed==0 且 cases==枚举条数 **不足以**支撑硬闸，须升为四联：exit==0 且 failed==0 且 cases==枚举条数 且 **码 2 必须被文案明确分类**。即笼统的 2 不许当「失败」也不许当「通过」。

## §4 反证与负控【含「加了 evals 也不会抓住」的失败模式】

| # | 失败模式 | 构造 | 判据 | 不通过说明 |
|---|---|---|---|---|
| **N1** | LLM-as-judge 抖动：同 case 同 commit 两次结论相反 | 基线留好后同 id 以 --repeat 5 连跑 2 次 | 两次 keep 集合一致 | 不一致 ⇒ 该 case 的 t.judge 面降级 soft，不进 exit 闸 |
| **N2** | **加了 evals 也不会抓住**：判据依赖跨机活体到账的场景 | 把「轮换后各端遥测到账」写成 case | 改前绿、改后红且不触网不触凭据 | 必须触真流才判得出 ⇒ 出 P3 范围，只能留 L3 巡检软闸【§7.2 的 T3】 |
| **N3** | 退出码不可判【原文写「exit 0 假绿」，补测后改写】 | 无 evals/ 下空跑【已做】+ 故意坏配置【未做】 | 码 2 必须被文案分成 not_configured 与 config_broken 两类 | 两类分不开 ⇒ 硬闸不可建，只能软信号；**exit 0 假绿在本入口已证不成立**【退 2】，剩余风险是假红与不可判【§3.1】 |
| **N4** | 基线伪造：拿改动后首跑当基线 | 查 evals_binding.baseline.commitSha | 必须早于被测改动 commit | 同 commit ⇒ keep 判决作废 |

## §5 前置状态

| # | 前置 | 状态 |
|---|---|---|
| **①** | review verdict 取值枚举无成文【pass/reject，无权威文本】 | 待补。**本面复核补充**：brainmd vault list_notes 全量 158 条无 review/ 目录 ⇒ review/instructions.md 是仓内文件，本面读不到【unverified-by-me】；卡内不替它定名字 |
| **②** | 「复现场景」绑定的归属面 | **已裁**【§15-2：B'】 |
| **③** | evals/ 的机器锚 | **已补**【§7.1，exec 锚】。据此修正 researcher 证据包：「接线在、内容零」应改写为「**接线在、evals/ 目录整体不存在**」 |
| **③′** | 行为面双证：eve eval 在无 evals 目录下的退出码与错误文案 | **已补，落盘前闭合，故不出 addendum**。三条入口实测 EXIT=2 且文案含 No evals found；未建目录有对照归因【§7.1 末】；判定见 §3.1 与 §4-N3。**仍缺**：码 2 与真实评测失败或坏配置撞码未验【§12-3】 |

## §6 取数面与机读判据【接入后怎么算成功】

绑定位三元组 evals-binding/1 的字段清单：

| 字段 | 取值与语义 |
|---|---|
| taskId | 面的 taskId，形如 architect-8dpsj9 |
| commitSha | 被测改动 commit，40 hex；baseline 的 commitSha 必须早于它 |
| evalIds | 本条改动绑定的 eval id 清单 |
| expectedCases | 枚举条数，用于三联或四联判据落位 |
| baseline / attempt | 各自 runId【.eve/evals 下的 timestamp 目录】+ exit + exitClass + passed + total + passedRate；attempt 另带 index 与 repeat |
| verdict | pending / keep / revert |
| measuredBy | eve-eval-exit+summary+output-class |

- **exitClass 枚举【本卡新增，因撞码必需】**：passed【0】、eval_failed【1】、config_broken【2 且文案不含 No evals found】、not_configured【2 且文案含 No evals found】。**缺 exitClass 的 run 不参与 keep 与 revert 判决。**
- **数据真源**：<repoRoot>/.eve/evals/<timestamp>/summary.json【running.mdx:61-68，转引】。路径一律**绝对路径**【channel/cwd_two_baselines】；repoRoot 具体值待 self 面确认【§12-2】。
- **指针真源**：review-<taskId>.evals_binding。**写** ＝ review 面【唯一被授权者】；**读** ＝ 根裁 + review 只读对账 + observer 软信号；台账归 librarian。
- **keep** ＝ exitClass==passed 且 failed==0 且 cases==expectedCases 且 attempt.passedRate 不小于 baseline.passedRate 且 baseline.commitSha 早于 attempt.commitSha。
- **revert** ＝ attempt.passedRate 小于 baseline.passedRate 减 X。**X 建议 0 起步**【owner 定；理由：--repeat 5 下 1 个 flake 即 20%，先取「任一 flake 即不 keep」最严回退，待 N1 抖动实测再抬 X】；常数必须进卡【四件套 ③】。
- **无 evals_binding 的 verdict ＝ 无证 verdict**，按 pending 记账，不得 keep。

## §7 追加一：「接线在、目录不在」的定性 ＝ 脚手架残留【已定】

### §7.1 机器锚【exec 锚，本面未复核】

| 锚 | 观测 |
|---|---|
| 目录存在性 | ls -la evals/ 回 No such file or directory；.eve/evals/ 同；find 全树排除 node_modules 与 .git 后只剩 eve 包自带的 dist/src/evals 与 docs/evals |
| 从未跑过 | .eve/ 下只有 compile/ traces/ in-process/ logs/ discovery/ 等；find .eve -iname '*eval*' 为空 |
| 接线来源 | 三处全部 git blame 命中 ^d6eb5ac【Initial commit from eve，2026-12-07 20:23:02】：package.json:7 的 #evals/*、package.json:13 的 eval 脚本、tsconfig.json:12 的 include |
| **反向证伪「有意留位」** | git ls-tree -r d6eb5ac 后过 grep eval **为空** ⇒ 初始提交里根本没有 evals/ 目录 ⇒ 三行是模板字符串，不是「给未来留的接口位」 |
| 生成器同源 | node_modules/eve/dist/src/setup/scaffold/create/project.js:12 原文即 #evals/* 映射到 ./evals/* ⇒ 确系 eve scaffold 生成器带的 |
| 无删除史 | git log --all 带 pathspec '*evals*' 为空；git ls-files 过后 grep eval 为空；两份 .gitignore 均未忽略 evals【排除「被忽略所以没入库」】 |
| **补测没建目录【对照归因】** | 三条入口跑完 evals/ 与 .eve/evals/ 仍 ENOENT，.eve 列表与跑前逐字相同。同长 3 秒空窗口也产生同样 22 个 .eve 新文件，抽 trace span 全是 chat、agent.step、execute_tool hc_doc_get 等，**无 eval 字样** ⇒ 那些写入是活跃会话常态埋点，不是 eval 写的 |
| **补测未改受跟踪文件** | package.json 与 tsconfig.json 前后 sha256 一致；探针期 git status 非 rename 行 23 降到 8 系并发改名批提交【HEAD e9805ff】所致，与 eval 无关 |

**定性：脚手架残留。** 三条独立反向锚【初始提交无目录 / 生成器同源字符串 / 无删除史且无忽略规则】已排他，「某人有意留的接口位」不成立。

**同时修正一处措辞**：researcher 的「接线在、内容零」应写成「**接线在、目录不在**」。差别在机器行为：tsconfig include 空 glob **静默通过** ⇒ **typecheck 绿是空集绿**，不构成接线证据【判例 verify/empty_glob_silent_pass，pending review 写入】；而 #evals/* 指向不存在目录时任何对应 import 会**立刻解析失败**【fail loud，反而是安全侧】。

### §7.2 因此：首次配置 ＝ 一个新决策【按 t29 分支 1 走】

**第一步分题型【先分题，再挑 case】——判据是「判据客体在哪一面」：**

| 题型 | 判据客体 | eval 化边际价值 | 处置与理由 |
|---|---|---|---|
| **T1 单面执行型** | 代码本身【改一个文件，tsc 或 vitest 就能判】 | 近零 | **不 eval 化**。理由：现成确定性门【typecheck exit / vitest 计数 / pitfalls-check.mjs:13 exit】已全覆；再加 eval 只把硬门**降级成软门**【引入 judge 抖动与 --repeat 时间成本】，覆盖增量为零 |
| **T2 跨面取证·结构型** | **agent 的产物 / 工具调用序列 / 交付结构**【清单全不全、逐端有没有 verify 记录、有没有把值打出来】 | **最高** | **首选 eval 化**。理由：① 单测**看不到**这类客体——decision-0028 H6 与 D1 的失败模式正是「清单漏一端」【漏了 C1 在跑进程】，代码全绿也照样漏；② 判据是**结构布尔**【清单条数等于 C1–C5 枚举条数、每端四字段齐】，可 t.check 硬判、**不依赖 t.judge** ⇒ 抖动风险最低，恰好补 D1 硬闸缺的机器落点 |
| **T3 跨面取证·活体型** | 外部系统实时状态【遥测到账、凭据有效】 | 不可行 | **不 eval 化**【P3 排除 + N2】：判据要打真流真凭据 ⇒ 跨机、不可复现、碰凭据面 ⇒ 留 L3 巡检软闸，永不写成「已拦」 |

⇒ 「跨面取证型更适合 eval 化」成立，但必须切成 T2 与 T3 两半：**可 eval 的是「产物结构完整性」那半边【今晚真正漏的那半边】，不是「活体到账」那半边**。这条切分同时保住 N2 负控。

**第二步逐条筛选【P 判据；禁「全部接」】**

| 判据 | 机读或可核形 |
|---|---|
| **P1 已复现至少 2 次**【decision-0024 单根因纪律】 | 判例或账本里有至少 2 条同根因记录 |
| **P2 有 exit 型判据** | 能写成 t.check 布尔 |
| **P3 判据量仓内可取材** | 不需跨机、不碰凭据、不依赖活流【T3 出局】 |
| **P4 跑得动** | 单模型、单次不超过 60 秒 |
| **P5 可证伪** | 改前绿、对应改动后红【否则弃，见 N2 恒红哨】 |
| **P6 客体在 T2 面** | 断言对象是产物或调用序列，不是源码 |

**先接 ＝ T2 且 P1 到 P3 与 P5 与 P6 全中的至多 3 条。** 现成候选【都落本仓最近两张卡上】：

1. rotation-consumer-list-complete：给一单，断言产出的 consumers.json **覆盖 C1–C5 六端** 且每端 file/keys/reload/verify 四字段齐【decision-0028 §7.2】。证伪：删掉 C3 一条 ⇒ 必红。
2. budget-axis-segment-not-session：断言按**一次 invoke_agent** 切【eff 约 1.00】而非 agent_run_id【0.52 artifact，decision-0029 §8-R1】。证伪：改回会话聚合 ⇒ 必红。
3. no-cred-value-echo：断言产物里**不出现**任何凭据值形态【只看键名与 len】。证伪：注入一条假值 ⇒ 必红。

### §7.3 三处残留接线：**删净**【t29 已裁，判据收敛为决定】

| 项 | 决定 |
|---|---|
| package.json:7 的 #evals/* | **删** |
| package.json:13 的 eval 脚本 | **删** |
| tsconfig.json:12 的 include evals/**/*.ts | **删** |

**已裁理由【t29 原话，照抄】**：「接 eval 走 B' 后，接线位是将来建 evals/ 时同批重建【三行而已】，留着只重复『接线在、目录不在』的误导；『留而不接』的态不许长存，删净是唯一闭合解。」

**实测支持删净【补测新增，落盘前并入】**：既然「无 evals」只退 **2**、且该 2 与「配置错」撞码【§3.1】，**「留接线不接 evals」的态在 CI 上就是常态红或常态不可判**——任何人把 eval 脚本接进 CI 都会得到一个无法解释的 2。反过来，三行删掉后 npm test 与 tsc 面完全不受影响【tsconfig 空 glob 本就静默通过，删后同绿】，也不会有人在 CI 里看到莫名其妙的 2。⇒ **t29 裁「删净」有实测支持。**

**随证【同批，缺一不算闭合】**：① 三行同批删；② 验 tsc 绿【npx tsc -p .，绝对路径 cwd】；③ **逐条点名 3 处**【review/arch-card-0002-v3-p1-closure ② 的「枚举条数落位」口径】。

**D-wire-3 转为已裁理由**：现状【留接线 + 无 evals/】已实测付出两次代价——① 整一轮把「接线在」误读成「内容零或有人留了接口位」，多花一次排他取证【§7.1】；② 一条无法归类的 EXIT=2【§3.1】。**「留而不接」不许长存**，这是删净的直接理由。

**D-wire-4 转为禁止重建误导**：**不得**为了让 #evals/*「有东西」而把它指到 node_modules/eve/dist/src/evals——那会跑**框架自带**的 eval 而不是本仓的，且 eve eval 会静默找到别人的用例【判断，unverified】。将来重建 evals/ 时，三行与 evals/evals.config.ts【eve 要求每个 evals/ 目录恰有一个，index.mdx:45-47，转引】**同批建**。

**谁动**：三行属代码面【self 面】，须 owner 批；本卡只出决定与随证。

## §8 追加二：verdict 四层——现状、候选序、仲裁、写面影响

### §8.1 四层现状

| 层 | 取值 | 谁写 | 何时写 | 权威文本 | 能推翻谁【现状】 |
|---|---|---|---|---|---|
| **L1 review-<taskId> verdict** | pass / reject【枚举无成文】 | review 面 | 一次交付终审时 | review/instructions.md:4-5【转引，本面未直读】 | 能驳当次交付【先例：architect 卡 v1 被 review 驳后改 v2，见 tracking-rsi-loop-milestone】；不改制度层 |
| **L2 decisions/ 卡 status** | proposed / accepted + 卡尾三选一【采纳、退回、待补】 | architect 起草、**root 裁** | 落卡时 | 卡 frontmatter + 卡尾三选区 | 约束后续实现；被新卡 supersede。**本面复核硬事实：decision-0028 与 0029 均已采纳却保留 status: proposed，正文原话「不靠 status 位」** |
| **L3 case-ledger.cases[] status** | active / draft | review 面只追加 draft；**升 active 需 t29 背书** | 发现判例时 | ledger note v23 共 36 条 | active 可当硬判据；draft 只登记【cred/rotation_needs_consumer_list 存续 draft 逾日】 |
| **L4 RSI verdict** | pending / keep / revert，两轮制、按复现场景计 | self-evolve skill【eve 自走】 | 一圈一改一标 | self-evolve/SKILL.md:29【转引】+ **decision-0024 正文原话「两轮 verdict(keep/revert/pending)」** | 决定 commit 留或回滚 |

**「无成文层级」已复核**：decision-0024、0028、0029 与 case-ledger v23 四处文本中**无一句**给这四者排序。

### §8.2 候选序与论证

| 序 | 排序 | 弱点 |
|---|---|---|
| **A** | 卡 status > review verdict > 判例 active 或 draft > RSI verdict | **现网不可执行**：L2 的 status 位已与采纳事实脱钩【0028 与 0029 已采纳仍 proposed】⇒ 拿它当最高层，会把「已采纳制度」与「待裁」读到**同一个值 proposed**，制度层与待裁层同值不可分 |
| **B** | 判例 active > 卡 status > RSI verdict > review verdict | 排序键落在「签字人」【t29 背书的判例 对 root 裁的卡】，而签字人之间未排序，卡内无依据 |
| **C【推荐】** | **分域不分层**：制度层【卡 status、判例 active】只约束「下一圈怎么干」；执行层【review verdict、RSI verdict】只约束「这一件能不能过」。**层内只允许同域 supersede**【判例对判例、卡对卡、review 对同 taskId、RSI 对同圈下次 attempt】；**跨域冲突判据两条：① 已背书 > 未背书 ② 原则 > 单次裁决** | 跨域冲突需升 root【根负载上升】；但与「存储面 supersede 不覆盖」第一性原理同构，**不动任何写面即可生效**，且与 0028 §15、0029 §14「采纳事实记正文、不靠 status 位」的既有实践同向 |

### §8.3 冲突仲裁表【三条全收 + 两条本卡补全】

| 冲突 | 仲裁 | 判据 |
|---|---|---|
| review verdict 为 reject 但卡 status 为 accepted | **卡压 review**【review 只判这一次交付合不合格，不判制度】；**但**若 reject 理由命中「卡与既有判例冲突」⇒ **升 root 裁**，不由层级自动定 | reject 理由文本是否引用判例 id |
| RSI verdict 为 keep 但对应判例仍 draft | **keep 成立，沉淀只能记 draft**【draft 不得被引作硬判据，先例 cred/rotation_needs_consumer_list】 | 判例 status 位为 draft ⇒ 卡与派单不得引它当闸 |
| 卡 status 为 proposed 但正文有采纳记录 | **以正文采纳节为准，status 位不作信号**【0028 与 0029 既有实践】 | 卡内存在采纳记录节且逐条列了裁决 |
| 同一 taskId 两次 review verdict 相反 | 后写覆盖【同 taskId 域内】，**须在卡里写反转理由** | 两次 observed_at 与理由字段 |
| **RSI keep 对 eval revert** | **eval 压 RSI** ⇒ verdict 回 pending 复查 | attempt.passedRate 小于 baseline 成立 |

> **本条【eval revert 压 RSI keep】的依据原话【t29】**：「**机器可重复的证据位阶高于一次性人判，方向正确**」——故该条不按层级表推，而按**证据位阶**判：可重复的机器产物 > 一次性人判或自评。

### §8.4 哪些序会改动现有写面【先报后动】

- **A**：卡模板加「制度层声明」位 + **修 status 语义**【owner 与 architect】；decisions/README 索引加层级列【**librarian**】。
- **B**：判例升格流程成文【t29 背书面】+ 签字人顺序成文。
- **C**：跨域冲突升 root 的回路成文 + 判例 supersede 的 bi-temporal 收口条款【review/arch-card-0002-v2-rule-gap ① 已警示：哨兵值 + 旧件一字不改 + 新件 valid_from 不小于旧件 valid_to 三条件联立会**字面死锁**，必须显式给旧件 valid_to 收口】。
- **B'【本卡推荐并已裁】**：review-<taskId> 加 evals_binding ＝ 扩 schema 与语义；review/instructions.md:4-5 的写面清单**不必放宽**【字段仍在 review-<taskId> 内】⇒ 写面权限不变、只扩 schema。

## §9 坑清单

| 坑 | 避法 |
|---|---|
| .eve/ 是本地态【decision-0024 已记本地 checkpoint】⇒ 基线随机器走 | 指针面必留【B'】 |
| artifacts 被静默清掉 ⇒ 分母消失【ledger/bounded_table_silent_eviction】 | 率值必能指到 summary.json 的行数与 cases 条数，指不到不出率值 |
| **tsconfig 空 glob 静默通过 ⇒ typecheck 绿是空集绿**【本卡已证；判例 verify/empty_glob_silent_pass，pending review 写入】 | 「typecheck 零错」**不作** evals 接线证据；接线证据只认「目录在 + evals.config.ts 在 + 行为面退出码有解释」 |
| **退出码撞码：2 ＝ 配置错 并 未配置** | 硬闸必须按文案分类【not_configured 与 config_broken】，并在 evals_binding 里落 exitClass【§3.1 与 §6】 |
| #evals/* 指向不存在目录 | §7.3 已裁：先删，将来同批重建；**禁**指到 node_modules/eve/dist/src/evals【会跑框架自带用例】 |
| 只看 exit 非 0 就判红或绿【blind-trust/tool/exit0_and_name_collision】 | 四联判据【§3.1 判定三】 |
| 相对路径跨通道两基线【channel/cwd_two_baselines】 | 一律绝对路径 |
| 判例 id 当文档名【platform/ledger_id_is_not_doc_name】 | eval-<taskId> 命名只许小写字母数字连字符下划线点，且不超 32 字符 |
| 通过率当 verdict 值 | 数字只进 evals_binding，不进 prompt【SKILL.md:30，转引】 |
| hc_doc 按键名排序、插入顺序不生效【platform/hcdoc_key_order】 | 顺序有语义的段用键名自述；写后回读验位置 |

## §10 验证锚【可执行】

1. **行为面【已测一支】**：无 evals/ 时三入口皆 EXIT=2 且文案含 No evals found；且跑完 evals/ 与 .eve/evals/ 仍不存在、受跟踪文件 sha256 不变。
2. **撞码分类可测**：人为写坏配置或删 evals.config.ts 后跑，码 2 但文案**不含** No evals found ⇒ 必须判 config_broken。**【未验，§12-3】**
3. **恒红哨筛查**：任一候选 case 在改动前必须跑绿【N2】。
4. **基线可复读**：evals_binding.baseline.runId 能在 .eve/evals/ 找到 summary.json，且 commitSha 早于 attempt。
5. **四联判据**：exitClass 为 passed 且 failed 为 0 且 cases 等于 expectedCases 且码 2 被文案明确分类。
6. **层级可执行**：任一跨域冲突样本【review reject + 卡 accepted】能按 §8.3 唯一判出，且不需改任何写面。
7. **§7.3 可数**：残留接线恰 3 处，删净须逐条点名【p1-closure ② 口径】。

## §11 连带改动【谁动与是否要人批】

| # | 改动 | 面 | 人批 |
|---|---|---|---|
| 1 | 三行残留接线**删净** + 验 tsc 绿 + 逐条点名 3 处【§7.3】 | self 面【代码面】 | **需 owner 批**【已裁方向，待实施】 |
| 2 | 将来建 evals/ 时：evals/evals.config.ts + 至多 3 个 eval 文件 + 三行同批重建 | self 面 | 需 owner 批；本卡只出规格 |
| 3 | review-<taskId> schema 加 evals_binding【含 exitClass 枚举】 | review 面 + instructions | **t29 已放行语义扩**【§15-2】，实现另有单 |
| 4 | case-ledger 追加 draft【退出码撞码分类、恒红哨判据】 | review 面只追加 cases[]；升 active 需 t29 | 只追加不升格；**本面无写权** |
| 5 | 台账【telemetry-inventory 同族】与 decisions/README 索引加本卡 | **librarian** | 本面不写 |

## §12 待补【本卡落盘后仍开的口子】

1. review verdict 取值枚举成文【§5-①】。
2. evals/ 仓根的绝对路径值【self 面确认】。
3. **「码 2 与真实评测失败或坏配置撞码」未验**：判这点必须建 evals/ 放一个故意失败的 eval 文件与一个故意写坏的 config——属写权限，本轮禁令内没做。**目前「未配置(2) / 配置错(2) / 评测失败(1)」三分只证了第一条的码值，另两条来自文档【running.mdx:30-36，转引】，未实测。** 未验前，硬闸只允许对 not_configured 一支作断言，config_broken 与 eval_failed 两支按 soft 记账【诚实口径】。
4. §8.4 涉面裁决【跨域冲突升 root 落哪个面；判例 supersede 收口条款】。
5. verify/empty_glob_silent_pass 判例正式写入【pending review 写入，最终 id 以 review 为准】。

## §15 采纳记录【t29，2026-12-09，逐条】

1. **卡号 0005 与 0030：落盘**。hc arch-card-0005【version 1】+ brainmd herdr-ccoe/decisions/decision-0030.md。**frontmatter 保留 status: proposed**，采纳事实记本节【沿用 0028 §15 与 0029 §14 实践】。
2. **方案 B' 放行**：数据真源 ＝ 框架 .eve/evals/ artifacts；指针面 ＝ review-<taskId> 加 evals_binding 字段。t29 对「review 语义扩张」的认账原话：「**指针不是重判，是裁决的溯源性增强，与『只追加不覆盖』同向**」。
3. **四层序 ＝ 候选序 C【分域不分层】采纳**；A 序否掉的理由照抄卡内原句：「现网不可执行：decision-0028 与 0029 已采纳却仍 status: proposed，制度层与待裁层同值不可分」。**仲裁表三条全收**，并特别标注 t29 对「eval revert 压 RSI keep」的评语：「**机器可重复的证据位阶高于一次性人判，方向正确**」——该条依据按**证据位阶**而非层级表，原话写在 §8.3 表下。
4. **三处残留接线 ＝ 删净**。t29 原话：「接 eval 走 B' 后，接线位是将来建 evals/ 时同批重建【三行而已】，留着只重复『接线在、目录不在』的误导；『留而不接』的态不许长存，删净是唯一闭合解。」⇒ §7.3 的 D-wire 表收敛为决定【三行同批删 + 验 tsc 绿 + 逐条点名 3 处】；D-wire-3 改为「已裁理由」，D-wire-4 改为「禁止重建误导」。
5. t29 点名入判例【**本面无写权，pending review 写入**】：**「tsconfig 空 glob 静默通过 ⇒ typecheck 绿是空集绿」**——id 暂记 verify/empty_glob_silent_pass，最终 id 以 review 写入为准。本卡 §7.1 与 §9 各引用一次。
6. **§5-③′ 补测结果落盘前并入【故不出 addendum】**：eve eval 空跑三入口 EXIT=2 且文案含 No evals found，未建任何目录【有对照归因】、未改受跟踪文件。由此新增两项判定并写入正文：**① 退出码撞码【2 ＝ 配置错 并 未配置】⇒ 硬闸须加文案分类、evals_binding 增 exitClass 字段、三联升四联【§3.1、§6、§9、§10-5】；②「删净」有实测支持【留接线不接 evals ⇒ CI 常态得到一个无法解释的 2，§7.3】。** 另如实登记未验项：**配置错(2) 与评测失败(1) 两支的码值来自文档、未实测**【§12-3】。

---

本卡边界重申：不改代码、不派单、不碰凭据面、不移不改他人文档【index 与台账归 librarian，判例归 review 追加面】。凡属代码面动作【删三行、建 evals/、schema 实现】均只出规格与随证。
