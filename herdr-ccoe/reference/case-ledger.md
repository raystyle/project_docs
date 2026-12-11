---
title: 判例账(case-ledger)
project: herdr-ccoe
type: reference
tags: [reference, precedent, case-ledger, single-source]
source_hc_doc: case-ledger
source_version: 50
migrated_at: 2026-12-09
migration_method: program-export(program 内读 hc doc 值 → 渲染 → 写 brainmd,零手工转抄)
cases: 135
single_source_of_truth: 本笔记(brainmd);hc doc case-ledger 自 2026-12-09 起为冻结快照,仅留指针
---

# 判例账(case-ledger)—— 单一事实源

> **本笔记是判例账唯一真源**(brainmd)。hc doc `case-ledger` 自 2026-12-09 起**正文冻结**,仅留超期指针;新增判例一律写本笔记,不再写 hc doc。
>
> 引用形:`判例取 case-ledger:<id>`。机读镜像 = 仓内 yaml(生成方 = surgeon);漂移对拍以本笔记为准,单向 本笔记 → yaml。

## 1. `cred/proof_by_three_faces`

**status=`active` · endorsed_by=`t29`**

**规则**: 判凭据/端点值真伪用三面自洽:代码默认值 + 配置面有无覆盖 + 监听面连通佐证(curl 只报码)。三面一致才算真值。

## 2. `hc_file_read/identity_equation`

**status=`active`**

**规则**: 截断恒等式 = (first-1)+returned+missingLines=lines(仅 offset=1 成立)。

## 3. `hc_file_read/not_untruncated`

**status=`active`**

**规则**: limit 超文件行数 ≠ 整读:CLI 约 8MB 返回上限。

## 4. `path/two_sources_of_truth`

**status=`active`**

**规则**: 派单前先定真源。已踩四例:herdr-ccoe 源码仓在 lan-win;settled 真源 <cwd>/.eve/herdr-status/events.jsonl;服务登记真源 ccoe_cli/data/registry/services.yaml;skill 真源 app/agent/skills/。

## 5. `event/settled_schema`

**status=`active`**

**规则**: settled 行判别字段是 kind 不是 type;11 键无 terminal/address。

## 6. `perf/full_scan_masquerade`

**status=`active`**

**规则**: 多路并联返回的全局计数完全一致 + 耗时≈单路 ⇒ 收窄没省工作。

## 7. `doc/read_whole_paragraph`

**status=`active`**

**适用**: 所有「做不到」的技术判断

**规则**: 引文档证明「做不到」前必须读完整个段落与上下文,并在仓里找先例。「父面看不见」≠「没有面能看见」。

## 8. `repo/backup_commit_pollution`

**status=`active`**

**适用**: 备份/临时产物与仓库同处一地的场景

**规则**: 备份放仓内会被 git add -A 收进提交。正道=备份放 /tmp/<task>-bak/。

**锚**: backup/not_in_scan_tree

## 9. `perf/parallel_bucket_effect`

**status=`active`**

**规则**: 多面并行扇出收益由最慢面决定(木桶):≥3 面且各面耗时同量级才扇出。

## 10. `perf/unknown_jitter_not_concurrency`

**status=`active`**

**适用**: 任何「现象共变」的归因推断

**规则**: 别把同时出现的两件事判成因果;先做去掉怀疑变量的对照组。

## 11. `load/ondemand_subagent_not_startup_fixed`

**status=`active`**

**适用**: 判定「某改动是否已装载/生效」的一切场合

**规则**: 不要用 dev server 主进程 mtime 推断子 agent 面的装载面:子 agent 会话按需 spawn 读最新代码;判装载面唯一正道 = 在该面上实跑一次。根会话长驻才真需重启

## 12. `hook/timer_cancel_has_no_window`

**status=`active`**

**适用**: 任何「到点自动处置」的机制设计

**规则**: 定时器回调里没有可用的 cancel 窗口;零调用+模型静默时该形态不可达,只能 arm+记事件由上层兜底。

## 13. `verify/self_destructive_needs_external_recovery`

**status=`active` · endorsed_by=`t29`**

**适用**: 一切会让进程/服务自毁的验证设计

**规则**: 自毁式验证的复原必须由外部执行面持有;三件:外部复原单据 / 独立旁路 / cp -a 备份 + sha256 对拍 + 二次启动。

## 14. `readscreen/stale_buffer_vs_current_fault`

**status=`active` · endorsed_by=`t29`**

**适用**: 按屏面文本判活死的一切场合

**规则**: 屏面文本不是现态:必须带序/带时间,或交叉独立数据面,或先清屏再取样。

## 15. `codeact/tools_proxy_typeof_lies`

**status=`active` · endorsed_by=`t29`**

**适用**: 一切用 CodeAct/workflow 程序内探工具面的场合

**规则**: 程序内 tools 是代理:typeof/Object.keys/hasOwnProperty 全假阴性;唯一判据=真调用 + 匹配 No tool named + 阴性对照。

## 16. `channel/cwd_two_baselines`

**status=`active` · endorsed_by=`t29`**

**适用**: 跨执行通道拼相对路径的一切派单与脚本

**规则**: 框架 bash cwd=仓根,hc_exec cwd=…/app;同一相对路径落到不同文件且不报错。一律写绝对路径。

## 17. `probe/anchor_must_exist`

**status=`active` · endorsed_by=`t29`**

**适用**: 一切「探某能力在不在」的探针设计与派单模板

**规则**: 探针锚点必须必然存在(/etc/hosts、仓内 README);判据分两层:是否持有 / 能否干活。

## 18. `probe/existence_double_witness`

**status=`active` · endorsed_by=`t29`**

**适用**: 一切「某面/某处到底有没有这个能力」的存在性判定

**规则**: 存在性判定必须「声明面 × 行为面」双证;不一致时先当漂移查,不当故障修。

**锚**: codeact/tools_proxy_typeof_lies / probe/anchor_must_exist / load/ondemand_subagent_not_startup_fixed / probe/search_surface_false_negative

## 19. `codeact/search_bridge_vs_top_level`

**status=`active` · endorsed_by=`t29`**

**适用**: 判「某面有没有 search/agent 这类名字」的场合

**规则**: tools.<name>() 走本面 registry;裸 search()/ctx.agent() 是桥函数;判存在性必须点名调用形。

## 20. `face/edit_owner_judgement_not_filetype`

**status=`active` · endorsed_by=`t29`**

**适用**: 新增/修改子 agent 面的一切派单

**规则**: 归属判据是内容含不含判定,不是文件类型;机械转抄可 exec,命中职责/工具集/提示词取舍一律 self。

## 21. `backup/not_in_scan_tree`

**status=`active` · endorsed_by=`t29`**

**适用**: 往 agent/ 发现树里放任何非源文件时

**规则**: 备份不进编译面、不进发现面、不进 git;发现树只认后缀扫,bak 会被当源文件解析(实锤:schedules/patrol.md.bak-* 炸 reload)。

## 22. `probe/search_surface_false_negative`

**status=`active` · endorsed_by=`t29`**

**适用**: 任何拿「搜索/列表返回空」当不存在的场合

**规则**: 搜索面/列表面为空 ≠ 不存在;否定结论只能由「真调用 + 阴性对照」出。

## 23. `blind-trust/tool/exit0_and_name_collision`

**status=`active` · endorsed_by=`t29`**

**适用**: 一切「退出码 / 命令名 / 进程匹配」类判据

**规则**: exit 0 不等于成功,空输出不等于不存在。①退出码必须与输出内容/副作用双验;②进程态用 ps -Ao 与端口 LISTEN 交叉,不用 pgrep -f 单源定活死;③进任何环境自带门前先确认跑的是真命令。假绿比失败毒。

**由来**: 2026-12-09 双实例:①仓根 npx tsc 解析到 npm 同名空壳包,输出 not the tsc command 且 exit 0;②pgrep -f 'eve dev' 回空但进程在跑

## 24. `cred/rotation_needs_consumer_list`

**status=`draft`**

**规则**: 凭据轮换 = 连带清单式动作,三步缺一不可:①改真源 ②同批写回金库 ③枚举所有消费方 + 逐端 reload + 逐端验证(路径面二分探针 + 首次成功时间戳)。任一端未验则整个轮换命令 exit 非零。判例在账不等于机制到位——要把判例写成脚本。

**由来**: 2026-12-09 P0:OO root 口令轮换只改服务端+服务端 .env,未 reload 消费方 ⇒ llm_telemetry 断写 9h04m、overcast 每 5s 丢批(2086 条)

**注**: 待 owner 落为正式条目;已进卡 0002 的 H6

## 25. `review/arch-card-0002-v2-rule-gap`

**status=`active` · observed_at=2026-12-09T09:13:11+08:00**

**适用**: 一切『机读硬判 + 哨兵值 + 只增不改』联立的 bi-temporal schema 设计;一切在方案卡里声明 exit 型硬闸的判据

**规则**: 机读硬判必须与哨兵值/旧件纪律联立自检:①若 valid_to 用 9999 哨兵表永久(必填)+ 旧件一字不改 + 『新件 valid_from ≥ 旧件 valid_to』三条件同时成立,则替代一条仍有效的旧件在字面上必然被判区间重叠拒写 ⇒ 必须显式给 supersede 时旧件 valid_to 收口条款;②凡声明必须被硬拦的判据,必须同时点名 exit 落点,落点缺席即按软闸记账。

**状态主体**: `review/arch-card-0002-v2`

## 26. `review/arch-card-0002-v3-p1-closure`

**status=`active` · observed_at=2026-12-09**

**适用**: 一切『机读硬判 + 哨兵值 + 旧件纪律』联立的 bi-temporal 设计;一切声明 exit 型硬闸的判据;一切用 max/min 聚合计时缝宽的度量

**规则**: ①三者联立时唯一可执行形态 = 收口作为同批元数据更新 + 硬判用『收口后旧件 valid_to』(相等即满足 ≥)+ 不交收口即拒写;并须用『去掉收口条款即必然死锁』的反演做负控,证修复 load-bearing。②声明 exit 型硬闸须四件套齐:枚举条数落位 + 机读步骤 + 常数来源(含未映射⇒最严回退)+ 出口。③失败模式表里的 F 条若只在旁边修订块声称已指到第 N 条而表内未改,按未指到记。④量缝宽取 max(observed_at) 报的是最窄缝,须取 min 或 min/max 同表。

**状态主体**: `review/arch-card-0002-v3`

## 27. `platform/hcdoc_key_order`

**status=`active` · endorsed_by=`t29` · observed_at=2026-12-09T11:40+08:00**

**适用**: 一切『顺序有语义』的 hc_doc 文档设计(作废块/附录/版本对照);一切用「发前断言」保护文档结构的写法

**规则**: **hc_doc 存储后按键名排序**(ASCII 先于 CJK,同族逐码点)⇒ **插入顺序不生效,不能靠写入时机表达顺序语义**。① 顺序有语义的段落用**键名自述**(如 `附_`/`附_已作废_` 前缀,CJK 大码点自然落末)或显式 `order:` 字段,不靠插入顺序;② **位置类属性不属于「发前可断言」范围**——发前断言查的是内存对象顺序,对服务端重排无感,会给假通过感;位置只能**写后回读**验;③ 写后回读必查:目标段是否在预期位置 + 关键字段在位。

**落地形**: ① **写 null 删值但保留并推进版本号** ⇒ 删条目后,仍持有旧版本的面再写入必被 conflict 挡下 —— 这是**防静默重建的保护**,不要为了把它写进去而去绕过(正确做法:重读拿新 version 再改);② doc 面 **API-only、无 CLI 动词**是常态,不是绕道 —— 工具面 hc_doc_set / hc_doc_get 只是我们的封装,经 connect JSON-RPC 是同一件事,别把『只能走 API』读成流程外。

**由来**: 2026-12-09 arch-card-0002 v4:为把作废块移到末尾,按插入顺序写,回读发现它仍排最前(order_index 0)

**状态主体**: `platform/hcdoc`

## 28. `cred/rotation_window_401_is_healthy`

**status=`active` · endorsed_by=`t29` · family=`cred` · observed_at=2026-12-09T11:35+08:00**

**适用**: 一切凭据轮换的窗口期判读;一切制定轮换消费方清单与重启计划的场合

**规则**: ① **轮换窗口内,持旧凭据的在跑进程被 401 拒是系统健康的表征,不是故障** —— 它证明凭据校验在工作;真正可怕的是默默放行。此类 401 不得记事故;② **消费方清单必须包含「自己这一侧的在跑进程」**:eve 自身进程 env 是所有面读遥测的凭据来源,漏它 = 轮换把观测面自己弄瞎(给医生换手时蒙上他眼睛);轮换后须给出「持旧凭据的在跑进程清单 + 重启计划」;③ 顺序铁律:改真源 → **写回金库** → 消费方 reload/重启。**先重启后写金库 = 重启后从金库渲染出来的还是旧值**,白重启一轮。

**由来**: 2026-12-09 轮换进行中:根的 otel_query 对 cc_telemetry / eve_telemetry 双双 401,而服务端与接收端健康

**状态主体**: `cred/oo-root-password`

## 29. `hc_exec_readonly/probe_path_before_stat`

**status=`active` · observed_at=2026-12-09T12:05+08:00**

**适用**: 派单把测试/源码相对路径写进单子、要求 review 面只读核验「该文件存在且内容如此」的一切场合

**规则**: 派单里的相对路径**不可直接 stat**:先定「这份路径相对谁」(仓根 vs app/,package.json 的 test 脚本是最好锚:`agent/**/*.test.ts` ⇒ 测试在 `agent/` 下,不在 `lib/`),并对照本面 cwd 口径(见 channel/cwd_two_baselines)。踩空一次后**不要换前缀再赌一次**:改用同目录全集枚举(如 `stat agent/lib/*.test.ts` + grep 取文件名)一次定位,再据真身复跑。判据:「一次 not_found」只驳倒「该路径存在」,不驳倒「该文件不存在」。

**由来**: 2026-12-09 review 终验第 5 项:派单写 `lib/faces15-mount.test.ts`,真身 `agent/lib/faces15-mount.test.ts`;`stat lib/faces15-mount.test.ts` 与 `stat lib` 连续两次 not_found,构成 2 次 action_result_failed

**状态主体**: `review/hc_exec_readonly`

## 30. `hc_exec_readonly/targeted_test_form_unavailable`

**status=`active` · observed_at=2026-12-09T12:05+08:00**

**适用**: 派单要求「只跑某一个测试文件 / 别跑全量」的一切只读验证面;一切把多模式 grep 接进受限执行白名单的场合

**规则**: 先读 `package.json` 的 test 脚本再定命令形:`node --test '<**/*.test.ts>'` 形下 `npm test -- <名字>` **不按名字过滤**(参数只能追加路径,通配仍在)→ 想要「定向单文件」实际跑全量;判据是**总数是否变化**(两次同数 = 没收窄,别把计数稳定读成定向成功)。受限白名单面(不含 `node`)因此**做不到真定向**,只能在回执里点名这一点,要真定向须根改派执行面(纯读形)或用可执行的定向形。另:**管道给 grep 时禁 `-E "a|b"` 交替**,`|` 会被白名单按段切开、报「首个非白名单词」;多模式一律 `grep -e X -e Y`。

**由来**: 2026-12-09 review 终验第 5 项:①`npm test -- faces15-mount` 与 `npm test -- agent/lib/faces15-mount.test.ts` 两次总数恒为 54,证明参数不按名字收窄、路径本在通配内被去重;②`node --test <file>` 被 review_exec_rejected(node 不在白名单);③`grep -E "装载面|职责负控"` 被拒,报 `职责负控` 不在白名单 —— 白名单按 `|` 切段连引号内也切

**状态主体**: `review/hc_exec_readonly`

## 31. `probe/enumeration_by_missing_key`

**status=`active` · endorsed_by=`t29` · observed_at=2026-12-09**

**适用**: 一切『要向某面要可用清单/枚举』的探针设计;一切用故意错误的 key 触发的负控

**规则**: 要枚举清单(流名/工具名/路径候选)时的核准手法 = 打一条**必不存在**的 key,读错误文案里服务端回吐的可用清单;猜名与『列表为空即不存在』都是错的。① 该报错是**期望结果**不是故障:判据 = 文案含『可用流清单』『No tool named』这类枚举吐回;② 探针两形不可混:正控锚点必存在、枚举探针必须不存在;③ 遥测探针必须让 streamType 与流真实类型对齐,否则 20002『stream not found』会把『类型不匹配』误读成『流丢了』;④ 工具失败签名计数会混入这种有意负控,自省时先问一句『这是不是我自己打的枚举探针』,再判服务端拒绝。

**由来**: 2026-12-09 终验项2:otel_query 4 次失败签名全部来自枚举探针(两 org 各一条 logs 假流名 + traces 假流名 + metrics 假流名),零真实故障;工具失败签名把有意负控计进了自省面

## 32. `tool/review_whitelist_and_targeting_conflict`

**status=`active` · endorsed_by=`t29` · observed_at=2026-12-09**

**适用**: 一切给 review 面(受限执行白名单)写的验证单;一切『只跑某个测试文件』的委派设计

**规则**: 给 review 写验证单前先确认工具层能表达该意图:①本仓 `npm test -- <关键字>` **不按名过滤**(脚本 `node --test 'agent/**/*.test.ts'`,参数只能追加路径)⇒ 等效全量跑、时长不可控;②`node --test <file>` 被白名单拒(node 不在白名单)⇒ review 做不了『定向单文件 + 不跑全量』;③结论:单子只能二选一 —— (a) 明写『跑全量,可接受』,或 (b) 由执行面跑好贴原文、review 只读产出;④**禁止**同时要求『定向单文件 + 不跑全量 + 2 分钟』——三者在工具层互斥,注定有一条被违反且回执必须自曝。

**由来**: 2026-12-09 终验项5 补第二数据面:传 `npm test -- faces15-mount` 实跑全量 54 例(不按名过滤);`node --test agent/lib/faces15-mount.test.ts` 被 review_exec_rejected 拒(node 不在���名单)

## 33. `budget/wall_clock_vs_active_dual_axis`

**status=`active` · endorsed_by=`t29` · observed_at=2026-12-09**

**适用**: 一切『子 agent 超预算/该不该拆单』的判读;一切拿任务耗时当负荷证据的场合

**规则**: 子 agent 负荷判读必须分**墙钟**与**活跃**两轴,缺一条就系统性高估:①墙钟 = 首段 start 到末段 end,含续单间隙(派单方发指令、等回执、agent 空闲);②活跃 = 各段 (end−start) 求和,只有它才代表该面真在干活;③『超 15min 兜底 ⇒ 应拆』的判据要用活跃轴 + 互不依赖面数(≥3 面才拆),不能拿含间隙的墙钟;④取数面分工:墙钟取 span 的 `invoke_agent`/`execute_tool` 分段(按 `agent_run_id` 聚合),总时长**不得**取 budget 账本的 `elapsedMs`(那是越档时刻);⑤续单本身若是根在催/在拆,那段时间要单列,它说明的是**派单设计问题**不是子 agent 能力问题。⑥ 读数前先分辨轴:账本 `events` 里父侧行 `taskId` 形如 `review-xxxxxx`/`architect-xxxxxx`(墙钟累计),子侧自停面行 `taskId` 是 `call_01_...`(单 `turn.started→turn.settled` 的单段活跃,`lib/hooks/subagent-budget-self.ts:310-312`),事件形**无 axis 字段**,读错轴会把单段活跃当累计或反之。 ⑦ 段级阈值落地口径(t29 2026-12-09 裁):段=一次 `invoke_agent`(唤醒),`agent_run_id` 是错误粒度;段级 watch≈160s / escalate≈450s;任务级不承载 2x/3x,只作墙钟看门狗+父子比+并发度信号位。理由见 arch-card-0004 / decision-0029。

**由来**: 2026-12-09 exec 轮换单复盘:账本 elapsedMs 语义是『到越档时刻』(lib/subagent-budget.ts:116)结构上不给总时长;span 面实测该单链 00:44Z→01:10:47Z = 墙钟 26min,各段活跃合计约 12.8min,最长单段 5.45min,续单间隙约 13min

## 34. `platform/ledger_id_is_not_doc_name`

**status=`active` · endorsed_by=`t29` · observed_at=2026-12-09**

**适用**: 一切按 id 去 hc_doc 取『判例条目/卡/台账项』的场合

**规则**: **case-ledger 的条目 id ≠ hc_doc 文档名**。① 条目 id 形如 `cred/rotation_needs_consumer_list`(带 `/`、可超 32 字符),而 hc_doc 文档名只认 `[a-z0-9-_.]` 且 ≤32 字符 ⇒ 拿条目 id 直取 hc_doc 必回 `invalid_params`/`bad name`;② 正确读法是先 `hc_doc_get name="case-ledger"` 拉整账,再在 `cases[]` 里按 `id` 找;③ 同理,卡(arch-card-*)与台账是**文档**,判例是**文档里的条目**,两者命名空间不同;④ 看到 `bad name` 先怀疑命名空间混用,不要判成"文档不存在"。

**由来**: 2026-12-09 双实例:architect 取 hc_doc_get("cred/rotation_needs_consumer_list") 回 invalid_params/bad name;record 按同名去定位 schema 亦不可达 —— 二者都是把 case-ledger 里的条目 id 当成了 hc 文档名

## 35. `ledger/bounded_table_silent_eviction`

**status=`active` · endorsed_by=`t29` · observed_at=2026-12-09**

**适用**: 一切『有界保留 + 只追加』的账本/事件表设计;一切拿历史事件当长期度量基线的场合;一切以有界事件表为分母的率值/分位/复发率度量

**规则**: 有界事件表**会静默丢真数据**,且丢的时候不报错、不留痕:①任何『我只删了 N 条』的自证必须配**算术对账**(写前条数 − 删数 + 并发新增 = 写后条数),否则无法区分『我删的』与『表自己挤的』;②清理类动作前**先记录表上限与挤出方向**(保新还是保旧),并在回执里显式声明『本次可能附带挤出 K 条』,别让挤出混进删除计数;③**依赖级结论**:凡以有界事件表为数据源的度量(复发率 / 过关门率 / 误报基线 / 分位),其分母本身在被静默截断 ⇒ **归档面是这些度量的前置依赖,不是 nice-to-have**;缺归档面的率值一律按不可信记,不得充当基线;④看到『条数对不上』先怀疑表上限,再怀疑人。

**落地形**: **热窗 + 归档双层**:hook 写表的同时 **append 一条到无界 jsonl(archive 面)**;表保留 20 条只作热窗(读快、看近况),archive 作全量(度量、回溯、对账用);archive 由 librarian 定期归档治理(不删原文件,只做索引与分层)。判据:任一时刻的度量分母必须能指到 archive 里的具体行数,指不到就不许出率值。

**由来**: 2026-12-09 subagent-budget 清污时实测:该文档 events 上限 20(lib/subagent-budget.ts:118 BUDGET_RECENT_LIMIT,appendBudgetEvents 走 slice(0,limit) 保新挤旧),一次真实写入就把 exec-cnp7pq 的 query@01:56:40Z 一条真事件静默挤掉,而删除方按断言只删了 3 条污染样本 ⇒ 若无算术对账,极容易被误判成『清理方多删』。t29 2026-12-09 层级判断:本条影响面不止『清理对账』——20 条上限保新挤旧影响**所有以该表为据的度量**(observer 巡检算复发率、judge 算过关门率),故按『度量分母被静默截断』这一更高层级记账,并把归档面定为前置依赖。

## 36. `code/comment_is_behavioral_promise`

**status=`active` · endorsed_by=`t29` · observed_at=2026-12-09**

**适用**: 一切『函数/模块注释声称某种行为、实现却没做到』的场合;一切要给『行为变更 vs 修 bug』定性的场合

**规则**: 注释与实现不一致时,**以注释为准去改代码**,不要反过来删注释迁就实现:①注释是**意图的行为化承诺**,代码只是恰好没做到;把注释改小通常是给 bug 补合法性;②定性口径:此时的动作不是『行为变更』而是『修 bug』——这决定要不要走变更审批级、要不要通知下游,错了会把修 bug 抬成变更或把变更降级成修 bug;③但前提是注释本身仍表达**当前意图**:若产品意图已变,正确动作是**先改注释(并写明意图变更的依据与时间)再改代码**,两步都不许省;④落地要求:改这类 bug 必须补一条『注释所承诺场景』的用例(本例=『带 recipient 的库删光数据键 ⇒ 文件真删』),否则下一轮仍会漂回去;⑤反向纪律:代码行为看起来更安全时也不许默认它是对的——本例保留空壳文件看着无害,实则是异常态残留。

**由来**: 2026-12-09 deleteVaultEntries 空树判定实为 Object.keys(kept).length===0,而 loadVaultTree 会带出 recipient leaf ⇒ 带 recipient 的常规库删光数据键时**不删库文件**,留一份只剩 recipient 的空壳;函数注释原话却是『剩空树(只剩 recipient)时直接移除金库文件』。修复=改 dataKeyCount(kept)===0

## 37. `verify/empty_glob_silent_pass`

**status=`draft` · observed_at=2026-12-09**

**适用**: 一切『接线在但目标目录/文件不存在』的配置态;一切拿 typecheck/lint 全绿当『该能力已接线可跑』的证据

**规则**: 空 glob / 指向不存在路径的 include 会**静默通过**:编译面看到一个空集合,于是报绿。① 因此『typecheck 零错』不能当『某能力已接线可跑』的证据——它与『目录不存在』完全同形;② 判接线必须走**行为面**:该入口能真跑一次并给出可读结果(例:`eve eval` 在无 evals 时退 2 且文案点名 evals/,这才是接线证据);③ 反向:若 import 走别名(`#evals/*`)指向不存在目录,则**会立刻解���失败**——同一个『接线在目录不在』态,在 import 侧是 fail-loud、在 include 侧是 fail-silent,别用一个面的表现推另一个面;④ 清理纪律:『留接线不接能力』不许长存(最长一个决策周期),要么补实现要么删净三行并验 tsc 绿。

**由来**: 2026-12-09 evals 接入取证:package.json 的 #evals/* 与 eval 脚本、tsconfig 的 evals/**/*.ts 三处接线都在,但 evals/ 目录从未存在(初始提交 d6eb5ac 的树里就没有),而 tsconfig 的 include 空 glob 静默通过 => typecheck 绿是『空集绿』,不构成接线证据

## 38. `blind-trust/exit_code_collision`

**status=`draft` · observed_at=2026-12-09**

**适用**: 一切『退出码当硬闸』的设计;一切把工具子命令的 exit code 直接写进 CI 判据的场合

**规则**: 退出码是**有限集合**,不同失败语义必然撞码:① 只要一个入口把『没配置』『配置坏』『跑了但失败』都映射到少数几个非 0 值,『非 0 即拦』就不可判——必须**加文案断言**(匹配特征串)或结构化输出分类,才允许进 CI;② 判据写成三分类(not_configured / config_broken / failed)并各自给可匹配的特征串,缺类别的一律按最严(失败)记;③ 反向纪律:文档里的码值语义**不等于实测**——本例三条命令实测退码,只有『未配置』那支验过,另两支仍是文档来源,不得写成已验;④ 同理适用于一切 exit 0/1/2 型工具(cargo/tsc/npm),别假设码值跨版本稳定。

**由来**: 2026-12-09 eve eval 空跑实测:无 evals/ 时退 2、文案 No evals found;而 eve 文档里 2 的语义是『配置错』,1 是『评测失败』 => 『未配置』与『配置坏』撞同一码,只看非 0 无法区分

## 39. `platform/escape_shape_must_be_repaired`

**status=`draft` · observed_at=2026-12-09**

**适用**: 一切『落盘/写库时遇到解析或编码崩溃、临时改用替代字形绕过』的场合;一切把临时逃生形留在产物里的场合

**规则**: 逃生形只能活到『把正经形修回来』为止:① 落盘遇崩时用替代字形/降级编码**是允许的**(先活下来),但必须**当场在产物里标注**这是逃生形(否则下一位会把它当正文引用);② **必须在同一决策周期内回修**,判据=产物里可 grep 出该替代字形的计数归零、且真字面至少命中一次;③ 回修走原写入通道与乐观锁(base_revision/version),**不要**另生成一份『修正版』并存——两份同源正文必然分叉;④ 记录保真度是锚的价值前提:卡里的锚要能被下一个人逐字 grep 复核,占位字形会让复核直接失效;⑤ 反向纪律:不许以『反正语义读得通』为由长期保留逃生形——那正是本判例要防的。

**由来**: 2026-12-09 arch-card-0005 / decision-0030 落盘时遇到一次解析崩溃(ReferenceError),为避免再崩把 glob 字面换成了汉字占位(星 号代替星号)后写入成功;architect 主动自曝,root 批一次按 base_revision 整篇重写只换回真字面

## 40. `repo/git_index_is_shared_state`

**status=`active` · endorsed_by=`t29` · observed_at=2026-12-09**

**适用**: 同仓多 agent 并行提交/并行写 git 的编排;一切『共享可变状态 + 超集写入』的场景(事件表、索引、缓存、单例文件)

**规则**: git index 是**共享可变状态**,不是每进程一份:`git add` 是『往共享暂存区写』,不是『给我这几个文件打私有标记』。① 同仓提交必须**串行**、且由**单一 owner** 执行;② 派单里写『只 add 自己白名单内路径』**不足以**防串组(本轮实证);③ 验收形必须是**提交后** `git show --stat` 与白名单逐条对拍——**提交前** `--cached --stat` 干净是**假证据**(本轮实证:两次取数之间只跑了只读命令,commit 时已脏);④ 发现串组**停手不 reset**:掀掉别人的在飞索引比串组更糟,等编排方统一重整;⑤ **根治形** = `git commit -m <msg> -- <显式路径>`(pathspec 提交,不经共享索引);⑥ 编排层把它落成 DAG 约束:**同仓的 git 写节点之间必须有互斥边**,有 commit 的两单不许真并行。

**落地形**:  ⑦ **untracked 文件的正确提交形**(2026-12-09 实证):`git commit -- <path>` **不能**纳入未跟踪文件 ⇒ 需先 `git add -- <逐条精确路径>`(**禁 `.` / `-A`**),且**每笔提交前用 `git diff --cached --name-only` 核暂存集恰为所属文件**;有并发写者时按此形双方可安全并行(本轮 builder 与 surgeon 同仓并发,两笔提交互不夹带,靠的就是逐条 add + cached 名单核对)。

**由来**: 2026-12-09 同仓两面并行提交实测:一面 git add 了 5 个 ccoe_cli 路径、另一面 git add 了 3 个 app 路径,写进同一个 .git/index => 一方的裸 git commit 把另一方的 3 个文件一起收走(提交 c133a51 信息是 ccoe_cli 的、内容含 app/);提交前 git diff --cached --stat 干净,提交后 git show --stat 才发现串组;两方文件内容均逐字节正确,只是归属混了

## 41. `load/three_face_loading_classes`

**status=`active` · endorsed_by=`t29` · observed_at=2026-12-09**

**适用**: 一切判定『某改动是否已装载/生效』的场合;一切拿编译产物 mtime 或已编译清单推断根 prompt 是否生效的场合

**规则**: 装载面分三类,判生效必须**先归类再验**,三类三种验法:①**根 instructions = 逐轮热载**:源文件改完下一轮即生效、不需重启,验法 = 在下一轮读根自身上下文能否读到新字串(改写后的第一轮即可验),**不得**用编译产物 mtime 推断;②**根工具清单 = 启动期定型**:registry 启动时装配,改工具集必须重启,验法 = 重启后真调用一次(见 probe/existence_double_witness);③**子面 = 按需 spawn 读最新代码**:改名/工具面对派单层即时生效,验法 = 派一单旧名,看是否回 Agent target not available / 旧工具名消失。④`app/.output/.eve/compile/compiled-agent-manifest.json` 属**第四类:编译产物缓存陈迹**,不是根 prompt 的来源,拿它判根 prompt 生效 = 判错面。⑤反向纪律:说『改了没生效』之前先自问『我验的是哪一类面』——今日多次疑云(含 C7 翻转复验 exit 126)皆因三面混用被放大。⑥第①支为**单轮实证**(进程起后数分钟内写入的源文件改动,已出现在下一轮根 prompt),建议下圈用『改一枚可辨识标记』再验一次坐实。

**由来**: 2026-12-09 第二圈装载终验:根进程 10:43 起,而本轮根身份行已含 10:48 才写入 app/agent/instructions.md 的四职责表字串(『secrets rotate / schedules 巡检 / CodeAct / secrets sync』)⇒ 根 instructions 逐轮热载;同批 surgeon 查 app/.output/.eve/compile/compiled-agent-manifest.json(12-08 22:06)仍含旧文案,据此判『未生效』——两条装载路径被混为一谈

**修正(amendment_20261209,2026-12-09,append-only)**: 发现 = ②『根工具清单 = 启动期定型』只对 **工具注册表 / agent 定义面** 成立;**连接面(context-gateway 的 MCP 工具清单 + tools.allow)在本会话内即可热刷新**。实证:提交 dc13500 把根面 allow 收窄为两枚 brainmd 写工具后,同一会话内 catalog 即更新;随后真调用 context-gateway__brainmd_write_note 成功落盘(路径 herdr-ccoe/reference/_root-write-probe-20261209.md),阴性对照 context-gateway__brainmd_search_notes 回 "Connection context-gateway has no tool named brainmd_search_notes",**全程未重启**。 ; 落地形 = 判『改工具面要不要重启』先问是 **注册表面还是连接面**:①注册表(agent 定义 / 工具装配)按启动期定型处理;②连接面(MCP 工具清单 / allowlist)改完可在同会话生效,验法 = **一正一负两名真调用**(正:目标写工具真落盘;负:allowlist 外一名回『has no tool named』,连发现面都取不到)。两类都不许用编译产物 mtime 判(第四类陈迹)。 ; 备注 = 单实例实证(1 次)。若下圈出现『连接改了必须重启才生效』的反例,按同一正负控两证法复议,不回退本条。

## 42. `codeact/doc_edit_via_program`

**status=`active` · endorsed_by=`t29` · observed_at=2026-12-09**

**适用**: 一切对大体量、多条目、结构复杂的 hc doc 或结构化账本做批量/单条改写的场合;一切『手工重打一遍全文』有静默丢字风险的改写

**规则**: CodeAct 的正用面:改写以『程序搬运算』而非『人搬运算』。① 取数-改-写-回读必须在一个程序里串完(get → mutate → set(version=读到的 version) → get 回读比对),中间不许人眼转抄;② 写之前设幂等守卫(目标 case id 是否已存在 / 目标字段是否已含新串),重放不得重复追加或二次改写;③ 乐观锁用读到的 version,不用固定值、不用 0(0 只用于新建);④ 回读必须断言三件:目标字段已改、既有条目数与其他条目的锚(如首两条 id)未变、版本号推进 1;⑤ 程序内不 return 原始大对象(整篇 doc 可达数十 KB),只 return 计数/首尾样本/布尔;⑥ 反向纪律:此形不替代判定 —— 改什么由人/owner 定,程序只负责不丢字、不错行;⑦ 程序中途被中断时已完成调用不回滚,重放靠幂等守卫兜底,不要靠『应该没写进去』的假设。

**由来**: 2026-12-09 第二圈收口:case-ledger(约 22KB、41 条判例)需仅追加 1 条、rsi-system-definition 需逐字替换一段。若手工把全文重抄再 hc_doc_set,任何一处漏字都会静默改写已 ratified 的判例/定义 ⇒ 改用 workflow 程序内 get→改内存对象→set(带 version 乐观锁)→回读比对 的形,零手工转抄完成两次改写;回读验证 cases 40→41、既有首两条 id 未变、目标字段 patched=true

## 43. `codeact/sandbox_no_node_globals_and_literal_quotes`

**status=`draft` · observed_at=2026-12-09**

**适用**: 一切在 workflow/CodeAct 程序里做取证或改写的场合;一切在程序内拼含中文与引号的长字符串的场合

**规则**: 程序沙箱不是 Node:①**禁** Buffer / TextEncoder / require / process / fetch / setTimeout / 模块 import —— 字节长度自算(codePointAt 分档:小于 0x80 记 1、小于 0x800 记 2、小于 0x10000 记 3、否则 4)或只报 chars;②**中文与长文案里的引号一律用「」或转义**:ASCII 双引号写进双引号字符串会直接打断解析,报错指向的往往是**中文词**而不是引号,极易误判成别处语法错;③**写长程序前先跑一次最小可解析形态**(先 return 一个常量),确认语法再填内容;④读报错指向的 token:若报错词是中文标识符,九成是上一处引号未闭合,别顺着报错词去找 bug。

**由来**: 2026-12-09 两处独立踩坑:①librarian 删探针单连撞两次 —— Buffer is not defined 与 TextEncoder is not defined,因沙箱只有基础 ECMAScript;②root 同日两次程序解析失败(报错形 expecting 分号 与 Unexpected identifier),原因是把中文句子里的 ASCII 双引号直接写进双引号字符串。两次都已修,但暴露同一类前提错误:把 Node/宿主环境当程序内可用。

## 44. `brainmd/trash_not_readable_and_evidence_before_mutation`

**status=`draft` · observed_at=2026-12-09**

**适用**: 一切先删/先改再补取证的操作设计;一切拿回收站当留档面的场合;一切单脚本里同时做取证与变更的场合

**规则**: ①**留档一律在变更前完成**:.brain 是保留前缀、回收站内容不可读(只能整篇 restore),所以删后补读这条路不存在;②**取证与变更必须分两次程序**:先 return 证据,再动手 —— 单脚本尾部抛错会连带丢掉已成功的调用证据;③回收站不是留档面,是恢复面:restore 循环会留下多笔同名快照,清理需 owner 批;④判目录是否还在只认 list_notes.folders 与 notes 全路径,**不认** list_trash 里平铺的 isDir 占位条目(那是回收站设计产物,不是目录被搬走)。

**由来**: 2026-12-09 删根面写权探针笔记:librarian 想删后从回收站补读留档,发现 read_note 对 .brain 路径直接拒(INVALID_NAME: name must not start with dot, reserved for control dirs)⇒ 回收站内容不可读;为拿首行与体积只能走 restore→read→delete 循环,回收站因此留下 3 笔同名快照。同日另撞一次:取证与变更写在同一脚本,尾部抛错把已成功调用的证据一起丢了。

## 45. `tooladopt/retirement_gate_is_redline`

**status=`draft` · endorsed_by=`t29` · family=`工具采用纪律` · observed_at=2026-12-09**

**适用**: 一切引入第三方工具 / 服务 / 依赖的决策;一切『弃养 / 退役风险』的判读;一切『要不要引入下一个 Infisical』的场景

**规则**: **退役闸门 = 机读红线(三项):①≥6 个月无功能提交**(功能 commit ≠ CI/docs/chore 提交,取最后一个功能性 commit 的日期);**②单作者占比 ≥95%**(commit 作者名全量枚举;近似口径:squash-merge 后作者≈推送人);**③关键 issue 零回应 ≥30 天**(关键 = 命中我们核心用法的那条,不是任意 issue)。**三项全中 ⇒ 判『不投产』** —— 该工具不进生产链;但**不判『不用』**:实验、取证、借鉴、局部试跑仍可,只要标注为实验面且可回退。②措辞纪律:**判『不投产』与判『不合格』是两件事**,前者只封生产链,不封评估价值。③许可面独立判:MIT/Apache 时『上游休眠』≠『锁死』,可 fork 自维护,但**接手成本要单列**(那本身就是一笔预算),不能拿『反正能 fork』当通过理由。④红旗发现即上报,不等评估做完。

**由来**: 2026-12-09 TigerFS 评估:三线研究实测 —— 最后功能 commit 与最后一版发布同日(2026-06-02)、近 90 天 commit = 1(纯 CI)、单作者 572/584 = 97.9%、open issue 3 条全零回应且其中 #74 正好命中我们的核心用法(agent 文件写)。owner 当场把这三项升为红线,并救下一次投产。

## 46. `librarian/trash_report_must_retest`

**status=`draft` · observed_at=2026-12-09**

**适用**: 一切要报『回收站/垃圾箱里有 N 笔』的场合;一切用历史工具返回拼装当前状态的场合

**规则**: ①报 N 笔必须先**现测** list_trash 并逐条列全路径,不得用历史返回拼装;②trash 的三个语义要分清:**restore 会移出条目**(不是复制)、**每次 delete 生成新时间戳目录**(三路径≠三并存)、**没有清空原语**时结论只能写『不可执行』不能写『已清』;③brainmd 面 .brain 对所有 delete 双拒(INVALID_NAME / refuse delete root/brain)⇒ 清 trash 属工具面缺口,要么派执行面按宿主机路径删、要么入 backlog,别在本面反复试;④同族:凡把『历史返回』当『当前状态』,一律先复测(与屏面 stale_buffer 同族)。

**由来**: 2026-12-09 删根面写权探针:librarian 把三次 delete 返回的 trashed 路径(030457/030552/030607)当成并存三份上报,实际 restore 会把条目移出 trash ⇒ 前两笔已不存在,真实只剩 1 笔,导致下一单『清三笔』的前提不成立。

## 47. `librarian/tool_return_shape_guard`

**status=`draft` · observed_at=2026-12-09**

**适用**: 一切在程序内对工具返回值做链式处理的场合;一切把『这次返回是数组』当契约的场合

**规则**: ①**工具返回形态不可假设**:先 Array.isArray / typeof 守卫,并保留原始返回的浅副本,再做变换;②**结果不得在脚本尾部做链式变换** —— 尾部抛错会连带丢掉前面已成功的取证(与 brainmd/evidence_before_mutation 同一纪律的扩展:不只是『取证与变更分离』,还有『取证与展示分离』);③报告型脚本的正确形:先算出「已确定的证据对象」并单独 return,再做二次加工;④同类信号:报错是 `not a function` / `cannot read property of undefined` 且指向链式调用链末端时,先怀疑返回值形态,不要顺着业务逻辑找。

**由来**: 2026-12-09 librarian 建路由笔记:在 return 处写 (s||[]).map(...) 把 search_notes 的返回直接当数组,该次返回不是数组 ⇒ TypeError: not a function,且异常把已完成的 6 次读取结果一并吞掉,只能重跑。

## 48. `verify/four_tuple_before_fault_claim`

**status=`active` · endorsed_by=`t29` · observed_at=2026-12-09**

**适用**: 一切凭据 / 认证 / 连通面出现『要口令 / 不要口令』『401 / 200』分歧的场合;一切两面观测互相否证的场合;一切要判『是故障还是预期』的场合

**规则**: **误推与真故障的分界 = 有没有一条『四元限定』的复现命令**。①任何认证面结论必须先限定四元:**哪台机 · 哪个命名空间(容器内/宿主) · 哪个地址(loopback/容器 IP/publish 口/socket) · 哪个角色**;②四元不同的两条观测**不得互相否证** —— 它们各证各的连法,要判的是『按连法分面』而非『谁错了』;③发现分歧先做限定四元的分面实测,**再**谈修配置;④写在回执里也必须带四元,否则下一个人无法复现,只能继续猜;⑤同族:『同一凭据在不同路径面不等价』(legacy `_json` 200 / OTLP 401)——凭据与认证类结论一律按路径/连法分面记账。

**由来**: 2026-12-09 tigerfs-pg 口令面:steward 报『不带口令连 → fe_sendauth,认证真在生效』,keysmith 报『127.0.0.1 无口令可连』,两面对撞。限定四元后实测:容器内 loopback TCP 与 unix socket 都走 pg_hba 的 trust 行(无口令成功),宿主经 docker publish 进容器时源地址被 NAT 成 bridge 网关 ⇒ 落到末行 scram(无口令 fe_sendauth、错口令 password authentication failed)。两条都真,根因是连法不同。

## 49. `edge/catchall_by_port_role_not_by_host`

**status=`draft` · observed_at=2026-12-09**

**适用**: 一切给反代补『兜底块 / catch-all』的场合;一切要在多台机之间复制同一份反代修复的场合

**规则**: **兜底块的判据是『该端口在这台机上扮演什么角色』,不是机器名、也不是另一台机的写法**。①先判端口角色:服务内容(? 需兜底)还是协议跳转/重定向(⛔ 不许兜底,会把跳转打死);②no-route 默认态**随端口与 TLS 面而变**——同一台机 :80 与 :443 的默认响应可以不同,别用一个结论套两个端口;③跨机复制修复前先做**同形判定**:两台同族暴露面 ≠ 两台同形修复;④落完必须验「反向对照」:正常站的状态码不变(本单 307/200/403/404 全 SAME),证明不是一刀切;⑤建议基线:把 SNI×Host 矩阵+期望码表化做日巡,别靠人工翻配置。

**由来**: 2026-12-09 两台 fleet-proxy 的兜底:lan-linux 的 :80 直服务各站 ⇒ 补 ':80 { handle { respond 404 } }' 是对的;lan-linux2 的 :80 只是 Caddy auto_https 的『全 Host 308 → https』跳转面、内容全在 :443 ⇒ 照抄 :80 兜底会把跳转打死(改既有行为、无收益有风险),正确形是 ':443 { handle { respond 404 } }'。另外两机的 no-route 默认态也不同::80 面是 200 空体 / :443 面是 200 空体但要先有合法 SNI 才进得来。

## 50. `network/exposure_claim_needs_structure_and_negative_control`

**status=`draft` · observed_at=2026-12-09**

**适用**: 一切判『某服务是公网可达 / 仅内网可达』的场合;一切用内网发起的 curl 当公网暴露面证据的场合;一切拿配置注释当监听面事实的场合

**规则**: **暴露面结论必须由结构事实 + 负对照承担,不能由单次 curl 承担**。①配置注释不是事实:注释写 tailnet-only 时,要同时验 bind 面(adapt 后的 listen)、容器网络模式(host 还是 bridge)、主机 ACL(nft/ufw/firewalld)三处;**任何一处缺约束,注释即失实**;②内网发起的外向探测可能被出口中间层代答 ⇒ **必须打一个必不存在的主机做负对照**,它也『通』则该路证据整条作废;③公网可达性只认结构事实:WAN 地址是否私网、边缘有无 dst-nat/端口映射、权威 DNS 有无 A 记录;④主动探测优先从**第二/第三台机**发起,本机 curl 自己不算;⑤『LAN 可达』与『公网可达』是两件事,要分开判、分开记账(本单结论是『半 A』:LAN 全可达 + 公网不可达)。

**由来**: 2026-12-09 lan-linux2 反代暴露面判定:①注释写『监听仅 tailscale0/回环』,实测 network_mode host + bind 0.0.0.0/:: + 主机 nft 零约束 ⇒ LAN 段任意主机可达(从 lan-linux/lan-pve 第二三台机实测 308 且负对照正确);②从 lan-linux 打公网 IP 得 308 Server: Caddy,但负对照(一个必不存在的公网 IP)同样 308 ⇒ 出口路径有中间层为任意目的地代答,该路证据整条作废;③公网不可达结论最终只由三条结构事实承担(WAN 地址是 RFC1918 10.19.19.14 + RouterOS 零 dst-nat + 权威 DNS 无 A 记录)。

**修正(amendment_20261209_exit_vantage,append-only)**: **追加(owner 2026-12-09 批,append-only)**:负对照必须在**每个出口**上分别做 —— 家宽 / 云 / tailnet 是三个不同观测点,一个点的『通』不能推广。实证:从家宽用 /dev/tcp 打一个**不存在**的公网 IP(`43.161.248.155:22`)竟 6ms『连上』,比真目标(9ms)还快 ⇒ 家宽出口有中间层代答,该出口的一切『通』结论作废;改从**两个独立云侧 vantage**(tc-hk / oob-server 公网出口)重探,真目标 timeout、未放行口 timeout、**不存在 IP 回 refused** ⇒ 两形可分,判据才成立。判据三件:①每个出口各自做负对照 ②『refused 与 timeout』要能区分(前者=对端边缘 RST,后者=存在主机静默 DROP) ③同一结论至少两个出口一致才算。

## 51. `verify/verified_label_needs_object_in_same_sentence`

**status=`draft` · observed_at=2026-12-09**

**适用**: 一切引用研究/证据包的 verified 标签下结论的场合;一切把一个已证实的事实当成用途批准的场合;一切跨面对接时转述他人结论的场合

**规则**: **verified 只回答『这个事实被证实了』,不回答『它能不能用』**。①转述必须把**被验证的客体写进同一句**:正确形 = 『verified 的是「无锁 + last-write-wins」这一机制现状』;禁止简写为『H2 verified』『并发已验证』;②反向同理:『假设被 refuted』也要点名**哪个假设**(『TigerFS 可作热写落点』),不能写成『H2 refuted』(会让人以为机制被否证);③跨面对接时,**标签与客体分离即视为信息丢失**,接收方有权要求重述;④判用途是另一个动作,必须另行给判据(本单:热写落点三项前提逐项实测为无);⑤同族:`verify/empty_glob_silent_pass`(空集绿≠能力证据)、`probe/search_surface_false_negative`(查不到≠不存在)——都是『某个信号被当成更强结论』的族。

**由来**: 2026-12-09 TigerFS 研究包把 H2 标为『verified 但需改期待』,而其内容全是负面锚(无 advisory lock / 无内容级乐观检查 / 同文件并发写=last-write-wins / CAS 仅 rename)。root 在给 owner 的汇报里简写成『H2 refuted』,architect 在卡里又遇到反向误读风险(有人会把『H2 verified』读成『并发安全已验证』)。同一标签在两个方向上都被读错一次。

## 52. `fs/storage_middleware_three_probes`

**status=`draft` · observed_at=2026-12-09**

**适用**: 一切引入文件系统 / 存储中间件(FUSE、NFS、对象存储网关、版本化 FS、目录即队列类产品)的验收;一切被宣传为 POSIX 兼容的挂载面

**规则**: **能写能读不等于可用:存储/文件系统类中间件验收必须过三探针,缺一不可**。①**权限位探针**:建文件后立刻 chmod/fchmod(各 3 遍)—— 失败即说明依赖权限位的工具链(install -m / cp -p / git / 部分 agent 写文件工具)会踩 ENOENT;②**原子替换探针**:写 tmp → rename/替换 → 回读内容与 tmp 清理(这是绝大多数工具的真实写入形);③**空文件生命周期探针**:**建零字节文件 → 至少跨两个元数据刷新周期(60s 起)→ stat/ls/cat 复查**,并配『有内容文件』对照组;空文件消失 = **静默丢数据**,对『先占位后填内容』的流程是致命的;④三探针都必须**成组重复 3 次以上**判偶发/必现,并记退出码与 errno 原文;⑤反向纪律:营销语(ACID / POSIX 兼容)不是探针,厂测绿也不是 —— 本单上游自称 early 而集成测试全绿,三探针照样全踩。

**由来**: 2026-12-09 TigerFS 受控实验:①权限位探针 —— open(O_CREAT)→fchmod 一律 ENOENT(3/3,上游 #74 复现),chmod 对已存在文件也 ENOENT;②原子替换探针 —— 写 tmp→rename 成功、内容正确(3/3),但链上的 fchmod 那步挂;③空文件生命周期探针 —— touch 建的空文件 t0 时刻 stat OK,60 到 90 秒后 stat/ls/cat 全 ENOENT 且 readdir 不列出,4 组 12 样本 12/12 一致(非偶发),同窗口内有内容文件不受影响;t0 时这些空文件 mtime 显示 1970-01-01、属主 root。

## 53. `subagent/receipt_must_match_order`

**status=`active` · endorsed_by=`t29` · observed_at=2026-12-09**

**适用**: 一切子 agent 回执与派单内容无关联(拒绝式非答复、答非所问、空转)的场合;一切 DAG 异常节点的处置

**规则**: ①**子 agent 回执与单据无关联时,不得据此判成功也不得据此判失败** —— 它既不是交付物也不是失败证据,属无效回执;②处置第一步永远是**取客观事实**(工作区状态 / 提交树 / 测试面),由**执行面只读**取,不由原面自证;③第二步才是重派,且必须**重新锚定**:新单首段写清『现状事实』+『你上一次回执与单据无关』+『严格按清单做,不扩面』,不在同一上下文里反复追问(追问会把错误上下文放大);④重派任务要**可判定**:给死文件清单 + 给死验收命令 + 给『停手上报』条件;⑤同族:DAG 异常节点处置三件套 —— 取事实 / 重新锚定 / 单面收口;与 `readscreen/stale_buffer_vs_current_fault`(屏面不是现态)同族:回执也不是现态。

**由来**: 2026-12-09 surgeon 面在『键名单 + gen-glossary』单上返回一条与单据完全无关的拒绝式答复(内容为『我尝试给 docs 菜单加生产 API 端点…我将拒绝』),而改动其实已全部写入工作区。root 未据此判失败也未重派同一上下文,而是先派 executor 只读取客观事实(7 文件:3 改 + 4 新;暂存区空;最近 8 提交无一条属本批)⇒ 再派『重新锚定单』(把事实写在单首、禁扩面、给死清单)⇒ 一次收口成功。

## 54. `platform/error_anchor_needs_lib_and_version`

**status=`draft` · observed_at=2026-12-09**

**适用**: 一切转述『报错行号 / 错误名』的场合;一切跨库、跨版本核对同一失败现象的场合

**规则**: **报错锚必须带三件:库名 + 版本 + 行号**。①同一失败在不同解析器/版本下行号与错误名都可能不同(本例差 2 行、名字完全不同)⇒ 只报『line 248 报错』等于没给锚;②跨人核对时先对齐三件,对不上就当场复现一次再谈;③适用面大于 YAML:exit code 语义、编译器报错、测试框架断言消息,凡转述『第 N 行 / 某某错误』都欠这个三件;④与 `verify/four_tuple_before_fault_claim` 同族:观测结论必须带观测条件限定,否则两条观测不可比。

**由来**: 2026-12-09 services.yaml 严格解析失败:registrar 报 yaml@2.9.1 的 Nested mappings are not allowed in compact mappings @line 248;builder 实测 yaml@eemeli 在同一失败面上报 @line 250。同一文件、同一失败,行号差 2、错误名不同(后者是 libyaml/PyYAML 系的 BLOCK_AS_IMPLICIT_KEY)。两人若直接对行号,会互相当成假情报。

## 55. `config/two_source_conflict_means_half_finished`

**status=`draft` · endorsed_by=`t29` · observed_at=2026-12-09**

**适用**: 一切多机/多处配置副本互相矛盾时的判读;一切判『这是两套设计还是同一改造没做完』的场合

**规则**: **两处配置互相矛盾时,先判『同一改造半途』,不要先判『两套设计』**。①判据优先级:看同批改造的时间戳/提交信息/头注释沿革是否指向同一次动作;看两侧是否本应同形(同角色:两台反代、两套 compose);看差的那一侧是缺能力(模块/插件/凭据不存在)还是换了做法(显式不同形)——前者=半途,后者=设计;②定性影响动作:半途 ⇒ 补齐(按已落那侧为样板);两套设计 ⇒ 需要设计裁决;**定错方向会把「补缺口」做成「改设计」**;③落结论时必须把矛盾的两份原文贴出来当证据,只报现象不贴原文等于没判;④同族:`path/two_sources_of_truth`(先定真源)、`repo/git_index_is_shared_state`(共享面不一致先当漂移)。

**由来**: 2026-12-09 lan-linux 缺 :443 的判定:同目录两份 fleet-proxy 配置头注释自相矛盾 —— lan-linux2 写『2026-12-08 改造:内网 http 明文 → LE 真签(ACME DNS-01 通配符)』,lan-linux 仍写『内网 http 明文(Tailnet 已加密)』;实测 lan-linux 的 tls app 都不存在、镜像无 dns.providers 模块。结论:同一场改造只落了一半,不是两套设计。

## 56. `platform/hcdoc_write_only_own_product`

**status=`draft` · endorsed_by=`t29` · observed_at=2026-12-09**

**适用**: 一切给多个面挂『写共享面』工具的场合;一切共享可写面(doc/账本/登记表/事件表)的权限收窄设计;一切判『越界写』的场合

**规则**: **共享可写面的权限收窄 = 「谁能写」按「谁的法定产物」切,不按「谁离得近」切**。①每个面只应持有**自己法定产物**的写权(根=交接/运行时态;architect=arch-card-*;其它面=产出落 brainmd 或回根);②**写权收窄会带来摩擦,摩擦是有意的**:面若要额外留痕,必须先把产出归类(我是什么类)再决定落哪 —— 这正是第一性原理想要的判定动作;③收窄要配**工具级 + 纪律级双轨**:工具级(从 tools 清单移除)挡默认越界,纪律级(越界写按归属记账 + 判例)挡有意越界;**只有工具级 = 换个面代写就绕过**;④反向纪律:不要把『收窄』做成『根代笔』—— 编排者一旦承担全文搬运,既丢字又违背分工;⑤同族:`face/edit_owner_judgement_not_filetype`(归属判据是内容含不含判定)、`repo/git_index_is_shared_state`(共享可变状态必须单写者)。

**由来**: 2026-12-09 owner 点检 hc doc 使用面:根与多面都挂 hc_doc_set,写权分散 = 归属纪律无法执行。收窄时 owner 初案为『只根挂』,root 指出漏洞:arch-card-* 是 architect 的法定产物面,收掉它 ⇒ 根退化为文本搬运工 + 大卡片代笔丢字风险(正是 codeact/doc_edit_via_program 要防的)。最终定为『写权两面(根 + architect),其余面只读』。

## 57. `probe/numbers_need_literal_sweep_not_search`

**status=`draft` · observed_at=2026-12-09**

**适用**: 一切按『数字串』排查的场合:端口号 / IPC 号 / 版本号 / 时戳片段 / 错误码;一切拿全文或语义搜索当『有没有引用』判据的场合

**规则**: **数字串排查禁用搜索面做结论,必须逐篇字面扫 + 变体排除**。①搜索面(全文/语义)对纯数字命中差、且**不给上下文分类**⇒ 判『有没有引用』必须逐篇读;②必须同时排除变体:全角数字、千分位、邻接更长数字(18002 / 80021)、时戳片段;③**命中后必须分类**:现行指引(要改)/ 历史叙述(保留+括注)/ 纯巧合(不动) —— 三类的处置完全不同,不分就是改错;④跨面盲区要声明:本面读不到的仓(私有 repo / 另一台机)不能计入『已清零』;⑤同族:`probe/search_surface_false_negative`(搜索为空≠不存在)、`readscreen/stale_buffer`(存物不是现态)。

**由来**: 2026-12-09 撤销端口 8002 的文档面排查:全文检索 search_notes 对 8002 只回 2 命中(score=1),而逐篇字面读 167 篇后定性为『2 处全是历史叙述、现行指引 0 处』;搜索面既漏上下文也无法区分『现行指引 vs 历史叙述』。同一轮 t7g 在另一侧也踩了同族假阳性:runlog 里的时戳数字片段 8002xxxxx 被当成端口引用。

## 58. `cred/two_shapes_same_key_name`

**status=`draft` · family=`cred` · observed_at=2026-12-09**

**适用**: 一切凭据谱系下并存多种『形态』(裸值 / 整头形 / Basic 编码形)的场合;一切按长度或名字判『是不是同一个东西』的场合

**规则**: **同一键名/谱系下的『形态』必须分层解,不能当同一个值**:①先解形:是否带 ENVNAME= 前缀、引号、`Basic ` 前缀、分隔符是 `=` 还是 `:`;②再解凭据本体:长度 + 与金库同名键的哈希对拍(不打印值);③**按路径面分别验**——ingest 200 不可推 MCP 200(同族 `inject/otlp_vs_json_auth`);④错码要分两类归因:**方案不支持**(如 Bearer→`Not Supported`)≠**该面不接受此凭据**(`Unauthorized Access`),前者换值无用、必须换方案;⑤整头形最易在轮换后滞留旧口令,且因『看着像完整 header』而躲过长度巡检 ⇒ 轮换清单必须覆盖整头形消费端。

**由来**: 2026-12-09 openobserve 凭据面排查:同一谱系下并存 37 位裸 org passcode 与 113 位整行形(OTEL_EXPORTER_OTLP_HEADERS="Authorization=Basic <b64>",其中 pass 段是 24 位旧 root 口令)。行为验证明:org passcode 打 MCP/API 面任何形态都 401(Bearer → Not Supported,Basic → Unauthorized Access),MCP 面只认 root Basic(200,含真 JSON-RPC initialize);而 passcode 在它自己的 ingest 面 200。长度差(24 vs 40)是漂移的第一信号。

## 59. `cred/401_source_can_be_client_side`

**status=`draft` · observed_at=2026-12-09**

**适用**: 一切把 401 归因到服务端的场合;一切面对 AUTH_HEADER_REJECTED / Unauthorized 类错串的排查

**规则**: **错误串的出处先用日志对拍定位,再谈归因**。①拿到错误串先问:**它出现在服务端日志里吗?** —— 不在 ⇒ 客户端侧产生,查客户端守卫/配置/传输层,不要改服务端;②服务端的错串集合要建立基线(本例 openobserve: `Unauthorized Access` / `Not Supported`),不在集合里的串一律先判客户端;③归因写进回执时必须带**出处**(服务端日志命中数 / 客户端二进制或配置命中),否则下一个人会去修错的一侧;④同族:`authz/status_code_blind`(别按状态码猜)、`verify/four_tuple_before_fault_claim`(带观测条件)。

**由来**: 2026-12-09 openobserve-mcp 多端 401:客户端报 `AUTH_HEADER_REJECTED` + `Bearer realm=openobserve`,而 openobserve 容器近 24h 日志里该串命中 0 次,服务端对认证失败只回 `Unauthorized Access` / `Not Supported` ⇒ 该串是**客户端侧守卫**在发请求前拒收 Authorization 头,服务端从未见到请求。整条排查因此从『服务端拒了什么』转为『客户端为什么不发』。

## 60. `ledger/version_label_and_entity_set_two_witness`

**status=`draft` · observed_at=2026-12-09**

**适用**: 一切『归位/迁移/镜像是否零 diff』的验收;一切拿版本沿革或变更记录当完成证据的场合

**规则**: **『沿革/版记』与『实体集合』必须双证,缺一不得宣布零 diff**。①版记(version_note/变更日志)对得上,只证明**说法自洽**——它可能错标、可能漏记;②实体集合(逐条 ID/名单,两侧各导出)对得上,才证明**东西齐**;③验收动作:先比对**双向差集**(仅 A 有 / 仅 B 有)+ **顺序逐位**,再回头看版记是否解释得了差值;④**无客体不落结论**:没有对侧导出,就写『增量闭合成立 + 双侧待客体』,不写『零 diff』(与 `verify/verified_label_needs_object_in_same_sentence` 同族);⑤发现版记错标时:**沿革原文不回改**(时间性原则),澄清另记台账一行。

**由来**: 2026-12-09 判例账 v43 复核:沿革里有一行标着 v39 但实际写入结果是 v40(程序侧标签错位),沿革文字照样『自洽』;同轮若程序渲染漏一条,沿革同样对得上。librarian 因此拒绝在无 hc 侧实体集合时宣布零 diff(#16),拿到 59 个 ID 客体后才落 #17 定案。

## 61. `cred/ttl_needs_distribution_path_first`

**status=`active` · endorsed_by=`t29` · family=`cred` · observed_at=2026-12-09**

**适用**: 一切给凭据设过期(TTL)的场合;一切在分发链/续期路径未铺完时谈安全的场合

**规则**: **过期机制的前提是续期路径已铺通;���������径未通时上 TTL = 制造断供窗口,不是安全收益**。①先划信任域:tailnet 内且 owner 全控 ⇒ 不设 TTL(靠数量守卫 + 换即销 + 可控吊销);外域 ⇒ TTL + 到期【前】滚动重发 + 到期前告警;②上 TTL 前必须答:续期由谁触发、失败谁告警、断供窗口多长(答不出就别上);③TTL 不解决堆积(堆积靠数量守卫与清理脚本),两者别混 —— 内域无 TTL 时,数量守卫是唯一控制,必须加固(发前查 + ≤3 + fail-loud);④删凭据/删 role 的收尾要配『删不动了怎么办』(退化为隔离:黑洞 CIDR + policy deny)。

**由来**: 2026-12-09 卡 0007 的 TTL 讨论:架构者按 #8598 提出 secret_id_ttl=90d + 换即销;owner 精化为按信任域分域 —— LAN 五机(tailnet 内且 owner 全控)不设 TTL,对外分发面才设。理由:TTL 解决的是凭据失控后的自愈窗口,内网全控环境下只制造续期摩擦与断供风险(当天 openobserve token 断流 + 四机 CLI 断供是活教材)。

## 62. `cred/regenerate_over_archaeology`

**status=`active` · endorsed_by=`t29` · family=`cred` · observed_at=2026-12-09**

**适用**: 一切发现多副本明文凭据且真源不明的场合;一切在『考古哪份是真的』与『重生一份』之间的选择

**规则**: **多副本明文密钥且真源不明时,regenerate 优于考古**。①先判凭据等级:dev/可随时重建 ⇒ regenerate;生产/有外部消费方 ⇒ 必须先考古(否则重生会打断别人);②regenerate 要连带三件:新值入金库、旧副本清除(不是留着)、消费方逐端换;③『两份不同』本身就是危险信号(说明有一份是无人认领的野值),考古成功也可能只证明哪份能用,证明不了哪份被人拿走过;④反向纪律:生产凭据不许用这条 —— 生产凭据的考古是必要的(要判泄漏范围)。

**由来**: 2026-12-09 s5_rs/.dev-key.txt:两机两份内容不一致(489B/10 行 vs 112B/2 行,令牌集合不同),判不出哪份是真 dev key。owner 裁定:两份都作废、统一 regenerate —— 它是 dev key 不是生产凭据,轮换成本近零;与其考古不如重生一份进金库并删两份明文。

## 63. `platform/review_verdict_written_by_root`

**status=`active` · endorsed_by=`t29` · observed_at=2026-12-09**

**适用**: 一切 review 面出 verdict 的场合;一切写权收窄后某面要交付文书但无写权的场合

**规则**: **写权收窄后,无写权面的文书交付 = 根代写 + 双签**。①双签两件必须都在:『根转写(日期/任务)』与『review 原文出处(回执标识/结论句原文)』;②代写只搬 verdict 与证据指针,**不得改写判定结论**;③接收方必须能追溯到 review 原始回执(否则代写等于二次判定);④这是**正式形**,不得表述为临时变通 —— 否则下一个面遇到同样情况会各自发明绕过法;⑤同族:`platform/hcdoc_write_only_own_product`(写权按法定产物切)、`codeact/doc_edit_via_program`(搬运不等于判定)。

**由来**: 2026-12-09 写权收窄(根 + architect 才持 hc_doc_set)后,review 面完成两卡独立验收却无法把 verdict 写进 review-<taskId>。owner 裁定:由根代写,双签(根转写 review 原文出处),并作为 review 面的正式交付形而非临时变通。

## 64. `config/two_copies_must_diverge`

**status=`active` · endorsed_by=`t29` · observed_at=2026-12-09**

**适用**: 一切手工维护的模板/配置副本(两份 compose、两份 grant、两台反代、两个 profile)的场合;一切判『两份一样所以都对』的场合

**规则**: **手抄/复制的配置副本必然分叉,且分叉方向通常朝更弱的一侧**。①凡有两份以上同源配置,就当已分叉处理:定期 diff,并把差异**逐条定性**(有意差异 / 漏同步 / 分叉缺陷);②『两份一样』不能当正确性证据 —— 只能证明它们同时停在同一版本;③正解永远在真源层统一(模板化 + 生成),不在副本层对齐;④安全相关字段(加密覆盖范围、凭据、ACL)的分叉优先处理:本例『一份加密 env.*、一份不加密』属于**永不进仓**的级别;⑤同族:`ledger/bounded_table_silent_eviction`(常数/副本漂移)、`repo/backup_commit_pollution`(手抄产物进仓)。

**由来**: 2026-12-09 grant 模板查证:rdg-mcp/grant-openobserve.yaml 的 encrypted_regex 没覆盖 env.* ⇒ env.OTEL_EXPORTER_OTLP_HEADERS 明文落盘;而 vuln-db-server 的同名模板把 env.OTEL_* 也加密了。同一套模板的两份副本口径已经分叉,且分叉方向是『一份漏加密』。

## 65. `network/dns_hot_reload_window`

**status=`active` · endorsed_by=`t29` · observed_at=2026-12-09**

**适用**: 一切 headscale extra_records / 任何『声称热加载』的配置面;一切删改记录后的验收

**规则**: **『热加载』不等于零延迟,删改记录类验收必须等窗口 + 换机复测**。①断言窗口:删改后 ≥15s 再 dig;②排除客户端缓存必须**换第二台机**查同一名字(同机重复查不能排除缓存);③判定形:同刻一台回旧值、另一台已空答 ⇒ 是服务端重读时机,不是缓存也不是失败;④反向纪律:**首读旧值时不要立刻报『没生效』**(那是假失败),也不要反复写(可能造成多次重载);⑤同族:`readscreen/stale_buffer_vs_current_fault`(屏面不是现态)、`network/exposure_claim_needs_structure_and_negative_control`(观测要带条件)。

**由来**: 2026-12-09 回收 chdb.ts.d3fend.cn:写入后立刻 dig 仍回旧值 100.64.0.4;builder 未直接判『未生效』,而是换机复测(lan-linux2 已空答 ⇒ 排除客户端缓存)+ 延时三连,约 40s 后得 NXDOMAIN ⇒ 定性为服务端重读有 ~10-15s 窗口。此前 tigerfs 那次恰好落在窗口外,才显得瞬时生效。

## 66. `verify/failure_needs_zero_side_effect_proof`

**status=`active` · endorsed_by=`t29` · observed_at=2026-12-09**

**适用**: 一切『预期会失败』的负控验收;一切 abort/fail-loud 路径;一切『报错了所以没写』的推理

**规则**: **失败路径的零副作用必须单独验,不能靠『失败了所以没写』推理**。①负控三件齐:①期望的失败信号(错误码/文案点名)②**目标物状态未变**(mtime/size/hash 至少两件)③**内容未被部分改写**(哨兵原值仍在);②只有①没有②③ = 只证明『它喊了』,没证明『它没动』;③写操作的失败常在中间态(先 truncate 后报错),所以要看目标物而不是看返回码;④同族:`blind-trust/tool/exit0_and_name_collision`(exit 0 不等于成功)、`codeact/doc_edit_via_program`(半途中断不回滚)、本条是它的对偶:**fail 不等于无副作用**。

**由来**: 2026-12-09 env render --write 高危修的负控:临时 profile 缺 product_path、target 指向哨兵 ⇒ 期望 fail-loud。surgeon 的验法不只看退出码,而是同时验『目标文件 mtime/size 未变 + 哨兵原内容仍在』—— 因为『报错了』与『报错前已经写坏了一半』在只看 exit code 时长得一样。

---

## 版本沿革(自 hc doc 迁移,原文保留)

v14:新增 probe/enumeration_by_missing_key(draft,待 t29 背书升 active)+ tool/review_whitelist_and_targeting_conflict(active);既有 30 条未动;v15:probe/enumeration_by_missing_key 经 t29 背书升 active;v16:新增 budget/wall_clock_vs_active_dual_axis(active,endorsed_by t29) + platform/ledger_id_is_not_doc_name(draft,待 t29 背书);既有 32 条未动;v17:platform/ledger_id_is_not_doc_name 经 t29 背书升 active(endorsed_by t29);既有 34 条内容未动 v18:ledger_id 升 active · v19:双轴判例补 ⑦(段=一次 invoke_agent,段级 watch≈160s/escalate≈450s,任务级不承载 2x/3x) v20:新增 ledger/bounded_table_silent_eviction(draft,待 t29 背书升 active);共 35 条 v20.1:ledger/bounded_table_silent_eviction 同批按 t29 要求升层改写(③改依赖级 + 新增 how_to_apply 热窗/归档双层 + applies_to 扩率值分母 + origin 补 t29 层级判断);status 仍 draft;其余 34 条未动 v22:ledger/bounded_table_silent_eviction 经 t29 背书升 active(endorsed_by t29);新增 code/comment_is_behavioral_promise(draft,待 t29 背书);既有 35 条内容未动;共 36 条 v23:code/comment_is_behavioral_promise 经 t29 背书升 active(endorsed_by t29);既有 35 条内容未动;共 36 条 v24:新增 verify/empty_glob_silent_pass(draft) + blind-trust/exit_code_collision(draft);两条均 status=draft 待 t29 背书;既有 36 条内容未动;共 38 条;v25(review 只追加,响应本 turn 派单):新增 platform/escape_shape_must_be_repaired(draft,待 t29 背书);既有 38 条内容未动;共 39 条 v27(root,响应 t29 2026-12-09 裁定):新增 load/three_face_loading_classes(active,endorsed_by t29)—— 装载面三类分野(根 instructions 逐轮热载 / 根工具清单启动期定型 / 子面按需 spawn)+ 编译产物陈迹不得当装载判据;既有 40 条一字未动;共 41 条。 v28(root,响应 t29 2026-12-09 裁定):① platform/hcdoc_key_order 补 how_to_apply 两条(null 删值保版本=防静默重建 / doc 面 API-only 无 CLI 是常态);② 新增 codeact/doc_edit_via_program(active,endorsed_by t29);既有条目内容未动;共 42 条。 v29(root):给 load/three_face_loading_classes 追加 amendment_20261209(连接面可热刷新,正负控双证;既有 rule 正文未动);共 42 条。 v30(root,响应 t29 2026-12-09 裁定):新增 codeact/sandbox_no_node_globals_and_literal_quotes + brainmd/trash_not_readable_and_evidence_before_mutation + tooladopt/retirement_gate_is_redline(3 条,均 draft 待 t29 背书;retirement_gate 按 t29 当场表态直接标 endorsed_by t29);既有 42 条未动;共 45 条。 v31(root,响应 librarian 复核回执):新增 librarian/trash_report_must_retest(draft);既有 45 条未动;共 46 条。 v32(root,响应 librarian 回执):新增 librarian/tool_return_shape_guard(draft);既有 46 条未动;共 47 条。 v33(root,响应 keysmith 定案):新增 verify/four_tuple_before_fault_claim(active,endorsed_by t29 —— owner 当场背书);既有 47 条未动;共 48 条。 v34(root,响应 builder 回执):新增 edge/catchall_by_port_role_not_by_host(draft);既有 48 条未动;共 49 条。 v35(root,响应 gatekeeper 回执):新增 network/exposure_claim_needs_structure_and_negative_control(draft);既有 49 条未动;共 50 条。 v36(root,响应 architect addendum):新增 verify/verified_label_needs_object_in_same_sentence(draft);既有 50 条未动;共 51 条。 v37(root,响应 steward 撤单回执):新增 fs/storage_middleware_three_probes(draft);既有 51 条未动;共 52 条。 v38(root,响应 t29 2026-12-09 裁决):新增 subagent/receipt_must_match_order(active,endorsed_by t29) + repo/git_index_is_shared_state 追加 how_to_apply ⑦(untracked 无法 pathspec commit,正形=逐条 add + cached 名单核对);共 53 条。 v39(root,响应 t29 2026-12-09 裁):新增 platform/error_anchor_needs_lib_and_version + config/two_source_conflict_means_half_finished(均 draft);既有 53 条未动;共 55 条。 v41(root,响应 t29 2026-12-09 裁):新增 platform/hcdoc_write_only_own_product(draft);既有 55 条未动;共 56 条。 v42(root,响应 librarian 8002 排查回执):新增 probe/numbers_need_literal_sweep_not_search(draft);既有 56 条未动;共 57 条。 v43(root,响应 keysmith 凭据排查):新增 cred/two_shapes_same_key_name + cred/401_source_can_be_client_side(draft);既有 57 条未动;共 59 条。 v44(root,响应 librarian 方法论建议):新增 ledger/version_label_and_entity_set_two_witness(draft);既有 59 条未动;共 60 条。 v45(root,响应 owner TTL 分域令 + 背书):新增 cred/ttl_needs_distribution_path_first(active,endorsed_by t29);既有 60 条未动;共 61 条。 v47(root,响应 t29 2026-12-09 裁):新增 cred/regenerate_over_archaeology + platform/review_verdict_written_by_root(均 active,背书 t29);既有 62 条未动;共 63 条。 v48(root,响应 t29 2026-12-09 批):新增 config/two_copies_must_diverge + network/dns_hot_reload_window(均 active,背书 t29);既有 63 条未动;共 65 条。 v49(root,响应 t29 2026-12-09 批):新增 verify/failure_needs_zero_side_effect_proof(active,背书 t29);既有 65 条未动;共 66 条(至 v51 为 99 条)。 v50(root,响应 t29 批):给 network/exposure_claim_needs_structure_and_negative_control 追加 amendment(负对照须逐出口做,家宽出口代答实证);既有 66 条正文未动;共 66 条(至 v51 为 99 条)。 v51(root,响应 owner 2026-12-09 裁):append 判例 95(补录)/97/98/99 + 勘误段(圈报 1 的 pitfalls 窗口读数更正),frontmatter cases 66→99、source_version 49→50(#96 本批前已在账,非本批新增);既有条目正文未动;共 99 条。

## 账本备注(自 hc doc 迁移,原文保留)

每条含 applies_to 语义(J4)。 v9 加 blind-trust/tool/exit0_and_name_collision + cred/rotation_needs_consumer_list(draft)。 v10/v11 = review 写账首跑与第二跑(只追加)。 v12(root):新增 platform/hcdoc_key_order + cred/rotation_window_401_is_healthy;此刻共 28 条。 v13(review 只追加,响应本 turn 2 次 hc_exec_readonly/action_result_failed):新增 hc_exec_readonly/probe_path_before_stat + hc_exec_readonly/targeted_test_form_unavailable;此刻共 30 条。 v14(root):新增 probe/enumeration_by_missing_key(draft) + tool/review_whitelist_and_targeting_conflict;此刻共 32 条。 v15:probe/enumeration_by_missing_key 经 t29 背书升 active(此刻仍共 32 条,其余未动)。 v16:新增 budget/wall_clock_vs_active_dual_axis(active) + platform/ledger_id_is_not_doc_name(draft);此刻共 34 条 v17:platform/ledger_id_is_not_doc_name 经 t29 背书升 active(此刻仍共 34 条,其余未动)。 v18/v19:platform/ledger_id_is_not_doc_name 升 active;budget/wall_clock_vs_active_dual_axis 追加 ⑦ 段级阈值落地口径;此刻共 34 条 v20:新增 ledger/bounded_table_silent_eviction(draft);共 35 条 v22:ledger/bounded_table_silent_eviction 经 t29 背书升 active;新增 code/comment_is_behavioral_promise(draft);共 36 条 v23:code/comment_is_behavioral_promise 经 t29 背书升 active(endorsed_by t29);其余 35 条一字未动;共 36 条 v24(review 只追加,响应本 turn 派单):新增 verify/empty_glob_silent_pass(draft,待 t29 背书) + blind-trust/exit_code_collision(draft,待 t29 背书);既有 36 条一字未动;共 38 条 v25(review 只追加,响应本 turn 派单):新增 platform/escape_shape_must_be_repaired(draft,待 t29 背书);既有 38 条一字未动;共 39 条 v26(review 只追加,响应本 turn 派单):新增 repo/git_index_is_shared_state(active,endorsed_by t29 —— 经 t29 当场背书直接 active,免 draft 过渡);既有 39 条一字未动;共 40 条 v27(root):新增 load/three_face_loading_classes(active,endorsed_by t29);既有 40 条未动;此刻共 41 条。 v28(root):补 hcdoc_key_order.how_to_apply + 新增 codeact/doc_edit_via_program;共 42 条。 v29:load/three_face_loading_classes 追加连接面热刷新修正(append-only)。 v30:新增三条(沙箱/回收站/退役闸门);共 45 条。 v31:新增回收站错报纪律(draft);共 46 条。 v32:新增工具返回形态守卫(draft);共 47 条。 v33:新增四元限定判故障纪律(active);共 48 条。 v34:新增兜底块按端口角色判定(draft);共 49 条。 v35:新增暴露面判读(结构事实+负对照)(draft);共 50 条。 v36:新增 verified 标签须带客体的纪律(draft);共 51 条。 v37:新增存储中间件三探针验收(draft);共 52 条。 v38:新增回执无关联处置 + git add untracked 正形;共 53 条。 v39:新增报错锚三件 + 双源矛盾先判半途;共 55 条。 v41:新增共享可写面权限收窄纪律(draft);共 56 条。 v42:新增数字串排查须字面扫(draft);共 57 条。 v43:新增凭据形态分层 + 401 出处定位(draft);共 59 条。 v44:新增沿革与实体集合双证(draft);共 60 条。 v45:新增 TTL 须先铺续期路径(active);共 61 条。 v47:新增 regenerate 优于考古 + review verdict 根代写双签(active);共 63 条。 v48:新增模板副本必然分叉 + DNS 热加载窗口(active);共 65 条。 v49:新增失败路径零副作用须单独验(active);共 66 条(至 v51 为 99 条)。 v50:append 暴露面判例『负对照逐出口』。


---

## 67. `platform/migrate_needs_write_path_switch`

**status=`active` · endorsed_by=`t29` · observed_at=2026-12-09**

**适用**: 一切「真源搬家」的场合(知识面从 A 库迁 B 库、账本换落点、配置中心切换);一切宣布「已归位」的验收

**规则**: **搬迁完成 ≠ 归位完成;写入口切换才是定居**。①归位动作必须三件套装:①一次性搬迁(内容)②**写入口切换**(后续写入改道)③**旧位置冻结标记**(frozen_at + 指针),缺②就是双源态 —— 旧位继续被写、新位从搬迁那刻起静止;②验收判据:归位后**再写一条**,看它落在哪 —— 落在旧位即未完成;③旧位冻结要**显式写进文档自身**(字段/正文首行),不能只靠人的记忆或派单纪律;④搬家后第一次写入是最容易被忽略的环节:工具都还在手上,习惯会沿用旧调用;⑤同族:`platform/hcdoc_write_only_own_product`(写权按法定产物切)、`cred/vault_source_is_nominal_without_liveness_check`(真源看活性不看位置)。

**由来**: 2026-12-09 判例账归位 brainmd 后,root 在后续 9 个版本(v39→v49)仍用 `hc_doc_set` 写 hc doc 侧 —— brainmd 那份停在 v43/59,而 hc doc 已到 v49/66。owner 抓到实锤(v47→v48 的活写)。工具面不存在缺口(根同时持 `brainmd_write_note`),是**写入口没切换**,属执行偏离。处置:一次性补同步 v49/66 → brainmd(44148 字符/653 行),hc doc 置 `frozen_at` + 指针,v50 为最后一版。

> 本条的写入路径本身就是证据:它经 `brainmd_append_note` 落进本笔记,而非 hc doc。


---

## 68. `tool/action_shape_did_nothing_looks_like_success`

**status=`active` · endorsed_by=`t29` · observed_at=2026-12-09**

**适用**: 一切「执行了但目标没变,而命令返回成功」的操作;一切 compose/apply/restart/reload 类形

**规则**: **操作形不达意 = 假成功**,与 exit 0 不等于成功同族,但更隐蔽:命令**真的执行了**、**真的返回 0**、**什么都变了除了目标**。①判成功的判据必须是**目标物状态变化**(容器 `Created/Started` 事件、PID/StartedAt/RestartCount 变化、文件 mtime/hash 变化),**不是命令退出码**;②遇到「命令成功但行为没变」时先问:该工具是否有**『仅变化时生效』**的语义(compose 判 config hash 相同即不动;systemd 判 unit 未变则 no-op);③这类工具的**强制形**要记进 runbook(`docker compose up -d --force-recreate`、`systemctl restart` 而非 `reload`);④反向纪律:不要用 `--force` 掩盖「以为变了其实没变」的诊断 —— 先确认**为什么被判无变化**。

**由来**: 2026-12-09 gh-mcp 凭据迁移:compose `environment:` 内联改 `env_file` 后 `docker compose up -d gh-mcp` 回 `Container gh-mcp Running`(未重建) —— 因为 env 解析后 config hash 与旧容器相同。加 `--force-recreate` 才真重建。若只看退出码会误报「已迁移生效」。

## 69. `probe/warn_side_effect_signature_in_advance`

**status=`active` · endorsed_by=`t29` · observed_at=2026-12-09**

**适用**: 一切派「用候选凭据/旧值对外试探」类排查任务的场合;一切会在对端留下失败日志的主动探测

**规则**: **主动探测会在被探端留下『失败签名』,派单时必须预告,否则下次复盘会把它当异常**.①派单写明:预计时间窗 + 预计错误码/文案 + 预计量级;②回执要求:探测方报『我打了什么、打了几个』,被探端保留的日志簇要能**对上时间窗与量级**;③复盘纪律:看到失败日志簇时,先问「这是不是我方排查流量」,再判野客户端;④反向纪律:**不要因为「会有日志噪声」就不做探测** —— 正确的做法是预告 + 对账,不是放弃取证。

**由来**: 2026-12-09 keysmith 核 rustfs 真源时用三对候选凭据现签试探,rustfs 侧在 04:24:59–04:26:45 留下 `no_such_user` 16 次 + `SignatureDoesNotMatch` 2 + `missing x-amz-content-sha256` 10,40s 内不再增长(一次性扫描);steward 同期排查时把它当「野客户端」报上来,经时间窗对账才归因为本次排查流量。


---

## 70. `platform/predeclare_gives_branches_not_leanings`

**status=`active` · endorsed_by=`t29` · observed_at=2026-12-09**

**适用**: 一切在取证完成前给出方向的场合(owner 预表态 / 派单预判 / 方案倾向 / 评审先给意见)

**规则**: **预表态 = 给判据 + 给分岔,不给结论**。形式写死为:「若 A 成立 ⇒ 走 X;若 B 成立 ⇒ 走 Y;**判据是…**」——**不许出现「我倾向 X」**。

**理由**: 倾向一旦说出,后续所有取证都会被它牵引 —— 证言会朝锚的方向变形,取证变成替结论找台阶。**方向是分岔,倾向是锚;锚一抛,取证就失真。**

**操作**: ①预表态必须同时给「判据」与「分支动作」,二者缺一即为倾向;②发现自己在说「我倾向」时,改写成「若 P 则 Q,判据 R」;③取证方有权要求把「倾向」重述为「分支」;④本条不禁止**方向性判断**(那是必要的),只禁止**在判据未落前把方向固化成结论**。

**由来**: 2026-12-09 同日三次受伤 —— ①`tc-bj:22`「5 台云机公网 22 全拒」是基于四台推第五台,实测 tc-bj ACL 是 ACCEPT(虽最终虚放行);②`claude` 面「4 枚缺键」是转述他人清单未核实(实为 6/6 ready);③`gh-mcp` AWS key「零使用痕迹 ⇒ 倾向删」,行为验一打 ListBuckets **200**(是活凭据)。三次都是「倾向先于实证」。owner 自认此账,root 提出改写形,owner 采纳。


---

## 71. `config/static_lists_rot_against_reality`

**status=`active` · endorsed_by=`t29` · observed_at=2026-12-09**

**适用**: 一切按名字/路径写死的静态名单(豁免表、白名单、黑名单、特例表、模板、脚手架、忽略规则);一切实体增删改后的回扫

**规则**: **静态名单是债,实体一变就必须回扫名单面**。①名单的语义是「对当时的世界成立」,不是「对将来的世界成立」;②任何新增/改名/复活实体的动作,同批必须问一句:有没有哪个名单按老名字写了它?③反向:名单条目若指向已不存在的实体,是死债,该清;④典型四形:豁免名单写了还不存在的名字 ⇒ 实体后来活了 ⇒ 豁免反过来把它吞掉(本例);模板改了部署位没改 ⇒ 下次渲染复活;白名单按旧名写 ⇒ 改名后静默失效;忽略规则按旧路径写 ⇒ 新路径不再被忽略;⑤判据:名单类文件改完必须跑一次实体对拍(名单条目 × 现存实体),双向差集都报。

**由来**: 2026-12-09 `probe.js` 的 `EXEMPT_PATTERN` 里写着 `^registry-caddy@` 与 `^quake-mcp@` —— 当年为不存在的条目预留的豁免。今天 `registry-caddy` 被补登为 tc-bj 的关键反代口、`quake-mcp` 补域名重新入役,两条立刻被豁免吞掉:`probe=skip`、`summary=可达[addr=skip, tailnet=skip]` ⇒ 永不探活。与同日「模板改了部署位没改 ⇒ 下次渲染复活」完全同构。

**关联**: 与 `platform/migrate_needs_write_path_switch`(搬了家没切写入口)、`config/two_copies_must_diverge`(两份副本必然分叉)同属「静态产物跟不上动态现实」族。

> 附:今日路径类错误的教训(owner 批,入 how_to_apply)—— **写入口错 = 写到旧位置;路径错 = 写到新(错)位置;共同点都是「我以为我知道它在哪」**。处置:第四圈的模板 + 填空必须**把路径做成填空位**(不从记忆里敲),这是规格要求不是建议。


---

## 72. `cred/no_ad_hoc_print_of_credentials`

**status=`active` · endorsed_by=`t29` · observed_at=2026-12-09**

**适用**: 一切**凭据面的诊断输出**;一切「临时 print 一下看看」的调试写法;一切在凭据路径上写 `print` / `console.log` / `echo` 的场合

**规则**: **凭据面诊断输出必须走白名单投影** —— 只许 `len` / `hash6` / 布尔;**任何把变量名清单直接打进输出的写法都是红线**。

**扩展(owner 定性的最终形态)**:**红线不是「别人不要给我值」,是「我自己不许把值打出来」。** 工具面禁了 `ps -E` / 裸 `env` / `/proc/<pid>/environ`,但**没禁住自己写一行 `print`** —— 前者防外部泄漏,后者防自伤。

**操作**:①凭据诊断一律写成「投影函数」:取对象 → 只输出 `{key, len, hash6, ok}`;②**禁止在凭据路径上出现任何形式的值拼接**(含 f-string、模板串、调试日志、异常消息);③异常路径同样适用(错误消息里带值 = 同样泄漏);④**族清而非单点修**:一处修完要扫全仓同形(白名单外的 print/console.log 在凭据路径上的调用),单点修复不算堵上。

**由来**: 2026-12-09 keysmith 在 rustfs 三把 `app_*` secret 的校验环节写了 `print(f"{u}|{ak}|{sk}")` 诊断输出 ⇒ 三把 secret 明文进入会话日志 ⇒ 判泄漏,三把必须轮换(轮换前不得入金库)。它自曝及时、停手不掩盖,但暴露本身是一次真实事故 —— **工具面的禁令挡不住自己写的代码**。


---

## 73. `probe/official_doc_boundary_is_first_gate`

**status=`active` · endorsed_by=`t29` · observed_at=2026-12-09**

**适用**: 一切外来组件/框架能力的评估;一切「这个方案能不能落地」的判断

**规则**: **先例研究的第一道闸 = 读官方文档的「边界声明」**,比测行为便宜且根本。

①先搜**负面声明**:官方文档里写「never / not supported / does not cross / starts empty / isolated」的段,通常直接判死一个方案,**不需要实测**;②再看**正解存在性**:官方若已有一个专门做这件事的机制(本例 `@eve/board`),自造一份就是重复建设 + 重踩坑;③文档声明与代码实现要**双证**,冲突时取更严一方并记账;④**「方向可」不等于「可采纳」**:方向由需求决定,可采纳由框架边界决定;⑤与 `probe/existence_double_witness` 分工:那条讲「有没有」,本条讲「允许不允许」。

**由来**: 2026-12-09 黑板方案评估:`docs/concepts/state.md:115`「State is never shared with subagents」+ `subagents/index.mdx:137/148/176/194`(子面 inherits nothing / state starts empty)+ `execution-model-and-durability.mdx:136`(Nothing crosses the boundary implicitly)+ 实现侧键 = `sessionId → serializedContext → name` ⇒ **一轮文档+源码就判死**,无需实测;而官方 `@eve/board` 早就是跨 session 共享的正解。


---

## 74. `probe/verdict_must_say_property_or_implementation`

**status=`active` · endorsed_by=`t29` · observed_at=2026-12-09**

**适用**: 一切评估否决/结论;一切拿「某实现的限制」推「某类方案不可行」的场合

**规则**: **评估结论必须标注它依赖的是「性质」还是「某个实现的边界」;后者不能当否决依据。**

①**性质** = 换任何实现都绕不过的约束(例:跨进程共享必须有共同存储;并发写必须有串行化点);**实现边界** = 某个具体实现的限制(例:`defineState` 是 session 级)。②**钉在实现边界上的否决,一换实现就失效** —— 否决前必须自问:我否定的是这类方案,还是这个写法?③回执显式写 `依赖:性质 / 依赖:实现边界(哪个实现)`;④与 `platform/predeclare_gives_branches_not_leanings` **配对**:那条管「结论先于判据」,本条管「否决钉错层」。

**由来**: 2026-12-09 黑板方案评估。第一版(依赖 `defineState`)我引 `state.md:115`「State is never shared with subagents」判硬否决 —— 但那只是 **defineState 这个实现的边界**;owner 换 SQLite 版(进程外持久文件)后**该否决立即失效**,重算后从硬否决降为有条件窄口采纳。**同一方案两版在四问下判出不同结论 ⇒ 公式要每版重算。**


### 75. `cred/vault_absence_is_not_proof_of_no_rotation`
- **现象**: 交接结论写成「三把 `app_*` 未轮换、泄漏值仍在跑,轮换前不得录入金库」;实际 IAM 侧三把已在 04:38:15/:24/:35 逐把重写、新值三把全 11 桶、**旧值两把实测 `SignatureDoesNotMatch`**。误判因:判据只看**金库**(`rustfs_app_*` = 0 枚),把「**没录**」当成「**没换**」。
- **规则**: 判「是否已轮换」的判据只能在**消费侧/IAM 侧**,不能在金库侧 —— 金库缺键只说明录入口断,与活性无关(与 74 号「金库真源无活性检查不得当判据」同一族)。正形三件:①IAM 记录 mtime 逐把 ②新值在消费侧真能取到资源(11 桶)③**旧值实测被拒**(`SignatureDoesNotMatch`)。三件俱全才是「已轮换」。
- **附**: 无旧值副本可做 403 反证时,退一步判据 = **SK h6 前后不同**(值已变)+ IAM 记录 mtime 重写;并显式标注「无反证」这一档弱于双实证。
- **status**: active · 2026-12-09

### 76. `cred/temp_file_is_also_a_value_sink`
- **现象**: 判例 72 只封了「输出面」(禁止把值打 stdout),keysmith 第一版探针把待测 SK 写进 `/tmp/ks-in.$$` 且**未设 umask** ⇒ 可能是 0644 的**瞬时明文落盘**。不是输出面违规,但同族:值落到了**非唯一落值处**。
- **规则**: 凭据面的「值可达面」是**两个**: ①stdout/stderr/日志(判例 72);②**临时文件 / 命令行参数 / 远端命令串**。后两者形与修法:临时文件必须 `umask 077` + `mktemp -d`(700)+ 文件 600 + **用完即删并核无残留**;值走 **stdin** 喂,不进命令行参数(远端 `ps` / 审计面可见)、不拼进远端 shell 命令串(本仓 `core/rs-core.ts:89` 即此形,待改 stdin)。
- **哨兵自测**: 判「投影/掩码生效」必须拿含哨兵串的**假样本**先跑,输出里看不到哨兵才算生效;看到 = 掩码静默失效(与 `mask/sed_silent_fail` 同族,但面更宽)。
- **status**: active · 2026-12-09


### 77. `cred/rotate_then_find_is_self_inflicted_outage`
- **现象(2026-12-09 04:30 UTC,实测)**: 为收口泄漏轮换 rustfs 密钥后,一把 11 位 `AK==SK` 老凭据(IAM 记录被清 ⇒ `InvalidAccessKeyId`)**两个活消费者未被枚举** ⇒ ①`openobserve` 用同一把值把遥测往桶 `oo-telemetry` 里写,自 04:30 起 `PermissionDenied`/`lacked the necessary privileges` **持续写失败**(rustfs 侧当日记 `InvalidAccessKeyId` **63,536 条**);②`opengist-restic` 的 `restic -r s3://…/opengist-backup` 最后成功 03:30:01 UTC,之后 `restic snapshots` → `Stat: Access Denied`。
- **根因**: 换凭据的**动作正确**(泄漏值确实该死),错在**顺序** —— 先换后找消费者。消费者枚举不是轮换的前置检查,而是**轮换的一部分**;没列出来的消费者,在 IAM 记录被清那一刻同时断。
- **规则**: 轮换必须**先枚举后换**,枚举面三处缺一不可:①**配置面**(compose / env / 各服务的 `ZO_*`/`AWS_*`/`RESTIC_*` 类键)②**运行面**(容器 env 与实际调用)③**残迹面**(`.env.bak`、旧 `mcp.env`)。**枚举结果要落成清单**(键名 + 消费者 + 恢复方式),轮换单里带这张表才准动手。
- **止血形(记下来,别每次现想)**: 若 IAM 允许**以指定 AK/SK 重建用户**,则「用原值重建身份」= 消费者零改动、不重启、几十秒恢复(代价:弱凭据续命,须同时定死换掉期限);否则才走「改两处 env + 重建两容器」,并预算断窗。
- **鉴别力证据(本次可取)**: 同端点用**已知好的另一把凭据**能列出 11 桶 ⇒ 失败面与成功面同端点对照,归因锁在「这把凭据失效」而非「端点/仓库坏了」。**单看报错文案不足以定性**,因为三个面会把同一根因说成三种话(`Stat: Access Denied` / `InvalidAccessKeyId` / `PermissionDenied`)。
- **与既有条目的关系**: `cred/rotation_needs_consumer_list` 是本条的**前瞻形**,本条是它的**事故实例**(那条已入账仍复犯 ⇒ 说明「知道要列消费者」不够,要**把清单做成轮换单的必填项**)。
- **status**: active · 2026-12-09


### 78. `codeact/interrupt_is_not_failure`
- **现象**: 用中断(interrupt / 提前收口 / 超时掐断)结束的程序台,若在指标里按「非零退出 / 非成功终态」计进**失败率**,失败率会把**主动干预**算成故障 —— 分母被污染,度量随之失真。
- **规则**: 度量口径必须三分类,**不是二分类**:`success` / `failure`(真实失败) / **`interrupted`**(主动干预,单列)。三者混成两者 = 口径错,错的口径会持续产出「看起来在恶化」的假趋势,并驱动错误动作(去修一个没坏的东西)。
- **识别形**: 同一指标里「失败」集中在**人为操作时刻**(派单掐断、会话收口、超时上限)而非系统异常模式 ⇒ 先查是不是 `interrupted` 被计成 `failure`,再查真因。
- **同族**: 与 #77「轮换清单=按值反查的全部落点」(清单口径错导致误判)、`ledger/bounded_table_silent_eviction`(有界表静默丢导致计数不可信)同一条根:**计数与清单的口径错了,后面所有判断都错**;口径错比数据错更难发现,因为数据本身是对的。
- **status**: active · 2026-12-09


### 79. `platform/surface_retire_must_cut_bypass_writers`
- **现象**: 决定撤某个工具面时,发现真正的高频写者**根本不走工具面** —— 它经**底层客户端(hc-core 的 JSON-RPC doc.set)**直连,绕过 agent 工具挂载。实测:`eve-tasks`(v456)/`subagent-budget`(v1038)/`test-subagent-budget`(v461)三个 doc 的写入方是我方两个 hook(`hooks/eve-tasks.ts:203`、`hooks/subagent-budget.ts:181`),落盘经 `lib/hc-core.ts:387` 的 `hcDocSet`,**与 hc_doc_set 工具挂载无关**。
- **后果(若不查就撤)**: 撤挂载后**工具没了、数据还在长** —— 退役判据「零业务 doc」永远达不到,而面上看起来已经撤干净了。
- **规则**: 退役一个数据面,枚举**三条写路**,缺一即假退役:①**agent 工具面**(挂载);②**直连客户端**(库/hook/脚本经底层 API);③**外部写者**(别的 agent / 别的机器 / 别人的 cron)。判据形:**按「写路」查,不按「工具名」查**。正形是先做一次**停写验证**:在不动任何消费者的前提下,断言目标 doc 在 N 分钟内 version 不增,才准撤面。
- **同族**: 与 #77(轮换清单=按值反查的全部落点)同一条根:动作清单要按真实路径枚举,不能按我熟悉的名字枚举。
- **status**: active · 2026-12-09


### 80. `codeact/quote_mechanical_form_not_vigilance`
- **现象**: 程序内中文文案里嵌 ASCII 双引号导致 JS 解析失败,**本会话第 10 次**;每次的报错都指向文案里的中文词(`Unexpected identifier '<中文>'`),不指向引号本身 ⇒ 事后知识无法防复发,已经记账仍复犯。
- **规则(机械形,不是警觉形)**: 程序内写中文文案,一律用**单引号字符串** `L.push('…')` —— 这样文案里出现 ASCII 双引号无害;同时**文案内引用一律用「」**,不出现 ASCII 单引号。两条同时满足 = 引号面不可能再打断解析。
- **为什么这是机械形**: 前 9 次修法是记得别写,结果照样写;第 10 次改用「换包裹符号让坏字符失效」,防的是**解析器行为**而不是我的注意力。判据:**能靠规则消掉的坑,不要靠记忆消掉**。
- **status**: active · 2026-12-09


### 81. `verify/length_is_not_a_fingerprint`
- **现象**: 同一 version 的同一段正文,**两次读取长度不同**(17,988 → 17,986),而两次读之间**没有任何写入**。原因:存储/读取侧对**不可见字符**(如 `⚠️` 这类带变体选择符的 emoji)做归一化 ⇒ **长度不是稳定指纹**。
- **规则**: 判「内容有没有被改」**只能用 sha256 对同一 version 的两次读**,不能用字符数、不能用行数、不能靠目测 diff。**任何计数/长度类结论必须标读取时刻**,否则两个不同时刻的读数会被当成内容变了。
- **连带的误报形**: 逐行 diff 会把这类归一化报成「多行被改」(实例:v2→v3 报 `[215, 250]` 双索引,实为 250 真改、215 噪声)。处置:**先逐字符比对(`first_diff_at`),再用 sha256 坐实**,并把噪声位置点名交代 —— 能指出噪声在哪比保证没动更可信。
- **同族**: 与 #78(度量三分类)、#77(清单口径)同根:口径不稳,判断必错;这条是**输入侧**不稳(读到的字节本身会变),比口径错更隐蔽。
- **status**: active · 2026-12-09


### 82. `verify/negative_control_must_be_shown_sensitive`
- **现象**: 判「修复生效」时只跑新形 0 命中,不算验过 —— 0 命中可能来自**验法本身不会红**。实测正形:同一采样器,旧形(argv 拼值)675 采样 **hits=99 / total=297**,新形(stdin)660 采样 **hits=0** ⇒ **旧形能红,新形的绿才有意义**。
- **规则**: 任何「修好了」的结论,必须同时给**灵敏度对照** —— 用**同一工具、同一采样法、同一目标**跑一次**未修版本**(或人造坏样本),证明它会红。只有新形绿 = 只证明了「这条路径通」,没证明「那条路径被挡住」。
- **执行形**: ①先跑坏样本(或 git stash 回旧形),拿到 red;②再跑新形,拿 green;③两个数字贴在一起(红多少 / 绿多少),不给单边数字。
- **status**: active · 2026-12-09

### 83. `verify/sampler_is_part_of_the_measured_surface`
- **现象**: 用采样/计数法验泄漏时,**采样器自己会进结果**:①取证脚本的 argv 含被测关键字面(自己命中自己);②第三方进程(`docker exec … ` 里 `$VAR` 引用)被算成命中;③监控/日志进程的自身现场。实测两度把 `total>0` 误读成「新形仍泄漏」,靠**脱敏投影 + 泄漏签名正则 + 灵敏度对照**三重才定案。
- **规则**: 判「有没有泄漏」不能只看命中计数,要看**命中的是谁**。三件必备:①**按签名判**(如 `KEY=[0-9a-f]{32}` 这种值形状正则,而非关键字面);②**逐条看命中方的 argv/来源**,能给出「这是谁、它 argv 里是值还是引用」;③**排除采样器自身**(脚本不自带关键字面,或用脱敏投影后比对)。
- **推论**: 「计数为 0」和「计数不为 0」都**不构成结论**;结论只能来自**读了几条命中、并说清它们各是什么**。
- **status**: active · 2026-12-09


### 84. `verify/rule_must_be_built_by_shape_not_by_value`
- **现象**: 写 seed / 守卫规则时,第一版照**值**造(`printf '%s' 'X_SECRET_KEY=<哨兵>'` 这种字面色)。拿去打我**真实的旧形** `printf '%s' '${envBody}' > file` → `negctl_exit=1`,**不报红**。原因:真实形里值是**变量**,键名根本不在字面上 ⇒ 规则对**最常见的形完全不敏感**,写了等于文档。
- **规则**: 规则的判据要照**形**造,不照**值**造 —— 用**结构特征**(`printf '%s' '${…}'` 紧跟 `> 文件` 或 `| tee`)而不是实例字面。**判据有效性只能用真实坏样本验**:规则写完后拿**生产里那条真形**(不是人造的好看的样本)去打,红不了就重写。
- **配套**: 每条规则必须同时在**修好的代码面**跑一次 0 命中(证明不误报),两边都跑才算完;`applies_to` / `does_not_apply_to` 缺键即 reject、不 skip。
- **与 82 的关系**: 82 说「负控必须证明敏感」,本条补**为什么常不敏感** —— 因为规则照值造。82 管要不要做,84 管怎么做才真能红。
- **status**: active · 2026-12-09

### 85. `tool/hc_exec_does_not_forward_stdin_by_default`
- **事实(实测)**: `hc exec` **默认不转发 stdin**(落 0 字节);必须显式 `-i`(`hc exec -i --on <machine> ...`)。有 `-i` 才拿到 1 行 / `perm=600`。
- **为什么重要**: 值走 stdin 是判例 72/76 的正形;但**通道不支持 stdin 时,「改成 stdin 喂」会静默写 0 字节** —— 落盘成功提示照打,文件是空的。所以「改 stdin」必须同时验**内容长度/行数/形状**,不能只看 `WROTE` 之类成功串。
- **派单形**: 凡要求执行面用 stdin 传值,单子里写死 **`-i`**,并要求回执给「落盘字节数/行数 + 形状命中」,不给成功串。
- **status**: active · 2026-12-09


### 86. `cred/binary_credential_store_needs_field_projection`
- **现象(2026-12-09 自报)**: 验 IAM 时用 `strings` 抽 rustfs 的 `policydb` 二进制 `xl.meta`,**输出把两枚 SK 明文打进了会话屏**。凭据未上线未消费,但**输出本身就是泄漏面**。
- **为什么 72 号没兜住**: 72 号说的是「不要 print 值」,隐含前提是**值在结构化字段里**。二进制容器里**没有字段名**可依,于是「抽出来看看」被当成了诊断手段 —— **`strings` 对二进制凭据容器是整文件投影,等价于 print 整个库**。
- **规则(二进制凭据容器专档)**: 禁用 `strings` / `hexdump` / `xxd` / `cat` / `od` **整文件**形态;允许形只有三种:①**按已知结构抽单一字段**(如只取 accessKey,且随后做前缀/`hash6` 投影);②**只报存在性/长度**(文件大小、记录条数、是否含某键名的**布尔**);③**走该系统的只读 CLI**(有语义面就不用碰字节面)。
- **判据一句话**: **能不能投影,取决于有没有结构;没有结构的东西,不许整体取出来看。**
- **连带**: 泄漏一旦发生在**尚未上线**的凭据上,**正确处置是「先换后切」而不是「切完再换」** —— 让泄漏值**从未成为生产值**,省一轮切换;若已上线,才走「切完再轮换」。
- **status**: active · 2026-12-09


### 87. `cred/never_replay_a_leaked_secret_to_prove_it_is_dead`
- **现象**: 轮换后想跑「旧值必须被拒」的负控,但**泄漏值的明文已无我方可及副本**(临时件按 76 当场删、金库被覆盖、14 份 `vault.yaml.bak-*` 逐份解出 h6 无一命中)。此时可选:①把会话屏里那串值**再传一遍**去验;②不验,给结构论证。
- **规则**: **选②**。把泄漏值重新搬进命令/管道/远端 = **新增一次暴露**,收益只是「一句错误码」;而结构论证已足够:**IAM 每用户单 SK,`passwd` 覆盖后旧值在结构上不可能通过**;退一步用「同用户名 + 刻意错误 SK → `SignatureDoesNotMatch`」证明**验法有鉴别力**,并用「旧值 h6 在 14 份备份里 0 命中」证明**库内确已非旧值**。三件合起来 ≥ 重放一次旧值。
- **一句话**: **不要为了证明某值已死,把那个值再拿出来用一次** —— 证明"死"的手段不能复活它。
- **残余**: 泄漏值若已进**会话日志/屏读**,那属「值所在处必须唯一」(76 同族)的收口面,能力范围内置为**已知残留并记账**,不假装清干净。
- **status**: active · 2026-12-09


### 88. `cred/landing_point_is_not_a_consumer`
- **现象**: 按值反查已抓到全部落点,却仍漏掉一个活消费者 —— `/opt/rustfs/mcp.env` 持同一把值、经 agentgateway 长期在跑,我方**把它判成残迹**。同时一个更根本的误读:`8af148` 被当成"一把独立用户凭据",实际是 **`rustfsadmin` 用户的 SK,且 SK 值就是字面用户名**(弱到等于没有);该用户还是**我方止血动作自己设的**。
- **规则**: 「按值反查」查到落点**只是半程**;每个落点必须显式二选一 —— **消费者 / 残迹**,并给证据(进程 env 的 h6、是否被渲染、最近调用日志)。**默认判残迹 = 漏消费者**。判据形:落点数 ≠ 消费者数;清单里两列必须都填。
- **第二半**: 反查出来后要**回到身份面问一句「这把值到底是谁」**(AK 是用户名?SK 是不是字母面?用户是不是我方新建的?)——**只对值做哈希对拍、不问身份来源,会把「我方刚建的弱用户」误认成「历史遗留凭据」**,处置口径完全不同。
- **status**: active · 2026-12-09

### 89. `cred/bridge_credential_needs_astrengthen_deadline`
- **现象**: 止血方案选了「用原 AK/SK 重建身份」以换取零改动零重启,但**原值本身就是弱形**(`AK==SK==用户名`)⇒ 止血成功的同时**把一个弱凭据留在了生产里**,而当时的到期令只写了「X 小时内退役」,**没写「换强」** ⇒ 上限到期也不会变强,只会被删或被遗忘。
- **规则**: 止血/桥接类凭据必须**成对给两条令**:①**退役时点** ②**改强时点**(或明确的「永不强化的理由」)。只给退役 = 允许它在整个存活期内保持弱形;两条都给,才叫受控。
- **落地形**: 建桥接值时同时记 `strengthen_due` 与 `retire_due` 两个时间戳;`patrol` 只读扫到期项,到期未改强即报警。
- **status**: active · 2026-12-09


### 90. `cred/weak_default_rearmed_as_iam_user`
- **现象(2026-12-09)**: 止血时选「用原 AK/SK 重建身份」——而原值是 **root env 里的弱默认口令**(`AK == SK == 用户名`),于是把 root 弱口令**平移**成同名 IAM 用户并挂 `readwrite`。仓内 README 早已写明「默认 `rustfsadmin/rustfsadmin` 永不入役(官方 CHANGEME 红线)」——**知识在位,红线仍被破**。
- **根因(不是"忘了规则")**: 止血的取舍维度只有一维 —— **「消费者能不能活」**;没引入第二维 **「活成了什么」**(这个值可猜吗?它是默认口令吗?它等于用户名吗?)。单维决策下,"最快活过来"必然胜出。
- **规则**: 任何「让服务活过来」的紧急动作,落值前必须过**三个问**:①这个值是**随机**的吗(还是默认/可猜/等于标识符)?②它会**活多久**(有没有退役时点)?③它活在**哪个权限档**(全桶 readwrite?能不能最小化)?**三问有一问答不上,就不许把它变成长期身份** —— 可以借它三十秒,不可以让它过夜。
- **识别形**: `AK == SK`、`SK == 用户名`、`len < 16`、值与仓内文档示例同形 —— 任一命中即判**弱值**;弱值**只许做桥接**,且必须同时记 `strengthen_due`(#89)。
- **status**: active · 2026-12-09


### 91. `verify/internal_assumption_is_itself_a_claim_to_test`
- **现象(2026-12-09)**: 一整天多处处置都建立在「这是内网服务」这个前提上(凭据轮换的爆炸半径、止血的紧迫度、暴露面定级),直到 gatekeeper 用**三个 vantage 实测**才发现 `rustfs` 的 S3 面经边缘反代**公网 443 可命中**(`s3.ts.d3fend.cn` + 通配证书进 CT 日志;公网 DNS NXDOMAIN 也挡不住 SNI 直打)。前提一破,前面按"内网"排的优先级全部要重排 —— 一个可猜的默认口令就这样在公网服务后面活了一段时间。
- **规则**: **「内网 / 不暴露 / 到不了」不是背景知识,是要被检验的断言**。凡处置的爆炸半径、紧迫度、分级依赖它,必须先花一次实测把它钉住:**从"最坏 vantage"(外部出网点)打一次**,并给 `open | refused | timeout` 三选一;只看内网自测不算。
- **识别形(最容易被误判的两条)**:①**公网 DNS 解析不到 ≠ 不可达**(SNI 直打 443 照样命中,证书进 CT 日志后名字就是公开的);②**裸端口没开 ≠ 服务没暴露**(反代会把内网端口"洗"成公网 443)。
- **推论**: 暴露面清单若只按"监听地址"生成,会**系统性漏掉反代入口**;正形是**按「域名 × 反代链」再生成一份**,两份对拍(#88 同根:落点 ≠ 消费者,监听 ≠ 暴露)。
- **status**: active · 2026-12-09


### 92. `config/repo_copy_silently_diverges_from_deployment`
- **现象(2026-12-09)**: 仓内 `ccoe_cli/infra/opengist/compose.yml` 仍写 `AWS_ACCESS_KEY_ID: rustfsadmin` + `${OPENGIST_RS_SECRET}`;而**部署位** `/home/ray/build/opengist/docker-compose.yml:32-33` 是**两行字面量**(AK `opengist_restic`、SK 48 字面明文)。⇒ 在下一个人眼里,「照仓内副本改轮换」看起来完全正确,实际**一个字节都不生效** —— 这是比「改 `.env` 无效」更隐蔽的一层。
- **规则**: 同一份配置存在**仓内副本 + 部署位**两份时,必须显式声明**哪份是真源**,并在文档里写死「另一份仅供参考、改动不生效」。**默认判据**:运行时读哪份,哪份就是真源;仓内那份只要不是被渲染/部署流程消费的,就**不是真源**。
- **可判形**: ①部署命令里是否引用仓内路径(渲染/挂载)②两侧内容是否 `sha256` 一致 —— **不一致且无声明 = 静默分叉**;③若分叉点是**凭据**,则风险升级:出现「轮换成功但实际没切」的假绿。
- **正形**: 真源写进仓 → 部署位**由渲染生成**(`mcp.env` 无渲染器就是同一条债的反面),而不是两边各写一份。
- **同族**: #79(撤工具面 ≠ 停写路)、#88(落点 ≠ 消费者)同一条根:**「我以为的路径」和「实际生效的路径」是两件事,必须各查一次**。
- **status**: active · 2026-12-09


### 93. `platform/ledger_entry_is_not_injection`
- **现象(2026-12-09)**: 同一会话内,引号族解析错**记了判例(#80)仍复犯**(`workflow/action_result_failed` 再 ×4)。查根因:判例记在 **brainmd 判例账**,那是**知识面**;而运行时我看到的那份「工具判例」清单来自 **agent 源码里的 seed(`app/agent/lib/pitfalls.ts` SEEDS)**,是**注入面**。**两者不是同一条链** —— 写进知识账 ≠ 进入注入面,所以「已记账」对当下这一次调用**零作用**。
- **规则**: 判例落盘后必须追问一句 **「它怎么进到下一次行动的那一刻」**,并给出一条具体路径(哪个文件 / 哪个 hook / 哪次注入)。**没有注入路径的判例 = 只对读它的人有效**,对当时正在跑的 agent 无效。
- **连带(跨面)**: 子 agent 的工具失败会**记进同一会话遥测**,但它的判例清单是**它自己那面的**(声明式子 agent 不继承根),所以「在本面记账」也救不了子面 —— 跨面经验要**按面注入**,或落到共同源码面。
- **判据形**: 问三件 —— ①这条规则住哪(文件)②谁在什么时候读它(注入时机)③它读不到时有什么症状(复犯)。**三问答不全,就当没记。**
- **同族**: #80(机械形而非警觉形)是**规则怎么写**,本条是**规则怎么到** —— 写得再好,到不了也等于零。
- **status**: active · 2026-12-09


### 94. `platform/diagnosis_must_match_field_reality`
- **现象(2026-12-09)**: 看到 `activePitfalls` 里 `.slice(0, PITFALL_INJECT_LIMIT)` 的排序是 `pinned → count → lastSeen`,就**推**出「10 个槽被 pinned 占满、learned 条目一条都进不去」,并据此提了架构建议(pinned 免窗口)。实勘:窗口是 **pinned=7 + seed=3**,learned 条目**能**进窗(仿真一条 count=12 的条目顶掉了低位 seed)。**推断被当成事实写进了建议。**
- **规则**: 凡诊断要**进建议 / 进裁定**,先取一次**当前实况**(runtime state / 日志 / 清单 / 实测计数),再下判断。**代码结构只能推出「可能」,推不出「实际在跑的那一份」** —— 而这里那个 state 是**只读可得**的,取它不需要任何代价。
- **判据形**: 结论里出现「全都 / 一条都 / 占满 / 永远」这类**全量词**时,先自问「我看的是结构还是取值」;结构性的全量断言,必须有一次取值实证支撑。
- **同族**: #81(长度不是指纹)、#88(落点 ≠ 消费者)、#91(内网是要被检验的断言) —— 同一条根:**结构能推出可能性,推不出实际值**。
- **status**: active · 2026-12-09


### 96. `verify/sensitivity_sample_must_come_from_the_real_runtime`
- **现象(2026-12-09,#84 的第二次复犯)**: 语法族分诊正则写的是 `Unexpected identifier|token|SyntaxError`,对照表 11 例全 PASS —— 但**本 runtime 真报的文本是 `expecting ';'`**(解析器自己的词汇),正则对它 **MISS** ⇒ 真失败一直被归成通用 `action_result_failed`,`syntax_error` 族**从未被机械命中**。**对照表是拿自己造的样本验自己的正则。**
- **规则**: 灵敏度对照的样本**必须至少一条来自真实 runtime 的真报错原文**(从日志/遥测/一次真失败里摘),不能全部人造。**先取真样本,再写正则,再验灵敏度** —— 顺序反了,验的就只是「我的想象和我的想象一致」。
- **取真样本的形**: 主动制造一次**最小真失败**(受控探针),把**工具返回原文**抄下来当样本;然后才写形态表。真样本一般比想象的更怪(解析器的词表是它的,不是我们的)。
- **判据一句话**: 人造样本证明**规则能红**;真样本证明**规则接得上现场**。两者都要,只有后者能防"写了等于没写"。
- **status**: active · 2026-12-09



### 97. `mcp/dcr_register_failure_is_client_state`
- **结论(owner 2026-12-09 口径)**: **CC(Claude Code)侧的 MCP DCR(Dynamic Client Registration)注册失败 = 客户端态问题**,不是服务端/网关配置故障。处置方向先去客户端收口,**不要先动服务端**。
- **规则**: 见到 DCR 失败,先跑两件:①**双客户端对照** —— 换一个干净客户端(或另一台机上的同形客户端)对同一注册端点重试;②**服务端日志有无请求** —— 到服务端/反代/网关日志里找这一次注册请求。
- **判据形**: **日志里没有这条请求 ⇒ 请求根本没发出 = 客户端态**;**请求到达但被拒(4xx / 校验错) ⇒ 才是服务端态**。只凭客户端报错文本判服务端,等于用报错文案代替链路证据。
- **同族**: #91(「内网/服务端是好的」也是要被检验的断言)、#88(落点 ≠ 消费者) —— 同一条根:**「哪一侧坏了」本身是断言,两侧各要一次实证**。
- **status**: active · 2026-12-09


### 勘误(2026-12-09):圈报 1 的 pitfalls 窗口读数更正
- **原文(错)**: 圈报 1 里写「#8 `workflow/syntax_error` 是 pinned seed,恒 #7 在窗」。
- **更正**: **pinned seed 恒在窗的是 #7**(signature `workflow/syntax_error_looks_like_identifier`,count=0);窗口里的 **#8 是另一条 learned 条目**(signature `workflow/syntax_error`,count 由 `recordFailure` 机械写入)。两者 signature 不同、**并存不互覆**。
- **教训**: 窗口位次是**每次重排的结果**,不是条目的身份 —— 引用窗口条目必须带 `signature + pinned + count` 三元组;**只报位次(「第 8 位」)会被读成「第 8 条 seed」**。
- **另记(账本完整性,待 owner 定)**: 编号 **95 位空缺** —— 上一代进程写 `deploy/live_process_may_run_code_older_than_your_edit` 时被重启打断(工具调用记 `cancelled`,落盘**零痕迹**、无半截残段);现最大编号 **96**。本条**不擅自补号**。


> 上条「现最大编号 **96**」指本批追加**之前**的账面事实（#95 空缺时最大号为 96）；追加完成后最大号 = **97**，缺号仍为 {95}。



### 98. `naming/abbreviation_slip_happens_in_casual_enumeration`
- **现象(2026-12-09,禁令立当日即复犯)**: 「OO 简写禁用(用 `otel` / `openobserve` 全称,键名契约除外)」上午刚立,下午写一份「五服务探针清单」时胉肉记忆直接把 `oo` 带了出来 —— **不是不知道该用全称,是写清单时没进“郑重书写”的状态**。
- **规则**: 命名禁令的复犯点不在**郑重书写**(文档正文/卡片/交底),而在**随手列举**(清单/表格/一行并列项/聊天里的顺口一句)。所以检查不放在「写的时候小心」,放在**列举之后过一遍**:凡出现并列清单(≥3 项),落地前对整份清单做一次禁用词扫描 —— **尤其是「我马上要发出去」那一刻**。
- **机械形(判据)**: 禁用缩写必须能**机器扫**(对清单文本跑一条正则),不能靠记忆;「列举」是入口,「清单后置扫描」是闸。哪类文本需要扫也要写死:**含并列项的清单体**,不是全文无差别扫(否则正文引号内会误报)。
- **同族**: #80(机械形而非警觉形) —— 同一条根:**能靠规则消掉的坑,不要靠注意力**;与 #94(诊断要匹配现场实况)相连:这类复犯的现场实况是「清单体」,不是「文档体」。
- **status**: active · 2026-12-09

> 附记:同日五服务探针清单更正为 `gist / gh / context-gateway / openobserve / brainmd`(不用缩写)。



### 95. `deploy/live_process_may_run_code_older_than_your_edit`(补录)
- **补录说明**: 本号首次写入时被进程重启打断(工具调用记 `cancelled`,落盘**零痕迹**);owner 2026-12-09 裁「零痕迹 = 从未发生 → 补号,语义是‘95 号内容今天真实成立’,不是伪造历史」。正文取当时原文。
- **现象(2026-12-09,当场命中)**: 一整天改了 seed、加了机械分诊、写了新正则,验证门全绿 —— 但 `eve dev`(pid 83656)**起于 10:43:20**,而 `pitfalls.ts` **改于 13:38:20** ⇒ **活进程跑的是旧码**,当天所有改动在运行时**一条都没生效**。若不查,「已修好」会以验证门全绿的形式存在,而行为不变。
- **机械判据(两条命令,先查再谈效果)**: ①`ps -o lstart= -p <pid>` 取进程启动时刻;②`stat` 取被改文件 mtime;**mtime > lstart ⇒ 活进程是旧码,本次改动未生效**。任何「改了但没看到效果」的问题,先跑这两条,**再**去查逻辑。
- **规则**: 「落盘 + 测试绿」只证明**仓库里**对了;「生效」要**单独证一次** —— 对长驻进程型系统(agent runtime / dev server / 容器),**改完不重启就等于没改**。回执里写「已修复」时,必须带一句生效判据(重启时刻 / 热载时刻 / 容器 StartedAt)。
- **同族**: #79(撤工具面 ≠ 停写路)、#92(仓内副本 ≠ 部署位)、本条(改的码 ≠ 跑的码) —— 同一条根:**「我改的那份」和「正在跑的那份」是两件事**。
- **status**: active · 2026-12-09


### 99. `mcp/placeholder_must_fail_loud_never_silently_empty`
- **现象(2026-12-09)**: MCP 配置（`.mcp.json` 的 `headers`）里凭据占位符有两种写法,行为**完全相反**:
  - `${VAR:-}` 且变量未定义 ⇒ 展开为**空串** ⇒ header 变成 `Bearer `（空 bearer）⇒ 客户端仍视作「已配 auth」⇒ **关掉 OAuth 回退** ⇒ 服务端 401。**静默发生在客户端,失败只在服务端可见。**
  - `${VAR}`（不带 `:-`）且变量未定义 ⇒ **保留字面量**并打 `Missing environment variables: <VAR>` 警告 ⇒ fail-loud。
- **规则**: **凭据类占位符一律 `${VAR}`,禁 `${VAR:-}`**;只有**非凭据**字段(host / url / org 这类有真默认的)才许用 `:-`。理由一句话:**默认值是为“可以缺失”的字段准备的;凭据不是“可以缺失”的字段,它缺失时必须报错。**
- **判据形(机器可检)**: ①对 MCP 配置里 `Authorization` / 任何 header 值跑正则 `\$\{\w+:-`,命中即报红;②负控:把变量故意置空 / 未定义,渲染结果必须是「字面量 + 告警」,不是空串;③该两条同时要能红(先制造一次坏形,再修好)。
- **同族**: #98(机械形而非警觉形)、#94(诊断要匹配现场实况) —— 此处“现场”是**变量未定义的那一刻**,不是“配好了的那一刻”。
- **status**: active · 2026-12-09


> 追补(2026-12-09,owner 裁定后):上文勘误段里「编号 **95 位空缺**」「现最大编号 **96**」「本条**不擅自补号**」三句 **已过期** —— owner 当日裁「零痕迹 = 从未发生 ⇒ 补号」,现 #95 已按原文补录(见账末 `### 95. …(补录)`),最大号 **99**、缺号集合为 **空**。按沿革纪律,**不改原文**,只补此追补行留痕。



### 实例补记(#89 · 2026-12-09): PVE root 临时密码(第一次实战)
- **形**: 32B CSPRNG → 金库键 `pve_root_password_temp`(len=44 / h6=652814) → `chpasswd` 经 stdin 落 `lan-pve` 的 root → Web UI `POST /api2/json/access/ticket` 验(`192.168.88.88:8006` 与 `pve.ts.d3fend.cn` 两入口均 200)+ 错口令负控 401 → owner 当日 Web UI 登录后**自行改强**(shadow 字段 `$5$` → `$y$`,mtime `2026-12-09 14:23:14 +08:00`)。
- **双时点落库**: `retire_due = strengthen_due = 2026-12-10 14:23 +08:00`(owner 自改口径)。—— 这条就是 #89 要求的"退役 + 改强"成对给的第一次落地。
- **两个可复用的判据(本实例押出来的)**:
  1. **登录名口径**: PVE 的 ticket 端点必须用 `root@pam`,裸 `root` **即使口令正确也回 401** —— 不纠形就会把"口令对"误判成"口令错"(同族 #94:字段实况不对,验证就反了)。
  2. **不得为证明已死而重放旧值**(#87): owner 改强后, 失效结论只由**元数据**给出(shadow 被重写 + hash 前缀变更),**不**拿旧临时口令再登一次。
- **残留风险(记账)**: 该机 `pam_unix` **无 faillock**、`8006` 绑 `*`(LAN+tailnet 双面) ⇒ 临时口令存续期间等于一个**不限次尝试**的 root 密码入口 —— 以后此类临时口令必须带短 TTL + 到期提醒。
- **status**: active · 2026-12-09



### 100. `tool/hc_run_is_a_template_launcher_not_a_shell`
- **现象(2026-12-09,两次连撞)**: 想给根找一条「单命令直跑」的通道,拿 `hc_run` 试一条 `date`:
  - `hc_run{cmd:"date +%T", task:"…"}` ⇒ 实际被拼成 `hc run bash -lc date +%T <task 文本> --json` ⇒ **task 文本变成 bash 的额外参数** ⇒ `bash` 打 usage 错误、exit 2;
  - `hc_run{cmd:"date"}` ⇒ `hc run bash -lc date --json`,同样失败。
  再查模板清单:`hc_templates` ⇒ **`{"templates":[]}`(0 个)**。
- **规则**: **`hc_run` = 「起一个模板工位」(`hc run <template> <task>`),不是通用 shell 通道**。它内部把 `cmd` 塞进 `bash -lc`、并把 `task` 拼在后面 ⇒ 含空格/引号/命令替换的复合命令必被拆错。判「根有没有执行通道」的正形:先 `hc_templates` 取模板清单,**空数组 = 无通道**,**不要用 `hc_run` 去试命令**。
- **判据形**: 报「单命令秒级可跑」之前必须有一次**成功原文**;没有成功原文,只能报「通道不存在」。(同 #94:看到工具名像 run 就推它能跑命令,等于拿结构当实际值。)
- **代价实例**: 因为误判有该通道,我在“PVE 口令验证”这类单命令活上反复走子面派单,把秒级的事拖成分钟级 —— 错的通道认知直接变成效率损失。
- **同族**: #94(诊断要匹配现场实况)、#95(活进程/活链要用实测钉,不靠推断)。
- **status**: active · 2026-12-09



### 101. `platform/long_turn_freezes_dynamic_injection`
- **现象(2026-12-09 实测)**: 黑板（SQLite 底 + `turn.started` hook + `defineDynamic` 注入）的**触发粒度 = turn 边界**。实测根会话在一个 turn 内被外部消息反复唤醒**几十次**，`turn` 号**始终为 0**（`hc_get <终端>` 全程 `turn:0`）⇒ **整个长 turn 期间注入面一次都不刷新**。卡 0009 §A5 原假设是「单 turn ≤60s，盲区可接受」——**实测被推翻**:根会话的 turn 时长上界 = **会话时长**（可达数小时）。
- **规则**: 当「注入/刷新」挂在 **turn 边界** 上时，**风险要按最长可能的 turn 估，不按典型 turn 估**。任何“我下个 turn 就能看到”的设计，在长 turn 会话里等于“永远看不到”。判据形:拿**最长实际 turn**（日志里 turn 号不变的最长区间）当分母，而不是拿中位数。
- **修法（已裁）**: 改成 **A′ 形** —— `defineDynamic` **每次 model call 拉一次**，hook 只做缓存失效；代价是每次 model call 一次本地 SQLite 读（微秒级）。
- **连带纪律**: 若不能改粒度，则「**写前实时读**」从建议升为**必须**：全靠注入的协作在长 turn 下等于没有。
- **同族**: #94（结构推不出实际值 —— “turn ≤60s”是结构假设，实际时长是取值）、#95（活进程/活链路要用实测钉）。
- **status**: active · 2026-12-09


### 补记(#91 · 2026-12-09): 探“公网可达”必须带**代答负控**
- **事实更正**: #91 里「rustfs 的 S3 面 **经反代公网 443 可命中**」这句**不成立**。实测:① 公网 DNS（`1.1.1.1` / `8.8.8.8` 双验）对 `s3.ts` / `rustfs.ts` / `rustfs-console.ts` **全部 NXDOMAIN**；网内解到 `100.64.0.5` 属 RFC6598 **CGNAT，公网不可路由**；② 同一套证据形（`HTTP/2 403` + `via: 1.1 Caddy` + `x-amz-request-id`）**在 tailnet 内原样可复现**；③ **决定性负控**:`curl --resolve <该域名>:443:<一个不存在的邻居 IP>` **得到同码 403、耗时 ~0.6ms** ⇒ **应答与目标 IP 无关，是代理/中间层代答**。
- **规则(新增判据)**: 探“公网可达”**必须带代答负控** —— 打一个**必修路不到**的目标（如 `192.0.2.123`）和一个**疑是代答层**的地址，若“不存在的邻居 IP”也回同码同延时 ⇒ **该探测路本身在代答**，结果一律不得作公网证据。
- **另一条**: **云侧 vantage 若本身在 tailnet 内（如 VPS 节点），其命中不得用作公网可达判据**。这恰好是 #91 自己引用的第二条误判形（“从云侧 vantage 能打” ≠ “公网能打”），只是这次作用在**证据侧**。
- **连锁影响（已报 owner）**: 今晨弱口令事件从“**公网暴露事件**”降级为“**tailnet 面弱凭据事件**”；立即轮换仍正确（弱口令 + readwrite 在任何面都不该活），但威胁模型应写“知道默认口令的 **tailnet 内源**”。
- **方法论不变**: #91 的“内网假设本身是待验断言”依然成立，本补记只修**证据面**。

### 102. `channel/wrong_face_two_ways`
- **现象(2026-12-09,owner t29 实证)**: 同一条 `hc send` 命令形,发给**空闲 shell 台**(zsh)⇒ `<hc …>` 包裹标签被 shell 当输入解析 ⇒ parse error / `zsh: command not found`;发给 **agent 台**(eve TUI)⇒ 正常当消息注入。**反向同理**:把 shell 命令发给 agent 台也不成立。
- **规则**: **`hc send` 只发 agent 台;要驱动 shell 用 `hc exec` / `hc run`**。派单前先判对面是 agent 还是 shell,再选通道 —— **两向选错都失败**(不是单向禁忌,别只记住「别发给 shell」)。
- **判据形(可机读)**: `hc_get <终端>` 读目标台的 `foreground` / `agent` 字段 ⇒ **仅 agent 台才用 `hc_send`**;shell 台一律走 `hc_exec` / `hc_run`。
- **已排除的伪因**: 不是「notes 模式被关」—— `~/.config/herdr-core/config.toml` 里**没有 notes 键**,settings 未改动;把通道选错归因到配置态会白查一轮。
- **同族**: #16(`channel/cwd_two_baselines`:同属「同一命令形在不同通道语义不同」)、#85(`hc_exec` 不带 `-i` 不转发 stdin:通道形差异先于命令内容)、#94(诊断要匹配现场实况 ——「对面是什么面」是现场第一条,先于任何配置怀疑)。
- **status**: active · endorsed_by=`t29` · 2026-12-09

### 103. `tool/action_result_failed_needs_named_branch_rule`
- **现象(2026-12-09 本会话自省)**: 一个 turn 内 3 个签名共 4 次失败(`context-gateway__brainmd_context_for_query/action_result_failed` ×2、`eve__search/action_result_failed` ×1、`workflow/action_result_failed` ×1)。逐签名回查判例账:三个签名 **0 命中** —— `context_for_query` / `RAG_DISABLED` / `eve__search` / `brainmd__` / `pending` / `allSettled` 逐个 grep 全空(`action_result_failed` 这个串只在 #29 由来、#93 现象、版本沿革里被**提到**,无一条以它为主题);而我运行时那份「工具判例」块里**这三条都在**。⇒ #93 记的是「账里有、注入面没有」;本条是**反向缺口**:「注入面有、账里没有」—— 这类判例只活在本 runtime 的上下文里,读账的人看不到、无法复核,换面即归零。
- **规则**: 失败签名处置规则必须写成四件:**支路名 + 动词 + 对象 + 停止条件**。缺「支路名」= 文本映射不到动作;缺「停止条件」= 鼓励原地重试。**只写「先读失败文本再做两族分诊」不合格** —— 它把不同义的失败硬塞进同两族(本 turn 实证:三条支路没有一条属于语法族或契约族)。
- **三条支路(名字可在真实失败文本里逐字 grep)**
  1. **`RAG_DISABLED`**(`brainmd_context_for_query`):**能力未启用**,既不是超限也不是无命中 ⇒ 动作 = **换面**(`brainmd_search_notes` + `read_note` 后在本面程序内按标题行/关键词切片投影);**停止条件 = 不再调用 `context_for_query`**。按「超限」支路缩预算重试属原地重试。
  2. **`No entries are named … Closest connections: …`**(`eve__search`):**命名空间错**,错误体自带答案 ⇒ 动作 = 用它点名的**连接前缀**再搜(`context-gateway__`),不要拿工具自身名前缀(`brainmd__`)去搜 catalog;停止条件 = 拿到结果,或按连接前缀搜空(此时才按 #22 处理)。
  3. **`returned while a call was still pending`**(`workflow`):**编排错,不是工具故障** ⇒ 动作 = 全部调用(含 `Promise.all` 的每个成员)await 完再 return,或用 `allSettled` / 逐个 try-catch 收住;**停止条件 = 程序体里不存在未 await 的调用**。别去查被 pending 那次的入参/权限。
- **措辞可操作性的三问(答不全按没规则记)**: ①这条规则能否让下一刻的手**只有一个动作**可做(给两三个分支却不给选支依据 = 不合格);②支路名能否在**该签名的真实失败文本**里逐字 grep 到(取不到 = 名字是编的,同 #84 规则按形不按值);③它住在账里还是注入面(#93),两边是否**同一份**(本条实证两边不同源)。
- **同族**: #93(账 ≠ 注入;本条补反向缺口:注入 ≠ 账)、#84(规则按形不按值 —— 支路名必须能命中真实文本)、#80(机械形而非警觉形)、#22(搜索面报错/为空 ≠ 不存在;本条的正面用法:报错体里往往**自带正确的形**)。
- **status**: active · observed_at=2026-12-09

### 补记(#102 判据形校正 · 2026-12-09)
- **事实**: #102 的「判据形(可机读)」原文写 `hc_get <终端>` 读目标台的 `foreground` / `agent` 字段 —— 经根面 `hc_get` 正负控实勘,`agent` **不是顶层字段**,它住在 `labels.agent` 里;单看 `foreground` 也**不足以判定**(台型要三处联判)。按沿革纪律**不改原文正文**,只补此校正行,以本补记为准。
- **校正后的判据形(以本条为准)**: `hc_get <台>` 读**三处** —— ① `foreground` **非 null**(有前台进程对象,`argv` / `cwd` / `name` / `pid` 俱在);② `labels.agent` **存在**(注意 `agent` 在 `labels` 里,**不是顶层字段**);③ `status.app` **有值** ⇒ **agent 台,可用 `hc_send`**;**三者缺任一项 ⇒ shell 台**,驱动它用 `hc_exec`(一次性)/ `hc_run`(新台)。
- **正负控(2026-12-09,根面实勘,两侧同形取证)**: 正控 agent 台 `t54`(eve):顶层 `foreground` = 对象(`argv` / `cwd` / `name` / `pid` 齐全)、`labels.agent = eve`、`status.app = eve` ⇒ 三处齐,判 agent 台;负控 shell 台 `lan-ubuntu/t3n`:`foreground` 为 **null**、`labels` 里**无 `agent` 键** ⇒ 判纯 shell 台。只验一侧不算证(#82:负控须自证敏感)。
- **连带纪律**: ①字段名与层级一律按**实勘的形**写,不按推测的顶层位置写(#84 规则按形不按值;本条即一次「顶层 `agent` 字段」的推测被实勘推翻);②本校正进账 ≠ 进注入面(#93),要用它去挡误派,还得同步到运行时那份失败/判据清单;③`hc_run` 是模板工位启动器不是 shell(#100),故 shell 台的正形是 `hc_exec` 一次性 / `hc_run` **起新台**,不要拿 `hc_run` 当通用命令通道。
- **status**: active · observed_at=2026-12-09

### 104. `dispatch/list_without_source`
- **现象(2026-12-09)**: owner 派单写「七条活体验收」,但两份相关 doc(`arch-card-0009` / `impl-0009-blackboard`)内既无「七条」也无「活体」字样(`rg` 逐模式取证,两模式均 exit 1 = 零命中)。执行面据实停手上报,**不把六条或四条凑成七条**;owner 追认为派单纪律问题,不是执行面的问题。
- **规则**: 派单里引用任何清单/判据,必须带 **doc 名 + 条目号**(或 `file:line`);**口头概括不算出处**。执行面照不出出处 ⇒ 停手上报,不自行补全成数。
- **判据形(可机读)**: 收到「N 条」「某清单」类引用,执行面第一步按派单给出的出处取数,两问:①出处能否定位(doc 名 + 条目号 / `file:line`)?②按该出处逐模式 `rg`,命中条数 = N 且逐条可指认?两问皆是 ⇒ 可执行;**任一问否(零命中 / 条数不符) ⇒ 停手上报**,并附逐模式取证(模式清单 + 各自 exit code)。
- **同族**: #98(`naming/abbreviation_slip_happens_in_casual_enumeration`:随手列举族 —— 口头列举会漏会错,天然不成出处)、#7(`doc/read_whole_paragraph`:引文档前读完段落)、#84(`verify/rule_must_be_built_by_shape_not_by_value`:出处也必须是形,不能是印象)。
- **status**: active · observed_at=2026-12-09

### 补记(#102 期望失败记账 · 2026-12-09)
- **挂载说明**: 标题按派单给定形落账。按本账今日编号,`#102` = `channel/wrong_face_two_ways`;「期望失败 / 失败记账」族内的锚点是 `#103` = `tool/action_result_failed_needs_named_branch_rule`(见下方同族行)。编号口径要不要改挂 #103,由 owner 定,本面不擅改给定形。
- **事实**: 同一 turn 内 4 条 board 负控(`G1` / `G2` / `G5` / `G4`)被工具失败记账面记成 `board/action_result_failed ×4` —— 而这 4 次失败**正是机制生效的证据**(负控本就该红)。
- **规则**: 读到失败签名先分诊,只问一件事:**动作与预期是否一致**?一致(负控 / 闸门拒写 / 探针阴性)= **期望失败**;不一致 = 真故障。**判据是「动作与预期是否一致」,不是「调用是否成功」**。期望失败 ⇒ **不复发清理、不改动作重试、不计入故障面**;要记就记成「机制生效 ×N」并附负控编号。
- **与 #82 互补**: 负控本就该失败,**红才是证据**。#82(`verify/negative_control_must_be_shown_sensitive`:只验一侧不算证)管的是「负控须自证敏感」;本条补的是见到那片红之后**不要把它计成故障再抹掉**。
- **同族**: #103(`tool/action_result_failed_needs_named_branch_rule`:失败签名须按支路名分诊 —— 本条即「期望失败」这一支)、#13(`verify/self_destructive_needs_external_recovery`:同样要区分「按设计坏了」与「真坏了」)、#94(`platform/diagnosis_must_match_field_reality`)。
- **status**: active · observed_at=2026-12-09

### 105. `gui_ops/host_session_binding`
- **现象(2026-12-09,owner 定案)**: herdr-app 的 GUI 窗口操作(`space.new` / `tab.new` / `agent.focus` / `peek`)若在 `hc exec` 通道里执行,那台 herdr-app 与用户面前的 GUI **是两个实例世界** —— 建出来的东西 GUI 不显示。实证: 当天 eve-ccoe space **三次重建**的根因即此。
- **规则**: GUI 操作必须在**人面对的、带界面的主机用户会话**里执行;本舰队形 = 从 lan-mac `ssh 100.64.0.3` → `pwsh` → `herdr-app.exe`。**执行前先判「人在哪台机看界面」**,再选通道。
- **判据形(可机读)**: 先定**人侧主机**(GUI 所在机器的用户会话),再定执行通道;`hc exec` 里的 app 实例 ≠ GUI 实例。两问顺序不可颠倒 —— 先选通道再找界面,必落「实例世界错配」。
- **通道决策表(owner 2026-12-09,三规则合一)**: GUI 窗口操作 = `ssh <人侧主机> → pwsh → herdr-app.exe`;agent 消息 / 派单 = `hc_send`(仅 agent 台);一次性命令 = `hc_exec`;持久终端 = `hc_run --bg`。
- **同族**: #102(`channel/wrong_face_two_ways`:同族第二规则 —— #102 管**台型**(agent 台 vs shell 台;其判据形已经同篇补记「判据形校正」修订为三处联判),本条管**人侧绑定**(GUI 在被看的那台机上,不在 `hc exec` 那一侧));#85(`tool/hc_exec_does_not_forward_stdin_by_default`:通道形差异先于命令内容)、#16(`channel/cwd_two_baselines`:同一命令形在不同通道语义不同)。
- **status**: active(owner 定案;SEEDS 侧由 surgeon 同批落)

### 补记(#102 装载面按轮刷新 · 2026-12-09)
- **事实**: 执行面(surgeon)以「`instructions.md` mtime 晚于 eve dev 进程启动时间 ⇒ 改动未装载,需重启」自报未生效;根面用**独立数据面**反驳 —— 该轮根部 prompt 里已含新落的「派单模板④·通道决策」原文,且出处形为 `case-ledger:channel/wrong_face_two_ways`(只指 id、不复制正文)。
- **规则**: 判「源码/指令改动是否生效」**不能用 mtime 与进程启动时间比大小** —— 装载面可能是**按轮/按调用刷新**。生效判据要取**行为面/注入面证据**(本轮 prompt 是否含该文本、调用面是否出现该判据),不取文件时间戳;文件时间戳最多证明「落盘了」。
- **同族**: #93(知识账 ≠ 注入面)、#84(规则按形不按值)。
- **status**: active · observed_at=2026-12-09

### 106. `board/never_mount_for_credential_faces`
- **现象/裁定(2026-12-09,owner 定案)**: 黑板(board)铺开范围的裁决 —— 第二批只加 observer / gatekeeper / builder 三面;判据三条:①该面是否产生**跨面临时消息**(点对点 `hc_send` 不够用);②产物是**有界热窗**还是要长期可查的账本(board:每频道 2000 行 / TTL 24h);③**是否涉凭据面**。
- **规则(单独立条)**: 凭据面(keysmith 及任何持有金库 / grant / secrets 读写职责的面)**永不挂明文多读者面**。理由: board 是明文落盘多读者面,**G2 状态词闸与 A3 凭据形态闸只挡形态、挡不住人手误投**;一旦把 board 给到凭据面,一次误投就是明文落盘 + 多读者扩散。
- **判据形(可机读)**: 新增面挂 board 前先答三问;任一问命中「凭据面」即拒,不进入评估。
- **同族**: #102(`channel/wrong_face_two_ways`:通道选对面)、#105(`gui_ops/host_session_binding`:GUI 绑定人侧)、#93(知识账 ≠ 注入面)。
- **status**: active · observed_at=2026-12-09

### 补记(#106 owner 覆盖 · 2026-12-09)
- **事实**: owner 2026-12-09 终裁 —— **每个子 agent 都配全套 board 工具,十五面全挂**(tools + hooks + instructions 三件套);此前「第二批只加 observer / gatekeeper / builder 三面」与「keysmith 凭据面永不挂明文多读者面」两条裁被本条**覆盖**。
- **本判据的状态变更**: `#106` 由「装配否决判据」降为**风险记录** —— 保留在账,但**不再作装配否决**;风险与缓解照旧成立(board 是明文落盘多读者面,G2 状态词闸 / A3 凭据形态闸**只挡形态、不挡人手误投**)⇒ 风险面靠**闸门 + 派单纪律**守,**不靠不发工具守**。
- **同族**: #102(通道选对面)、#105(GUI 人侧绑定)、#93(知识账 ≠ 注入面)。
- **不改动**: `#106` 正文按 append-only 保留原样,状态变更以本补记为准;本轮未动 `cases` 字段 / 索引 / 路由表 / yaml(整批收口另批)。

### 107. `test/false_green_hides_semantic_drift`
- **现象(2026-12-09 实证,owner 裁)**: 装配面语义变了(observer 从「零写面」变成持 board 写能力),而静态门仍绿 —— 因为门只断言「某些**禁名**不在场」,而新工具的**名字不在禁名表里**;绿灯掩盖了语义漂移。
- **规则**: 判据 / 裁定变更时,**测试要跟着裁定改形**:从「负控断言(某几个禁名不在)」改成「**正控断言(该有的恰好在,且数量 / 面集明确)**」。凡是「新加的东西不在旧禁名表里」这种结构,一律要补一条**显式允许项 + 理由**,否则就绿得毫无信息量 —— 同一片绿同时兼容「旧状态」「新状态」「任何没被点名的漂移」,三者不可区分。
- **判据形(可机读)**: 每次改装配面,问三句 —— ①这次变更是「加能力」还是「改纪律」?②现有绿灯能区分新状态和旧状态吗(**把新状态造出来,门会不会红**)?③不能区分就改成**正面列举式断言 + 一条显式允许项**。
- **与 #71 的分界**: #71 管「静态名单要按实体回扫」(名单条目 × 现存实体双向差集);本条管**断言的极性** —— 负控式断言即便名单回扫干净,也表达不出「该有的有没有」,回扫补不上极性错误。
- **同族**: #82(只验一侧不算证)、#93(知识账 ≠ 注入面)、#94(诊断须匹配现场实况)。
- **status**: active · observed_at=2026-12-09

### 108. `verify/tool_stub_exit_zero`
- **现象(2026-12-09 实证,首个案例)**: `npx tsc --version` 在本机落到**占位包**,打印 `This is not the tsc command you are looking for`,**仍然 exit 0** ⇒ 验证门「跑了但没验」,绿灯毫无信息量。同日多条「npx tsc exit 0」的记录因此全部作废(改用 `app/node_modules/.bin/tsc` 后真值 exit 0,且造一条必错样本 exit 1 完成灵敏度自证)。
- **规则**: 验证命令**只许用仓内 bin**(`app/node_modules/.bin/<tool>`)或明确绝对路径;**每类验证工具在一台机器上第一次用时,先做两条自证**:①`--version` 输出与预期实现一致(真版本号);②造一条**必错样本**看 exit ≠ 0。两条都过才算「验证门已武装」。
- **判据形(可机读)**: `<bin> --version` 含真实版本号 + 必错样本 exit≠0,两条同时成立。
- **同族**: #82(`verify/negative_control_must_be_shown_sensitive`:只验一侧不算证)、#107(`test/false_green_hides_semantic_drift`:假绿掩盖语义漂移)、#94(`platform/diagnosis_must_match_field_reality`:诊断须匹配现场实况)。**本条比它们更底层**:前几条假设「工具真的运行了」,本条打的是「连运行都不成立」。
- **status**: active · observed_at=2026-12-09

### 109. `verify/test_count_by_execution_not_grep`
- **现象(2026-12-09 实证)**: 同一棵树,运行值 **117**、行首 `grep -c 'test('` **105** —— 差 12,全部来自 `endpoints-fallback.test.ts` 的**循环内动态生成**用例。任何文本计数对这类文件**稳定少算**,且少算量随数据驱动用例数线性变化。
- **规则**: 测试总数**只认运行值**(`node --test` 的 `ℹ tests N`);文本计数(`grep -c`)只能用于**定位「哪个文件增了」**,不能用来报总数,也不能用来跨时间点做基线对比。
- **判据形(可机读)**: 报测试总数必须附「运行命令原文 + `tests N` 输出」;凡只给数字不给命令形的转述,不进批件(转述要溯源)。
- **同族**: #82(`verify/negative_control_must_be_shown_sensitive`:只验一侧不算证)、#108(`verify/tool_stub_exit_zero`:同批 —— 同样打「门是否真的验了」)、#51(`verify/verified_label_needs_object_in_same_sentence`:转述他人结论须同句带对象)与 #54(`platform/error_anchor_needs_lib_and_version`:转述须带库名+版本+行号)—— 后两条即「转述/自报不可信」族在本账的落点(批件原写「#108 族」,#108 已由同批件 1 占用,故按签名落指)。
- **status**: active · observed_at=2026-12-09

### v52(librarian,响应 root 判例账收口单·2026-12-09):判例账终态 109 条

- **本圈收口**:判例账终态 **109 条** —— 标题编号(`## N.` / `### N.`)编号集覆盖 **1..109 连续无洞**(程序内提取:个数 109 / 最大值 109 / 缺号集合为空 / 无重号)。
- **frontmatter 校正**:`cases` 由 **105** 校正为 **109**;原值 105 与正文既有 109 条不一致,属陈旧计数,本轮只改这一字段,frontmatter 其余字段逐字保持。
- **本圈关联**:面名改名批 R1(`review` → `verifier`)与批 3(十五面新名)已在账内落定;本条不改动任何既有条目的面名写法与正文。
- **正文纪律**:既有条目正文 **一字未动**(append-only;本条为纯追加,不做原地改写)。

## pitfalls 沿革(自 incident-lessons 迁入)

真值仍以 `agent/lib/pitfalls.ts` 的 SEEDS 字段为准,本表仅为账。

| signature | 收编日期 | 状态 | 锚点 |
|---|---|---|---|
| `hc_file_read/not_found` | 2026-12-08 | 已撤钉(pinned:false · 观察期至约 2026-12-22) | §6 |
| `remote_target/discipline` | 2026-12-08 | 已撤钉(pinned:false · 观察期至约 2026-12-22) | §6 |
| `bind_change/upstream_enum` | 2026-12-08 | 已撤钉(pinned:false · 观察期至约 2026-12-22) | §2 / §8 |
| `port_rule/proto_enum` | 2026-12-08 | 已撤钉(pinned:false · 观察期至约 2026-12-22) | §4 / 公理节 |
| `path/stale_mirror` | 2026-12-08 | 已撤钉(pinned:false · 观察期至约 2026-12-23) | §6 |
| `patch_path/rebase` | 2026-12-08 | 已撤钉(pinned:false · 观察期至约 2026-12-23) | §8 |
| `infisical/copy_not_source` | — | 已撤钉(pinned:false,仅留计数) | §7 |
| `mask/sed_silent_fail` | 2026-12-09 | pinned(判例 A 节四条齐) | 判例 A |
| `inject/otlp_vs_json_auth` | 2026-12-09 | pinned(判例 B 节四条齐) | 判例 B |

观察期内若复发或出现新 case 合并(`recordFailure` 使该条 `count+1`)→ 回滚 `pinned: true`;满 2 周无复发才从 SEEDS 移除,只在正文 + 本表留账。

### 110. `leak/severity_by_exposure_domain`

**status=`active` · observed_at=2026-12-09**

**来源**: owner 裁定 2026-12-09(当日凭据盘点中的外泄事故分级)

**入账**: 2026-12-09 入账

**适用**: 一切凭据泄露事故的严重级定级;一切按「泄露了几个值」排处置优先级的场合

**规则**: **凭据泄露的严重级按「暴露域」分级,不按「泄露了几个值」分级。内网域 = 记录 + 可选轮换;外网/云域 = 必轮换 + 逐端行为验。**

**判暴露域的口径(缺一不判)**: **不看键住在哪个库,看该键的消费者是否出公网**;证据三件 = ①容器 netns 的 `ss -tan` established 目标段(公网/内网/tailnet)②上游 `base-url`③该服务域名的公网解析结果。

**推论**: 凡新增一个外网/云域消费面(新 provider key / 新公网 API / 新边缘反代),该键**自动进必轮清单**;纯内网键即使泄露也只记录(轮换可选)。

**反例(本轮实弹)**: 10 组分属 10 个内网服务的入站凭据即使明文入日志,owner 裁定**不轮换**;而真正出公网的 `GITHUB_PAT` / overcast 三组 provider api-key **根本没进泄露面** —— 说明「按值数量判严重级」会把这两类判反。

**同族**: #91(内网 / 不暴露本身是要被检验的断言)、#50(暴露面结论须由结构事实 + 负对照承担)、#77(轮换清单按值反查全部落点)。


### 111. `verify/count_shortfall_take_actual`

**status=`active` · observed_at=2026-12-09**

**来源**: 2026-12-09 凭据盘点交付复核

**入账**: 2026-12-09 入账

**适用**: 一切「验收断言写的计数」与「载荷实际」不符的场合;一切计数类验收项的设计与复核

**规则**: **验收断言写的计数与载荷实际不符时,按实际值收,并按「判据笔误」记录;绝不为凑数在文档里补第三处引用。**

**正确处置形**: 执行面(子 agent)发现 `grep -c` 实测 2 < 派单要求 3 时,**停手上报并给出该字符串的真实出现位置**,不得自行补一处来满足断言。

**反面形**: 为满足「≥3」而在正文里硬塞一处同名引用 —— 这会让验收锚点从「事实核对」退化成「迎合断言」,且污染后续 grep 类断言的可信度。

**推论**: 派单侧的计数类验收项应写成「≥N 且给出全部出现位置」,而不是只给一个数字;数字与载荷冲突时以载荷事实为真源。

**同族**: #104(清单类引用须带出处,照不出即停手上报)、#109(总数只认运行值,文本计数只能定位)、#60(沿革与实体集合双证)。

### 112. `http/401_not_handler_proof`

**status=`active` · observed_at=2026-12-09**

**来源**: 2026-12-09 openobserve 域名线取证(orchestrator 自曝,owner 采纳入账)

**入账**: 2026-12-09(librarian 代录入,纯 append)

**适用**: 一切「catch-all 前置鉴权」命名空间里的路径 / handler 存在性判定;一切拿 401 / 403 当「通到应用层」证据的场合;一切反代后单进程多路由的探测设计

**规则**: **在「catch-all 前置鉴权」的命名空间里,401 不能证明路径 / handler 存在。**

**判据 / 正解三条**:

1. **负控先行**:拿一条必然不存在的路径打同前缀(如 `/api/__nope__`、`/__nope__`)。若它与目标路径**同状态码同响应体** ⇒ 该前缀是统一鉴权,401 对「是否存在」零信息量。
2. **能证与不能证要分开说**:响应体 sha256 逐字节相同 + `via: 1.1 Caddy` 只能证「域名被反代到同一应用进程」;**不能证**「该 handler 存在」。
3. **闭合靠分化**:带一次**最低权限凭据**(值走 stdin,不入 argv)看 401 是否变成非 401 / 404 分化;有 MCP 协议面的,直接打一次 `initialize` 看 200(本轮即以此闭合)。

**反例(本轮实弹)**:先按「401 ⇒ 通到应用层」下结论,被负控推翻;随后 owner 侧用 `POST initialize`(域名 / IP 双形均 200)才真正闭合。若不做负控,会把「整站鉴权」误当「路由命中」。

**同族指针**: `http/status_code_semantics`(批件注「若有」)+ `authz/status_code_blind`(认证类失败按文案归因,不按码猜)—— **两条本账内均无独立条目**(注入面有、账内未见,即 #103 记的反向缺口),故在此只作指针、不作落点;账内落地同族 = **#59** `cred/401_source_can_be_client_side`(401 先用日志对拍定出处,不按码猜侧)、**#82** `verify/negative_control_must_be_shown_sensitive`(负控须自证敏感)、**#97** `mcp/dcr_register_failure_is_client_state`(「哪一侧坏了」本身是断言)。

**备注(同批口径纠正,不单独立条)**: `/opt/edge/` 只在 **tc-hk** 存在;lan-linux / lan-linux2 的 Caddy 配置位是 **`/opt/fleet-proxy/Caddyfile`**(root:root 0644,世界可读,只是不在 home 树)。派单里带 `/opt/edge` 在两台 lan 机会**静默得空**(`grep` 回 rc=2 是路径缺失,不是无命中)。


### 113. `probe/matrix_per_path_per_layer`

**status=`active` · observed_at=2026-12-09**

**来源**: 2026-12-09 余账清理,`ch-mcp.ts.d3fend.cn` 探活取样

**入账**: 2026-12-09 入账

**适用**: 一切判「某域名的服务码 / 某路径的服务语义」的探活设计;一切拿登记注释与现网单点取样对拍的场合

**规则**: **单路径单层测一次不可归因**。判「某域名的服务码」必须做「**逐路径 × 逐层**」矩阵(0.5 反代 / 0.4 反代 / 应用直连),并分层看响应头判是谁发的。

**可复现锚(矩阵三行码一致)**: `/mcp` → **401 / 401 / 401**;`/` → **404 / 404 / 404**。三行 = 0.5 反代 / 0.4 反代 / 应用直连;逐层看头:`/mcp` 是应用 Bearer 中间件(`www-authenticate: Bearer`),`/` 是应用无该路由(`server: uvicorn`)。

**反例(今日实弹)**: `ch-mcp.ts.d3fend.cn` 我按 `/` 测到 404,与登记注释写的 401 不符,差点判「登记与现网偏离」;补矩阵后发现 `/mcp` → 401、`/` → 404,三层码完全一致 ⇒ **注释没错,是取样路径不同**。

**附带**: **探活必带 SNI**(`curl --resolve` 或 `-k --connect-to`);不带 SNI 打 https 会得 `000`(`tlsv1 alert internal error`),那是**探法缺 SNI**,不是链路故障。

**同族**: #112(`http/401_not_handler_proof`:同一命名空间里的码不证 handler 存在)、#48(`verify/four_tuple_before_fault_claim`:观测须带限定条件)、#59(`cred/401_source_can_be_client_side`:401 先定位出处)、#50(`network/exposure_claim_needs_structure_and_negative_control`:负对照)。

### 114. `vault/sops_direct_read_not_viable`

**status=`active` · observed_at=2026-12-09**

**来源**: 2026-12-09 余账清理,读取本仓 `vault.yaml` 明文的取证

**入账**: 2026-12-09 入账

**适用**: 一切要读本仓 `vault.yaml` 明文的场合;一切判「解密报错 = 文件坏了 / 身份丢了 / 凭据失效」的场合;一切给 sops 类工具准备备份件的场合

**规则**: **本仓 `vault.yaml` 不能用 `sops -d` 直读** —— 带 `SOPS_AGE_KEY_FILE=~/.ccoe/app.key` 会报 `identity did not match any of the recipients`。机理:`app.key` 是 **AES 载体密钥**,age 身份由 ccoe CLI 自己托管(`identity.enc` + `app.key`,不在 sops 默认搜索路径)⇒ 这条报错是**工具面不匹配**,不是文件损坏、不是身份丢失。

**正解**: 走 CLI 解密面(`ccoe_cli` 的 `loadMasterToken()` / `secrets` 子命令),不自己拼 sops 参数与身份经。

**附带**: `*.bak-<ts>` 这类备份名会让 sops 按扩展名嗅探失败 ⇒ 备份要么带 `.yaml` 后缀,要么显式 `--input-type yaml`。

**同族**: #17(`probe/anchor_must_exist`:「是否持有」与「能否干活」分两层判)、#73(`probe/official_doc_boundary_is_first_gate`:正解机制已在时不要自造绕道)、#21(`backup/not_in_scan_tree`:文件名即语义,后缀会改变工具对它的处理)。

### 115. `archive/permissions_and_sha`

**status=`active` · observed_at=2026-12-09**

**来源**: 2026-12-09 余账清理,fleet-proxy 部署位历史件归档

**入账**: 2026-12-09 入账

**适用**: 一切把历史副本 / 暂存件从部署位清出的场合;一切「先留档再删」的动作设计;一切以部署位目录当台账取数源的场合

**规则**: 历史副本 / 暂存件归档 = **先 `mkdir` + 逐件 sha 留痕 → `mv`(禁通配 `rm`)→ 归档目录 700、封存包 600、`root:root` → 归档后逐件对拍**;归档位统一 `/srv/<service>/archive-<UTCts>/`,**不落部署位目录**。

**反例(今日实弹)**: 本轮 fleet-proxy 部署位堆了 **19 件**历史件(含 `Caddyfile.new` 暂存件里还留着已删站点的反代段)⇒ **台账读暂存件而非活配置,会得出「站点还在」的错判**。

**同族**: #8(`repo/backup_commit_pollution`)、#21(`backup/not_in_scan_tree`)(本条把「备份不进扫描面」推到部署位:归档位与部署位必须分离)、#71(`config/static_lists_rot_against_reality`:静态产物跟不上现实,暂存件被当现态)、#92(`config/repo_copy_silently_diverges_from_deployment`:真源判据,本条补第三份 —— 暂存件)。

### 116. `tool/jq_on_yaml_silent_zero`

**status=`active` · observed_at=2026-12-09**

**来源**: 2026-12-09 余账清理,判例账 / 术语表机读镜像的计数核对

**入账**: 2026-12-09 入账

**适用**: 一切拿 `jq` 读 yaml 产物、或读未知 schema 的 json 做计数 / 断言的场合;一切「脚本产出 0 条」的判读;一切派单里写「缺则回退」式验收式的场合

**规则**: **`jq` 只吃 JSON,拿它判 YAML 产物的计数会报 parse error 或被当成 0**;判据写法必须按**实际 schema**(`yq` 或仓内 yaml 解析),且**同一事实至少两处交叉核**。




**关联(本面台账)**: `[[tracking-librarian-ledger]]` 第 32 行(镜像重生退单)已记同一条 —— 派单验收式「顶层 `casesTotal` 缺则回退 families 长度」在该 schema 恒回 0,真实形 = `value.cases` 长度;本条是把那条现场经验升为**可复用判据**。

**同族**: #109(`verify/test_count_by_execution_not_grep`:总数只认运行值,文本计数只能定位)、#111(`verify/count_shortfall_take_actual`:计数与载荷不符按实际值收)、#47(`librarian/tool_return_shape_guard`:工具返回形态不可假设)、#94(`platform/diagnosis_must_match_field_reality`:诊断须匹配现场实况)。

### 117. `stat/symlink_mode_false_alarm`

**status=`active` · observed_at=2026-12-09**

**来源**: 2026-12-09 凭据盘点(真因:软链自身模式被当成权限越界)

**入账**: 2026-12-09 入账

**适用**: 一切按 `ls -l` / `stat` 读到的模式位判文件权限的场合;一切符号链接充当凭据文件 / 密钥落点的盘查;一切要给「权限越界」开待决策条的场合

**规则**: **判文件权限必须先 `stat -L`(跟到真文件)**。Linux 符号链接自身模式恒为 `lrwxrwxrwx(777)`,且 `chmod` 会穿透作用到目标 ⇒ 把链接的 777 当「权限越界」是假告警,照它去「修」会**改错对象**。

**反例(今日实弹)**: 凭据盘点把 `lan-pve:/root/.ssh/authorized_keys` 与 `lan-linux:id_ed25519_omc_fleet` 报为 777 高危;`stat -L` 实为软链,真文件均 **600**。该两条**已从待决策撤出**。

**同族**: #48(`verify/four_tuple_before_fault_claim`:观测须带限定条件 —— 本条补「读的是哪一层」)、#94(`platform/diagnosis_must_match_field_reality`:诊断须匹配现场实况)、#112(`http/401_not_handler_proof`:同一目标的不同层次会给出误导信号)。

### 118. `vault/cli_write_collapses_multi_recipients`

**status=`active` · observed_at=2026-12-09**

**来源**: 2026-12-09 age 补链收口后的写面盘查(rotate 记录见 [[tracking-librarian-ledger]] 第 37 行)

**入账**: 2026-12-09 入账

**适用**: 一切「先扩收件人 / 先改元数据、后由 CLI 写库」的金库改造;一切判「多接收者已到位」的验收;一切 CLI 写点与 sops 元数据分离的封装

**规则**: **本仓 ccoe CLI 的金库写点全部是单 `--age`**(`ccoe_cli/src/lib/vault.ts:402`、`grant.ts:88`、`agentconfig.ts:220`、`agentenv.ts:76`)⇒ 一旦用 rotate 把收件人扩到多枚,**任何一次 `ccoe secrets set` 都会把整库重加密回单收件人**(另几枚失去解密权)。这是「看似修好了、下一次写入静默退回」的典型。

**锚校正**: 批件写 `lib/<file>.ts`,真身 = `ccoe_cli/src/lib/<file>.ts`;四个行号逐条实测一致(vault.ts:402 / grant.ts:88 / agentconfig.ts:220 / agentenv.ts:76),`--age` 单枚形在原行可见。

**现状证据**: `~/.ccoe/vault.yaml` 元数据 recipients = **3**(今日 rotate 产物),而 CLI 侧**无多接收者写面**。

**配套**: `saveVaultEntries` 里 `delete merged.recipient`(`ccoe_cli/src/lib/vault.ts:367`)⇒ 顶层明文 `recipient:` 文档键**无法通过 CLI 更新**(写入被静默丢弃),其值仍是单枚旧公钥。

**可复现锚(只读)**: `grep -c '^          recipient: age1' ~/.ccoe/vault.yaml` → **3**;该文件 `recipient: age1` 总 **4** 行 = 3 条元数据 + 1 条顶层明文 leaf ⇒ **别用全文件计数判 recipients**(与台账第 41 行③同口径)。

**防线(未实施,待立项)**: ①`writeVaultTree` 支持多 `--age`(读现有元数据逐个给);或 ②set 前加闸「元数据 recipients ≠ 1 时拒绝整库重写」。

**同族**: #64(`config/two_copies_must_diverge`:同一能力分两处实现必然分叉)、#71(`config/static_lists_rot_against_reality`:元数据与写面互不跟随)、#77(`cred/rotate_then_find_is_self_inflicted_outage`:轮换只改了元数据面的同类)、#95(`deploy/live_process_may_run_code_older_than_your_edit`:改的那份 ≠ 跑的那份)。

### 119. `obs/no_delete_org_api_and_name_collision`

**status=`active` · observed_at=2026-12-09**

**来源**: 2026-12-09 OpenObserve v1.2.0 空 org 清理取证

**入账**: 2026-12-09 入账

**适用**: 一切「删 org / 删租户」的操作设计与派单;一切按**显示名**在面板或 API 里选对象的场合;一切「API 不支持 ⇒ 去绕 DB / UI 私有接口」的取舍

**规则**: **OpenObserve v1.2.0 没有删 org 的 HTTP 入口** —— `/api-doc/openapi.json` 无该 path;`DELETE /api/organizations` → **405**;`DELETE /api/organizations/<bogus>` 与野路径**同形 404** ⇒ 空 org 清不掉,别去绕 DB / UI 私有接口。

**附带高危点**: 该实例里 **11 个随机 ID 空 org 中有 8 个的显示名与在役 org 同名**(`rdg_telemetry` / `pve_mcp` / `harness_call` / `vuln_db_server` / `gh_mcp` / `llm_telemetry` / `cc_telemetry` / `eve_telemetry`)—— OO 路由按 **identifier** 走,但**按名字操作(含面板手工点选)极易打到在役 org** ⇒ 任何 org 级写动作必须**按 identifier 精准点名**。

**同族**: #23(`blind-trust/tool/exit0_and_name_collision`:名字类判据会撞名)、#73(`probe/official_doc_boundary_is_first_gate`:官方文档边界是判死的第一道闸)、#112(`http/401_not_handler_proof`:野路径与真路径同形 ⇒ 码不证 handler 存在)、#22(`probe/search_surface_false_negative`:空/同形不构成存在性结论)。

### 120. `verify/preflight_container_before_prod_change`

**status=`active`** · observed_at=2026-12-10 · family=`变更前置验收`

**适用**: 一切 headscale(policy / config)改动;一切「校验器能跑但不确定它校了什么」的上线前验收;一切中控级配置(改错即全舰队掉线)的变更形

**规则**: 任何 headscale(policy/config)改动,先备份 → 起一次性容器(`headscale/headscale:<与生产同版本>`,`--network none` + tmpfs 空库 + 生产配置目录**只读**挂载)→ 用容器内真实 `--help` 找到的校验入口跑 → **生产文件 sha256 前后比对**证明零触碰 → 全过才推生产 → 推后验活 → 失败即回滚。

**实证来源**: 容器输出原文 + 2026-12-10 两役

1) **policy 候选 v2**:昨版 broken 的失败点被**精确复现** —— `Error: parsing policy file: parsing policy: tag not found: "tag:aliyun"`(exit 1);候选 `Policy is valid`(exit 0)。证明校验台**不假绿**。

2) **config.yaml 候选**(想在 dns 段加 `extra_records`):容器验直接 exit 1 —— `FTL fatal config error: dns.extra_records and dns.extra_records_path are mutually exclusive. Please remove one of them from your config file`。若直接改生产,headscale 立刻起不来 —— **容器验挡下一次启动级事故**。

**校验台边界(必须一起记,否则下次会误信)**:`headscale policy check` 只校语法 / 结构 / tag 定义,**不校 owner 用户是否存在**(实测写不存在用户 `ghost@` 也回 `Policy is valid`);0.29.8 对 config **未知字段不严格**(静默忽略)⇒ **「没报错」不能证明字段受支持**,要么看语义校验(如上面的互斥错误),要么在二进制里 grep 字面量。

**同族**: #66(`verify/failure_needs_zero_side_effect_proof`:sha256 前后对拍即该纪律的正面用法)、#82(`verify/negative_control_must_be_shown_sensitive`:昨版 broken 就是「负控能红」的样本)、#37(`verify/empty_glob_silent_pass`:校验器空转也是空集绿)。

### 121. `policy/tagged_device_not_covered_by_autogroup_self`

**status=`active`** · observed_at=2026-12-10 · family=`headscale policy`

**适用**: 一切打 tag 的变更;一切「端口通、服务在,但 SSH / ACL 被拒」的排障;一切 policy 里靠 `autogroup:self` 兜底的权限设计

**语义**: `autogroup:self` **只覆盖用户自有设备,不适用于 tagged 设备**。实证来源:**官方 policy-syntax 文档明写**。

**实证(客户端 / 服务端输出)**: `ali-bj` 打上 `tag:aliyun` 后,`root@100.64.0.13` 立刻被拒 `tailnet policy does not permit SSH`(端口可达、SSH 服务在跑,纯 policy 侧)。

**修法**: policy ssh 段补一条 `{ "action":"accept", "src":["autogroup:member"], "dst":["tag:aliyun"], "users":["root"] }`(`users` 严格收窄,**不顺手加 `autogroup:nonroot`**)。

**判据(不只是「通了就行」)**: 补完实测 —— `root` 通(exit 0)、`ubuntu@` **仍拒(exit 255)** ⇒ 「**放行面被精确控制**」本身也是一条判据。

**推论**: 任何「打 tag」变更都要预判三件事 —— SSH 策略覆盖、ACL 归属、以及该 tag 上挂的 `nodeAttrs` 会下发给谁。

**同族**: #107(`test/false_green_hides_semantic_drift`:只验通不验面、结论无信息量)、#82(负控须自证敏感 —— 此处的 `ubuntu@` exit 255 就是那条负控)。

### 122. `policy/nodeattrs_attr_name_needs_client_proof`

**status=`active`** · observed_at=2026-12-10 · family=`headscale policy`

**适用**: 一切 `nodeAttrs` / attr 名的落地;一切「校验器回 valid」就以为生效的场合;一切与 tailscale CGNAT drop 规则相关的网络排障

**目标**: 让阿里云节点不再被 tailscale 的 CGNAT drop 规则吃掉 `100.100.0.0/16`(阿里云 VPC 内网 DNS `100.100.2.136`)。

**落地链**: policy 里 `"tagOwners": {"tag:aliyun": ["ray@"]}`(**owner 写法实测**:裸用户名 `ray`、`user:ray`、`autogroup:admin` 全被拒 invalid owner format;`ray@` 通过)+ `"nodeAttrs": [{"target":["tag:aliyun"], "attr":["disable-linux-cgnat-drop-rule"]}]`。

**判据(客户端侧,唯一可信)**:
1. ts-input 里原 `iifname != "tailscale0" ip saddr 100.64.0.0/10 drop`(**handle 53**)→ 实测变 `return`(**handle 56**);
2. `tailscale status --json` 的 Capabilities / CapMap 里出现 `disable-linux-cgnat-drop-rule`;
3. 端到端:`dig @100.100.2.136` 0ms 成功、metadata 200、到 tc-bj 22 通、return 规则计数随查询递增。

**附带(排障方法学)**: `100.100.2.136:443` 曾被当成「出网被墙」的证据;跨三机实测(该机 / 腾讯云 tc-bj / 局域网 lan-linux)**443/80 全超时、仅 53 通** ⇒ 它就是 VPC 内网 DNS 端点,**没有 443 监听面**。教训:**别拿业务端口假设当连通性判据;同目标多端口 + 多机视角交叉,能一眼分开「对端无服务」与「本机被拦」**。

**同族**: #113(`probe/matrix_per_path_per_layer`:逐路径逐层矩阵同根)、#48(`verify/four_tuple_before_fault_claim`:四元限定)、#120(同批「校验器回 valid 不等于生效」的另一半)。

### 补记(#102 · notes 开关验证法 · 2026-12-10)

- **挂载说明**: 本条并入 `#102 channel/wrong_face_two_ways` 的「已排除的伪因」一节 —— 那里只记了「把通道选错归因到 notes 配置态会白查一轮」,**没给正向验证法**;本补记补上正向判据,**不新开平行条目**。
- **事实(2026-12-10 今早,owner 做配置验证)**: owner 发来一句 `ping: notes 配置测试——如果你收到的是这句原文(无 <hc> 标签外壳),直接回「notes-off 生效」`;commander 收到的确实是**裸原文、无外壳包裹**,回了 `notes-off 生效`。
- **可复用结论(记为 #102 该族的正向判据)**: 该类 notes / 注入开关的验证法 = **观察消息是否带注入外壳(hc 标签)**,而不是去读配置值或看进程参数;**「收到原文 = notes-off 生效」**。
- **与 #102 原文的分工**: 原文说的是「不要去 `config.toml` 里找 notes 键(那里没有)」;本补记说的是「不要读配置,读**消息形态**」—— 两条合起来 = notes 开关**只能从注入面验证**,配置面与进程参数面都不是判据。
- **同族**: #107(判据要有信息量:裸原文 vs 带外壳是唯一可分辨的两态)、#94(诊断须匹配现场实况 —— 现场是消息本体)、#93(知识账 ≠ 注入面)。

### 123. `verify/http_200_is_not_content_green`

**status=`active`** · observed_at=2026-12-10 · family=`验收口径/假绿` · endorsed_by=`owner(2026-12-10 批)`

**适用**: 一切「容器 Up + 端口通 + curl 200」就判部署成功的验收;一切静态站 / 资产端点 / 反代后的首个冒烟测试;一切「工件已生成」与「服务在跑的那份」可能不是同一份的场合

**场景(2026-12-10 实测)**: Pier 面板部署 `pier-map` stack(资产 MAP 静态站)。容器起来、端口通、`curl` 回 200,但**页面内容是 Caddy 镜像欢迎页**、**资产 JSON 是 404**。

**实证来源(命令 / 输出原文照抄,不改写)**

1. **工件与在跑的不是同一份** —— 面板里实际落库的 `services.compose_content` 只有 **310B**(sha256 `5dbeae63ae81b27ca8d071df6cc43fee93262698894ea487143f47d6e2d7643d`);而我们准备的终版是 **2991B**,精简版 **730B**(sha256 `f73454e4e88dde7d408ebea8b42ffe38155fd32cb6882ea4db45e2e4f74daf1d`)。⇒ **「工件已备好」不等于「面板里跑的是它」**。
2. **310B 那份的内容** —— 有 `image: caddy:2-alpine`、有挂载 `/opt/pier/data/pier-map:/srv:ro`,但**没有 `command`**(`caddy file-server --root /srv`)、**没有 healthcheck**。
3. **结果三连(原文)**
   - `curl -sS -o /dev/null -w '%{http_code}' http://127.0.0.1:8099/` → **200**
   - `curl -sS http://127.0.0.1:8099/ | head -c 60` → `<!DOCTYPE html><html><head><title>Caddy works!</title>`
   - `curl ... /asset-map.json` → **404**;而 `docker exec pier-map ls /srv` → `asset-map.json  index.html`(**载荷确实挂上了,只是 caddy 没往 /srv serve**)
4. **修法** —— 补 `command: ["caddy","file-server","--root","/srv","--listen",":80"]` + healthcheck(打 `http://127.0.0.1/asset-map.json`)+ 端口改 `0.0.0.0:8099:80`;重建后 `:8099/asset-map.json` = **200 / 9698B / `"schema": "ccoe.asset-map/v1"`**,首页 = 我们自己的 `<title>ccoe 资产 MAP</title>`。
5. **反例对照(必须一起记)** —— 同一条 `--resolve` 打不存在的 Host `nope.ts.d3fend.cn` → **418** ⇒ 证明那个 200 **不是 catchall 兜底给的**。

**实测 / 推断分栏**

| 项 | 归类 | 依据 |
|---|---|---|
| 310B ≠ 终版 2991B ≠ 精简版 730B | **实测** | 两条 sha256 + 三个字节数原文 |
| `:8099/` 回 200 而页面是 `Caddy works!` | **实测** | 两条 curl 原文 |
| `/asset-map.json` 404 而 `/srv` 里文件在 | **实测** | curl 404 + `docker exec ls` 原文 |
| 修后 200/9698B/schema 命中 | **实测** | 端点原文 |
| `nope.ts.dniend.cn` → 418(非 catchall) | **实测** | 反例命令原文 |
| 「镜像默认 Caddyfile 的 root 是 `/usr/share/caddy`,所以 200 是镜像自理、不是我们的站点」 | **推断(机理)** | 由「404 + `/srv` 有文件 + 首页是我们不认识的标题」反推;未贴镜像内 Caddyfile 原文,未 `ss`/抓包 |
| 「healthcheck 打 `/asset-map.json` 才抓到这类假绿」 | **推断(设计意图)** | 修法里已落,但本单未给 healthcheck 失败态的实测样本 |

**规则(可复用结论)**

1. **验收必须打内容判据**(关键字段 / schema / 页标题),**不能只看状态码**。状态码证明「有东西在听」,不证明「听的是我们要的那份」。
2. 凡「容器 Up + 端口 200」就宣布成功的,**必须补一条内容断言 + 一条反例对照**(打一个必不存在的 Host,证明 200 不是兜底给的;与 #50 / #82 同一纪律:负控须自证敏感)。
3. **工件 ≠ 在跑的那份**:面板落库内容要**按体积/哈希回读一次**,而不是信任「我提交过」。310B vs 2991B 这种量级差,**是部署面在读错源的信号**,不是排版问题。
4. 静态站类 stack 的最小装配三件:`command`(指定 root/listen)、`healthcheck`(打**内容端点**不是根路径)、发布绑 `0.0.0.0`(见 #124)。缺 command 时镜像会自serve,于是**默认页把 404 掩盖成 200** —— 这是本条最毒的地方:失败长相与成功完全一致。

**同族**: #92(`config/repo_copy_silently_diverges_from_deployment`:仓内副本 ≠ 部署位,出现「轮换成功但没切」的假绿)、#95(`deploy/live_process_may_run_code_older_than_your_edit`:改的那份 ≠ 跑的那份)、#23(`blind-trust/tool/exit0_and_name_collision`:exit 0 不等于成功,「假绿比失败毒」)、#108(`verify/tool_stub_exit_zero`:占位包 exit 0)、#107(`test/false_green_hides_semantic_drift`:绿灯兼容一切不可区分态)。

**关联线索(只引用不展开)**: `herdr-ccoe/runbook-headscale-change.md` 的四关纪律与本条「内容判据」同族 —— 都是「校验器/冒烟绿了」不构成「目标态成立」。

### 124. `network/loopback_publish_unreachable_from_bridge`

**status=`active`** · observed_at=2026-12-10 · family=`docker 网络可达性` · endorsed_by=`owner(2026-12-10 批)`

**适用**: 容器 → 容器(反代 → 上游)的连通设计;一切用 `127.0.0.1:<port>:<port>` 发布端口的场合;一切「上游写 `host.docker.internal`」的默认写法;一切「看起来合理」的连通性假设

**场景**: 同机 `edge-traefik`(容器,反代)要访问被 `127.0.0.1:8099->80` 发布的容器。下表全部在 **edge-traefik 容器内真跑**,非推演。

**实证来源(容器内实测原表)**

| 上游候选 | 实测 |
|---|---|
| `http://host.docker.internal:8099/` | `wget: bad address`(该容器 `ExtraHosts` 为空,根本没有 host-gateway 别名) |
| `http://172.17.0.1:8099/` | Connection refused |
| `http://192.168.112.1:8099/`(pier-net 网关=宿主) | Connection refused |
| `http://100.64.0.4:8099/` | Connection refused(宿主机侧 `curl` 亦 **000**) |
| `http://pier-map:80/`(同 pier-net) | **HTTP/1.1 200 OK** ✅ |
| `http://192.168.112.3:80/` | **200** ✅ |

**网络事实(实测)**: 该容器网络是 `pier-net`(192.168.112.0/24,`edge-traefik` .2、`pier-map` .3),容器名互访本来就通。

**实测 / 推断分栏**

| 项 | 归类 | 依据 |
|---|---|---|
| 四条走宿主侧地址的候选全部失败(bad address / refused ×3) | **实测** | 容器内 `wget` / 宿主侧 `curl` 原文 |
| 两条走容器网络地址(容器名 / 容器 IP)的候选 200 | **实测** | 原文 `HTTP/1.1 200 OK` |
| `host.docker.internal` 在本容器不可解析 | **实测** | `wget: bad address` + `ExtraHosts` 为空 |
| 「`127.0.0.1:8099` 只监听宿主 loopback,容器侧看到的网关 IP 是宿主在网桥上的地址,打不到宿主 127.0.0.1 的监听面」 | **推断(机理)** | 由「宿主侧 `curl` 000 + 容器侧三地址 refused」反向归纳;未贴 `ss -ltnp` 监听面快照、未抓包。结论方向与实测一致,但**机理这一步是推的** |

**规则(可复用结论)**

1. **容器间互访不能用宿主 loopback 绑定**:要么发布绑 `0.0.0.0` 走宿主 IP,要么走同网络容器名(后者对重建上瘾:容器被 redeploy 换网络/换 IP 就碎)。
2. **「上游写 host.docker.internal」在 loopback 发布下是物理不通**,不是配置问题 —— 且该别名**默认不存在**(`ExtraHosts` 为空即 `bad address`),它不是 docker 自带的。
3. **「看起来合理」的连通性假设先证伪再落配置**:本案 owner 给的第一个候选(`host.docker.internal`)被实测否掉;同类假设(网关 IP 能打 loopback、`extra_hosts` 默认存在)必须**逐个真跑一遍**,比事后 debug 便宜。

**选路结论(采纳)**: 发布端改 `0.0.0.0:8099:80`,反代上游写 `http://100.64.0.4:8099` —— 与既有 **28 条路由同一种写法**(一致性优先于「更优雅」);**不用** `http://pier-map:80`,因为那会把路由绑死在 docker 网络拓扑上(#124 与 #71 同根:静态产物别绑死动态现实)。

**同族**: #48(`verify/four_tuple_before_fault_claim`:任何连通/认证结论须四元限定 —— 本条是它的**实例落点**,分歧正出在第 3 元「哪个地址:loopback / 容器网关 / 容器 IP / publish 口」;同一台机上四条观测各证各的连法,不是谁错了)、#50(`network/exposure_claim_needs_structure_and_negative_control`:暴露面与可达性要结构事实 + 负对照)、#91(`verify/internal_assumption_is_itself_a_claim_to_test`:「内网/到得了」不是背景知识而是待验断言)、#113(`probe/matrix_per_path_per_layer`:逐地址逐层矩阵)、#71(`config/static_lists_rot_against_reality`:绑死拓扑的静态选择会随实体变化腐烂)。

**关联线索(只引用不展开)**: `herdr-ccoe/runbook-headscale-change.md` 的四关纪律(容器预验 / 零触碰取证)与本条「先证伪再落配置」同一族 —— 都是把不可回滚的动作挡在实测之后。

**勘误(#123 · 2026-12-10,当场自查)**: #123 内部「实测/推断分栏」表中反例主机名误写为 `nope.ts.dniend.cn`,**正确形是 `nope.ts.d3fend.cn`**(与 #123 证据串第 5 条一致)。按沿革纪律不改原文正文,只补此行留痕;引用时以 `nope.ts.d3fend.cn` 为准。另:该反例的**宿主解析面未取证**——事实是「带 `--resolve` 强制指向时回 418」,不是「该名字在 DNS 里存在」;复现时勿拿「能 dig 到」当前提。

### 125. `network/public_dns_to_private_ip_is_fat_and_leak_surface`

**status=`active`** · observed_at=2026-12-10 · family=`DNS 唯一真源/泄漏面` · endorsed_by=`owner(2026-12-10 批)`

**入账**: 2026-12-10 入账(curator 代录,owner 已批;今日 domain-alignment 战役收口的一节)

**适用**: 一切 zone 内同时存在「公网记录」与「内网/tailnet 解析」两套来源的场合;一切记录值指向 RFC1918 / CGNAT 段的 DNS 盘点;一切「收敛为单一权威解析」的削赘肉动作;一切删记录后的验收设计

**场景(2026-12-10 实测)**: zone `d3fend.cn` 长期同时存在两套解析来源 —— ① 阿里云公网 A 记录(`<node>.ts.d3fend.cn` 等 **15 条**,值全是 `100.64.0.0/10` CGNAT/tailnet 地址);② headscale MagicDNS(`base_domain: ts.d3fend.cn`,peer 名自动注册 + `extra_records` 显式条 **25 条**)。owner 裁定收敛为**唯一真源 = MagicDNS**。

**赘肉的两条机理(实测支撑,不是推断)**

1. **公网不可路由**:A 值全部是 CGNAT 段(`100.64.0.4/.5/.8...`),公网任何解析器即便拿到也打不通;实测举例 `map.ts.d3fend.cn` 曾被 1.1.1.1 / 8.8.8.8 返回私段地址 —— 属于「能查到但连不上」,即泄漏面。
2. **双源漂移**:MagicDNS 对 `.ts.d3fend.cn` 是权威(peer 名 + extra_records),公网 A 只在客户端不走 tailnet 解析时才起作用;两边一旦不一致,排障会先怀疑网络,而真因是解析口径(例如 `getent hosts map.ts.d3fend.cn` 曾 `NO_DNS_RECORD`,而公网有 A —— 两套来源打架)。

**执行(可作为模板复用)**

1. 先只读全量盘点,把记录分三类:**A 类=待删**(`<x>.ts.d3fend.cn` 且 type=A)、**B 类=必保**(TXT,尤其 `_acme-challenge*`;CNAME/MX/NS/AAAA)、**C 类=保持但要报**(非 `.ts.` 子域 A:本例 `hs.d3fend.cn` / `desk` / `tc-bj` / `tc-hk` / `ali-bj` / `oob-server` / `pi-server` / `llm` 共 **8 条**)。
2. **边界守卫**:候选里若出现控制面/网关类名字(本例预设 `hs.ts.d3fend.cn` 属「先停下回报」集合),不许顺手删。实盘结果为 **0 命中** ⇒ 边界判断成立。
3. 逐条 delete(**一条一确认**),任一条失败即停并分开报已删/未删。
4. 删后**权威回读 + 前后 diff**:本例 **23 → 8**,净 **−15** 恰等于 A 类条数;B 类 **0→0**;C 类 **8 条** recordId/value 逐条一致**零变化**。
5. **双面验证**:公网侧 DoH(223.5.5.5 / 1.1.1.1)对 3 条抽样共 **6 次**查询全 `Status:3`(NXDOMAIN)且**无 Answer 段 ⇒ 无缓存残留**,不需要「待 TTL 过期」这类含糊话;tailnet 侧 MagicDNS 解析全通且**实链路正常**(`map.ts` **200**、`pier.ts` **303**)。
6. **证书通道自证**:DNS-01 走 TXT(`_acme-challenge*`,签发期临时存在),本次 TXT 存量 **0 → 0**、零触碰;`*_` 不能被误删。

**实测 / 推断分栏**

| 项 | 归类 | 依据 |
|---|---|---|
| 公网 A **15 条**、值全在 `100.64.0.0/10` | **实测** | 阿里云记录全量只读盘点的值(照抄) |
| MagicDNS 权威面 = peer 名自动注册 + `extra_records` **25 条** | **实测** | headscale config `base_domain: ts.d3fend.cn` + extra_records 条数 |
| `map.ts.d3fend.cn` 曾被 1.1.1.1 / 8.8.8.8 返回私段地址 | **实测** | 公网侧 DoH 查询原文 |
| `getent hosts map.ts.d3fend.cn` 曾 `NO_DNS_RECORD`,而公网有 A | **实测** | 客户端解析输出与公网记录并存 |
| 删除后 **23 → 8**、净 **−15**、B 类 **0→0**、C 类 8 条 recordId/value 零变化 | **实测** | 删前删后权威回读 diff |
| 6 次 DoH 查询全 `Status:3` 且**无 Answer 段** ⇒ 无缓存残留 | **实测** | DoH 响应原文(3 条 × 2 解析器) |
| tailnet 侧 `map.ts` **200** / `pier.ts` **303** | **实测** | 实链路请求原文 |
| TXT 存量 **0 → 0**(零触碰) | **实测** | 删前删后 B 类名单逐条对拍 |
| 「公网 A 只在客户端不走 tailnet 解析时才起作用」 | **推断(机理)** | 由「MagicDNS 为权威 + 公网 A 不可路由 + 客户端 `getent` 取不到」归纳;未做「关掉 MagicDNS 后公网 A 是否被消费」的对照实验 |
| 「新增域名只需 `extra_records` 加条 + 反代落路由,不再回公共 DNS 加 A」 | **结论(流程形,本单未复跑)** | 由收敛后的记录现状 + 既有反代路由写法推出;本单只做删,未做一次新域名新增实验 |

**规则(可复用结论)**

1. **公网 DNS 记录指向内网/私网/CGNAT 地址 = 纯赘肉 + 泄漏面**,且制造双源漂移;收敛为单一权威(MagicDNS)后,新增域名只需「`extra_records` 加条 + 反代落路由」,**不再回公共 DNS 加 A**。
2. **先问「这条记录谁在用、能不能路由」,再问「要不要留」** —— 与 #110 同族:不看有几条 A,看有没有任何公网解析器能路由到它。
3. **削赘肉三步不走捷径**:只读全量盘点分类 → 边界守卫(控制面/网关名先停下回报)→ 逐条删一条一确认;任一条失败即停,并**分开报已删/未删**,不许把半途当完成。
4. **反面提醒**:删的是**公网面**,不是内网解析;验收必须**双面各验一次**(公网 NXDOMAIN + tailnet 解析/实链路并行),否则容易把「公网已删」误报成「解析断了」。
5. **「无缓存残留」要有结构证据**:DoH 回 `Status:3` 且**无 Answer 段**才敢说无残留;只报「查不到」不足以区分「真 NXDOMAIN」与「解析器缓存空答」。
6. **必保类(B 类)零触碰要留证**:B 类 `0→0`、C 类 8 条 recordId/value 逐条一致 —— 删记录类动作的验收里,**未删项的不变性**与已删项的消失同等重要。

**同族**: #110(`leak/severity_by_exposure_domain`:按暴露域定级、不按值数量 —— 本条是它在 DNS 记录面的落点)、#65(`network/dns_hot_reload_window`:删记录后的窗口与换机复测;本条因 DoH 无 Answer 段而绕开该窗口问题)、#123(`verify/http_200_is_not_content_green`:单点绿不算证,须补内容判据 + 反例 —— 本条补的是第二面与未删项不变性)、#91(`verify/internal_assumption_is_itself_a_claim_to_test`:其「公网解析不到 ≠ 不可达」与本条「公网解析得到也 ≠ 可达」互为镜像)、#50(`network/exposure_claim_needs_structure_and_negative_control`:暴露面/可达性要结构事实 + 负对照)。

**关联线索(只引用不展开)**: 属 2026-12-10 domain-alignment 战役收口的一节;战役总账另条落账,不在本条内混记。

### 126. `tool/hc_run_has_no_env_flag_argv_eats_it`

**status=`active`** · observed_at=2026-12-10 · family=`hc 通道形` · 入账=2026-12-10(curator 代录,来源 commander 派单口述实测)

**适用**: 一切用 `hc run` 起进程并要注入 env 的场合;一切「命令行里出现 `--xxx` 却报 `cannot start "--xxx"`」的排障;一切把 `hc run` 与 `hc exec` 的参数面当成同一套的假设

**现象(实测，三轮逐字节相同)**: `hc run` **0.1.23** 的参数表只有 `--json` / `--name` / `--cwd` / `--on` / `--label` / `--parent` / `--no-parent` / `--no-notify` / `--outlive-parent` / `--rm` / `--keep` / `--bg` / `--timeout` —— **没有 `--env`**。写成 `hc run --bg --name X --cwd D --env K=V prog` 时,hc 把 `--env` 当成**可执行程序名** ⇒ `spawn_failed: cannot start "--env": No such file or directory (os error 2)`;三轮重试该错误串**逐字节相同**(说明是参数解析定型,不是偶发)。

**正解**: env 交给 `/usr/bin/env` 在**程序位之后**传 —— `hc run --bg --name X --cwd D /usr/bin/env K=V prog args`(实测 exit 0、env 打通)。

**判据形(可机读)**: ①先看 `hc run --help` 的参数表**有没有该选项**,不要在报错文本上猜;②报错是 `cannot start "<flag>"` 形 ⇒ 直接判「该 flag 被当成 argv[0]」,**不要**判成文件不存在 / 权限 / PATH 问题;③**`hc exec` 确实有 `--env`** —— 两命令参数面不同,凡说「hc 能不能注 env」必须点名是哪一条命令。

**由来**: 2026-12-10 Pier token 跨机金库战役:用 `hc run --bg --name … --cwd … --env …` 起录入台,三轮都是同一条 spawn_failed;改 `/usr/bin/env` 在程序位后传即通。

**同族**: #100(`tool/hc_run_is_a_template_launcher_not_a_shell`:同一条命令的「不是通用壳」性质)、#85(`hc_exec` 不默认转发 stdin:通道形差异先于命令内容)、#102(通道选对面)、#48(四元限定 —— 本条补「哪条命令」这一元)、#104(报错自带的形往往就是答案)。

---

### 127. `cred/vault_entry_station_needs_env_tty_and_tsx`

**status=`active`** · observed_at=2026-12-10 · family=`cred/录入面` · 入账=2026-12-10(curator 代录)

**适用**: 一切经 hc 通道起「人面录入台」的场合;一切复用 `scripts/vault-input-entry.ts` 类 TTY 隐藏录入脚本的场合;一切在 `.ts` 相对 import 上换用 `node --experimental-strip-types` 的尝试

**现象**: 录入台(`scripts/vault-input-entry.ts`,经 hc run 起 TTY 隐藏输入,值走 **0600 临时文件回传**、custodian 读后即焚)的依赖链是**三件套,缺一即失败**:①**env 正确传入**(经 `/usr/bin/env` 在程序位后传,见 #126);②**TTY**(`promptHidden` 要有 TTY);③**`npx tsx`**(**不能**用 `node --experimental-strip-types` —— 它不认 `.ts` 相对 import)。

**规则**: 这不是「脚本能不能跑」而是**执行面三条件**;派单必须三件写全,回执必须回报「走的是哪一形」。面型同 [[ccoe-agent/adr/adr-0004-vault-three-pillars]] 录入面四级梯队(级 1 TTY 隐藏录入 / 级 4 stdin 管道)。

**替代形(更省条件,推荐)**: 若只是要把**远端已有的值**搬进本机金库,不必起录入台 —— 走 `scripts/vault-import-stdin.ts`(stdin 单行 → `saveVaultEntries` 写本机 SOPS;零临时文件、零 argv、只回 `OK <key> <- NN chars`;带 `--dry-run`;短于 4 字符或含空白拒收)。该形**不需要 TTY**,也不需要人手在终端前。见 [[ccoe-agent/adr/adr-0011-cross-machine-vault-import]]。

**同族**: #126(同战役的通道形)、#85(stdin 转发须显式 `-i`,否则静默写 0 字节)、#76(`cred/temp_file_is_also_a_value_sink`:0600 + 即焚 + 核无残留)、#72(值不进输出面)、#114(`vault/sops_direct_read_not_viable`:走 CLI/库面,不自拼 sops 参数)。

---

### 补记(#95 · 2026-12-10): `.ts` 冷载 / `.md` 热载 —— 同仓两种生效面

**挂载说明**: 本条并入 #95 `deploy/live_process_may_run_code_older_than_your_edit`,**不新开平行条目** —— #95 已立「改完不重启就等于没改」,本补记只补**同仓内的文件类型分野**与**行为面证据链**,并给 #41 的装载面三类补一条 2026-12-10 实例。

**事实(2026-12-10,本 dev 实例)**: dev 进程 **12:44:52** 启动;commit **b9f049a 12:46:37** 落地;此后执行面连续**三轮**仍发**旧 argv**(含 `node --experimental-strip-types`),且仓内**无**含旧形态的构建产物 ⇒ 进程内模块**只在启动时加载一次**。结论:**改 `.ts` 必须重启 dev 才生效;`.md`(指令 / SKILL)仍即时生效**。

**判据形**: ①改 `.ts` 后判生效,取**行为面**(同一条派单是否仍复现旧 argv / 旧字符串),并**重复 ≥2 次**排除偶发;②**不要**把「进程启动时刻 vs 文件 mtime」当唯一判据 —— 该比法对 `.md` 会给出**假未生效**(#41 修正 / 补记#102 装载面按轮刷新),对 `.ts` 恰好给对也只是**巧合命中**,不是通用判据;③同一个仓里 `.md` 与 `.ts` 是**两种生效面**,判「生效没有」先分类文件类型(接 #41 三类装载面)。

**在役未生效修复(照此口径记账,勿当已修好)**: `vault_set` 的 `/usr/bin/env` 形态**已入库但需 dev 重启才活**;重启前任何人**不要再派 `vault_set` 弹浮层** —— owner 面前不会有窗口,派单只会空等超时。这条是「改的那份 ≠ 跑的那份」作用在**修复自身**上的落点。

**同族**: #95(本条母条)、#41(`load/three_face_loading_classes`:装载面三类)、补记(#102 装载面按轮刷新:mtime 不作判据)、#11(`load/ondemand_subagent_not_startup_fixed`:子面按需 spawn,与根会话长驻不同)。

### 128. `vault/status_single_line_is_not_recipient_set`

**status=`active`** · observed_at=2026-12-10 · family=`vault/取数面` · 入账=2026-12-10(curator 代录,commander 亲核可复现)

**适用**: 一切要判「金库/加密库有几个收件人」的场合;一切拿工具的**摘要/单行回显**当集合或计数用的场合;一切据此判「写路径安不安全」的场合

**现象(今日已踩)**: `vault_status` 对收件人只做**单行回显**(只报一枚,如 `recipient = age1wsgckl…`),据此写了「单收件人=现役事实」;亲核实测为 **3 枚**(`age1ezhu3…` / `age1kxhhr…` / `age1wsgck…`),`grep -c 'ENC\['` = **92**。错读数直接导致「写路径安全」的错结论 —— 实际是 3 枚 × 单 `--age` 写入器 = 整体写冻结。

**规则**: **集合类结论只能取集合面,不能取回显面**。①判收件人集合 = `grep -o 'age1[a-z0-9]*' ~/.ccoe/vault.yaml | sort -u | wc -l`(必须 `sort -u`:元数据行与 ENC 行会重复出现,全文件直接计数会多算);②数据键数 = `grep -c 'ENC\['`,与摘要的 `dataKeys` 对拍;**两个数都取到才能判写路径**(只取一个等于只看半边);③摘要面可以当**存在性/提示**(它确实提示了「有收件人」),但不能当**枚举**;

**判据形(可机读)**: 回执里报收件人数必须同时给「命令形 + 数字」;只给数字、或只引工具回显的,一律退回重取(接 #109 总数只认运行值 / #81 读数面不是指纹)。

**由來**: 2026-12-10 Pier token 战役:ADR-0011 初版据 `vault_status` 单行回显写「单收件人写是现役事实」,同日被 commander 亲核推翻(3 枚 + 写冻结);ADR 已按 §八 修订沿革改正,错读数保留可追溯。

**同族**: #81(长度不是指纹 —— 读数面本身不稳定)、#88(落点 ≠ 消费者:摘要 ≠ 集合)、#109(计数只认运行值)、#94(结构推不出实际值)、#112(单一信号被当成更强结论)、#60(沿革与实体集合双证)。

---

### 129. `vault/fail_closed_gate_is_load_bearing`

**status=`active`** · observed_at=2026-12-10 · family=`vault/写面闸门` · 入账=2026-12-10(curator 代录,commander 亲核)

**适用**: 一切「多收件人库 + 单收件人写入器」的库;一切 fail-closed 闸(写前拒写、启动前抱死)的评估与去留;一切「功能跑不通所以把闸删了」的取舍

**现象(今日实证)**: 单 `--age` 写入器遇到 3 枚收件人,若放行会**静默把 3 枚塌成 1 枚**(另两枚失去解密权,**且不报错**)。今日 `saveVaultEntries` 的前置闸 `countSopsAgeRecipients > 1` 直接抛 `VaultMultiRecipientWriteBlocked`,回执原文:「拒写:/Users/ray/.ccoe/vault.yaml 的 sops 元数据含 3 枚 age recipients,本写入形只有单个 --age;重写会把 3 枚塌回 1 枚且不报错(盘面未改)」⇒ **盘面零改动**。

**规则**: **fail-closed 闸是承重件,不是冗余**。①闸必须挡在**任何落盘之前**;②「闸有效」要两侧齐:被拦(期望失败)+ **盘面未改**(mtime/size/sha256 至少两件),只有一个只是「它喊了」(#66);③修「写不进去」的正道是**补写入器能力**(多 recipient 逐个重加密),**不是删闸 / 放宽闸 / 加白名单绕道**;④去留判据:删一个 fail-closed 闸前必须先答「谁在拦、拦的是哪个后果、删了后果由谁承担」——答不出就不许动;⑤闸与「在役未生效」是两条独立限制(写冻结 vs `.ts` 冷载),**不得互相归因**。

**判据形(可机读)**: ①闸的存在面(代码位/抛错类型名)可指;②真写一次能拿到拒写回包;③盘面三件(mtime/size/sha256)前后一致;④修复前后回执要分得清「闸拒」与「脚本坏」。

**由來**: 2026-12-10:operator 用 `scripts/vault-import-stdin.ts` 先 `--dry-run` 得 `DRY pier_api_token <- 48 chars`;真写被闸拒、零字节写入 ⇒ 3 枚收件人保住了。若当时赶进度把闸删了,后果是**静默 3→1**(两枚身份失去解密权、当次没有任何报错)。

**同族**: #66(失败路径零副作用须单独验)、#118(单 `--age` 写点 = 本条被闸保护的后果面)、#107(闸要有可区分的正控判据)、#123(假绿 vs 真拦:两者都不长在状态码上)、#120(上线前校验台与 fail-loud 同理)。

### 130. `auth/product_custom_header_family`

**status=`active`** · observed_at=2026-12-10 · family=`auth/头形` · 入账=2026-12-10(curator 代录,owner 亲定事实)

**适用**: 一切鉴权面探测(头名矩阵 / 头形枚举);一切「凭据无效」的判定;一切产品自带 API 的令牌接入

**事实**: Pier 的 `pier_api_token` 是**联邦对等令牌**(面板 Settings → 联邦页签发),认证头固定 **`X-Pier-Peer-Token: <token>`**。**同一枚值**:带 `Authorization: Bearer` **永远 401**;带 `X-Pier-Peer-Token` 则 `GET stacks / projects / servers / domains` 全 **200**。

**规则**:

1. **401 不能证明凭据无效**,只能证明「这条路径 / 这个头形不接受它」(本条是 #112 在凭据侧的镜像)。
2. 鉴权面探测**必须覆盖「产品自定义头」这一族**(`X-<Product>-…`),不能只扫标准族(Bearer / Basic / Token / X-Api-Key / X-Auth-Token 之类)。
3. 头名矩阵要**显式声明覆盖到哪一族** —— 「13 种标准头名 × 2 端点全 401」看起来像全覆盖,实际是**假全覆盖**:漏掉的那一族恰好是唯一正解(同 #107 假绿掩盖语义漂移:一个矩阵同时兼容「值无效」与「头形错」时看不出区别)。
4. 判「值有效」的正形 = **换头形拿到 200**(行为面),不是「多种标准头都 401」的归纳。
5. **权限档要写死**:`pier_api_token` = **管理员等效**,泄漏面最高档 ⇒ 只从金库取、只经 env / 内存传、不进 argv / 日志 / 输出面(#72 / #76)。

**由来**: 2026-12-10 本轮据此把**一枚有效令牌**判成死值;头名矩阵里**漏了 `X-Pier-Peer-Token`**。

**同族**: #112(401 不证 handler 存在)、#22(搜索面为空 ≠ 不存在 —— 此处是「标准头族为空 ≠ 无正确头形」)、#73(官方文档边界是第一道闸:头形优先查文档)、#48(四元限定 —— 本条补第五元:**哪个头名**)、#107(断言无信息量)。

---

### 131. `cred/one_time_display_needs_landing_point_first`

**status=`active`** · observed_at=2026-12-10 · family=`cred/录入面` · 入账=2026-12-10(curator 代录,owner 亲定事实)

**适用**: 一切**一次性显示**的凭据(面板生成一次即不再可读、只给一段、关页即失);一切需要人手在 UI 里点「生成」的录入流程

**事实**: 面板生成时一次性显示,关掉面板即**不可再取**;本轮为它耗掉**三轮通道修复**,期间差点因面板关闭而**永久失去值**。

**规则**:

1. **落点先于生成**:凡一次性显示的凭据,取到之前就要有**已验证可用**的落点(金库写入面实测可写,或一条已验证的传输管道);落点未就绪 → **不要让 owner 先点生成**。
2. 生成前的检查清单:落点可用性实测(如一次 `--dry-run` 走通)、传输形零 argv / 零临时文件、回执只 chars。
3. 取到后**当轮完成落库**,不拖到下一轮(一次性值没有「下次再弄」这个选项)。
4. **「重生成 + 同批轮换」是固定动作**:一次性值一旦有过第二个落点 / 进过 transcript,重发时一并轮换,不拿「反正没泄」当免轮换理由。

**判据形**: 生成动作之前必须存在一条「落点就绪」的证据(实测回包,不是口头确认);没有就不许点生成;已生成而未落库则立即评估是否重生成(并计入一次暴露)。

**由来**: 2026-12-10 Pier 面板一次性令牌 + 三轮通道修复(env / TTY / `npx tsx` 三件套,见 #126 / #127 缺口)。

**同族**: #76(临时文件也是落值处 —— 一次性值的**落点唯一性**)、#87(不为证明已死而重放值;本条是它的**生成侧**:不为省一轮把值暴露两次)、#72(值不进输出面)、#126 / #127(通道形未打通就动手 = 自己造就窗口)。

---

### 132. `vault/ledger_table_not_authority_for_other_channel`

**status=`active`** · observed_at=2026-12-10 · family=`vault/台账取数面` · 入账=2026-12-10(curator 代录,owner 亲定事实)

**适用**: 一切用**某张表/某个命名空间的行数**去判「系统里有没有可用凭据/对象」的场合;一切同名相近的台账共存的产品(本例 `api_tokens` vs `peer_grants`)

**事实**: `pier.db` 的 `api_tokens` 表管的是 **npm registry / CI / 外部集成**用的 `pier_npm_` 前缀令牌;**联邦对等令牌走另一条台账(`peer_grants` 一线)**,两表互不代表。本轮据 `api_tokens` count=0 推出「没有可用令牌」⇒ 把**有效的**联邦令牌判死。

**规则**:

1. **一张表的行数不能代表另一条通道的能力**;判「有没有可用凭据」= 查对表 + **以端点行为为准**。
2. 表归属不确定时,**实测端点行为是最终判据**(带正确头形打一次 200/401),不以任何单表行数为准。
3. 「表里没有」只说明**该表管理的那条通道**没有,不说明**系统**没有。
4. 命名相近的表/前缀必须写成**对照表**再引用(本例:`pier_npm_` ↔ `api_tokens`;联邦对等 ↔ `peer_grants`),避免下一个人再拿错表。

**判据形**: 报「没有 X」前先答两句:①我查的是哪张表/哪个前缀?②它管的是哪条通道?两问之一答不上,就只能报「本表无记录」,不能报「系统没有」。

**由来**: 2026-12-10 `api_tokens` 确实 0 行,但联邦令牌有效 ⇒ 一条真凭据被误判为死。

**同族**: #75(金库缺键不证未轮换:同一把刀 —— **侧面台账不能替代消费侧/行为面**)、#128(`vault_status` 单行回显 ≠ 收件人集合;**同一天的第二例「取错面」**)、#22(搜索面空 ≠ 不存在)、#88(落点 ≠ 消费者)。

### 133. `network/publish_bind_tailnet_ip_not_wildcard_or_loopback`

**status=`active`** · observed_at=2026-12-10 · family=`docker 发布面/暴露面` · 入账=2026-12-10(curator 代录,owner 裁定)

**适用**: 一切容器端口发布(`-p` / compose `ports`);一切跨机反代的上游发布;一切「图省事写 `0.0.0.0` 或 `127.0.0.1`」的部署

**现象(三条实测换来的)**:

| 绑法 | 后果 |
| --- | --- |
| `0.0.0.0` | **公网 EIP 面被命中**,暴露面白增 |
| `127.0.0.1` | 反代在**另一台机**(edge `100.64.0.5`)时**必然 502** —— 跨机访问不到回环 |
| **该机 tailnet 具体 IP**(如 `100.64.0.13:8200` / `100.64.0.4:8200`) | **正解**:docker 只在那个地址发布,EIP 不命中,公网面零增长 |

**规则**: 发布地址**必须绑具体地址**(该机 tailnet IP),既不许绑 `0.0.0.0`/`::`,也不许绑回环。

**判据形(可机读)**: ①`ss -ltnp` 看实际 bind 地址,**不看出厂配置/注释**;②「通」必须带 vantage(本机 / 跨机 / 公网各一次),**loopback 通 ≠ 跨机通**(#48 四元限定);③「公网面零增长」要有结构证据 = 发布地址不是万兆通配且 `ss` 显示具体 IP(接 #50 / #91)。

**备案坑(同条记,别单独立)**: 一旦启用 ufw,docker 发布端口走 **FORWARD** 链(ufw 默认 policy drop),而 ufw 的规则**不覆盖** FORWARD 镜像 ⇒ 必须在 **`DOCKER-USER`** 链收窄。否则「ufw 已开」只给人假安全感(与 #134 的「假启用」同族)。

**由来**: 2026-12-10 owner 裁定;三条绑法的后果均为当日实测。

**同族**: #124(`loopback_publish_unreachable_from_bridge`:本条是它的**跨机版 + 暴露面版**)、#48(四元限定)、#50 / #91(暴露面要结构事实 + 负对照)、#49(按端口角色判兜底)、#134(ufw 假启用)。

---

### 134. `net/ufw_enabled_is_runtime_state_not_systemd`

**status=`active`** · observed_at=2026-12-10 · family=`防火墙/取数面` · 入账=2026-12-10(curator 代录,owner 定论)

**适用**: 一切判「防火墙到底有没有生效」的场合;一切拿 systemd 状态 / 出厂配置文件当「已启用」证据的场合;一切两侧读数矛盾(云助手 vs SSH)时的分诊

**现象(今日定论)**: 下面三件**都不能**当「已启用」的证据:

| 面 | 实测形 | 它到底说明什么 |
| --- | --- | --- |
| `systemctl is-active ufw` | `active (exited)` | oneshot 加载完就退出 —— 只说明 unit 跑过 |
| `systemctl is-enabled ufw` | 开机自启 | 下次开机行为,不是当下状态 |
| `/etc/default/ufw` 的 `DEFAULT_INPUT_POLICY` | 出厂默认值 | 出厂预设,不是运行态 |

今日就是据此产生了一次**两侧矛盾读数**(云助手 vs SSH)。

**规则**: **生效态只认生效面**:`ufw status` + `/etc/ufw/ufw.conf` 的 **`ENABLED`**;再往下取**规则实际在位**:nft ruleset 里有没有 `ufw-*` 链、INPUT 有没有跳转。

**判据形(可机读)**: 三件对齐才算数 —— ①`ufw status`、②`/etc/ufw/ufw.conf` 的 `ENABLED=` 值、③`nft list ruleset` 里 `ufw` 链计数 > 0 且 INPUT 有跳转。三件不一致时,以 ③(规则实际在位)为最严判据。

**由来**: 2026-12-10 owner 定论;同日因取错面产生云助手 / SSH 两面对撞。

**同族**: #128(`status_single_line_is_not_recipient_set`:同一把刀 —— **状态面取错**)、#94(结构 / 配置推不出实际值)、#95(改的那份 ≠ 跑的那份)、#48(观测须带限定条件)、#133 备案坑(ufw 开了但 FORWARD 没管 = 另一种假安全)。

### 135. `runtime/oom_from_unbounded_session_history` — 会话历史无上限增长致 eve dev 主 agent 单日 9 次 OOM

**status=`active`** · observed_at=2026-12-10/11 · family=`运行时内存/崩溃归因` · 入账=2026-12-11(curator 代录;来源 = debugman 巡检单点名要求归档 + commander 侧 `.eve/logs` dump 读数 · **本面未复跑**)

**适用**: 一切「长驻 agent 进程单日多次崩溃重启」的归因;一切拿 session 遥测(tokens / prompts / subagents / 工具调用数)当内存证据的场合;一切要判「该不该砍子 agent 回执 / 截工具结果」的优化取舍

**症状(commander 侧自观测)**: eve dev 主 agent(**darwin arm64 · node v26.14**)单日 **9 次 OOM 崩溃重启**,watchdog 约 **34s** 拉活;**崩溃时点与大会话强相关**。

**证据(实测读数 `.eve/logs` dump 的 session token 曲线;本面未复跑)**:

1. **token 曲线**:崩溃会话 input 累计**常态 20–40M**,峰值 **90.8M**(该会话 42 prompts / 62 subagents / 194 bash)。
2. **dump schema 无 `rss` / `heap` 字段** ⇒ 崩溃时刻的内存值**结构性不可得**,只能拿 token 曲线当**代理指标**(它不是内存读数)。
3. **bash 是最重工具**(单会话 47–194 次)。

**归因(置信中,两解不可分)**: 共同前提 = 会话历史**无上限增长 + 无自动 compact**;在此之上 **V8 4G 堆超限** 与 **macOS jetsam(系统内存压力杀进程)** 两解**当前数据不可区分**(缺 rss/heap,见证据 2)。⇒ 记「置信中」,不得写成定论。

**反例 / 防误判(三条,逐条都要记)**:

1. **复活后 RSS 721MB 不是崩溃值** —— 那是重启后新进程的占用;拿它当「崩溃时内存」会把结论做反。
2. **`cc_telemetry` 内 `org=default` 的 `claude_code_*` 遥测属 CC Windows 机队**(os_type=windows / arch=amd64 / terminal=ghostty / service=claude-code,2.4M token 点),**不是 darwin 上的 commander 实例** ⇒ 不得拿它的 metrics 给本条定崩溃值或会话体量;属主辨析见 [[herdr-ccoe/tracking/telemetry-inventory]] §12。
3. **子 agent 回执已内建截断(≤1.1KB)⇒ 「截回执」收益≈0**;大头在**工具结果全文**(单条 MCP 结果实测可 **626KB**)。不先量分布就砍回执 = 砍在没肉的地方。

**处置(优先级排序,待 owner 批后落)**:

- **a. 主动 compact**(超阈值触发 + 大 turn 后) > **c. 8G 堆兜底**(`NODE_OPTIONS` 抬 V8 上限) > **b. 工具结果截断**(需改 lib)。
- 理由:a 砍的是**根因输入**(历史复利增长);c 是**止血兜底**(不解决增长,只把悬崖挪远);b 收益最小且要动 lib。**三者不互斥,a/c 可同批**。
- a/c **未落地前不得报「已修」**;落地后判据 = **同日崩溃次数**与**崩溃会话 input 峰值**双降 —— 单看任一条都会被「那天恰好没大会话」骗过去(同 #123:单点绿不算证)。

**判据形(可机读 / 可回查)**: dump 缺 rss/heap 时,「是不是内存撑爆」只能给**代理判据 + 置信度**,不得写成定论;回执至少要同时报 **(a) 崩溃会话 input 峰值 (b) 同时刻其它会话是否健康 (c) 复活后 RSS(并注明它是复活值)** 三件,缺一件就退为「未定」。

**同族**: #94(诊断须匹配现场实况 —— 本条是「拿代理指标当内存读数」)、#51(verified 须同句带客体 —— 代理指标的强度上限)、#128(取数面取错:回显 ≠ 集合;本条是「旁路症状 ≠ 目标读数」)、#123(单点绿不算证:崩溃次数降要双轴)、#78(度量口径三分类:崩溃重启与主动重启不得混算)。

**关联线索(只引用不展开)**: 属主辨析落地在 [[herdr-ccoe/tracking/telemetry-inventory]] §12;`.eve/logs` dump 的 schema 缺口(rss/heap)本身是一个待补观测面,不在本条内混记。
