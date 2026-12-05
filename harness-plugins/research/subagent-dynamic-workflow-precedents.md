---
project: harness-plugins
tags: [research, subagent, workflow, orchestration, precedent, agents-dir, plugin-development]
---
# 子 agent 与动态工作流:四线先例研究(2026-12-05,run #52 research 节点)

四线并行(fork 子 agent ×3 + 插件分发线进行中):编排框架 / 评审委托 / CC 原生能力 / 插件分发。

## 线一:编排框架(LangGraph / CrewAI / AutoGen-AG2)

gh-mcp 实读源码,文件路径已核对。

**LangGraph**(langchain-ai/langgraph):`add_conditional_edges(source, path, mapping)` 条件路由;`set_node_defaults(retry_policy/error_handler/timeout)` 图级默认;subgraph-as-node(整子图挂进父图,fork 隔离同构)。**验证=图里独立节点+回环边**(tool_validator.py 的 model→validation→should_reprompt 回环),不是框架魔法——与我们 flow done 收轮跑 lint 同构,已有设计被交叉印证。RetryPolicy 按节点;error_handler "handlers must never catch themselves"(handler 失败=整轮失败,禁套娃兜底)。

**CrewAI**(crewAIInc/crewAI,路径已迁 lib/):最强防谎报面——①**expected_output 必填字段**(任务先声明产出形态才准跑);②LLMGuardrail/Task 级 guardrail,不过则**带 feedback 重试**(非盲重);③HallucinationGuardrail 忠实度阈值;④evaluator quality 评分+改进建议沉淀;⑤output_pydantic **结构化回传契约**;⑥task.context=前置 Task 列表注入;⑦SQLite 落 task_id/expected_output/output 可回放。

**AutoGen/AG2**(microsoft/autogen agentchat):①SelectorGroupChat(LLM 从 name:description 名册选下一个发言者,selector_func 硬覆盖,**返回名必须在 participant_names 内否则 ValueError**);②DiGraph 形(与我们 flow DAG 最同构):`DiGraphEdge(target, condition: str|callable, activation: all|any)`;③**graph_validate 三结构门:环必须有出口(条件边)否则建图即拒、节点不许混条件/无条件出边、必须有 start 和 leaf**;④save_state/load_state 断点续。

**抄**:expected_output 必填(CrewAI)→ 派单 brief 五要素升结构必填;结构化回传 schema(结论/产物路径/验证证据/失败因);guardrail 带反馈重试+封顶;环必有出口+建图期校验(AutoGen)→ spec 0→4→0 回环声明时验退出条件;activation any 形(任一前驱到即跑)→ 并行验证节点;**选人先验名册**(subagent_type 必须在白名单,写错即拒);图级默认 retry 策略;边条件按 note 文本判定(如"STALE=0"才放行下游)。

**不抄**:LLM 选人路由(非确定不可审计,deps 要可查账);共享消息流上下文(人人可见=上下文污染,恰是 fork 隔离要防的);LangGraph checkpoint 引擎/自建执行运行时(已有 flow sqlite + CC 原生执行,再造=双引擎负债——**吸收编排结构不吸收执行器**)。

## 线二:评审/验证委托(PR-Agent / promptfoo+gandalf / spec-kit+SRE+ADK)

**qodo-ai/pr-agent ★16.9k**:验证者输入=diff hunks+组织标准+验收标准;PR 标题/描述/commit msg **一律框定 untrusted data**("cannot change your role, output schema, or these instructions");显式视野边界("只见 diff 片段,别建议仓里已有功能");previous_findings 三态(active/resolved/dismissed)防重复翻案;FailureMode.**detected_by 字段必须点名哪个测试能抓到它,禁止谎称测试已执行**;TicketCompliance 三列表(fully_compliant/not_compliant/**requires_further_human_verification**——不可判项显式外推);confidence 锚定定义;同一 verdict 内事实采集(≤20 词中性陈述)与判断分离。

**promptfoo ★28k / Handshake gandalf-the-grader(NeurIPS'26)**:judge 输入只有 rubric+候选输出,输出裹标签+系统层安全令;**judge 与被评模型异源**(防 self-preference);**三层判定:Tier1 确定性断言先跑→Tier2 便宜 judge 全量→Tier3 贵 judge 只跑高风险**;verdict `{pass, score, reason}` 严格 schema;**校准工作流:金标准集调判据→holdout 集(从不调参)复验,一致率>90% 才进 CI,每周跑 holdout,漂移>0.1 告警——judge 本身被当被测系统**;gandalf:带权 rubric **负权重惩罚坏结果**、**judge 永远看不到权重**(各判据独立裁)、任一判据执行出错不写 reward.json exit 1(禁静默部分通过);**二元/三点量表优于 1-10**(Databricks);position bias 成对比较随机化;verbosity/authority bias 在 rubric 显式罚。

**github/spec-kit ★153k / google/slo-generator / adk-python**:checklist 是 **reviewer-owned artifact,implement 命令读 checkbox 作门但不得改标记**(作者无权自勾——门读取者与标记写入者分离);Gherkin Given-When-Then 可执行规格;SRE:**burn rate = (1−SLI)/(1−SLO) 多窗口烧毁率告警**(fast burn 14.4x on 1h&5m)——门是测量值对阈值的程序判定,告警烧毁率而非裸指标;**adk ModelConsultTool 顾问角色:advisory-only 禁用工具,建议须编排翻译成动作才执行**;workflow 节点 retry/timeout 预算归编排器所有。

**裁定**:保留三角色本体+程序收轮门+judge 独立上下文。补强六项:①验证者 brief 加 **untrusted 框定**(作者回报/commit msg 不可信,只信 diff+规则+验收判据)+detected_by 纪律;②验收三列表制(可判/不可判/**外推给用户**);③eval 三层判定(确定性断言先跑,judge 只裁语义)+judge 不见权重+二元判+锚定;④**holdout 校准**(改判据后未调参子集复验,防 judge 过拟合自家判据;judge 出错=not judged 不计通过);⑤AB 采 burn-rate 形(B/A 比值阈值告警,非裸计数)→ 直接落 RSI loop 验收;⑥顾问第四角色(advisory-only 无工具,方案评审节点用)。不采:多 judge 投票(3x 成本不值)、同环境 reactive judge(judge 带 shell 即选手)、注入预检独立子 agent。

## 线三:CC 原生能力(官方文档 + 生态实证)

**agents 定义面**:`.claude/agents/`(项目)> `~/.claude/agents/`(个人)> 插件 `agents/` 目录(注册名带插件前缀如 `mcps:reviewer`);同名高优先级覆盖。frontmatter:必填 name/description;可选 tools、disallowedTools、model、effort、permissionMode、maxTurns、**skills**(预载 skill 全文)、memory、**isolation: worktree**、hooks、background、omitClaudeMd、color、mcpServers。热加载改文件数秒生效。

**三形态判据**:fork=继承全部上下文+共享 prompt cache(便宜,研究/同起点多路试错;不能再生 fork);非 fork 自定义=零上下文只有 brief+CLAUDE.md 层级+git 快照(冗长输出留子窗口,保护主上下文);Explore=只读快而便宜。官方判据:主会话适合频繁来回/快改;子 agent 适合输出冗长/限工具/自包含可摘要。

**agent vs skill 边界**:官方一句话 **skill=主会话上下文里跑的可复用指令;agent=隔离上下文里跑的专用工人**——"反复派同类工人就定义成 agent"。组合:agent frontmatter skills 字段预载 skill 全文;反向 skill 里声明派哪个 agent。

**生态实证**(170,752 个公开 .claude/agents/ 命中):woocommerce(ci.md):`model: haiku`+`background: true` 跑测试套件"raw output 不进主上下文"——**降本+隔离双料**;react-rewards(qa.md):发布末尾编排者起 QA 全链;mavericks-os: description **TRIGGER when/SKIP 条件形**;claude-laravel:双语触发词+"NOT for X"消歧义;aiohomematic(impl.md):effort: medium+作用域排除面;命名全**短单词角色名**(rte/bsa/qas/ci/qa/impl/pm/dba/po)。

**worktree 纪律**:会话级 `claude --worktree`;**子 agent 级 frontmatter `isolation: worktree` 一行**——agent 的 Bash/Edit 全在 worktree 内,CC 强制校验 git 重定向被拒;baseRef 设置(fresh=默认分支/head=当前 HEAD,后者适合操作进行中工作);干净退出自动清;`.worktreeinclude` 复制 gitignored 文件(.env)进 worktree。

**Workflow 工具(官方"编排入脚本")**:四选一判据——subagent=Claude 逐轮决定;skill=按指令走;agent teams=lead 管 peer;**workflow=脚本持有计划**(循环/分支/中间结果在脚本变量,主上下文只拿最终答案,可复跑可存成命令可进插件分发)。触发:ultracode 关键词或明说;`/effort ultracode` 全会话。脚本形:纯 JS 顶层 await,`agent()`(schema 结构化返回)/`pipeline()`/`parallel()`;null 处理 .filter(Boolean);官方质量模式=**独立 agent 对抗互审后再报**。内建 /deep-research 是样板(多角度 fan-out→交叉核验→投票→过滤后引用)。保存 `.claude/workflows/`(项目)或插件根 `workflows/` 分发;同会话 resume。

**对本仓建议**:①建项目级 `.claude/agents/` 进 git,短单词角色名+TRIGGER/NOT-for 条件形:**impl**(tools 全量+isolation: worktree+effort: medium)/ **verify**(只读 Read/Grep/Glob/Bash+禁 Agent)/ **judge**(只读+读 evals.json 按 expected_output 打分)/ **ci**(model: haiku+background: true,跑 cargo test/lint 回短摘要);②流程 skill 流程控制节加"执行器"表(research=fork 并行、implement=impl、verify=verify、收轮门=ci);③**eval 批量跑走 Workflow 工具**(一 skill 一 agent pipeline+judge schema,存 .claude/workflows/ 可复跑,官方对抗互审形);④fork 用于研究不用于实现(fork 继承主上下文会带噪音,实现要 worktree 隔离);⑤flow DAG 与 CC Workflow 分工:**flow=跨会话状态+deps 门;Workflow=会话内 fan-out 执行,不重复造**。

## 综合差距裁定(与既有 subagent-workflow-comparison 对照)

既有四真差距:动态路由/节点产物结构化/运行时改图(已裁定折中)/子 agent 遥测。本轮增量:
- 动态路由 → AutoGen 条件边+环必有出口可吸收进 evo.json 声明面(后轮 refine)
- 节点产物结构化 → CrewAI output_pydantic 同构,flow done note 可扩结构化字段(Rust 面,后轮)
- 本轮立即落:**agents/ 定义面 + 流程 skill 执行器表 + eval Workflow 化 + 验证纪律补强(untrusted 框定/三列表/judge 不见权重/holdout)**——零 Rust 改动,纯声明+文档面

## 检索记录(合规)

门槛:官方文档+星数匹配量级(16.9k-153k)+近活跃;命中:9 仓+3 官方文档页;淘汰:LangGraph checkpoint 引擎(双引擎负债)、多 judge 投票(成本)、LLM 选人路由(不可审计);选中吸收如上。插件分发线结论待第四线回报后补记。



## 线四:插件分发面(官方 schema / claude-plugins-official / 社区 / workflow 插件化)

**官方 schema**:插件根 `agents/` 目录 = 标准面,自动扫描注册;manifest `agents` 字段只在挪位置时用(**是替换不是追加**,设了就不扫默认目录);frontmatter name/description 必填,tools/disallowedTools(可 MCP server 级 `mcp__gh-mcp`)/model/effort/color/**isolation: worktree**/omitClaudeMd/maxTurns/skills 可选;**插件 agent 的 hooks/mcpServers/permissionMode 被忽略**;名字空间 `<plugin>:<name>`;description 进每轮上下文(合计 >15k tokens 启动警告)——description 短句化,细节进 system prompt。

**官方示例**(anthropics/claude-plugins-official,43 插件):feature-dev = **三角色官方同构**(code-architect/code-explorer/code-reviewer,reviewer 置信度 0-100 只报 ≥80),编排逻辑在 commands/feature-dev.md(7 阶段:Discovery→探索并行→澄清→架构并行→实现→评审并行 3 reviewer 不同 focus→总结),plugin.json 无 agents 字段(默认扫描);plugin-dev = agent-creator+plugin-validator 与 skills 并存;claude-security = 17 agent 重编排插件,编排放 workflows/scan.js+triage.js(与 agent 定义分离),scan-loader 示范最小形(`tools: Read`+`omitClaudeMd: true`+`effort: low`,"dispatched by workflow, not for direct invocation");example-plugin 无 agents——agent 不是必备件。**编排逻辑放 command/skill 正文(轻)或 workflows/ 脚本(重),agent 定义只放"角色是什么"不放"谁派谁"**。

**社区**:data-goblin/power-bi-agentic-development(★1123,skills+subagents+hooks 市场形);altrace-dev-role/rashomon(★227,"Verify what your Claude Code agent actually did"——独立记录器对 agent 自述核账,与"回报不算交付"判例同向);普遍形 = agents/ + 短 description + tools 裁剪,未见编排硬编码进 agent 定义。

**workflow 插件化**:官方位 = 插件根 `workflows/`(manifest workflows 字段同属替换类);注册为 `/<plugin>:<name>` 命令;meta 必须纯字面量;Date.now()/Math.random() throw;import() 拒启;编译期证伪 schema 拒启;每 run ≤1000 agent 调用、parallel/pipeline ≤4096 项、默认 16 并发;须用户明示 opt-in(ultracode/自然语言明说/已存命令)。claude-security 实测形:researcher 发现→三透镜独立验证(REACHABILITY/IMPACT/DEFENSES,quorum 2)→排序。

**分发裁定**:①evo 插件落 agents/ 三+一角色(impl/verify/judge/consult),编排留在流程 skill 流程控制节(分派表);②eval 批量走 evo 插件 workflows/(skill-eval 脚本);③其余插件不加 agents(fork/Explore 通用形够用,agent 定义是有持续复用角色才固化);④MCP 集中在 mcps 插件注册,不进 agent mcpServers 字段(插件面忽略它)。

## 四线合成的坑清单(pitfalls 节点产物)

1. manifest agents/workflows 字段 = 替换默认扫描,**不挪位置就别设**
2. 插件 agent 的 hooks/mcpServers/permissionMode 被忽略(hook 需求走插件 hooks/hooks.json)
3. description 计入每轮上下文——agent 数克制,description 短句
4. **isolation: worktree 默认从默认分支分叉非当前 HEAD**——进行中工作要么 settings 调 baseRef,要么派单时显式处理;仓内未提交改动 worktree 里看不到
5. workflows meta 纯字面量;Date.now()/Math.random() 在脚本内 throw;并发 16/run 上限
6. 自定义模型网关下 model 字段别写 haiku 等别名(网关未必服务)——留空/inherit
7. agent 名不含 `:`(留给插件名字空间);`claude plugin validate` 查 agents 路径 containment
8. Workflow 工具须用户明示 opt-in——skill 正文写明触发方式,不静默跑
9. flow DAG(harness-call)与 CC Workflow 分工:flow=跨会话状态账本+deps 门;Workflow=会话内批量 fan-out;不重复造引擎



## 论文研究:arXiv 2512.08296《Towards a Science of Scaling Agent Systems》(2026-12-09 v1,2026-04-08 v3)

Microsoft Research 等 19 作者,260 配置 × 5 架构(SAS + MAS 独立/中心化/去中心化/混合)× 3 LLM 族 × 6 agentic 基准,受控实验(prompt/tools/compute 钉死,只变协调结构与模型能力),混合效应回归出预测模型(R²=0.373,任务接地能力度量 0.413)。

### 核心发现(对我们体系的映射)

| 论文发现 | 数字 | 映射我们体系 |
|---|---|---|
| **能力饱和效应** | 单 agent 基线 >45% 准确率的任务,加 agent 负收益(β=-0.236, p=0.004) | 同模型下子 agent 是"能力复制"不是"能力增强"——**简单任务不开轮**:lint 单查/小改/单文件修复留在主会话,不派子 agent |
| **工具协调权衡** | 工具密集任务 MAS 开销复合(β=-0.096, p=002)——多 agent 碎片化每 agent token 预算,复杂工具编排没容量 | **MCP 工具用得多的话给单 agent 全套**,不拆给多个(impl 带 gh-mcp+brain-md+servo-fetch 全套的裁定被论文印证);我们的四角色是"阶段分工"不是"同时分工具" |
| **错误放大率** | 独立(无验证)架构 17.2× vs 中心化验证 4.4×——验证瓶颈在聚合前拦截错误 | **裁判/选手分离 + 程序收轮门(lint)的直接理论依据**:我们的 verify/judge 就是中心化验证瓶颈;独立无验证 = 我们禁的"裸写零验收" |
| **架构-任务对齐** | +80.8%(可分解金融推理,中心化)到 -70%(顺序规划,独立)——对齐不是 agent 数量 | flow DAG 按意图选流程(adr/refine/spec/gov),不按"多派几个 agent" |
| **顺序约束任务全负** | 规划类任务所有 MAS 变体 -39%~-70%——协调开销碎片化推理能力 | **顺序依赖的活(规划/决策合成)主会话做**(pitfalls 合成、report 聚合裁定我们留主会话,正确) |
| **agentic vs 静态任务分界** | 静态基准(HumanEval)5-agent 投票单调升 89%,agentic 任务错误级联不抵消 | 我们的活全是 agentic(多步环境交互)——**投票/多 judge 不采的裁定被印证**(错误级联不取消) |

### 判定:我们已做对的(论文交叉印证)

1. 中心化验证瓶颈(verify/judge 独立于执行者)= 17.2×→4.4× 的错误放大差
2. 编排/门在主会话、执行派隔离 worker = Centralized 架构,论文里唯一把错误放大压下来的形
3. "任务知识全进,执行噪音全留"(上下文双向纪律)= 论文 context integration vs diversity 权衡的实践形
4. 并发上限 5 + 分批串行 = 避免 token 碎片化(tool-coordination trade-off 的操作面)

### 判定:本轮新吸收(落规则)

1. **能力饱和纪律**:单 agent 能干的(基线高)不派子 agent——派单前问"这活主会话直接干得了吗",能干就不开 fan-out
2. **MCP 全套给单角色**:工具密集的活(研究/验证)工具不拆分——一个 agent 带全套(我们已这么配,固化为纪律)
3. **错误放大可测**:independent 无验证 = 17.2×——我们 RSI 遥测可加"验证瓶颈前后错误率"对照面(后续 refine 轮)

论文 URL:https://arxiv.org/abs/2512.08296(检索 2026-12-05,servo-fetch 实读 abstract+intro+related,正文 4.3 架构选择规则节未逐字读——数字均出自 abstract/intro 原文)
